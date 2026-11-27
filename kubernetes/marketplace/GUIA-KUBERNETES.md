# Kubernetes — Marketplace API

> Documentação do processo de preparação e implantação do módulo Marketplace no Kubernetes, no ambiente local de estudos do projeto iFood.

## Arquitetura do módulo Marketplace

A imagem abaixo apresenta a visão geral do projeto e destaca a implantação do módulo Marketplace no cluster Kubernetes (Minikube), incluindo a API e suas dependências.

![Arquitetura do projeto iFood e módulo Marketplace no Kubernetes](./image/arquitetura-marketplace.png)

## 1. Escopo desta documentação

Este documento registra o que foi realizado até o estágio atual:

1. Preparação do ambiente Windows com Chocolatey, `kubectl` e Minikube.
2. Construção e publicação da imagem Docker da Marketplace API.
3. Execução manual da aplicação e integração com os containers existentes.
4. Criação dos recursos Kubernetes por meio de arquivos YAML.
5. Implantação dos recursos no namespace `marketplace` e acompanhamento básico.

**Fora do escopo desta versão:** roteiro de testes de conectividade, testes funcionais, validações aprofundadas e procedimentos de observabilidade. Esses tópicos serão documentados quando forem realizados.

---

## 2. Instalação das ferramentas no Windows

### 2.1. Chocolatey

Site oficial: https://chocolatey.org/install

Após a instalação, abra um novo terminal e valide:

```powershell
choco -v
```

### 2.2. kubectl

Documentação: https://kubernetes.io/pt-br/docs/tasks/tools/install-kubectl-windows/

Instalação pelo Chocolatey:

```powershell
choco install kubernetes-cli
```

Caso necessário:

```powershell
choco install kubernetes-cli -y
```

Validar a instalação:

```powershell
kubectl version --client
```

### 2.3. Minikube

Documentação: https://minikube.sigs.k8s.io/docs/start/

Instalação:

```powershell
choco install minikube
```

### 2.4. Iniciar o Minikube

Garanta que o Docker Desktop esteja iniciado antes de executar:

```powershell
minikube start --driver=docker
```

Abrir o Dashboard:

```powershell
minikube dashboard
```

Comandos de conferência:

```powershell
minikube status
kubectl get nodes
kubectl config current-context
```

---

## 3. Preparação da imagem Docker da Marketplace API

Esta etapa pressupõe que o `Dockerfile` da aplicação Quarkus já esteja criado.

### 3.1. Construir a imagem

Na pasta onde está o Dockerfile:

```powershell
docker build -t jardierb/marketplace-api:1.0.0 .
```

### 3.2. Publicar no Docker Hub

Autenticar:

```powershell
docker login
```

Enviar a imagem:

```powershell
docker push jardierb/marketplace-api:1.0.0
```

Quando houver uma nova versão, construir e publicar uma nova tag, por exemplo `1.0.1`.

---

## 4. Execução manual com Docker

Antes de organizar os recursos em manifests Kubernetes, utilizamos uma rede Docker compartilhada para executar a API junto aos containers de infraestrutura já existentes.

### 4.1. Criar a rede compartilhada

```powershell
docker network create marketplace-network
```

Conectar os containers:

```powershell
docker network connect marketplace-network db_marketplace_ifood
docker network connect marketplace-network artemis_ifood
docker network connect --alias kafka marketplace-network broker-kafka-1
```

Se o container da API já existir:

```powershell
docker network connect marketplace-network marketplace-api
```

Verificar a rede:

```powershell
docker network inspect marketplace-network
```

O alias `kafka` permite que a aplicação utilize esse nome para localizar o broker dentro da rede Docker.

### 4.2. Criar o container da API com as variáveis de ambiente

Exemplo em PowerShell:

