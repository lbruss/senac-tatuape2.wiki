## Ideia Principal

Antes de escrever código, preciso entender como o computador “pensa”, como ele representa informações e como eu posso montar instruções organizadas para resolver problemas.

A ideia central é: **programar é ensinar o computador a resolver problemas por meio de passos lógicos, claros e bem definidos**.

---

**O que é Lógica de Programação?**

**Lógica de Programação** é a forma de organizar o pensamento para resolver problemas usando uma sequência de instruções.

Antes de pensar em linguagem como JavaScript, Python, Java ou C#, eu preciso pensar na lógica:

* Qual é o problema?
* Quais informações entram?
* O que precisa ser feito com essas informações?
* Qual resultado deve sair?
* Quais passos levam até esse resultado?

Programar não é apenas “decorar comandos”. Programar é aprender a **pensar de forma estruturada**.

---

> Analogia simples:
A lógica de programação é como explicar uma tarefa para alguém que não sabe nada.

Por exemplo, se eu disser:

- “Faça um café.”

Uma pessoa entende porque já sabe o contexto.
Mas um computador não entende “contexto”. Eu teria que explicar passo a passo:

1. Pegue a água.
2. Coloque a água para ferver.
3. Pegue o pó de café.
4. Coloque o filtro.
5. Passe a água quente pelo pó.
6. Coloque o café na xícara.

Ou seja, o computador precisa de instruções **claras, ordenadas e sem ambiguidade**.

---

## Desenvolvimento de Algoritmos

Um **algoritmo** é uma sequência de passos usados para resolver um problema.

A definição mais simples é:

> Algoritmo é como uma “receita de bolo”.

Assim como uma receita tem ingredientes e modo de preparo, um algoritmo também tem:

* **Entrada**: os dados que eu forneço.
* **Processamento**: o que será feito com esses dados.
* **Saída**: o resultado final.

---

- **Exemplo simples de algoritmo**

Problema: somar dois números.

```
1. Ler o primeiro número
2. Ler o segundo número
3. Somar os dois números
4. Mostrar o resultado
```

Explicando:

* Primeiro, o algoritmo precisa receber os valores.
* Depois, ele realiza a operação matemática.
* Por fim, ele apresenta o resultado para o usuário.

---

## História do Computador

Antes dos computadores modernos, o ser humano já criava ferramentas para ajudar nos cálculos.

A evolução da computação não começou diretamente com notebooks ou computadores eletrônicos. Ela passou por instrumentos manuais, máquinas mecânicas, máquinas elétricas e depois computadores eletrônicos.

---

- **Ábaco**

O **ábaco** foi uma das primeiras ferramentas usadas pelo ser humano para fazer cálculos.

Ele era formado por hastes e peças móveis, que ajudavam a representar quantidades e realizar operações matemáticas.

O ábaco não era um computador como conhecemos hoje, mas foi importante porque mostrava uma ideia fundamental da computação:

> usar uma ferramenta para representar números e facilitar cálculos.

---

- **John Napier e os Bastões de Napier**

**John Napier** criou os chamados **Bastões de Napier**.

Eles eram um conjunto de bastões usados para facilitar contas matemáticas, principalmente multiplicações e divisões.

A ideia era transformar contas difíceis em processos mais simples e organizados.

Isso é parecido com a lógica de programação, porque um problema grande pode ser dividido em partes menores.

---

- **George Boole e a lógica binária**

Em **1847**, o matemático inglês **George Boole** estabeleceu a base da chamada **lógica booleana**.

Essa lógica trabalha principalmente com dois valores:

* **Verdadeiro**
* **Falso**

Na computação, essa ideia se conecta diretamente ao sistema binário:

* `1` pode representar verdadeiro, ligado ou presença de sinal.
* `0` pode representar falso, desligado ou ausência de sinal.

A lógica booleana é muito importante para programação, porque os programas tomam decisões o tempo todo.

**Exemplo:**

```
Se a senha estiver correta, entrar no sistema.
Senão, mostrar mensagem de erro.
```

Por trás disso, o computador está avaliando se uma condição é **verdadeira** ou **falsa**.

---

- **Hermann Hollerith e o computador mecânico**

Em **1890**, **Hermann Hollerith** desenvolveu uma máquina eletromecânica usada para processar dados do censo dos Estados Unidos.

Ela utilizava cartões perfurados para armazenar e processar informações.

Esse foi um avanço importante porque mostrou que dados poderiam ser armazenados e processados de forma mais automatizada.

---

- **Konrad Zuse e os primeiros computadores elétricos**

Em **1938**, **Konrad Zuse** desenvolveu uma das primeiras máquinas computacionais eletromecânicas.

Essas máquinas já estavam mais próximas do conceito de computador, pois conseguiam executar operações de forma automática.

---

- **ENIAC**

Em **1946**, surgiu o **ENIAC**, considerado um dos primeiros computadores eletrônicos digitais de uso geral.

Ele era enorme, ocupava uma sala inteira e utilizava válvulas eletrônicas.

Mesmo sendo muito limitado em comparação com os computadores atuais, o ENIAC foi um marco porque mostrou que máquinas eletrônicas poderiam realizar cálculos em alta velocidade.

---

# Arquitetura de Von Neumann

A **Arquitetura de Von Neumann** é um modelo clássico de funcionamento dos computadores.

Ela organiza o computador em partes principais:

* **Memória**
* **Unidade de processamento**
* **Entrada**
* **Saída**
* **Controle**

A grande ideia desse modelo é que o computador armazena **dados** e **instruções** na memória.

Ou seja, o computador não guarda apenas informações, mas também os comandos que dizem o que fazer com essas informações.

---

## Modelo básico

```
Entrada → Processamento → Saída
```

Esse é o princípio fundamental da informática.

---

## Entrada, Processamento e Saída

Esse é um dos conceitos mais importantes da computação.

Todo sistema computacional funciona, de forma geral, com três etapas:

```
Entrada → Processamento → Saída
```

---

- **Entrada**

A **entrada** é tudo aquilo que o sistema recebe.

Exemplos:

* Teclado
* Mouse
* Microfone
* Câmera
* Arquivo
* Dados digitados pelo usuário

Em programação, entrada pode ser um número, um texto, uma opção escolhida ou qualquer informação fornecida ao programa.

---

- **Processamento**

O **processamento** é o momento em que o computador trabalha com os dados recebidos.

Ele pode:

* Fazer cálculos.
* Comparar informações.
* Tomar decisões.
* Organizar dados.
* Executar comandos.

Exemplo:

```
Número 1 = 10
Número 2 = 20
Processamento = 10 + 20
```

---

- **Saída**

A **saída** é o resultado final depois do processamento.

Exemplos:

* Uma mensagem na tela.
* Um arquivo gerado.
* Um resultado matemático.
* Um relatório.
* Uma imagem.
* Um som.

Exemplo:

```
Resultado = 30
```

---

**Exemplo completo**

```
Entrada:
10 e 20

Processamento:
10 + 20

Saída:
30
```

Esse modelo aparece em praticamente tudo na informática.

---

# Base Decimal

A **base decimal** é o sistema numérico que nós, humanos, usamos no dia a dia.

Ela usa 10 símbolos:

```
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

Por isso é chamada de base 10.

Quando contamos normalmente, usamos a base decimal:

```
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12...
```

Na base decimal, cada posição do número tem um valor baseado em potências de 10.

Exemplo:

```
235
```

Pode ser entendido assim:

```
2 centenas + 3 dezenas + 5 unidades
```

Ou seja:

```text
2 × 100 = 200
3 × 10  = 30
5 × 1   = 5
```

Resultado:

```
200 + 30 + 5 = 235
```

---

# Sistema Binário

O computador não trabalha diretamente como nós, usando a base decimal.

O computador trabalha com o **sistema binário**, que usa apenas dois símbolos:

```
0 e 1
```

Esses valores são chamados de **bits**.

---

# Bit

**Bit** é a menor unidade de informação do computador.

Um bit pode ter apenas dois valores:

```
0 ou 1
```

Esses valores podem representar estados físicos, como:

* Desligado ou ligado.
* Falso ou verdadeiro.
* Sem sinal ou com sinal.
* Baixa tensão ou alta tensão.

---

# Byte

Um **byte** é um conjunto de **8 bits**.

```
1 byte = 8 bits
```

Exemplo:

```
01010101
```

Esse conjunto tem 8 posições, então representa 1 byte.

Bytes são usados para representar dados maiores, como letras, números, imagens, arquivos e comandos.

---

# Convertendo Decimal para Binário

Para converter um número decimal para binário, eu divido o número por 2 repetidamente.

A regra é:

1. Dividir o número por 2.
2. Guardar o resto da divisão.
3. Continuar dividindo o quociente por 2.
4. Parar quando o quociente chegar em 0.
5. Ler os restos de baixo para cima.

O resto sempre será `0` ou `1`, porque o sistema binário só trabalha com esses dois valores.

---

**Exemplo: converter 20 para binário**

Vamos converter:

```
20
```

Divisões:

```
20 ÷ 2 = 10, resto 0
10 ÷ 2 = 5,  resto 0
5 ÷ 2  = 2,  resto 1
2 ÷ 2  = 1,  resto 0
1 ÷ 2  = 0,  resto 1
```

Agora eu pego os restos de baixo para cima:

```
1 0 1 0 0
```

Então:

```
20 em decimal = 10100 em binário
```

---

**Por que leio de baixo para cima?**

Porque os primeiros restos representam as posições de menor valor.

No binário, as posições são organizadas por potências de 2:

```
2⁴  2³  2²  2¹  2⁰
16   8   4   2   1
```

No número `10100`, fica assim:

```
1  0  1  0  0
16 8  4  2  1
```

Calculando:

```
1 × 16 = 16
0 × 8  = 0
1 × 4  = 4
0 × 2  = 0
0 × 1  = 0
```

Somando:

```
16 + 0 + 4 + 0 + 0 = 20
```

Por isso:

```
10100₂ = 20₁₀
```

---

# Convertendo Binário para Decimal

Também existe o processo inverso: transformar um número binário em decimal.

Para isso, eu uso as potências de 2.

---

**Exemplo: converter 10110 para decimal**

Número binário:

```
10110
```

Primeiro, alinho cada dígito com uma potência de 2:

```
1    0    1    1    0
2⁴   2³   2²   2¹   2⁰
16   8    4    2    1
```

Agora multiplico cada número binário pelo valor da posição:

```
1 × 16 = 16
0 × 8  = 0
1 × 4  = 4
1 × 2  = 2
0 × 1  = 0
```

Depois somo tudo:

```
16 + 0 + 4 + 2 + 0 = 22
```

Então:

```
10110 em binário = 22 em decimal
```

---

## Forma resumida

```
10110₂ = 22₁₀
```

O número pequeno embaixo indica a base:

* `₂` significa base 2, ou seja, binário.
* `₁₀` significa base 10, ou seja, decimal.

---

## Ordem das Operações — PEMDAS

Na matemática e na programação, existe uma ordem correta para resolver expressões.

Essa ordem é conhecida como **PEMDAS**.

```
P - Parênteses
E - Expoentes
M - Multiplicação
D - Divisão
A - Adição
S - Subtração
```

---

**O que isso significa?**

Significa que eu não resolvo uma expressão simplesmente da esquerda para a direita em qualquer situação.

Existe uma prioridade.

Exemplo:

```
2 + 3 × 4
```

Se eu somar primeiro:

```
2 + 3 = 5
5 × 4 = 20
```

Mas esse resultado está errado pela ordem das operações.

O correto é resolver a multiplicação primeiro:

```
3 × 4 = 12
2 + 12 = 14
```

Então:

```
2 + 3 × 4 = 14
```

---

**Com parênteses**

Agora veja:

```
(2 + 3) × 4
```

Aqui os parênteses têm prioridade.

Então:

```
2 + 3 = 5
5 × 4 = 20
```

Resultado:

```
(2 + 3) × 4 = 20
```

Os parênteses mudam a ordem da conta.

---

# Relação entre Matemática e Programação

Programação usa muita lógica matemática.

Mesmo quando eu não estou fazendo contas grandes, o computador está sempre comparando, calculando e verificando condições.

Exemplos:

```
Se idade >= 18, a pessoa é maior de idade.
Se senha == senha_cadastrada, o usuário pode entrar.
Se nota >= 6, o aluno foi aprovado.
```

Essas decisões dependem de lógica, comparação e operações.

---

# Algoritmo como Receita de Bolo

A comparação do algoritmo com uma receita de bolo é muito boa.

Uma receita tem:

* Ingredientes.
* Ordem dos passos.
* Quantidades.
* Tempo de preparo.
* Resultado final.

Um algoritmo também funciona assim.

---

**Exemplo com receita**

```
Entrada:
Farinha, ovos, leite, açúcar e fermento.

Processamento:
Misturar os ingredientes, colocar na forma e levar ao forno.

Saída:
Bolo pronto.
```

Na programação:

```
Entrada:
Dois números.

Processamento:
Somar os dois números.

