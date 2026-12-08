# API REST versionada com Spring Boot e JWT

Montei esta API para praticar como evoluir um contrato HTTP sem retirar a versão anterior. O exemplo principal é o cadastro de pessoas. A primeira versão lista os registros em um array. A segunda acrescenta filtro por nome e devolve uma resposta paginada com metadados e links HATEOAS.

O projeto também inclui um cadastro de livros e operações de upload e download de arquivos.

## Executar localmente

Use Java 11 e Maven 3. O perfil padrão usa H2 em memória e carrega registros de exemplo a partir de [schema.sql](src/main/resources/schema.sql). Reiniciar a aplicação reinicia esses dados.

```sh
mvn spring-boot:run
```

A API fica em `http://localhost:8080`. Explore os endpoints pelo [Swagger UI](http://localhost:8080/swagger-ui/index.html) ou importe a [coleção Postman](collections/Person.postman_collection.json).

## Testar autenticação e versionamento

1. No Postman, configure `baseUrl` como `http://localhost:8080` e execute **auth user**. A requisição chama `POST /auth/signin` com as credenciais de demonstração da coleção e salva o campo `token` na variável `bearer_token`.
2. Passe esse token em `Authorization: Bearer <token>` ao acessar as rotas `/api/**`.
3. Compare as duas listagens. Use um nome existente nos dados do lab para observar o filtro da v2.

```sh
API_URL=http://localhost:8080
TOKEN='cole-aqui-o-token-retornado-pela-api'

curl -fsS -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/persons?page=0&limit=2"

curl -fsS -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/persons/v2?firstName=a&page=0&limit=2"
```

| Rota | O que observar |
| --- | --- |
| `GET /api/persons` | Array de pessoas, com links para os registros. |
| `GET /api/persons/v2` | Resposta paginada, com filtro obrigatório `firstName` e links HATEOAS. |
| `GET /api/books` | Listagem do segundo cadastro usado no lab. |
| `POST /api/file/uploadFile` | Upload de arquivo para o diretório configurado na aplicação. |

A coleção, o banco em memória e a configuração de segurança são de demonstração. Antes de executar fora de um ambiente de laboratório, revise as contas iniciais, o segredo de assinatura JWT e a exposição do console H2.

## Build e contêiner

```sh
mvn package
docker build -t person-api:local .
docker run --rm -p 127.0.0.1:8080:8080 person-api:local
```

O [workflow do GitHub Actions](.github/workflows/build.yml) registra um exemplo de pipeline com Maven, Docker Hub e Amazon ECS. A etapa de ECS depende de credenciais e de recursos configurados no destino. Para explorar a API, basta a execução local acima.
