# JavaScript — Introdução, Sintaxe, Variáveis e Operadores

**O que é JavaScript**

**JavaScript** é uma linguagem de programação muito utilizada no mercado atualmente.

Ela é principalmente conhecida pelo desenvolvimento **Front-end**, mas também pode ser utilizada no **Back-end**.

**Onde o JavaScript pode ser usado?**

**Front-end:** interação e comportamento das páginas Web.

**Back-end:** desenvolvimento da parte do servidor, utilizando ambientes como o Node.js.

**Aplicações:** também pode ser utilizado em diferentes tipos de aplicações.

Uma forma simples de entender:

> **HTML** → estrutura da página
> **CSS** → aparência da página
> **JavaScript** → comportamento e lógica da página

Por exemplo, o HTML pode criar um botão, o CSS pode deixá-lo bonito e o JavaScript pode fazer alguma coisa acontecer quando o usuário clicar nele.

---

# Sintaxe do JavaScript

A **sintaxe** é o conjunto de regras que define como devemos escrever o código para que ele seja entendido corretamente pelo JavaScript.

É semelhante à gramática de uma língua: assim como precisamos seguir determinadas regras para uma frase fazer sentido, precisamos seguir as regras da linguagem para o programa funcionar.

Entre as regras básicas estão:

* O JavaScript diferencia **maiúsculas e minúsculas**.
* As instruções são executadas, normalmente, **de cima para baixo**.
* O `;` pode ser utilizado para indicar o final de uma instrução. 

**JavaScript diferencia maiúsculas e minúsculas**

Isso é chamado de **case-sensitive**.

- **Por exemplo:**

```javascript
var nome = "Bruss";
var Nome = "João";
```

`nome` e `Nome` são identificadores diferentes.

Portanto:

```javascript
console.log(nome);
```

não é a mesma coisa que:

```javascript
console.log(Nome);
```

**Também é importante lembrar que os comandos e métodos precisam respeitar sua escrita correta.**

- **Por exemplo:**

```javascript
console.log("Olá Mundo!");
```

O correto é `console.log()` com `console` em letras minúsculas.

---

**Ponto e vírgula `;`**

O ponto e vírgula pode ser utilizado para indicar o final de uma instrução:

```javascript
var mensagem = "Olá Mundo";
console.log(mensagem);
```

Cada linha representa uma instrução.

O JavaScript possui **Automatic Semicolon Insertion (ASI)**, portanto o `;` nem sempre é obrigatório. Mesmo assim, durante o aprendizado, é uma boa prática utilizá-lo de forma consistente.

---

## Primeiro exemplo de JavaScript

```javascript
// Declarando a variável mensagem
var mensagem = "Olá Mundo";

// Mostrando o conteúdo da mensagem no console
console.log(mensagem);
```

**Entendendo linha por linha**

**Linha 1**

```javascript
// Declarando a variável mensagem
```

Isso é um **comentário**.

O JavaScript ignora essa linha durante a execução. Ela serve para nós, programadores, entendermos o código.

---

**Linha 2**

```javascript
var mensagem = "Olá Mundo";
```

Aqui estamos criando uma variável chamada `mensagem`.

Podemos separar essa instrução:

```
var       mensagem       =       "Olá Mundo";
│             │          │             │
│             │          │             └─ valor armazenado
│             │          └─ atribuição
│             └─ nome da variável
└─ declaração da variável
```

A variável funciona como uma **caixa com um nome**.

Nesse caso:

> Caixa chamada `mensagem` → guarda `"Olá Mundo"`

---

**Linha 3**

```javascript
console.log(mensagem);
```

`console.log()` é utilizado para mostrar informações no **console**.

O JavaScript pega o valor armazenado em `mensagem` e o envia para o console.

Resultado:

```
Olá Mundo
```

---

**Comentários**

Os comentários são textos inseridos no código para **explicar, documentar ou organizar o programa**.

Eles não são executados pelo JavaScript. 

Existem duas formas principais.

**Comentário de uma linha**

Utilizamos `//`:

```javascript
// Este é um comentário
console.log("Olá Mundo!");
```

Tudo que estiver depois de `//` naquela linha será ignorado pelo JavaScript.

---

**Comentário de várias linhas**

Utilizamos:

```javascript
/*
   Este é um comentário
   de várias linhas.
*/
```

É útil quando precisamos explicar uma parte maior do código.

- **Resumindo**

| Sintaxe     | Tipo                        |
| ----------- | --------------------------- |
| `//`        | Comentário de uma linha     |
| `/* ... */` | Comentário de várias linhas |

---

# Métodos

Um **método** é uma função associada a um objeto que pode realizar determinada ação.

Durante esta introdução, veremos métodos relacionados ao `document` e ao `console`.

- **Por exemplo:**

```javascript
console.log("Olá Mundo!");
```

Aqui estamos utilizando o método `log()` do objeto `console`.

Também veremos:

```javascript
document.write();
```

e:

```javascript
document.getElementById();
```

---

## `document.write()`

O método:

```javascript
document.write();
```

pode escrever conteúdo diretamente no documento HTML. 

- **Exemplo:**

```javascript
document.write("Esta frase foi escrita em JavaScript");
```

Nesse caso, o texto será inserido na página.

> Atenção

`document.write()` deve ser utilizado com cuidado. Quando executado depois que a página já foi carregada, ele pode substituir o conteúdo existente do documento.

Por isso, em aplicações reais, normalmente existem formas mais apropriadas de modificar o conteúdo da página.

---

## `document.getElementById()`

O método:

```javascript
document.getElementById();
```

serve para localizar um elemento HTML através do seu atributo `id`. 

- **Exemplo:**

