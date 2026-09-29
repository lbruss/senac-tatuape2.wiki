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

# Pré-fixado e pós-fixado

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

---

# HTML e JavaScript 

Nesta parte, vou apenas **conhecer o HTML e entender como o JavaScript pode interagir com uma página**. O aprofundamento de HTML e CSS ficará para depois.

A ideia principal é começar a sair do JavaScript executado apenas no terminal e entender como ele funciona **dentro de uma página web**.

---

**Criando a pasta do projeto**

Primeiro, crio uma pasta chamada:

```
exemplohtml
```

Depois:

1. Abro o **Visual Studio Code**.
2. Vou em **File → Open Folder**.
3. Seleciono a pasta `exemplohtml`.
4. Dentro dela, crio os arquivos `.html`.

A estrutura ficará aproximadamente assim:

```
exemplohtml/
│
├── exemplo1.html
├── 01-primeira-pagina.html
├── tipodedados.html
├── objeto.html
└── operadoresincrementais.html
```

---

## Primeiro contato com HTML

Crio o arquivo:

```
exemplo1.html
```

E coloco:

```html
<html>
<head>
    <title>Turma TI 0425</title>
</head>

<body>
    HTML - CSS - JAVASCRIPT
</body>
</html>
```

**Entendendo a estrutura**

O HTML utiliza **tags** para estruturar o conteúdo de uma página.

**`<html>`**

```html
<html>
```

Indica o início do documento HTML.

O documento termina com:

```html
</html>
```

---

**`<head>`**

```html
<head>
```

Contém informações e configurações da página que não são, normalmente, o conteúdo principal exibido para o usuário.

---

**`<title>`**

```html
<title>Turma TI 0425</title>
```

Define o título da página, normalmente apresentado na aba do navegador.

---

**`<body>`**

```html
<body>
    HTML - CSS - JAVASCRIPT
</body>
```

O `<body>` contém o conteúdo que será apresentado na página.

Podemos pensar assim:

```
HTML
│
├── HEAD
│   └── Informações/configurações da página
│
└── BODY
    └── Conteúdo apresentado ao usuário
```

---

# Primeira página em JavaScript

Agora crio:

```
01-primeira-pagina.html
```

O HTML inicial será:

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Primeira página em JavaScript</title>
</head>

<body>
    <h1>Primeira página em JavaScript</h1>
    <p id="texto"></p>
</body>

</html>
```

---

# Algumas partes novas do HTML

**`<!DOCTYPE html>`**

```html
<!DOCTYPE html>
```

Informa ao navegador que o documento utiliza HTML5.

---

**`lang="pt-br"`**

```html
<html lang="pt-br">
```

Indica o idioma principal do documento.

Neste caso:

```
pt-br → português do Brasil
```

---

**`<meta charset="utf-8">`**

```html
<meta charset="utf-8">
```

Define a codificação dos caracteres.

O UTF-8 permite representar corretamente diversos caracteres, incluindo:

```
á
ã
ç
é
õ
```

Isso é especialmente importante quando estou escrevendo páginas em português.

---

**`<meta name="viewport"...>`**

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

É uma configuração importante para que a página se adapte melhor a diferentes tamanhos de tela, principalmente celulares.

Por enquanto, basta entender que ela ajuda no comportamento **responsivo** da página.

---

**`<h1>`**

```html
<h1>Primeira página em JavaScript</h1>
```

Representa um título de nível 1.

---

**`<p id="texto"></p>`**

```html
<p id="texto"></p>
```

Cria um parágrafo.

O atributo:

```html
id="texto"
```

dá a esse elemento um identificador único chamado `texto`.

Esse `id` será utilizado posteriormente pelo JavaScript para localizar esse elemento.

---

# Colocando JavaScript dentro do HTML

Agora adiciono:

```html
<script>
    // Código JavaScript
</script>
```

- **Por exemplo:**

```html
<body>

    <h1>Primeira página em JavaScript</h1>
    <p id="texto"></p>

    <script>
        // Código JavaScript
    </script>

</body>
```

A tag:

```html
<script>
```

indica ao navegador que o conteúdo a seguir contém código JavaScript.

---

**Comentários em JavaScript**

Dentro do `<script>` posso utilizar comentários.

**Comentário de uma linha**

```javascript
// Comentário na linha
```

Tudo depois de `//`, naquela linha, será ignorado pelo interpretador.

**Comentário de várias linhas**

```javascript
/*
    Isto é um comentário
    que contém várias linhas
    de informações
*/
```

É útil quando quero documentar uma explicação maior.

---

# `document.write()`

Posso escrever diretamente na página utilizando:

```javascript
document.write('Meu primeiro texto em JavaScript');
```

O método `document.write()` escreve conteúdo no documento HTML.

Então:

```javascript
document.write('Meu primeiro texto em JavaScript');
```

faz o texto aparecer na página.

**Entendendo**

```
document
   ↓
representa o documento/página
   ↓
.write()
   ↓
escreve conteúdo
```

> `document.write()` é útil para entender a interação básica entre JavaScript e HTML, embora não seja a abordagem mais utilizada para atualizar o conteúdo de páginas modernas.

---

# `document.getElementById()`

Agora aparece um dos conceitos mais importantes:

```javascript
document.getElementById('texto')
```

Esse método procura no HTML um elemento que tenha:

```html
id="texto"
```

- **Por exemplo:**

```html
<p id="texto"></p>
```

O JavaScript consegue localizar esse elemento através de:

```javascript
document.getElementById('texto')
```

Podemos imaginar:

```
HTML
│
└── <p id="texto"></p>
            ↑
            │
JavaScript procura pelo ID
            │
            ↓
document.getElementById('texto')
```

---

# Alterando o conteúdo com `innerHTML`

Depois de encontrar o elemento, posso modificar seu conteúdo:

```javascript
document.getElementById('texto').innerHTML =
    'Segundo texto em JavaScript';
```

Aqui acontecem duas coisas:

**1. Localizo o elemento**

```javascript
document.getElementById('texto')
```

**2. Altero seu conteúdo**

```javascript
.innerHTML = 'Segundo texto em JavaScript';
```

Então:

```html
<p id="texto"></p>
```

passa a ser equivalente a:

```html
<p id="texto">Segundo texto em JavaScript</p>
```

---

**Código completo**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Primeira página em JavaScript</title>
</head>

<body>

    <h1>Primeira página em JavaScript</h1>
    <p id="texto"></p>

    <script>

        // Comentário de uma linha

        /*
            Isto é um comentário
            que contém várias linhas
            de informações
        */

        document.write('Meu primeiro texto em JavaScript');

        // Localiza o elemento que possui id="texto"
        // e altera seu conteúdo.
        document.getElementById('texto').innerHTML =
            'Segundo texto em JavaScript';

    </script>

</body>

</html>
```

---

# HTML + JavaScript

Aqui aparece uma ideia fundamental para o desenvolvimento web:

```
HTML
 ↓
estrutura da página

CSS
 ↓
aparência/estilo

JavaScript
 ↓
comportamento/interação
```

Por enquanto, estou começando a entender a relação:

```
HTML
  ↓
cria <p id="texto">
  ↓
JavaScript
  ↓
encontra id="texto"
  ↓
altera o conteúdo
```

Esse conceito será muito importante quando eu começar a trabalhar com **DOM (Document Object Model)**.

---

# Tipos de dados no HTML + JavaScript

Agora crio outro arquivo HTML para visualizar diferentes tipos de dados.

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Tipo de dados</title>
</head>

<body>

    <h1>Tipo de dados</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de b é: </p>
    <p id="teste3">O valor de c é: </p>
    <p id="teste4">O valor de d é: </p>
    <p id="teste5">O valor de e é: </p>
    <p id="teste6">O valor de f é: </p>
    <p id="teste7">O valor de g é: </p>

    <script>

    </script>

</body>

</html>
```

Aqui tenho sete elementos diferentes:

```text
teste1
teste2
teste3
teste4
teste5
teste6
teste7
```

Cada um possui um `id` diferente para que o JavaScript possa encontrá-lo individualmente.

---

# Declarando diferentes tipos de dados

Dentro do `<script>`:

```javascript
// Definindo as variáveis

var a;
var b = 1;
var c = [1, 2, 3, 4, 5];
var d = ['Verde', 'Amarelo', 'Azul', 'Branco'];
var e = 'JavaScript';
var f = false;
var g = null;
```

Agora vou destrinchar cada uma.

---

**`a` — variável sem valor atribuído**

```javascript
var a;
```

A variável foi declarada, mas nenhum valor foi atribuído.

Nesse caso, seu valor é:

```javascript
undefined
```

Portanto, é importante diferenciar:

```
undefined → não foi atribuído um valor
null      → representa intencionalmente ausência de valor
```

---

**`b` — número**

```javascript
var b = 1;
```

O valor `1` é um número.

No JavaScript, o tipo `Number` é utilizado para números inteiros e decimais.

- **Exemplos:**

```javascript
10
3.14
-5
0
```

---

**`c` — array**

```javascript
var c = [1, 2, 3, 4, 5];
```

Um **array** permite armazenar vários valores em uma única variável.

Posso imaginar como uma sequência de posições:

```
Índice:   0   1   2   3   4
          ↓   ↓   ↓   ↓   ↓
Valor:   [1,  2,  3,  4,  5]
```

**A contagem começa em **0**, não em 1.**

Portanto:

```javascript
c[0] → 1
c[1] → 2
c[2] → 3
c[3] → 4
c[4] → 5
```

---

**`c[2]`**

No código:

```javascript
document.getElementById("teste3").innerHTML += c[2];
```

Estou acessando:

```javascript
c[2]
```

Como os índices começam em zero:

```
c[0] = 1
c[1] = 2
c[2] = 3
```

Portanto:

```javascript
c[2]
```

retorna:

```
3
```

---

**`d` — array de strings**

```javascript
var d = ['Verde', 'Amarelo', 'Azul', 'Branco'];
```

Também é um array, mas agora seus elementos são strings.

```
Índice:    0         1          2        3
           ↓         ↓          ↓        ↓
         Verde    Amarelo      Azul    Branco
```

- **Por exemplo:**

```javascript
d[0]
```

retorna:

```
Verde
```

---

**`e` — String**

```javascript
var e = 'JavaScript';
```

É uma **String**, ou seja, uma sequência de caracteres usada para representar texto.

Também poderia ser:

```javascript
var e = "JavaScript";
```

---

**`f` — Boolean**

```javascript
var f = false;
```

É um valor booleano.

Os valores booleanos são:

```javascript
true
false
```

Eles são muito utilizados em decisões e condições.

- **Por exemplo:**

```javascript
var maiorDeIdade = true;
```

---

**`g` — `null`**

```javascript
var g = null;
```

`null` representa uma ausência intencional de valor.

É diferente de:

```javascript
var a;
```

que resulta em `undefined`.

Uma forma simples de lembrar:

```
undefined → ainda não existe um valor atribuído
null      → eu defini que não há valor
```

---

# Exibindo as variáveis no HTML

Agora utilizo:

```javascript
document.getElementById("teste1").innerHTML += a;
```

O operador:

```javascript
+=
```

significa:

> "Pegue o conteúdo atual e acrescente o novo valor."

- **Por exemplo:**

```html
<p id="teste1">O valor de a é: </p>
```

e:

```javascript
document.getElementById("teste1").innerHTML += a;
```

mantém:

```
O valor de a é:
```

e acrescenta o valor de `a`.

---

**Código completo**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Tipo de dados</title>
</head>

<body>

    <h1>Tipo de dados</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de b é: </p>
    <p id="teste3">O valor de c é: </p>
    <p id="teste4">O valor de d é: </p>
    <p id="teste5">O valor de e é: </p>
    <p id="teste6">O valor de f é: </p>
    <p id="teste7">O valor de g é: </p>

    <script>

        // Definindo as variáveis
        var a;
        var b = 1;
        var c = [1, 2, 3, 4, 5];
        var d = ['Verde', 'Amarelo', 'Azul', 'Branco'];
        var e = 'JavaScript';
        var f = false;
        var g = null;

        // Exibindo o conteúdo de cada variável
        document.getElementById("teste1").innerHTML += a;
        document.getElementById("teste2").innerHTML += b;
        document.getElementById("teste3").innerHTML += c[2];
        document.getElementById("teste4").innerHTML += d;
        document.getElementById("teste5").innerHTML += e;
        document.getElementById("teste6").innerHTML += f;
        document.getElementById("teste7").innerHTML += g;

    </script>

</body>

</html>
```

---

# Variável do tipo objeto

Agora crio:

```
objeto.html
```

HTML inicial:

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável do tipo objeto</title>
</head>

<body>

    <h1>Variável do tipo objeto</h1>
    <p id="dados">Dados do carro: </p>

    <script>

    </script>

</body>

</html>
```

---

**O que é um objeto?**

Um objeto permite agrupar informações relacionadas.

Por exemplo, posso representar um carro:

```
Carro
├── fábrica → Volkswagen
├── modelo  → Jetta
├── cor     → Azul
└── ano     → 2026
```

Cada informação é uma **propriedade** do objeto.

É parecido com uma ficha:

```
┌──────────────────────┐
│ CARRO                │
├──────────────────────┤
│ Fábrica: Volkswagen │
│ Modelo: Jetta        │
│ Cor: Azul            │
│ Ano: 2026            │
└──────────────────────┘
```

---

# Criando o objeto

O código apresentado utiliza:

```javascript
var meuCarro = new Object();
```

Isso cria um novo objeto vazio.

Depois adiciono propriedades:

```javascript
meuCarro.fabrica = 'Volkswagen';
meuCarro.modelo = 'Jetta';
meuCarro.cor = 'Azul';
meuCarro.ano = 2026;
```

Agora o objeto possui:

```
meuCarro
├── fabrica
├── modelo
├── cor
└── ano
```

---

# Acessando propriedades

Posso acessar uma propriedade utilizando:

```javascript
meuCarro.modelo
```

Isso significa:

> "Pegue a propriedade `modelo` do objeto `meuCarro`."

Então:

```javascript
meuCarro.modelo
```

retorna:

```
Jetta
```

Da mesma maneira:

```javascript
meuCarro.cor
```

retorna:

```
Azul
```

---

**Exibindo o objeto na página**

```javascript
document.getElementById('dados').innerHTML +=
    meuCarro.fabrica + '-' +
    meuCarro.modelo + '-' +
    meuCarro.cor + '-' +
    meuCarro.ano;
```

Estou:

1. encontrando o elemento `dados`;
2. pegando a propriedade `fabrica`;
3. pegando `modelo`;
4. pegando `cor`;
5. pegando `ano`;
6. juntando os valores;
7. colocando o resultado no HTML.

Resultado aproximado:

```
Dados do carro: Volkswagen-Jetta-Azul-2026
```

> O nome correto da fabricante é **Volkswagen**.

---

## Operadores incrementais

Agora crio outro arquivo para testar:

```
operadoresincrementais.html
```

Estrutura:

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores incrementais</title>
</head>

<body>

    <h1>Operadores incrementais</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de b é: </p>
    <p id="teste3">O valor de c é: </p>
    <p id="teste4">O valor de d é: </p>

    <script>

    </script>

</body>

</html>
```

---

**`++` e `--`**

Os operadores incrementais são:

```javascript
++
--
```

**Incremento**

```javascript
++
```

adiciona `1`.

- **Exemplo:**

```javascript
var a = 5;
a++;
```

Agora:

```text
a = 6
```

**Decremento**

```javascript
--
```

subtrai `1`.

- **Exemplo:**

```javascript
var a = 5;
a--;
```

Agora:

```
a = 4
```

---

**Pré-fixado e pós-fixado**

Existe uma diferença importante entre:

```javascript
++a
```

e:

```javascript
a++
```

**Pré-incremento**

```javascript
++a
```

Primeiro incrementa e depois utiliza o valor.

**Pós-incremento**

```javascript
a++
```

Primeiro utiliza o valor atual e depois incrementa.

- **Exemplo:**

```javascript
var a = 5;

console.log(++a);
```

Resultado:

```
6
```

Porque primeiro aumentou:

```
5 → 6
```

Agora:

```javascript
var a = 5;

console.log(a++);
```

O valor utilizado na expressão é:

```
5
```

e depois `a` passa a valer:

```
6
```

---

# Analisando o exercício dos incrementos

Código:

```javascript
var a = 1;
var b = 1;
var c = 1;
var d = 5;

a = ++a;
b = b++;
d = --d;

for (var cont = 1; cont <= 3; cont++) {
    c = c + cont;
}
```

Vamos separar.

---

**`a = ++a`**

Inicialmente:

```
a = 1
```

O `++a` incrementa primeiro:

```
1 → 2
```

Então:

```
a = 2
```

---

**`b = b++`**

Aqui existe uma pegadinha importante.

Inicialmente:

```
b = 1
```

O `b++` é pós-incremento.

Na atribuição:

```javascript
b = b++;
```

o valor antigo é utilizado na atribuição e, apesar do incremento ocorrer durante a expressão, a atribuição acaba sobrescrevendo o resultado.

Nesse caso, `b` permanece:

```
b = 1
```

Portanto, essa linha **não é uma forma útil de incrementar uma variável**.

O correto para simplesmente incrementar seria:

```javascript
b++;
```

---

**`d = --d`**

Inicialmente:

```
d = 5
```

O `--d` decrementa primeiro:

```
5 → 4
```

Então:

```
d = 4
```

---

**O `for`**

Agora temos:

```javascript
for (var cont = 1; cont <= 3; cont++) {
    c = c + cont;
}
```

O `for` cria uma repetição.

Ele possui três partes:

```javascript
for (
    var cont = 1;
    cont <= 3;
    cont++
)
```

**1. Inicialização**

```javascript
var cont = 1
```

Começo o contador em `1`.

**2. Condição**

```javascript
cont <= 3
```

Enquanto essa condição for verdadeira, o bloco será executado.

**3. Incremento(*

```javascript
cont++
```

Depois de cada repetição, aumento `cont` em `1`.

---

**Calculando `c`**

Inicialmente:

```
c = 1
```

**Primeira repetição**

```
cont = 1
```

Então:

```
c = c + cont
c = 1 + 1
c = 2
```

**Segunda repetição**

```
cont = 2
```

Então:

```
c = 2 + 2
c = 4
```

**Terceira repetição**

```
cont = 3
```

Então:

```
c = 4 + 3
c = 7
```

Depois:

```
cont = 4
```

A condição:

```
4 <= 3
```

é falsa.

O `for` termina.

Portanto:

```
c = 7
```

---

**Exibindo os resultados**

Finalmente:

```javascript
document.getElementById('teste1').innerHTML += a;
document.getElementById('teste2').innerHTML += b;
document.getElementById('teste3').innerHTML += c;
document.getElementById('teste4').innerHTML += d;
```

Cada linha encontra um `<p>` pelo `id` e acrescenta o valor correspondente.

Os valores finais são:

```
a = 2
b = 1
c = 7
d = 4
```

---

**Código completo do exercício**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores incrementais</title>
</head>

<body>

    <h1>Operadores incrementais</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de b é: </p>
    <p id="teste3">O valor de c é: </p>
    <p id="teste4">O valor de d é: </p>

    <script>

        // Criação das variáveis
        var a = 1;
        var b = 1;
        var c = 1;
        var d = 5;

        // O pré-incremento aumenta o valor antes de utilizá-lo.
        // O pós-incremento aumenta o valor depois de utilizá-lo.

        a = ++a;
        b = b++;
        d = --d;

        for (var cont = 1; cont <= 3; cont++) {
            c = c + cont;
        }

        document.getElementById('teste1').innerHTML += a;
        document.getElementById('teste2').innerHTML += b;
        document.getElementById('teste3').innerHTML += c;
        document.getElementById('teste4').innerHTML += d;

    </script>

</body>

</html>
```