```powershell
docker run -d `
  --name marketplace-api `
  --network marketplace-network `
  -p 8081:8081 `
  -e QUARKUS_DATASOURCE_REACTIVE_URL="postgresql://db_marketplace_ifood:5432/marketplace" `
  -e QUARKUS_DATASOURCE_JDBC_URL="jdbc:postgresql://db_marketplace_ifood:5432/marketplace" `
  -e MP_MESSAGING_CONNECTOR_SMALLRYE_AMQP_HOST="artemis_ifood" `
  -e KAFKA_BOOTSTRAP_SERVERS="kafka:9092" `
  jardierb/marketplace-api:1.0.0
```

Consultar containers e logs:

```powershell
docker ps -a
docker logs marketplace-api
```

### 4.3. Comandos de inspeção do PostgreSQL no Docker

Comandos utilizados para consultar o container, portas, volumes, variáveis e disponibilidade do banco:

```powershell
docker ps -a --filter "name=db_marketplace_ifood"

docker port db_marketplace_ifood

docker inspect db_marketplace_ifood --format '{{json .NetworkSettings.Ports}}'

docker inspect db_marketplace_ifood --format '{{json .Mounts}}'

docker exec db_marketplace_ifood pg_isready -U marketplace -d marketplace

docker inspect db_marketplace_ifood --format '{{json .Config.Env}}'

docker inspect db_marketplace_ifood --format '{{json .HostConfig.PortBindings}}'

docker ps --filter "name=db_marketplace_ifood" --format "table {{.Names}}\t{{.Ports}}\t{{.Status}}"
```

---

## 5. Primeiros comandos Kubernetes

Antes de trabalhar com os manifests, estes são alguns comandos básicos para consultar o cluster e seus recursos.

### 5.1. Configuração e cluster

```powershell
kubectl config view
kubectl config current-context
kubectl get nodes
```

### 5.2. Consultar recursos

```powershell
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get rs
```

Consultar detalhes:

```powershell
kubectl describe deployments
kubectl describe pods
kubectl describe services
```

### 5.3. Criar um Deployment manualmente

Exemplo utilizado para iniciar a API diretamente por linha de comando:

```powershell
kubectl create deployment marketplace-api --image=jardierb/marketplace-api:1.0.0
```

### 5.4. Criar um Service

```powershell
kubectl expose deployment marketplace-api --type=LoadBalancer --port=8081
```

No Minikube, solicitar o endereço de acesso:

```powershell
minikube service marketplace-api
```

### 5.5. Escalar os Pods

Criar cinco réplicas:

```powershell
kubectl scale deploy/marketplace-api --replicas=5
```

Para reduzir, basta informar uma quantidade menor:

```powershell
kubectl scale deploy/marketplace-api --replicas=2
```

### 5.6. Atualizar a imagem

Depois de publicar uma nova tag no Docker Hub:

```powershell
kubectl set image deployment/marketplace-api marketplace-api=jardierb/marketplace-api:1.0.1
```

Acompanhar a atualização:

```powershell
kubectl rollout status deployment/marketplace-api
```

Desfazer a última atualização:

```powershell
kubectl rollout undo deployment/marketplace-api
```

---

## 6. Implantação utilizando manifests YAML

Nesta etapa, passamos a declarar os recursos em arquivos YAML, aplicando-os no namespace `marketplace`.

### 6.1. Organização dos arquivos

A estrutura utilizada para os manifests do módulo:

```text
kubernetes/
└── marketplace/
    ├── 00-namespace.yml
    ├── postgres.yml
    ├── artemis.yml
    └── marketplace-api.yml
```

### 6.2. Criar o namespace

```powershell
kubectl apply -f .\kubernetes\marketplace\00-namespace.yml
```

O namespace agrupa os recursos do módulo Marketplace e permite consultá-los de forma organizada.

### 6.3. Implantar o PostgreSQL

```powershell
kubectl apply -f .\kubernetes\marketplace\postgres.yml
```

O manifesto do PostgreSQL reúne os recursos necessários ao banco, incluindo armazenamento persistente (PVC), configuração de credenciais, Deployment e Service, conforme declarados no arquivo.

### 6.4. Implantar o ActiveMQ Artemis

```powershell
kubectl apply -f .\kubernetes\marketplace\artemis.yml
```