Saída:
Resultado da soma.
```

A lógica é a mesma.

---

## Conceito Fundamental

O conceito mais importante desta aula é entender que o computador trabalha com instruções claras e dados representados em binário.

Nós usamos a base decimal no dia a dia, mas o computador entende sinais elétricos que são representados como `0` e `1`.

A programação serve para criar algoritmos, ou seja, sequências de passos que transformam uma entrada em uma saída por meio de processamento.

---

# Em resumo

Vi que a computação evoluiu desde ferramentas antigas, como o ábaco, até computadores eletrônicos como o ENIAC.

Também aprendi que o computador trabalha com sistema binário, usando apenas `0` e `1`.

Entendi que um bit é a menor unidade de informação e que um byte é formado por 8 bits.

Além disso, aprendi a converter números entre decimal e binário, usando divisões por 2 ou potências de 2.

Por fim, vi que algoritmos são como receitas: uma sequência organizada de passos para resolver um problema.

---

**Resumo Relâmpago**

1. Lógica de programação é organizar o pensamento para resolver problemas.
2. Algoritmo é uma sequência de passos, como uma receita de bolo.
3. Todo sistema segue a lógica: entrada, processamento e saída.
4. O ábaco foi uma das primeiras ferramentas usadas para cálculos.
5. George Boole criou a base da lógica booleana, ligada ao verdadeiro e falso.
6. O computador entende informações usando o sistema binário.
7. Binário usa apenas dois valores: `0` e `1`.
8. Um bit é a menor unidade de informação do computador.
9. Um byte é formado por 8 bits.
10. Para converter binário em decimal, uso potências de 2 e somo os valores ativos.

---

# Programas, Linguagens, Variáveis e Algoritmos

**Ideia Principal**

Entendendo melhor o que é um **programa de computador**, quais são os **tipos de linguagem de programação**, como funcionam **variáveis, constantes, operadores** e como criar meus primeiros **algoritmos**.

A ideia principal é: **um programa é feito por instruções organizadas, escritas em uma linguagem que permite ao computador receber dados, processar informações e gerar uma saída**.

Antes de escrever códigos mais complexos, preciso entender a base: como declarar variáveis, como usar operadores, como pensar em sequência lógica e como testar um algoritmo.

---

## Programa de Computador

Um **programa de computador** é um conjunto de instruções criadas para fazer o computador executar alguma tarefa.

Essas instruções precisam estar em uma ordem lógica, porque o computador executa exatamente o que foi pedido.

Exemplo simples:

```
1. Receber dois números
2. Somar esses números
3. Mostrar o resultado
```

Isso já é a ideia básica de um programa.

Um programa pode ser algo simples, como uma calculadora, ou algo muito complexo, como um sistema bancário, um jogo, um aplicativo ou um sistema operacional.

---

> Analogia simples: 
Um programa é como uma lista de ordens para uma pessoa muito obediente, mas sem interpretação própria.

Se eu esquecer uma etapa, a pessoa não vai “adivinhar”.
Com o computador é a mesma coisa.

Por exemplo, se eu disser:

```
Faça um bolo.
```

Isso é muito genérico.

Mas se eu disser:

```
1. Pegue os ingredientes.
2. Misture os ingredientes.
3. Coloque na forma.
4. Leve ao forno.
5. Espere assar.
6. Retire do forno.
```

Agora existe uma sequência lógica.

Na programação, essa sequência lógica é essencial.

---

# Tipos de Linguagem de Programação

As linguagens de programação podem ser classificadas de várias formas, mas uma classificação importante é:

* Linguagem de baixo nível.
* Linguagem de alto nível.

Essa classificação tem relação com o quanto a linguagem está próxima da máquina ou próxima do ser humano.

---

## Linguagem de Baixo Nível

A **linguagem de baixo nível** é uma linguagem mais próxima da máquina.

Ela conversa mais diretamente com o hardware do computador, ou seja, com processador, memória e registradores.

Um exemplo clássico é a linguagem **Assembly**.

---

**Características da linguagem de baixo nível**

As linguagens de baixo nível são:

* Mais próximas do funcionamento interno da máquina.
* Mais difíceis de ler para o ser humano.
* Mais rápidas em alguns casos.
* Mais dependentes do tipo de processador e arquitetura.
* Usadas quando se precisa de muito controle sobre o hardware.

---

## Assembly

**Assembly** é uma linguagem de baixo nível.

Ela usa comandos mais próximos das instruções que o processador entende.

Exemplo simplificado:

```
MOV AX, 5
ADD AX, 3
```

Explicando de forma simples:

* `MOV AX, 5`: coloca o valor `5` em um registrador chamado `AX`.
* `ADD AX, 3`: soma `3` ao valor que está em `AX`.

Esse tipo de linguagem exige que o programador entenda mais sobre como o processador trabalha internamente.

---

**Vantagem da linguagem de baixo nível**

A principal vantagem é o **controle**.

Com ela, é possível controlar melhor os recursos da máquina.

Ela pode ser usada em:

* Sistemas embarcados.
* Drivers.
* Firmware.
* Sistemas que precisam de alto desempenho.
* Programas muito próximos do hardware.

---

**Desvantagem da linguagem de baixo nível**

A principal desvantagem é a dificuldade.

O código costuma ser mais complexo, menos legível e menos portátil.

Portabilidade significa a capacidade de um programa funcionar em diferentes máquinas ou sistemas com poucas alterações.

---

## Linguagem de Alto Nível

A **linguagem de alto nível** é uma linguagem mais próxima do ser humano.

Ela possui uma sintaxe mais organizada, mais legível e mais fácil de entender.

Exemplos de linguagens de alto nível:

* Python
* Java
* JavaScript
* C#
* PHP
* VisualG
* C
* C++

---

**Características da linguagem de alto nível**

As linguagens de alto nível são:

* Mais fáceis de ler.
* Mais fáceis de escrever.
* Mais próximas da linguagem humana.
* Mais portáveis.
* Mais usadas no desenvolvimento de sistemas, sites, aplicativos e programas.
* Dependem de compiladores ou interpretadores para serem executadas.

---

# Sintaxe

**Sintaxe** é o conjunto de regras de escrita de uma linguagem.

Cada linguagem tem sua forma correta de escrever comandos.

Exemplo em VisualG:

```portugol 
escreval("Digite seu nome: ")
leia(nome)
```

Esse código tem uma estrutura específica.
Se eu escrever fora do padrão da linguagem, o programa pode dar erro.

---

# Compilador

Um **compilador** é um programa que traduz o código escrito pelo programador para uma linguagem que o computador consegue executar.

O computador não entende diretamente linguagens como C, Java ou VisualG.

Então o compilador faz a tradução.

A ideia é:

```
Código escrito pelo programador → Compilador → Código entendido pela máquina
```

---

# Interpretador

Um **interpretador** também traduz o código, mas geralmente faz isso linha por linha durante a execução.

Linguagens como Python e JavaScript costumam usar interpretação ou modelos mistos, dependendo do ambiente.

---

**Vantagens da linguagem de alto nível**

As principais vantagens são:

* Código mais fácil de entender.
* Maior produtividade.
* Maior portabilidade.
* Mais facilidade para manutenção.
* Mais próxima da lógica humana.

---

**Desvantagens da linguagem de alto nível**

As linguagens de alto nível podem:

* Ocupar mais memória.
* Gerar rotinas mais genéricas.
* Ser mais complexas internamente.
* Depender de compiladores, interpretadores ou ambientes de execução.

Mesmo assim, elas são muito usadas porque facilitam bastante o desenvolvimento.

---

# Variáveis e Constantes

Na programação, eu preciso guardar informações na memória do computador.

Para isso, uso **variáveis** e **constantes**.

---

## Variável

Uma **variável** é um espaço reservado na memória do computador para armazenar um dado.

Esse dado pode ser:

* Um número.
* Um texto.
* Um caractere.
* Um valor verdadeiro ou falso.
* Um número decimal.

A variável recebe esse nome porque o valor dela pode mudar durante a execução do programa.

---

> Analogia da caixa

Uma variável é como uma caixa.

Essa caixa tem:

* **Nome**
* **Tipo**
* **Conteúdo**

Exemplo:

```
nome: caractere
idade: inteiro
```

Aqui eu tenho duas “caixas”:

* A caixa `nome`, que guarda texto.
* A caixa `idade`, que guarda número inteiro.

---

- **Exemplo prático**

```portugol
idade: inteiro
```

Isso significa que eu criei uma variável chamada `idade`, e ela vai guardar um número inteiro.

Depois, posso colocar um valor nela:

```portugol
idade <- 18
```

Isso significa que a variável `idade` recebeu o valor `18`.

---

## Constante

Uma **constante** também guarda um valor na memória, mas esse valor não deve mudar durante a execução do programa.

- **Exemplo:**

```
PI = 3.14159
```

O valor de `PI` normalmente não muda.

A diferença principal é:

```
Variável: pode mudar.
Constante: permanece fixa.
```

---

# Tipos de Dados

Os **tipos de dados** indicam qual tipo de informação uma variável pode armazenar.

Isso é importante porque o computador precisa saber como tratar aquele valor.

Um número inteiro, por exemplo, não é tratado da mesma forma que um texto.

---

## Char

O tipo **char** representa um único caractere.

- **Exemplos:**

```
'A'
'B'
'7'
'@'
```

Ele serve para guardar apenas um símbolo.

- **Exemplo:**

```
letra = 'A'
```

---

## Int / Inteiro

O tipo **int**, ou **inteiro**, representa números inteiros.

Ou seja, números sem casas decimais.

- **Exemplos:**

```
1
25
100
-8
0
```

No VisualG, normalmente usamos:

```portugol
idade: inteiro
```

---

## Float / Real

O tipo **float** representa números com casas decimais.

- **Exemplos:**

```
7.5
10.25
3.14
```

No VisualG, o tipo usado é geralmente:

```portugol
real
```

- **Exemplo:**

```portugol
media: real
```

Esse tipo é usado para notas, médias, medidas, preços e valores quebrados.

---

## Double

O tipo **double** também representa números com casas decimais, mas costuma ter mais precisão do que o float.

Ele é usado quando preciso guardar números decimais com mais detalhes.

- **Exemplo:**

```
3.1415926535
```

---

## String / Caractere

Uma **string** representa um texto, ou seja, uma sequência de caracteres.

- **Exemplos:**

```
"Bruss"
"Digite seu nome"
"Técnico em Informática"
```

No VisualG, usamos:

```portugol
nome: caractere
```

Mesmo que o nome do tipo seja `caractere`, ele pode guardar textos.

---

## Boolean / Lógico

O tipo **boolean**, ou **lógico**, representa apenas dois valores:

```
verdadeiro
falso
```

Ele é muito usado em testes lógicos.

Exemplo:

```
senhaCorreta = verdadeiro
```

Na programação, isso é muito importante para decisões.

- **Exemplo:**

```
Se a senha estiver correta, entra no sistema.
Senão, mostra erro.
```

---

# Nomes de Variáveis

Ao criar variáveis, preciso seguir algumas regras.

Essas regras existem para evitar erros e deixar o código mais organizado.

---

## Regras para nomear variáveis

1. O nome da variável deve iniciar com uma letra.
2. Pode conter números, mas não pode começar com número.
3. O caractere `_` pode ser usado no nome.
4. Letras maiúsculas e minúsculas são diferentes.
5. Palavras reservadas não podem ser usadas.
6. O ideal é escolher nomes que tenham significado.

---

**Exemplo correto**

```text
idade
nome
valor1
valor2
media_final
resultado
```

Esses nomes são bons porque indicam o que a variável guarda.

---

**Exemplo incorreto**

```
1valor
nome completo
var
inicio
fim
```

**Explicando:**

* `1valor`: começa com número.
* `nome completo`: tem espaço.
* `var`, `inicio` e `fim`: podem ser palavras reservadas dependendo da linguagem.

---

## Maiúsculas e minúsculas

Em muitas linguagens, letras maiúsculas e minúsculas são diferentes.

Exemplo:

```
idade
Idade
IDADE
```

Esses três nomes podem ser interpretados como variáveis diferentes.

Por isso, é importante manter um padrão.

---

## Nomes com significado

É melhor usar:

```
media
idade
resultado
nomeAluno
```

Do que usar:

```
x
y
z
a
b
```

Nomes claros facilitam a leitura e a manutenção do código.

---

## Operadores Aritméticos

Os **operadores aritméticos** são usados para fazer cálculos.

---

**Principais operadores**

| Operador     | Significado      | Exemplo |
| ------------ | ---------------- | ------- |
| `+`          | Soma             | `5 + 2` |
| `-`          | Subtração        | `5 - 2` |
| `*`          | Multiplicação    | `5 * 2` |
| `/`          | Divisão          | `5 / 2` |
| `%` ou `mod` | Resto da divisão | `5 % 2` |

---

**Soma**

```
5 + 2 = 7
```

Usada para adicionar valores.

---

**Subtração**

```
5 - 2 = 3
```

Usada para tirar um valor de outro.

---

**Multiplicação**

```
5 * 2 = 10
```

Na programação, normalmente usamos `*` para multiplicar.

---

**Divisão**

```
10 / 2 = 5
```

Em algumas linguagens ou pseudocódigos, também pode aparecer como `div`.

---

**Resto da divisão**

O operador `%` ou `mod` retorna o resto de uma divisão.

Exemplo:

```
5 % 2 = 1
```

Porque:

```
5 dividido por 2 = 2
Resto = 1
```

Esse operador é muito usado para verificar se um número é par ou ímpar.

Exemplo:

```
Se numero % 2 = 0, o número é par.
Se numero % 2 = 1, o número é ímpar.
```

---

# Operadores de Atribuição

Os **operadores de atribuição** são usados para colocar ou atualizar valores dentro de variáveis.

---

## Igual `=`

Em muitas linguagens, o sinal `=` é usado para atribuir valor.

- **Exemplo:**

```
idade = 18
```

Significa:

```
A variável idade recebe o valor 18.
```

No VisualG, a atribuição geralmente é feita com:

```portugol
idade <- 18
```

---

## Incremento `++`

O operador `++` aumenta o valor de uma variável em 1.

Exemplo:

```
contador++
```

É o mesmo que:

```
contador = contador + 1
```

---

## Decremento `--`

O operador `--` diminui o valor de uma variável em 1.

- **Exemplo:**

```
contador--
```

É o mesmo que:

```
contador = contador - 1
```

---

## Incremento de valor `+=`

O operador `+=` soma um valor à variável.

Exemplo:

```
total += 10
```

É o mesmo que:

```
total = total + 10
```

---

## Decremento de valor `-=`

O operador `-=` subtrai um valor da variável.

- **Exemplo:**

```
total -= 5
```

É o mesmo que:

```
total = total - 5
```

---

## Operadores de Comparação

Os **operadores de comparação** são usados para comparar valores.

O resultado de uma comparação sempre será um teste lógico:

```
verdadeiro ou falso
```

---

## Principais operadores de comparação

| Operador | Significado    | Exemplo            |
| -------- | -------------- | ------------------ |
| `==`     | Igualdade      | `idade == 18`      |
| `!=`     | Diferença      | `senha != correta` |
| `>`      | Maior que      | `idade > 18`       |
| `<`      | Menor que      | `idade < 18`       |
| `>=`     | Maior ou igual | `idade >= 18`      |
| `<=`     | Menor ou igual | `idade <= 18`      |

---

## Igualdade `==`

O operador `==` verifica se dois valores são iguais.

- **Exemplo:**

```
idade == 18
```

Se a idade for 18, o resultado será verdadeiro.
Se não for, será falso.

---

## Diferença `!=`

O operador `!=` verifica se dois valores são diferentes.

Exemplo:

```
senha != senhaCorreta
```

Se a senha digitada for diferente da senha correta, o resultado será verdadeiro.

---

## Maior que `>`

```
idade > 18
```

Verifica se a idade é maior que 18.

---

## Menor que `<`

```
idade < 18
```

Verifica se a idade é menor que 18.

---

## Maior ou igual `>=`

```
idade >= 18
```

Verifica se a idade é maior ou igual a 18.

---

## Menor ou igual `<=`

```
idade <= 18
```

Verifica se a idade é menor ou igual a 18.

---

# Operadores Lógicos

Os **operadores lógicos** servem para combinar testes lógicos.

Eles trabalham com valores como:

```
verdadeiro
falso
```

Os principais operadores são:

* **E**
* **OU**
* **NÃO**

---

## Operador E

O operador **E** exige que todas as condições sejam verdadeiras.

- **Exemplo:**

```
idade >= 18 E possuiDocumento = verdadeiro
```

Nesse caso, a pessoa só passa se:

* Tiver 18 anos ou mais.
* Possuir documento.

Se uma das condições for falsa, o resultado geral será falso.

---

## Operador OU

O operador **OU** exige que pelo menos uma condição seja verdadeira.

- **Exemplo:**

```
pagamento = dinheiro OU pagamento = cartão
```

Se uma das opções for verdadeira, o teste passa.

---

## Operador NÃO

O operador **NÃO** inverte o resultado lógico.

- **Exemplo:**

```
NÃO aprovado
```

Se `aprovado` for verdadeiro, vira falso.
Se `aprovado` for falso, vira verdadeiro.

---

# Teste Lógico

Um **teste lógico** é uma verificação que retorna apenas dois resultados:

```
verdadeiro ou falso
```

- **Exemplo:**

```
10 > 5
```

Resultado:

```
verdadeiro
```

Outro exemplo:

```
3 == 8
```

Resultado:

```text
falso
```

Na programação, esses testes são muito usados para decisões.

- **Exemplo:**

```
Se a nota for maior ou igual a 6, o aluno está aprovado.
Caso contrário, está reprovado.
```

---

# Algoritmo

Um **algoritmo** é uma sequência de passos para resolver um problema.

Ele precisa ser:

* Claro.
* Organizado.
* Finito.
* Objetivo.
* Escrito em ordem lógica.

A função do algoritmo é resolver um problema.

---

## Importância dos verbos de ação

Ao escrever um algoritmo, é comum cada etapa começar com um verbo de ação.

- **Exemplos:**

* Pegar
* Posicionar
* Subir
* Tirar
* Colocar
* Somar
* Exibir
* Ler
* Guardar

Isso deixa o passo mais direto e facilita entender o que deve ser feito.

---

# Primeiro exemplo de algoritmo — Trocar a lâmpada

```
Algoritmo "Trocar a Lâmpada"

Início

1. Pegar uma escada
2. Posicionar a escada
3. Subir na escada
4. Tirar a lâmpada velha
5. Colocar a lâmpada nova
6. Descer da escada
7. Acender a lâmpada nova
8. Guardar a escada

Fim
```

---

## Explicando o algoritmo

Esse é um algoritmo simples, feito em linguagem natural.

O problema é:

```
Trocar uma lâmpada.
```

A solução foi dividida em passos.

---

**Passo 1 — Pegar uma escada**

```
1. Pegar uma escada
```

Antes de trocar a lâmpada, preciso alcançar o local onde ela está.

A escada é necessária porque a lâmpada geralmente fica em um ponto alto.

---

**Passo 2 — Posicionar a escada**

```
2. Posicionar a escada
```

Não basta pegar a escada.
Ela precisa estar bem posicionada para evitar queda e permitir acesso à lâmpada.

---

**Passo 3 — Subir na escada**

```
3. Subir na escada
```

Agora que a escada está posicionada, posso subir para alcançar a lâmpada.

---

**Passo 4 — Tirar a lâmpada velha**

```
4. Tirar a lâmpada velha
```

A lâmpada antiga precisa ser removida para abrir espaço para a nova.

---

**Passo 5 — Colocar a lâmpada nova**

```
5. Colocar a lâmpada nova
```

Depois de retirar a lâmpada velha, coloco a nova no lugar.

---

**Passo 6 — Descer da escada**

```
6. Descer da escada
```

Depois de instalar a lâmpada, preciso descer com segurança.

---

**Passo 7 — Acender a lâmpada nova**

```
7. Acender a lâmpada nova
```

Esse passo serve para testar se a troca funcionou.

---

**Passo 8 — Guardar a escada(*

```
8. Guardar a escada
```

Depois que o problema foi resolvido, guardo o objeto usado.

---

**Observação importante**

Esse exemplo mostra que um algoritmo não precisa começar com código.

Antes de programar, posso escrever a solução em linguagem natural.

Isso ajuda a organizar o pensamento.

---

# Boas práticas para criar algoritmos

Quando eu for criar um algoritmo, é melhor fazer ele de forma curta e objetiva.

Um algoritmo muito grande e confuso fica mais difícil de testar, corrigir e melhorar.

O ideal é:

* Resolver uma parte do problema por vez.
* Usar passos claros.
* Evitar passos ambíguos.
* Testar se a solução realmente funciona.
* Melhorar o algoritmo se necessário.

---

# Algoritmo para cálculo — Somar dois valores

```
Algoritmo "Somar dois valores"

Início

1. Criar a variável valor1
2. Criar a variável valor2
3. Criar a variável resultado
4. Inserir o primeiro valor
5. Inserir o segundo valor
6. Somar os valores das variáveis
7. Armazenar o valor da soma na variável resultado
8. Exibir o resultado

Fim
```

---

## Explicando o algoritmo

Esse algoritmo resolve o problema de somar dois números.

---

**Passo 1 — Criar a variável valor1**

```
1. Criar a variável valor1
```

Essa variável vai guardar o primeiro número digitado.

---

**Passo 2 — Criar a variável valor2**

```
2. Criar a variável valor2
```

Essa variável vai guardar o segundo número digitado.

---

**Passo 3 — Criar a variável resultado**

```
3. Criar a variável resultado
```

Essa variável vai guardar o resultado da soma.

---

**Passo 4 — Inserir o primeiro valor**

```
4. Inserir o primeiro valor
```

Aqui o usuário informa o primeiro número.

---

**Passo 5 — Inserir o segundo valor**

```
5. Inserir o segundo valor
```

Aqui o usuário informa o segundo número.

---

**Passo 6 — Somar os valores das variáveis**

```
6. Somar os valores das variáveis
```

O algoritmo pega o valor de `valor1` e soma com `valor2`.

---

**Passo 7 — Armazenar o resultado**

```
7. Armazenar o valor da soma na variável resultado
```

O resultado da soma precisa ser guardado em algum lugar.

Por isso, uso a variável `resultado`.

---

**Passo 8 — Exibir o resultado**

```
8. Exibir o resultado
```

Depois do processamento, o resultado precisa aparecer para o usuário.

---

# Teste de Mesa

O **teste de mesa** é uma forma de testar manualmente um algoritmo.

Nele, eu simulo o funcionamento do algoritmo passo a passo, como se fosse o computador.

Isso ajuda a descobrir se a lógica está correta.

---

## Exemplo de teste de mesa

Algoritmo:

```
valor1 = 10
valor2 = 5
resultado = valor1 + valor2
```

Teste:

| Variável  | Valor |
| --------- | ----- |
| valor1    | 10    |
| valor2    | 5     |
| resultado | 15    |

Resultado final:

```
15
```

O teste de mesa é útil porque permite encontrar erros antes mesmo de usar um programa.

---

# VisualG

O **VisualG** é um software usado para escrever e testar algoritmos em Portugol.

Ele é muito usado no começo dos estudos de programação porque permite praticar lógica sem precisar aprender logo de cara uma linguagem mais complexa.

Com ele, posso criar variáveis, ler dados, fazer cálculos e mostrar resultados.

---

## Algoritmo — Somar 3 valores e dividir por 2

```
Algoritmo "Somar 3 valores e dividir por 2"

Início

1. Criar a variável valor1
2. Criar a variável valor2
3. Criar a variável valor3
4. Criar a variável resultado
5. Inserir o primeiro valor
6. Inserir o segundo valor
7. Inserir o terceiro valor
8. Somar os valores das variáveis
9. Dividir o valor da soma por 2
10. Armazenar o valor na variável resultado
11. Exibir o resultado

Fim
```

---

**Explicando esse algoritmo**

Esse algoritmo recebe três valores, soma todos eles e divide o resultado por 2.

Exemplo:

```
valor1 = 10
valor2 = 20
valor3 = 30
```

Soma:

```text
10 + 20 + 30 = 60
```

Divisão por 2:

```text
60 / 2 = 30
```

Resultado:

```text
30
```

---

**Observação importante**

Esse algoritmo não calcula a média de três valores, porque para calcular a média de três valores seria necessário dividir por 3.

Neste caso, como a divisão é por 2, o algoritmo está apenas somando três valores e dividindo a soma por 2.

---

# Primeiro exemplo no VisualG — Leitor de nome e idade

Agora, no VisualG, foi criado um algoritmo para ler o nome e a idade do usuário.

---

**Código completo**

```portugol
algoritmo "Leitor de nome e idade"

var
   nome: caractere
   idade: inteiro

inicio
   escreval("Digite o seu nome: ")
   leia(nome)

   escreval("Digite a sua idade: ")
   leia(idade)

   escreval("O nome digitado é ", nome, " e sua idade é ", idade)

fimalgoritmo
```

---

**Explicando linha por linha**

```portugol
algoritmo "Leitor de nome e idade"
```

Essa linha define o nome do algoritmo.

O nome serve para identificar o programa.

---

```portugol
var
```

Essa parte indica o início da área de declaração de variáveis.

É aqui que eu digo quais variáveis o programa vai usar.

---

```portugol
nome: caractere
```

Aqui crio uma variável chamada `nome`.

Ela é do tipo `caractere`, porque vai guardar texto.

---

```portugol
idade: inteiro
```

Aqui crio uma variável chamada `idade`.

Ela é do tipo `inteiro`, porque vai guardar um número inteiro.

---

```portugol
inicio
```

Essa linha indica onde começa a execução do algoritmo.

A partir daqui, o programa começa a seguir os comandos.

---

```portugol
escreval("Digite o seu nome: ")
```

O comando `escreval` mostra uma mensagem na tela.

Nesse caso, ele pede para o usuário digitar o nome.

---

```portugol
leia(nome)
```

O comando `leia` recebe uma informação digitada pelo usuário.

Aqui, o valor digitado será armazenado dentro da variável `nome`.

---

```portugol
escreval("Digite a sua idade: ")
```

Essa linha mostra uma nova mensagem, pedindo a idade do usuário.

---

```portugol
leia(idade)
```

Aqui o programa lê a idade digitada e guarda esse valor na variável `idade`.

---

```portugol
escreval("O nome digitado é ", nome, " e sua idade é ", idade)
```

Essa linha exibe uma frase com os valores armazenados nas variáveis.

Ela junta texto fixo com valores das variáveis.

Isso é chamado de **concatenação**.

---

```portugol
fimalgoritmo
```

Essa linha indica o fim do algoritmo.

---

**Como executar**

Para executar no VisualG, posso pressionar:

```text
F9
```

Se o código estiver correto, o programa será executado e pedirá o nome e a idade.

---

# Concatenação

**Concatenar** significa juntar informações.

Na programação, normalmente significa juntar textos com variáveis.

- **Exemplo:**

```portugol
escreval("Olá, ", nome)
```

Se a variável `nome` tiver o valor `Bruss`, a saída será:

```text
Olá, Bruss
```

A concatenação é muito usada para montar mensagens personalizadas.

---

# Segundo exemplo no VisualG — Somar dois valores

---

**Código completo**

```portugol
algoritmo "Somar dois valores"

