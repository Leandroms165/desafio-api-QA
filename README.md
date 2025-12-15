# Desafio API QA – ServeRest

## Objetivo

Avaliar a capacidade de testar endpoints de uma API REST utilizando uma ferramenta de testes de API, aplicando conceitos de automação, validações e organização de cenários.

A API utilizada neste desafio é a **ServeRest**, uma API pública para testes.

URL base: [https://serverest.dev]

---

## Ferramenta Utilizada

* **Postman**
* Scripts em **JavaScript** para validações automatizadas
* Uso de **Environments** para reaproveitamento de dados (token, ids, baseUrl)

---

## Requisitos do Desafio

### 1. Ambiente de Teste

* Utilização da URL base: [https://serverest.dev]
* Ferramenta de testes escolhida: Postman

### 2. Levantamento de Cenários

Foi realizado o levantamento dos principais cenários que fazem sentido serem automatizados, priorizando:

* Fluxos críticos de negócio
* Cenários positivos e negativos
* Segurança (autenticação)
* Reaproveitamento de dados entre requisições

### 3. Cenários Automatizados

Foram escolhidos **2 cenários críticos** para cada funcionalidade, conforme solicitado.

#### Login

1. Login com credenciais válidas

   * Validação do status code 200
   * Geração do token de autenticação

2. Login com credenciais inválidas

   * Validação do status code 401
   * Validação da mensagem de erro

---

#### Usuários

1. Criar usuário com dados válidos

   * Validação do status code 201
   * Validação do retorno do id do usuário

2. Criar usuário com email já cadastrado

   * Validação do status code 400
   * Validação da mensagem de erro

---

#### Produtos

1. Cadastrar produto com token válido

   * Validação do status code 201
   * Validação do retorno do id do produto

2. Cadastrar produto sem token

   * Validação do status code 401
   * Validação da mensagem de erro

---

#### Carrinhos

1. Criar carrinho com produtos válidos

   * Validação do status code 201
   * Validação da quantidade total e preço total

2. Criar carrinho com produto inexistente

   * Validação do status code 400
   * Validação da mensagem de erro

---

## Estratégia de Automação

* Organização das requisições por funcionalidade (Login, Usuários, Produtos e Carrinhos)
* Uso de variáveis de ambiente para reaproveitamento de:

  * Token de autenticação
  * IDs de usuário
  * IDs de produto
* Encadeamento de requisições simulando fluxos reais da aplicação
* Scripts de testes para validação de status code e regras de negócio

---

## Estrutura do Projeto

```
desafio-api-QA/
├── README.md
└── postman/
    ├── ServeRest.postman_collection.json
    └── ServeEnvironment.postman_environment.json
```

---

## Execução dos Testes

1. Importar a collection no Postman
2. Importar o environment
3. Selecionar o environment `ServeEnvironment`
4. Executar as requisições ou a collection completa

---

