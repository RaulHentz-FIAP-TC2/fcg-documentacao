# Tech Challenge Fase 2 - Descritivo do fluxo técnico e regras de negócio

## Aplicações


**apl-usuarios-fcg**: aplicação de usuários que será responsável por CRUD de usuarios e autenticação via JWT

**apl-catalogo-jogos-fcg**: aplicação que será responsável pelo CRUD de jogos, checar validade de TOKEN JWT, início de processo de compra e adicionar jogos à biblioteca do usuário

**apl-pagamentos-fcg**: responsável pelo processo de simulação de pagamento

**apl-notificacoes-fcg**: responsável pelo envio de notificações para o usuário

------------------------------------------------------------------------

# 1. APL-USUARIOS-FCG

Regras e fluxo de autenticação de usuário

``` text
A aplicação terá um endpoint de login, onde fará a autenticação do usuario e criar um token JWT e vai inserir esse token numa base redis com as chaves login e o token.
```

Regras e fluxo para o CRUD do usuário

``` text
A aplicação deverá fazer a autenticação do usuário via token JWT para todos os endpoints.
A aplicação deverá ter 4 endpoints: 1 - criar usuario / 2 - alterar dados usuario / 3 - listar usuarios / 4 - deletar usuario

Para manusear CRUD de usuario, devemos seguir algumas regras:

1 - Devemos ter dois tipos de usuario
    1 = Usuario ADM - Tem acesso a tudo
    2 = Usuario comum - Tem acesso a apenas cadastrar usuario.

2 - Os campos serão: Nome, E-mail e Senha 

3 - Validação e e-mail, ou seja, é permitido usuário valido.

4 - Senhas devem ter pelo menos 8 caracteres, 1 letra maiuscula, 1 letra minuscula e 1 caractere especial

5 - Devemos inserir e atualizar esses dados via mongoDB e o token no REDIS.

6 - Ao final de cada processamento no CRUD, a aplicaçãpo deverá postar uma mensagem na fila do RABBITMQ para que a aplicação de notificações (apl-notificacoes) consuma e faça a notificação para o usuario.
```
------------------------------------------------------------------------

# 2. APL-CATALOGO-JOGOS-FCG

Regras e fluxo de catalogo de jogos

``` text
A aplicação terá endpoints para CRUD de jogos, para iniciar fluxo de compra e ter a funcionalidade para adicionar jogos à biblioteca
```

Regras e fluxo para o CRUD do jogos

``` text
A aplicação deverá fazer a autenticação do usuário via token JWT para todos os endpoints.
A aplicação deverá ter 4 endpoints: 1 - criar jogo / 2 - alterar dados jogo / 3 - listar jogos / 4 - deletar jogos

Para manusear CRUD de jogos, devemos seguir algumas regras:

1 - Apenas usuários do tipo 1 (adm) poderão ter acesso e processamento no CRUD de jogos. Para saber o tipo de usuário, o mesmo deverá ser autenticado pela api de usuarios. A Api de catalogo jogos deverá ler o redis buscando esse token.
    
2 - Os campos serão: Nome, Gênero, Preço

3 - preço é obrigatório.

```

Regras e fluxo para Iniciar fluxo de compra

``` text
Para iniciar o fluxo de compra, devemos adicionar, o idusuario, o idJogo, nome do jogo (não obrigatório), e o preçoPago que está sendo pago.

Ao receber essas informações a aplicação deverá validar se idusuario é o mesmo que está autenticado, se o jogo existe e se o preçoPago é maior que zero.

Ao terminar a validação, a aplicação deverá enviar esses dados para a fila RabbitMQ para que a aplicação de pagamentos possa processar esse pagamento.

```

Regras e fluxo para incluir o jogo na biblioteca do usuario

``` text
Ao processar o pagamento, a api de pagamentos vai inserir o resultado em uma fila Rabbit. A aplicação de catalogo deverá consumir essa fila e se o pagamento for válido, inserir essas informações no mongoDB na collection de biblioteca.

```

------------------------------------------------------------------------

# 3. APL-PAGAMENTOS-FCG

Regras e fluxo de PAGAMENTOS

``` text
A aplicação de pagamentos será responsável por consumir mensagens da fila de pagamento para processar. Ao finalilzar o pagamento, deverá postar uma mensagem na fila de notificações para que a api apl-notificacoes envie a notificação para o usuario final.

A aplicação vai ter um consumer que vai processar as mensagens que chegam na fila de pagamentos. Ao receber essa mensagem, a api vai validar o pagamento e postar o resultado na fila de notificações.
```

------------------------------------------------------------------------

# 3. APL-NOTIFICACOES-FCG

Regras e fluxo de NOTIFICAcOES

``` text
Esta aplicação vai ser basicamente um consumer que irá ler a fila de notificacoes para checar qual tipo de notificação para enviar por e-mail.

Essa mensagem deverá conter as informações de e-mail do usuario, nome do usuario, tipo de notificacao.

Ao receber essas informações, deverá preparar um e-mail e enviar a mensagem.

```

------------------------------------------------------------------------

# 2. Regras em geral

## Base de dados

-   MongoDB - Todas as aplicações acessam o mesmo server em suas respectivas collections 
-   Redis - Servirá para armazenar token de autenticação

## Filas RabbitMQ

-   UserCreatedEvent - usada para notificar sobre os CRUDs de usuario
-   OrderPlacedEvent - usada para iniciar o processo de pagamento
-   PaymentProcessedEvent - Resultado do processo de pagamento - usada para notificar e adicionar jogos a biblioteca

## Orquestração Kubernetes

- Os manifestos devem estar em uma pasta /k8s na raiz do projeto de cada repositório.
- É obrigatório o uso de ConfigMaps para armazenar configurações não sensíveis (ex.: nome de filas/tópicos, URLs de serviços).
- É obrigatório o uso de Secrets para armazenar dados sensíveis (ex.: connection strings de banco de dados, chaves de API).

Cada serviço possuirá:

-   deployment.yml
-   service.yml
-   configmap.yml
-   secret.yml

Todos os Services internos serão do tipo ClusterIP.

Comunicação:

``` text
mongodb:27017
rabbitmq:5672
redis:6379
users-api:80
catalog-api:80
```

Para testes externos:

``` bash
kubectl port-forward service/users-api 8081:80
kubectl port-forward service/catalog-api 8082:80
```


## Docker

Cada API deverá possuir:

-   Dockerfile próprio
-   Multi-stage build

Conceitos:

``` text
Dockerfile
    Empacota a aplicação

docker-compose.yml
    Sobe toda a infraestrutura local

Kubernetes YAML
    Realiza o deploy no cluster
```

MongoDB, RabbitMQ e Redis utilizarão imagens oficiais.

------------------------------------------------------------------------

## Docker Compose

No repositório de infraestrutura criar um docker-compose contendo:

-   UsersAPI
-   CatalogAPI
-   PaymentsAPI
-   NotificationsAPI
-   MongoDB
-   RabbitMQ
-   Redis (caso utilizado)

Execução:

``` bash
docker compose up --build
```

## ConfigMap e Secret

ConfigMap:

-   RabbitMQ Host
-   RabbitMQ Port
-   Mongo Database
-   Nome das filas
-   ASPNETCORE_ENVIRONMENT

Secret:

-   Connection String MongoDB
-   Usuário RabbitMQ
-   Senha RabbitMQ
-   JWT Secret Key

O Dockerfile não deve conter configurações sensíveis.

------------------------------------------------------------------------

Este documento representa o planejamento e regras de negócio das aplicações.