---

**O que eu aprendi nesta parte**

A parte mais importante desta aula não é decorar todas as tags HTML. É começar a entender **como JavaScript conversa com uma página HTML**.

O fluxo básico é:

```
              HTML
               │
               ↓
        Cria elementos
               │
               ↓
       <p id="texto">
               │
               ↓
          JavaScript
               │
               ↓
document.getElementById("texto")
               │
               ↓
          innerHTML
               │
               ↓
     Modifica a página
```

E também comecei a trabalhar com:

* `document.write()`;
* `document.getElementById()`;
* `innerHTML`;
* `id`;
* `<script>`;
* arrays;
* índices de arrays;
* objetos e propriedades;
* `null`;
* `undefined`;
* `true` e `false`;
* `++` e `--`;
* pré e pós-incremento;
* `for`;
* integração entre JavaScript e HTML.

---

**Resumo Relâmpago**

1. **HTML** é utilizado para estruturar o conteúdo da página.
2. `<head>` contém informações/configurações e `<body>` contém o conteúdo da página.
3. `<script>` permite colocar JavaScript dentro do HTML.
4. `document.write()` escreve conteúdo diretamente no documento.
5. `document.getElementById()` localiza um elemento HTML pelo seu `id`.
6. `innerHTML` permite alterar o conteúdo interno de um elemento.
7. Arrays armazenam vários valores e seus índices começam em **0**.
8. Objetos agrupam informações através de **propriedades**, como `meuCarro.modelo`.
9. `++` incrementa e `--` decrementa; a posição do operador determina se o valor é alterado antes ou depois da expressão.
10. O `for` permite repetir um bloco de código enquanto uma condição for verdadeira.

---

# Operadores e Estruturas Condicionais

Nesta parte foram estudados os **operadores comparativos, aritméticos e lógicos**, além das principais **estruturas condicionais** do JavaScript.

Esses conceitos são fundamentais porque permitem que o programa:

* compare valores;
* faça cálculos;
* tome decisões;
* execute determinado código somente quando uma condição for verdadeira;
* escolha entre várias possibilidades.

---

## Operadores Comparativos

Os **operadores comparativos** servem para comparar dois valores.

O resultado de uma comparação é sempre um **Booleano**:

* `true` → verdadeiro;
* `false` → falso.

- **Por exemplo:**

```javascript
1 == 1
```

Resultado:

```
true
```

Já:

```javascript
1 == 2
```

Resultado:

```
false
```

---

**Criando o arquivo `comparativos.html`**

No VS Code, foi criado o arquivo:

```
comparativos.html
```

Estrutura inicial:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores comparativos</title>
</head>
<body>

    <h1>Operadores comparativos</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de a é: </p>
    <p id="teste3">O valor de a é: </p>
    <p id="teste4">O valor de a é: </p>
    <p id="teste5">O valor de a é: </p>
    <p id="teste6">O valor de a é: </p>

    <script>

    </script>

</body>
</html>
```

Os elementos `<p>` possuem IDs diferentes para que o JavaScript possa colocar cada resultado em um local específico da página.

---

# Código completo - Operadores Comparativos 

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores comparativos</title>
</head>
<body>

    <h1>Operadores comparativos</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de a é: </p>
    <p id="teste3">O valor de a é: </p>
    <p id="teste4">O valor de a é: </p>
    <p id="teste5">O valor de a é: </p>
    <p id="teste6">O valor de a é: </p>

    <script>
        // Criação de variáveis
        var a = 1;
        var b = 1;
        var c = '1';
        var d = 2;

        // Impressão dos resultados
        document.getElementById('teste1').innerHTML += a == b;
        document.getElementById('teste2').innerHTML += a === c;
        document.getElementById('teste3').innerHTML += a === b;
        document.getElementById('teste4').innerHTML += a >= b;
        document.getElementById('teste5').innerHTML += a >= d;
        document.getElementById('teste6').innerHTML += a <= c;
    </script>

</body>
</html>
```

**Variáveis**

```javascript
var a = 1;
var b = 1;
var c = '1';
var d = 2;
```

Temos:

| Variável | Valor | Tipo   |
| -------- | ----: | ------ |
| `a`      |   `1` | Number |
| `b`      |   `1` | Number |
| `c`      | `'1'` | String |
| `d`      |   `2` | Number |

Observe que:

```javascript
1
```

é um número, enquanto:

```javascript
'1'
```

é um texto.

Apesar de visualmente serem parecidos, são tipos diferentes.

---

**Igualdade `==`**

```javascript
a == b
```

O operador `==` compara os valores.

- **No exemplo:**

```javascript
a = 1;
b = 1;
```

Então:

```javascript
1 == 1
```

Resultado:

```
true
```

**`==` — igualdade simples**

O operador `==` verifica se os valores são iguais, podendo realizar conversão de tipo.

- **Exemplo:**

```javascript
1 == '1'
```

Resultado:

```
true
```

Isso acontece porque o JavaScript pode converter os tipos durante essa comparação.

---

**Igualdade estrita `===`**

```javascript
a === c
```

Aqui:

```javascript
a = 1;
c = '1';
```

O valor é parecido, mas os tipos são diferentes:

```
a → Number
c → String
```

Portanto:

```javascript
1 === '1'
```

Resultado:

```
false
```

O operador `===` verifica:

1. se o valor é igual;
2. se o tipo é igual.

Por isso ele é chamado de **igualdade estrita**.

**Regra prática**

```
==   → compara valor
===  → compara valor + tipo
```

---

**Maior ou igual `>=`**

```javascript
a >= b
```

Significa:

> `a` é maior ou igual a `b`?

Como:

```
a = 1
b = 1
```

Temos:

```
1 >= 1
```

Resultado:

```
true
```

---

**Menor ou igual `<=`**

```javascript
a <= c
```

Significa:

> `a` é menor ou igual a `c`?

Nesse caso:

```
a = 1
c = '1'
```

Em uma comparação relacional, o JavaScript realiza a conversão necessária para comparar os valores.

Resultado:

```
true
```

---

**Principais operadores comparativos**

| Operador | Significado                |
| -------- | -------------------------- |
| `==`     | igual em valor             |
| `===`    | igual em valor e tipo      |
| `!=`     | diferente em valor         |
| `!==`    | diferente em valor ou tipo |
| `>`      | maior que                  |
| `<`      | menor que                  |
| `>=`     | maior ou igual             |
| `<=`     | menor ou igual             |

---

## Operadores Aritméticos

Os **operadores aritméticos** são utilizados para realizar cálculos.

Foi criado o arquivo:

```text
aritméticos.html
```

Estrutura inicial:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores aritméticos</title>
</head>
<body>

    <h1>Operadores aritméticos</h1>

    <script>

    </script>

</body>
</html>
```

---

# Código completo - Operadores Aritméticos

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores aritméticos</title>
</head>
<body>

    <h1>Operadores aritméticos</h1>

    <script>
        // Número + número = adição
        var resposta = 1 + 2;
        document.write(resposta + '<br>');

        // Booleano + número = adição
        resposta = true + 1;
        document.write(resposta + '<br>');

        // Booleano + Booleano = adição
        var resposta1 = false + false;
        var resposta2 = false + true;
        var resposta3 = true + true;

        document.write(resposta1 + '<br>');
        document.write(resposta2 + '<br>');
        document.write(resposta3 + '<br>');

        // Número + String = concatenação
        resposta = 5 + 'Senac';
        document.write(resposta + '<br>');

        // String + String = concatenação
        resposta = 'Senac' + 'JavaScript';
        document.write(resposta + '<br>');

        // String + Booleano = concatenação
        resposta = 'Senac ' + false;
        document.write(resposta + '<br>');
    </script>

</body>
</html>
```

> **Observação:** `+` pode representar **adição** ou **concatenação**, dependendo dos tipos envolvidos.

---

**Número + número**

```javascript
var resposta = 1 + 2;

document.write(resposta + '<br>');
```

Como os dois valores são números:

```
1 + 2 = 3
```

Resultado:

```
3
```

O:

```html
<br>
```

é uma quebra de linha no HTML.

---

**Booleano + número**

Em operações numéricas, o JavaScript pode converter valores Booleanos:

```
true  → 1
false → 0
```

- **Por exemplo:**

```javascript
resposta = true + 1;
```

O JavaScript interpreta:

```
true → 1
```

Então:

```
1 + 1 = 2
```

Resultado:

```
2
```

---

**Booleano + Booleano**

**`false + false`**

```javascript
var resposta1 = false + false;
```

Convertendo:

```
0 + 0 = 0
```

Resultado:

```
0
```