```html
<p id="teste">Olá mundo!</p>
<button onclick="mudaTexto()">Mudar texto</button>
```

Depois podemos utilizar JavaScript:

```javascript
function mudaTexto() {
    document.getElementById("teste").innerHTML = "JavaScript";
}
```

**Entendendo**

```javascript
document
```

Representa o documento HTML que está sendo exibido.

```javascript
.getElementById("teste")
```

Procura no documento um elemento que possua:

```html
id="teste"
```

Nesse caso:

```html
<p id="teste">Olá mundo!</p>
```

é encontrado.

Depois:

```javascript
.innerHTML = "JavaScript";
```

altera o conteúdo interno do elemento.

Antes:

```
Olá mundo!
```

Depois:

```
JavaScript
```

> Analogia

Imagine o HTML como uma casa cheia de objetos.

O `id` funciona como uma **etiqueta de identificação**.

```html
<p id="teste">
```

é como colocar uma etiqueta dizendo:

> "Este objeto se chama teste."

Então:

```javascript
document.getElementById("teste")
```

significa:

> "Procure no documento o objeto que possui a etiqueta `teste`."

---

# Variáveis

Uma **variável** é um espaço utilizado para armazenar um valor que poderá ser utilizado pelo programa.

Podemos pensar em uma variável como uma caixa:

```
┌───────────────┐
│   mensagem    │
│  "Olá Mundo"  │
└───────────────┘
```

O nome da caixa é `mensagem` e o conteúdo armazenado é `"Olá Mundo"`.

No JavaScript, podemos declarar variáveis utilizando:

```javascript
var
let
const
```

---

## `var`, `let` e `const`

**`var`**

É uma forma mais antiga de declarar variáveis:

```javascript
var nome = "Bruss";
```

Ainda funciona, mas em código JavaScript moderno, normalmente preferimos `let` e `const`, pois possuem regras de escopo mais previsíveis.

---

**`let`**

É utilizada quando o valor da variável pode ser alterado:

```javascript
let idade = 18;

idade = 19;
```

O valor inicialmente era `18` e depois passou a ser `19`.

---

**`const`**

É utilizada quando não pretendemos reatribuir a variável:

```javascript
const nome = "Bruss";
```

Não podemos fazer:

```javascript
nome = "João";
```

porque `nome` foi declarado com `const`.

- **Regra prática**

```text
const → valor não será reatribuído
let   → valor poderá ser reatribuído
var   → forma antiga, ainda existente
```

> Importante: `const` impede a **reatribuição da variável**, não significa que absolutamente tudo relacionado ao valor seja imutável.

---

# Tipos de dados

Uma variável pode armazenar diferentes tipos de valores.

Os principais tipos apresentados são:

* `String`
* `Number`
* `Boolean`
* `Array`
* `Object` 

---

**String**

`String` representa **texto**.

- **Exemplos:**

```javascript
"Olá Mundo"
"Bruss"
'JavaScript'
```

Podemos utilizar aspas simples ou duplas:

```javascript
let nome = "Bruss";
let cidade = 'São Paulo';
```

O texto fica entre aspas para que o JavaScript saiba que aquilo é uma sequência de caracteres.

---

**Number**

`Number` representa números.

- **Exemplos:**

```javascript
10
25
3.14
10.50
```

No JavaScript, o tipo `Number` é utilizado tanto para números inteiros quanto para números decimais.

- **Por exemplo:**

```javascript
let idade = 18;
let altura = 1.65;
```

Não precisamos utilizar tipos separados equivalentes a `int` e `float` apenas para representar esses casos.

---

**Boolean**

`Boolean` representa apenas dois valores:

```javascript
true
false
```

Ou seja:

```
true  → verdadeiro
false → falso
```

- **Exemplo:**

```javascript
let maiorDeIdade = true;
```

Esse tipo é muito utilizado em decisões e condições.

---

**Array**

Um `Array` permite armazenar vários valores em uma única estrutura.

- **Exemplo:**

```javascript
let frutas = ["Maçã", "Pera", "Laranja"];
```

Podemos imaginar:

```
frutas
 ├── Maçã
 ├── Pera
 └── Laranja
```

O array é parecido com uma **lista**.

**Embora possa ser usado para representar uma coleção de dados semelhante a uma matriz/lista de outras linguagens, o `Array` do JavaScript possui características próprias.**

---

**Object**

Um `Object` permite armazenar dados organizados em **propriedades**.

- **Exemplo:**

```javascript
let pessoa = {
    nome: "Pedro",
    idade: 35
};
```

Podemos visualizar:

```
pessoa
├── nome  → "Pedro"
└── idade → 35
```

Cada propriedade possui:

```
nome: valor
```

- **Por exemplo:**

```javascript
nome: "Pedro"
```

onde:

* `nome` → propriedade;
* `"Pedro"` → valor.

---

## Exemplo reunindo tipos de dados

```javascript
var nome = "Maria Aparecida";
var idade = 25;
var ativo = true;
var frutas = ["Maçã", "Pera", "Laranja"];
var pessoa = {
    nome: "Pedro",
    idade: 35
};

console.log(nome, idade, ativo, frutas, pessoa);
```

Aqui temos:

| Variável | Tipo    | Valor                       |
| -------- | ------- | --------------------------- |
| `nome`   | String  | `"Maria Aparecida"`         |
| `idade`  | Number  | `25`                        |
| `ativo`  | Boolean | `true`                      |
| `frutas` | Array   | Lista de frutas             |
| `pessoa` | Object  | Objeto com `nome` e `idade` |

---

# Operadores

Os **operadores** são símbolos que permitem realizar operações com valores e variáveis.

- **Exemplos:**