var
   resultado, valor1, valor2: inteiro

inicio
   escreval("Digite o primeiro valor")
   leia(valor1)

   escreval("Digite o segundo valor")
   leia(valor2)

   resultado <- valor1 + valor2

   escreval("O resultado da soma dos valores é ", resultado)

fimalgoritmo
```

---

**Explicando linha por linha**

```portugol
algoritmo "Somar dois valores"
```

Define o nome do algoritmo.

Nesse caso, o objetivo é somar dois números.

---

```portugol
var
```

Indica a área onde as variáveis serão declaradas.

---

```portugol
resultado, valor1, valor2: inteiro
```

Aqui são criadas três variáveis do tipo inteiro:

* `valor1`: guarda o primeiro número.
* `valor2`: guarda o segundo número.
* `resultado`: guarda o resultado da soma.

Como todas são do mesmo tipo, posso declarar na mesma linha.

---

```portugol
inicio
```

Indica o começo dos comandos do programa.

---

```portugol
escreval("Digite o primeiro valor")
```

Mostra uma mensagem pedindo o primeiro valor.

---

```portugol
leia(valor1)
```

Lê o número digitado pelo usuário e guarda dentro da variável `valor1`.

---

```portugol
escreval("Digite o segundo valor")
```

Mostra uma mensagem pedindo o segundo valor.

---

```portugol
leia(valor2)
```

Lê o segundo número digitado e guarda dentro da variável `valor2`.

---

```portugol
resultado <- valor1 + valor2
```

Essa é a linha do processamento.

O programa soma o valor de `valor1` com o valor de `valor2`.

Depois, armazena o resultado dentro da variável `resultado`.

O símbolo `<-` significa “recebe”.

Então posso ler assim:

```
resultado recebe valor1 + valor2
```

---

```portugol
escreval("O resultado da soma dos valores é ", resultado)
```

Mostra na tela uma mensagem com o resultado da soma.

Aqui acontece concatenação entre o texto e a variável `resultado`.

---

```portugol
fimalgoritmo
```

Finaliza o algoritmo.

---

**Exemplo de execução**

Se eu digitar:

```
valor1 = 10
valor2 = 20
```

O processamento será:

```
resultado = 10 + 20
resultado = 30
```

Saída:

```text
O resultado da soma dos valores é 30
```

---

# Terceiro exemplo no VisualG — Média de quatro valores

---

**Código completo**

```portugol
algoritmo "Média de quatro valores"

var
   media, valor1, valor2, valor3, valor4: real

inicio
   escreval("Digite o primeiro valor")
   leia(valor1)

   escreval("Digite o segundo valor")
   leia(valor2)

   escreval("Digite o terceiro valor")
   leia(valor3)

   escreval("Digite o quarto valor")
   leia(valor4)

   media <- (valor1 + valor2 + valor3 + valor4) / 4

   escreval("O resultado da média dos valores é ", media)

fimalgoritmo
```

---

**Explicando linha por linha**

```portugol
algoritmo "Média de quatro valores"
```

Define o nome do algoritmo.

O objetivo é calcular a média de quatro valores.

---

```portugol
var
```

Indica o início da área de declaração das variáveis.

---

```portugol
media, valor1, valor2, valor3, valor4: real
```

Aqui são criadas cinco variáveis do tipo `real`.

Uso `real` porque a média pode ter casas decimais.

Exemplo:

```
7.5
8.25
9.75
```

As variáveis são:

* `valor1`: guarda o primeiro valor.
* `valor2`: guarda o segundo valor.
* `valor3`: guarda o terceiro valor.
* `valor4`: guarda o quarto valor.
* `media`: guarda o resultado final da média.

---

```portugol
inicio
```

Marca o início da execução do algoritmo.

---

```portugol
escreval("Digite o primeiro valor")
```

Mostra uma mensagem pedindo o primeiro valor.

---

```portugol
leia(valor1)
```

Lê o primeiro valor digitado e armazena na variável `valor1`.

---

```portugol
escreval("Digite o segundo valor")
```

Mostra uma mensagem pedindo o segundo valor.

---

```portugol
leia(valor2)
```

Lê o segundo valor digitado e armazena na variável `valor2`.

---

```portugol
escreval("Digite o terceiro valor")
```

Mostra uma mensagem pedindo o terceiro valor.

---

```portugol
leia(valor3)
```

Lê o terceiro valor digitado e armazena na variável `valor3`.

---

```portugol
escreval("Digite o quarto valor")
```

Mostra uma mensagem pedindo o quarto valor.

---

```portugol
leia(valor4)
```

Lê o quarto valor digitado e armazena na variável `valor4`.

---

```portugol
media <- (valor1 + valor2 + valor3 + valor4) / 4
```

Essa linha calcula a média.

Primeiro, o programa soma os quatro valores:

```text
valor1 + valor2 + valor3 + valor4
```

Os parênteses garantem que a soma aconteça antes da divisão.

Depois, o resultado da soma é dividido por 4.

Por fim, o valor calculado é armazenado na variável `media`.

---

```portugol
escreval("O resultado da média dos valores é ", media)
```

Mostra na tela o resultado da média.

O texto fixo é juntado com o valor da variável `media`.

---

```portugol
fimalgoritmo
```

Finaliza o algoritmo.

---

**Exemplo de execução**

Se eu digitar:

```text
valor1 = 8
valor2 = 7
valor3 = 9
valor4 = 6
```

A conta será:

```text
media = (8 + 7 + 9 + 6) / 4
media = 30 / 4
media = 7.5
```

Saída:

```text
O resultado da média dos valores é 7.5
```

---

# Conceito Fundamental

O conceito mais importante desta aula é entender que um programa trabalha com dados armazenados em variáveis.

Esses dados podem ser textos, números inteiros, números reais ou valores lógicos.

Com os operadores, consigo fazer cálculos, comparações e atribuições.

Com algoritmos, consigo organizar os passos para resolver um problema.

No VisualG, começo a transformar esses passos em código, usando comandos como `escreval`, `leia`, variáveis e atribuições.

---

# Em resumo

Nesta aula, aprendi que um programa de computador é uma sequência de instruções organizadas.

Também entendi a diferença entre linguagens de baixo nível e alto nível.

As linguagens de baixo nível são mais próximas da máquina, enquanto as linguagens de alto nível são mais próximas do ser humano.

Aprendi que variáveis são espaços na memória usados para armazenar dados, e que cada variável deve ter um tipo.

Também estudei operadores aritméticos, de atribuição, comparação e lógica.

Além disso, vi que algoritmos são sequências de passos criadas para resolver problemas.

No VisualG, comecei a escrever algoritmos reais, lendo dados, armazenando em variáveis, processando informações e exibindo resultados.

---

**Resumo Relâmpago**

1. Programa de computador é um conjunto de instruções para resolver uma tarefa.
2. Linguagem de baixo nível é mais próxima da máquina, como Assembly.
3. Linguagem de alto nível é mais próxima do ser humano e mais fácil de entender.
4. Variável é um espaço reservado na memória para guardar dados.
5. Uma variável possui nome, tipo e conteúdo.
6. Tipos de dados definem se a variável guarda texto, número ou valor lógico.
7. Operadores aritméticos servem para fazer cálculos.
8. Operadores de comparação retornam verdadeiro ou falso.
9. Algoritmo é uma sequência organizada de passos para resolver um problema.
10. No VisualG, uso `escreval`, `leia`, variáveis e atribuições para criar meus primeiros programas.

---

# Exercícios Práticos no VisualG

**Ideia Principal**

Pratiquei a criação de algoritmos no VisualG utilizando os conceitos fundamentais de programação:

* Entrada de dados (`leia`)
* Saída de dados (`escreval`)
* Variáveis
* Operações matemáticas
* Atribuição de valores
* Processamento de dados

O objetivo desses exercícios foi transformar problemas do cotidiano em algoritmos capazes de realizar cálculos automaticamente.

---

# Calculadora Simples

**Objetivo**

Criar uma calculadora capaz de realizar as quatro operações matemáticas básicas:

* Soma
* Subtração
* Multiplicação
* Divisão

---

- Código Completo

```portugol
algoritmo "Calculadora"

var

num1, num2, resSoma, resSub, resMult, resDiv: real

inicio

// Bloco de Entrada de Dados

escreval("Digite o primeiro número")
leia(num1)

escreval("Digite o segundo número")
leia(num2)

// Bloco de Processamento de Dados

resSoma <- num1 + num2
resSub <- num1 - num2
resMult <- num1 * num2
resDiv <- num1 / num2

// Bloco de Saída de Dados

escreval("A soma dos dois valores é: ", resSoma)
escreval("A subtração dos dois valores é: ", resSub)
escreval("A multiplicação dos dois valores é: ", resMult)
escreval("A divisão dos dois valores é: ", resDiv)

fimalgoritmo
```

---

**Explicação Linha por Linha**

- **Declaração das Variáveis**

```portugol
num1, num2, resSoma, resSub, resMult, resDiv: real
```

Cria seis variáveis do tipo real.

| Variável | Função                     |
| -------- | -------------------------- |
| num1     | Primeiro número digitado   |
| num2     | Segundo número digitado    |
| resSoma  | Resultado da soma          |
| resSub   | Resultado da subtração     |
| resMult  | Resultado da multiplicação |
| resDiv   | Resultado da divisão       |

Foi utilizado o tipo `real` porque o usuário pode digitar números com casas decimais.

- **Exemplo:**

```
10,5
7,8
3,14
```

---

**Entrada de Dados**

```portugol
escreval("Digite o primeiro número")
leia(num1)
```

Exibe uma mensagem e aguarda o usuário digitar um valor.

O valor digitado será armazenado dentro da variável `num1`.

---

```portugol
escreval("Digite o segundo número")
leia(num2)
```

Repete o mesmo processo para a segunda variável.

---

**Processamento**

```portugol
resSoma <- num1 + num2
```

Soma os dois números.

---

```portugol
resSub <- num1 - num2
```

Subtrai o segundo número do primeiro.

---

```portugol
resMult <- num1 * num2
```

Multiplica os dois valores.

---

```portugol
resDiv <- num1 / num2
```

Divide o primeiro valor pelo segundo.

---

**Saída de Dados**

```portugol
escreval("A soma dos dois valores é: ", resSoma)
```

Mostra o resultado da soma.

---

```portugol
escreval("A subtração dos dois valores é: ", resSub)
```

Mostra o resultado da subtração.

---

```portugol
escreval("A multiplicação dos dois valores é: ", resMult)
```

Mostra o resultado da multiplicação.

---

```portugol
escreval("A divisão dos dois valores é: ", resDiv)
```

Mostra o resultado da divisão.

---

- Estrutura Utilizada

Este programa já segue a estrutura clássica de qualquer sistema:

```
Entrada → Processamento → Saída
```

Essa é uma das estruturas mais importantes da informática.

---

# Expressão Numérica

**Objetivo**

Resolver uma expressão matemática utilizando variáveis.

---

**Código Completo**

```portugol
algoritmo "Expressao Numerica"

var

num1, num2, result: real

inicio

num1 <- 2
num2 <- 3

// Processamento dos Dados

result <- ((num1 + num2) * (num1 - num2)) / 4

// Saída de Dados

escreval("Cálculo da expressão ((a+b)*(a-b))/4")
escreval("O resultado da expressão numérica é: ", result)

fimalgoritmo
```

---

**O que mudou?**

Neste algoritmo não existe entrada de dados.

O usuário não digita nada.

Os valores já são definidos pelo programador.

---

```portugol
num1 <- 2
num2 <- 3
```

O operador `<-` significa "recebe".

Podemos ler assim:

```
num1 recebe 2
num2 recebe 3
```

---

**Resolvendo a Expressão**

A expressão é:

```
((a+b)*(a-b))/4
```

Substituindo pelos valores:

```
((2+3)*(2-3))/4
```

Primeiro:

```
(5 * -1)/4
```

Depois:

```
-5/4
```

Resultado:

```
-1,25
```

---

- Importância do Uso dos Parênteses

Os parênteses controlam a ordem das operações.

Sem eles o resultado poderia ser diferente.

Lembrando da regra:

- **PEMDAS**

| Letra | Operação      |
| ----- | ------------- |
| P     | Parênteses    |
| E     | Expoentes     |
| M     | Multiplicação |
| D     | Divisão       |
| A     | Adição        |
| S     | Subtração     |

---

@ Cálculo da Altura de um Prédio

**Objetivo**

Criar um programa capaz de calcular a altura de um prédio utilizando a sombra como referência.

---

**Código Informado**

```portugol
algoritmo "Altura do Predio"

var

comprimentoSombra, alturaReferencia, alturaPredio: real

inicio

escreval("Digite o comprimento da sombra do prédio")
leia(comprimentoSombra)

escreval("Digite a altura de referência")
leia(alturaReferencia)

alturaPredio <- alturaReferencia * (comprimentoSombra / comprimentoSombra)

escreval("A altura do prédio é: ", alturaPredio)

fimalgoritmo
```

---

**Observação Importante**

Da forma como está escrito:

```portugol
comprimentoSombra / comprimentoSombra
```

o resultado será sempre:

```text
1
```

Porque qualquer número dividido por ele mesmo resulta em 1.

Exemplo:

```text
10 ÷ 10 = 1
50 ÷ 50 = 1
100 ÷ 100 = 1
```

Consequentemente:

```portugol
alturaPredio <- alturaReferencia * 1
```

O resultado será sempre igual à altura de referência.

---

**Como normalmente esse problema é resolvido**

Em matemática usamos semelhança de triângulos.

Seriam necessárias informações como:

* Altura de um objeto de referência.
* Sombra do objeto de referência.
* Sombra do prédio.

Então:

```
Altura do prédio =
(Altura da referência × Sombra do prédio)
/ Sombra da referência
```

Isso gera um resultado proporcional.

---

# Área de um Quadrado

**Objetivo**

Calcular a área de um quadrado.

---

**Conceito Matemático**

A fórmula da área do quadrado é:

```
Área = lado × lado
```

ou

```
Área = lado²
```

---

**Código**

```portugol
algoritmo "Area do Quadrado"

var

result, lado: real

inicio

escreval("Cálculo da área do quadrado")

escreval("Digite a medida de um dos lados do quadrado")
leia(lado)

result <- lado * lado

escreval("A área do quadrado é: ", result, " m²")

fimalgoritmo
```

---

- **Exemplo**

Se:

```
lado = 5
```

Então:

```
área = 5 × 5
área = 25
```

Resultado:

```
25 m²
```

---

# Área do Retângulo (Exercício Feito por Mim)

**Objetivo**

Calcular a área de um retângulo.

---

**Fórmula**

```
Área = Base × Altura
```

ou

```
Área = lado maior × lado menor
```

---

**Código**

```portugol
algoritmo "Area do Retangulo"

var

result, ladoMenor, ladoMaior: real

inicio

escreval("Cálculo da área do retângulo")

escreval("Digite o lado maior do retângulo")
leia(ladoMaior)

escreval("Digite o lado menor do retângulo")
leia(ladoMenor)

result <- ladoMaior * ladoMenor

escreval("A área do retângulo é: ", result, " m²")

fimalgoritmo
```

---

**Exemplo**

Se:

```
ladoMaior = 8
ladoMenor = 4
```

Então:

```
8 × 4 = 32
```

Resultado:

```
32 m²
```

---

# Comissão sobre Vendas (Exercício Feito por Mim)

**Objetivo**

Calcular a comissão de um vendedor.

---

**Comissão Definida**

```
12%
```

---

**Código**

```portugol
algoritmo "Comissao"

var

vendas, comissao, resultado: real

inicio

escreval("========")
escreval("Magazine das Roupas")
escreval("========")
escreval("")

escreval("Digite o total das vendas realizadas pelo vendedor:")
leia(vendas)

comissao <- 12/100

resultado <- vendas * comissao

escreval("A comissão do vendedor é de R$: ", resultado)

fimalgoritmo
```

---

**Explicando o Cálculo**

```portugol
comissao <- 12/100
```

Transforma:

```
12%
```

em:

```
0,12
```

---

Se o vendedor vendeu:

```
R$ 5.000
```

Então:

```
5000 × 0,12
```

Resultado:

```
R$ 600
```

---

# Desconto para Cliente (Exercício Feito por Mim)

**Objetivo**

Aplicar desconto de 15% em uma compra.

---

**Código**

```portugol
algoritmo "Desconto Cliente"

var

valCompra, valFinal, desconto: real
cliente: caractere

inicio

escreval("Escreva o valor da compra")
leia(valCompra)

escreval("Digite o nome do cliente")
leia(cliente)

desconto <- valCompra * 15/100

valFinal <- valCompra - desconto

escreval("O cliente é: ", cliente)
escreval("O valor da compra é: ", valCompra)
escreval("O valor a ser descontado é: ", desconto)
escreval("O valor final é: ", valFinal)

fimalgoritmo
```

---

**Como o cálculo funciona**

- Primeiro

Calcula o desconto:

```portugol
desconto <- valCompra * 15/100
```

---

- Depois

Subtrai o desconto:

```portugol
valFinal <- valCompra - desconto
```

---

- **Exemplo**

Compra:

```
R$ 1.000
```

Desconto:

```t
15% de 1000 = 150
```

Valor final:

```
1000 - 150 = 850
```

Resultado:

```
Valor final = R$ 850
```

---

## Conceito Fundamental

Todos os exercícios desta aula seguem a mesma lógica:

```
1. Criar variáveis
2. Receber dados
3. Processar informações
4. Exibir resultados
```

Essa estrutura é a base da programação.

Independentemente da linguagem utilizada futuramente (Python, Java, C#, PHP ou JavaScript), o raciocínio continuará sendo exatamente o mesmo.

---

# Em Resumo

Nesta aula pratiquei a criação de algoritmos no VisualG utilizando operações matemáticas, variáveis, entrada e saída de dados. Desenvolvi uma calculadora simples, resolvi uma expressão numérica, calculei áreas geométricas, comissão de vendas e desconto para clientes. Também observei que um algoritmo precisa ser analisado cuidadosamente para verificar se a fórmula utilizada realmente resolve o problema proposto. Além disso, comecei a criar algoritmos próprios, exercitando o raciocínio lógico e a capacidade de transformar problemas do mundo real em soluções computacionais.

**Resumo Relâmpago**

1. Todo programa segue a lógica Entrada → Processamento → Saída.
2. Variáveis armazenam informações temporariamente na memória.
3. O tipo `real` permite trabalhar com números decimais.
4. A calculadora realizou soma, subtração, multiplicação e divisão.
5. Valores podem ser definidos diretamente no código sem entrada do usuário.
6. Parênteses controlam a ordem das operações matemáticas.
7. A área do quadrado é calculada por `lado × lado`.
8. A área do retângulo é calculada por `lado maior × lado menor`.
9. Porcentagens podem ser convertidas para decimal dividindo por 100.
10. Criar algoritmos próprios é uma das melhores formas de desenvolver lógica de programação.

---

# Estruturas Condicionais (SE / SENÃO)

**Ideia Principal**

Trabalhar com um dos conceitos mais importantes da programação: **tomada de decisão**.

Até agora os algoritmos apenas executavam instruções em sequência:

```
Início
↓
Executa passo 1
↓
Executa passo 2
↓
Executa passo 3
↓
Fim
```

Agora os programas começam a pensar de forma diferente:

```
SE acontecer uma condição
    faça uma coisa