(*`false + true`**

```javascript
var resposta2 = false + true;
```

Convertendo:

```
0 + 1 = 1
```

Resultado:

```
1
```

**`true + true`**

```javascript
var resposta3 = true + true;
```

Convertendo:

```
1 + 1 = 2
```

Resultado:

```
2
```

---

**Número + String**

Quando uma operação com `+` envolve uma **String**, o comportamento muda.

```javascript
resposta = 5 + 'Senac';
```

Nesse caso não ocorre uma soma numérica.

O JavaScript realiza uma **concatenação**:

```
5 + 'Senac'
```

vira:

```
'5Senac'
```

**Concatenação**

**Concatenação** significa juntar valores.

- **Exemplo:**

```javascript
'Olá ' + 'mundo'
```

Resultado:

```
Olá mundo
```

---

**String + String**

```javascript
resposta = 'Senac' + 'JavaScript';
```

As duas partes são Strings, então são concatenadas:

```
SenacJavaScript
```

Se houver um espaço:

```javascript
resposta = 'Senac ' + 'JavaScript';
```

Resultado:

```
Senac JavaScript
```

---

**String + Booleano**

```javascript
resposta = 'Senac ' + false;
```

Como existe uma String na operação, o resultado é uma concatenação.

O Booleano:

```
false
```

é convertido para sua representação textual.

Resultado:

```
Senac false
```

---

## Operadores Lógicos

Os operadores lógicos trabalham principalmente com valores Booleanos:

```
true
false
```

Os três principais operadores estudados são:

| Operador | Nome | Significado |    |    |
| -------- | ---- | ----------- | -- | -- |
| `&&`     | AND  | E           |    |    |
| `        |      | `           | OR | OU |
| `!`      | NOT  | NÃO         |    |    |

---

**Operador `&&` — E**

O operador:

```javascript
&&
```

significa **E**.

A ideia é:

> Todas as condições precisam ser verdadeiras.

- **Exemplo:**

```javascript
true && true
```

Resultado:

```
true
```

Mas:

```javascript
false && true
```

Resultado:

```
false
```

Uma única condição falsa já faz o resultado lógico ser falso.

### Tabela verdade do `&&`

| A       | B       | A && B  |
| ------- | ------- | ------- |
| `true`  | `true`  | `true`  |
| `true`  | `false` | `false` |
| `false` | `true`  | `false` |
| `false` | `false` | `false` |

---

**Exemplos com `&&`**

```javascript
var resposta = true && true;
```

Resultado:

```
true
```

---

```javascript
resposta = false && false;
```

Resultado:

```
false
```

---

```javascript
resposta = false && true;
```

Resultado:

```
false
```

---

Também podemos colocar uma comparação:

```javascript
resposta = false && (3 == 4);
```

Primeiro:

```javascript
3 == 4
```

é:

```
false
```

Então:

```
false && false
```

Resultado:

```
false
```

---

## `&&` com Strings

O operador lógico `&&` também pode trabalhar com outros valores, não apenas `true` e `false`.

- **Por exemplo:**

```javascript
resposta = 'Senac' && 'JavaScript';
```

Como os dois valores são considerados verdadeiros, o resultado da expressão é o último valor:

```
JavaScript
```

- **Outro exemplo:**

```javascript
resposta = false && 'Senac';
```

Como o primeiro valor já é falso:

```
false
```

o resultado é:

```
false
```

Isso acontece porque o `&&` procura um valor falso; se encontrar, ele pode parar ali.

---

### String vazia

Uma String vazia:

```javascript
''
```

não possui conteúdo.

Ela é considerada um valor **falsy** em JavaScript.

- **Exemplo:**

```javascript
resposta = '' && false;
```

Resultado:

```
''
```

E:

```javascript
resposta = false && '';
```

Resultado:

```
false
```

### Valores truthy e falsy

JavaScript possui valores que são tratados como verdadeiros ou falsos em contextos lógicos.

- **Exemplos:**

```
true       → truthy
'Senac'    → truthy
1          → truthy

false      → falsy
''         → falsy
0          → falsy
null       → falsy
undefined  → falsy
NaN        → falsy
```

---

## Operador `||` — OU

O operador:

```javascript
||
```

significa **OU**.

A lógica é:

> Pelo menos uma das condições precisa ser verdadeira.

### Tabela verdade do `||`

| A       | B       | A || B  |
| ------- | ------- | ------- |
| `true`  | `true`  | `true`  |
| `true`  | `false` | `true`  |
| `false` | `true`  | `true`  |
| `false` | `false` | `false` |

Portanto, diferente do `&&`, basta uma condição verdadeira.

---

- **Exemplos**

```javascript
var resposta = true || true;
```

Resultado:

```
true
```

---

```javascript
resposta = false || true;
```

Resultado:

```
true
```

---

```javascript
resposta = true || false;
```

Resultado:

```
true
```

---

```javascript
resposta = false || (3 == 4);
```

A comparação:

```javascript
3 == 4
```

é falsa.

Então:

```
false || false
```

Resultado:

```
false
```

---

### `||` com Strings

```javascript
resposta = 'Senac' || 'JavaScript';
```

Como `'Senac'` é um valor truthy, o operador `||` retorna esse primeiro valor:

```
Senac
```

Uma forma simples de pensar:

```
&& → procura um valor falso
|| → procura um valor verdadeiro
```

---

## Operador `!` — NOT

O operador:

```javascript
!
```

significa **NÃO** ou **negação**.

Ele inverte o valor lógico.

```javascript
!true
```

vira:

```
false
```

E:

```javascript
!false
```

vira:

```
true
```

### Tabela verdade

| Valor   | `!valor` |
| ------- | -------- |
| `true`  | `false`  |
| `false` | `true`   |

---

- **Exemplos**

```javascript
var resposta = !true;
```

Resultado:

```
false
```

---

```javascript
resposta = !false;
```

Resultado:

```
true
```

---

Com uma String:

```javascript
resposta = !'Senac';
```

Como `'Senac'` é truthy:

```
!'Senac'
```

resulta em:

```
false
```

---

# Estruturas Condicionais

As estruturas condicionais permitem que o programa **tome decisões**.

A ideia básica é:

> Se uma condição for verdadeira, faça determinada coisa.

- **Por exemplo:**

```
Se a média for maior ou igual a 7:
    aluno aprovado
```

Isso é implementado com:

```javascript
if
```

---

## Condicional Simples — `if`

Foi criado o arquivo:

```
condicional-simples.html
```

Estrutura:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional simples</title>
</head>
<body>

    <h1>Estrutura condicional simples</h1>

    <p id="teste"></p>

    <script>

    </script>

</body>
</html>
```

---

# Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional simples</title>
</head>
<body>

    <h1>Estrutura condicional simples</h1>

    <p id="teste"></p>

    <script>
        // Criando a variável
        var media = 7;

        // Criando a condicional simples
        if (media >= 7) {
            resposta = 'Aprovado(a)';
        }

        // Mostrar o resultado
        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

**Entendendo o `if`**

```javascript
if (media >= 7) {
```

Pode ser lido como:

> **Se** a média for maior ou igual a 7...

Depois temos:

```javascript
{
    resposta = 'Aprovado(a)';
}
```

que significa:

> ...execute este bloco de código.

- **No exemplo:**

```
media = 7
```

A condição:

```javascript
media >= 7
```

é verdadeira.

Então:

```javascript
resposta = 'Aprovado(a)';
```

é executado.

---

**Estrutura básica**

```javascript
if (condição) {
    // código executado se a condição for verdadeira
}
```

O `if` significa **se**.

A condição precisa resultar em algo que possa ser avaliado como verdadeiro ou falso.

---

## Condicional Composta — `if...else`

A condicional composta possui dois caminhos:

```
SE for verdadeiro → faça uma coisa
SENÃO → faça outra
```

Foi criado o arquivo:

```
condicional-composta.html
```

---

# Aprovado ou reprovado

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional composta</title>
</head>
<body>

    <h1>Estrutura condicional composta</h1>

    <p id="teste"></p>

    <script>
        // Criando a variável
        var media = 6;

        // Criando a condicional composta
        if (media >= 7) {
            resposta = 'Aprovado(a)';
        } else {
            resposta = 'Reprovado(a)';
        }

        // Mostrar o resultado
        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

Como:

```
media = 6
```

a condição:

```javascript
media >= 7
```

é falsa.

Portanto, o `else` é executado:

```javascript
resposta = 'Reprovado(a)';
```

Resultado:

```text
Reprovado(a)
```

---

**`if...else if...else`**

Podemos ter mais de duas possibilidades.

- **Exemplo:**

```
7 ou mais → Aprovado
6 até menos de 7 → Recuperação
menos de 6 → Reprovado
```

Para isso usamos:

```javascript
else if
```

---

**Código**

```html
<script>
    // Criando a variável
    var media = 6;

    // Criando a condicional composta
    if (media >= 7) {
        resposta = 'Aprovado(a)';
    } else if (media >= 6) {
        resposta = 'Recuperação';
    } else {
        resposta = 'Reprovado(a)';
    }

    // Mostrar o resultado
    document.getElementById('teste').innerHTML = resposta;
</script>
```

**Como o JavaScript verifica?**

Ele testa as condições de cima para baixo.

Com:

```
media = 6
```

Primeiro:

```javascript
media >= 7
```

Resultado:

```
false
```

Então passa para:

```javascript
media >= 6
```

Resultado:

```
true
```

Portanto:

```
Recuperação
```

é atribuído à variável `resposta`.

---

## Condicional Ternário

O **operador ternário** permite escrever uma condição simples de forma mais curta.

Foi criado o arquivo:

```
condicional-ternario.html
```

A estrutura básica é:

```javascript
condição ? valorSeVerdadeiro : valorSeFalso;
```

Podemos interpretar como:

```
Se condição for verdadeira → primeiro valor
Senão → segundo valor
```

---

- **Exemplo**

```javascript
var media = 7;
var resultado = '';

resultado = (media >= 7) ? 'Aprovado(a)' : 'Reprovado(a)';
```

A condição é:

```javascript
media >= 7
```

Se for verdadeira:

```
Aprovado(a)
```

Se for falsa:

```
Reprovado(a)
```

---

# Código completo - Condicional Ternário 

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional ternário</title>
</head>
<body>

    <h1>Estrutura condicional ternário</h1>

    <p id="teste"></p>

    <script>
        // Criando as variáveis
        var media = 7;
        var resultado = '';

        // Condicional ternário
        resultado = (media >= 7)
            ? 'Aprovado(a)'
            : 'Reprovado(a)';

        // Mostrar o resultado
        document.getElementById('teste').innerHTML = resultado;
    </script>

</body>
</html>
```

**Desmontando a expressão**

```javascript
resultado = (media >= 7) ? 'Aprovado(a)' : 'Reprovado(a)';
```

Temos:

```
(media >= 7)
```

→ condição

```
?
```

→ separa a condição dos resultados

```
'Aprovado(a)'
```

→ resultado se for verdadeiro

```
:
```

→ separa verdadeiro e falso

```
'Reprovado(a)'
```

→ resultado se for falso

---

# Ternário com três possibilidades

Também é possível colocar outro ternário dentro do primeiro.

- **Exemplo:**

```javascript
var media = 6;
var resultado = '';

resultado = (media >= 7)
    ? 'Aprovado(a)'
    : (media >= 6)
        ? 'Recuperação'
        : 'Reprovado(a)';
```

A lógica é:

```
media >= 7?
    SIM → Aprovado(a)
    NÃO → media >= 6?
              SIM → Recuperação
              NÃO → Reprovado(a)
```

Com:

```
media = 6
```

o resultado será:

```
Recuperação
```

**Observação**

O ternário aninhado funciona, mas quando existem muitas condições, o `if...else if...else` normalmente fica mais fácil de ler.

---

# Condicional de Escolha — `switch`

Quando temos várias opções baseadas no valor de uma variável, podemos utilizar:

```javascript
switch
```

Ele funciona como uma estrutura de **escolha**.

Foi criado o arquivo:

```text
condicional-escolha.html
```

---

## Exemplo com dias da semana

O programa solicita um número de `1` a `7` e transforma esse número no respectivo dia da semana.

```javascript
var dia = 0;
var resposta = '';

dia = parseInt(prompt('Digite um número entre 1 a 7', ''));
```

---

**`prompt()`**

```javascript
prompt('Digite um número entre 1 a 7', '');
```

Abre uma caixa de diálogo no navegador solicitando uma informação ao usuário.

Por padrão, o valor recebido pelo `prompt()` é uma **String**.

Por isso foi utilizado:

```javascript
parseInt()
```

para converter o valor recebido para um número inteiro.

- **Exemplo:**

```javascript
parseInt('5')
```

resulta em:

```
5
```

---

**Estrutura `switch`**

```javascript
switch (dia) {
    case 1:
        resposta = 'Domingo';
        break;

    case 2:
        resposta = 'Segunda-Feira';
        break;

    case 3:
        resposta = 'Terça-Feira';
        break;

    case 4:
        resposta = 'Quarta-Feira';
        break;

    case 5:
        resposta = 'Quinta-Feira';
        break;

    case 6:
        resposta = 'Sexta-Feira';
        break;

    case 7:
        resposta = 'Sábado';
        break;

    default:
        resposta = 'Dia da semana não existe.';
}
```

**Como funciona?**

Se:

```
dia = 1
```

o JavaScript procura:

```javascript
case 1:
```

e executa:

```javascript
resposta = 'Domingo';
```

Se:

```
dia = 5
```

ele encontra:

```javascript
case 5:
```

e executa:

```javascript
resposta = 'Quinta-Feira';
```

---

**O `break`**

O:

```javascript
break;
```

serve para interromper o `switch` depois que o caso correspondente foi executado.

Sem o `break`, o JavaScript pode continuar executando os próximos `case`.

Portanto, normalmente usamos:

```javascript
case 1:
    resposta = 'Domingo';
    break;
```

---

**O `default`**

O:

```javascript
default:
```

é executado quando nenhum `case` corresponde ao valor informado.

- **Por exemplo, se o usuário digitar:**

```
8
```

não existe:

```javascript
case 8
```

Então o `default` será executado.

No exercício original havia uma mensagem com uma ofensa ao usuário. Para uma aplicação real, é melhor utilizar uma mensagem neutra:

```javascript
default:
    resposta = 'Dia da semana não existe.';
```

---

# Código completo - Condicional Escolha

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional escolha</title>
</head>
<body>

    <h1>Estrutura condicional escolha</h1>

    <p id="teste"></p>

    <script>
        // Criando as variáveis
        var dia = 0;
        var resposta = '';

        // Solicitando um número para o usuário
        dia = parseInt(prompt('Digite um número entre 1 a 7', ''));

        /*
            Vai abrir uma caixa de diálogo no navegador
            pedindo para o usuário digitar um número
            entre 1 e 7.
        */

        // Criando a condicional escolha
        switch (dia) {
            case 1:
                resposta = 'Domingo';
                break;

            case 2:
                resposta = 'Segunda-Feira';
                break;

            case 3:
                resposta = 'Terça-Feira';
                break;

            case 4:
                resposta = 'Quarta-Feira';
                break;

            case 5:
                resposta = 'Quinta-Feira';
                break;

            case 6:
                resposta = 'Sexta-Feira';
                break;

            case 7:
                resposta = 'Sábado';
                break;

            default:
                resposta = 'Dia da semana não existe.';
        }

        // Mostrar o resultado
        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

---

### Comparando as estruturas condicionais

Cada estrutura possui uma finalidade mais adequada.

**`if`**

Usado quando precisamos verificar uma condição.

```javascript
if (media >= 7) {
    resposta = 'Aprovado';
}
```

---

**`if...else`**

Usado quando existem dois caminhos.

```javascript
if (media >= 7) {
    resposta = 'Aprovado';
} else {
    resposta = 'Reprovado';
}
```

---

`if...else if...else`

Usado quando existem várias condições diferentes.

```javascript
if (media >= 7) {
    resposta = 'Aprovado';
} else if (media >= 6) {
    resposta = 'Recuperação';
} else {
    resposta = 'Reprovado';
}
```

---

**Ternário**

Usado principalmente para uma decisão curta.

```javascript
resultado = media >= 7 ? 'Aprovado' : 'Reprovado';
```

---

**`switch`**

Usado quando precisamos escolher entre vários valores específicos.

```javascript
switch (dia) {
    case 1:
        resposta = 'Domingo';
        break;

    case 2:
        resposta = 'Segunda-Feira';
        break;
}
```

---

**Fluxo mental para resolver exercícios**

Ao receber um problema de programação, posso pensar nesta sequência:

```
1. Quais são os dados?
        ↓
2. Quais são os tipos desses dados?
        ↓
3. Preciso fazer algum cálculo?
        ↓
4. Preciso comparar valores?
        ↓
5. Preciso tomar uma decisão?
        ↓
6. Tenho duas possibilidades ou várias?
        ↓
7. Escolho a estrutura adequada:
   if / else / else if / ternário / switch
        ↓
8. Exibo o resultado
```

Isso ajuda a transformar um problema escrito em linguagem natural em código.

---

# Conceitos importantes

**Comparação**

Compara valores e retorna um resultado lógico:

```javascript
a >= b
```

Resultado:

```
true
```

ou:

```text
false
```

---

**Adição**

Quando temos números:

```javascript
1 + 2
```

temos uma soma.

---

**Concatenação**

Quando o `+` envolve uma String:

```javascript
'Olá ' + 'mundo'
```

temos junção de textos.

---

**Lógica `&&`**

Representa **E**:

```javascript
condicao1 && condicao2
```

Normalmente, ambas precisam ser verdadeiras.

---

**Lógica `||`**

Representa **OU**:

```javascript
condicao1 || condicao2
```

Pelo menos uma precisa ser verdadeira.

---

**Negação `!`**

Inverte o valor lógico:

```javascript
!true
```

resulta em:

```
false
```

---

**Condicional**

Permite ao programa tomar decisões:

```javascript
if (condicao) {
    // ação
}
```

---

**Resumo Relâmpago**

1. **Operadores comparativos** comparam valores e produzem `true` ou `false`.
2. `==` compara principalmente o valor, enquanto `===` compara **valor e tipo**.
3. `>`, `<`, `>=` e `<=` fazem comparações numéricas.
4. O `+` pode fazer **adição** ou **concatenação**, dependendo dos valores envolvidos.
5. Em operações numéricas, `true` pode representar `1` e `false` pode representar `0`.
6. `&&` significa **E** e exige que as condições sejam verdadeiras para o resultado lógico ser verdadeiro.
7. `||` significa **OU** e precisa de pelo menos uma condição verdadeira.
8. `!` significa **NÃO** e inverte um valor lógico.
9. `if`, `else if` e `else` permitem criar decisões; o ternário é uma forma curta para decisões simples.
10. `switch`, `case`, `break` e `default` permitem escolher uma ação com base em vários valores possíveis.

---

# Laços de Repetição e Variáveis Acumuladoras

Nesta parte da aula foram estudados os **laços de repetição** e as **variáveis acumuladoras**.

Os principais laços estudados foram:

* `for`
* `while`
* `do...while`

Também foi praticado o uso de:

* contador;
* acumulador;
* `prompt()`;
* `parseInt()`;
* `parseFloat()`;
* `alert()`;
* `innerHTML`;
* repetição para gerar tabuadas;
* repetição para somar valores digitados pelo usuário.

---

## Laços de repetição

Um **laço de repetição** permite executar o mesmo bloco de código várias vezes sem precisar escrever o código repetidamente.

Imagine que precisamos mostrar os números de `1` até `50`.

Sem um laço, seria necessário escrever:

```javascript
document.write(1);
document.write(2);
document.write(3);
// ...
document.write(50);
```

Isso seria trabalhoso e pouco eficiente.

Com um laço, podemos dizer:

> "Comece no 1 e continue enquanto não chegar ao 50."

O JavaScript fará as repetições automaticamente.

Os três principais laços estudados possuem a mesma finalidade geral, mas funcionam de maneiras diferentes.

---

## Laço `for`

O `for` é utilizado quando normalmente sabemos ou conseguimos definir claramente:

* onde a repetição começa;
* qual é a condição para continuar;
* como o contador será alterado.

A estrutura básica é:

```javascript
for (início; condição; incremento) {
    // código que será repetido
}
```

Podemos imaginar:

```
INÍCIO
   ↓
VERIFICA CONDIÇÃO
   ↓
Executa o código
   ↓
Incrementa
   ↓
Volta para a condição
```

---

## Exemplo: tabuada utilizando `for`

Foi criado o arquivo:

```
laco-for.html
```

Estrutura inicial:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição FOR</title>
</head>
<body>

    <h1>Laço de repetição FOR</h1>

    <p id="tabuada"></p>

    <script>
    </script>

</body>
</html>
```

---

### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição FOR</title>
</head>
<body>

    <h1>Laço de repetição FOR</h1>

    <p id="tabuada"></p>

    <script>
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        // Criando a tabuada
        for (cont = 1; cont <= 10; cont++) {

            // Esse laço repete de 1 até 10
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
        }

        // Mostrar o resultado da tabuada
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```

---

**Entendendo o `for`**

A parte mais importante é:

```javascript
for (cont = 1; cont <= 10; cont++) {
```

Essa única linha possui três partes.

**Primeira parte — início**

```javascript
cont = 1
```

O contador começa com `1`.

---

**Segunda parte — condição**

```javascript
cont <= 10
```

Enquanto essa condição for verdadeira, o código será executado.

Ou seja:

```
cont = 1 → executa
cont = 2 → executa
cont = 3 → executa
...
cont = 10 → executa
cont = 11 → para
```

---

**Terceira parte — incremento**

```javascript
cont++
```

Depois de cada repetição, o contador aumenta em 1.

É equivalente a:

```javascript
cont = cont + 1;
```

---

**Gerando a tabuada**

Dentro do `for` temos:

```javascript
resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
```

A variável:

```javascript
num
```

vale:

```
5
```

Enquanto:

```javascript
cont
```

vai de `1` até `10`.

Na primeira repetição:

```
5 x 1 = 5
```

Na segunda:

```
5 x 2 = 10
```

E assim por diante.

No final:

```
5 x 10 = 50
```

A variável `resposta` vai acumulando todas essas linhas.

---

**O operador `+=`**

Aqui:

```javascript
resposta += ...
```

estamos adicionando um novo conteúdo ao que já existe na variável.

É equivalente a:

```javascript
resposta = resposta + ...
```

- **Por exemplo:**

```javascript
var texto = '';

texto += 'Olá';
texto += ' mundo';
```

Resultado:

```
Olá mundo
```

Portanto, `+=` é muito útil quando precisamos **acumular informações** durante um laço.

---

**Exibindo o resultado**

Depois que o laço termina:

```javascript
document.getElementById('tabuada').innerHTML = resposta;
```

O JavaScript:

1. procura o elemento que possui `id="tabuada"`;
2. acessa seu `innerHTML`;
3. coloca dentro dele todo o conteúdo armazenado em `resposta`.

Como `resposta` contém várias linhas com `<br>`, a tabuada aparece organizada na página.

---

## Laço `do...while`

Foi criado o arquivo:

```
laco-do.html
```

O `do...while` possui uma característica muito importante:

> **O código dentro do `do` é executado pelo menos uma vez.**

Sua estrutura é:

```javascript
do {
    // código
} while (condição);
```

A ordem é:

```
Executa o código
       ↓
Verifica a condição
       ↓
Verdadeira? → repete
       ↓
Falsa? → encerra
```

---

### Tabuada utilizando `do...while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição DO</title>
</head>
<body>

    <h1>Laço de repetição DO</h1>

    <p id="tabuada"></p>

    <script>
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        // Criando a tabuada
        do {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';

            cont++;
        } while (cont <= 10);

        // Exibir a tabuada
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```

---

**Diferença entre `for` e `do...while`**

No `for`, normalmente colocamos início, condição e incremento na mesma linha:

```javascript
for (cont = 1; cont <= 10; cont++) {
    // código
}
```

No `do...while`, essas partes ficam separadas:

```javascript
do {
    // código
    cont++;
} while (cont <= 10);
```

A principal diferença é **quando a condição é verificada**.

**`for`**

Primeiro verifica a condição:

```text
Verifica → executa → incrementa
```

**`do...while`**

Primeiro executa:

```
Executa → incrementa → verifica
```

---

**Uma diferença muito importante**

Considere:

```javascript
var cont = 11;

for (cont; cont <= 10; cont++) {
    console.log('Executando: ' + cont);
}
```

A condição:

```javascript
cont <= 10
```

é:

```
11 <= 10
```

Resultado:

```
false
```

Então o `for` não executa nenhuma vez.

Agora:

```javascript
var cont = 11;

do {
    console.log('Executando: ' + cont);

    cont++;
} while (cont <= 10);
```

O `do` executa primeiro:

```
Executando: 11
```

Somente depois o JavaScript verifica:

```
12 <= 10
```

Como é falso, o laço termina.

**Regra para memorizar**

```
FOR
→ verifica antes de executar.

WHILE
→ verifica antes de executar.

DO...WHILE
→ executa antes de verificar.
```

---

#**Quando utilizar `do...while`?**

O `do...while` é especialmente útil quando precisamos que uma ação aconteça **pelo menos uma vez**.

Um exemplo clássico é solicitar uma informação ao usuário.

```javascript
do {
    // pede uma informação
} while (informação inválida);
```

Nesse caso, o usuário precisa receber a primeira solicitação antes que o programa possa verificar se a informação está correta.

---

## Laço `while`

Foi criado o arquivo:

```
laco-while.html
```

O `while` significa:

> **enquanto**

Sua estrutura é:

```javascript
while (condição) {
    // código repetido
}
```

A condição é verificada **antes** da execução.

---

### Tabuada utilizando `while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição WHILE</title>
</head>
<body>

    <h1>Laço de repetição WHILE</h1>

    <p id="tabuada"></p>

    <script>
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        while (cont <= 10) {

            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';

            cont++;
        }

        // Mostrar o resultado
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```

---

**Entendendo o `while`**

A linha:

```javascript
while (cont <= 10) {
```

significa:

> Enquanto `cont` for menor ou igual a `10`, execute o código.

Dentro do bloco:

```javascript
cont++;
```

é fundamental.

Isso faz o contador aumentar:

```
1 → 2 → 3 → 4 → ... → 10 → 11
```

Quando chegar em `11`:

```javascript
11 <= 10
```

será:

```
false
```

e o laço terminará.

---

**Cuidado com o loop infinito**

É muito importante alterar a variável utilizada na condição.

- **Por exemplo:**

```javascript
var cont = 1;

while (cont <= 10) {
    console.log(cont);
}
```

Esse código possui um problema.

`cont` nunca muda.

Ela continua sendo:

```
1
```

Então:

```
1 <= 10
```

continua sendo verdadeiro para sempre.

Resultado: **loop infinito**.

O correto seria:

```javascript
var cont = 1;

while (cont <= 10) {
    console.log(cont);
    cont++;
}
```

Agora o contador avança até a condição ficar falsa.

---

# Comparação dos três laços

| Laço         | Verifica condição | Estrutura                      | Executa pelo menos uma vez? |
| ------------ | ----------------- | ------------------------------ | --------------------------- |
| `for`        | antes             | início + condição + incremento | ❌ Não                       |
| `while`      | antes             | condição separada              | ❌ Não                       |
| `do...while` | depois            | código + condição              | ✅ Sim                       |

Uma forma simples de lembrar:

```
FOR
"Sei a estrutura da repetição."

WHILE
"Enquanto isso for verdadeiro, continue."

DO...WHILE
"Faça primeiro; depois veja se continua."
```

---

### Atividade 1 — Mostrar números de 1 até 50 com `for`

A proposta foi:

> Fazer um algoritmo em JavaScript para exibir os números de 1 até 50 utilizando `for`.

Código corrigido:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 1 - For</title>
</head>
<body>

    <h1>Atividade 1 - For</h1>

    <p id="repetir"></p>

    <script>
        /*
            Faça um algoritmo em JavaScript para exibir
            os números de 1 até 50 usando for.
        */

        var cont = 1;
        var num = '';

        for (cont = 1; cont <= 50; cont++) {
            num += cont + '<br>';
        }

        document.getElementById('repetir').innerHTML = num;
    </script>

</body>
</html>
```

---

**Como funciona**

O `for` começa:

```javascript
cont = 1
```

Depois verifica:

```javascript
cont <= 50
```

Enquanto for verdadeiro:

```javascript
num += cont + '<br>';
```

adiciona o número à String.

Depois:

```javascript
cont++;
```

aumenta o contador.

O resultado será:

```
1
2
3
4
5
...
50
```

---

### Atividade 2 — Mostrar números de 1 até 50 com `do...while`

Código:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 2 - Do...while</title>
</head>
<body>

    <h1>Atividade 2 - Do...while</h1>

    <p id="repetir"></p>

    <script>
        /*
            Faça um algoritmo em JavaScript para exibir
            os números de 1 até 50 usando do...while.
        */

        var cont = 1;
        var num = '';

        do {
            num += cont + '<br>';
            cont++;
        } while (cont <= 50);

        document.getElementById('repetir').innerHTML = num;
    </script>

</body>
</html>
```

A diferença está na estrutura:

```javascript
do {
    // executa primeiro
} while (condição);
```

---

### Atividade 3 — Mostrar números de 1 até 50 com `while`

Código:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 3 - While</title>
</head>
<body>

    <h1>Atividade 3 - While</h1>

    <p id="repetir"></p>

    <script>
        /*
            Faça um algoritmo em JavaScript para exibir
            os números de 1 até 50 usando while.
        */

        var cont = 1;
        var num = '';

        while (cont <= 50) {
            num += cont + '<br>';
            cont++;
        }

        document.getElementById('repetir').innerHTML = num;
    </script>

</body>
</html>
```

---

# Variável acumuladora

Agora foi introduzido um conceito muito importante:

> **Variável acumuladora.**

Uma variável acumuladora é utilizada para guardar e atualizar um resultado durante várias repetições.

- **Por exemplo, queremos somar:**

```
1 + 2 + 3 + 4 + 5
```

Podemos começar com:

```javascript
var total = 0;
```

Depois:

```javascript
total = total + 1;
```

Agora:

```
total = 1
```

Depois:

```javascript
total = total + 2;
```

Agora:

```
total = 3
```

Depois:

```
3 + 3 = 6
```

E assim por diante.

É como uma **caixa** onde vamos colocando os resultados anteriores junto com o próximo valor.

---

## Acumulador x contador

É importante não confundir os dois.

**Contador**

Normalmente serve para controlar quantas vezes o laço foi executado.

```javascript
cont++;
```

- **Exemplo:**

```
1 → 2 → 3 → 4 → 5
```

**Acumulador**

Serve para acumular um resultado.

```javascript
total = total + numero;
```

- **Exemplo:**

```
0
0 + 5 = 5
5 + 3 = 8
8 + 7 = 15
```

**Resumindo**

```
CONTADOR
→ conta.

ACUMULADOR
→ soma/acumula.
```

---

## Atividade — Somar 10 números

Foi criado o arquivo:

```
acumuladora.html
```

Estrutura:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>

    <p id="teste">A soma de todos os números é: </p>

    <script>
    </script>

</body>
</html>
```

---

### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>

    <p id="teste">A soma de todos os números é: </p>

    <script>
        // Contador do loop
        var cont = 1;

        // Acumulador da soma
        var total = 0;

        // Variável para armazenar cada número digitado
        var numero = 0;

        // Informar ao usuário o que ele precisa fazer
        alert('Digite 10 números aleatórios');

        // Criando o laço de repetição
        for (cont = 1; cont <= 10; cont++) {

            numero = parseInt(
                prompt('Digite o ' + cont + 'º número', '')
            );

            total = total + numero;
        }

        // Mostrando o resultado
        document.getElementById('teste').innerHTML += total;
    </script>

</body>
</html>
```

---

**Entendendo o programa passo a passo**

**Contador**

```javascript
var cont = 1;
```

Controla o número da repetição.

O `for` fará:

```
1ª repetição
2ª repetição
3ª repetição
...
10ª repetição
```

---

**Acumulador**

```javascript
var total = 0;
```

Começamos com zero porque ainda não existe nenhum número somado.

---

**Variável temporária**

```javascript
var numero = 0;
```

Essa variável guarda o número digitado na repetição atual.

Ela não é o acumulador.

- **Por exemplo:**

```
numero = 10
total = 25
```

O `numero` representa apenas o valor atual.

O `total` representa tudo que já foi acumulado.

---

**`alert()`**

```javascript
alert('Digite 10 números aleatórios');
```

Mostra uma caixa de alerta no navegador.

Serve para informar ao usuário o que ele deve fazer.

---

**`prompt()`**

```javascript
prompt('Digite o ' + cont + 'º número', '')
```

Abre uma caixa para o usuário digitar um valor.

Como `cont` muda a cada repetição, a mensagem também muda:

```
Digite o 1º número
Digite o 2º número
Digite o 3º número
...
Digite o 10º número
```

---

**`parseInt()`**

O valor recebido pelo `prompt()` é uma String.

Por isso utilizamos:

```javascript
parseInt(...)
```

para transformar o texto em um número inteiro.

- **Exemplo:**

```javascript
parseInt('25')
```

resulta em:

```
25
```

---

**Acumulando a soma**

A linha principal é:

```javascript
total = total + numero;
```

Imagine que o usuário digite:

```
10
20
5
```

O programa fará:

```
total = 0

total = 0 + 10
total = 10

total = 10 + 20
total = 30

total = 30 + 5
total = 35
```

Esse processo continua até os 10 números serem digitados.

---

**Exibindo o resultado**

Depois que o `for` termina:

```javascript
document.getElementById('teste').innerHTML += total;
```

O valor final de `total` é colocado no parágrafo:

```html
<p id="teste">
    A soma de todos os números é:
</p>
```

O `+=` é utilizado porque queremos **manter o texto que já existe** e acrescentar o resultado.

---

## Segundo exercício — Total de vendas

Agora o conceito de acumulador foi aplicado a uma situação mais próxima de um problema real.

O programa deverá:

1. perguntar quantas vendas foram feitas;
2. pedir o valor de cada venda;
3. somar todas as vendas;
4. mostrar o total.

---

### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>

    <p id="teste">O total de vendas foi: </p>

    <script>
        /*
            Código exemplo de controle de quantidade de entradas.

            O usuário informa quantas vendas foram feitas no dia.
            Depois digita os valores de cada venda,
            e o programa calcula o total das vendas.
        */

        // Contador do loop
        var cont = 1;

        // Acumulador das vendas
        var total = 0;

        // Valor de cada venda
        var venda = 0;

        // Quantidade de vendas
        var fim = 0;

        // Solicitar ao usuário a quantidade de vendas do dia
        fim = parseInt(
            prompt('Digite a quantidade de vendas', '')
        );

        // Criando o laço de repetição
        for (cont = 1; cont <= fim; cont++) {

            venda = parseFloat(
                prompt('Digite o valor da ' + cont + 'ª venda', '')
            );

            total = total + venda;
        }

        // Exibir o resultado
        document.getElementById('teste').innerHTML += total;
    </script>

</body>
</html>
```

---

**Entendendo o exercício de vendas**

Aqui temos quatro variáveis:

```javascript
var cont = 1;
var total = 0;
var venda = 0;
var fim = 0;
```

Cada uma possui uma função diferente.

| Variável | Função                         |
| -------- | ------------------------------ |
| `cont`   | controla as repetições         |
| `total`  | acumula os valores das vendas  |
| `venda`  | guarda a venda atual           |
| `fim`    | informa quantas vendas existem |

---

**Quantidade de vendas**

```javascript
fim = parseInt(
    prompt('Digite a quantidade de vendas', '')
);
```

O usuário informa, por exemplo:

```
3
```

Então:

```
fim = 3
```

O `for` será executado três vezes.

---

**Valor de cada venda**

Dentro do `for`:

```javascript
venda = parseFloat(
    prompt('Digite o valor da ' + cont + 'ª venda', '')
);
```

Aqui usamos `parseFloat()` porque uma venda pode possuir casas decimais.

- **Exemplo:**

```
25.50
10.75
8.90
```

`parseFloat()` converte o texto recebido para um número decimal.

---

**Por que `parseFloat()` e não `parseInt()`?**

`parseInt()` trabalha com números inteiros.

- **Exemplo:**

```javascript
parseInt('25')
```

→ `25`

Já `parseFloat()` permite valores com casas decimais:

```javascript
parseFloat('25.50')
```

→ `25.50`

Por isso `parseFloat()` é mais adequado para valores monetários nesse exercício.

---

**Acumulando as vendas**

Suponha que o usuário informe:

```
Quantidade de vendas: 3

Venda 1: 10.50
Venda 2: 20.00
Venda 3: 5.50
```

O programa fará:

```
total = 0

total = 0 + 10.50
total = 10.50

total = 10.50 + 20.00
total = 30.50

total = 30.50 + 5.50
total = 36.00
```

Resultado:

```
O total de vendas foi: 36
```

---

**Estrutura geral de um acumulador**

Um padrão muito importante é:

```javascript
var total = 0;

for (...) {
    total = total + valor;
}
```

Também podemos escrever:

```javascript
total += valor;
```

As duas formas representam a mesma ideia:

```javascript
total = total + valor;
```

e:

```javascript
total += valor;
```

---

**Padrão mental para exercícios com repetição**

Quando um exercício pedir para repetir alguma ação, procurar estas quatro perguntas:

**1. O que controla a repetição?**

Normalmente será o **contador**:

```javascript
var cont = 1;
```

**2. Até quando repetir?**

É a **condição**:

```javascript
cont <= 10
```

**3. O que será feito em cada repetição?**

- **Por exemplo:**

```javascript
numero = parseInt(prompt(...));
```

**4. Preciso guardar/acumular algum resultado?**

Se sim, criar um **acumulador**:

```javascript
var total = 0;
```

e atualizar:

```javascript
total += numero;
```

---

**Contador e acumulador juntos**

É muito comum os dois aparecerem no mesmo programa:

```javascript
var cont = 1;
var total = 0;

for (cont = 1; cont <= 10; cont++) {
    total += numero;
}
```

Nesse caso:

```
cont
↓
controla quantas vezes o código executa

total
↓
guarda o resultado acumulado
```

Essa combinação aparece constantemente em exercícios de programação.

---

# `for`, `while` e `do...while` — visão final

**`for`**

```javascript
for (cont = 1; cont <= 10; cont++) {
    // código
}
```

Ideal quando a estrutura do contador já está bem definida.

---

**`while`**

```javascript
while (condicao) {
    // código
}
```

Verifica a condição **antes** de executar.

Pode executar zero vezes.

---

**`do...while`**

```javascript
do {
    // código
} while (condicao);
```

Executa primeiro e verifica depois.

Executa **pelo menos uma vez**.

---

**Resumo Relâmpago**

1. **Laços de repetição** permitem executar um bloco de código várias vezes.
2. `for` reúne início, condição e incremento na mesma estrutura.
3. `while` verifica a condição antes de executar o bloco.
4. `do...while` executa o bloco primeiro e verifica a condição depois.
5. Por isso, `do...while` sempre executa pelo menos uma vez.
6. Um **contador** controla quantas vezes o laço será executado.
7. Um **acumulador** guarda e atualiza um resultado durante as repetições.
8. `+=` pode ser usado para acumular valores ou textos.
9. `parseInt()` converte entradas para números inteiros e `parseFloat()` permite números decimais.
10. O padrão **contador + condição + acumulador** é uma das bases para resolver exercícios de repetição.

---

# Vetores (Arrays) — Manipulação, Iteração e Métodos Principais

---

**Visão Geral**

Nesta aula, entrei em um dos tópicos mais fundamentais de toda a ciência da computação: os **Vetores (Arrays)**. Aprendi como armazenar múltiplos valores dentro de uma única variável e como utilizar métodos nativos do JavaScript para manipular essas listas.

* **O que é:** Um Vetor (ou Array) é uma estrutura de dados linear que permite guardar uma coleção ordenada de elementos (textos, números, booleanos, objetos ou até outros arrays) sob um único nome de variável.
* **Para que serve:** Evita a necessidade de criar dezenas de variáveis isoladas para guardar dados do mesmo tipo. Em vez de ter `cor1`, `cor2`, `cor3`, agrupamos tudo em um único vetor `cores`.
* **Por que é importante:** Na vida real, os sistemas tratam dados em listas: listas de produtos no carrinho, lista de usuários cadastrados, lista de mensagens de um chat. O domínio de vetores é pré-requisito indispensável para qualquer programador.
* **Ideia principal da aula:** Aprender a criar vetores (com sintaxe literal e construtores), acessar posições específicas via índice, utilizar a propriedade `.length`, percorrer vetores dinamicamente com laços `for` para montar estruturas HTML e utilizar os métodos `.concat()`, `.unshift()` e `.push()`.

---

**Entendendo o Conceito**

Pense em um vetor como uma **caixa organizadora com várias divisórias numeradas**.

```
Vetor 'cores':
 Index:    [ 0 ]       [ 1 ]       [ 2 ]       [ 3 ]
        ┌───────────┬───────────┬───────────┬───────────┐
Valor:  │ 'Verde'   │ 'Amarelo' │  'Azul'   │ 'Branco'  │
        └───────────┴───────────┴───────────┴───────────┘

```

1. **O Nome do Vetor:** É a etiqueta colada na caixa inteira (`cores`).
2. **Os Elementos:** São os itens guardados dentro de cada divisória (`'Verde'`, `'Amarelo'`).
3. **O Índice (Index):** É o número impresso em cima de cada divisória. **No JavaScript, a contagem de índices sempre começa no número 0**.
4. **O Tamanho (`length`):** É a quantidade total de divisórias existentes na caixa (neste exemplo, 4).

**Analogia do Cotidiano**

Imagine um **porta-comprimidos semanal**:

* A caixa inteira é o **Array**.
* Cada gavetinha é uma **posição do vetor**.
* A primeira gavetinha é a posição `0` (Domigo), a segunda é a posição `1` (Segunda), e assim por diante.
* Se você quer tomar o remédio da terça-feira (3º dia), você abre a gaveta de **índice 2**.

---

## Conceitos Fundamentais

**A. Formas de Criar um Vetor**

Existem duas maneiras de declarar um array em JavaScript:

1. **Sintaxe Literal (Recomendada):** Utiliza colchetes `[]`. É a forma mais simples, limpa e performática.

```javascript
   let cores = ['Verde', 'Amarelo', 'Azul'];
   

```

2. **Sintaxe Construtora:** Utiliza a instrução `new Array()`.

```javascript
   let cores = new Array('Verde', 'Amarelo', 'Azul');
   

```

---

**B. Acessando Elementos e a Propriedade `.length`**

Para acessar um item individual do vetor, passamos o índice desejado dentro de colchetes ao lado do nome do vetor:

* **Primeiro elemento:** Sempre estará no índice `0` (`cores[0]`).
* **Tamanho total:** A propriedade `.length` informa quantos itens o vetor contém.
* **Último elemento:** Como o índice começa em `0`, o último elemento sempre estará na posição **`tamanho - 1`** (`cores[cores.length - 1]`).

---

**C. Métodos Principais de Manipulação de Vetores**

**1. `.concat()` — Unindo Vetores (Imutável)**

O método `.concat()` junta dois ou mais vetores em uma nova lista.

* **Importante:** Ele **não altera** os arrays originais; ele retorna um **novo** array resultante da fusão.

**2. `.unshift()` — Adicionando no Início (Mutável)**

O método `.unshift()` insere um ou mais elementos no **começo** (índice 0) do vetor.

* **Efeito colateral:** Ele reindexa todos os elementos antigos para a direita (o que era 0 vira 1, o que era 1 vira 2, etc.) e **modifica o vetor original**.

**3. `.push()` — Adicionando no Final (Mutável)**

O método `.push()` insere um ou mais elementos no **final** do vetor.

* **Efeito colateral:** Aumenta o tamanho do vetor adicionando os itens após o último elemento existente e **modifica o vetor original**.

---

## Código / Exemplos Práticos

### Exemplo 1: Declaração e Acesso Direto por Índice

Demonstração das duas formas de declaração e acesso individual a posições do vetor.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Declaração e Acesso</title>
</head>
<body>
    <h1>Exemplo de Vetor</h1>
    <p id="teste1">Conteúdo do vetor 1: </p>
    <p id="teste2">Conteúdo do vetor 2: </p>
    <p id="teste3">Segunda posição do vetor 1 (índice 1): </p>
    <p id="teste4">Terceira posição do vetor 2 (índice 2): </p>

    <script>
        // Criando vetor com a sintaxe literal (colchetes)
        let cores1 = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Criando vetor com o construtor new Array()
        let cores2 = new Array('Laranja', 'Vermelho', 'Preto', 'Cinza');

        // Exibindo todo o conteúdo do vetor (JavaScript converte para texto separado por vírgulas)
        document.getElementById('teste1').innerHTML += cores1;
        document.getElementById('teste2').innerHTML += cores2;

        // Acessando posições específicas via índice [i]
        document.getElementById('teste3').innerHTML += cores1[1]; // Exibe: Amarelo (2º item)
        document.getElementById('teste4').innerHTML += cores2[2]; // Exibe: Preto (3º item)
    </script>
</body>
</html>

```

---

### Exemplo 2: Descobrindo o Tamanho e Acessando Limites (`.length`)

Como calcular dinamicamente o total de itens e acessar o primeiro e o último elemento sem saber o tamanho fixo do array.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Propriedade Length</title>
</head>
<body>
    <h1>Exemplo de Vetor - Propriedades</h1>
    <p id="teste1">Quantidade de itens do vetor: </p>
    <p id="teste2">Primeiro item do vetor: </p>
    <p id="teste3">Último item do vetor: </p>

    <script>
        let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Exibindo o tamanho total (quantidade de itens)
        document.getElementById('teste1').innerHTML += cores.length; // Exibe: 4

        // Primeiro item (sempre índice 0)
        document.getElementById('teste2').innerHTML += cores[0]; // Exibe: Verde

        // Último item (tamanho - 1 = índice 3)
        document.getElementById('teste3').innerHTML += cores[cores.length - 1]; // Exibe: Branco
    </script>
</body>
</html>

```

---

### Exemplo 3: Percorrendo Vetores com `for` para Gerar HTML Dinâmico

Uso do laço de repetição `for` para varrer todos os elementos de um vetor e montar uma lista não ordenada (`<ul><li>...</li></ul>`).

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Iteração com For</title>
</head>
<body>
    <h1>Lista Dinâmica de Cores</h1>
    <div id="teste"></div>

    <script>
        let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
        let fim = cores.length; // Armazena a quantidade de elementos (4)
        let resultado = '<ul>';  // Abre a tag da lista HTML

        // O laço inicia em 0 e roda enquanto cont for menor que o tamanho (0, 1, 2, 3)
        for (let cont = 0; cont < fim; cont++) {
            resultado += '<li>' + cores[cont] + '</li>';
        }

        resultado += '</ul>'; // Fecha a tag da lista HTML

        // Injeta a estrutura completa de uma só vez no DOM
        document.getElementById('teste').innerHTML = resultado;
    </script>
</body>
</html>

```

---

### Exemplo 4: Unindo Vetores com `.concat()`

Unificação de três vetores distintos em um novo vetor sem alterar as variáveis originais.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Concat</title>
</head>
<body>
    <h1>Unindo Vetores com concat()</h1>
    <p id="teste"></p>

    <script>
        let vetor1 = [1, 2, 3];
        let vetor2 = [4, 5, 6];
        let vetor3 = [7, 8, 9];

        // Cria um NOVO array unindo vetor1, vetor2 e vetor3
        let resultado = vetor1.concat(vetor2, vetor3);

        // Exibe: 1,2,3,4,5,6,7,8,9
        document.getElementById('teste').innerHTML = resultado;
    </script>
</body>
</html>

```

---

### Exemplo 5: Adicionando Elementos no Início com `.unshift()`

Inserção de novos elementos no começo do vetor, alterando a estrutura do array original.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Unshift</title>
</head>
<body>
    <h1>Adicionando Elementos no Início (unshift)</h1>
    <p id="teste1">Vetor original: </p>
    <p id="teste2">Vetor após unshift: </p>

    <script>
        let vetor = [2, 3, 4, 5, 6];

        document.getElementById('teste1').innerHTML += vetor; // Exibe: 2,3,4,5,6

        // Adiciona 0 e 1 no início do array
        vetor.unshift(0, 1);

        document.getElementById('teste2').innerHTML += vetor; // Exibe: 0,1,2,3,4,5,6
    </script>
</body>
</html>

```

---

### Exemplo 6: Adicionando Elementos no Final com `.push()`

Inserção de novos elementos no final do vetor.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Push</title>
</head>
<body>
    <h1>Adicionando Elementos no Final (push)</h1>
    <p id="teste1">Vetor original: </p>
    <p id="teste2">Vetor após push: </p>

    <script>
        let vetor = [1, 2, 3, 4, 5];

        document.getElementById('teste1').innerHTML += vetor; // Exibe: 1,2,3,4,5

        // Adiciona 6 e 7 no final do array
        vetor.push(6, 7);

        document.getElementById('teste2').innerHTML += vetor; // Exibe: 1,2,3,4,5,6,7
    </script>
</body>
</html>

```

---

### Exemplo 7: Atividade Prática — Gerenciador de Times de Futebol

Exercício integrando a declaração de vetores e a aplicação combinada dos métodos `.unshift()` e `.push()`.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade Prática - Manipulação de Times</title>
</head>
<body>
    <h1>Atividade Prática - Vetores (unshift e push)</h1>
    <p id="timesi">Times iniciais: </p>
    <p id="timec">Times após inserção no começo: </p>
    <p id="timef">Times após inserção no final: </p>

    <script>
        // 1. Criar vetor inicial com 4 times de futebol
        let times = ['Corinthians', 'Palmeiras', 'Grêmio', 'Vasco'];
        document.getElementById('timesi').innerHTML += times.join(', ');

        // 2. Inserir 2 times no início do vetor
        times.unshift('Flamengo', 'Ceará');
        document.getElementById('timec').innerHTML += times.join(', ');

        // 3. Inserir 2 times no final do vetor
        times.push('Fortaleza', 'Internacional');
        document.getElementById('timef').innerHTML += times.join(', ');
    </script>
</body>
</html>

```

---

**Desmontando o Código**

**A. Desmontando a Fórmula do Último Elemento: `cores[cores.length - 1]`**

1. Suponha que o vetor `cores` possua 4 elementos: `['Verde', 'Amarelo', 'Azul', 'Branco']`.
2. A propriedade `cores.length` retorna **`4`** (quantidade total de itens).
3. As posições válidas dos índices são: `0`, `1`, `2` e `3`.
4. Se tentássemos acessar `cores[4]`, o JavaScript retornaria `undefined`, pois a posição 4 não existe!
5. Subtraindo `1` do tamanho total (`4 - 1`), obtemos o índice exato **`3`**, que corresponde à última posição (`'Branco'`).

---

**B. Desmontando a Iteração do Laço `for` com Array:**

```javascript
for (let cont = 0; cont < fim; cont++) {
    resultado += '<li>' + cores[cont] + '</li>';
}

```

* **`let cont = 0`**: O contador começa obrigatoriamente em `0`, porque o primeiro índice de um array é `0`.
* **`cont < fim`**: A condição usa o operador estritamente menor `<` (e não `<=`). Se `fim = 4`, o laço vai rodar para `cont` valendo `0`, `1`, `2` e `3`. Quando `cont` virar `4`, o teste `4 < 4` resulta em `false` e o laço para, evitando acessar um índice inexistente.
* **`cores[cont]`**: A cada volta, a variável `cont` assume o valor do índice atual, resgatando a cor daquela posição exata.

---

**C. Desmontando a diferença entre `.concat()`, `.unshift()` e `.push()`:**

* `let novo = v1.concat(v2)` ➔ Preserva `v1` e `v2` intactos. Cria uma terceira variável `novo` na memória RAM.
* `v1.unshift('X')` ➔ Pega o vetor `v1` existente, empurra todos os itens uma casa para a direita e grava `'X'` no índice `0`.
* `v1.push('Y')` ➔ Pega o vetor `v1` existente e pendura `'Y'` logo após o último item.

---

## Passo a Passo: Construindo uma Lista HTML a partir de um Array

```
1. Declarar o Vetor:
   Crie o vetor com os dados brutos (ex: let produtos = ['Arroz', 'Feijão', 'Batata']).

2. Criar a Variável Acumuladora de HTML:
   Inicialize uma string com a tag de abertura da lista: let html = '<ul>';

3. Medir o Tamanho do Vetor:
   Armazene o tamanho em uma variável para evitar reavaliar a propriedade a cada volta: let total = produtos.length;

4. Percorrer o Vetor com o Laço For:
   Crie um laço que vai de index = 0 até index < total.
   A cada volta, concatene a tag <li>: html += `<li>${produtos[index]}</li>`;

5. Fechar a Tag da Lista:
   Após a saída do laço, adicione a tag de fechamento: html += '</ul>';

6. Injetar no DOM:
   Use document.getElementById('id').innerHTML = html para renderizar a lista na tela de uma só vez.

```

---

# Tabelas Comparativas

**Comparativo de Métodos de Arrays**

| Método | Onde Adiciona/Une? | Altera o Array Original? | O que Retorna? |
| --- | --- | --- | --- |
| **`.concat()`** | Une múltiplos arrays | ❌ **Não** (Imutável) | Retorna um **novo array** resultante. |
| **`.unshift()`** | Adiciona no **início** (índice 0) | ✅ **Sim** (Mutável) | Retorna o **novo tamanho** (`length`) do array. |
| **`.push()`** | Adiciona no **final** | ✅ **Sim** (Mutável) | Retorna o **novo tamanho** (`length`) do array. |

---

**Formas de Declaração de Vetores**

| Sintaxe | Exemplo | Recomendação | Motivo |
| --- | --- | --- | --- |
| **Literal `[]**` | `let a = [1, 2, 3];` | ⭐ **Altamente Recomendado** | Sintaxe mais rápida, enxuta e padrão da indústria. |
| **Construtor `new Array()**` | `let a = new Array(1, 2, 3);` | ⚠️ **Evitar** | Mais verboso e pode gerar comportamentos confusos se passado apenas um número inteiro `new Array(5)`. |

---

## Erros Comuns e Cuidados

**1. Tentar Acessar o Último Elemento Usando `array[array.length]`**

* **Incorreto:** `let ultimo = cores[cores.length];`
* **Resultado:** Retorna `undefined`.
* **Motivo:** Se um array tem 4 elementos, seus índices são `0, 1, 2, 3`. A propriedade `.length` vale `4`. Tentar acessar `cores[4]` busca uma posição que não existe.
* **Correto:** `let ultimo = cores[cores.length - 1];`

**2. Acreditar que `.concat()` Altera o Vetor Original**

* **Incorreto:**

```javascript
  let v1 = [1, 2];
  let v2 = [3, 4];
  v1.concat(v2); // Tenta concatenar sem guardar a resposta
  console.log(v1); // Exibe [1, 2] - O vetor não mudou!
  

```

* **Correto:**

```javascript
  let resultado = v1.concat(v2); // O retorno precisa ser armazenado numa variável
  

```

**3. Usar `<=` no Laço `for` com `.length`**

* **Incorreto:** `for (let i = 0; i <= cores.length; i++)`
* **Sintoma:** O laço tenta dar uma volta a mais do que a quantidade de itens, gerando uma tag `<li>undefined</li>` no final da lista.
* **Correto:** Usar obrigatoriamente `<` (`i < cores.length`) ou subtrair 1 (`i <= cores.length - 1`).

---

**Correções Técnicas das Minhas Anotações**

Foram feitas as seguintes correções diretas nos trechos fornecidos do rascunho original:

1. **Ortografia de Nomes de Times e Variáveis:** Corrigida a grafia de `'Corinthias'` para `'Corinthians'` na Atividade 4 e separados todos os nomes de variáveis colados (`varcores`, `varvetor`, `varresultado`).
2. **Uso de `.join(', ')` na Exibição:** Ao exibir o array no DOM em tarefas textuais, é boa prática utilizar o método `.join(', ')` para adicionar espaço entre as vírgulas, melhorando a legibilidade na tela do navegador (ex: `Corinthians, Palmeiras` em vez de `Corinthians,Palmeiras`).
3. **Comentário sobre `new Array()`:** Na anotação original constava que `new Array` *"pode ser sobrescrito"*. A explicação foi ajustada tecnicamente: o método construtor cria uma instância da classe `Array`, mas pode apresentar comportamentos ambíguos quando invocado com um único argumento numérico `new Array(5)` (que cria um array vazio de 5 posições, e não um array com o número 5).
4. **Substituição de `var` por `let`:** Todas as declarações de vetores foram atualizadas para a sintaxe moderna `let` / `const`.

---

**Aprofundamento e Boas Práticas**

**A. O Método Moderno `.at()` para Índices Negativos**

No JavaScript moderno (ES2022+), existe um método alternativo para acessar o último elemento sem precisar escrever `array[array.length - 1]`. É o método **`.at()`**:

```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

// Acessa o último elemento passando índice negativo
console.log(cores.at(-1)); // Exibe: 'Branco'
console.log(cores.at(-2)); // Exibe: 'Azul' (penúltimo)

```

**B. O Operador Spread (`...`) como alternativa ao `.concat()` e `.push()`**

Em projetos modernos com ES6+, costuma-se usar o **Operador Spread (`...`)** para unificar vetores. Ele "desempacota" os itens de um array dentro de outro:

```javascript
let v1 = [1, 2, 3];
let v2 = [4, 5, 6];

// Unindo vetores com Spread operator
let juncao = [...v1, ...v2]; // Resulta em [1, 2, 3, 4, 5, 6]

// Adicionando item no início sem unshift
let novoInicio = ['Zero', ...v1]; // Resulta em ['Zero', 1, 2, 3]

```

---

**Resumo Relâmpago**

1. Vetores (Arrays) armazenam múltiplos valores organizados sob um único nome de variável.
2. A criação de vetores deve ser feita preferencialmente pela sintaxe literal de colchetes `[]`.
3. A contagem de índices no JavaScript sempre inicia na posição `0`.
4. A propriedade `.length` retorna a quantidade total de elementos presentes no vetor.
5. O último elemento do vetor é acessado dinamicamente através da fórmula `array[array.length - 1]`.
6. Para percorrer um vetor com laços `for`, a condição de parada deve ser `índice < array.length`.
7. O método `.concat()` une dois ou mais vetores em um novo array sem alterar os originais.
8. O método `.unshift()` insere elementos no início do vetor e altera o array original.
9. O método `.push()` insere elementos no final do vetor e altera o array original.
10. Injetar o HTML gerado pelo laço `for` de uma só vez no DOM evita lentidão na página web.

---

## Guia Rápido de Memorização

* **Criar Array:** `let lista = ['A', 'B', 'C'];`
* **Primeiro Item:** `lista[0]`
* **Último Item:** `lista[lista.length - 1]` ou `lista.at(-1)`
* **Tamanho do Array:** `lista.length`
* **Adicionar no Início (Começo):** `lista.unshift('Item')`
* **Adicionar no Final (Fim):** `lista.push('Item')`
* **Juntar dois Arrays:** `let novo = array1.concat(array2)`
* **Estrutura para Percorrer Array:**

```javascript
  for (let i = 0; i < array.length; i++) {
      console.log(array[i]);
  }

```

---

# Controle de Fluxo (Break/Continue), Funções em JavaScript e Modularização de Código

---

**Visão Geral**

Nesta aula, avancei em dois pilares essenciais da lógica e da arquitetura de software: o **controle fino de laços de repetição** (usando `break` e `continue`) e a **criação de Funções**, aprendendo também a organizar o projeto separando o código JavaScript em arquivos externos `.js`.

* **O que é:**

* *Controle de Fluxo (`break`/`continue`):* Instruções que alteram a execução normal de um laço de repetição antes que ele atinja sua condição de parada final.
* *Funções:* Blocos de código reutilizáveis projetados para realizar uma tarefa específica. Podem receber dados (parâmetros) e devolver um resultado (`return`).
* *Modularização:* Técnica de separar o HTML (estrutura) do JavaScript (comportamento/lógica) em arquivos distintos.


* **Para que serve:**

* `break` interrompe e encerra um laço imediatamente;
* `continue` pula apenas a iteração atual e passa para a próxima;
* Funções evitam a repetição de código (*DRY - Don't Repeat Yourself*);
* Arquivos `.js` externos tornam o sistema organizado, modular e fácil de manter.


* **Por que é importante:**

Nenhum sistema profissional escreve o mesmo cálculo várias vezes ou mantém milhares de linhas de script dentro do HTML. Aprender a isolar a lógica em funções e arquivos externos é o primeiro passo para pensar como um desenvolvedor de verdade.

* **Ideia principal da aula:**

Dominar a interrupção de loops, entender a diferença entre funções com e sem parâmetros, manipular o comando `return` e conectar arquivos HTML a scripts JavaScript externos usando o atalho de criação rápida do VS Code.

---

**Entendendo o Conceito**

## O Desvio de Fluxo no Loop

Normalmente, um laço `for` ou `while` executa todas as suas voltas do início ao fim. No entanto, às vezes precisamos intervir durante o percurso:

* **`break` (O Freio de Mão):** Interrompe o laço e expulsa a execução para fora dele imediatamente.
* **`continue` (A Lomba/Pulo):** Ignora tudo o que está abaixo dele **naquela volta específica**, mas não cancela o laço — ele pula direto para o incremento da próxima volta.

---

# O Conceito de Função (A Caixa-Preta)

Uma **função** funciona exatamente como uma **máquina** ou um **eletrodoméstico**:

```
[ Entradas / Parâmetros ] ───► ┌─────────────────────────┐
                               │  MÁQUINA / FUNÇÃO       │
                               │ (Processa a lógica)     │ ───► [ Saída / Return ]
                               └─────────────────────────┘

```

1. **Parâmetros (Entrada):**

São os ingredientes ou dados que você entrega para a máquina (ex: dois números para somar).

2. **Corpo da Função (Processamento):**

É o trabalho interno que a máquina realiza longe dos olhos do usuário.

3. **`return` (Saída):**

É o produto final pronto que a máquina devolve para quem a chamou.

> Analogia do Cotidiano

Imagine um **Micro-ondas**:

* O micro-ondas é a **função** `esquentarAlimento()`.
* O prato de comida e o tempo em segundos são os **parâmetros** que você passa para ele.
* O processo de esquentar é o **corpo da função**.
* O "bip" com a comida quente entregue é o **`return`**.
* Se você apenas apertar o botão "Pipoca" sem colocar nada dentro, é uma **função sem parâmetro**: ela já tem um tempo e potência fixos programados dentro dela.

---

## Conceitos Fundamentais

**Interruptores de Laço: `break` vs `continue`**

```javascript
// O laço iria de 0 a 10...
for (let cont = 0; cont <= 10; cont++) {
    if (cont === 8) {
        break; // Para no 8. Não executa nem exibe o 8, 9 ou 10.
    }
}

for (let cont = 0; cont <= 10; cont++) {
    if (cont === 8) {
        continue; // Pula o 8. Não exibe o 8, mas exibe o 9 e o 10 normalmente.
    }
}

```

---

**Anatomia de uma Função em JavaScript**

```javascript
function nomeDaFuncao(parametro1, parametro2) {
    // Bloco de código / Lógica
    let resultado = parametro1 + parametro2;
    
    return resultado; // Devolve o valor para quem chamou
}

```

1. **`function`:** Palavra-chave obrigatória para declarar uma função.

2. **Nome da Função:** Segue as regras de identificadores (deve ser claro e descrever uma ação, como `Soma`, `CalcularMedia`, `mostraTexto`).

3. **Parâmetros `(a, b)`:** Variáveis locais criadas para receber os valores externos (chamados de **argumentos**) quando a função é invocada.

4. **Instrução `return`:** Encerra a execução da função e envia o resultado de volta para o ponto onde a função foi chamada. Se não houver `return`, a função executa a tarefa e retorna `undefined` por padrão.

---

**Separação de Responsabilidades: HTML vs JS Externo**

Em vez de poluir a página web escrevendo código dentro da tag `<script>`, criamos um arquivo com extensão `.js` e fazemos a ligação através do atributo `src`:

```html
<!-- No arquivo HTML -->
<script src="02-funcao-com-parametros.js"></script>

```

## Dica de Produtividade no VS Code:

Para criar o arquivo `.js` externo rapidamente pelo HTML:

1. Escreva `<script src="nomeDoArquivo.js"></script>`.
2. Mantenha a tecla **`Ctrl`** pressionada e clique sobre o caminho `"nomeDoArquivo.js"`.
3. O VS Code perguntará se você deseja criar o arquivo. Clique em **Create File**. O arquivo abrirá pronto para digitar o código!

---

### Código / Exemplos Práticos

**Exemplo 1: Interrompendo o Laço com `break` (`break.html`)**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle de Fluxo - break</title>
</head>
<body>
    <h1>Controle de Fluxo - break</h1>
    <p id="teste"></p>

    <script>
        let resposta = '';

        for (let cont = 0; cont <= 10; cont++) {
            // Quando a variável atinge 8, o laço é cancelado imediatamente
            if (cont === 8) {
                break;
            }
            resposta += 'Valor da variável é: ' + cont + '<br/>';
        }

        // Exibe os valores de 0 até 7
        document.getElementById('teste').innerHTML = resposta;
    </script>
</body>
</html>

```

---

**Exemplo 2: Pulando uma Iteração com `continue` (`continue.html`)**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle de Fluxo - continue</title>
</head>
<body>
    <h1>Controle de Fluxo - continue</h1>
    <p id="teste"></p>

    <script>
        let resposta = '';

        for (let cont = 0; cont <= 10; cont++) {
            // Quando cont é 8, pula a adição desse valor e vai direto para o cont = 9
            if (cont === 8) {
                continue;
            }
            resposta += 'Valor da variável é: ' + cont + '<br/>';
        }

        // Exibe 0, 1, 2, 3, 4, 5, 6, 7, 9, 10 (o 8 é omitido)
        document.getElementById('teste').innerHTML = resposta;
    </script>
</body>
</html>

```

---

**Exemplo 3: Função Sem Parâmetros Disparada por Botão (`funcao-sem-parametro.html`)**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função sem Parâmetro</title>
</head>
<body>
    <h1>Função sem Parâmetro</h1>
    <p id="teste"></p>
    
    <!-- O evento onclick chama a função mostraTexto() quando o usuário clica -->
    <button type="button" onclick="mostraTexto();">Mostrar Dados</button>

    <script>
        // Declaração da função sem parâmetros de entrada
        function mostraTexto() {
            let texto = 'Linguagem JavaScript<br/>';
            let media = ((2 + 5 + 8) / 3) + '<br/>'; // Média calculada = 5
            let resposta = true;

            // Insere os dados concatenados dentro do parágrafo
            document.getElementById('teste').innerHTML = texto + media + resposta;
        }
    </script>
</body>
</html>

```

---

**Exemplo 4: Função Com Parâmetros e Arquivo JS Externo**

**Arquivo HTML (`funcao-com-parametros.html`):**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função com Parâmetros</title>
</head>
<body>
    <h1>Função com Parâmetros</h1>
    <p id="teste">A soma dos números é: </p>

    <!-- Conexão com o script JS externo -->
    <script src="02-funcao-com-parametros.js"></script>
</body>
</html>

```

**Arquivo JS (`02-funcao-com-parametros.js`):**

```javascript
// Declaração da função com dois parâmetros (a, b)
function Soma(a, b) {
    return a + b; // Retorna a soma matemática pura sem mexer no DOM
}

// Declaração de variáveis locais
let num1 = 0;
let num2 = 0;

// Solicita dados ao usuário via prompt e converte em números inteiros
num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;

// Invoca a função Soma passando num1 e num2 como argumentos e anexa ao DOM
document.getElementById('teste').innerHTML += Soma(num1, num2);

```

---

**Exemplo 5: Calculadora com 4 Funções Matemáticas e Eventos de Botão**

**Arquivo HTML (`calculadora-botoes.html`):**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Calculadora com Funções e Botões</title>
</head>
<body>
    <h1>Calculadora com Funções e Parâmetros</h1>
    
    <p id="teste1">A soma dos números é: </p>
    <p id="teste2">A subtração dos números é: </p>
    <p id="teste3">A multiplicação dos números é: </p>
    <p id="teste4">A divisão dos números é: </p>

    <!-- Os botões disparam as funções específicas injetando o retorno no HTML -->
    <button type="button" onclick="document.getElementById('teste1').innerHTML += Soma(num1, num2);">Soma</button>
    <button type="button" onclick="document.getElementById('teste2').innerHTML += Sub(num1, num2);">Subtração</button>
    <button type="button" onclick="document.getElementById('teste3').innerHTML += Mult(num1, num2);">Multiplicação</button>
    <button type="button" onclick="document.getElementById('teste4').innerHTML += Div(num1, num2);">Divisão</button>

    <!-- Script externo com a lógica das funções -->
    <script src="03-funcao-com-parametros.js"></script>
</body>
</html>

```

**Arquivo JS (`03-funcao-com-parametros.js`):**

```javascript
// Módulo de Funções Aritméticas (Retornam valores puros)
function Soma(a, b) {
    return a + b;
}

function Sub(a, b) {
    return a - b;
}

function Mult(a, b) {
    return a * b;
}

function Div(a, b) {
    return a / b;
}

// Variáveis globais acessíveis pelos handlers onclick do HTML
let num1 = 0;
let num2 = 0;

// O prompt é executado imediatamente ao carregar a página
num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;

```

---

**Exemplo 6: Sistema de Média Escolar com Função de 4 Parâmetros**

**Arquivo HTML (`media-aluno.html`):**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Cálculo de Média do Aluno</title>
</head>
<body>
    <h1>Cálculo de Média Escolar</h1>
    <p id="teste">A média do(a) aluno(a) é: </p>

    <script src="04-funcao-com-parametros.js"></script>
</body>
</html>

```

**Arquivo JS (`04-funcao-com-parametros.js`):**

```javascript
// Função que recebe 4 notas e calcula a média aritmética
function Media(a, b, c, d) {
    return (a + b + c + d) / 4;
}

// Variáveis para armazenar as notas
let nota1 = 0, nota2 = 0, nota3 = 0, nota4 = 0;

alert('Informe as 4 notas do(a) aluno(a)');

// Captura e conversão das 4 notas
nota1 = parseFloat(prompt('Digite a 1ª nota:', '0')) || 0;
nota2 = parseFloat(prompt('Digite a 2ª nota:', '0')) || 0;
nota3 = parseFloat(prompt('Digite a 3ª nota:', '0')) || 0;
nota4 = parseFloat(prompt('Digite a 4ª nota:', '0')) || 0;

// Exibição do resultado da média invocado com a função
document.getElementById('teste').innerHTML += Media(nota1, nota2, nota3, nota4).toFixed(1);

```

---

**Desmontando o Código**

**Desmontando o Funcionamento do `break` no Exemplo 1:**

1. O laço `for` inicia com `cont = 0`.
2. A cada ciclo, imprime o texto no padrão `"Valor da variável é: X"`.
3. Quando `cont` passa de 7 para **8**, o bloco condicional `if (cont === 8)` avalia como **verdadeiro**.
4. A instrução **`break`** é disparada.
5. O laço é **destruído instantaneamente**. A linha `resposta += ...` **não é executada** para o valor 8.
6. O programa avança para a linha seguinte fora do laço (`document.getElementById...`), exibindo o resultado até o 7.

---

**Desmontando o Funcionamento de `Media(nota1, nota2, nota3, nota4)`:**

1. Suponha que o usuário digitou as notas `8`, `7`, `6` e `9`.
2. O JavaScript chama a função `Media(8, 7, 6, 9)`.
3. Os argumentos são associados aos parâmetros em ordem posicional:
* `a = 8`, `b = 7`, `c = 6`, `d = 9`.


4. A expressão interna calcula: $(8 + 7 + 6 + 9) / 4 = 30 / 4 = 7.5$.
5. O comando `return 7.5` devolve o valor numérico `7.5` para o ponto da chamada.
6. `.innerHTML += 7.5` anexa o texto no parágrafo HTML.

---

**Passo a Passo: Criando e Ligando Arquivos JavaScript Externos**

```
1. No VS Code, crie a pasta do projeto e o arquivo HTML (ex: index.html).
2. Escreva a estrutura HTML5 padrão.
3. Dentro do <body>, adicione a tag informando o caminho do script externo:
   <script src="meuscript.js"></script>
4. Atalho de criação: Pressione e segure `Ctrl` e dê um clique no texto "meuscript.js".
5. Clique na opção "Create File" que aparecerá no topo do VS Code.
6. Escreva APENAS código JavaScript no novo arquivo (NÃO coloque a tag <script> dentro de arquivos .js!).
7. Salve ambos os arquivos com Ctrl + S e abra o HTML no navegador.

```

---

## Tabelas Comparativas

**`break` vs `continue`**

| Característica | `break` | `continue` |
| --- | --- | --- |
| **Ação no Laço** | Interrompe e **encerra o laço completamente**. | Pula apenas a **volta atual** e vai para a próxima. |
| **Próxima Linha Executada** | A primeira linha de código **fora/após** o laço. | O incremento (`cont++`) e o teste da **próxima volta**. |
| **Uso Comum** | Parar uma busca quando o item é encontrado. | Ignorar dados inválidos ou números pares/ímpares. |

---

**Funções Sem Parâmetro vs Funções Com Parâmetros**

| Tipo de Função | Recebe Dados Externos? | Flexibilidade | Exemplo de Uso |
| --- | --- | --- | --- |
| **Sem Parâmetro** | Não | Baixa (Sempre faz a mesma coisa exata). | Exibir um aviso fixo, limpar uma tela. |
| **Com Parâmetros** | Sim | Alta (Trabalha com dados dinâmicos). | Somar 2 números quaisquer, calcular médias. |

---

**Script Interno vs Script Externo**

| Abordagem | Onde fica o código JS? | Vantagem | Desvantagem |
| --- | --- | --- | --- |
| **Script Interno** | Dentro de `<script>` no arquivo HTML | Fácil de testar em trechos muito pequenos | Polui o HTML e dificulta o reuso em outras páginas |
| **Script Externo** | Em um arquivo `.js` separado | **Código limpo**, modular e reutilizável em várias páginas | Exige atenção aos caminhos de arquivo (`src`) |

---

## Erros Comuns e Cuidados

**Colocar Tags HTML `<script>` Dentro de Arquivos `.js`**

* **Erro:** Escrever `<script> let x = 10; </script>` dentro do arquivo `meuscript.js`.
* **Regra de Ouro:** Arquivos `.js` contêm **somente código JavaScript puro**. Tags HTML só pertencem a arquivos `.html`.

**Confusão de Nomes em Parâmetros vs Argumentos**

* **Parâmetros:** São as variáveis da **definição** da função (ex: `a` e `b` em `function Soma(a, b)`).
* **Argumentos:** São os **valores reais** passados na hora de chamar a função (ex: `num1` e `num2` em `Soma(num1, num2)`).

**Nome de Arquivo com Dupla Extensão (`.html.html`)**

* **Erro Comum:** Digitar `funcao.html` na caixa de criação do VS Code quando a opção de tipo já insere o `.html`, resultando em `funcao.html.html`.
* **Solução:** Atente-se à barra de arquivos do VS Code para garantir extensões limpas como `index.html` e `script.js`.

---

## Aprofundamento e Boas Práticas

**Funções Puras vs Manipulação Direta do DOM**

Percebeu que as nossas funções de cálculo como `Soma(a, b)` apenas fazem a conta e usam `return a + b;`, sem utilizar `document.getElementById` dentro delas?

Isso é uma **boa prática de arquitetura de software** chamada **Função Pura**:

* A função foca exclusivamente em **processar dados** (calcular).
* Quem chamou a função decide o que fazer com o resultado (exibir na tela, salvar em banco de dados ou enviar por e-mail).
* Isso torna a função **reutilizável** em qualquer parte do sistema!

**Funções Modernas: Arrow Functions (ES6)**

A partir do JavaScript moderno (ES6), aprendemos uma forma mais curta de escrever funções usando a sintaxe de "flecha" (**Arrow Functions**):

```javascript
// Função tradicional:
function Soma(a, b) {
    return a + b;
}

// Arrow Function equivalente:
const Soma = (a, b) => a + b;

```

Para funções simples de uma única linha, a Arrow Function omite a palavra `function`, as chaves `{}` e a palavra `return`, deixando o código extremamente enxuto.

---

**Resumo Relâmpago**

1. O comando `break` encerra um laço de repetição imediatamente, pulando para fora dele.
2. O comando `continue` ignora o restante do código da volta atual e pula para a próxima iteração.
3. Funções são blocos de código reutilizáveis projetados para realizar tarefas específicas.
4. Funções sem parâmetros executam rotinas fixas sem receber dados externos.
5. Funções com parâmetros recebem dados dinâmicos chamados argumentos na sua invocação.
6. A instrução `return` envia o resultado da função de volta para quem a chamou e encerra a função.
7. Arquivos JavaScript externos devem possuir extensão `.js` e ser ligados via `<script src="arquivo.js">`.
8. Pressionar `Ctrl` e clicar no caminho do script no HTML permite criar o arquivo `.js` no VS Code.
9. Funções puras que apenas retornam valores são mais flexíveis e reutilizáveis do que funções que alteram o DOM.
10. Utilizar `parseFloat()` é indispensável quando a entrada de dados da função envolve números decimais.

---

## Guia Rápido de Memorização

* **Sintaxe de Função:** `function nome(p1, p2) { return p1 + p2; }`
* **Interromper Loop:** `break;`
* **Pular Iteração:** `continue;`
* **Ligar JS Externo:** `<script src="script.js"></script>`
* **Chamar Função:** `let x = nome(val1, val2);`
* **Criar Arquivo Rápido no VS Code:** `Ctrl + Clique` sobre o nome do arquivo na tag `<script src="...">`

---

# Funções com Lógica Condicional, Validação de Formulários no DOM e Objetos em JavaScript

---

**Visão Geral**

Nesta aula, avancei significativamente na construção de aplicações web interativas e seguras. O foco esteve em três pilares do desenvolvimento Front-end: **tomada de decisão dentro de funções**, **validação de formulários no DOM antes do envio de dados** e **criação de Objetos em JavaScript** agrupando propriedades e métodos.

* **O que é:**

* *Funções com Condicionais:* Funções que processam informações e retornam respostas diferentes de acordo com regras de negócio (`if/else`).

* *Validação de Formulários:* Interceptação do envio de dados de um formulário HTML via JavaScript para verificar se todos os campos foram preenchidos corretamente.

* *Objetos:* Estrutura de dados que agrupa variáveis (propriedades) e funções (métodos) relacionadas a uma mesma entidade em um único bloco.


* **Para que serve:**
* Evita o envio de formulários incompletos ou com dados inválidos para o servidor, economizando reprocessamento e melhorando a experiência do usuário (*UX*).
* Permite modelar coisas do mundo real no código (como uma Pessoa, Carro ou Produto) organizando dados e comportamentos juntos.


* **Por que é importante:** Todo site moderno possui formulários (cadastro, login, checkout) e utiliza objetos para manipular dados complexos. Dominar a validação e a manipulação de objetos é requisito básico no mercado de TI.
* **Ideia principal da aula:** Aprender a usar o parâmetro `this` para passar o formulário inteiro para uma função de validação, entender o papel do `return false` para bloquear envios incorretos e dominar a criação de objetos literais com o uso da palavra-chave `this`.

---

**Entendendo o Conceito**

## Validação de Formulários no DOM

Quando o usuário clica no botão "Enviar" de um formulário, o navegador tenta disparar uma requisição HTTP (`POST` ou `GET`). Com o JavaScript, nós colocamos um "guarda de trânsito" no evento `onsubmit` do formulário.

```
[ Usuário clica em 'Enviar' ] ───► [ evento onsubmit dispara ]
                                                │
                                                ▼
                                    [ Função VerificaForm() ]
                                                │
                          ┌─────────────────────┴─────────────────────┐
                          ▼                                           ▼
                 (Campos Inválidos)                           (Campos Validos)
                          │                                           │
             [ alert() + field.focus() ]                     [ return true ]
                          │                                           │
                   [ return false ]                                   ▼
                          │                                [ Formulário Enviado ]
                          ▼
             [ Envio BLOQUEADO pelo JS ]

```

## Objetos em JavaScript (Propriedades e Métodos)

Em vez de ter 15 variáveis soltas no código (`nome`, `sobrenome`, `idade`, `cidade`...), agrupamos tudo em uma única variável complexa chamada **Objeto**.

```
Objeto: 'pessoa'
 ├── Propriedades (Características / Variáveis):
 │    ├── nome: 'Jorge'
 │    ├── idade: 34
 │    └── cidade: 'São Paulo'
 └── Métodos (Ações / Funções internas):
      ├── nomeCompleto() ──► Junta nome + sobrenome
      └── endCompleto()  ──► Formata o endereço completo

```

> Analogia do Cotidiano

* **Validação de Formulário:** Pense no **portão de embarque de um aeroporto**. O funcionário checa seu documento. Se faltar a passagem ou a identidade (`campo vazio`), ele te avisa (`alert`), aponta onde você deve ir (`focus`) e **não deixa você passar** (`return false`). Se estiver tudo certo, ele libera a sua entrada (`return true`).

* **Objetos:** Pense no seu **documento de identidade (RG)**. O papel é o Objeto. Nome, data de nascimento e CPF são as **propriedades**. A foto e a assinatura digitalizada que confirmam quem você é funcionam como **métodos**.

---

## Conceitos Fundamentais

**Funções com Retorno Condicional**

Uma função pode conter estruturas `if/else` internas para determinar qual valor será devolvido pelo `return`.

* Assim que a execução atinge uma linha `return`, a função é **encerrada imediatamente**, ignorando qualquer código abaixo.

---

**Interceptação e Validação de Formulários (`onsubmit`)**

* **`onsubmit="return MinhaFuncao(this);"`**: Evento do HTML disparado ao enviar o formulário. A palavra `this` envia a referência do próprio elemento `<form>` como argumento para o JavaScript.

* **`return false;`**: Comando essencial que **cancela o envio padrão do formulário**. Se a função retornar `false`, a página não recarrega e os dados não são enviados.

* **`return true;`**: Permite que o formulário continue o seu fluxo normal de envio.

* **`.focus()`**: Método que coloca o cursor piscando diretamente dentro do campo que precisa ser corrigido pelo usuário.

* **Validando Radio Buttons e Checkboxes:**

* Botões Radio usam um array de elementos (`frm.sexo[0]`, `frm.sexo[1]`). Checamos a propriedade `.checked` (`true` ou `false`).

* Checkboxes também usam a propriedade `.checked` para verificar se foram marcadas pelo usuário.


* **Validando Caixas de Seleção (`<select>`):** Checamos se o `.value` do campo continua igual à opção padrão desabilitada (ex: `'Selecione'`).

---

**Estrutura de Objetos e a Palavra-Chave `this`**

* **Objeto Literal:** Criado utilizando chaves `{}` com pares de `chave: valor`.
* **Propriedades:** São as variáveis pertencentes ao objeto.
* **Métodos:** São funções escritas dentro do objeto.
* **Palavra-chave `this` dentro de Objetos:** Refere-se **ao próprio objeto** onde o código está sendo executado.
* Para acessar a propriedade `nome` dentro do método `nomeCompleto()`, escrevemos `this.nome`.



---

### Código / Exemplos Práticos

**Exemplo 1: Função de Média com Decisão de Aprovado/Reprovado**

**Arquivo HTML (`funcao-com-parametros.html`):**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função com Parâmetros e Decisão</title>
</head>
<body>
    <h1>Média e Situação do Aluno</h1>
    <p id="teste">O resultado é: </p>

    <script src="05-funcao-com-parametros.js"></script>
</body>
</html>

```

**Arquivo JS (`05-funcao-com-parametros.js`):**

```javascript
// Declaração da função com parâmetros e lógica condicional interna
function Media(a, b, c, d) {
    let media = (a + b + c + d) / 4;

    if (media >= 7) {
        return 'Aprovado(a) com a média: ' + media.toFixed(1);
    } else {
        return 'Reprovado(a) com a média: ' + media.toFixed(1);
    }
}

// Declaração de variáveis
let nome = '';
let nota1 = 0, nota2 = 0, nota3 = 0, nota4 = 0;

// Solicitação de dados ao usuário
nome = prompt('Digite o nome do(a) aluno(a):', '');
alert('Informe as 4 notas do(a) aluno(a)');

nota1 = parseFloat(prompt('Digite a primeira nota:', '0')) || 0;
nota2 = parseFloat(prompt('Digite a segunda nota:', '0')) || 0;
nota3 = parseFloat(prompt('Digite a terceira nota:', '0')) || 0;
nota4 = parseFloat(prompt('Digite a quarta nota:', '0')) || 0;

// Injeção do resultado processado no DOM
document.getElementById('teste').innerHTML += 'O(a) aluno(a) ' + nome + ' está ' + Media(nota1, nota2, nota3, nota4);

```

---

**Exemplo 2: Validação Completa de Formulário no DOM**

**Arquivo HTML (`validacao-formulario.html`):**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Validação de Formulário</title>
</head>
<body>
    <h1>Validação de Formulário com JavaScript</h1>

    <!-- O onsubmit chama a função enviando 'this' (o formulário) e aguarda o retorno booleano -->
    <form name="form1" action="#" method="post" onsubmit="return VerificaForm(this);">

        <label for="nome">Nome:</label><br>
        <input type="text" name="nome" id="nome"><br><br>

        <label for="email">E-mail:</label><br>
        <input type="email" name="email" id="email"><br><br>

        <label for="fone">Fone:</label><br>
        <input type="text" name="fone" id="fone"><br><br>

        <label>Sexo:</label><br>
        <input type="radio" name="sexo" value="masculino"> Masculino
        <input type="radio" name="sexo" value="feminino"> Feminino<br><br>

        <label>Software que conhece:</label><br>
        <input type="checkbox" name="soft1" value="Sublime"> Sublime<br>
        <input type="checkbox" name="soft2" value="Brackets"> Brackets<br>
        <input type="checkbox" name="soft3" value="Dreamweaver"> Dreamweaver<br><br>

        <label for="navegador">Navegador preferido:</label><br>
        <select name="navegador" id="navegador">
            <option value="Selecione">Selecione</option>
            <option value="IE">Internet Explorer</option>
            <option value="Safari">Safari</option>
            <option value="Firefox">Firefox</option>
            <option value="Chrome">Chrome</option>
        </select><br><br>

        <label for="comentario">Comentário:</label><br>
        <textarea name="comentario" id="comentario" rows="5"></textarea><br><br>

        <input type="submit" name="enviar" value="Enviar Dados">
    </form>

    <script src="06-funcao-com-parametros.js"></script>
</body>
</html>

```

**Arquivo JS (`06-funcao-com-parametros.js`):**

```javascript
// Função de validação que recebe o formulário 'frm' como parâmetro
function VerificaForm(frm) {
    // 1. Validação do Campo Nome
    if (frm.nome.value.trim() === '') {
        alert('O campo Nome é obrigatório!');
        frm.nome.focus();
        return false; // Cancela o envio
    }

    // 2. Validação do Campo E-mail
    if (frm.email.value.trim() === '') {
        alert('O campo E-mail é obrigatório!');
        frm.email.focus();
        return false;
    }

    // 3. Validação do Campo Telefone
    if (frm.fone.value.trim() === '') {
        alert('O campo Telefone é obrigatório!');
        frm.fone.focus();
        return false;
    }

    // 4. Validação dos Botões Radio (Sexo)
    if (!frm.sexo[0].checked && !frm.sexo[1].checked) {
        alert('Por favor, selecione o Sexo!');
        return false;
    }

    // 5. Validação das Checkboxes (Softwares)
    if (!frm.soft1.checked && !frm.soft2.checked && !frm.soft3.checked) {
        alert('Selecione pelo menos um software que você conhece!');
        return false;
    }

    // 6. Validação do Caixa de Seleção (Select)
    if (frm.navegador.value === 'Selecione') {
        alert('Selecione um navegador preferido!');
        frm.navegador.focus();
        return false;
    }

    // 7. Validação da Caixa de Texto (Textarea)
    if (frm.comentario.value.trim() === '') {
        alert('O campo Comentário é obrigatório!');
        frm.comentario.focus();
        return false;
    }

    // Se passou por todas as verificações, autoriza o envio
    alert('Formulário preenchido com sucesso! Enviando dados...');
    return true;
}

```

---

**Exemplo 3: Criação e Manipulação de Objetos em JavaScript (`objeto.html`)**

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Objeto em JavaScript</title>
</head>
<body>
    <h1>Objeto em JavaScript</h1>

    <script>
        // Criando um Objeto Literal com Propriedades e Métodos
        let pessoa = {
            nome: 'Jorge',
            sobrenome: 'Savarel',
            idade: 34,
            olhos: 'Azul',
            peso: 79,
            altura: 1.81,
            fone: '(11) 98765-4321',
            endereco: 'Avenida Penha de França',
            numero: 67,
            cidade: 'São Paulo',
            bairro: 'Penha',
            estado: 'SP',
            cep: '12345-678',

            // Método que utiliza a palavra-chave 'this' para acessar as propriedades do próprio objeto
            nomeCompleto: function() {
                return this.nome + ' ' + this.sobrenome;
            },

            // Método para formatar o endereço completo em HTML
            endCompleto: function() {
                return this.endereco + ', ' + this.numero + '<br>' +
                       this.bairro + '<br>' +
                       this.cidade + ' - ' + this.estado + '<br>' +
                       'CEP: ' + this.cep;
            }
        };

        // Exibindo os retornos dos métodos do objeto na página
        document.write('<strong>Nome Completo:</strong> ' + pessoa.nomeCompleto() + '<br/><br/>');
        document.write('<strong>Endereço Completo:</strong><br/>' + pessoa.endCompleto());
    </script>
</body>
</html>

```

---

**Desmontando o Código**

**Desmontando a Validação `onsubmit="return VerificaForm(this);"`:**

1. `onsubmit`: É o gatilho de evento ativado no instante em que o formulário tenta ser enviado.

2. `this`: Passa o elemento `<form>` inteiro com todas as suas marcas internas como um objeto manipulável (`frm`) para a função JS.

3. `return VerificaForm(...)`: Recebe o resultado booleano da função.

* Se a função encontrar algum erro e executar `return false`, o evento `onsubmit` recebe `return false`, cancelando o recarregamento e o envio do formulário.



---

**Desmontando o Uso de `this` no Objeto `pessoa`:

```javascript
nomeCompleto: function() {
    return this.nome + ' ' + this.sobrenome;**
}

```

* Se escrevêssemos apenas `return nome + ' ' + sobrenome;`, o JavaScript procuraria por variáveis globais chamadas `nome` e `sobrenome` fora do objeto, resultando em erro (`ReferenceError`).

* A instrução **`this.nome`** instrui expressamente o motor do JavaScript: *"Acesse a propriedade 'nome' registrada DENTRO deste objeto 'pessoa' em que o método está inserido"*.

---

**Passo a Passo: Fluxo de Execução da Validação de Formulário**

```
1. O usuário preenche os campos do formulário na página HTML.

2. O usuário clica no botão <input type="submit">.

3. O evento onsubmit captura o clique e chama a função VerificaForm(this).

4. O JavaScript avalia os campos em ordem sequencial:
   a. Testa se o campo de texto está vazio com frm.campo.value === ''.
   b. Se estiver vazio: exibe alert(), coloca o foco no campo com .focus() e para a função com `return false`.
   c. Testa se Radio/Checkbox estão desmarcados com !frm.campo.checked.
   d. Testa se a caixa Select está na opção inicial com frm.select.value === 'Selecione'.

5. Se NENHUMA das condições de erro for disparada, a função atinge a última linha: `return true`.

6. O navegador recebe 'true' do evento onsubmit e realiza o envio do formulário para o servidor.

```

---

## Tabelas Comparativas

**Como Acessar e Validar Cada Tipo de Input do HTML no JavaScript**

| Tipo de Elemento HTML | Como acessar o elemento? | Como verificar se está preenchido/válido? |
| --- | --- | --- |
| **Texto / Email / Textarea** | `frm.nomeCampo` | `frm.nomeCampo.value.trim() === ''` |
| **Radio Button (Grupo)** | `frm.nomeGrupo[0]`, `[1]` | `!frm.nomeGrupo[0].checked && !frm.nomeGrupo[1].checked` |
| **Checkbox (Caixa única)** | `frm.nomeBox` | `frm.nomeBox.checked === false` |
| **Select (Lista suspensa)** | `frm.nomeSelect` | `frm.nomeSelect.value === 'ValorDefault'` |

---

**Propriedades vs. Métodos em Objetos JavaScript**

| Conceito | O que é? | Sintaxe no Objeto | Como Chamar? |
| --- | --- | --- | --- |
| **Propriedade** | Uma característica / dado armazenado. | `chave: valor` | `objeto.propriedade` (Sem parênteses) |
| **Método** | Uma ação / função interna. | `chave: function() { ... }` | `objeto.metodo()` (**Com parênteses**) |

---

## Erros Comuns e Cuidados

**Esquecer a Palavra `return` no Evento `onsubmit`**

* **Incorreto:** `onsubmit="VerificaForm(this);"`
* **O que acontece:** A função executa a validação e exibe os alertas, mas mesmo que ela retorne `false`, **o formulário é enviado assim mesmo**!
* **Correto:** `onsubmit="return VerificaForm(this);"`

**Tentar Acessar o Conteúdo de Radios ou Checkboxes via `.value` para Saber se Estão Marcados**

* **Incorreto:** `if (frm.sexo[0].value === '')`
* **O que acontece:** A propriedade `.value` do botão radio sempre retornará a palavra fixa atribuída no HTML (ex: `'masculino'`), independentemente de o botão estar marcado ou não.
* **Correto:** Usar a propriedade booleana `.checked` (`if (!frm.sexo[0].checked)`).

**Esquecer os Parênteses ao Invocar um Método de Objeto**

* **Incorreto:** `document.write(pessoa.nomeCompleto);`
* **Resultado:** O JavaScript imprime o código-fonte da função inteira impresso como texto, em vez de executar o código do método!
* **Correto:** `document.write(pessoa.nomeCompleto());`

---

## Aprofundamento e Boas Práticas

**Validação JS vs. Validação Nativa HTML5**

O HTML5 trouxe atributos nativos de validação como `required`, `type="email"`, `minlength="3"` e `pattern=""`.

* **Validação HTML5:** Mais fácil e rápida de implementar diretamente na tag HTML.
* **Validação JavaScript:** Necessária para regras complexas de negócios (como comparar se o campo "Confirmar Senha" é igual ao campo "Senha", validar CPF/CNPJ, ou verificar combinação de checkboxes).
* **Boa Prática profissional:** Utilize a validação nativa do HTML5 como primeira camada e o JavaScript para validações avançadas.

**Por que Evitar `document.write()` na Prática Profissional?**

No exercício do objeto `pessoa`, utilizamos `document.write()` para exibir os dados.

* Em código profissional moderno, evita-se o uso de `document.write()`, pois se executado após o carregamento da página, ele **apaga todo o HTML existente** e o substitui do zero.
* **Boa Prática:** Crie elementos HTML com `id` e atualize o conteúdo com `.innerHTML` ou `.textContent`.

---

**Resumo Relâmpago**

1. Funções com `if/else` internos retornam resultados diferentes com base na lógica aplicada aos seus parâmetros.
2. O evento `onsubmit` intercepta a tentativa de envio do formulário HTML via JavaScript.
3. A instrução `return false` cancela o envio do formulário quando dados inválidos são identificados.
4. O método `.focus()` coloca o cursor do teclado diretamente sobre o campo que precisa ser preenchido.
5. O atributo `this` dentro do evento `onsubmit="return fn(this)"` envia a referência do formulário para o JS.
6. A propriedade `.checked` verifica se botões Radio e Checkboxes estão selecionados (`true` ou `false`).
7. Objetos em JavaScript agrupam propriedades (características) e métodos (funções) sob um mesmo nome.
8. A palavra-chave `this` dentro de um objeto faz referência às próprias propriedades daquele objeto.
9. Métodos de objetos precisam ser invocados obrigatoriamente com parênteses ao final: `objeto.metodo()`.
10. Utilizar `.trim()` em campos de texto evita que o preenchimento apenas com espaços burle a validação.

---

## Guia Rápido de Memorização

* **Bloquear Envio do Formulário:** `return false;`
* **Focar no Campo com Erro:** `frm.campo.focus();`
* **Verificar se Checkbox/Radio está Marcado:** `if (!frm.campo.checked)`
* **Limpar Espaços em Branco de Texto:** `frm.campo.value.trim()`
* **Sintaxe de Objeto Literal:** `let obj = { chave: 'valor', metodo: function() { return this.chave; } };`
* **Chamar Método de Objeto:** `obj.metodo()`

---

# Animações no DOM com Temporizadores (`setInterval`/`clearInterval`) e Eventos de Mouse (`onmousedown`/`onmouseup`)

---

**Visão Geral**

Nesta aula, dei um passo importante na manipulação avançada do **DOM (Document Object Model)**. Aprendi a criar **animações dinâmicas via código** utilizando temporizadores em JavaScript, além de responder a interações físicas do usuário na tela através de **eventos de clique e pressão do mouse**.

* **O que é:** * *Temporizadores (`setInterval`/`clearInterval`):* Funções nativas que executam um bloco de código repetidamente em intervalos fixos de tempo (em milissegundos).
* *Eventos de Mouse (`onmousedown`/`onmouseup`):* Eventos do DOM disparados exatamente no momento em que o usuário pressiona ou solta o botão do mouse.


* **Para que serve:** * Criar efeitos visuais, jogos, banners animados e contadores na tela.
* Alterar elementos visuais (como trocar uma imagem ou mudar cores) enquanto o usuário mantém o botão do mouse pressionado.


* **Por que é importante:** A Web moderna é rica em microinterações e elementos visuais responsivos. Saber manipular estilos e atributos dinamicamente em relação ao tempo e ao comportamento do mouse torna nossas páginas vivas e atraentes.
* **Ideia principal da aula:** Entender a relação indispensável entre o **CSS (`position: relative` / `position: absolute`)** e o **JavaScript (`element.style.top` / `element.style.left`)** para mover objetos na tela, controlar o ciclo de execução de temporizadores com `clearInterval()` e trocar atributos HTML (`src`) em tempo de execução.

---

**Entendendo o Conceito**

**Como Funciona a Animação por Código?**

Uma animação em tela nada mais é do que uma **sequência de fotos paradas exibidas rapidamente**, onde a posição do elemento muda ligeiramente a cada quadro (*frame*).

```
   [ Posição: 0px ] ──► (Espera 5ms) ──► [ Posição: 1px ] ──► (Espera 5ms) ──► [ Posição: 2px ] ...

```

1. Definimos o ponto de partida (`posicao = 0`).
2. O `setInterval()` dispara uma função de deslocamento a cada X milissegundos.
3. A função incrementa a variável (`posicao++`) e aplica o novo valor no CSS do elemento (`elemento.style.top = posicao + 'px'`).
4. Quando atinge o limite do contêiner, o `clearInterval()` cancela o temporizador para interromper o movimento.

---

## Eventos de Clique Continuado (`mousedown` vs `mouseup`)

Diferente do evento `onclick` (que só dispara quando o clique é completo — apertar + soltar), dividimos essa ação em duas etapas:

* **`onmousedown`:** Dispara no exato milissegundo em que o botão do mouse é **pressionado** para baixo.
* **`onmouseup`:** Dispara no exato momento em que o botão do mouse é **solto**.

```
[ Pressionou o botão ] ──► Evento onmousedown  ──► [ Executa Acende() / Carro1() ]
[ Soltou o botão ]     ──► Evento onmouseup    ──► [ Executa Apaga() / Carro2() ]

```

> Analogia do Cotidiano

* **Animação com Temporizador:** Pense em uma **esteira rolante com um cronômetro de precisão**. A cada bipe do relógio (`setInterval`), a esteira anda 1 milímetro. Quando o pacote chega ao fim da esteira (`limite == 350`), o sensor desliga o motor (`clearInterval`).
* **Eventos `mousedown`/`mouseup`:** Pense na **campainha de uma casa ou na buzina de um carro**. Enquanto você mantém a mão pressionando o botão (`mousedown`), o som toca/a luz acende. No momento em que você tira o dedo (`mouseup`), o som para/a luz apaga.

---

## Conceitos Fundamentais

**O Papel do CSS no Movimento com JS**

Para que o JavaScript consiga mover um elemento usando as propriedades `style.top` e `style.left`, a estrutura do CSS **deve obrigatoriamente** definir o posicionamento:

* **Contêiner Pai (`#quadrado`):** Deve ter `position: relative`. Ele serve como o mapa/fronteira de referência.
* **Elemento Filho (`#bola`):** Deve ter `position: absolute`. Isso permite que ele flutue e se desloque livremente dentro dos limites do pai a partir das coordenadas `top` (topo) e `left` (esquerda).

---

**Os Métodos de Temporização**

**`setInterval(funcao, tempoEmMs)`**

Executa a função passada repetidamente a cada intervalo de tempo especificado em milissegundos ($1 \text{ segundo} = 1000 \text{ ms}$). Retorna um número identificador (**ID**) do temporizador.

```javascript
let id = setInterval(Local, 5); // Executa a função Local() a cada 5 milissegundos

```

**`clearInterval(idDoTemporizador)`**

Interrompe e cancela a execução do temporizador associado ao ID informado. É essencial para impedir que o elemento continue se movendo infinitamente para fora da tela.

---

**Manipulação de Atributos com o DOM (`.src`)**

Podemos alterar qualquer atributo de uma tag HTML diretamente via JavaScript. Para trocar o caminho de uma imagem dinamizada por eventos de mouse, basta reatribuir a propriedade `.src` do elemento capturado:

```javascript
document.getElementById('lampada').src = 'luz-acesa.gif';

```

---

### Código / Exemplos Práticos

**Exemplo 1: Animação Diagonal Simples (`animacao-simples.html`)**

Animação onde uma bola desliza na diagonal do canto superior esquerdo $(0,0)$ até o limite inferior direito $(350,350)$ do quadrado.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de DOM - Animação Simples</title>
    <style>
        #quadrado {
            width: 400px;
            height: 400px;
            position: relative; /* Define o limite para o elemento filho */
            background-color: #F5DEB3;
            border: 1px solid #333;
            border-radius: 30px;
        }

        #bola {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            position: absolute; /* Permite movimentação via top e left */
            background-color: #A52A2A;
            top: 0px;
            left: 0px;
        }
    </style>
</head>
<body>
    <h1>Exemplo de setInterval() e clearInterval()</h1>
    <p><button type="button" onclick="Anima();">Anima</button></p>

    <div id="quadrado">
        <div id="bola"></div>
    </div>

    <script>
        function Anima() {
            let elemento = document.getElementById('bola');
            let posicao = 0;
            
            // Dispara a função Local() a cada 5ms e guarda o ID do timer
            let id = setInterval(Local, 5);

            function Local() {
                // Largura do Quadrado (400px) - Largura da Bola (50px) = 350px (Limite)
                if (posicao >= 350) {
                    clearInterval(id); // Para a animação ao atingir o limite
                } else {
                    posicao++; // Incrementa a posição
                    elemento.style.top = posicao + 'px';  // Move para baixo
                    elemento.style.left = posicao + 'px'; // Move para a direita
                }
            }
        }
    </script>
</body>
</html>

```

---

**Exemplo 2: Interação com Imagem e Eventos de Mouse (`lampada.html`)**

Efeito de acender uma lâmpada ao pressionar o botão do mouse e apagar ao soltar.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de DOM - Eventos de Mouse</title>
</head>
<body>
    <h1>Eventos onmousedown e onmouseup</h1>

    <img src="luz-apagada.gif" alt="Lâmpada" title="Lâmpada" id="lampada"
         onmousedown="Acende();" onmouseup="Apaga();">

    <p>Clique na lâmpada e mantenha o botão do mouse pressionado.</p>

    <script>
        // Função para acender a lâmpada (disparada ao pressionar o botão)
        function Acende() {
            document.getElementById('lampada').src = 'luz-acesa.gif';
        }

        // Função para apagar a lâmpada (disparada ao soltar o botão)
        function Apaga() {
            document.getElementById('lampada').src = 'luz-apagada.gif';
        }
    </script>
</body>
</html>

```

---

**Exemplo 3: Atividade Prática 1 — Animação com Botões de Ida e Volta**

Aprimoramento da animação adicionando controle completo de ida e retorno da bola ao ponto de origem $(0,0)$.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de DOM - Atividade Animação Completa</title>
    <style>
        #quadrado {
            width: 400px;
            height: 400px;
            position: relative;
            background-color: #000000;
            border: 1px solid #2f2930;
            border-radius: 30px;
        }

        #bola {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            position: absolute;
            background-color: #4c0d70;
            top: 0px;
            left: 0px;
        }
    </style>
