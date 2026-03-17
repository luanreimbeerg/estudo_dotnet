# Guia de Estudo C# e .NET

Este guia contém um resumo completo de C#, .NET, ASP.NET, POO e boas práticas de programação.

---

# 1. Estrutura da Linguagem

## Namespace
Agrupa classes e códigos relacionados, evitando conflitos de nomes.

```csharp
namespace MinhaAplicacao.Carros
{
    class Carro
    {
    }
}
```

## Classes
Por padrão, uma classe é `internal`.  
Usada para modelar objetos, agrupando propriedades e métodos.

```csharp
class Carro
{
    public string Modelo { get; set; }
}
```

Criando um objeto:

```csharp
Carro carro = new Carro();
carro.Modelo = "Fusca";
```

---

## Funções (Métodos)

Executam ações ou retornam valores. Podem receber parâmetros.

```csharp
public int Somar(int a, int b)
{
    return a + b;
}
```

Uso:

```csharp
int resultado = Somar(2, 3);
```

---

# Modificadores de Acesso

| Modificador | Acesso |
|---|---|
| public | Qualquer lugar |
| internal | Apenas no mesmo projeto |
| private | Apenas dentro da própria classe |
| protected | Classe e classes herdadas |

Exemplos:

```csharp
public class Carro { }

internal class Motor { }

class Carro
{
    private int velocidade;
}

class Veiculo
{
    protected int velocidade;
}
```

---

# Static

Não depende de instância da classe.

```csharp
class Calculadora
{
    public static int Somar(int a, int b)
    {
        return a + b;
    }
}
```

Uso:

```csharp
int resultado = Calculadora.Somar(5, 3);
```

---

# Debug

Permite pausar a execução e analisar valores.

Ferramentas comuns:

- Breakpoints
- Passo a passo
- Inspeção de variáveis

Exemplo:

```csharp
int numero = 10; // Coloque um breakpoint aqui
```

---

# 2. Tipos de Dados

## Inteiros

```csharp
int numero = 7;
long numeroGrande = 1000000;
uint numeroPositivo = 10; // não aceita negativos
```

## Decimais / Flutuantes

```csharp
double valor = 3.14;
float valorFloat = 3.14f;
decimal dinheiro = 3.14m; // usado para valores financeiros
```

## Booleano

```csharp
bool ativo = true;
bool finalizado = false;
```

## Texto

```csharp
char letra = 'A';
string mensagem = "Olá mundo";
```

## Data e Hora

```csharp
DateOnly dia = new DateOnly(2024, 5, 10);
```

## Object

```csharp
object meuObjeto = new Carro();
```

## Null

```csharp
int? numero = null;
```

---

# 3. Enum

Representa um conjunto de valores nomeados.

```csharp
enum NivelDificuldade
{
    Baixo = 1,
    Medio = 2,
    Alto = 3
}
```

Uso:

```csharp
NivelDificuldade nivel = NivelDificuldade.Medio;
```

---

# 4. Coleções de Dados

## Array

```csharp
int[] numeros = new int[5];
numeros[0] = 10;
numeros[1] = 20;
```

## List

```csharp
List<string> nomes = new List<string>();

nomes.Add("João");
nomes.Remove("João");

int total = nomes.Count;

nomes.First();
nomes.Last();

nomes.Clear();
```

## Dictionary

```csharp
Dictionary<int, string> usuarios = new Dictionary<int, string>();

usuarios.Add(1, "Pedro");
usuarios.Add(2, "Maria");
```

## HashSet

```csharp
HashSet<int> numerosUnicos = new HashSet<int>();

numerosUnicos.Add(1);
numerosUnicos.Add(1); // ignorado, não adiciona duplicado
```

---

# 5. Estruturas de Controle

## If / Else

```csharp
int idade = 18;

if (idade >= 18)
{
    Console.WriteLine("Maior de idade");
}
else
{
    Console.WriteLine("Menor de idade");
}
```

## Operadores

Comparação:

```
>
<
>=
<=
==
!=
```

Tipos:

```
is
is not
```

## Ternário

```csharp
string tipo = idade >= 18 ? "Adulto" : "Menor";
```

## Switch

```csharp
int dia = 1;

switch (dia)
{
    case 1:
        Console.WriteLine("Domingo");
        break;

    case 2:
        Console.WriteLine("Segunda");
        break;

    default:
        Console.WriteLine("Outro dia");
        break;
}
```

---

# 6. Loops

## For

```csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}
```

## Foreach

```csharp
foreach (var nome in nomes)
{
    Console.WriteLine(nome);
}
```

## While

```csharp
int i = 0;

while (i < 5)
{
    Console.WriteLine(i);
    i++;
}
```

## Do While

```csharp
int i = 0;

do
{
    Console.WriteLine(i);
    i++;
}
while (i < 5);
```

Controle de loop:

```
break    // interrompe o loop
continue // pula para próxima iteração
return   // encerra função e retorna valor
```

---

# 7. Programação Orientada a Objetos (POO)

## Model

```csharp
class Carro
{
    public string Modelo { get; set; }
}
```

## Herança

```csharp
class Veiculo { }

class Carro : Veiculo { }
```

## Abstract

```csharp
abstract class Animal
{
    public abstract void EmitirSom();
}
```

## Override

```csharp
public override void EmitirSom()
{
    Console.WriteLine("Latindo");
}
```

## Virtual

```csharp
public virtual void Andar() { }
```

## Sealed

```csharp
sealed class Sistema { }
```

---

# 8. .NET

- **C#** → Linguagem open source  
- **.NET** → Plataforma com várias bibliotecas

Recursos:

- Código assíncrono
- Lambdas
- Garbage Collector
- LINQ

Versões:

- Versões **pares são LTS (Long Term Support)**

Exemplo Lambda:

```csharp
var pares = numeros.Where(x => x % 2 == 0);
```

---

# 9. API

## JSON

```json
{
  "nome": "João",
  "idade": 25
}
```

## REST / RESTful

API que segue padrões REST.

- Stateless → cada requisição é independente
- CRUD → Create, Read, Update, Delete

---

# 10. ASP.NET

## Estrutura

- **Program.cs** → configuração inicial do projeto
- **appsettings.json** → variáveis de ambiente, URLs, chaves
- **Controller** → classes com endpoints da API
- **Swagger** → documentação automática da API

## Parâmetros comuns

- Route
- Query string
- Body
- Headers

## Modos de Execução

- Debug → modo para desenvolvimento
- Release → modo otimizado para performance

---

# 11. Arquitetura em Camadas

## Benefícios

- Reutilização de código
- Facilita manutenção
- Escalabilidade do sistema
- Encapsulamento
- Colaboração entre equipes

## Estrutura comum

Criar uma **Blank Solution**

Adicionar:

- Projeto API
- Class Library para regras de negócio

Exemplo:

```
Projeto.API  
Projeto.Application
Projeto.Communication  
Projeto.Domain
Projeto.Exception  
Projeto.Infrastructure
```