SENÃO
    faça outra
```

É exatamente assim que sistemas reais funcionam.

- **Exemplos:**

* Se a senha estiver correta → permitir acesso.
* Se o saldo for suficiente → realizar compra.
* Se a média for maior que 5 → aprovar aluno.
* Se o funcionário ganhar menos de R$ 2.000 → conceder aumento.

---

# Cálculo de Combustível

**Objetivo**

Calcular quanto será pago para abastecer um automóvel.

---

**Código**

```portugol
algoritmo "Calculo Combustivel"

var

valorCombustivel, litrosCombustivel, resultado: real

inicio

escreval("Digite o valor do combustível:")
leia(valorCombustivel)

escreval("Digite a quantidade de litros abastecida:")
leia(litrosCombustivel)

escreval("")

resultado <- valorCombustivel * litrosCombustivel

escreval("O valor a ser pago será de R$ ", resultado)

fimalgoritmo
```

---

**Explicação Linha por Linha**

- Entrada de Dados

```portugol
leia(valorCombustivel)
```

Recebe o preço de cada litro.

**Exemplo:**

```
R$ 5,89
```

---

```portugol
leia(litrosCombustivel)
```

Recebe a quantidade de litros abastecida.

- Exemplo:

```
40 litros
```

---

**Processamento**

```portugol
resultado <- valorCombustivel * litrosCombustivel
```

Multiplica o preço do litro pela quantidade de litros.

- Exemplo:

```
5,89 × 40
= 235,60
```

---

**Saída**

```portugol
escreval("O valor a ser pago será de R$ ", resultado)
```

Exibe o valor final do abastecimento.

---

# Cálculo de Combustível + Consumo do Veículo

**Objetivo**

Além de calcular o valor pago pelo combustível, calcular também o consumo médio do veículo.

---

**Código**

```portugol
algoritmo "Consumo do Veiculo"

var

valorCombustivel, litrosCombustivel, resultado: real
kmPercorrido, kmLitro, consumo: real

inicio

escreval("Digite o valor do combustível:")
leia(valorCombustivel)

escreval("Digite a quantidade de litros abastecida:")
leia(litrosCombustivel)

escreval("Digite quantos Km/L o carro faz:")
leia(kmLitro)

escreval("Informe quantos quilômetros foram percorridos:")
leia(kmPercorrido)

resultado <- valorCombustivel * litrosCombustivel

consumo <- kmPercorrido / litrosCombustivel

escreval("O valor a ser pago será de R$ ", resultado)
escreval("O seu consumo será de: ", consumo, " Km/L")

fimalgoritmo
```

---

**Entendendo o Consumo**

A fórmula utilizada foi:

```
Consumo = Km Percorrido ÷ Litros Gastos
```

- Exemplo:

```
300 km percorridos
25 litros consumidos
```

Resultado:

```
300 ÷ 25 = 12 Km/L
```

Isso significa que o carro percorre 12 quilômetros para cada litro consumido.

---

**Observação**

A variável:

```portugol
kmLitro
```

foi lida mas não utilizada no cálculo.

O cálculo do consumo já é obtido através de:

```portugol
kmPercorrido / litrosCombustivel
```

Portanto essa variável acaba ficando desnecessária nesse algoritmo.

---

# Hospedagem em Hotel (Exercício Feito por Mim)

**Objetivo**

Calcular o valor total de uma hospedagem.

---

**Situação**

* Diária por pessoa: R$ 180
* Quantidade de pessoas: 4
* Quantidade de dias: 6

---

**Código**

```portugol
algoritmo "Hospedagem"

var

valorDiaria, dias, resultado, quantidadePessoas: real

inicio

escreval("Digite a quantidade de pessoas")
leia(quantidadePessoas)

escreval("Digite a quantidade de dias")
leia(dias)

valorDiaria <- 180

resultado <- quantidadePessoas * valorDiaria * dias

escreval("O valor a ser pago será de R$ ", resultado)

fimalgoritmo
```

---

**Explicando a Fórmula**

```portugol
resultado <- quantidadePessoas * valorDiaria * dias
```

O programa calcula:

```
Quantidade de Pessoas
×
Valor da Diária
×
Quantidade de Dias
```

---

**Exemplo**

```
4 pessoas
R$ 180 por diária
6 dias
```

---

Resultado:

```
4 × 180 × 6

720 × 6

4320
```

Valor final:

```
R$ 4.320
```

---

# Estrutura Condicional

**O que é?**

Uma estrutura condicional permite que o programa tome decisões.

Sintaxe:

```portugol
se (condição) entao

    comandos

senao

    outros comandos

fimse
```

---

> Analogia

Imagine uma catraca de metrô.

```
SE possuir bilhete
    entrar
SENÃO
    bloquear entrada
```

É exatamente esse raciocínio que o computador utiliza.

---

# Média Final com Condicional

**Objetivo**

Verificar se um aluno foi aprovado ou reprovado.

---

**Código**

```portugol
algoritmo "Media Final"

var

media, nota1, nota2, nota3, nota4: real

inicio

escreval("Algoritmo para calcular a Média Final")
escreval("")

escreval("Digite a nota do 1° bimestre")
leia(nota1)

escreval("Digite a nota do 2° bimestre")
leia(nota2)

escreval("Digite a nota do 3° bimestre")
leia(nota3)

escreval("Digite a nota do 4° bimestre")
leia(nota4)

media <- (nota1 + nota2 + nota3 + nota4) / 4

se (media >= 5) entao

   escreval("Aluno aprovado com média final: ", media)

senao

   escreval("Aluno reprovado com média final: ", media)

fimse

fimalgoritmo
```

---

**Como o Computador Decide**

Exemplo:

```
7
8
5
6
```

Média:

```
(7+8+5+6)/4

26/4

6,5
```

Teste:

```
6,5 >= 5
```

Resultado:

```
Verdadeiro
```

Mensagem:

```
Aluno aprovado
```

---

# Hospedagem com Desconto

**Objetivo**

Conceder desconto para clientes que ficarem mais de 8 dias hospedados.

---

**Regra**

```text
Se ficar mais de 8 dias
→ desconto de 15%
```

---

**Código Corrigido**

```portugol
algoritmo "Hotel com Desconto"

var

valorDiaria, dias, resultado, quantidadePessoas: real
desconto, valorDesconto: real

inicio

escreval("Digite a quantidade de pessoas")
leia(quantidadePessoas)

escreval("Digite a quantidade de dias")
leia(dias)

valorDiaria <- 180

resultado <- quantidadePessoas * valorDiaria * dias

se (dias > 8) entao

   desconto <- 15/100

   valorDesconto <- resultado - (resultado * desconto)

   escreval("O valor com desconto é de R$ ", valorDesconto)

senao

   escreval("O valor a ser pago será de R$ ", resultado)

fimse

fimalgoritmo
```

---

**Entendendo o Cálculo**

- Exemplo:

```
Resultado = R$ 5.000
```

Desconto:

```
15% = 0,15
```

Valor descontado:

```
5000 × 0,15

750
```

Valor final:

```
5000 - 750

4250
```

---

# Reajuste Salarial (Exercício Feito por Mim)

**Objetivo**

Conceder aumento de 25% apenas para funcionários com salário inferior a R$ 2.000.

---

**Código**

```portugol
algoritmo "Reajuste Salarial"

var

salario, aumento, valorFinal: real
nome: caractere

inicio

escreval("Digite o seu nome")
leia(nome)

escreval("Digite o seu salário")
leia(salario)

escreval("Funcionário: ", nome)

se (salario < 2000) entao

   aumento <- 25/100

   valorFinal <- salario + (salario * aumento)

   escreval("Seu salário foi de R$ ", salario,
             " para R$ ", valorFinal)

senao

   escreval("Seu salário não terá aumento")

fimse

fimalgoritmo
```

---

**Como o Cálculo Funciona**

Salário:

```
R$ 1.800
```

Aumento:

```
25%
```

Convertendo:

```
25 ÷ 100 = 0,25
```

Calculando:

```
1800 × 0,25

450
```

Novo salário:

```
1800 + 450

2250
```

Resultado:

```
R$ 2.250
```

---

**Conceito Fundamental**

As estruturas condicionais são responsáveis por dar inteligência aos programas.

Sem elas, um programa apenas executa tarefas em sequência.

Com elas, o programa consegue:

* Comparar valores.
* Tomar decisões.
* Executar caminhos diferentes.
* Resolver problemas mais complexos.

Praticamente todos os sistemas modernos utilizam estruturas condicionais.

- Exemplos:

* Login de usuário.
* Sistemas bancários.
* Jogos.
* Aplicativos.
* Sites.
* Inteligência Artificial.

Tudo depende de decisões lógicas.

---

# Em Resumo

Nesta aula aprendi a criar algoritmos envolvendo cálculos de combustível, consumo de veículos, hospedagem em hotel e reajuste salarial. Também comecei a utilizar estruturas condicionais através dos comandos `SE`, `SENÃO` e `FIMSE`, permitindo que os programas tomem decisões com base em determinadas condições. Com isso, os algoritmos deixam de apenas executar operações e passam a reagir a diferentes situações, tornando-se mais próximos dos sistemas reais utilizados no mercado.

**Resumo Relâmpago**

1. Estruturas condicionais permitem que o programa tome decisões.
2. O comando `SE` testa uma condição lógica.
3. O comando `SENÃO` executa uma alternativa quando a condição é falsa.
4. O cálculo de combustível utiliza preço × quantidade de litros.
5. Consumo de combustível é calculado por Km percorrido ÷ litros consumidos.
6. O valor de hospedagem depende da quantidade de pessoas e dias.
7. Descontos podem ser aplicados usando porcentagens convertidas para decimal.
8. A média escolar é obtida somando as notas e dividindo pela quantidade de avaliações.
9. Reajustes salariais podem ser controlados através de condições lógicas.
10. A tomada de decisão é uma das bases fundamentais da programação.

---

# Estruturas Condicionais Encadeadas (SE, SENÃO SE e SENÃO)

**Ideia Principal**

Aqui aprofundei o uso das estruturas condicionais, permitindo que um algoritmo tome decisões mais complexas.

Até agora eu utilizava apenas:

```
SE condição
    faça algo
SENÃO
    faça outra coisa
FIMSE
```

Agora comecei a utilizar condições encadeadas:

```
SE condição 1
    faça algo
SENÃO
    SE condição 2
        faça outra coisa
    SENÃO
        faça uma terceira coisa
    FIMSE
FIMSE
```

Esse tipo de estrutura é extremamente comum em sistemas reais porque normalmente existem várias possibilidades para uma mesma situação.

**Exemplos:**

* Aprovar, recuperar ou reprovar um aluno.
* Calcular diferentes valores de frete.
* Aplicar reajustes salariais diferentes.
* Classificar clientes em categorias.
* Definir descontos conforme o valor da compra.

---

# Média Escolar com Recuperação

**Objetivo**

Classificar um aluno em:

* Aprovado
* Recuperação
* Reprovado

---

**Código**

```portugol
algoritmo "Media Escolar"

var

media, n1, n2, n3, n4: real

inicio

escreval("Entre com a nota 1")
leia(n1)

escreval("Entre com a nota 2")
leia(n2)

escreval("Entre com a nota 3")
leia(n3)

escreval("Entre com a nota 4")
leia(n4)

media <- (n1 + n2 + n3 + n4) / 4

se (media >= 6) entao

   escreval("Aluno Aprovado")

senao

   se (media >= 5) entao

      escreval("Aluno em Recuperação")

   senao

      escreval("Aluno Reprovado")

   fimse

fimse

fimalgoritmo
```

---

**Como o algoritmo pensa**

- **Primeira verificação**

```portugol
se (media >= 6)
```

Pergunta:

```
A média é maior ou igual a 6?
```

Se sim:

```
Aluno Aprovado
```

O algoritmo termina a decisão.

---

**Segunda verificação**

Caso a primeira condição seja falsa:

```portugol
se (media >= 5)
```

Agora ele pergunta:

```
A média é maior ou igual a 5?
```

Se sim:

```
Aluno em Recuperação
```

---

**Última possibilidade**

Se nenhuma condição anterior for verdadeira:

```
Aluno Reprovado
```

---

- **Exemplo 1**

Notas:

```
8
7
6
9
```

Média:

```
(8+7+6+9)/4

30/4

7,5
```

Resultado:

```
Aluno Aprovado
```

---

- **Exemplo 2**

Notas:

```
5
5
6
4
```

Média:

```
20/4

5
```

Resultado:

```
Aluno em Recuperação
```

---

- **Exemplo 3**

Notas:

```
4
3
5
4
```

Média:

```
16/4

4
```

Resultado:

```
Aluno Reprovado
```

---

# Sistema de Frete

**Objetivo**

Calcular o valor do frete de acordo com o valor da compra.

---

**Regras**

| Valor da Compra      | Frete    |
| -------------------- | -------- |
| Acima de R$ 300      | Grátis   |
| R$ 200 até R$ 299,99 | R$ 15,50 |
| R$ 150 até R$ 199,99 | R$ 25,50 |
| Abaixo de R$ 150     | R$ 37,50 |

---

**Código Organizado**

```portugol
algoritmo "Frete"

var

valorDaCompra, valorFinal: real

inicio

escreval("Digite o valor da compra:")
leia(valorDaCompra)

se (valorDaCompra >= 300) entao

   escreval("Frete Grátis")

senao

   se (valorDaCompra >= 200) entao

      valorFinal <- valorDaCompra + 15.50

      escreval("Você pagará R$ 15,50 de frete")
      escreval("O valor total da compra é R$ ", valorFinal)

   senao

      se (valorDaCompra >= 150) entao

         valorFinal <- valorDaCompra + 25.50

         escreval("Você pagará R$ 25,50 de frete")
         escreval("O valor total da compra é R$ ", valorFinal)

      senao

         valorFinal <- valorDaCompra + 37.50

         escreval("Você pagará R$ 37,50 de frete")
         escreval("O valor total da compra é R$ ", valorFinal)

      fimse

   fimse

fimse

fimalgoritmo
```

---

**Entendendo a Lógica**

Imagine uma loja virtual.

Primeiro ela verifica:

```
Compra acima de R$ 300?
```

Se sim:

```
Frete grátis
```

Caso contrário:

```
Compra acima de R$ 200?
```

Se sim:

```
Frete de R$ 15,50
```

Caso contrário:

```
Compra acima de R$ 150?
```

Se sim:

```
Frete de R$ 25,50
```

Caso contrário:

```
Frete de R$ 37,50
```

---

> Analogia

Pense como uma escada de decisões:

```
Compra >= 300 ?
        ↓
      Sim → Frete Grátis

      Não
        ↓

Compra >= 200 ?
        ↓
      Sim → Frete 15,50

      Não
        ↓

Compra >= 150 ?
        ↓
      Sim → Frete 25,50

      Não
        ↓

Frete 37,50
```

---

# Reajuste Salarial por Faixa (Exercício Feito por Mim)

**Objetivo**

Aplicar diferentes reajustes salariais conforme a faixa salarial.

---

**Regras**

| Salário                      | Reajuste |
| ---------------------------- | -------- |
| Acima de R$ 3.000            | 5%       |
| Entre R$ 2.000 e R$ 2.999,99 | 10%      |
| Abaixo de R$ 2.000           | 15%      |

---

**Código Organizado**

```portugol
algoritmo "Reajuste Salarial"

var

salario, valorFinal, aumento1, aumento2, aumento3: real
nome: caractere

inicio

escreval("Digite o seu nome")
leia(nome)

escreval("Digite o seu salário")
leia(salario)

escreval("Funcionário: ", nome)

se (salario >= 3000) entao

   aumento1 <- 5/100

   valorFinal <- salario + (salario * aumento1)

   escreval("O seu salário teve um reajuste de 5%")
   escreval("Foi de R$ ", salario, " para R$ ", valorFinal)

senao

   se (salario >= 2000) entao

      aumento2 <- 10/100

      valorFinal <- salario + (salario * aumento2)

      escreval("O seu salário teve um reajuste de 10%")
      escreval("Foi de R$ ", salario, " para R$ ", valorFinal)

   senao

      aumento3 <- 15/100

      valorFinal <- salario + (salario * aumento3)

      escreval("O seu salário teve um reajuste de 15%")
      escreval("Foi de R$ ", salario, " para R$ ", valorFinal)

   fimse

fimse

fimalgoritmo
```

---

**Explicação da Lógica**

O algoritmo verifica primeiro o maior salário.

**Faixa 1**

```portugol
se (salario >= 3000)
```

Recebe:

```
5%
```

---

**Faixa 2**

```portugol
se (salario >= 2000)
```

Recebe:

```text
10%
```

---

**Faixa 3**

Todos os demais recebem:

```text
15%
```

---

- **Exemplo**

Salário:

```
R$ 2.500
```

O algoritmo verifica:

```
2500 >= 3000 ?
```

Falso.

Depois:

```
2500 >= 2000 ?
```

Verdadeiro.

Aplica:

```
10%
```

Cálculo:

```
2500 × 0,10

250
```

Novo salário:

```
2500 + 250

2750
```

Resultado:

```
R$ 2.750
```

---

**Conceito Fundamental**

As estruturas condicionais encadeadas permitem criar programas capazes de analisar diversas situações antes de tomar uma decisão.

O fluxo normalmente funciona assim:

```
Condição 1
↓
Condição 2
↓
Condição 3
↓
Resultado Final
```

Quanto mais condições existem, mais inteligente e próximo de um sistema real o algoritmo se torna.

Praticamente qualquer sistema empresarial utiliza esse conceito diariamente.

---

# Em Resumo

Nesta aula aprendi a utilizar estruturas condicionais encadeadas para resolver problemas com múltiplas possibilidades. Criei um sistema de aprovação escolar com recuperação, um cálculo de frete baseado em faixas de valor da compra e um sistema de reajuste salarial baseado em faixas salariais. Também compreendi que o computador analisa as condições de cima para baixo e executa apenas o bloco correspondente à primeira condição verdadeira encontrada.

**Resumo Relâmpago**

1. Estruturas condicionais encadeadas permitem várias decisões no mesmo algoritmo.
2. O computador verifica as condições de cima para baixo.
3. Apenas o bloco da primeira condição verdadeira é executado.
4. A média escolar pode gerar aprovação, recuperação ou reprovação.
5. A média é calculada somando as notas e dividindo por 4.
6. O sistema de frete utiliza faixas de valor da compra.
7. Compras acima de R$ 300 recebem frete grátis.
8. Reajustes salariais podem variar conforme a faixa salarial.
9. Percentuais são convertidos para decimal dividindo por 100.
10. Condicionais são fundamentais para criar programas inteligentes e próximos da realidade.

---

# Operadores Lógicos (`E` e `OU`)

**Ideia Principal**

Utilizar **operadores lógicos**, que permitem combinar duas ou mais condições dentro de uma estrutura `SE`.

Até agora eu verificava apenas uma condição:

```
SE média >= 6
```

Agora posso verificar várias condições ao mesmo tempo.

Exemplo:

```
SE média >= 6 E faltas <= 4
```

ou

```
SE possui crachá OU é visitante autorizado
```

Esses operadores tornam os algoritmos muito mais inteligentes e próximos de situações reais.

---

**O que são Operadores Lógicos**

Os operadores lógicos servem para **combinar condições**.

Os principais são:

| Operador | Significado                              | Resultado                                     |
| -------- | ---------------------------------------- | --------------------------------------------- |
| `E`      | Todas as condições devem ser verdadeiras | Verdadeiro somente se todas forem verdadeiras |
| `OU`     | Basta uma condição ser verdadeira        | Verdadeiro se pelo menos uma for verdadeira   |

Esses operadores são utilizados em praticamente todas as linguagens de programação.

---

# Entendendo o Operador `E`

**Como funciona?**

O operador `E` exige que **todas** as condições sejam verdadeiras.

Se apenas uma delas for falsa, toda a expressão será falsa.

> Analogia

Imagine entrar em um avião.

Você só pode embarcar se:

* possuir passagem **E**
* apresentar um documento.

Se faltar qualquer um dos dois, o embarque será negado.

```
Passagem 
Documento 
→ Embarca

