# Kubernetes

## O que é e por que existe

Docker (veja [Docker](/labs/web-dev/entrega-continua/01-docker/)) resolve o problema de empacotar uma aplicação e suas dependências num container que roda igual em qualquer lugar. Mas rodar um container isolado na própria máquina é uma coisa; manter centenas deles, espalhados por dezenas de servidores, em produção, é outra completamente diferente. Quem garante que um container reinicie sozinho se travar? Quem decide em qual servidor cada container deve rodar, considerando CPU e memória disponíveis? Quem distribui tráfego entre as réplicas de um serviço, e atualiza todas elas para uma nova versão sem deixar o sistema fora do ar no meio do caminho?

Fazer isso manualmente, com scripts e disciplina de equipe, funciona até um certo tamanho e para de funcionar rápido. O **Kubernetes** (também chamado de k8s) é um orquestrador de containers: um sistema que automatiza o deploy, a escala e o gerenciamento de aplicações em containers, tomando decisões como "esse container morreu, sobe outro no lugar" ou "esse serviço está sobrecarregado, cria mais réplicas" sem intervenção manual.

## Conceitos centrais

Kubernetes organiza tudo em torno de um punhado de recursos, cada um com uma responsabilidade específica:

- **Pod**: a menor unidade deployável no Kubernetes. Um Pod embrulha um ou mais containers que precisam rodar juntos, compartilhando rede e armazenamento. Na prática, a grande maioria dos Pods roda um único container; múltiplos containers no mesmo Pod são reservados para casos onde um container auxiliar precisa viver colado ao principal (um proxy de rede, por exemplo).
- **Deployment**: descreve declarativamente quantas réplicas de um Pod devem existir e qual versão da imagem elas devem rodar. É o Deployment que sabe como fazer atualizações (trocar a versão da imagem gradualmente) e rollbacks (voltar para a versão anterior se algo der errado).
- **Service**: um endpoint de rede estável na frente de um conjunto de Pods. Como Pods nascem, morrem e trocam de IP o tempo todo, o Service dá um nome e um endereço fixos para quem precisa chamar aquele conjunto de Pods, sem se preocupar com qual instância específica está viva no momento.
- **ConfigMap e Secret**: externalizam configuração para fora da imagem do container. ConfigMap guarda valores não sensíveis (URLs, flags de feature), Secret guarda dados sensíveis (senhas, tokens, chaves de API), ambos podem ser injetados como variáveis de ambiente ou arquivos dentro do Pod, sem precisar reconstruir a imagem para mudar um valor de configuração.
- **Ingress**: gerencia o acesso externo (HTTP/HTTPS) para os Services dentro do cluster, funcionando como um roteador de borda que decide, com base na URL ou no domínio, para qual Service encaminhar cada requisição vinda de fora.
- **Namespace**: um jeito de dividir o cluster em espaços isolados, geralmente usado para separar ambientes (dev, staging, produção) ou times dentro da mesma organização, sem que um consiga interferir nos recursos do outro por acidente.

```mermaid
flowchart TB
    Ing[Ingress] --> Svc[Service]
    Svc --> P1[Pod 1]
    Svc --> P2[Pod 2]
    Svc --> P3[Pod 3]
    Dep[Deployment] -.gerencia.-> P1
    Dep -.gerencia.-> P2
    Dep -.gerencia.-> P3
```

O Deployment garante que o número certo de Pods está de pé e atualiza suas versões; o Service dá um ponto de entrada estável para chegar até eles; o Ingress expõe esse Service para fora do cluster.

## Aplicações stateful: StatefulSet e volumes persistentes

O Deployment parte de uma premissa: os Pods são intercambiáveis. Se `minha-app-7d9f8c-x2k9p` morre, o Kubernetes sobe `minha-app-7d9f8c-q8w4z` em qualquer nó, com outro IP, e ninguém sente falta do anterior. Para um serviço stateless isso é perfeito, porque o estado mora fora da instância (veja [Stateless, Particionamento e Sharding](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/)).

