# API_PETSTORE
# Testes de API – PetStore

## 1. Descrição do projeto

Este projeto tem como objetivo realizar testes de API no módulo **Pet** da API PetStore, utilizando a ferramenta Postman.

Os testes verificam as funcionalidades de cadastro, consulta, atualização e exclusão de animais, avaliando se as respostas da API estão de acordo com o esperado.

## 2. Tecnologias utilizadas

- API PetStore (Swagger).
- Postman.
- JavaScript para criação das asserções dos testes.

## 3. URL base

`https://petstore.swagger.io/v2`

## 4. Casos de teste

| ID | Operação | Descrição |
|---|---|---|
| CT01 | POST /pet | Cadastrar um novo pet. |
| CT02 | GET /pet/{petId} | Consultar um pet pelo ID. |
| CT03 | PUT /pet | Atualizar os dados de um pet. |
| CT04 | GET /pet/{petId} | Consultar um pet inexistente. |
| CT05 | DELETE /pet/{petId} | Excluir um pet cadastrado. |
| CT06 | GET /pet/{petId} | Verificar se o pet excluído não pode mais ser encontrado. |

## 5. Resultados esperados

- CT01: A API deve retornar status 200 e os dados do pet cadastrado.
- CT02: A API deve retornar status 200 e as informações do pet.
- CT03: A API deve retornar status 200 e os dados atualizados.
- CT04: A API deve retornar um código de erro para o pet inexistente.
- CT05: A API deve confirmar a exclusão do pet.
- CT06: A API deve retornar um código de erro ao consultar o pet excluído.

## 6. Conclusão

A realização dos testes permitiu verificar as principais funcionalidades do módulo Pet da API PetStore. Foram utilizados diferentes métodos HTTP e scripts de teste para validar as respostas recebidas.

A atividade contribuiu para o aprendizado sobre testes de API, identificação de erros e validação de funcionalidades utilizando o Postman.