Passagem 
Documento 
→ Não embarca
```

---

## Exemplo — Verificação de Manifesto de Carga

**Objetivo**

Verificar se um caminhão pode ser liberado.

Regras:

* Deve possuir manifesto de carga.
* O peso deve ser de até 15.000 kg.

As duas condições precisam ser verdadeiras.

---

**Código**

```portugol
algoritmo "Liberacao de Carga"

var

documento: logico
peso: real

inicio

escreval("Possui manifesto de carga? (V/F):")
leia(documento)

escreval("Peso da carga (kg):")
leia(peso)

se (documento = verdadeiro) e (peso <= 15000) entao

   escreval("STATUS: LIBERADO")

senao

   escreval("STATUS: RETIDO")

fimse

fimalgoritmo
```

---

**Explicação Linha por Linha**

- **Variável lógica**

```portugol
documento: logico
```

O tipo `logico` armazena apenas dois valores:

```
Verdadeiro
Falso
```

É muito utilizado para perguntas que só possuem duas respostas possíveis.

- **Exemplos:**

* Sim ou Não
* Ligado ou Desligado
* Verdadeiro ou Falso

---

- **Primeira condição**

```portugol
documento = verdadeiro
```

Verifica se o caminhão possui o manifesto de carga.

---

- **Segunda condição**

```portugol
peso <= 15000
```

Verifica se o peso não ultrapassa o limite permitido.

---

- **Operador `E`**

```portugol
(documento = verdadeiro) e (peso <= 15000)
```

Significa:

```
O caminhão somente será liberado
SE possuir documento
E
o peso for menor ou igual a 15.000 kg.
```

---

- **Exemplos**

**Caso 1**

```
Documento = Verdadeiro
Peso = 12.000
```

Resultado:

```
STATUS: LIBERADO
```

---

**Caso 2**

```
Documento = Falso
Peso = 12.000
```

Resultado:

```
STATUS: RETIDO
```

---

- **Caso 3**

```
Documento = Verdadeiro
Peso = 18.000
```

Resultado:

```
STATUS: RETIDO
```

---

# Entendendo o Operador `OU`

**Como funciona?**

O operador `OU` é mais flexível.

Basta uma condição ser verdadeira para que toda a expressão seja verdadeira.

> Analogia

Imagine uma portaria.

Você pode entrar se:

* tiver crachá **OU**
* for um visitante autorizado.

Não é necessário possuir os dois.

---

## Exemplo — Controle de Acesso

**Objetivo**

Permitir a entrada de funcionários ou visitantes autorizados.

---

**Código**

```portugol
algoritmo "Controle de Acesso"

var

cracha, visitante: logico

inicio

escreval("Tem crachá? (V/F):")
leia(cracha)

escreval("É visitante autorizado? (V/F):")
leia(visitante)

se (cracha = verdadeiro) ou (visitante = verdadeiro) entao

   escreval("ACESSO PERMITIDO")

senao

   escreval("ACESSO NEGADO")

fimse

fimalgoritmo
```

---

**Como funciona?**

O algoritmo pergunta:

```
Possui crachá?
```

Se sim:

```
Acesso permitido.
```

Caso contrário, pergunta:

```
É visitante autorizado?
```

Se for:

```
Acesso permitido.
```

Somente quando as duas respostas forem falsas o acesso será negado.

---

- **Exemplos**

- Funcionário

```
Crachá = Verdadeiro
Visitante = Falso
```

Resultado:

```
ACESSO PERMITIDO0po
```

---

**Visitante**

```
Crachá = Falso
Visitante = Verdadeiro
```

Resultado:

```
ACESSO PERMITIDO
```

---

**Pessoa não autorizada**

```
Crachá = Falso
Visitante = Falso
```

Resultado:

```
ACESSO NEGADO
```

---

## Exemplo — Utilizando `E` e `OU` Juntos

**Objetivo**

Aprovar uma pessoa caso:

* tenha 30 anos ou mais **E** formação em TI;

**OU**

* seja cliente VIP.

---

- **$ Código**

```portugol
algoritmo "Selecao"

var

idade: inteiro
formacao: caractere
vip: logico

inicio

escreval("Digite a idade:")
leia(idade)

escreval("Digite a formação (TI/OUTRA):")
leia(formacao)

escreval("É cliente VIP? (V/F):")
leia(vip)

// Liberação se idade >= 30 e formação em TI ou cliente VIP

se ((idade >= 30) e (formacao = "TI")) ou (vip = verdadeiro) entao

   escreval("APROVADO")

senao

   escreval("NÃO APROVADO")

fimse

fimalgoritmo
```

---

- Entendendo a Condição

A condição é:

```portugol
((idade >= 30) e (formacao = "TI")) ou (vip = verdadeiro)
```

Ela pode ser dividida em duas partes:

**Primeira parte**

```
Idade maior ou igual a 30
E
Formação em TI
```

As duas precisam ser verdadeiras.

---

**Segunda parte**

```
É cliente VIP?
```

Se for VIP, já será aprovado, mesmo sem atender à primeira condição.

---

**Exemplos**

Caso 1

```
35 anos
Formação TI
VIP = Falso
```

Resultado:

```text
APROVADO
```

---

Caso 2

```text
22 anos
Formação OUTRA
VIP = Verdadeiro
```

Resultado:

```text
APROVADO
```

---

Caso 3

```text
22 anos
Formação OUTRA
VIP = Falso
```

Resultado:

```
NÃO APROVADO
```

---

# Aprovação por Média e Faltas (Exercício Feito por Mim)

**objetivo**

Verificar se um aluno foi aprovado considerando:

* média final;
* quantidade de faltas.

---

O aluno será aprovado quando:

* média maior ou igual a 5;
* média menor ou igual a 10;
* no máximo 4 faltas.

Todas essas condições precisam ser verdadeiras.

---

**Código**

```portugol
algoritmo "Aprovacao"

var

media: real
falta: inteiro

inicio

escreval("Digite a sua média final:")
leia(media)

escreval("Digite o número de faltas:")
leia(falta)

se (media >= 5) e (media <= 10) e (falta <= 4) entao

   escreval("Aluno APROVADO")

senao

   escreval("Aluno REPROVADO")

fimse

fimalgoritmo
```

---

**Explicação da Condição**

```portugol
(media >= 5)
```

Verifica se a média mínima foi atingida.

---

```portugol
(media <= 10)
```

Garante que a nota está dentro do limite máximo permitido.

Embora normalmente a média nunca ultrapasse 10, essa verificação torna o algoritmo mais consistente e evita aceitar valores inválidos.

---

```portugol
(falta <= 4)
```

Verifica se o aluno não ultrapassou o limite de faltas.

---

Como as três condições estão ligadas pelo operador `E`, todas precisam ser verdadeiras para que o aluno seja aprovado.

---

- **Exemplo**

Aluno:

```t
Média = 7,5
Faltas = 3
```

Verificações:

```textp
7,5 >= 5 

7,5 <= 10 

3 <= 4 
```

Resultado:

```
Aluno APROVADO
```

---

Outro exemplo:

```
Média = 8

Faltas = 7
```

Mesmo com média suficiente:

```text
Faltas > 4
```

Resultado:

```text
Aluno REPROVADO
```

Isso demonstra que basta uma das condições ligadas pelo operador `E` ser falsa para reprovar o aluno.

---

# Conceito Fundamental

Os operadores lógicos permitem criar regras mais completas e próximas das situações do mundo real.

* O operador **`E`** exige que **todas** as condições sejam verdadeiras.
* O operador **`OU`** exige que **pelo menos uma** condição seja verdadeira.

Eles são amplamente utilizados em sistemas como:

* Login de usuários.
* Controle de acesso.
* Aprovação de crédito.
* Matrícula escolar.
* Sistemas bancários.
* E-commerce.
* Jogos e aplicativos.

Sem operadores lógicos, seria impossível criar programas capazes de tomar decisões complexas.

---

# Em Resumo

Nesta aula aprendi a utilizar os operadores lógicos `E` e `OU` para combinar múltiplas condições em uma mesma estrutura `SE`. Desenvolvi algoritmos para liberação de cargas, controle de acesso, seleção de candidatos e aprovação de alunos, compreendendo como diferentes condições podem ser avaliadas simultaneamente. Também percebi que a combinação correta dos operadores lógicos é essencial para representar regras de negócio com precisão.

**Resumo Relâmpago**

1. Operadores lógicos combinam duas ou mais condições em um algoritmo.
2. O operador `E` exige que todas as condições sejam verdadeiras.
3. O operador `OU` exige que pelo menos uma condição seja verdadeira.
4. O tipo `logico` armazena apenas os valores Verdadeiro ou Falso.
5. Condições podem verificar números, textos e valores lógicos.
6. Parênteses ajudam a organizar e priorizar avaliações complexas.
7. A combinação de `E` e `OU` permite criar regras mais sofisticadas.
8. Operadores lógicos são usados em sistemas de acesso, vendas e cadastros.
9. Uma condição falsa ligada por `E` torna toda a expressão falsa.
10. O uso correto de operadores lógicos é fundamental para desenvolver algoritmos robustos e inteligentes.

---

# Estrutura de Controle `ESCOLHA...CASO` (Switch Case)

**Ideia Principal**

Uma nova estrutura de decisão chamada **`ESCOLHA...CASO`** (equivalente ao `switch case` em diversas linguagens de programação).

Até agora, todas as decisões eram feitas utilizando vários comandos `SE`, `SENÃO` e `SENÃO SE`. Porém, quando existem muitas opções possíveis para um mesmo valor, escrever vários `SE` deixa o código mais longo e difícil de ler.

Para esses casos existe o comando **`ESCOLHA...CASO`**, que torna o algoritmo mais organizado e fácil de entender.

---

**O que é o `ESCOLHA...CASO`?**

A estrutura `ESCOLHA...CASO` é utilizada quando uma variável pode assumir **vários valores diferentes**, e cada valor executa uma ação específica.

Sua estrutura geral é:

```portugol
escolha variavel

   caso valor1
      comandos

   caso valor2
      comandos

   caso valor3
      comandos

   outrocaso
      comandos

fimescolha
```

---

**Quando utilizar?**

O `ESCOLHA...CASO` é indicado quando há diversas possibilidades para **uma mesma variável**.

Exemplos:

* Dias da semana.
* Meses do ano.
* Menu de opções.
* Calculadoras.
* Sistemas bancários.
* Caixas eletrônicos.
* Jogos.
* Sistemas de cadastro.

Em vez de fazer várias comparações com `SE`, basta verificar o valor da variável uma única vez.

---

> Analogia

Imagine um elevador.

Você aperta um botão.

Dependendo do número escolhido, ele leva para um andar diferente.

```
Botão 1 → Térreo

Botão 2 → Primeiro andar

Botão 3 → Segundo andar

Botão 4 → Terceiro andar
```

É exatamente esse comportamento que o comando `ESCOLHA` possui.

---

## Exemplo — Descobrir o Dia da Semana

**Objetivo**

Mostrar o dia da semana correspondente ao número digitado.

---

**Código**

```portugol
algoritmo "Escolha-Caso"

var

diaDaSemana: inteiro

inicio

escreval("Digite um número entre 1 e 7 para saber o dia da semana")
leia(diaDaSemana)

escolha diaDaSemana

   caso 1
      escreval("Domingo")

   caso 2
      escreval("Segunda-feira")

   caso 3
      escreval("Terça-feira")

   caso 4
      escreval("Quarta-feira")

   caso 5
      escreval("Quinta-feira")

   caso 6
      escreval("Sexta-feira")

   caso 7
      escreval("Sábado")

   outrocaso

      escreval("Você digitou um valor inválido")

fimescolha

fimalgoritmo
```

---

**Explicação Linha por Linha**

**Leitura da variável**

```portugol
leia(diaDaSemana)
```

Recebe um número digitado pelo usuário.

Exemplo:

```
4
```

---

**Estrutura `ESCOLHA`**

```portugol
escolha diaDaSemana
```

O computador analisa o valor armazenado na variável.

No exemplo:

```
diaDaSemana = 4
```

Então ele procura:

```
caso 4
```

Resultado:

```
Quarta-feira
```

---

- `outrocaso`

```portugol
outrocaso
```

É executado quando nenhum dos casos corresponde ao valor informado.

- **Exemplo:**

```
Usuário digitou:

15
```

Resultado:

```
Você digitou um valor inválido.
```

---

# Calculadora Utilizando `ESCOLHA`

**Objetivo**

Criar uma calculadora simples.

O usuário escolhe qual operação deseja realizar.

---

**Código**

```portugol
algoritmo "Calculadora"

var

calculo: inteiro
valor1, valor2, result: real

inicio

escreval("Digite o primeiro valor:")
leia(valor1)

escreval("Digite o segundo valor:")
leia(valor2)

escreval("Escolha a operação matemática")
escreval("1 - Adição")
escreval("2 - Subtração")
escreval("3 - Multiplicação")
escreval("4 - Divisão")

leia(calculo)

escolha calculo

   caso 1
      result <- valor1 + valor2
      escreval("O resultado é ", result)

   caso 2
      result <- valor1 - valor2
      escreval("O resultado é ", result)

   caso 3
      result <- valor1 * valor2
      escreval("O resultado é ", result)

   caso 4
      result <- valor1 / valor2
      escreval("O resultado é ", result)

   outrocaso
      escreval("Você digitou um valor inválido.")

fimescolha

fimalgoritmo
```

---

**Como o algoritmo funciona**

Primeiro o usuário informa dois números.

Depois escolhe a operação.

- **Exemplo:**

```
Valor 1 = 20

Valor 2 = 10

Operação = 3
```

O computador encontra:

```
caso 3
```

Executa:

```
20 × 10
```

Resultado:

```
200
```

---

- **Observação**

Perceba que **somente um dos casos será executado**.

Os demais são ignorados.

Isso torna o algoritmo muito eficiente.

---

# Sistema de Doação

**Objetivo**

Criar um menu de doações.

---

**Código**

```portugol
algoritmo "Doacao"

var

valor: real
doacao: inteiro

inicio

escreval("Doação para uma pessoa bem humilde (Eu)")
escreval("")
escreval("Digite o número de acordo com a sua escolha")
escreval("")
escreval("1 - Doar R$ 10,00")
escreval("2 - Doar R$ 25,00")
escreval("3 - Doar R$ 50,00")
escreval("4 - Doar outro valor")
escreval("5 - Cancelar a doação")

leia(doacao)

escolha doacao

   caso 1
      escreval("Você doou R$ 10,00")

   caso 2
      escreval("Você doou R$ 25,00")

   caso 3
      escreval("Você doou R$ 50,00")

   caso 4
      escreval("Digite o valor desejado")
      leia(valor)
      escreval("Você doou R$ ", valor)

   caso 5
      escreval("Você doou o total de R$ 0,00")

   outrocaso
      escreval("Valor inválido")

fimescolha

fimalgoritmo
```

---

- **Explicação**

Esse algoritmo simula um menu.

Cada número representa uma opção.

```
1 → Doação de R$ 10,00

2 → Doação de R$ 25,00

3 → Doação de R$ 50,00

4 → Valor personalizado

5 → Cancelar
```

É exatamente a mesma lógica utilizada em caixas eletrônicos, aplicativos e menus de sistemas.

---

# Cálculo de Frete por Região

**Objetivo**

Calcular o valor final de uma compra de acordo com a região de entrega.

---

**Regras**

| Região       |    Frete |
| ------------ | -------: |
| Sudeste      |   Grátis |
| Sul          | R$ 10,00 |
| Centro-Oeste | R$ 25,00 |
| Norte        | R$ 50,00 |
| Nordeste     | R$ 40,00 |

---

**Código**

```portugol
algoritmo "Frete por Regiao"

var

valorF, valorC: real
frete: inteiro

inicio

escreval("Digite o valor da compra")
leia(valorC)

escreval("Digite o número da região")
escreval("1 - Sudeste")
escreval("2 - Sul")
escreval("3 - Centro-Oeste")
escreval("4 - Norte")
escreval("5 - Nordeste")

leia(frete)

escolha frete

   caso 1

      escreval("O valor da sua compra é de R$ ", valorC)
      escreval("O seu frete é grátis")

   caso 2

      valorF <- valorC + 10

      escreval("O valor da sua compra é de R$ ", valorC)
      escreval("O valor do frete é de R$ 10,00")
      escreval("O valor final a ser pago é de R$ ", valorF)

   caso 3

      valorF <- valorC + 25

      escreval("O valor da sua compra é de R$ ", valorC)
      escreval("O valor do frete é de R$ 25,00")
      escreval("O valor final a ser pago é de R$ ", valorF)

   caso 4

      valorF <- valorC + 50

      escreval("O valor da sua compra é de R$ ", valorC)
      escreval("O valor do frete é de R$ 50,00")
      escreval("O valor final a ser pago é de R$ ", valorF)

   caso 5

      valorF <- valorC + 40

      escreval("O valor da sua compra é de R$ ", valorC)
      escreval("O valor do frete é de R$ 40,00")
      escreval("O valor final a ser pago é de R$ ", valorF)

   outrocaso

      escreval("Número inválido")

fimescolha

fimalgoritmo
```

---

**Como o algoritmo funciona**

Primeiro o usuário informa o valor da compra.

Depois escolhe a região.

Dependendo da região, o programa adiciona um valor diferente ao frete.

- **Exemplo:**

```
Compra = R$ 200,00