```javascript
+
-
*
/
%
**
```

Também existem operadores utilizados para:

* incrementar e decrementar;
* comparar valores;
* realizar operações lógicas.

---

# Operadores incrementais

Os operadores incrementais permitem aumentar ou diminuir o valor de uma variável.

**Incremento `++`**

Adiciona `1`:

```javascript
let x = 10;

x++;
```

Agora:

```
x = 11
```

---

**Decremento `--`**

Subtrai `1`:

```javascript
let x = 10;

x--;
```

Agora:

```
x = 9
```

---

# 15. Pré-fixado e pós-fixado

O `++` e o `--` podem aparecer antes ou depois da variável.

**Pós-fixado**

```javascript
x++;
```

Primeiro o valor atual é utilizado e **depois** acontece o incremento.

- **Exemplo:**

```javascript
var x = 10;

console.log(x++);
```

Resultado:

```
10
```

Depois da execução:

```
x = 11
```

---

**Pré-fixado**

```javascript
++x;
```

Primeiro acontece o incremento e **depois** o valor é utilizado.

- **Exemplo:**

```javascript
var x = 10;

console.log(++x);
```

Resultado:

```
11
```

Nesse caso, o valor de `x` passa para `11` antes de ser enviado para o `console.log()`.

A diferença está na **ordem da operação**. 

**Forma de lembrar**

```
x++ → usa → aumenta
++x → aumenta → usa
```

---

# Operadores comparativos

Os operadores comparativos servem para **comparar valores**.

O resultado de uma comparação é um valor booleano:

```javascript
true
```

ou:

```javascript
false
```

Eles são fundamentais para estruturas de decisão, como `if` e `else`. 

---

## Principais operadores

| Operador | Significado       |
| -------- | ----------------- |
| `==`     | Igualdade solta   |
| `===`    | Igualdade estrita |
| `!=`     | Diferente         |
| `!==`    | Diferente estrito |
| `>`      | Maior que         |
| `<`      | Menor que         |
| `>=`     | Maior ou igual    |
| `<=`     | Menor ou igual    |

---

**`==` — igualdade solta**

Compara os valores permitindo conversão de tipo.

```javascript
console.log(5 == "5");
```

Resultado:

```
true
```

Isso acontece porque, nesse caso, o JavaScript considera os valores equivalentes após a conversão necessária.

---

**`===` — igualdade estrita**

Compara **valor e tipo**.

```javascript
console.log(5 === "5");
```

Resultado:

```
false
```

Por quê?

Porque:

```
5   → Number
"5" → String
```

Os valores parecem iguais, mas os tipos são diferentes.

**Regra prática**

Em JavaScript moderno, geralmente é preferível utilizar:

```javascript
===
```

em vez de:

```javascript
==
```

quando queremos uma comparação mais previsível.

---

**`!=` e `!==`**

**Diferente**

```javascript
5 != 3
```

Resultado:

```
true
```

**Diferente estrito**

```javascript
5 !== "5"
```

Resultado:

```
true
```

Nesse caso, o valor e o tipo são considerados na comparação.

---

# Maior e menor

Podemos comparar números utilizando:

```javascript
>
<
>=
<=
```

- **Exemplo:**

```javascript
console.log(10 > 8);
```

Resultado:

```
true
```

Porque `10` realmente é maior que `8`.

---

# Operadores aritméticos

Os operadores aritméticos permitem realizar cálculos matemáticos. 

| Operador | Operação         | Exemplo   |
| -------- | ---------------- | --------- |
| `+`      | Adição           | `10 + 5`  |
| `-`      | Subtração        | `10 - 5`  |
| `*`      | Multiplicação    | `10 * 5`  |
| `/`      | Divisão          | `10 / 5`  |
| `%`      | Resto da divisão | `10 % 5`  |
| `**`     | Exponenciação    | `10 ** 5` |

---

**Adição `+`**

```javascript
console.log(10 + 5);
```

Resultado:

```
15
```

---

**Subtração `-`**

```javascript
console.log(10 - 5);
```

Resultado:

```
5
```

---

**Multiplicação `*`**

```javascript
console.log(10 * 5);
```

Resultado:

```
50
```

---

**Divisão `/`**

```javascript
console.log(10 / 5);
```

Resultado:

```
2
```

---

**Resto da divisão `%`**

O operador `%` retorna o **resto** de uma divisão inteira.

- **Exemplo:**

```javascript
console.log(10 % 3);
```

Temos:

```
10 ÷ 3 = 3
resto = 1
```

Portanto:

```
1
```

Esse operador é muito útil, por exemplo, para descobrir se um número é par:

```javascript
numero % 2
```

Se o resultado for `0`, o número é par.

---

**Exponenciação `**`**

O operador `**` realiza uma potência.

```javascript
console.log(10 ** 5);
```

Significa:

```
10⁵
```

ou:

```
10 × 10 × 10 × 10 × 10
```

Resultado:

```
100000
```

**Em JavaScript, `^` **não é o operador de potência**. Para exponenciação, utilizamos `**`.**

---

# Operadores lógicos

Os operadores lógicos são utilizados para combinar ou inverter expressões booleanas.

Os três principais são: 

| Operador | Nome | Ideia                                       |    |                                                |
| -------- | ---- | ------------------------------------------- | -- | ---------------------------------------------- |
| `&&`     | E    | Todas as condições precisam ser verdadeiras |    |                                                |
| `        |      | `                                           | OU | Pelo menos uma condição precisa ser verdadeira |
| `!`      | NÃO  | Inverte o resultado                         |    |                                                |

---

**E — `&&`**

Retorna `true` somente quando **as duas condições são verdadeiras**.

