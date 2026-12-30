# Sistema de Cadastro

[![Licença: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Programa para cadastrar pessoas com nome, idade e data de nascimento, com os dados salvos na própria máquina.

Status: projeto de estudo, para uso local.

## Funcionalidades

- Cadastrar, editar e excluir pessoas, com confirmação antes de excluir
- Lista de cadastros; clicando em uma pessoa, os dados dela voltam para os campos
- Pesquisa por nome
- Conferência dos campos antes de salvar: nome preenchido e idade entre 0 e 150

## Pré-requisitos

- Windows
- SDK do .NET 10
- MySQL local, com o banco de dados e as tabelas já criados. O repositório não traz essa criação pronta, e a conexão fica no código, podendo precisar de ajuste para a sua máquina.

## Como executar

```bash
git clone https://github.com/iammpedri1/Sistema-de-cadastro.git
cd Sistema-de-cadastro
dotnet run --project Telinha/Telinha.csproj
```

## Uso

Preencha nome, idade e data de nascimento de uma pessoa fictícia — por exemplo, "Maria Exemplo", 30 anos — e salve. Depois pesquise por "Maria" para encontrar o cadastro e clique nele na lista para trazer os dados de volta aos campos e editar.

## Contribuição

Sugestões e problemas podem ser abertos nas issues do repositório.

## Licença

Este projeto está sob a licença MIT — veja o arquivo [LICENSE](LICENSE).