</head>
<body>
    <h1>setInterval() e clearInterval() - Controle de Ida e Volta</h1>
    <p>
        <button type="button" onclick="Anima();">Avançar (Ida)</button>
        <button type="button" onclick="Voltar();">Retornar (Volta)</button>
    </p>

    <div id="quadrado">
        <div id="bola"></div>
    </div>

    <script>
        // Função para mover a bola para frente (Ida)
        function Anima() {
            let elemento = document.getElementById('bola');
            let posicao = 0;
            let id = setInterval(Local, 5);

            function Local() {
                if (posicao >= 350) {
                    clearInterval(id);
                } else {
                    posicao++;
                    elemento.style.top = posicao + 'px';
                    elemento.style.left = posicao + 'px';
                }
            }
        }

        // Função para retornar a bola para a origem (Volta)
        function Voltar() {
            let elemento = document.getElementById('bola');
            let posicao = 350; // Começa na posição máxima
            let id = setInterval(Local, 5);

            function Local() {
                if (posicao <= 0) {
                    clearInterval(id); // Para ao atingir a origem 0px
                } else {
                    posicao--; // Decrementa a posição
                    elemento.style.top = posicao + 'px';
                    elemento.style.left = posicao + 'px';
                }
            }
        }
    </script>
</body>
</html>

