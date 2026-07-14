# Manual de Testes, Deploy e Operacao - TC2 FiapCloudGames

## Sumario

1. [Testes via Docker Compose + Swagger](#1-testes-via-docker-compose--swagger)
2. [Deploy no Kubernetes local](#4-deploy-no-kubernetes-local)

---

## 1. Testes via Docker Compose + Swagger

### 1.1 Subir o ambiente completo

```bash
cd /Users/raulhentz/Documents/Projetos/FIAP/TC2/fcg-infra
docker compose up --build
```

Aguarde ate que todos os containers estejam rodando. Verifique com:

```bash
docker compose ps
```

Voce deve ver 7 containers: `fcg-mongodb`, `fcg-rabbitmq`, `fcg-redis`, `fcg-users-api`, `fcg-catalog-api`, `fcg-payments-api`, `fcg-notifications-api`.

### 1.2 URLs do Swagger

| Servico | URL Swagger | Porta |
|---------|-------------|-------|
| UsersAPI | http://localhost:8081/swagger | 8081 |
| CatalogAPI | http://localhost:8082/swagger | 8082 |
| PaymentsAPI | http://localhost:8083/swagger | 8083 |
| NotificationsAPI | http://localhost:8084/swagger | 8084 |

### 1.3 Fluxo completo de teste passo a passo

#### Passo 1: Criar usuario administrador

Abra o Swagger da UsersAPI em `http://localhost:8081/swagger`.

Execute `POST /api/usuarios/registro` com o body:

```json
{
  "nome": "Admin Teste",
  "email": "admin@fcg.com",
  "senha": "Senha@123"
}
```

> **Nota:** O endpoint `/registro` sempre cria usuario do tipo Comum. Para criar um admin, voce precisara usar o endpoint `POST /api/usuarios` autenticado como admin. Como nao ha admin inicial, voce pode inserir diretamente no MongoDB (veja secao 2) ou ajustar temporariamente o tipo do usuario no banco.

**Alternativa rapida para criar o primeiro admin via MongoDB:**

```bash
docker exec -it fcg-mongodb mongosh
```

```javascript
use fcg-usuarios-db
db.usuarios.updateOne(
  { "Email.Endereco": "admin@fcg.com" },
  { $set: { "Tipo": 1 } }
)
```

> O valor `1` corresponde ao enum `Administrador`. Apos isso, o login retornara um token com role `Administrador`.

#### Passo 2: Verificar notificacao de boas-vindas

Imediatamente apos o cadastro, verifique os logs do NotificationsAPI:

```bash
docker logs fcg-notifications-api --tail 20
```

Voce deve ver uma mensagem simulando o envio de email de boas-vindas, algo como:
```
[INF] Enviando e-mail para admin@fcg.com - Assunto: Bem-vindo a FCG!
```

#### Passo 3: Fazer login e obter token JWT

No Swagger da UsersAPI, execute `POST /api/autenticacao/login`:

```json
{
  "email": "admin@fcg.com",
  "senha": "Senha@123"
}
```

Copie o `token` retornado na response.

#### Passo 4: Configurar autenticacao no Swagger do CatalogAPI

Abra `http://localhost:8082/swagger`. Clique no botao **Authorize** (cadeado) no topo da pagina.

No campo `Value`, digite:

```
Bearer <seu-token-aqui>
```

Clique em **Authorize** e depois **Close**.

#### Passo 5: Criar um jogo (requer admin)

No Swagger do CatalogAPI, execute `POST /api/jogos`:

```json
{
  "nome": "Cyber Racer 2077",
  "genero": "Corrida",
  "preco": 59.90
}
```

A response deve retornar `201 Created` com o jogo criado (incluindo o `id`). Copie o `id` do jogo.

#### Passo 6: Criar usuario comum para compra

Volte ao Swagger da UsersAPI. Execute `POST /api/usuarios/registro`:

```json
{
  "nome": "Jogador Teste",
  "email": "jogador@fcg.com",
  "senha": "Senha@123"
}
```

Faca login com esse usuario (`POST /api/autenticacao/login`) e copie o token.

#### Passo 7: Iniciar compra do jogo

No Swagger do CatalogAPI, atualize o **Authorize** com o token do usuario comum.

Execute `POST /api/compras`:

```json
{
  "usuarioId": "<id-do-usuario-comum>",
  "jogoId": "<id-do-jogo>",
  "nomeJogo": "Cyber Racer 2077",
  "precoPago": 59.90
}
```

> O `usuarioId` deve ser o ID retornado no cadastro do usuario. Voce pode obter via `GET /api/usuarios` (autenticado como admin).

A response deve retornar `200 OK` ou `202 Accepted` com o pedido criado.

#### Passo 8: Verificar processamento do pagamento

Verifique os logs do PaymentsAPI:

```bash
docker logs fcg-payments-api --tail 20
```

Voce deve ver logs indicando o processamento do pagamento (aprovado ou rejeitado).

#### Passo 9: Verificar biblioteca do usuario

Se o pagamento foi aprovado, o jogo deve ter sido adicionado a biblioteca. No Swagger do CatalogAPI (autenticado como o usuario comum):

Execute `GET /api/biblioteca/{usuarioId}`.

O jogo deve aparecer na lista.

#### Passo 10: Verificar notificacao de compra

```bash
docker logs fcg-notifications-api --tail 20
```

Se aprovado, voce deve ver:
```
[INF] Enviando e-mail para jogador@fcg.com - Assunto: Compra confirmada!
```

### 1.4 Verificar health checks

```bash
curl http://localhost:8081/health/ready
curl http://localhost:8081/health/live
curl http://localhost:8082/health/ready
curl http://localhost:8082/health/live
curl http://localhost:8083/health/ready
curl http://localhost:8083/health/live
curl http://localhost:8084/health/ready
curl http://localhost:8084/health/live
```

Todos devem retornar `Healthy`.

### 1.5 Parar o ambiente

```bash
cd /Users/raulhentz/Documents/Projetos/FIAP/TC2/fcg-infra
docker compose down
```

Para apagar os volumes (limpar dados):

```bash
docker compose down -v
```

---

## 2. Deploy no Kubernetes local

### 2.1 Pre-requisitos

#### Instalar Docker Desktop

Se ainda nao tem, baixe em: https://www.docker.com/products/docker-desktop/

#### Opcao A: Habilitar Kubernetes no Docker Desktop (mais simples)

1. Abra Docker Desktop
2. Va em **Settings** > **Kubernetes**
3. Marque **Enable Kubernetes**
4. Clique em **Apply & Restart**
5. Aguarde o indicador verde "Kubernetes is running"

#### Opcao B: Usar Minikube (alternativa)

```bash
brew install minikube
minikube start --driver=docker --memory=4096 --cpus=4
```

#### Instalar kubectl (se nao tiver)

```bash
brew install kubectl
```

Verificar instalacao:

```bash
kubectl version --client
kubectl cluster-info
```

### 2.2 Construir as imagens Docker

O Kubernetes local precisa das imagens construidas localmente. Os nomes das imagens devem bater com os definidos nos `deployment.yml`.

```bash
cd /pasta-do-projeto

# Construir imagem da UsersAPI
docker build -t apl-usuarios-fcg:v2 -f apl-usuarios-fcg/Dockerfile apl-usuarios-fcg/Apps

# Construir imagem da CatalogAPI
docker build -t catalog-api:v2 -f apl-catalogo-jogos-fcg/Dockerfile apl-catalogo-jogos-fcg/Apps

# Construir imagem da PaymentsAPI
docker build -t fcg-payments-api:v2 -f apl-pagamentos-fcg/Dockerfile apl-pagamentos-fcg/Apps

# Construir imagem da NotificationsAPI
docker build -t notifications-api:v2 -f apl-notificacoes-fcg/Dockerfile apl-notificacoes-fcg/Apps
```

> **Se estiver usando Minikube**, rode antes de cada build:
> ```bash
> eval $(minikube docker-env)
> ```
> Isso faz o Docker local construir dentro do ambiente do Minikube.

### 4.3 Deploy da infraestrutura e APIs

Execute os comandos na ordem abaixo:

```bash
# 1. Criar namespace
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/fcg-infra/k8s/namespace.yml

# 2. Deploy infraestrutura
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/fcg-infra/k8s/mongodb/
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/fcg-infra/k8s/rabbitmq/
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/fcg-infra/k8s/redis/

# 3. Aguardar infraestrutura ficar pronta
kubectl wait -n fcg --for=condition=Available deployment/mongodb --timeout=180s
kubectl wait -n fcg --for=condition=Available deployment/rabbitmq --timeout=180s
kubectl wait -n fcg --for=condition=Available deployment/redis --timeout=180s

# 4. Deploy das APIs
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/apl-usuarios-fcg/k8s/
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/apl-catalogo-jogos-fcg/k8s/
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/apl-pagamentos-fcg/k8s/
kubectl apply -f /Users/raulhentz/Documents/Projetos/FIAP/TC2/apl-notificacoes-fcg/k8s/
```

### 4.4 Verificar status dos pods

```bash
# Ver todos os pods no namespace fcg
kubectl get pods -n fcg

# Ver detalhes de um pod com problema
kubectl describe pod <nome-do-pod> -n fcg

# Ver logs de um pod
kubectl logs <nome-do-pod> -n fcg

# Ver logs em tempo real
kubectl logs -f <nome-do-pod> -n fcg
```

Todos os pods devem estar com status `Running` e `READY 1/1`.

### 4.5 Acessar as APIs via port-forward

Como os Services sao `ClusterIP` (sem exposicao externa), use `port-forward` para acessar localmente:

```bash
# Terminal 1 - UsersAPI
kubectl port-forward -n fcg service/users-api 8081:80

# Terminal 2 - CatalogAPI
kubectl port-forward -n fcg service/catalog-api 8082:80

# Terminal 3 - RabbitMQ Management (opcional)
kubectl port-forward -n fcg service/rabbitmq 15672:15672

# Terminal 4 - MongoDB (opcional)
kubectl port-forward -n fcg svc/mongodb 27017:27017

# Terminal 5 - Redis
kubectl port-forward -n fcg svc/redis 6379:6379
```

Agora acesse:
- UsersAPI Swagger: http://localhost:8081/swagger
- CatalogAPI Swagger: http://localhost:8082/swagger
- RabbitMQ UI: http://localhost:15672

Siga o mesmo fluxo de teste descrito na secao 1.3.

### 4.6 Acompanhar logs das APIs no cluster

```bash
# Logs de todas as APIs simultaneamente
kubectl logs -n fcg -l app=users-api --tail=50
kubectl logs -n fcg -l app=catalog-api --tail=50
kubectl logs -n fcg -l app=payments-api --tail=50
kubectl logs -n fcg -l app=notifications-api --tail=50
```

### 4.7 Derrubar o ambiente

Execute o comando abaixo:

```bash
kubectl delete namespace fcg
```

> Isso remove todos os recursos (pods, services, configmaps, secrets, deployments) do namespace `fcg`.

---

## Referencia rapida de comandos

### Docker Compose

```bash
# Subir tudo
cd fcg-infra && docker compose up --build

# Subir em background
docker compose up --build -d

# Ver logs
docker compose logs -f users-api
docker compose logs -f notifications-api

# Parar
docker compose down

# Parar e limpar volumes
docker compose down -v
```

### Kubernetes

```bash

# Status dos pods
kubectl get pods -n fcg

# Logs
kubectl logs -n fcg -l app=users-api -f

# Port-forward
kubectl port-forward -n fcg svc/users-api 8081:80
kubectl port-forward -n fcg svc/catalog-api 8082:80
kubectl port-forward -n fcg svc/rabbitmq 15672:15672

# Reiniciar um deployment
kubectl rollout restart deployment/users-api -n fcg

# Derrubar tudo
kubectl delete namespace fcg
```

### MongoDB

```bash
# Conectar
mongosh "mongodb://localhost:27017"

# Listar databases
show dbs

# Ver dados
use fcg-usuarios-db
db.usuarios.find().pretty()
```

### Redis

```bash
# Conectar
redis-cli

# Ver tokens
KEYS jwt:*
GET jwt:admin@fcg.com
```