```javascript
let idade = 20;
let habilidade = true;

console.log(idade >= 18 && habilidade);
```

Analisando:

```
idade >= 18 → true
habilidade  → true
```

Então:

```
true && true → true
```

---

**OU — `||`**

Retorna `true` quando **pelo menos uma condição é verdadeira**.

- **Exemplo:**

```javascript
let idade = 20;

console.log(idade >= 18 || idade == 15);
```

Temos:

```
idade >= 18 → true
idade == 15 → false
```

Como existe pelo menos uma condição verdadeira:

```
true || false → true
```

---

**NÃO — `!`**

O operador `!` inverte um valor booleano.

```javascript
let habilidade = true;

console.log(!habilidade);
```

Resultado:

```
false
```

Porque:

```
!true → false
!false → true
```

---

**Cuidado com `||` e `|`**

Existe uma diferença importante entre:

```javascript
||
```

e:

```javascript
|
```

Para **OU lógico**, utilizamos:

```javascript
||
```

O operador `|` é outro operador, relacionado a operações bit a bit.

Portanto, quando quisermos fazer:

> condição A **OU** condição B

devemos utilizar:

```javascript
condicaoA || condicaoB
```

---

### Preparando o ambiente para programar

Para executar os exemplos de JavaScript, será utilizado o **Visual Studio Code**.

A extensão indicada nas aulas é:

> **Code Runner**, de **Jun Han**.

Ela permite executar determinados códigos diretamente pelo Visual Studio Code.

---

# Criando o primeiro arquivo JavaScript

**Passo 1 — Criar um novo arquivo**

No Visual Studio Code:

```
File → New File
```

Depois podemos criar um arquivo chamado:

```
olamundo.js
```

A extensão:

```
.js
```

é utilizada para identificar um arquivo JavaScript.

---

**Passo 2 - Salvar o arquivo**

Escolha uma pasta para guardar o arquivo e salve como:

```
olamundo.js
```

O `.js` é importante porque identifica o arquivo como JavaScript.

---

**Passo 3 — Escrever o código**

Digite:

```javascript
console.log("Olá Mundo!");
```

---

**Passo 4 — Executar**

Com o Code Runner instalado, podemos utilizar o botão:

▶️ **Run Code**

no canto superior direito do Visual Studio Code.

Também podemos utilizar o atalho:

```
Ctrl + Alt + N
```

---

**Se o código não executar corretamente**

Caso o Code Runner não funcione como esperado, uma possibilidade é abrir a pasta do projeto no Visual Studio Code.

Vá em:

```
File → Open Folder
```

Depois:

1. Localize a pasta onde o arquivo `.js` está salvo.
2. Selecione a pasta.
3. Abra-a no Visual Studio Code.
4. No painel esquerdo, clique no arquivo `.js`.
5. Execute novamente utilizando **Run Code**.

**Por que abrir a pasta?**

Porque o Visual Studio Code passa a tratar aquela pasta como o **projeto/workspace atual**.

Isso facilita a organização dos arquivos e a execução do código dentro daquele contexto.

---

**Primeiro teste com variável**

Agora podemos combinar `console.log()` com uma variável:

```javascript
console.log("Olá Mundo!");

var a = 10;

console.log(a);
```

**Linha 1**

```javascript
console.log("Olá Mundo!");
```

Mostra o texto:

```
Olá Mundo!
```

**Linha 2**

```javascript
var a = 10;
```

Cria uma variável chamada `a` e armazena o número `10`.

**Linha 3**

```javascript
console.log(a);
```

Mostra o valor armazenado em `a`.

Resultado:

```
Olá Mundo!
10
```

---

# Trabalhando com duas variáveis

```javascript
console.log("Olá Mundo!");

var a = 10, b = 5;

console.log(a);
console.log(b);
console.log(a + b);

console.log("O resultado de a+b é:", a + b);
```

Aqui temos duas variáveis:

```
a = 10
b = 5
```

Então:

```javascript
a + b
```

é:

```
10 + 5 = 15
```

Resultado esperado:

```
Olá Mundo!
10
5
15
O resultado de a+b é: 15
```

---

# Testando os operadores aritméticos

```javascript
console.log("Olá Mundo!");

var a = 10, b = 5;

console.log(a);
console.log(b);

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
console.log(a % b);
console.log(a ** b);
```

Com:

```
a = 10
b = 5
```

temos:

| Expressão | Resultado | Operação      |
| --------- | --------: | ------------- |
| `a + b`   |      `15` | Adição        |
| `a - b`   |       `5` | Subtração     |
| `a * b`   |      `50` | Multiplicação |
| `a / b`   |       `2` | Divisão       |
| `a % b`   |       `0` | Resto         |
| `a ** b`  |  `100000` | Potência      |

---

# Entendendo o `console.log()` mais profundamente

Podemos enviar mais de um valor para `console.log()`:

```javascript
console.log("O resultado de a+b é:", a + b);
```

Aqui existem dois argumentos:

```
"O resultado de a+b é:"
a + b
```

O JavaScript calcula primeiro:

```javascript
a + b
```

Se:

```
a = 10
b = 5
```

então:

```
a + b = 15
```

O console exibirá:

```
O resultado de a+b é: 15
```

---

# Calculando uma média

Podemos utilizar variáveis e operadores para realizar cálculos mais completos.

- **Exemplo:**

```javascript
let num1 = 5;
let num2 = 6;
let num3 = 2;
let num4 = 3;

var media = (num1 + num2 + num3 + num4) / 4;

console.log("A média é:", media);
```

**Entendendo passo a passo**

Temos quatro números:

```
num1 = 5
num2 = 6
num3 = 2
num4 = 3
```