```

---

**Exemplo 4: Atividade Prática 2 — Troca de Imagem Dinâmica (Carro)**

Exercício praticando a substituição de imagens dinâmicas sob controle do mouse.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de DOM - Atividade Troca de Carro</title>
</head>
<body>
    <h1>Atividade: Manipulação de Imagem com Mouse</h1>

    <img src="carro1.jpg" alt="Carro" title="Clique para alterar" id="carro"
         onmousedown="MudaCarro();" onmouseup="RestauraCarro();">

    <p>Clique na imagem do carro e mantenha o mouse pressionado.</p>

    <script>
        // Exibe a imagem secundária enquanto pressionado
        function MudaCarro() {
            document.getElementById('carro').src = 'carro2.jpg';
        }

        // Restaura a imagem original ao soltar o botão
        function RestauraCarro() {
            document.getElementById('carro').src = 'carro1.jpg';
        }
    </script>
</body>
</html>

```

---

**Desmontando o Código**

**Desmontando o Cálculo de Limite da Animação: `posicao == 350`**

Por que o limite é $350\text{px}$ e não $400\text{px}$ (largura do quadrado)?

$$\text{Espaço Livre Múltiplo} = \text{Largura do Contêiner} - \text{Largura do Elemento}$$

$$\text{Espaço Livre Múltiplo} = 400\text{px} - 50\text{px} = 350\text{px}$$