Região = Norte
```

O algoritmo encontra:

```
caso 4
```

Executa:

```
200 + 50
```

Resultado:

```
Valor final = R$ 250,00
```

---

# Utilizar `ESCOLHA`?

Se esse algoritmo fosse desenvolvido utilizando apenas `SE`, seria necessário comparar a mesma variável diversas vezes.

Com `ESCOLHA`, o código fica:

* Mais organizado.
* Mais fácil de ler.
* Mais simples de manter.
* Mais intuitivo.

Por isso, quando existem muitas opções fixas, `ESCOLHA...CASO` costuma ser a melhor escolha.

---

# Conceito Fundamental

A estrutura `ESCOLHA...CASO` é utilizada quando uma única variável pode assumir vários valores possíveis, e cada valor corresponde a uma ação diferente.

Ela substitui longas sequências de `SE...SENÃO`, deixando o algoritmo mais limpo e organizado. Esse recurso é amplamente utilizado em menus de sistemas, calculadoras, caixas eletrônicos, aplicativos, jogos e diversos programas que precisam oferecer várias opções ao usuário.

---

# Em Resumo

Nesta aula aprendi a utilizar a estrutura `ESCOLHA...CASO` (`switch case`) para criar algoritmos com múltiplas opções de forma organizada. Desenvolvi exemplos para identificar o dia da semana, construir uma calculadora, criar um menu de doações e calcular o frete conforme a região de entrega. Também compreendi que essa estrutura é ideal quando uma única variável determina qual bloco de código será executado.

**Resumo Relâmpago**

1. `ESCOLHA...CASO` é usado quando uma variável possui várias opções possíveis.
2. É equivalente ao `switch case` de outras linguagens de programação.
3. Apenas um `caso` é executado por vez.
4. O `outrocaso` trata valores que não correspondem a nenhuma opção válida.
5. Essa estrutura deixa o código mais organizado que vários `SE`.
6. É muito utilizada em menus e sistemas com opções fixas.
7. Pode ser aplicada em calculadoras, cadastros e controles de acesso.
8. Cada `caso` representa uma ação específica para um determinado valor.
9. O algoritmo compara a variável apenas uma vez, tornando a lógica mais clara.
10. `ESCOLHA...CASO` é uma das principais estruturas de controle da programação.

---

# Estruturas de Controle de Repetição (Laços de Repetição)

**Ideia Principal**

**Estruturas de repetição**, também chamadas de **laços de repetição** ou **loops**.

Essas estruturas permitem que um mesmo bloco de código seja executado várias vezes, sem que seja necessário escrever as mesmas instruções repetidamente.

Imagine que seja necessário imprimir uma mensagem **100 vezes**.

Sem uma estrutura de repetição, seria preciso escrever:

```
escreval("Olá")
escreval("Olá")
escreval("Olá")
...
100 vezes
```

Isso seria trabalhoso e pouco eficiente.

Com um laço de repetição basta escrever:

```
Repita 100 vezes
    escreval("Olá")
```

O computador faz o restante automaticamente.

---

**O que são Estruturas de Repetição?**

São estruturas utilizadas quando uma determinada tarefa precisa ser executada diversas vezes.

O programa continuará repetindo as instruções **até que uma condição de parada seja satisfeita**.

Essas estruturas são muito utilizadas em situações como:

* Cadastro de vários clientes.
* Leitura de notas de alunos.
* Impressão de listas.
* Tabuadas.
* Jogos.
* Sistemas bancários.
* Inteligência Artificial.
* Processamento de grandes quantidades de dados.

Sem os laços de repetição, praticamente qualquer programa moderno seria muito mais complexo.

---

## Variável Contador

Durante uma repetição, normalmente é necessário saber **quantas vezes o laço já foi executado**.

Para isso utiliza-se uma **variável contador**.

Os nomes mais utilizados são:

```
i

ou

j
```

Esses nomes são uma convenção entre programadores.

Nada impede utilizar outro nome, mas `i` e `j` são os mais comuns por serem curtos e amplamente reconhecidos.

- **Exemplo:**

```portugol
i <- 1
```

A cada repetição:

```portugol
i <- i + 1
```

Assim o contador vai aumentando:

```
1

2

3

4

5
```

---

# Principais Estruturas de Repetição

No VisualG existem três estruturas principais:

**`PARA...FAÇA` (`for`)**

Utilizada quando já sabemos quantas vezes a repetição ocorrerá.

---

**`ENQUANTO...FAÇA` (`while`)**

Utilizada quando a repetição depende de uma condição.

Primeiro verifica a condição.

Depois executa o código.

---

**`REPITA...ATÉ` (`do...while`)**

Executa o código primeiro.

Depois verifica a condição de parada.

Isso garante que o bloco será executado pelo menos uma vez.

---

## Estrutura `PARA...FAÇA` (`for`)

**Quando utilizar?**

Quando já sabemos exatamente quantas vezes uma ação será repetida.

Exemplos:

* Mostrar os números de 1 até 100.
* Ler as notas de 30 alunos.
* Imprimir uma mensagem 10 vezes.

---

**Código**

```portugol
algoritmo "Para"

var

x, z, i: inteiro

inicio

escreval("Algoritmo para repetir uma ação 5 vezes")
escreval("Para cada ação, digite um número inteiro")
escreval("")
escreval("Digite um valor inteiro")

para i de 1 ate 5 faca

   leia(x)

   z <- x * 3

   escreval("O valor digitado ", x,
             " multiplicado por 3 é: ", z)

fimpara

fimalgoritmo
```

---

**Explicação Linha por Linha**

**O contador**

```portugol
para i de 1 ate 5 faca
```

Significa:

```
Comece com i = 1

Execute o código

Depois aumente automaticamente para:

2

3

4

5

Quando passar de 5, o laço termina.
```

Não é necessário escrever:

```portugol
i <- i + 1
```

O próprio comando `PARA` faz isso automaticamente.

---

**Leitura**

```portugol
leia(x)
```

A cada repetição o usuário informa um novo número.

---

**Processamento**

```portugol
z <- x * 3
```

Multiplica o número informado por 3.

---

**Saída**

```portugol
escreval(...)
```

Mostra o resultado da multiplicação.

---

- **Exemplo**

Entradas:

```
2

5

8

10

12
```

Saídas:

```
6

15

24

30

36
```

---

## Estrutura `ENQUANTO...FAÇA` (`while`)

**Como funciona?**

O `ENQUANTO` verifica a condição **antes** de executar o bloco.

Se a condição for falsa logo no início, o laço não será executado nenhuma vez.

---

**Código**

```portugol
algoritmo "Enquanto"

var

x, z, i: inteiro

inicio

escreval("Algoritmo para repetir uma ação 5 vezes")
escreval("Para cada ação, digite um número inteiro")
escreval("")
escreval("Digite um valor inteiro")

leia(x)

i <- 1

enquanto (i <= 5) faca

   z <- x * 3

   escreval(z)

   i <- i + 1

fimenquanto

fimalgoritmo
```

---

**O que acontece?**

O número é digitado apenas uma vez.

- **Exemplo:**

```
x = 8
```

Depois o algoritmo faz:

```
8 × 3 = 24
```

Cinco vezes.

Resultado:

```
24

24

24

24

24
```

---

**O contador**

Aqui o contador precisa ser atualizado manualmente.

```portugol
i <- i + 1
```

Se essa linha fosse esquecida, a condição:

```
i <= 5
```

Nunca deixaria de ser verdadeira.

O programa entraria em um **laço infinito**, executando o mesmo bloco sem parar.

---

## Outro Exemplo com `ENQUANTO`

Agora a leitura do número foi colocada **dentro do laço**.

**Código**

```portugol
algoritmo "Enquanto"

var

x, z, i: inteiro

inicio

i <- 1

enquanto (i <= 5) faca

   leia(x)

   z <- x * 3

   escreval(z)

   i <- i + 1

fimenquanto

fimalgoritmo
```

---

### Diferença para o exemplo anterior

No primeiro exemplo:

```
O número é digitado apenas uma vez.
```

No segundo:

```
O usuário informa um número diferente a cada repetição.
```

- **Exemplo:**

```
2

4

6

8

10
```

Resultados:

```
6

12

18

24

30
```

Essa pequena mudança altera completamente o comportamento do algoritmo.

---

## Estrutura `REPITA...ATÉ` (`do...while`)

**Como funciona?**

Diferentemente do `ENQUANTO`, o `REPITA` executa o bloco primeiro.

Somente depois verifica a condição de parada.

Por isso ele sempre executa pelo menos uma vez.

---

**Código**

```portugol
algoritmo "Repita"

var

x, z, i: inteiro

inicio

i <- 1

repita

   leia(x)

   z <- x * 3

   escreval(z)

   i <- i + 1

ate (i > 5)

fimalgoritmo
```

---

- **Explicação**

O algoritmo executa:

```
1ª repetição

↓

Verifica

↓

2ª repetição

↓

Verifica

↓

...

↓

Quando i for maior que 5

↓

Encerra
```

A condição no `REPITA` representa **o momento de parar**, e não de continuar.

---

## Comparando `ENQUANTO` e `REPITA`

| ENQUANTO (`while`)                                    | REPITA (`do...while`)                                     |
| ----------------------------------------------------- | --------------------------------------------------------- |
| Verifica a condição antes de executar                 | Executa primeiro e verifica depois                        |
| Pode não executar nenhuma vez                         | Executa pelo menos uma vez                                |
| Muito usado quando a condição deve ser validada antes | Muito usado quando é necessário executar ao menos uma vez |

---

# Tabuada Utilizando `REPITA`

**Objetivo**

Mostrar a tabuada de um número de 1 até 10.

---

**Código**

```portugol
algoritmo "Tabuada"

var

numero, contagem: inteiro

inicio

contagem <- 1

escreva("Mostra a tabuada do número: ")
leia(numero)

repita

   escreval(numero, " x ", contagem,
            " = ", numero * contagem)

   contagem <- contagem + 1

ate (contagem > 10)

fimalgoritmo
```

---

**Explicação Linha por Linha**

**Contador**

```portugol
contagem <- 1
```

A tabuada sempre começa no número 1.

---

`escreva`

```portugol
escreva(...)
```

Diferente de:

```portugol
escreval(...)
```

O comando `escreva` **não pula para a próxima linha**, permitindo que o usuário digite o valor na mesma linha da mensagem.

- **Exemplo:**

```
Mostra a tabuada do número: 7
```

Já `escreval` faria:

```
Mostra a tabuada do número:

7
```

---

**Impressão**

```portugol
numero * contagem
```

Se o usuário informar:

```
7
```

O algoritmo gera:

```
7 x 1 = 7

7 x 2 = 14

7 x 3 = 21

...

7 x 10 = 70
```

---

**Conceito Fundamental**

As estruturas de repetição permitem que um bloco de código seja executado várias vezes de forma automática, eliminando a necessidade de escrever instruções repetidas. Cada tipo de laço possui uma finalidade específica:

* **`PARA` (`for`)**: ideal quando a quantidade de repetições é conhecida.
* **`ENQUANTO` (`while`)**: ideal quando a repetição depende de uma condição avaliada antes da execução.
* **`REPITA...ATÉ` (`do...while`)**: ideal quando o bloco precisa ser executado pelo menos uma vez.

Escolher a estrutura correta torna o algoritmo mais eficiente, organizado e fácil de manter.

---

# Em Resumo

Nesta aula aprendi as três principais estruturas de repetição do VisualG: `PARA`, `ENQUANTO` e `REPITA...ATÉ`. Também compreendi a importância da variável contador (`i` ou `j`) para controlar quantas vezes um laço será executado. Desenvolvi exemplos de multiplicação repetitiva e uma tabuada, entendendo as diferenças entre cada estrutura e quando utilizar cada uma delas.

**Resumo Relâmpago**

1. Estruturas de repetição executam um mesmo bloco de código várias vezes.
2. A variável contador controla quantas vezes o laço será executado.
3. `PARA` (`for`) é usado quando o número de repetições é conhecido.
4. `ENQUANTO` (`while`) verifica a condição antes de executar o bloco.
5. `REPITA...ATÉ` (`do...while`) executa o bloco antes de verificar a condição.
6. O contador deve ser atualizado manualmente no `ENQUANTO` e no `REPITA`.
7. Esquecer de atualizar o contador pode causar um laço infinito.
8. `escreva` não quebra linha; `escreval` quebra a linha após a mensagem.
9. A tabuada é um exemplo clássico de uso de estruturas de repetição.
10. Os laços de repetição são fundamentais para automatizar tarefas repetitivas em qualquer linguagem de programação.

---

# Estruturas de Dados: Vetores e Matrizes

**Ideia Principal**

**Estruturas de Dados**, mais especificamente **Vetores** e uma introdução às **Matrizes**.

Até agora, sempre que era necessário armazenar vários valores, eu criava várias variáveis diferentes.

- **Exemplo:**

```
media1
media2
media3
media4
media5
...
```

Esse método funciona, mas rapidamente deixa o algoritmo grande e difícil de manter.

Para resolver esse problema existem os **vetores**, que permitem armazenar vários valores do mesmo tipo utilizando apenas um único nome de variável.

---

**O que são Estruturas de Dados?**

Estruturas de dados são formas organizadas de armazenar informações na memória do computador.

Elas facilitam:

* organizar dados;
* acessar informações rapidamente;
* reduzir a quantidade de variáveis;
* tornar os algoritmos mais simples e organizados.

Existem diversos tipos de estruturas de dados, sendo as primeiras estudadas:

* Vetores (uma dimensão);
* Matrizes (duas dimensões).

---

# Vetor

Um **vetor** é uma variável capaz de armazenar **vários valores do mesmo tipo**.

Ao invés de criar várias variáveis diferentes:

```
nota1
nota2
nota3
nota4
```

podemos criar apenas:

```
nota[]
```

Cada posição desse vetor armazenará um valor diferente.

---

> Analogia

Imagine um armário com várias gavetas.

O armário inteiro possui apenas um nome:

```
ARMÁRIO
```

Mas cada gaveta possui um número.

```
ARMÁRIO[0]

ARMÁRIO[1]

ARMÁRIO[2]

ARMÁRIO[3]
```

Cada gaveta guarda uma informação diferente.

É exatamente assim que um vetor funciona.

---

**Índices do Vetor**

Uma característica muito importante do VisualG é que o índice do vetor **começa em 0**.

- **Exemplo:**

```
vetor[0]

vetor[1]

vetor[2]

vetor[3]
```

Embora existam quatro posições, elas são numeradas de **0 até 3**.

Isso acontece porque o índice representa o deslocamento da primeira posição da memória.

Essa característica também está presente em linguagens como:

* C
* C++
* Java
* JavaScript
* Python
* C#

Por isso é importante se acostumar desde o início.

---

## Declarando um Vetor

- **Exemplo:**

```portugol
vet: vetor[0..2] de inteiro
```

Vamos entender essa declaração.

```
vet
```

É o nome do vetor.

---

```
vetor
```

Indica que essa variável será um vetor.

---

```
[0..2]
```

Define os índices.

Nesse caso teremos:

```
vet[0]

vet[1]

vet[2]
```

Ou seja, três posições.

---

```
de inteiro
```

Todos os elementos armazenados serão do tipo inteiro.

---

# Exemplo — Vetor Simples

**Objetivo**

Ler três números e mostrá-los na tela.

---

**Código**

```portugol
algoritmo "Vetor"

var

vet: vetor[0..2] de inteiro

inicio

escreva("Digite um número: ")
leia(vet[0])

escreva("Digite um número: ")
leia(vet[1])

escreva("Digite um número: ")
leia(vet[2])

escreval("")
escreval("Os números digitados foram: ",
          vet[0], " ",
          vet[1], " ",
          vet[2])

fimalgoritmo
```

---

**Explicação Linha por Linha**

Primeira leitura:

```portugol
leia(vet[0])
```

O primeiro número será armazenado na posição 0.

---

Depois:

```portugol
leia(vet[1])
```

Vai para a segunda posição.

---

Depois:

```portugol
leia(vet[2])
```

Vai para a terceira posição.

---

Na impressão:

```portugol
vet[0]

vet[1]

vet[2]
```

Cada posição do vetor é exibida.

---

**Problema desse algoritmo**

Embora utilize vetor, ainda estamos acessando cada posição manualmente.

Quando o vetor possuir:

```
100 posições
```

isso se torna inviável.

Por isso utilizamos estruturas de repetição.

---

# Vetor Utilizando `PARA`

**Objetivo**

Cadastrar cinco colaboradores.

---

**Código**

```portugol
algoritmo "Colaboradores"

var

nome: vetor[0..4] de caractere
i: inteiro

inicio

para i de 0 ate 4 faca

   escreva("Digite o nome do colaborador: ")
   leia(nome[i])

fimpara

escreval("")

para i de 0 ate 4 faca

   escreval("O nome dos nossos novos colaboradores é: ", nome[i])

fimpara

fimalgoritmo
```

---

**Como funciona?**

Na primeira repetição:

```
i = 0
```

O programa lê:

```
nome[0]
```

Depois:

```
i = 1
```

Lê:

```
nome[1]
```

E assim sucessivamente até:

```
nome[4]
```

O mesmo acontece na impressão.

Isso elimina a necessidade de escrever:

```
nome1

nome2

nome3

nome4

nome5
```

---

# Exemplo Sem Vetor

Imagine calcular a média de oito alunos.

Seria necessário criar:

```text
media1

media2

media3

media4

media5

media6

media7

media8
```

Depois ler uma por uma.

Depois somar uma por uma.

O algoritmo fica muito grande e difícil de manter.

---

# Média da Turma Utilizando Vetor

**Objetivo**

Calcular a média de oito alunos utilizando apenas um vetor.

---

**Código**

```portugol
algoritmo "Media da Turma"

var

md: vetor[0..7] de real
soma, media: real
i: inteiro

inicio

escreval("Digite a média da turma:")
escreval("")

soma <- 0

para i de 0 ate 7 faca

   leia(md[i])

   soma <- soma + md[i]

fimpara

media <- soma / 8

escreval("")
escreval("A média da turma é de: ", media)

fimalgoritmo
```

---

- **Explicação**

**Inicialização**

```portugol
soma <- 0
```

A variável `soma` começa com zero para acumular todas as notas.

---

**Leitura**

```portugol
leia(md[i])
```

Cada nota é armazenada em uma posição diferente do vetor.

---

**Acumulador**

```portugol
soma <- soma + md[i]
```

Essa linha adiciona a nota atual ao total acumulado.

- **Exemplo:**

```
Primeira nota = 8

soma = 0 + 8 = 8

Segunda nota = 7

soma = 8 + 7 = 15

Terceira nota = 9

soma = 15 + 9 = 24
```

Esse tipo de variável é chamado de **acumulador**, pois vai acumulando os valores ao longo do laço.

---

**Média**

Depois que todas as notas forem somadas:

```portugol
media <- soma / 8
```

Obtém-se a média da turma.

---

# Somar Cinco Números - Feito por mim

**Objetivo**

Ler cinco números, exibi-los e mostrar a soma.

---

**Código**

```portugol
algoritmo "Soma"

var

numero: vetor[0..4] de real
i: inteiro
soma: real

inicio

soma <- 0

para i de 0 ate 4 faca

   escreva("Digite o número ", i, ": ")
   leia(numero[i])

   soma <- soma + numero[i]

fimpara

escreval("")
escreval("Números digitados:")

para i de 0 ate 4 faca

   escreval(numero[i])

fimpara

escreval("")
escreval("Soma dos números = ", soma)

fimalgoritmo
```

---

- **Explicação**

O primeiro `PARA` serve para:

* ler os números;
* armazená-los;
* somá-los.

O segundo `PARA` apenas percorre novamente o vetor para exibir os valores digitados.

É comum utilizar vários laços sobre o mesmo vetor, cada um com um objetivo diferente.

---

# Cadastro de Países - Feito por mim

**Objetivo**

Cadastrar cinco países e depois exibir todos os nomes.

---

**Código**

```portugol
algoritmo "Paises"

var

nomePais: vetor[0..4] de caractere
i: inteiro

inicio

para i de 0 ate 4 faca

   escreval("Digite o nome de um país:")
   leia(nomePais[i])

fimpara

escreval("")

para i de 0 ate 4 faca

   escreval("O nome dos países é: ", nomePais[i])

fimpara