Primeiro somamos:

```
5 + 6 + 2 + 3 = 16
```

Depois dividimos pela quantidade de números:

```
16 / 4 = 4
```

Portanto:

```
A média é: 4
```

---

**Por que usamos parênteses?**

A expressão:

```javascript
(num1 + num2 + num3 + num4) / 4
```

usa parênteses para deixar explícito que devemos realizar a soma primeiro.

Sem os parênteses, a precedência dos operadores poderia produzir uma expressão diferente.

Os parênteses funcionam como uma forma de dizer:

> "Primeiro faça tudo que está aqui dentro."

---

**Uma versão mais moderna do exemplo**

Podemos utilizar `const` para valores que não serão reatribuídos:

```javascript
const num1 = 5;
const num2 = 6;
const num3 = 2;
const num4 = 3;

const media = (num1 + num2 + num3 + num4) / 4;

console.log("A média é:", media);
```

Neste caso, `const` deixa claro que não pretendemos trocar os valores dessas variáveis durante a execução.

---

**Como tudo isso começa a se conectar**

Até aqui, já temos várias peças importantes do JavaScript:

```
VARIÁVEIS
   ↓
armazenam valores
   ↓
TIPOS DE DADOS
   ↓
String / Number / Boolean / Array / Object
   ↓
OPERADORES
   ↓
fazem cálculos e comparações
   ↓
RESULTADOS
   ↓
true / false / números / textos etc.
   ↓
ESTRUTURAS DE DECISÃO
   ↓
if / else
```

- **Por exemplo:**

```javascript
let idade = 20;

console.log(idade >= 18);
```

O que acontece?

**1. Criamos a variável**

```javascript
let idade = 20;
```

**2. Fazemos uma comparação**

```javascript
idade >= 18
```

**3. O JavaScript calcula**

```
20 >= 18
```

**4. O resultado é booleano**

```
true
```

**5. O `console.log()` exibe o resultado**

```
true
```

Esse raciocínio será fundamental quando começarmos a estudar **condicionais**, porque programas frequentemente precisam tomar decisões com base em comparações.

---

# Resumo dos principais conceitos

| Conceito                    | O que faz                                 |   |           |
| --------------------------- | ----------------------------------------- | - | --------- |
| JavaScript                  | Linguagem de programação                  |   |           |
| Sintaxe                     | Regras para escrever o código             |   |           |
| `//`                        | Comentário de uma linha                   |   |           |
| `/* */`                     | Comentário de várias linhas               |   |           |
| `console.log()`             | Exibe informações no console              |   |           |
| `document.write()`          | Escreve conteúdo no documento             |   |           |
| `document.getElementById()` | Localiza elemento HTML pelo `id`          |   |           |
| `var`                       | Declara variável                          |   |           |
| `let`                       | Declara variável que pode ser reatribuída |   |           |
| `const`                     | Declara variável que não será reatribuída |   |           |
| `String`                    | Texto                                     |   |           |
| `Number`                    | Números                                   |   |           |
| `Boolean`                   | `true` ou `false`                         |   |           |
| `Array`                     | Coleção/lista de valores                  |   |           |
| `Object`                    | Dados organizados em propriedades         |   |           |
| `++`                        | Incrementa 1                              |   |           |
| `--`                        | Decrementa 1                              |   |           |
| `==`                        | Igualdade com conversão de tipo           |   |           |
| `===`                       | Igualdade de valor e tipo                 |   |           |
| `!=`                        | Diferente                                 |   |           |
| `!==`                       | Diferente estrito                         |   |           |
| `>` / `<`                   | Maior / menor                             |   |           |
| `+`                         | Adição                                    |   |           |
| `-`                         | Subtração                                 |   |           |
| `*`                         | Multiplicação                             |   |           |
| `/`                         | Divisão                                   |   |           |
| `%`                         | Resto da divisão                          |   |           |
| `**`                        | Exponenciação                             |   |           |
| `&&`                        | E lógico                                  |   |           |
| `                           |                                           | ` | OU lógico |
| `!`                         | NÃO lógico                                |   |           |

---

**Resumo Relâmpago**

1. **JavaScript** é uma linguagem muito utilizada no desenvolvimento Web, tanto no Front-end quanto no Back-end.
2. A **sintaxe** define as regras para escrever o código corretamente, e JavaScript diferencia maiúsculas de minúsculas.
3. `//` cria comentários de uma linha e `/* ... */` cria comentários de várias linhas.
4. `console.log()` é utilizado para mostrar informações no console.
5. Variáveis podem ser declaradas com `var`, `let` ou `const`; em código moderno, `let` e `const` são normalmente preferidos.
6. Os principais tipos estudados são **String, Number, Boolean, Array e Object**.
7. `++` incrementa 1 e `--` decrementa 1; a posição do operador define se ele é pré ou pós-fixado.
8. `==` compara com conversão de tipo, enquanto `===` compara valor **e tipo**.
9. Os operadores aritméticos incluem `+`, `-`, `*`, `/`, `%` e `**`; `**` representa potência no JavaScript.
10. Os operadores lógicos são `&&` (**E**), `||` (**OU**) e `!` (**NÃO**) e serão fundamentais para construir condições e decisões.

---

# Entrada de Dados pelo Usuário

O objetivo é sair de programas em que os valores ficam escritos diretamente no código e passar a permitir que o usuário **digite os valores durante a execução**.

> **Ideia principal:** até aqui, eu fazia `let a = 10`. Agora quero que o usuário possa digitar o valor de `a`.

---

**Entrada de dados no JavaScript**

Quando executo um programa pelo **Node.js**, posso utilizar o módulo `readline` para criar uma interação com o usuário pelo terminal.