Se permitíssemos `posicao` chegar a $400\text{px}$, a bola ultrapassaria e sairia para fora da borda do quadrado pai!

---

**Desmontando a Concatenação de Unidades CSS: `elemento.style.top = posicao + 'px';`**

O JavaScript manipula valores numéricos puros (ex: `10`, `11`, `12`). No entanto, regras de estilo CSS exigem **unidades de medida** obrigatórias (como `px`, `%`, `rem`).

* Portanto, devemos sempre concatenar o valor numérico com a string `'px'`.
* Sem a inclusão da string `'px'`, a propriedade do CSS simplesmente ignora a instrução e o objeto não se move.

---

**Desmontando a Função Interna (*Closure/Scope*): `setInterval(Local, 5)`**

Reparou que a função `Local()` foi declarada **dentro** da função `Anima()`?

* Isso garante que a função de deslocamento tenha acesso direto às variáveis `elemento`, `posicao` e `id` declaradas na função pai.
* O primeiro parâmetro do `setInterval` recebe apenas o **nome da função** `Local` (sem parênteses `()`). Se colocássemos `Local()`, a função seria executada imediatamente uma única vez, em vez de ser agendada pelo temporizador.

---

**Passo a Passo: Construindo Animações com DOM e CSS**

```
1. Montar a Estrutura HTML:
   Crie uma <div> pai (caixa) e uma <div> filho (objeto a mover) com IDs únicos.

2. Configurar o Posicionamento CSS:
   Aplique `position: relative` na <div> pai e `position: absolute` com `top: 0` e `left: 0` na <div> filho.

3. Mapear o Elemento no JavaScript:
   Capture a div filho usando `document.getElementById('objeto')`.

4. Inicializar Temporizador:
   Crie uma variável de controle (`posicao = 0`) e chame `let id = setInterval(funcaoCallback, tempoMs)`.

5. Atualizar Posição na Callback:
   A cada ciclo, altere `posicao++` (ou `posicao--`) e injete no CSS com `elemento.style.top = posicao + 'px'`.

6. Validar Ponto de Parada:
   Verifique se atingiu o limite pretendido com `if` e cancele o temporizador imediatamente com `clearInterval(id)`.

```