fimalgoritmo
```

---

**Como funciona?**

Primeiro laço:

```
Ler os cinco países.
```

Segundo laço:

```
Mostrar todos os países armazenados.
```

Os dados permanecem armazenados no vetor até o fim da execução do algoritmo.

---

# Matrizes

Além dos vetores, existe outra estrutura muito utilizada: a **matriz**.

Enquanto um vetor possui apenas **uma dimensão**, a matriz possui **duas dimensões**: linhas e colunas.

Visualmente:

```
      Colunas

       0     1     2

0    [ ]   [ ]   [ ]

1    [ ]   [ ]   [ ]

2    [ ]   [ ]   [ ]

↑
Linhas
```

Uma matriz pode ser imaginada como uma planilha do Excel, onde cada célula é identificada por uma linha e uma coluna.

- **Exemplo:**

```
matriz[2][1]
```

Significa:

* linha 2;
* coluna 1.

As matrizes são muito utilizadas para representar tabelas, calendários, mapas, jogos, imagens e planilhas.

Nesta aula, o foco principal foi compreender o funcionamento dos vetores, que servem como base para entender matrizes posteriormente.

---

**Conceito Fundamental**

Vetores são estruturas de dados que permitem armazenar diversos valores do mesmo tipo utilizando uma única variável indexada. Eles tornam os algoritmos menores, mais organizados e mais fáceis de manter. Quando combinados com estruturas de repetição, permitem processar grandes quantidades de dados com poucas linhas de código, sendo fundamentais em praticamente todas as linguagens de programação.

---

# Em Resumo

Nesta aula aprendi o conceito de vetores, entendendo que eles permitem armazenar vários valores utilizando uma única variável indexada. Também aprendi que, no VisualG, a indexação começa em zero e que os vetores normalmente são percorridos utilizando estruturas de repetição, como o `PARA`. Desenvolvi algoritmos para armazenar números, nomes, notas e países, percebendo como essa estrutura reduz a quantidade de código e facilita a manipulação de grandes conjuntos de dados. Além disso, tive uma introdução ao conceito de matrizes, que expandem a ideia dos vetores para duas dimensões.

**Resumo Relâmpago**

1. Estruturas de dados organizam informações na memória do computador.
2. Um vetor armazena vários valores do mesmo tipo em uma única variável.
3. No VisualG, a indexação do vetor normalmente começa em `0`.
4. Cada posição do vetor é acessada pelo índice, como `vet[0]` e `vet[1]`.
5. Vetores reduzem a quantidade de variáveis e deixam o código mais organizado.
6. O comando `PARA` é a forma mais comum de percorrer um vetor.
7. Um acumulador, como `soma <- soma + vetor[i]`, permite somar todos os elementos.
8. É possível armazenar números, textos e outros tipos de dados em vetores.
9. Matrizes são estruturas bidimensionais, organizadas em linhas e colunas.
10. Vetores e matrizes são fundamentais para desenvolver programas eficientes e escaláveis.

---

# Exercícios Práticos com Estruturas Condicionais, Vetores e Laços de Repetição

**Ideia Principal**

Foram desenvolvidos algoritmos que unem praticamente todos os conceitos estudados até agora:

* Entrada e saída de dados;
* Variáveis;
* Operadores aritméticos;
* Operadores relacionais;
* Estruturas condicionais (`SE...SENÃO`);
* Estruturas de repetição (`PARA`);
* Vetores.

O objetivo foi resolver problemas reais, mostrando que um algoritmo normalmente utiliza vários conceitos ao mesmo tempo.

---

# Resolver uma Equação do 2º Grau (Fórmula de Bhaskara)

**O que é uma Equação do 2º Grau?**

Uma equação do segundo grau possui a seguinte forma:

```
ax² + bx + c = 0
```

Onde:

* **a** → coeficiente do termo quadrático.
* **b** → coeficiente do termo linear.
* **c** → termo independente (constante).

Exemplo:

```
2x² + 5x - 3 = 0
```

---

**Importante**

Para ser realmente uma equação do segundo grau:

```
a ≠ 0
```

Se:

```
a = 0
```

a equação deixa de ser de segundo grau e passa a ser uma equação de primeiro grau.

Por isso o algoritmo faz essa validação antes de qualquer cálculo.

---

**O que é Delta (Δ)**

Antes de calcular as raízes, precisamos descobrir o valor de **Delta (Δ)**.

A fórmula é:

```
Δ = b² - 4ac
```

O valor de Delta determina quantas raízes reais a equação possui.

---

**Situações possíveis**

**Δ < 0**

Não existem raízes reais.

---

**Δ = 0**

Existe apenas uma raiz real.

---

**Δ > 0**

Existem duas raízes reais diferentes.

---

**Código**

```portugol
algoritmo "Equacao do 2 Grau"

var

a, b, c, delta, x1, x2: real

inicio

// Entrada de dados

escreval("Algoritmo para Calcular a Equação do 2º Grau")
escreval("ax² + bx + c = 0")
escreval("")

escreval("Digite o valor de a:")
leia(a)

escreval("Digite o valor de b:")
leia(b)

escreval("Digite o valor de c:")
leia(c)

// Verifica se realmente é uma equação do 2º grau

se (a = 0) entao

   escreval("O valor de 'a' não pode ser zero.")

senao

   delta <- (b * b) - (4 * a * c)

   se (delta < 0) entao

      escreval("Delta = ", delta:0:2)
      escreval("Não existem raízes reais.")

   senao

      se (delta = 0) entao

         x1 <- (-b) / (2 * a)

         escreval("Delta = 0")
         escreval("Raiz única: ", x1:0:2)

      senao

         x1 <- (-b + raizq(delta)) / (2 * a)
         x2 <- (-b - raizq(delta)) / (2 * a)

         escreval("Delta = ", delta:0:2)
         escreval("x1 = ", x1:0:2)
         escreval("x2 = ", x2:0:2)

      fimse

   fimse

fimse

fimalgoritmo
```

---

**Explicação Linha por Linha**

**Entrada**

```portugol
leia(a)
leia(b)
leia(c)
```

Recebe os três coeficientes da equação.

---

**Verificação**

```portugol
se (a = 0)
```

Verifica se realmente é uma equação do segundo grau.

---

**Cálculo de Delta**

```portugol
delta <- (b * b) - (4 * a * c)
```

É aplicada exatamente a fórmula matemática de Bhaskara.

---

**Raiz Quadrada**

```portugol
raizq(delta)
```

A função `raizq()` calcula a raiz quadrada de um número.

- **Exemplo:**

```
raizq(25)

Resultado:

5
```

---

**Formatação**

```portugol
delta:0:2
```

Significa:

Mostrar duas casas decimais.

- **Exemplo:**

```
5,33
```

---

- **Exemplo**

Equação:

```
x² - 5x + 6 = 0
```

Delta:

```
25 - 24

=

1
```

Raízes:

```
x1 = 3

x2 = 2
```

---

# Verificar se um Número é Par ou Ímpar

**Conceito**

Um número é considerado par quando sua divisão por 2 possui resto igual a zero.

Para isso utiliza-se o operador:

```
%
```

No VisualG também pode ser escrito como `mod`.

Ele retorna o resto da divisão inteira.

- **Exemplos:**

```
10 % 2 = 0

11 % 2 = 1

18 % 2 = 0

25 % 2 = 1
```

---

**Código**

```portugol
algoritmo "Par ou Impar"

var

numero: inteiro

inicio

escreval("Digite um número:")
leia(numero)

se (numero % 2 = 0) entao

   escreval("O número ", numero, " é PAR")

senao

   escreval("O número ", numero, " é ÍMPAR")

fimse

fimalgoritmo
```

---

# Encontrar o Maior e o Menor Valor de um Vetor

**Objetivo**

Ler dez números e mostrar:

* todos os números digitados;
* maior valor;
* menor valor;
* posição do maior;
* posição do menor.

---

**Código**

```portugol
algoritmo "Maior e Menor"

var

valores: vetor[1..10] de inteiro
i, maior, menor, posMaior, posMenor: inteiro

inicio

// Leitura dos valores

para i de 1 ate 10 faca

   escreval("Digite o ", i, "º número")
   leia(valores[i])

fimpara

// Inicialização

maior <- valores[1]
menor <- valores[1]

posMaior <- 1
posMenor <- 1

// Procura maior e menor

para i de 1 ate 10 faca

   se (valores[i] > maior) entao

      maior <- valores[i]
      posMaior <- i

   fimse

   se (valores[i] < menor) entao

      menor <- valores[i]
      posMenor <- i

   fimse

fimpara

// Exibe todos os elementos

escreval("Elementos do vetor:")

para i de 1 ate 10 faca

   escreval(valores[i])

fimpara

escreval("")
escreval("Maior valor: ", maior, " na posição ", posMaior)
escreval("Menor valor: ", menor, " na posição ", posMenor)

fimalgoritmo
```

---

**Como o algoritmo funciona?**

Primeiro, todos os valores são armazenados no vetor.

Depois, considera-se inicialmente que:

```
Primeiro número = Maior

Primeiro número = Menor
```

Em seguida, o algoritmo percorre novamente o vetor comparando cada elemento.

Sempre que encontra um número maior:

```
Atualiza o maior.
```

Sempre que encontra um número menor:

```
Atualiza o menor.
```

No final teremos os extremos do vetor.

Essa técnica é muito utilizada em processamento de listas, estatísticas e bancos de dados.

---

# Cálculo do Fatorial

**O que é Fatorial?**

O fatorial de um número é o produto dele por todos os seus antecessores positivos até 1.

Representação:

```
5!
```

Lê-se:

```
Cinco fatorial.
```

---

- **Exemplo**

```
5!

=

5 × 4 × 3 × 2 × 1

=

120
```

- **Outro exemplo:**

```
4!

=

4 × 3 × 2 × 1

=

24
```

---

**Código**

```portugol
algoritmo "Fatorial"

var

num, i, fatorial: inteiro

inicio

escreval("Digite um número inteiro positivo:")
leia(num)

// Validação

se (num < 0) entao

   escreval("Erro: não existe fatorial de número negativo.")

senao

   fatorial <- 1

   para i de 1 ate num faca

      fatorial <- fatorial * i

   fimpara

   escreval("O fatorial de ", num, " é: ", fatorial)

fimse

fimalgoritmo
```

---

- **Explicação**

**Inicialização**

```portugol
fatorial <- 1
```

Começamos com 1 porque ele é o elemento neutro da multiplicação.

Se começássemos com zero:

```
0 × qualquer número = 0
```

Todo o resultado seria incorreto.

---

**Multiplicação acumulativa**

```portugol
fatorial <- fatorial * i
```

- **Exemplo para:**

```
5!
```

Passo a passo:

```
1 × 1 = 1

1 × 2 = 2

2 × 3 = 6

6 × 4 = 24

24 × 5 = 120
```

Resultado final:

```
120
```

---

**Curiosidade**

Matematicamente:

```
0! = 1
```

Por isso, a validação ideal é impedir apenas números **negativos** (`num < 0`). O valor **0** possui fatorial definido e igual a **1**.

---

**Conceito Fundamental**

Foi possível integrar diversos conceitos da lógica de programação em algoritmos mais completos. Foram utilizadas estruturas condicionais para validar dados e tomar decisões, laços de repetição para automatizar cálculos e vetores para armazenar conjuntos de informações. Também foram aplicados conceitos matemáticos importantes, como a Fórmula de Bhaskara, o operador módulo (`%`) e o cálculo de fatorial, mostrando como a programação pode resolver problemas matemáticos e do cotidiano de forma eficiente.

---

# Em Resumo

Nesta aula desenvolvi algoritmos para resolver equações do segundo grau, identificar números pares e ímpares, localizar o maior e o menor elemento de um vetor e calcular o fatorial de um número. Esses exercícios consolidaram o uso conjunto de estruturas condicionais, vetores, laços de repetição e operações matemáticas, tornando os algoritmos mais completos e próximos de aplicações reais.

**Resumo Relâmpago**

1. A equação do 2º grau possui a forma `ax² + bx + c = 0`, com `a ≠ 0`.
2. O valor de Delta (`Δ = b² - 4ac`) determina a quantidade de raízes reais.
3. A função `raizq()` calcula a raiz quadrada no VisualG.
4. O operador `%` (ou `mod`) retorna o resto da divisão inteira.
5. Um número é par quando `numero % 2 = 0`; caso contrário, é ímpar.
6. Vetores permitem armazenar vários valores e percorrê-los com laços de repetição.
7. Para encontrar o maior e o menor valor, compara-se cada elemento do vetor com os valores atuais.
8. O fatorial é a multiplicação do número por todos os inteiros positivos até 1.
9. O valor de `0!` é igual a `1`, enquanto números negativos não possuem fatorial definido.
10. Esses exercícios demonstram como combinar matemática e programação para resolver problemas de forma estruturada.

---

# Matrizes

**Ideia Principal**

Depois de estudar **vetores**, agora comecei a trabalhar com **matrizes**.

A principal diferença é:

| Estrutura  |   Dimensões | Organização           |
| ---------- | ----------: | --------------------- |
| **Vetor**  |  1 dimensão | Posições em sequência |
| **Matriz** | 2 dimensões | Linhas e colunas      |

Uma boa forma de imaginar uma matriz é como uma **tabela**:

```
          Colunas
          1    2    3
       ┌────┬────┬────┐
Linha 1│    │    │    │
       ├────┼────┼────┤
Linha 2│    │    │    │
       ├────┼────┼────┤
Linha 3│    │    │    │
       └────┴────┴────┘
```

Uma matriz **3 × 3** possui:

> **3 linhas × 3 colunas = 9 posições**

---

**1. O que é uma Matriz?**

Uma **matriz** é uma estrutura de dados capaz de armazenar vários valores organizados em **linhas e colunas**.

- **Por exemplo:**

```
matriz[1,2]
```

Significa:

* **Linha 1**
* **Coluna 2**

Enquanto no vetor tínhamos:

```
vetor[3]
```

Na matriz temos:

```
matriz[3,2]
```

Ou seja, precisamos informar **duas posições**:

```
matriz[linha,coluna]
```

---

> Analogia

Imagine uma sala de aula.

Cada aluno possui uma posição formada por:

> **Linha + Coluna**

- **Por exemplo:**

```
[2,3]
```

poderia significar:

> Linha 2, coluna 3.

Uma matriz funciona dessa maneira: cada elemento possui uma localização determinada pela combinação de **linha e coluna**.

---

**2. Declaração de uma Matriz no VisualG**

A estrutura básica é:

```visualg
nome: vetor[1..3, 1..3] de caractere
```

Vamos separar cada parte:

**`nome`**

É o **nome da matriz**.

**`[1..3, 1..3]`**

Define o tamanho da matriz:

* Linhas de **1 até 3**
* Colunas de **1 até 3**

Portanto:

```
3 × 3 = 9 posições
```

**`de caractere`**

Determina o **tipo de dado** que será armazenado.

Nesse caso, a matriz armazenará caracteres.

---

**3. Matriz 3 × 3**

Uma matriz:

```visualg
nome: vetor[1..3, 1..3] de caractere
```

pode ser visualizada assim:

```
          Colunas
           1     2     3

Linha 1   [ ]   [ ]   [ ]

Linha 2   [ ]   [ ]   [ ]

Linha 3   [ ]   [ ]   [ ]
```

Cada célula pode armazenar uma informação.

---

**4. Percorrendo uma Matriz**

Aqui aparece um conceito muito importante:

> **Para percorrer uma matriz, normalmente utilizamos dois laços `PARA`, um dentro do outro.**

- **Por exemplo:**

```visualg
para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        ...

    fimpara

fimpara
```

O primeiro contador:

```
i
```

representa as **linhas**.

O segundo:

```
j
```

representa as **colunas**.

Podemos pensar assim:

```
i → linha
j → coluna
```

---

# Exemplo — Preenchendo e Exibindo uma Matriz

**Código**

```visualg
algoritmo "Matriz"

var

nome: vetor[1..3, 1..3] de caractere
i, j: inteiro

inicio

// Leitura dos dados da matriz

para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        escreval("Digite o dado para a posição [", i, ",", j, "]: ")
        leia(nome[i,j])

    fimpara

fimpara

escreval("")
escreval("Matriz digitada:")

// Exibição dos dados

para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        escreva(nome[i,j], " ")

    fimpara

    escreval()

fimpara

fimalgoritmo
```

---

**Entendendo os dois `PARA`**

Primeiro:

```visualg
para i de 1 ate 3 faca
```

O `i` controla as **linhas**.

Dentro dele temos:

```visualg
para j de 1 ate 3 faca
```

O `j` controla as **colunas**.

Isso faz com que todas as posições sejam percorridas.

A sequência será:

```
[1,1]
[1,2]
[1,3]

[2,1]
[2,2]
[2,3]

[3,1]
[3,2]
[3,3]
```

São exatamente as **9 posições** da matriz.

**Como funciona a sequência?**

O laço interno termina todas as colunas antes de o laço externo avançar para a próxima linha:

```
i = 1 → [1,1] [1,2] [1,3]

i = 2 → [2,1] [2,2] [2,3]

i = 3 → [3,1] [3,2] [3,3]
```

---

**Por que existe um `escreval()` depois do segundo `PARA`?**

Na parte de exibição temos:

```visualg
para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        escreva(nome[i,j], " ")

    fimpara

    escreval()

fimpara
```

O comando:

```visualg
escreva()
```

**não quebra a linha**.

Então os elementos de uma mesma linha ficam juntos.

Depois que todas as colunas daquela linha foram exibidas:

```visualg
escreval()
```

faz a **quebra de linha**.

Assim conseguimos visualizar a matriz como uma tabela:

```
A B C
D E F
G H I
```

---

# Matriz para Somar Todos os Valores

Agora a matriz será utilizada para realizar um cálculo.

**Objetivo**

Criar uma matriz **3 × 3**, armazenar números inteiros e calcular a **soma de todos os elementos**.

---

**Código**

```visualg
algoritmo "Soma da Matriz"

var

valor: vetor[1..3, 1..3] de inteiro
i, j, soma: inteiro

inicio

soma <- 0

// Leitura da matriz

para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        escreval("Digite o valor [", i, ",", j, "]: ")
        leia(valor[i,j])

        // Soma o valor atual
        soma <- soma + valor[i,j]

    fimpara

fimpara

escreval("")

// Exibição do resultado

escreval("A soma dos valores da matriz = ", soma)

fimalgoritmo
```

---

**Como a soma funciona?**

Antes de começar:

```visualg
soma <- 0
```

A variável `soma` funciona como um **acumulador**.

Cada número digitado é acrescentado a ela:

```visualg
soma <- soma + valor[i,j]
```

Imagine que sejam digitados:

```text
1  2  3
4  5  6
7  8  9
```

O algoritmo fará:

```
soma = 0

0 + 1 = 1
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10
...
36 + 9 = 45
```

**Resultado:**

```
45
```

---

# Matriz com Multiplicação

Agora o objetivo será:

1. Preencher uma matriz.
2. Percorrer a matriz.
3. Multiplicar cada elemento por `2`.
4. Exibir a nova matriz.

---

**Código**

```visualg
algoritmo "Matriz Multiplicada"

var

valor: vetor[1..3, 1..3] de inteiro
i, j: inteiro

inicio

// Entrada dos dados

para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        escreval("Digite um número inteiro:")
        leia(valor[i,j])

    fimpara

fimpara

// Multiplicação por 2

para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        valor[i,j] <- valor[i,j] * 2

    fimpara

fimpara

// Exibição do resultado

escreval("Matriz multiplicada:")

para i de 1 ate 3 faca

    para j de 1 ate 3 faca

        escreva(valor[i,j], " ")

    fimpara

    escreval()