Agora coloque um PostgreSQL ou um cluster de Redis num Deployment e as coisas começam a dar errado:

- o disco do container é efêmero: o Pod morreu, os dados foram junto;
- o nome e o IP mudam a cada recriação, mas as réplicas de um banco precisam saber exatamente quem é o primário e quem é a réplica 2;
- os Pods sobem todos ao mesmo tempo e em qualquer ordem, quando um banco costuma exigir que o primário esteja de pé antes das réplicas se conectarem a ele.

O Kubernetes resolve esses três pontos com duas peças: volumes persistentes e o StatefulSet.

### PersistentVolume e PersistentVolumeClaim

Um **PersistentVolume (PV)** é um pedaço de armazenamento do cluster (um disco EBS na AWS, um Persistent Disk no GCP, um NFS) com ciclo de vida independente de qualquer Pod. Um **PersistentVolumeClaim (PVC)** é o pedido que a aplicação faz: "preciso de 10 GiB com leitura e escrita". O Kubernetes liga o pedido a um volume que atenda, e com uma `StorageClass` configurada ele cria o disco sob demanda (provisionamento dinâmico).

A separação é parecida com a de um estacionamento: o PV é a vaga, o PVC é o ticket. O Pod monta o PVC, e se o Pod for recriado em outro nó o volume é desanexado de um e anexado no outro, com os dados intactos.

### StatefulSet

O **StatefulSet** gerencia Pods a partir do mesmo template de um Deployment, mas dá a cada um uma identidade fixa:

- **Nome estável e ordinal:** os Pods se chamam `db-0`, `db-1`, `db-2`. Se `db-1` morre, o substituto volta com o mesmo nome `db-1`.
- **Ordem:** por padrão, `db-1` só é criado quando `db-0` está rodando e pronto, e a remoção acontece na ordem inversa (`db-2` primeiro). Atualizações também seguem uma ordem previsível.
- **DNS por Pod:** o StatefulSet exige um **Headless Service** (um Service com `clusterIP: None`), que em vez de balancear entre os Pods cria um endereço DNS para cada um, como `db-0.db.default.svc.cluster.local`. É assim que a réplica sabe onde encontrar o primário.
- **Volume por Pod:** com `volumeClaimTemplates`, cada Pod ganha o próprio PVC (`dados-db-0`, `dados-db-1`). Quando `db-1` é recriado, ele volta a montar `dados-db-1`, não um disco qualquer.

```mermaid
flowchart TB
    HS[Headless Service db] --> P0[Pod db-0]
    HS --> P1[Pod db-1]
    HS --> P2[Pod db-2]
    P0 --> V0[(PVC dados-db-0)]
    P1 --> V1[(PVC dados-db-1)]
    P2 --> V2[(PVC dados-db-2)]
```

Um StatefulSet de três réplicas fica mais ou menos assim:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None          # headless: um DNS por Pod, sem balanceamento
  selector:
    app: db
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db          # o Headless Service acima
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: postgres
          image: postgres:17
          volumeMounts:
            - name: dados
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:    # um PVC por Pod
    - metadata:
        name: dados
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

Um detalhe que pega muita gente: os PVCs criados pelo StatefulSet, por padrão, não são apagados quando você diminui o número de réplicas ou remove o StatefulSet. É de propósito, para ninguém perder dados por acidente, mas significa que o disco continua lá (e sendo cobrado) até alguém apagar o PVC.

Outro ponto: o StatefulSet não replica dados. Ele dá identidade e disco estáveis, mas quem copia os dados do `db-0` para o `db-1`, elege um novo primário e faz failover é o próprio banco ou um operator (um controlador que conhece aquele banco, como os operators de PostgreSQL e de Redis). Esses problemas estão em [Replicação de banco de dados](/labs/web-dev/escalabilidade/03-replicacao-de-banco-de-dados/) e [Eleição de líder](/labs/web-dev/sistemas-distribuidos/03-eleicao-de-lider/).