A ideia é:

```
Programa
   ↓
faz uma pergunta
   ↓
Usuário digita uma resposta
   ↓
Programa recebe a resposta
   ↓
JavaScript processa o valor
   ↓
Programa apresenta o resultado
```

- **Por exemplo:**

```
Digite o primeiro valor: 10
Digite o segundo valor: 5

Soma dos valores: 15
```

O usuário não precisa modificar o código para informar `10` e `5`.

---

# O módulo `readline`

Para utilizar essa funcionalidade, primeiro importo o módulo:

```javascript
const readline = require('readline');
```

**Entendendo cada parte**

**`const`**

Declara uma constante.

```javascript
const readline
```

Estou criando uma constante chamada `readline`.

**`require()`**

```javascript
require('readline')
```

O `require()` permite carregar um módulo para utilizá-lo no programa.

**`'readline'`**

É o módulo nativo do Node.js utilizado para trabalhar com entrada e saída de dados de maneira interativa.

Portanto:

```javascript
const readline = require('readline');
```

pode ser entendido como:

> "Carregue o módulo `readline` e guarde sua referência na constante `readline`."

---

# Criando a interface de entrada e saída

Depois de carregar o módulo, preciso criar uma interface:

```javascript
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

Essa é uma das partes mais importantes do código.

---

**`readline.createInterface()`**

```javascript
readline.createInterface()
```

Cria uma interface que permite ao programa **receber entradas e enviar saídas** pelo terminal.

Guardo essa interface na constante:

```javascript
rl
```

`rl` é apenas um nome escolhido para representar a interface do `readline`.

Poderia ser outro nome, mas `rl` é uma abreviação bastante utilizada.

---

**`input: process.stdin`**

```javascript
input: process.stdin
```

Define de onde o programa receberá os dados.

`process.stdin` representa a **entrada padrão** do processo.

Na prática, nesse caso:

> A entrada vem do teclado/terminal.

---

**`output: process.stdout`**

```javascript
output: process.stdout
```

Define para onde as mensagens de saída serão enviadas.

`process.stdout` representa a **saída padrão**.

Na prática:

> As mensagens aparecem no terminal.

---

## Visualizando a estrutura

```
                 Node.js
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
   process.stdin       process.stdout
          │                   │
          ↓                   ↓
       ⌨️ Teclado          🖥️ Terminal
          │
          ↓
       readline
          │
          ↓
     Programa JavaScript
```

---

# Fazendo uma pergunta com `rl.question()`

Depois de criar a interface, posso perguntar algo ao usuário:

```javascript
rl.question('Digite o seu nome: ', (nome) => {
    // código executado depois que o usuário responder
});
```

O método:

```javascript
rl.question()
```

faz uma pergunta e espera o usuário digitar uma resposta.

---

**A pergunta**

```javascript
'Digite o seu nome: '
```

É o texto que aparece no terminal.

---

**`(nome) => { ... }`**

Essa parte é uma **função de callback**.

```javascript
(nome) => {
    // código
}
```

Podemos entender inicialmente como:

> "Quando o usuário responder, coloque a resposta dentro da variável `nome` e execute o código que está dentro das chaves."

- **Por exemplo, se o usuário digitar:**

```
Bruss
```

a variável `nome` receberá:

```javascript
nome = "Bruss";
```

---

# Primeiro programa completo

```javascript
// Configurando a entrada de dados pelo usuário
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o seu nome: ', (nome) => {
    console.log(`Nome: ${nome}`);

    rl.close();
});
```

**Fluxo de execução**

1. Carrego o `readline`.
2. Crio a interface `rl`.
3. O programa pergunta o nome.
4. O usuário digita o nome.
5. A resposta é armazenada em `nome`.
6. `console.log()` mostra o nome.
7. `rl.close()` encerra a interface.

---

**Por que preciso usar `Number()`?**

Existe um detalhe **muito importante** quando recebo números através do `readline`:

> A entrada recebida pelo usuário chega como **String**.

- **Por exemplo, se o usuário digitar:**

```
10
```

o programa recebe algo equivalente a:

```javascript
"10"
```

e não:

```javascript
10
```

A diferença é:

```
"10" → String
10   → Number
```

Por isso utilizo:

```javascript
Number(valor)
```

para converter o texto recebido em número.

---

**Exemplo com dois valores**

```javascript
const soma = Number(valor1) + Number(valor2);
```

Se:

```text
valor1 = "10"
valor2 = "5"
```

o JavaScript transforma:

```text
"10" → 10
"5"  → 5
```

Então realiza:

```
10 + 5 = 15
```

---

# Programa para somar dois valores

```javascript
// Configurando a entrada de dados pelo usuário
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o seu nome: ', (nome) => {
    rl.question('Digite o primeiro valor: ', (valor1) => {
        rl.question('Digite o segundo valor: ', (valor2) => {

            const soma = Number(valor1) + Number(valor2);

            console.log(`Nome: ${nome}`);
            console.log(`Soma dos valores: ${soma}`);

            rl.close();
        });
    });
});
```

---

**Entendendo o código por partes**

**Carregando o módulo**

```javascript
const readline = require('readline');
```

Carrega o módulo `readline`.

---

**Criando a interface**

```javascript
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

Configura:

* entrada → `process.stdin`;
* saída → `process.stdout`.

---

**Primeira pergunta**

```javascript
rl.question('Digite o seu nome: ', (nome) => {
```

O programa pergunta o nome.

A resposta é armazenada em:

```javascript
nome
```

---

**Segunda pergunta**

```javascript
rl.question('Digite o primeiro valor: ', (valor1) => {
```

