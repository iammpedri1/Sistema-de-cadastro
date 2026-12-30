# Sistema de Cadastro

Programa para cadastrar pessoas com nome, idade e data de nascimento, com os dados salvos na própria máquina.

[![Licença: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Funcionalidades

- Cadastrar, editar e excluir pessoas, com confirmação antes de excluir
- Lista de cadastros; clicando em uma pessoa, os dados dela voltam para os campos
- Pesquisa por nome
- Conferência dos campos antes de salvar: nome preenchido e idade entre 0 e 150

## Pré-requisitos

- Windows
- SDK do .NET 10
- MySQL local, com o banco de dados e as tabelas já criados. O repositório não traz essa criação pronta. A conexão padrão é com o MySQL local; para usar outra, defina a variável de ambiente `CADASTRO_CONEXAO` com a sua conexão.

## Como executar

```bash
git clone https://github.com/iammpedri1/Sistema-de-cadastro.git
cd Sistema-de-cadastro
dotnet run --project Telinha/Telinha.csproj
```

## Uso

Um cadastro de exemplo: "Maria Exemplo", 30 anos, nascida em 12/03/1996. Pesquisando por "Maria", esse cadastro aparece na lista e, ao clicar nele, os dados voltam para os campos.

## Licença

Este projeto está sob a licença MIT — veja o arquivo [LICENSE](LICENSE).