### Banco no cluster ou serviço gerenciado?

Dá para rodar banco no Kubernetes, e com um operator maduro isso funciona bem. Mas a operação passa a ser sua: backup, restauração, upgrade de versão, monitoramento de disco, failover testado. Um serviço gerenciado (RDS, Cloud SQL, Azure Database, ElastiCache) resolve boa parte disso por um preço maior e menos controle. Para um time pequeno, a escolha comum é deixar a aplicação stateless num Deployment e o banco num serviço gerenciado. Rodar o banco no cluster costuma valer quando já existe gente com experiência em operar aquele banco, quando há restrição de custo ou de nuvem, ou para ambientes de desenvolvimento e teste. As categorias de serviço em nuvem estão em [Categorias de serviço em nuvem](/labs/web-dev/entrega-continua/06-categorias-de-servico-em-nuvem/).

## Benefícios

Automatizar a orquestração desses recursos traz um conjunto de ganhos que seriam caros de implementar manualmente:

- **Auto-scaling**: o número de Pods de um Deployment pode crescer ou diminuir automaticamente com base em métricas como uso de CPU, adaptando a capacidade disponível à carga real de tráfego.
- **Self-healing**: se um container trava, para de responder ou o Pod inteiro morre, o Kubernetes detecta e sobe uma substituição automaticamente, sem esperar alguém perceber o problema.
- **Rolling updates e rollbacks**: uma nova versão da aplicação é implantada gradualmente, trocando Pods antigos por novos aos poucos, sem derrubar o serviço; se a nova versão apresentar problema, um rollback volta para a versão anterior com o mesmo mecanismo.
- **Service discovery e load balancing nativos**: o Kubernetes resolve, por baixo dos panos, o problema de saber onde cada Pod está rodando e distribuir tráfego entre eles (aprofundado em [Service Discovery](/labs/web-dev/escalabilidade/08-service-discovery/)), sem exigir nenhuma configuração extra da aplicação.
- **Otimização de recursos**: o agendador do Kubernetes decide em qual nó (servidor) cada Pod deve rodar considerando CPU e memória disponíveis, encaixando as cargas de trabalho de forma mais eficiente do que uma distribuição manual.
- **Alta disponibilidade**: réplicas de um mesmo serviço podem ser espalhadas por diferentes nós ou zonas, então a falha de uma máquina isolada não derruba o serviço inteiro.

## Comandos essenciais

O `kubectl` é a ferramenta de linha de comando usada para interagir com um cluster Kubernetes:

- **`kubectl get pods`**: lista os Pods em execução no namespace atual.

  ```bash
  kubectl get pods
  ```

- **`kubectl get svc`**: lista os Services do namespace atual, com seus endereços internos.

  ```bash
  kubectl get svc
  ```

- **`kubectl apply -f deployment.yaml`**: aplica (cria ou atualiza) os recursos descritos num arquivo YAML. É o comando central do fluxo declarativo do Kubernetes: em vez de dar comandos imperativos, você descreve o estado desejado e deixa o cluster convergir para ele.

  ```bash
  kubectl apply -f deployment.yaml
  ```

- **`kubectl logs <pod-name>`**: mostra os logs de um Pod específico, essencial para depurar um container que não está se comportando como esperado.

  ```bash
  kubectl logs minha-app-7d9f8c-x2k9p
  ```

- **`kubectl describe <resource>`**: mostra detalhes completos de um recurso (Pod, Deployment, Service), incluindo eventos recentes, o que ajuda a entender por que um Pod não sobe ou fica travado em estado de pendente.

  ```bash
  kubectl describe pod minha-app-7d9f8c-x2k9p
  ```

## Referências

- [Volumes Persistentes](https://kubernetes.io/pt-br/docs/concepts/storage/persistent-volumes/) - documentação oficial do Kubernetes, pt-BR
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) - documentação oficial do Kubernetes, en
- [StatefulSet Basics](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/) - tutorial oficial do Kubernetes, en
