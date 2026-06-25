# Desafio de Automacao de Testes de API - Postman

Projeto de automacao de testes de API com Postman para o desafio de CRUD de usuarios, com execucao em pipeline GitHub Actions e publicacao de relatorios como artefato.

## Status de Conformidade com o Desafio

- Ferramenta de testes: Postman
- Automacao de API: implementada
- Endpoints de usuarios (listar, criar, buscar por id, atualizar, excluir): cobertos
- Autenticacao JWT: coberta (login e reutilizacao de token)
- Rate limit (100 req/min): respeitado com delay de 700ms entre requests na execucao
- CI pipeline: implementada em GitHub Actions
- Relatorios na pipeline: JUnit XML e JSON publicados como artefatos
- Documentacao de execucao e casos cobertos: presente neste README

## Observacao sobre endpoints

O enunciado cita endpoints no formato /users.
A API sugerida ServeRest expoe os endpoints equivalentes em portugues:

- GET /usuarios
- POST /usuarios
- GET /usuarios/{id}
- PUT /usuarios/{id}
- DELETE /usuarios/{id}
- POST /login (para JWT)

## Estrutura do Projeto

- .github/workflows/api-tests.yml
- collections/ServeRest-Automacao-API.postman_collection.json
- environments/ServeRest-QA.postman_environment.json
- README.md

## Casos de Teste Implementados

### Autenticacao

1. POST /login - sucesso
2. POST /login - credenciais invalidas

### CRUD de usuarios

1. GET /usuarios - listar
2. POST /usuarios - criar com sucesso
3. POST /usuarios - campos obrigatorios ausentes
4. GET /usuarios/{id} - sucesso
5. GET /usuarios/{id} - nao encontrado
6. PUT /usuarios/{id} - sucesso
7. PUT /usuarios/{id} - id inexistente
8. DELETE /usuarios/{id} - sucesso
9. DELETE /usuarios/{id} - nao encontrado

## Cobertura dos requisitos do payload de criacao

No teste de criacao de usuario e validado o envio dos campos obrigatorios:

- nome (string)
- email (string)
- password (string)
- administrador (string)

Existe tambem teste negativo com body vazio para validar resposta de erro quando campos obrigatorios nao sao enviados.

## Como Executar Localmente

### 1) Pre-requisitos

- Node.js 18+
- npm
- Postman CLI

### 2) Instalar Postman CLI

```bash
npm install -g @postman/cli
postman --version
```

### 3) Executar a colecao

```bash
postman collection run collections/ServeRest-Automacao-API.postman_collection.json \
  -e environments/ServeRest-QA.postman_environment.json \
  --reporters cli,junit,json \
  --reporter-junit-export reports/junit-results.xml \
  --reporter-json-export reports/results.json \
  --delay-request 700
```

## Pipeline CI (GitHub Actions)

Workflow: .github/workflows/api-tests.yml

O pipeline executa:

1. Checkout do repositorio
2. Setup Node.js
3. Instalacao do Postman CLI
4. Execucao da colecao local com environment local
5. Geracao de relatorios JUnit e JSON
6. Upload da pasta reports/ como artefato (sempre, inclusive em falha)

## Artefatos gerados

- reports/junit-results.xml
- reports/results.json

No GitHub Actions, os arquivos ficam disponiveis no artefato api-test-results.

## Detalhes tecnicos relevantes

- Token JWT e capturado automaticamente no login de sucesso e reutilizado nos requests autenticados.
- IDs e emails de teste sao dinamicos para evitar conflito entre execucoes.
- Delay de 700ms entre requests para manter margem segura frente ao limite de 100 requisicoes por minuto.
