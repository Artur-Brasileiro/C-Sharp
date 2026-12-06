# Estudos de C# e .NET

O caderno do meu estudo de C#: cada pasta é um projeto pequeno que pratica um assunto, do
"Olá, mundo" no console até APIs REST com banco de dados. As pastas seguem mais ou menos a
ordem em que estudei.

## Fundamentos (console)

| Pasta | O que pratica |
|---|---|
| `HelloWorld` | O primeiro programa. |
| `TiposPrimitivos` | Tipos de dados e datas (`DateTime`). |
| `Operadores` | Contas e conversão entre tipos. |
| `Manipulando Valores` | Juntar textos e formatar moeda e porcentagem. |
| `Condicionais` | `if`, `else` e `switch`. |
| `IF Ternário` | O `if` numa linha só. |
| `Estruturas de Repetição` | `for`, `while` e `break` (tabuada). A pasta `- Copia` é uma cópia igual. |
| `Array e Listas` | Vetores (copiar, redimensionar) e `List`. |
| `Fila, Pilha, Dicionario` | `Queue`, `Stack` e `Dictionary`. |
| `Tuplas` | Tuplas e desconstrução, lendo dados de um arquivo. |
| `Tipos Especiais` | Tipos que aceitam nulo, tipos anônimos e métodos de extensão. |
| `Exceções com TryCatch` | Tratar erros ao ler arquivos. |
| `Serialização (JSON)` | Gravar e ler uma lista de vendas em JSON (Newtonsoft.Json). |

## Orientação a objetos

| Pasta | O que pratica |
|---|---|
| `Classes` | A primeira classe (`Pessoa`). |
| `Propriedades` | Propriedades, construtores e um curso com lista de alunos. |
| `Classe Math` | Uma calculadora com a classe `Math` (potência, trigonometria, raiz). |
| `POO na Prática` | Abstração, encapsulamento, herança e polimorfismo (pessoa, aluno, professor, conta corrente). |
| `Continuação POO` | Classes abstratas e interfaces. |

## APIs e banco de dados

| Pasta | O que pratica |
|---|---|
| `API Pessoa` | Minimal API com um endereço `GET /person` e Swagger. |
| `Modulo API` | API com controller (`api/usuario`): data e hora atual, apresentação. |
| `Entity Framework` | Minimal API com cadastro de estudantes (criar, ler, alterar, apagar) no SQL Server. |
| `Entity Framework 2` | API REST organizada em controllers, services e DTOs: livros e autores no SQL Server. |
| `Projeto MVC` | Agenda de contatos com páginas (ASP.NET Core MVC) e SQL Server. |
| `Projeto Estágio` | Primeira versão da API de gastos da família, que virou o repositório [Gerenciamento-Familiar](https://github.com/Artur-Brasileiro/Gerenciamento-Familiar). |

## Como rodar

Precisa do [.NET 9 SDK](https://dotnet.microsoft.com/download). Em qualquer pasta:

```bash
cd "POO na Prática"
dotnet run
```

Os projetos com banco (`Entity Framework`, `Entity Framework 2`, `Projeto MVC`,
`Projeto Estágio`) precisam de um SQL Server (o Express serve). Troque a conexão no
`appsettings.json` (no `Entity Framework`, fica em `ApiCrud/Data/AppDbContext.cs`), que
hoje aponta para o servidor do meu computador, e crie as tabelas:

```bash
dotnet tool install --global dotnet-ef   # só na primeira vez
dotnet ef database update
dotnet run
```

As APIs abrem a página do Swagger em `/swagger`, onde dá para testar cada endereço.