---

## Tabelas Comparativas

**Eventos de Clique e Mouse no DOM**

| Evento HTML | Quando Dispara? | Exemplo Prático |
| --- | --- | --- |
| **`onclick`** | Ao completar a ação inteira de clicar (pressionar + soltar). | Botões de formulário, links, confirmações. |
| **`onmousedown`** | No exato milissegundo em que o botão do mouse é **pressionado**. | Mirar em jogos, dar zoom visual, acender luzes. |
| **`onmouseup`** | No exato instante em que o botão do mouse é **solto**. | Soltar itens arrastados (*Drag & Drop*), apagar luzes. |

---

**Temporizadores em JavaScript**

| Método | Funcionamento | Como Interromper? |
| --- | --- | --- |
| **`setInterval(fn, ms)`** | Executa a função **repetidamente em loop** a cada intervalo de tempo. | `clearInterval(id)` |
| **`setTimeout(fn, ms)`** | Executa a função **uma única vez** após aguardar o tempo estipulado. | `clearTimeout(id)` |

---

## Erros Comuns e Cuidados

**Erro de Digitação no Nome do Método de Limpeza (`clearInterfal`)**

* **Incorreto:** `clearInterfal(id);`
* **Correto:** `clearInterval(id);`
* **Sintoma:** O navegador lança um erro `Uncaught TypeError: clearInterfal is not a function` e a animação **não para nunca**, ultrapassando as bordas da página.