fimpara

fimalgoritmo
```

---

**O que acontece na multiplicação?**

Suponha que a matriz inicialmente seja:

```
1  2  3
4  5  6
7  8  9
```

A instrução:

```visualg
valor[i,j] <- valor[i,j] * 2
```

é aplicada a cada posição.

Resultado:

```
2   4   6
8  10  12
14 16  18
```

O algoritmo **não cria outra matriz**.

Ele modifica os valores que já estavam armazenados.

---

# Entrada → Processamento → Saída

Esse exercício também reforça um princípio fundamental da informática:

```
ENTRADA
   ↓
PROCESSAMENTO
   ↓
SAÍDA
```

## Entrada

O usuário fornece os valores:

```visualg
leia(valor[i,j])
```

## Processamento

O algoritmo modifica os valores:

```visualg
valor[i,j] <- valor[i,j] * 2
```

## Saída

O programa mostra o resultado:

```visualg
escreva(valor[i,j], " ")
```

Esse modelo aparece constantemente em programas reais.

---

# Vetor × Matriz

| Estrutura          | Dimensões | Exemplo       |
| ------------------ | --------: | ------------- |
| **Variável comum** |         0 | `idade`       |
| **Vetor**          |         1 | `vetor[3]`    |
| **Matriz**         |         2 | `matriz[3,3]` |

Podemos visualizar:

**Variável**

```
idade
```

**Vetor

```text**
[10] [20] [30]
```

**Matriz**

```text
[10] [20] [30]
[40] [50] [60]
[70] [80] [90]
```

A matriz é, portanto, uma **extensão da ideia do vetor para duas dimensões**.

---

# Conceito Fundamental

O ponto mais importante desta aula é entender que uma **matriz é uma estrutura de dados bidimensional**, organizada por **linhas e colunas**.

Para percorrê-la completamente, utilizamos normalmente **dois laços de repetição aninhados**:

* um controla as **linhas**;
* outro controla as **colunas**.

Isso permite realizar operações em cada elemento individualmente, como:

* leitura;
* soma;
* multiplicação;
* comparação;
* alteração de valores.

A lógica geral é:

```text
             Matriz
                ↓
        ┌───────┴───────┐
        ↓               ↓
      Linha           Coluna
        ↓               ↓
        └───────┬───────┘
                ↓
          Elemento [i,j]
```

---

**Um detalhe importante**

Nas anotações aparece a ideia de que a matriz é **"melhor que o vetor"**.

Tecnicamente, não é correto dizer que uma estrutura é simplesmente melhor que a outra.

A escolha depende do **problema que precisa ser resolvido**.

**Vetor**

É adequado quando os dados estão organizados em uma única sequência.

- **Exemplo:**

**Notas de alunos:**

```
[7, 8, 6, 9, 10]
```

## Matriz

É adequada quando existe uma relação de **linha e coluna**.

- **Exemplo:**

**Tabela de notas:**

```
          P1  P2  P3
Aluno 1    7   8   9
Aluno 2    6   7   8
Aluno 3    9   9  10
```

Portanto:

> **Vetor → uma dimensão.**
> **Matriz → duas dimensões.**

---

**Quando utilizar cada um?**

| Situação                          | Estrutura mais adequada |
| --------------------------------- | ----------------------- |
| Lista de nomes                    | Vetor                   |
| Lista de preços                   | Vetor                   |
| Notas em sequência                | Vetor                   |
| Tabela de notas por aluno e prova | Matriz                  |
| Tabuleiro de jogo                 | Matriz                  |
| Tabela de dados                   | Matriz                  |
| Mapa representado por células     | Matriz                  |

A escolha da estrutura deve acompanhar a **forma como os dados estão organizados**.

---

# Em Resumo

Aprendi que uma **matriz** permite armazenar diversos valores organizados em **linhas e colunas**.

Uma matriz `3 × 3` possui **9 posições**, e cada elemento pode ser acessado informando sua linha e sua coluna.

Para percorrer todos os elementos, utilizo **dois laços `PARA`**, sendo um responsável pelas linhas e outro pelas colunas.

Também aprendi a:

* preencher uma matriz;
* exibir seus elementos;
* somar seus valores;
* modificar seus elementos;
* multiplicar seus valores.

A mesma lógica pode ser aplicada a diversos problemas que envolvem **tabelas e conjuntos de dados bidimensionais**.

---

**Resumo Relâmpago**

1. **Matriz** é uma estrutura de dados organizada em linhas e colunas.
2. Uma matriz `3 × 3` possui **9 posições**.
3. Cada posição é acessada por dois índices: `matriz[linha,coluna]`.
4. No VisualG, uma matriz pode ser declarada como `vetor[1..3,1..3]`.
5. O primeiro índice normalmente representa a **linha**.
6. O segundo índice representa a **coluna**.
7. Para percorrer uma matriz usamos **dois `PARA` aninhados**.
8. O laço externo controla as linhas e o interno controla as colunas.
9. Podemos realizar operações como **soma, multiplicação, comparação e alteração** em cada elemento.
10. **Vetor possui uma dimensão; matriz possui duas dimensões.**

---

# Pesquisa, Números Aleatórios, Números Pares e Soma de Vetores

**Ideia Principal**

Nesta etapa, estou praticando **estruturas de dados junto com estruturas de repetição e condições**.

Os algoritmos trabalham com quatro situações diferentes:

1.  Pesquisar um nome dentro de um vetor.
2. Gerar números aleatórios e localizar um número específico.
3. Percorrer uma matriz, identificar números pares e armazená-los em outro vetor.
4. Somar os elementos de dois vetores e verificar se ambas as somas são iguais a 30.

Esses exercícios são importantes porque começam a mostrar uma característica essencial da programação: **não basta armazenar dados; preciso conseguir pesquisar, filtrar, contar, acumular e tomar decisões com eles.**

---

# Algoritmo para Encontrar um Nome

## Objetivo

Neste algoritmo, crio um vetor capaz de armazenar **5 nomes**.

Depois:

* Digito os 5 nomes;
* Escolho um nome para pesquisar;
* O programa percorre o vetor;
* Se encontrar o nome, mostra sua posição;
* Se não encontrar, informa que o nome não foi localizado;
* No final, pergunta se quero fazer outra pesquisa.

**Código**

```portugol
algoritmo "Encontrar Nome"

var
   a: vetor[1..5] de caractere
   nome, resp: caractere
   aux, achei: inteiro

inicio

   para aux de 1 ate 5 passo 1 faca
      escreva(aux, " Informe um nome: ")
      leia(a[aux])
   fimpara

   repita

      achei <- 0

      escreval("Informe um nome para ser pesquisado")
      leia(nome)

      para aux de 1 ate 5 passo 1 faca

         se (a[aux] = nome) entao

            escreva("Nome encontrado: ", a[aux], " na posição ", aux)
            achei <- 1

         fimse

      fimpara

      se (achei <> 1) entao
         escreva("Não foi encontrado nenhum nome na pesquisa")
      fimse

      escreval("Deseja fazer outra pesquisa? S/N")
      leia(resp)

   ate resp <> "s"

fimalgoritmo
```

---

**Entendendo o vetor**

```portugol
a: vetor[1..5] de caractere
```

Crio um vetor chamado `a`, que possui cinco posições:

```
a[1]
a[2]
a[3]
a[4]
a[5]
```

Cada posição armazenará um nome.

- **Por exemplo:**

```
a[1] = "João"
a[2] = "Maria"
a[3] = "Carlos"
a[4] = "Ana"
a[5] = "Pedro"
```

---

**Cadastrando os nomes**

```portugol
para aux de 1 ate 5 passo 1 faca
```

O `PARA` faz o contador `aux` percorrer:

```
1 → 2 → 3 → 4 → 5
```

E:

```portugol
leia(a[aux])
```

significa que o nome digitado será armazenado na posição correspondente.

Quando `aux = 1`:

```portugol
leia(a[1])
```

Quando `aux = 2`:

```portugol
leia(a[2])
```

E assim por diante.

---

**Procurando o nome**

A pesquisa acontece dentro de:

```portugol
repita
```

Isso permite que eu faça várias pesquisas sem precisar reiniciar o programa.

A variável:

```portugol
achei <- 0
```

é um **indicador**.

Ela funciona como uma pequena "bandeira":

```
0 → nome ainda não encontrado
1 → nome encontrado
```

Depois o programa percorre novamente o vetor:

```portugol
para aux de 1 ate 5 passo 1 faca
```

E compara:

```portugol
se (a[aux] = nome) entao
```

Se encontrar:

```portugol
achei <- 1
```

Isso informa ao programa que a pesquisa encontrou o nome.

---

**Operador `<>`**

No final:

```portugol
se (achei <> 1) entao
```

`<>` significa **diferente de**.

Portanto:

```
achei <> 1
```

significa:

> "achei é diferente de 1?"

Se for verdadeiro, significa que o nome não foi encontrado.

---

# Algoritmo para Sortear Números

**Objetivo**

Agora crio um vetor com **30 números aleatórios**.

Depois o usuário informa um número que deseja pesquisar.

O programa mostra:

* As posições onde o número apareceu;
* Quantas vezes ele apareceu.

**Código**

```portugol
algoritmo "Pesquisar Números Sorteados"

var
   numeros: vetor[1..30] de inteiro
   i, chave, vezes: inteiro

inicio

   vezes <- 0

   para i de 1 ate 30 faca
      numeros[i] <- RandI(15) + 1
   fimpara

   escreva("Digite um número a ser localizado: ")
   leia(chave)

   escreva()
   escreva("O número ", chave, " aparece nas seguintes posições:")
   escreva()

   para i de 1 ate 30 faca

      se (numeros[i] = chave) entao

         vezes <- vezes + 1

         escreval("[", numeros[i], "] posição => ", i)

      fimse

   fimpara

   escreva()
   escreval("O número ", chave, " apareceu => ", vezes, " vez(es)")
   escreva()

fimalgoritmo
```

---

## `RandI(15) + 1`

Essa parte:

```portugol
numeros[i] <- RandI(15) + 1
```

gera números aleatórios.

O `RandI(15)` gera um número inteiro aleatório dentro do intervalo utilizado pelo Visualg, e o `+ 1` desloca o resultado para que os números utilizados fiquem entre **1 e 15**.

Assim, cada uma das 30 posições recebe um número aleatório.

- **Por exemplo:**

```
4  12  7  4  15
2  9   4  11 3
...
```

---

**Variável `chave`**

```portugol
chave: inteiro
```

A `chave` representa o número que estou procurando.

Se eu digitar:

```
4
```

o programa procura:

```
numeros[i] = 4
```

em todas as 30 posições.

---

**Contando ocorrências**

Sempre que encontra o número:

```portugol
vezes <- vezes + 1
```

O contador aumenta.

- **Por exemplo:**

```
vezes = 0
```

Primeiro `4` encontrado:

```
vezes = 1
```

Segundo `4`:

```
vezes = 2
```

Terceiro:

```
vezes = 3
```

No final, sei quantas vezes o número apareceu.

---

# Algoritmo para Listar Números Pares

**Objetivo**

Agora utilizo uma **matriz 3 × 3** para receber 9 números.

Depois verifico quais deles são pares.

Os números pares encontrados são armazenados em um segundo vetor.

---

**Código**

```portugol
algoritmo "Listar Números Pares"

var
   numero: vetor[1..3, 1..3] de inteiro
   par: vetor[1..9] de inteiro
   i, j, vezes: inteiro

inicio

   vezes <- 0

   para i de 1 ate 3 faca

      para j de 1 ate 3 faca

         escreval("Digite um número:")
         leia(numero[i,j])

      fimpara

   fimpara

   para i de 1 ate 3 faca

      para j de 1 ate 3 faca

         se (numero[i,j] % 2 = 0) entao

            vezes <- vezes + 1
            par[vezes] <- numero[i,j]

         fimse

      fimpara

   fimpara

   escreval("A quantidade de pares: ", vezes)
   escreval("Pares digitados:")

   para i de 1 ate vezes faca
      escreval(par[i])
   fimpara

fimalgoritmo
```

---

## Como funciona a matriz

```portugol
numero: vetor[1..3, 1..3] de inteiro
```

Isso cria uma matriz de:

```
3 linhas × 3 colunas = 9 posições
```

Visualmente:

```
        Colunas
       1   2   3

Linha 1 [ ] [ ] [ ]
Linha 2 [ ] [ ] [ ]
Linha 3 [ ] [ ] [ ]
```

Cada posição é identificada por dois índices:

```
numero[linha,coluna]
```

- **Por exemplo:**

```
numero[1,1]
numero[1,2]
numero[1,3]

numero[2,1]
numero[2,2]
numero[2,3]

numero[3,1]
numero[3,2]
numero[3,3]
```

---

**Dois `PARA` para percorrer a matriz**

Aqui aparecem dois laços:

```portugol
para i de 1 ate 3 faca

   para j de 1 ate 3 faca

      ...

   fimpara

fimpara
```

O `i` controla as **linhas**.

O `j` controla as **colunas**.

É como percorrer uma tabela:

```
i = linha
j = coluna
```

O programa passa por todas as 9 posições.

---

**Como identificar números pares?**

A condição é:

```portugol
se (numero[i,j] % 2 = 0) entao
```

O operador `%` calcula o **resto da divisão**.

- **Exemplo:**

```
10 % 2 = 0 → par
8 % 2 = 0  → par
7 % 2 = 1  → ímpar
5 % 2 = 1  → ímpar
```

Portanto:

```
Resto 0 → PAR
Resto diferente de 0 → ÍMPAR
```

---

**Armazenando somente os pares**

Quando encontro um número par:

```portugol
vezes <- vezes + 1
par[vezes] <- numero[i,j]
```

Essas duas linhas trabalham juntas.

Primeiro:

```portugol
vezes <- vezes + 1
```

aumenta a quantidade de pares encontrados.

Depois:

```portugol
par[vezes] <- numero[i,j]
```

coloca o número par na próxima posição disponível do vetor.

- **Exemplo**

Se encontro:

```
8
```

faço:

```
vezes = 1
par[1] = 8
```

Depois encontro:

```
4
```

faço:

```
vezes = 2
par[2] = 4
```

Depois:

```
10
```

resulta em:

```
vezes = 3
par[3] = 10
```

No final:

```
par = [8, 4, 10]
```

---

# Algoritmo para Somar Dois Vetores

**Objetivo**

Agora trabalho com dois vetores de cinco posições.

O programa:

1. Recebe os valores do primeiro vetor;
2. Calcula sua soma;
3. Recebe os valores do segundo vetor;
4. Calcula sua soma;
5. Verifica se **as duas somas são exatamente 30**.

---

**Código**

```portugol
algoritmo "Soma dos Vetores"

var
   vetor1: vetor[1..5] de inteiro
   vetor2: vetor[1..5] de inteiro
   i, soma1, soma2: inteiro

inicio

   soma1 <- 0
   soma2 <- 0

   escreval("Digite os valores do primeiro vetor:")

   para i de 1 ate 5 faca

      escreva("Digite o ", i, "º valor: ")
      leia(vetor1[i])

      soma1 <- soma1 + vetor1[i]

   fimpara

   escreval()

   escreval("Digite os valores do segundo vetor:")

   para i de 1 ate 5 faca

      escreva("Digite o ", i, "º valor: ")
      leia(vetor2[i])

      soma2 <- soma2 + vetor2[i]

   fimpara

   escreval()

   escreval("Soma do primeiro vetor: ", soma1)
   escreval("Soma do segundo vetor: ", soma2)

   se (soma1 = 30) e (soma2 = 30) entao

      escreval("Os dois vetores possuem soma igual a 30.")

   senao

      escreval("A soma de um ou dos dois vetores não é igual a 30.")

   fimse

fimalgoritmo
```

---

**Acumuladores**

Aqui aparecem:

```portugol
soma1 <- 0
soma2 <- 0
```

Essas variáveis são **acumuladores**.

Depois:

```portugol
soma1 <- soma1 + vetor1[i]
```

significa:

> Pegue o valor que já está em `soma1` e acrescente o novo elemento do vetor.

Imagine:

```
soma1 = 0
```

Primeiro valor:

```
5
```

Então:

```
0 + 5 = 5
```

Segundo valor:

```
10
```

Agora:

```
5 + 10 = 15
```

Terceiro:

```
15 + 3 = 18
```

E assim por diante.

---

**Operador lógico `E`**

A condição final é:

```portugol
se (soma1 = 30) e (soma2 = 30) entao
```

O `E` exige que **as duas condições sejam verdadeiras**.

**Caso 1**

```
soma1 = 30
soma2 = 30
```

Resultado:

```
VERDADEIRO E VERDADEIRO
```

Os dois vetores possuem soma 30.

**Caso 2**

```text
soma1 = 30
soma2 = 25
```

Resultado:

```
VERDADEIRO E FALSO
```

A condição inteira é falsa.

**Caso 3**

```
soma1 = 20
soma2 = 25
```

Resultado:

```
FALSO E FALSO
```

Também é falsa.

---

# Ligação entre os quatro exercícios

Esses algoritmos estão começando a juntar vários conceitos que aprendi anteriormente.

```
                 ESTRUTURAS DE DADOS
                         │
              ┌──────────┴──────────┐
              │                     │
            Vetor                 Matriz
              │                     │
       ┌──────┼──────┐              │
       │      │      │              │
    Pesquisa Contagem Soma       Filtragem
       │      │      │              │
       └──────┴──────┴──────────────┘
                         │
                    Condições
                         │
                  Tomada de decisão
```

O ponto importante é que um algoritmo pode combinar várias estruturas.

- **Por exemplo:**

```
Matriz
  ↓
PARA
  ↓
SE
  ↓
Verificar par
  ↓
Contador
  ↓
Vetor
```

---

# Conceitos a ser consolidado

**1. Vetor**

Armazena vários valores do mesmo tipo em posições diferentes.

```portugol
vetor[1..5] de inteiro
```

---

**2. Matriz**

É uma estrutura com mais de uma dimensão.

```portugol
vetor[1..3,1..3] de inteiro
```

Posso pensar nela como uma **tabela**.

---

**3. Contador**

É uma variável usada para contar ocorrências.

```portugol
vezes <- vezes + 1
```

---

**4. Acumulador**

É uma variável usada para acumular valores.

```portugol
soma <- soma + valor
```

---

**5. Indicador**

É uma variável utilizada para representar um estado.

No algoritmo de pesquisa:

```portugol
achei <- 0
```

e:

```portugol
achei <- 1
```

representam:

```
0 → não encontrou
1 → encontrou
```

---

**Pesquisa sequencial**

O algoritmo de nomes realiza uma **pesquisa sequencial**.

Ele começa na primeira posição e verifica uma por uma:

```
posição 1
   ↓
posição 2
   ↓
posição 3
   ↓
posição 4
   ↓
posição 5
```

É uma das formas mais básicas de pesquisa em estruturas de dados.

---

**Resumo Relâmpago**

1. Um vetor permite armazenar vários valores do mesmo tipo.
2. Uma matriz permite organizar valores em linhas e colunas.
3. A pesquisa de nomes percorre o vetor procurando uma correspondência.
4. A variável `achei` funciona como indicador de encontrado/não encontrado.
5. `<>` significa **diferente de**.
6. `RandI()` permite trabalhar com números inteiros aleatórios.
7. O operador `%` retorna o resto de uma divisão.
8. `vezes` funciona como contador de ocorrências.
9. `soma1` e `soma2` são acumuladores.
10. O operador `E` só produz verdadeiro quando **todas as condições** envolvidas são verdadeiras.
