# Sistema de Cadastro

Programa desktop em C# com Windows Forms para cadastrar pessoas (nome, idade e data de nascimento), salvando os dados em um banco MySQL.

## O que ele faz

- Cadastra, edita e exclui registros, com confirmação antes de excluir
- Mostra os registros em uma tabela; clicando em uma linha, os dados voltam para os campos para editar
- Pesquisa registros pelo nome
- Valida os campos: nome preenchido e idade sendo um número inteiro entre 0 e 150
- Botão Cancelar limpa os campos e recarrega a tabela

## Tecnologias

- C# com .NET 10 (`net10.0-windows`) e Windows Forms
- MySQL, com o pacote `MySql.Data`

A solução `Telinha.slnx` tem dois projetos: `Telinha`, que é o sistema de cadastro, e `form1`, um formulário vazio.

## Como rodar

Precisa de Windows, do Visual Studio com suporte a desenvolvimento para desktop .NET e de um MySQL rodando na sua máquina. O repositório não traz o script do banco, então crie o banco e a tabela antes de abrir o programa, por exemplo:

```sql
CREATE DATABASE CadastroPessoal;
USE CadastroPessoal;
CREATE TABLE dados (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100),
    dataNascimento DATE,
    idade INT
);
```

Depois:

1. A conexão com o banco está direto no código, em `Telinha/Form1.cs`, apontando para o MySQL local. Se o seu usuário ou senha forem diferentes, ajuste lá e não publique credenciais reais.
2. Abra `Telinha.slnx` no Visual Studio e execute o projeto `Telinha`.