**Esquecer de Definir `position: absolute` no CSS**

* **Sintoma:** O código executa, a variável `posicao` incrementa, mas a bola continua parada no canto da tela.
* **Motivo:** No CSS, as propriedades `top`, `bottom`, `left` e `right` são **completamente ignoradas** em elementos com posicionamento padrão (`position: static`).

**Escrever Parênteses no Parâmetro do `setInterval`**

* **Incorreto:** `setInterval(Local(), 5);`
* **Correto:** `setInterval(Local, 5);`
* **Motivo:** Passar `Local()` executa a função uma vez no ato e entrega o seu *retorno* para o temporizador. Passar apenas `Local` envia a **referência da função** para que o temporizador a invoque repetidamente a cada 5ms.

**Conectar o Mesmo Evento para Ações Opostas**

* **Incorreto:** No código de troca do carro, atribuir a mesma imagem nos dois eventos ou trocar a ordem de `onmousedown` e `onmouseup`.
* **Correto:** `onmousedown` deve chamar a ação de alteração inicial e `onmouseup` deve obrigatoriamente chamar a ação de restauração.

---

## Aprofundamento e Boas Práticas

**Animações Modernas de Alta Performance: `requestAnimationFrame()`**

Embora o `setInterval()` seja excelente para entender temporizadores na lógica de programação, animações profissionais modernas para navegadores costumam utilizar o método **`requestAnimationFrame()`**.

* **Por que usar `requestAnimationFrame`?**
* O `setInterval(..., 5)` tenta rodar o código rigidamente mesmo se a aba do navegador estiver minimizada, consumindo bateria e processamento à toa.
* O `requestAnimationFrame()` sincroniza os quadros da animação diretamente com a taxa de atualização do monitor do usuário (ex: 60Hz / 120Hz), produzindo movimentos **muito mais suaves** e economizando memória RAM.



```javascript
// Exemplo conceitual moderno com requestAnimationFrame:
function mover() {
    if (posicao < 350) {
        posicao++;
        elemento.style.left = posicao + 'px';
        requestAnimationFrame(mover); // Chama o próximo quadro sincronizado com o monitor
    }
}
requestAnimationFrame(mover);

```

**Separação de Eventos JS do HTML (`addEventListener`)**

Em vez de poluir a tag `<img>` ou `<button>` com atributos HTML inline (`onmousedown="..."`, `onclick="..."`), a boa prática moderna recomenda atribuir os escutadores de eventos (*Event Listeners*) via script:

```javascript
const lampada = document.getElementById('lampada');

// Adiciona os escutadores sem mexer no arquivo HTML
lampada.addEventListener('mousedown', Acende);
lampada.addEventListener('mouseup', Apaga);

```

---

**Resumo Relâmpago**

1. O método `setInterval(funcao, ms)` executa um bloco de código repetidamente em intervalos de tempo fixos.
2. O método `clearInterval(id)` cancela a execução de um temporizador ativo usando seu identificador.
3. Para movimentar elementos via JavaScript, o contêiner deve ser `position: relative` e o elemento `position: absolute`.
4. As coordenadas de deslocamento são aplicadas alterando propriedades do DOM como `style.top` e `style.left`.
5. Valores atribuídos ao CSS pelo JavaScript devem ser sempre concatenados com a unidade de medida `'px'`.
6. O evento `onmousedown` dispara no instante em que o botão do mouse é pressionado para baixo.
7. O evento `onmouseup` dispara no momento em que o botão do mouse é solto pelo usuário.
8. A propriedade `.src` do DOM permite substituir o caminho e o arquivo de uma imagem dinamicamente.
9. Passar parênteses ao definir o nome da callback em `setInterval(Local, 5)` é um erro comum de sintaxe.
10. O cálculo de limites de animação deve considerar a largura total do contêiner menos a largura do elemento animado.

---

## Guia Rápido de Memorização

* **Iniciar Temporizador:** `let id = setInterval(nomeFuncao, tempoEmMs);`
* **Parar Temporizador:** `clearInterval(id);`
* **Mover Elemento para Baixo:** `elemento.style.top = posicao + 'px';`
* **Mover Elemento para Direita:** `elemento.style.left = posicao + 'px';`
* **Pressionar Botão do Mouse:** `onmousedown="Funcao()"`
* **Soltar Botão do Mouse:** `onmouseup="Funcao()"`
* **Trocar Imagem via DOM:** `document.getElementById('id').src = 'nova-imagem.jpg';`
* **CSS Obrigatório para Animação:**

```css
  #conteiner { position: relative; }
  #objetoAnimado { position: absolute; top: 0px; left: 0px; }

```
