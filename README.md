# Sistema de Cadastro

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

Programa para cadastrar pessoas com nome, idade e data de nascimento, com os dados salvos na própria máquina.

## Funcionalidades

- Cadastrar, editar e excluir pessoas
- Lista de cadastros e pesquisa por nome

## Como executar

Precisa de Windows, SDK do .NET 10 e MySQL local com o banco e as tabelas já criados; para outra conexão, defina a variável de ambiente `CADASTRO_CONEXAO`.

```bash
git clone https://github.com/iammpedri1/Sistema-de-cadastro.git
cd Sistema-de-cadastro
dotnet run --project Telinha/Telinha.csproj
```

## Uso

Cadastre "Maria Exemplo", 30 anos, nascida em 12/03/1996, e pesquise por "Maria" para encontrá-la na lista.

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