O primeiro valor digitado fica armazenado em:

```javascript
valor1
```

---

**Terceira pergunta**

```javascript
rl.question('Digite o segundo valor: ', (valor2) => {
```

O segundo valor fica armazenado em:

```javascript
valor2
```

---

**Fazendo a conversão e soma**

```javascript
const soma = Number(valor1) + Number(valor2);
```

Converto os dois valores para `Number` e depois faço a soma.

---

**Exibindo o nome**

```javascript
console.log(`Nome: ${nome}`);
```

Aqui estou utilizando uma **template string**.

As crases:

```javascript
`
```

permitem inserir variáveis dentro do texto usando:

```javascript
${variavel}
```

Se:

```javascript
nome = "Bruss";
```

o resultado será:

```
Nome: Bruss
```

---

**Exibindo a soma**

```javascript
console.log(`Soma dos valores: ${soma}`);
```

Se `soma` for `15`:

```
Soma dos valores: 15
```

---

**Encerrando a interface**

```javascript
rl.close();
```

Fecha a interface do `readline`.

É importante encerrar a interface quando não precisarei mais receber entradas.

---

## Executando pelo terminal

Depois de salvar o arquivo, posso abrir o terminal integrado do VS Code.

Atalho:

```
Ctrl + J
```

Depois utilizo:

```bash
node somadedoisvalores.js
```

**O que significa?**

```
node
```

é o comando utilizado para executar JavaScript através do **Node.js**.

```
somadedoisvalores.js
```

é o arquivo que quero executar.

Portanto:

```bash
node somadedoisvalores.js
```

significa:

> "Execute este arquivo JavaScript usando o Node.js."

---

# Criando uma calculadora simples

Agora posso aproveitar o mesmo conceito para criar uma calculadora.

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o primeiro valor: ', (valor1) => {
    rl.question('Digite o segundo valor: ', (valor2) => {

        let soma = Number(valor1) + Number(valor2);
        let subtracao = Number(valor1) - Number(valor2);
        let multiplicacao = Number(valor1) * Number(valor2);
        let divisao = Number(valor1) / Number(valor2);

        console.log('===== RESULTADO =====');
        console.log(`Soma dos valores: ${soma}`);
        console.log(`Subtração dos valores: ${subtracao}`);
        console.log(`Multiplicação dos valores: ${multiplicacao}`);
        console.log(`Divisão dos valores: ${divisao}`);

        rl.close();
    });
});
```

---

**O que a calculadora faz?**

Supondo:

```
Digite o primeiro valor: 10
Digite o segundo valor: 5
```

Temos:

```
soma          = 15
subtração     = 5
multiplicação = 50
divisão       = 2
```

Resultado:

```
===== RESULTADO =====
Soma dos valores: 15
Subtração dos valores: 5
Multiplicação dos valores: 50
Divisão dos valores: 2
```

---

# Exercício — Área do quadrado

A fórmula da área de um quadrado é:

```
A = lado × lado
```

Código:

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o lado 1: ', (l1) => {
    rl.question('Digite o lado 2: ', (l2) => {

        const area = Number(l1) * Number(l2);

        console.log('===== RESULTADO =====');
        console.log(`A área do quadrado é de: ${area} m²`);

        rl.close();
    });
});
```

- **Exemplo**

```text
lado 1 = 5
lado 2 = 5
```

Então:

```
5 × 5 = 25
```

Resultado:

```
A área do quadrado é de: 25 m²
```

> Para um quadrado verdadeiro, os dois lados possuem a mesma medida. O exercício usa dois valores, mas matematicamente basta um lado: `lado × lado`.

---

# Exercício — Área do triângulo

A fórmula é:

```
A = (base × altura) / 2
```

Código:

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o valor da base: ', (b) => {
    rl.question('Digite o valor da altura: ', (h) => {

        const area = (Number(b) * Number(h)) / 2;

        console.log('===== RESULTADO =====');
        console.log(`A área do triângulo é de: ${area} m²`);

        rl.close();
    });
});
```

- **Exemplo**

```
base = 10
altura = 5
```

Cálculo:

```
(10 × 5) / 2
50 / 2
25
```

Resultado:

```
A área do triângulo é de: 25 m²
```

---

# Exercício — Área do trapézio

A fórmula é:

```
A = ((B + b) × h) / 2
```

Onde:

* `B` → base maior;
* `b` → base menor;
* `h` → altura.

Código:

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o valor da base maior: ', (B) => {
    rl.question('Digite o valor da base menor: ', (b) => {
        rl.question('Digite o valor da altura: ', (h) => {

            const area = ((Number(B) + Number(b)) * Number(h)) / 2;

            console.log('===== RESULTADO =====');
            console.log(`A área do trapézio é de: ${area} m²`);

            rl.close();
        });
    });
});
```

- **Exemplo**

```
B = 10
b = 6
h = 5
```

Cálculo:

```
((10 + 6) × 5) / 2
(16 × 5) / 2
80 / 2
40
```

Resultado:

```
A área do trapézio é de: 40 m²
```

---

# Exercício — Área do losango

A fórmula é:

```
A = (D × d) / 2
```

Onde:

* `D` → diagonal maior;
* `d` → diagonal menor.

Código:

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o valor da diagonal maior: ', (D) => {
    rl.question('Digite o valor da diagonal menor: ', (d) => {

        const area = (Number(D) * Number(d)) / 2;

        console.log('===== RESULTADO =====');
        console.log(`A área do losango é de: ${area} m²`);

        rl.close();
    });
});
```

- **Exemplo**

```
D = 10
d = 6
```

Então:

```
(10 × 6) / 2 = 30
```

Resultado:

```
A área do losango é de: 30 m²
```