O manifesto declara os recursos do Artemis no namespace `marketplace`.

### 6.5. Implantar a Marketplace API

```powershell
kubectl apply -f .\kubernetes\marketplace\marketplace-api.yml
```

O manifesto declara os recursos necessários para executar a API no cluster, utilizando a imagem publicada no Docker Hub e as configurações de conexão com os serviços.

### 6.6. Sequência de implantação utilizada

Na raiz do projeto, os comandos executados foram:

```powershell
kubectl apply -f .\kubernetes\marketplace\00-namespace.yml

kubectl apply -f kubernetes/marketplace/postgres.yml

kubectl apply -f .\kubernetes\marketplace\artemis.yml

kubectl apply -f .\kubernetes\marketplace\marketplace-api.yml
```

> A imagem de arquitetura registra também os componentes Kafka e ZooKeeper no cluster. A sequência acima reproduz os comandos de aplicação dos manifests registrados nesta documentação; a organização e a aplicação específicas desses componentes poderão ser detalhadas em uma revisão posterior, com os arquivos correspondentes em mãos.

---

## 7. Consultas básicas do namespace

Com os manifests aplicados, estes comandos permitem acompanhar os recursos do namespace:

Listar os recursos:

```powershell
kubectl get all -n marketplace
```

Consultar os PersistentVolumeClaims:

```powershell
kubectl get pvc -n marketplace
```

Acompanhar os Pods em tempo real:

```powershell
kubectl get pods -n marketplace -w
```

Consultar os logs do Artemis:

```powershell
kubectl logs deployment/artemis -n marketplace
```

Consultar os logs anteriores do Kafka, quando houver reinicialização:

```powershell
kubectl logs deployment/kafka -n marketplace --previous
```

Listar os Pods identificados pelo label do Kafka:

```powershell
kubectl get pods -n marketplace -l app=kafka
```

Consultar os logs de um container específico:

```powershell
kubectl logs NOME_DO_POD -n marketplace -c NOME_DO_CONTAINER
```

Consultar detalhes de um Pod:

```powershell
kubectl describe pod NOME_DO_POD -n marketplace
```

Consultar eventos do namespace:

```powershell
kubectl get events -n marketplace --sort-by='.lastTimestamp'
```

### 7.1. Acessar o console web do Artemis

Para disponibilizar o console web localmente:

```powershell
kubectl port-forward service/artemis 8161:8161 -n marketplace
```

Com o comando em execução, acessar:

```text
http://localhost:8161
```

### 7.2. Encaminhar a porta da API

```powershell
kubectl port-forward service/marketplace-api 8081:8081 -n marketplace
```

Com o comando ativo, a API pode ser acessada localmente pela porta `8081`.

---

## 8. Situação atual e continuidade

Até esta versão, a documentação registra a preparação do ambiente, a execução manual com Docker e a implantação do módulo Marketplace por meio de manifests Kubernetes.

A arquitetura apresentada no início deste documento serve como referência visual do estágio atual do projeto.

**Próximas etapas da documentação:**

- Registrar os testes de conectividade entre a API e os serviços.
- Detalhar os testes funcionais e os procedimentos de diagnóstico.
- Documentar a configuração e a validação de health checks (liveness e readiness).
- Avançar na observabilidade, métricas, logs e tracing.
- Registrar os próximos experimentos de escalabilidade e resiliência.

Esses tópicos serão acrescentados conforme forem implementados e validados no projeto.

---

## 9. Referências oficiais

- Chocolatey: https://chocolatey.org/install
- Kubernetes — instalar kubectl no Windows: https://kubernetes.io/pt-br/docs/tasks/tools/install-kubectl-windows/
- Minikube — instalação e início: https://minikube.sigs.k8s.io/docs/start/
- Kubernetes — conceitos: https://kubernetes.io/docs/concepts/
- Kubernetes — referência do kubectl: https://kubernetes.io/docs/reference/kubectl/

---

**Projeto:** iFood — Marketplace API  
**Pasta:** `kubernetes/marketplace`  
**Formato:** Markdown