---

# Exercício — Área do retângulo

A fórmula é:

```
A = base × altura
```

Código:

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o valor da base: ', (b) => {
    rl.question('Digite o valor da altura: ', (h) => {

        const area = Number(b) * Number(h);

        console.log('===== RESULTADO =====');
        console.log(`A área do retângulo é de: ${area} m²`);

        rl.close();
    });
});
```

- **Exemplo:**

```
base = 10
altura = 5
```

```
10 × 5 = 50
```

Resultado:

```
A área do retângulo é de: 50 m²
```

---

# Exercício — Juros simples

A fórmula dos juros simples é:

```
J = C × i × t
```

Onde:

* `J` → juros;
* `C` → capital;
* `i` → taxa;
* `t` → tempo.

Como a taxa é informada em porcentagem, preciso transformá-la em decimal:

```
i / 100
```

Por isso:

```javascript
Number(i) / 100
```

---

**Código**

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o capital aplicado: ', (c) => {
    rl.question('Digite a taxa de juros: ', (i) => {
        rl.question('Digite o tempo (em meses): ', (t) => {

            const juros = Number(c) * (Number(i) / 100) * Number(t);
            const montante = Number(c) + juros;

            console.log(`O juros simples é de: ${juros}`);
            console.log(`O valor do montante é de: ${montante}`);

            rl.close();
        });
    });
});
```

**Exemplo**

Supondo:

```
Capital = 1000
Taxa = 2%
Tempo = 5 meses
```

Primeiro:

```
2 / 100 = 0,02
```

Depois:

```
J = 1000 × 0,02 × 5
J = 100
```

Montante:

```
M = 1000 + 100
M = 1100
```

Resultado:

```
Juros simples: 100
Montante: 1100
```

---

# Exercício — Juros compostos

Nos juros compostos, a fórmula do **montante** é:

```
M = C × (1 + i)ᵗ
```

Onde:

* `M` → montante;
* `C` → capital;
* `i` → taxa em decimal;
* `t` → tempo.

No código:

```javascript
const montante = Number(c) * (1 + Number(i) / 100) ** Number(t);
```

---

**Código**

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o capital aplicado: ', (c) => {
    rl.question('Digite a taxa de juros: ', (i) => {
        rl.question('Digite o tempo (em meses): ', (t) => {

            const montante = Number(c) *
                (1 + Number(i) / 100) ** Number(t);

            const juros = montante - Number(c);

            console.log(`O montante é de: ${montante}`);
            console.log(`Os juros compostos são de: ${juros}`);

            rl.close();
        });
    });
});
```

**Por que fiz duas variáveis?**

A fórmula:

```text
C × (1 + i)ᵗ
```

calcula diretamente o **montante**, não apenas os juros.

Então:

```javascript
const montante = ...
```

calcula o valor total.

Depois:

```javascript
const juros = montante - Number(c);
```

calcula somente a parte correspondente aos juros.

- **Exemplo**

```
Capital = 1000
Taxa = 2%
Tempo = 5 meses
```

A fórmula é:

```
M = 1000 × (1 + 0,02)⁵
```

aproximadamente:

```
M = 1104,08
```

Então os juros são aproximadamente:

```
1104,08 - 1000 = 104,08
```

---

**Um padrão que aparece em quase todos os exercícios**

Observe que vários códigos possuem a mesma estrutura:

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

Depois:

```javascript
rl.question(...)
```

para receber os dados.

Depois:

```javascript
Number(...)
```

para converter os dados.

Depois:

```javascript
const resultado = ...
```

para realizar o cálculo.

Depois:

```javascript
console.log(...)
```

para apresentar o resultado.

E finalmente:

```javascript
rl.close();
```

para encerrar a entrada de dados.

Podemos representar isso assim:

```
┌──────────────────────────────┐
│ 1. Importar readline         │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 2. Criar interface rl        │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 3. Perguntar ao usuário      │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 4. Receber os valores        │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 5. Converter com Number()    │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 6. Realizar o cálculo        │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 7. Mostrar resultado         │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ 8. Fechar com rl.close()     │
└──────────────────────────────┘
```

Esse padrão será muito importante para os próximos exercícios.

---

**Um detalhe importante sobre entrada de números**

Como `rl.question()` entrega texto, preciso converter quando quero fazer cálculos:

```javascript
Number(valor1)
```

- **Por exemplo:**

```javascript
const resultado = Number(valor1) + Number(valor2);
```

Sem essa conversão, o operador `+` pode trabalhar como concatenação de strings.

- **Exemplo:**

```javascript
"10" + "5"
```

resulta em:

```
"105"
```

Enquanto:

```javascript
Number("10") + Number("5")
```

resulta em:

```
15
```

Essa diferença é **fundamental em JavaScript**.

---

**Resumo Relâmpago**

1. Para receber dados do usuário no Node.js, posso utilizar o módulo nativo **`readline`**.
2. `require('readline')` carrega o módulo para dentro do programa.
3. `readline.createInterface()` cria a interface de comunicação com o terminal.
4. `process.stdin` representa a **entrada** e `process.stdout` representa a **saída**.
5. `rl.question()` faz uma pergunta e recebe a resposta do usuário por meio de um callback.
6. Os dados recebidos pelo `rl.question()` são tratados como **String**.
7. Para utilizar esses dados em cálculos, posso convertê-los com `Number()`.
8. `console.log()` apresenta informações no terminal e `${}` permite inserir valores dentro de template strings.
9. `rl.close()` encerra a interface do `readline` quando não preciso mais receber dados.
10. A estrutura básica é: **configurar → perguntar → receber → converter → calcular → mostrar → fechar**.

