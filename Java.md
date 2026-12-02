# Introdução ao Java: História, Configuração do Ambiente e Fundamentos da Linguagem

---

**Visão Geral**

Nesta aula, iniciei meus estudos em **Java**, uma das linguagens de programação mais populares, robustas e utilizadas no mercado de tecnologia em todo o mundo.

A linguagem nasceu na década de 1990, dentro da empresa *Sun Microsystems*, criada por uma equipe liderada por James Gosling (conhecida como *Green Team*). Curiosamente, a ideia inicial era desenvolver um dispositivo portátil sem fio com tela sensível ao toque para controlar eletrodomésticos e eletrônicos (o projeto *Star7*). Como essa tecnologia estava muito à frente do seu tempo e o mercado não comprou a ideia, a equipe retrabalhou o projeto em 1995 para voltá-lo à recém-nascida **Internet**, criando o navegador **HotJava**, capaz de executar pequenos programas (Applets) diretamente na web.

Anos mais tarde, a *Sun Microsystems* foi adquirida pela **Oracle**, que é a responsável pelo desenvolvimento e manutenção do Java até hoje.

O grande diferencial do Java é o seu slogan **WORA** (*"Write Once, Run Anywhere"* — "Escreva uma vez, execute em qualquer lugar"). Isso significa que um programa escrito em Java pode rodar em praticamente qualquer sistema operacional sem precisar ter seu código reescrito.

**Onde o Java é utilizado hoje?**

* **Back-end de Aplicações Web:** Muito forte no mercado corporativo e bancário (usando frameworks modernos e tecnologias tradicionais como Servlets e JSP).
* 
* **Desenvolvimento Android:** Linguagem base nativa para criação de aplicativos móveis para Android.
* 
* **Sistemas Desktop:** Softwares locais corporativos (como o programa oficial de declaração do Imposto de Renda no Brasil).
* 
* **Games:** Jogos de grande porte (o exemplo mais famoso feito em Java é o *Minecraft*).
* 
* **Dispositivos Embarcados e Robótica:** Utilizado em cartões inteligentes (*Smartcards*), robôs, sistemas de som e até em sondas espaciais da NASA.

---

**Entendendo o Conceito**

## A Arquitetura do Java e a JVM

Entendi que o grande segredo do slogan *WORA* está na camada intermediária que o Java utiliza entre o nosso código e o sistema operacional: a **JVM (Java Virtual Machine — Máquina Virtual Java)**.

Em linguagens como C ou C++, o código é compilado diretamente para o "idioma" do processador da máquina (código de máquina específico para Windows, Linux ou Mac). Se você mudar de sistema, precisa recompilar tudo.

No Java, o processo funciona em duas etapas:

1. **Compilação (`javac`):** O nosso código-fonte (arquivo `.java`) é traduzido pelo compilador para uma linguagem intermediária universal chamada **Bytecode** (arquivo `.class`).
2. **Execução (`java`):** A **JVM** lê esse arquivo `.class` e o traduz em tempo de execução para os comandos específicos do Sistema Operacional em que ela está instalada.

```
+---------------------+        +--------------------+        +------------------+        +----------------------+
| Aplicação Java      | -----> | Compilador (javac) | -----> | Bytecode (.class)| -----> | JVM (Virtual Machine)|
| (Arquivo .java)     |        +--------------------+        +------------------+        +----------------------+
+---------------------+                                                                         |
                                                                                                v
                                                                                     +----------------------+
                                                                                     | Sistema Operacional  |
                                                                                     | (Windows/Linux/Mac)  |
                                                                                     +----------------------+

```

> Analogia do Tradutor Universal:

Imagine que você escreve um livro em um idioma neutro universal (o *Bytecode*). Em vez de reescrever o livro para o espanhol, francês ou japonês, você apenas contrata um tradutor nativo de cada país (a *JVM* de cada Sistema Operacional) para ler aquele livro universal para a plateia local. O seu texto original nunca precisa mudar.

---

## Conceitos Fundamentais

**JDK vs. JVM vs. IDE**

Para começar a programar em Java, preciso entender a diferença entre as ferramentas do ecossistema:

* **JDK (Java Development Kit):** É o kit de ferramentas completo do desenvolvedor. Ele contém o compilador (`javac`), utilitários e a própria JVM. **Se vou programar, preciso baixar o JDK.**
* **JVM (Java Virtual Machine):** É a máquina virtual que roda o bytecode. Ela vem embutida dentro do JDK.
* **IDE (Integrated Development Environment):** É o programa onde escrevemos o código. Ele facilita a nossa vida oferecendo editor de texto com destaques coloridos, auto-completar, gerenciamento de projetos e botões para compilar e rodar com um clique. Exemplos: **Eclipse**, **NetBeans**, **IntelliJ IDEA** (ou editores de código como o **VS Code**).

---

## Variáveis e Tipos de Dados

Em Java, uma **variável** é um espaço reservado na memória RAM do computador para armazenar uma informação que pode mudar durante a execução do programa.

Como o Java é uma linguagem **fortemente tipada**, sou obrigado a declarar o **tipo exato** de dado que uma variável vai guardar antes de usá-la, e ela só aceitará valores daquele tipo.

#### Os Tipos de Dados em Java se dividem em dois grupos:

1. **Tipos Primitivos:** Tipos nativos da linguagem que guardam valores simples diretamente na memória.
2. **Tipos Não Primitivos (Tipos de Referência):** Objetos e estruturas mais complexas (como texto estruturado).

#### Tabela Completa de Tipos de Dados:

| Grupo | Tipo | Tamanho na Memória | Faixa de Valores / Descrição | Exemplo de Uso |
| --- | --- | --- | --- | --- |
| **Inteiros** | `byte` | 1 byte | -128 até 127 | `byte idade = 25;` |
|  | `short` | 2 bytes | -32.768 até 32.767 | `short ano = 2026;` |
|  | `int` | 4 bytes | -2.147.483.648 até 2.147.483.647 *(Mais comum)* | `int populacao = 50000;` |
|  | `long` | 8 bytes | Valores inteiros gigantescos (exige sufixo `L`) | `long distancia = 999999999L;` |
| **Decimais (Flutuantes)** | `float` | 4 bytes | Precisão simples de casas decimais (exige sufixo `f`) | `float nota = 8.5f;` |
|  | `double` | 8 bytes | Precisão dupla *(Mais comum para decimais)* | `double preco = 29.90;` |
| **Booleano** | `boolean` | 1 byte | Apenas `true` (verdadeiro) ou `false` (falso) | `boolean ativo = true;` |
| **Caractere** | `char` | 2 bytes | Um único caractere Unicode (entre aspas simples `' '`) | `char sexo = 'M';` |
| **Não Primitivo** | `String` | Variável | Cadeia de texto/caracteres (entre aspas dobras `" "`) | `String nome = "Bruss";` |

---

## Regras para Nomear Variáveis (Boas Práticas e Clean Code)

Para evitar erros de compilação e manter o código legível:

1. **Deve começar com letra minúscula.**
2. **Não pode conter espaços nem caracteres especiais** (como acentos, `~`, `@`, `-`), exceto `$` e `_`.
3. **Não pode usar palavras reservadas** da linguagem (como `public`, `class`, `static`, `int`, `double`).
4. **Usar o padrão `camelCase`:** Se o nome da variável tiver mais de uma palavra, a primeira palavra fica toda em minúsculas e as palavras seguintes começam com a primeira letra maiúscula (exemplo: `temperaturaAmbiente`, `arCondicionado`).
5. **Anotação Importante:** Em Java, uma variável **não pode ser utilizada sem antes ser inicializada** (ou seja, receber um valor inicial).

---

### Códigos / Exemplos Práticos

**Exemplo 1: Primeiro Programa em Java (`Hello.java`)**

```java
/**
 * Programa Hello World simples para testes de compilação manual.
 * 
 * @author Bruss Loza
 */
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}

```

---

**Exemplo 2: Estrutura Padrão com Pacote no Eclipse (`Hello.java`)**

```java
package cursojava;

/**
 * Exemplo de estrutura de classe Java utilizando pacote.
 * 
 * @author Bruss Loza
 */
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}

```

---

**Exemplo 3: Trabalhando com Variáveis de Texto e Atribuições (`Fundamentos.java`)**

```java
package cursojava;

public class Fundamentos {
    public static void main(String[] args) {
        // Declaração e inicialização direta na mesma linha
        String nome = "Bruss Loza";
        System.out.println(nome);

        // Declaração primeiro, atribuição de valor depois
        String nome1;
        nome1 = "Bruss Loza Carrasco";
        
        // Exibição com interpolação/concatenação de texto usando o operador '+'
        System.out.println("Nome: " + nome1);
    }
}

```

---

**Exemplo 4: Manipulação de Múltiplos Tipos de Dados (`FundamentosTipos.java`)**

```java
package cursojava;

public class FundamentosTipos {
    public static void main(String[] args) {
        // Declaração de variáveis de diferentes tipos
        String nome = "Bruss Loza";
        int idade = 19;
        char sexo = 'M';
        double temperatura = 30.5;
        boolean arCondicionado = false;

        // Impressão dos valores formatados no console
        System.out.println("Nome: " + nome);
        System.out.println("Idade: " + idade);
        System.out.println("Sexo: " + sexo);
        System.out.println("Temperatura: " + temperatura);
        System.out.println("Ar condicionado: " + arCondicionado);
    }
}

```

---

**Exemplo 5: Operadores Aritméticos, Atribuição e Incremento (`Operadores.java`)**

```java
package cursojava;

public class Operadores {
    public static void main(String[] args) {
        double i = 10;

        System.out.println("Operadores Aritméticos e Atribuições\n");
        System.out.println("Exemplos:\n");

        System.out.println("i = " + i); // Exibe o valor inicial da variável
        
        // Operações aritméticas diretamente no print (com parênteses para prioridade)
        System.out.println(i + " + 5 | i = " + (i + 5)); // Soma (15.0)
        System.out.println(i + " - 5 | i = " + (i - 5)); // Subtração (5.0)
        System.out.println(i + " * 5 | i = " + (i * 5)); // Multiplicação (50.0)
        System.out.println(i + " / 5 | i = " + (i / 5)); // Divisão (2.0)
        System.out.println(i + " % 5 | i = " + (i % 5)); // Módulo / Resto da divisão (0.0)
        
        System.out.println("------------------------");

        // Operadores de atribuição cumulativa (modificam o valor de i)
        System.out.println(i + " += 5 | i = " + (i += 5)); // i passa a ser 15.0
        System.out.println(i + " -= 5 | i = " + (i -= 5)); // i passa a ser 10.0
        System.out.println(i + " *= 5 | i = " + (i *= 5)); // i passa a ser 50.0
        System.out.println(i + " /= 5 | i = " + (i /= 5)); // i passa a ser 10.0

        System.out.println("------------------------");

        // Operadores de incremento e decremento unitário
        i++; // Incrementa 1 unidade (i = i + 1) -> i passa a ser 11.0
        System.out.println("i++ | " + i);

        i--; // Decrementa 1 unidade (i = i - 1) -> i volta a ser 10.0
        System.out.println("i-- | " + i);
    }
}

```

---

**Desmontando o Código**

Vamos entender por dentro como funciona o esqueleto básico do Java, desmontando a estrutura do `Hello World!`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}

```

1. **`public class Hello`**:
* **`public`**: Modificador de acesso. Significa que esta classe é visível e pode ser acessada por qualquer outra parte do programa.
* **`class`**: Palavra-chave obrigatória para definir uma classe. Tudo no Java deve estar dentro de uma classe.
* **`Hello`**: O nome da classe. **Regra de Ouro:** O nome da classe `public` deve ser **rigorosamente idêntico** ao nome do arquivo (exemplo: `Hello.java`). Se mudar a letra maiúscula ou minúscula, o código não compila.


2. **`public static void main(String[] args)`**:
* Esta linha é o **ponto de entrada (entry point)** da aplicação. É por aqui que a JVM começa a ler e executar o programa.
* **`public`**: Permite que a JVM acesse o método externamente para rodar o programa.
* **`static`**: Permite que a JVM execute o método `main` sem precisar criar uma instância (objeto) da classe na memória.
* **`void`**: Indica o tipo de retorno. Significa que esse método executa suas instruções e **não devolve nenhum valor** no final.
* **`main`**: Nome padronizado do método principal reconhecido pelo Java.
* **`String[] args`**: Parâmetro que permite receber argumentos via linha de comando no terminal em forma de um vetor (Array) de palavras (`String`).


3. **`System.out.println("Hello World!");`**:
* **`System`**: Uma classe nativa do Java que fornece acesso a recursos do sistema.
* **`out`**: O objeto de saída padrão (o console/terminal).
* **`println`**: Método (*print line*) que imprime o texto informado entre aspas na tela e pula automaticamente para a próxima linha.
* **`;` (Ponto e Vírgula)**: Obrigatório ao final de cada instrução Java. Se esquecer, gera erro de sintaxe.



---

**Passo a Passo**

**Passo a Passo 1: Compilando e Executando Java Manualmente (Terminal / VS Code)**

Para fixar como o Java funciona por baixo dos panos sem a "mágica" das IDEs, fiz o processo completo pelo terminal:

1. **Criar a pasta do projeto e abrir o VS Code:**
* Motivo: Organizar os arquivos de código em um diretório limpo.


2. **Criar o arquivo `Hello.java`:**
* Motivo: O arquivo de código-fonte precisa obrigatoriamente ter a extensão `.java` e o mesmo nome exato da classe interna.


3. **Escrever o código estruturado e salvar.**
4. **Abrir o Terminal (`Ctrl + J` no VS Code ou Prompt de Comando):**
* Motivo: Executar os comandos do JDK.


5. **Listar o conteúdo da pasta com o comando `dir` (Windows) ou `ls` (Linux/Mac):**
* Motivo: Confirmar que o arquivo `Hello.java` está presente no diretório atual.


6. **Compilar o arquivo digitando `javac Hello.java`:**
* O que acontece: O compilador do Java lê o código humano (`.java`), verifica se há erros de sintaxe e cria o arquivo compilado em bytecode chamado `Hello.class`.


7. **Digitar `dir` novamente:**
* O que acontece: Agora observo que existem dois arquivos na pasta: `Hello.java` (código-fonte) e `Hello.class` (bytecode gerado).


8. **Executar a aplicação digitando `java Hello`:**
* O que acontece: A JVM é chamada, lê o bytecode `Hello.class` e executa o método `main`.
* **Atenção:** No comando `java`, **não** adicionamos a extensão `.class`, apenas o nome da classe.

---

**Passo a Passo 2: Criando um Projeto Java do Zero no Eclipse**

1. **Abrir o Eclipse e fechar a tela de Welcome.**
2. **Ajustar a perspectiva de trabalho:**
* Ir em `Window` ➔ `Perspective` ➔ `Open Perspective` ➔ `Java`.
* Motivo: Organizar os painéis do Eclipse com o layout ideal para desenvolvimento Java.


3. **Criar o Projeto:**
* Ir em `File` ➔ `New` ➔ `Java Project` (ou clicar em *Create a Java Project* na aba esquerda).
* Definir o nome do projeto (ex: `CursoJava`).
* **Atenção/Cuidados:** Nomes de projetos não devem conter espaços. Desmarcar a opção *Create module-info.java file* para evitar complicações com módulos em projetos simples. Clicar em *Finish*.


4. **Criar um Pacote (Package):**
* Clicar com o botão direito na pasta `src` ➔ `New` ➔ `Package`.
* Nomear o pacote (ex: `cursojava`).
* Motivo: Pacotes servem para organizar as classes em pastas e evitar conflitos de nomes no projeto. Convenção: usar sempre letras minúsculas.


5. **Criar a Classe:**
* Clicar com o botão direito no pacote criado ➔ `New` ➔ `Class`.
* Nomear a classe (ex: `Hello`).
* Marcar a opção `public static void main(String[] args)` e `Generate comments`.
* Clicar em *Finish*.


6. **Executar o Código:**
* Clicar no botão verde de **Play** (ou pressionar `Ctrl + F11`). O resultado aparecerá na aba *Console* na parte inferior da tela.

---

## Tabelas Comparativas

**Tipos de Operadores em Java**

| Categoria | Operadores | Função Principal | Exemplo |
| --- | --- | --- | --- |
| **Aritméticos** | `+`, `-`, `*`, `/`, `%` | Realizar cálculos matemáticos básicos. | `i + 5` (Soma) / `i % 2` (Resto da divisão) |
| **Atribuição Combinada** | `+=`, `-=`, `*=`, `/=` | Executa a operação e atualiza o valor da própria variável. | `i += 5` (Equivale a `i = i + 5`) |
| **Incremento/Decremento** | `++`, `--` | Adiciona ou subtrai exatamente 1 unidade da variável. | `i++` (Equivale a `i = i + 1`) |
| **Comparativos** | `>`, `>=`, `<`, `<=`, `==`, `!=` | Compara dois valores e retorna um resultado booleano (`true`/`false`). | `idade >= 18` / `x == y` |
| **Lógicos** | `&&`, `||`, `!` | Combina ou inverte condições booleanas. | `(idade >= 18) && (temCNH == true)` |

---

**Tabela Verdade dos Operadores Lógicos (`&&`, `||`, `!`)**

Os operadores lógicos servem para tomar decisões baseadas em múltiplas condições:

* **AND (`&&`) — "E":** Retorna `true` **apenas se AMBAS** as condições forem verdadeiras.
* **OR (`||`) — "OU":** Retorna `true` se **PELO MENOS UMA** das condições for verdadeira.
* **NOT (`!`) — "NÃO":** **Inverte** o valor booleano (o que é `true` vira `false`, o que é `false` vira `true`).

| Condição 1 | Condição 2 | AND (`&&`) | OR (`||`) | NOT Entrada 1 (`!`) |

| ---------- | --------- | ----------- | ---------- | ------------ |

| `false` | `false` | **`false`** | **`false`** | **`true`** |

| `false` | `true` | **`false`** | **`true`** | **`true`** |

| `true` | `false` | **`false`** | **`true`** | **`false`** |

| `true` | `true` | **`true`** | **`true`** | **`false`** |

---

## Erros Comuns e Cuidados

**Aglutinação de Palavras Reservadas (Erro de Digitação)**

Acontece quando esquecemos de dar espaço entre os comandos. O Java não consegue interpretar as palavras juntas.

```java
// ❌ Incorreto (Erro de compilação):
publicclass Operadores {
    publicstaticvoid main(String[] args) { ... }
}

// ✅ Correto:
public class Operadores {
    public static void main(String[] args) { ... }
}

```

---

**Confusão entre Aspas Duplas e Aspas Simples**

* **Aspas Duplas (`" "`):** Usadas exclusivamente para cadeias de caracteres (`String`).
* **Aspas Simples (`' '`):** Usadas exclusivamente para um único caractere primitivo (`char`).

```java
// ❌ Incorreto:
char sexo = "M";   // Tentar colocar String em char gera erro
String nome = 'Bruss'; // Tentar colocar aspas simples em String gera erro

// ✅ Correto:
char sexo = 'M';
String nome = "Bruss";

```

---

**Divergência de Nomes de Arquivo e Classe**

Se o seu arquivo se chama `Hello.java`, a classe pública dentro dele **deve** ser `public class Hello`.

```java
// Se o arquivo salvo no disco for "Hello.java":

// ❌ Incorreto:
public class HelloWorld { ... } // Erro: Nome da classe difere do arquivo

// ✅ Correto:
public class Hello { ... }

```

---

## Conteúdo Complementar e Aprofundamento

**A Diferença entre JDK, JRE e JVM (Visão Completa)**

Para nunca mais confundir os componentes do Java, vale a pena entender a relação de "bonecas russas" que existe entre eles:

* **JVM (Java Virtual Machine):** É o motor. Apenas executa o bytecode.
* **JRE (Java Runtime Environment):** É o ambiente de execução para o **usuário final**. Contém a JVM + as bibliotecas padrão do Java necessárias para rodar sistemas. *(Se o usuário só quer rodar um programa em Java, ele precisa apenas da JRE).*
* **JDK (Java Development Kit):** É o pacote do **desenvolvedor**. Contém a JRE + Ferramentas de Desenvolvimento (como o compilador `javac`, depuradores e documentadores).

$$\text{JDK} = \text{JRE} + \text{Ferramentas de Desenvolvimento (javac)}$$

$$\text{JRE} = \text{JVM} + \text{Bibliotecas Padrão (Java API)}$$

---

**Resumo Relâmpago**

1. O Java foi criado nos anos 90 pela Sun Microsystems e atualmente pertence à Oracle.
2. Seu grande diferencial é o slogan WORA: *"Write Once, Run Anywhere"* (portabilidade total).
3. A JVM (Java Virtual Machine) é quem lê o Bytecode universal (`.class`) e o traduz para o sistema operacional.
4. O código-fonte (`.java`) é transformado em Bytecode (`.class`) pelo compilador `javac`.
5. Para desenvolver em Java precisamos do JDK (que traz o `javac` e a JVM) e de uma IDE (como Eclipse).
6. Toda aplicação Java inicia sua execução obrigatoriamente a partir do método `public static void main(String[] args)`.
7. O Java é fortemente tipado: todas as variáveis precisam ter seu tipo declarado antes de serem usadas.
8. Os tipos primitivos incluem inteiros (`int`, `byte`, `short`, `long`), decimais (`double`, `float`), lógicos (`boolean`) e caracteres (`char`).
9. `String` não é um tipo primitivo, mas sim uma classe que representa uma cadeia de caracteres (texto).
10. Operadores de atribuição cumulativa (`+=`, `-=`) e de incremento (`++`, `--`) modificam diretamente o valor armazenado na variável.

---

## Guia Rápido de Memorização

**Comandos do Terminal**

* `javac Arquivo.java` ➔ Compila o código-fonte humano e gera o bytecode `Arquivo.class`.
* `java Arquivo` ➔ Executa a classe no ambiente da JVM (sem a extensão `.class`).

**Convenções de Nomenclatura**

* **Classes:** `PascalCase` (primeira letra de cada palavra maiúscula, ex: `MinhaClasse`).
* **Variáveis e Métodos:** `camelCase` (primeira letra minúscula, próximas palavras maiúsculas, ex: `meuNome`).
* **Pacotes:** `lowercase` (tudo minúsculo, sem acentos, ex: `meupacote`).

**Atribuições e Incremento**

* `i = i + 1` ➔ `i += 1` ➔ `i++` (Aumenta 1 unidade)
* `i = i - 1` ➔ `i -= 1` ➔ `i--` (Diminui 1 unidade)
* `i = i * 5` ➔ `i *= 5` (Multiplica o valor atual por 5)

---

# Estruturas de Controle (Condicionais e Laços de Repetição) e Exercícios Práticos em Java

---

**Visão Geral**

Nesta aula, avancei nos fundamentos do Java aprendendo a controlar o fluxo de execução dos programas através de **Estruturas Condicionais** e **Laços de Repetição (Loops)**, além de aplicar tudo isso em exercícios práticos do mundo real.

Até agora, meus códigos executavam de forma estritamente sequencial (linha após linha, de cima para baixo). Com as estruturas de controle, meus programas ganham "inteligência" para:

1. **Tomar decisões:** Executar determinados blocos de código apenas se uma condição for verdadeira (`if`, `else-if`, `else`, `switch-case`).
2. **Repetir tarefas:** Executar um mesmo bloco de código várias vezes enquanto uma condição for atendida (`for`, `while`, `do-while`), sem precisar duplicar linhas de código.

Também fiz exercícios práticos focados em lógica de programação: conversão de unidades de temperatura (Fahrenheit para Celsius), cálculo de viabilidade de combustível (Álcool vs. Gasolina) e cálculo de Índice de Massa Corporal (IMC) com formatação de saída.

---

**Entendendo o Conceito**

## Estruturas Condicionais (Decisão)

Servem para mudar o caminho que o programa vai seguir com base em testes lógicos.

> **Analogia da Estrada:**

Imagine que você está dirigindo em uma rodovia. Chegando a uma bifurcação, existe uma placa: *"Se a sua carteira for categoria B, dobre à direita; caso contrário, siga em frente"*. A estrutura condicional faz exatamente essa checagem antes de decidir qual caminho o programa deve tomar.

## Laços de Repetição (Iteração)

Servem para automatizar processos repetitivos.

> **Analogia da Corrida:**

Imagine um atleta correndo em uma pista circular. O treinador diz: *"Dê 10 voltas na pista"*. O atleta corre a primeira volta, conta 1, corre a segunda, conta 2... até chegar na 10ª volta e parar. O laço `for` funciona exatamente assim quando sabemos o número exato de repetições. Já o laço `while` seria como: *"Continue correndo enquanto você não estiver cansado"*.

---

# Conceitos Fundamentais

**Condicionais**

* **`if` (Se):** Avalia uma expressão booleana. Se for `true`, executa o bloco interno.
* **`else if` (Senão se):** Avalia uma nova condição caso o `if` anterior tenha sido `false`. Permite testar múltiplas opções em sequência.
* **`else` (Senão):** Bloco executado como "recurso final" quando nenhuma das condições anteriores for verdadeira.
* **`switch-case`:** Estrutura de escolha múltipla ideal para testar o valor exato de uma única variável (como menus de opções). Utiliza o comando `break` para interromper a execução e não invadir o caso seguinte, e o `default` para tratar opções inválidas.

**Laços de Repetição**

* **`for`:** Ideal quando sabemos previamente **quantas vezes** o bloco deve ser repetido. Possui três partes na sua declaração: `(inicialização; condição_de_parada; incremento)`.
* **`while` (Enquanto):** Testa a condição **antes** de executar o bloco. Se a condição for falsa logo de início, o bloco **nunca** é executado.
* **`do-while` (Faça... Enquanto):** Executa o bloco de código **pelo menos uma vez** e só depois testa a condição no final. É perfeito para menus interativos ou situações onde a primeira execução é obrigatória.

---

### Código / Exemplos Práticos

**Exemplo 1: Estruturas Condicionais (`Condicional.java`)**

```java
package cursojava;

public class Condicional {
    public static void main(String[] args) {
        char sexo = 'M';
        int idade = 19;

        System.out.println("Estrutura de Controle Condicional\n");

        // Exemplo 1: Uso do if simples
        System.out.println("Exemplo 1: uso do if");
        if (sexo == 'M') {
            System.out.println("Alistamento militar obrigatório!");
        }

        System.out.println("\nExemplo 2: uso do if-else");
        if (idade < 18) {
            System.out.println("Você é menor de idade!");
        } else {
            System.out.println("Você é maior de idade");
        }

        System.out.println("\nExemplo 3: uso do else-if");
        if (idade < 16) {
            System.out.println("Proibido votar!");
        } else if (idade >= 18 && idade <= 70) {
            System.out.println("Obrigatório votar!");
        } else {
            System.out.println("Voto facultativo!");
        }

        System.out.println("\nExemplo 4: uso do Switch case");
        System.out.println("1 - Cadastro de clientes");
        System.out.println("2 - Cadastro de usuários");
        System.out.println("3 - Relatórios");
        
        int opcao = 1;
        switch (opcao) {
            case 1:
                System.out.println("Clientes");
                break;
            case 2:
                System.out.println("Usuários");
                break;
            case 3:
                System.out.println("Relatórios");
                break;
            default:
                System.out.println("Opção inválida!");
                break;
        }
    }
}

```

---

**Exemplo 2: Laços de Repetição (`LacoRepeticao.java`)**

```java
package cursojava;

public class LacoRepeticao {
    public static void main(String[] args) {
        System.out.println("Estrutura de Repetição");
        
        // Uso do FOR - Decremento
        System.out.println("Uso do FOR (Contagem regressiva / Repetição)");
        for (int i = 10; i > 0; i--) {
            System.out.println("Hello, Bruss");
        }

        // Uso do FOR - Contagem progressiva
        System.out.println("\nContagem de 0 até 10");
        for (int j = 0; j <= 10; j++) {
            System.out.println(j);
        }

        // Uso do FOR Encadeado - Tabuada Completa (0 a 10)
        System.out.println("\nTabuada");
        for (int tab = 0; tab <= 10; tab++) {
            System.out.println("");
            for (int valor = 0; valor <= 10; valor++) {
                System.out.println(tab + " x " + valor + " = " + (tab * valor));
            }
        }

        // Uso do WHILE
        System.out.println("\nExemplo 2: Uso do WHILE");
        int cont = 1;
        while (cont <= 10) {
            System.out.println(cont);
            cont++; // Incremento fundamental para evitar loop infinito
        }

        // Uso do DO-WHILE
        System.out.println("\nExemplo 3: Uso do DO-WHILE");
        char novoJogo = 'n';
        do {
            System.out.println("Deseja jogar novamente [s/n]?");
            novoJogo = 'n';
        } while (novoJogo == 's');
        System.out.println("Game Over");

        System.out.println("");
        String sinal = "verde";
        do {
            System.out.println("O sinal está " + sinal);
            sinal = "vermelho";
        } while (sinal.equals("verde")); // Uso de .equals() para comparar Strings
        System.out.println("O sinal mudou. Pare!");
    }
}

```

---

**Exemplo 3: Exercícios Práticos Resolvidos (`Atividades.java`)**

```java
package aula02;

public class Atividades {
    public static void main(String[] args) {
        /*
         * ATIVIDADE 1: Conversão de Fahrenheit para Celsius
         * Fórmula: C = (5 * (F - 32)) / 9
         */
        System.out.println("Atividade 1");
        System.out.println("Conversão de Fahrenheit para Celsius\n");
        
        double f = 100.0;
        double c = (5 * (f - 32)) / 9;
        
        System.out.println("Temperatura em Fahrenheit: " + f);
        // Formatação com printf: %.2f limita a duas casas decimais e %n pula linha
        System.out.printf("Temperatura em Celsius: %.2f%n", c);

        /*
         * ATIVIDADE 2: Calculadora Flex (Álcool vs. Gasolina)
         * Regra: Álcool é vantajoso se custar até 70% (0.70) do preço da gasolina.
         */
        System.out.println("\n----------------------------------------");
        System.out.println("Atividade 2");
        System.out.println("Qual é mais vantajoso: Álcool x Gasolina\n");
        
        double alcool = 3.50;  // Preço do litro do álcool
        double gasolina = 5.80; // Preço do litro da gasolina
        
        System.out.println("Preço do Álcool: R$ " + alcool);
        System.out.println("Preço da Gasolina: R$ " + gasolina);
        
        if (alcool < 0.7 * gasolina) {
            System.out.println("Resultado: O Álcool é mais vantajoso!");
        } else {
            System.out.println("Resultado: A Gasolina é mais vantajosa!");
        }

        /*
         * ATIVIDADE 3: Cálculo e Classificação de IMC
         * Fórmula: IMC = Peso / (Altura * Altura)
         */
        System.out.println("\n----------------------------------------");
        System.out.println("Atividade 3");
        System.out.println("Calcular valor IMC\n");
        
        double peso = 75.0;
        double altura = 1.75;
        String classificacao;
        
        double imc = peso / (altura * altura);

        if (imc < 18.5) {
            classificacao = "Abaixo do peso";
        } else if (imc <= 24.9) {
            classificacao = "Peso ideal";
        } else if (imc <= 29.9) {
            classificacao = "Levemente acima do peso";
        } else if (imc <= 34.9) {
            classificacao = "Obesidade grau I";
        } else if (imc <= 39.9) {
            classificacao = "Obesidade grau II (severa)";
        } else {
            classificacao = "Obesidade grau III (mórbida)";
        }

        System.out.println("Peso: " + peso + " kg");
        System.out.println("Altura: " + altura + " m");
        System.out.printf("IMC: %.2f%n", imc);
        System.out.println("Classificação: " + classificacao);
    }
}

```

---

**Desmontando o Código**

**A. Desmontando a Tabuada com Laços Encadeados (`for` dentro de `for`)**

```java
for (int tab = 0; tab <= 10; tab++) {
    for (int valor = 0; valor <= 10; valor++) {
        System.out.println(tab + " x " + valor + " = " + (tab * valor));
    }
}

```

1. **Primeira linha (`for` externo):** Cria a variável `tab` começando em 0. Esse laço controla **qual tabuada** estamos calculando no momento (Tabuada do 0, do 1, do 2...).
2. **Segunda linha (`for` interno):** Cria a variável `valor` começando em 0. Para **CADA** rodada do laço externo, o laço interno executa **todas as suas 11 repetições** (de 0 até 10).
3. **Terceira linha (`println`):** Imprime a multiplicação do número da tabuada atual pelo valor do multiplicador.
4. **Fluxo:** `tab=0` roda `valor` de 0 a 10 ➔ Termina o interno ➔ `tab` vira 1 ➔ `valor` roda de 0 a 10 novamente... e assim sucessivamente até `tab=10`.

---

**Desmontando a Saída Formatada (`System.out.printf`)**

```java
System.out.printf("Temperatura em Celsius: %.2f%n", c);

```

1. **`System.out.printf`**: O `f` vem de *formatted* (formatado). Permite estruturar textos com marcadores de posição para variáveis.
2. **`%.2f`**: É um **especificador de formato**:
* `%`: Indica onde a variável será inserida.
* `.2`: Determina o número exato de casas decimais após a vírgula (arredondando o valor se necessário).
* `f`: Significa que o dado recebido é um número de ponto flutuante (`float` ou `double`).


3. **`%n`**: Especificador universal para quebra de linha (equivalente ao `\n`, mas garantido de funcionar em qualquer sistema operacional).
4. **`, c`**: Passa a variável `c` cujo valor preencherá o marcador `%.2f`.

---

**Passo a Passo**

**Como Estruturar uma Cadeia de Decisão Encadeada (`if / else if / else`)**

Ao resolver o problema do cálculo do IMC, segui estes passos de raciocínio lógico:

1. **Entrada de Dados e Cálculo Base:**
* Armazenar peso e altura em variáveis do tipo `double`.
* Calcular o IMC primeiro: $IMC = \frac{\text{peso}}{\text{altura}^2}$.


2. **Organização da Lógica por Faixas Crescentes:**
* Começar do menor valor limite de corte (< 18.5).
* Como o `else if` só é avaliado se a condição anterior for falsa, não preciso testar se `imc >= 18.5 && imc <= 24.9`. Basta colocar `else if (imc <= 24.9)`!
* Motivo: Se o fluxo chegou no primeiro `else if`, é **garantido** que o IMC já é maior ou igual a 18.5. Isso simplifica o código e reduz erros.


3. **Fechamento Genérico com `else`:**
* O último caso (caso o IMC seja maior que 39.9) não precisa de um teste `else if (imc > 39.9)`. Usamos apenas o `else`, pois se o valor não caiu em nenhuma faixa anterior, ele só pode ser Obesidade III.



---

# Tabelas Comparativas

**Comparativo das Estruturas de Repetição em Java**

| Estrutura | Momento do Teste Condicional | Mínimo de Execuções | Quando Utilizar? |
| --- | --- | --- | --- |
| **`for`** | No início (antes de entrar no bloco) | 0 vezes | Quando você **sabe exatamente o número de repetições** prévio (ex: de 1 a 10). |
| **`while`** | No início (antes de entrar no bloco) | 0 vezes | Quando você **não sabe quantas vezes** o bloco rodará e a execução depende de uma condição. |
| **`do-while`** | No final (após executar o bloco) | **1 vez** | Quando o código precisa ser executado **obrigatoriamente ao menos uma vez** antes da checagem. |

---

**`if-else` vs. `switch-case`**

| Recurso | `if-else` | `switch-case` |
| --- | --- | --- |
| **Tipo de Avaliação** | Aceita intervalos, expressões complexas e operadores lógicos (`>`, `<`, `&&`, ` |  |
| **Tipos Suportados** | Todos os tipos (booleanos, números, textos, objetos). | Inteiros (`byte`, `short`, `int`), `char`, `String` e Enums. |
| **Readabilidade** | Pode ficar poluído se houver muitos `else if` aninhados. | Extremamente limpo e organizado para menus e seleções de opções. |

---

## Erros Comuns e Cuidados

**Esquecer o `break` no `switch-case` (Efeito Fall-Through)**

Se esquecer a palavra `break` ao final de um `case`, o Java continuará executando **todos os cases seguintes** de forma ininterrupta até encontrar um `break` ou o fim do bloco!

```java
// ❌ INCORRETO (Efeito Colateral):
switch (opcao) {
    case 1:
        System.out.println("Clientes"); // Esqueceu o break!
    case 2:
        System.out.println("Usuários"); // Essa linha TAMBÉM será executada se opcao == 1
        break;
}

// ✅ CORRETO:
switch (opcao) {
    case 1:
        System.out.println("Clientes");
        break; // Interrompe o switch imediatamente
    case 2:
        System.out.println("Usuários");
        break;
}

```

---

**Comparar Strings com o Operador `==` em vez de `.equals()`**

Em Java, usar `==` para comparar textos (`String`) compara a **referência de memória** dos objetos, e não o conteúdo do texto em si. Isso pode gerar erros difíceis de encontrar.

```java
String sinal = "verde";

// ❌ NÃO RECOMENDADO (Pode falhar dependendo de como a String foi criada na memória):
while (sinal == "verde") { ... }

// ✅ CORRETO E SEGURO (Compara o CONTEÚDO do texto):
while (sinal.equals("verde")) { ... }

```

---

**Escrever Laços Infinitos no `while`**

Esquecer de atualizar/incrementar a variável de controle dentro do corpo do `while` fará com que o teste condicional seja sempre verdadeiro, travando a aplicação ou consumindo 100% da CPU.

```java
int cont = 1;

// ❌ INCORRETO (Loop Infinito):
while (cont <= 10) {
    System.out.println(cont); // A variável 'cont' nunca muda, o loop rodará para sempre!
}

// ✅ CORRETO:
while (cont <= 10) {
    System.out.println(cont);
    cont++; // Garante que em algum momento cont será 11 e o loop encerrará
}

```

---

## Conteúdo Complementar e Aprofundamento

**Aprofundando a Formatação com `System.out.printf()`**

O uso do `printf` é essencial quando precisamos exibir valores financeiros ou medições científicas sem que o Java exiba dízimas infinitas (como `21.11111111111111` no cálculo do Celsius).

**Principais Especificadores de Formato em Java:**

* **`%s`**: Substitui por textos (`String`).
* **`%d`**: Substitui por números inteiros (`byte`, `short`, `int`, `long`).
* **`%f`**: Substitui por números decimais (`float`, `double`).
* **`%.2f`**: Substitui por número decimal formatado com **2 casas após a vírgula**.
* **`%.1f`**: Substitui por número decimal formatado com **1 casa após a vírgula**.
* **`%n`**: Insere uma quebra de linha independente do sistema operacional (Windows/Linux/Mac).

**Exemplo prático combinado:**

```java
String produto = "Caneta";
int quantidade = 5;
double preco = 2.508;

System.out.printf("Item: %s | Qtd: %d | Preço Un: R$ %.2f%n", produto, quantidade, preco);
// Saída no console: Item: Caneta | Qtd: 5 | Preço Un: R$ 2,51

```

---

**Resumo Relâmpago**

1. Estruturas de controle alteram o fluxo sequencial básico de execução de um programa.
2. A condicional `if` testa uma expressão booleana e executa um bloco se o resultado for verdadeiro.
3. O `else if` permite testar múltiplas condições em sequência e o `else` captura todos os casos restantes.
4. O `switch-case` é ideal para testar valores exatos de uma variável e exige o `break` em cada caso.
5. O laço `for` é recomendado para repetições com número de iterações previamente definido.
6. O laço `while` testa a condição no início e pode rodar 0 ou mais vezes.
7. O laço `do-while` executa o bloco obrigatoriamente 1 vez antes de testar a condição no final.
8. Sempre use `.equals()` em vez de `==` para comparar o conteúdo de variáveis do tipo `String`.
9. Um laço `while` exige a atualização interna da variável de controle para evitar loops infinitos.
10. O método `System.out.printf()` com o marcador `%.2f` arredonda e limita números decimais no console.

---

## Guia Rápido de Memorização

**Estruturas Condicionais**

```java
// Se / Senão se / Senão
if (condicao1) { ... } 
else if (condicao2) { ... } 
else { ... }

// Escolha Múltipla
switch (variavel) {
    case valor1: ... break;
    default: ... break;
}

```

**Laços de Repetição**

```java
// FOR (Início; Fim; Passo)
for (int i = 0; i < 10; i++) { ... }

// WHILE (Checa no Início)
while (condicao) { ... incremento; }

// DO-WHILE (Checa no Fim - Roda ao menos 1x)
do { ... incremento; } while (condicao);

```

---

# Introdução à Programação Orientada a Objetos (POO): Abstração, Classes e Objetos em Java

---

**Visão Geral**

Nesta aula, iniciei a transição da Programação Estruturada para a **Programação Orientada a Objetos (POO)**.

A POO é um paradigma de programação que revolucioneu a forma como criamos softwares, pois nos permite modelar programas de forma muito mais próxima da vida real. Em vez de pensar apenas em funções e sequências de comandos isolados, passamos a estruturar o sistema em **objetos** que possuem características (dados) e comportamentos (ações).

## Os 4 Pilares da POO

Toda a base da orientação a objetos se sustenta em quatro pilares fundamentais:

1. **Abstração** (Foco da aula de hoje)


2. **Encapsulamento**

3. **Herança**

4. **Polimorfismo**


**Vantagens de utilizar a POO**

* **Aproximação do Mundo Real:** Facilita a tradução de problemas do cotidiano para a lógica de código.


* **Reutilização de Código:** Evita a necessidade de reescrever a mesma lógica várias vezes.

* **Organização e Modularidade:** Cada parte do sistema tem uma responsabilidade bem definida, facilitando a manutenção e a detecção de erros.

* **Escalabilidade:** Permite criar projetos grandes e complexos com estrutura limpa e sustentável.

---

**Entendendo o Conceito**

## A Abstração e o Conceito de Classe vs. Objeto

A **Abstração** consiste em isolar do mundo real apenas as características e comportamentos essenciais para o nosso sistema, ignorando detalhes irrelevantes.

Para aplicar a abstração no Java, usamos duas estruturas chave:

* **Classe:** É o **modelo** (blueprint/planta baixa). Ela não é o objeto em si, mas sim a instrução de como um objeto deve ser criado.


* **Objeto:** É a **instância** (a concretização) criada a partir do modelo da classe.



```
+-----------------------------------+
|         CLASSE (Modelo)           |  <--- Define os atributos (dados) e métodos (ações)
|        public class Carro         |
+-----------------------------------+
                  |
                  |  Instanciação (operador 'new')
                  v
+-----------------------------------+      +-----------------------------------+
|        OBJETO 1 (Instância)       |      |        OBJETO 2 (Instância)       |
|    ferrari (cor: Roxo, ano: 2026) |      |    fusca (cor: Amarelo, ano: 1967) |
+-----------------------------------+      +-----------------------------------+

```

> **Analogia da Patente do LEGO:**

Imagine o desenho técnico ou a patente de fabricação de um bloco de LEGO. Essa planta descreve exatamente as dimensões do bloco e como os pinos se encaixam, mas você não pode brincar com a planta em si. A planta é a **Classe**. Quando a fábrica injeta plástico no molde e produz a peça física amarela ou vermelha, cada pecinha gerada é um **Objeto**.

---

## Conceitos Fundamentais

**Atributos (Características / Variáveis)**

São as propriedades que definem o estado de um objeto. Dentro da classe, são representados por variáveis.

* Exemplo na classe `Carro`: `int ano;`, `String cor;`.


**Métodos (Comportamentos / Ações)**

São as funções associadas à classe que definem o que o objeto pode fazer.

* Exemplo na classe `Carro`: `ligar()`, `desligar()`, `acelerar()`.

**Instanciação (`new`)**

É o ato de criar um objeto real na memória RAM a partir da classe modelo. Utilizamos a palavra reservada `new`.

---

### Código / Exemplos Práticos

**Exemplo 1: Criando a Classe Modelo (`Carro.java`)**

```java
package aula03poo;

/**
 * Classe modelo que abstrai as características e ações de um carro.
 * 
 * @author Bruss Loza
 */
public class Carro {
    
    // Atributos (Variáveis da classe)
    int ano;
    String cor;

    // Métodos (Ações que o carro pode realizar)
    void ligar() {
        System.out.println("Engine ON..........");
    }

    void desligar() {
        System.out.println("Engine OFF.........");
    }

    void acelerar() {
        System.out.println("Vrummmmm...........");
    }
}

```

---

**Exemplo 2: Instanciando um Objeto Ferrari** (`Ferrari.java`)

```java
package aula03poo;

public class Ferrari {
    public static void main(String[] args) {
        // Instanciação do objeto 'ferrari' baseado na classe Carro
        Carro ferrari = new Carro();

        // Atribuindo valores aos atributos do objeto
        ferrari.ano = 2026;
        ferrari.cor = "Roxo";

        // Exibindo os atributos
        System.out.println("Carro Ferrari");
        System.out.println("Ano: " + ferrari.ano);
        System.out.println("Cor: " + ferrari.cor);

        // Executando os métodos do objeto
        ferrari.ligar();
        ferrari.acelerar();
    }
}

```

---

**Exemplo 3: Instanciando um Objeto Fusca (`Fusca.java`)**

```java
package aula03poo;

public class Fusca {
    public static void main(String[] args) {
        // Instanciação de outro objeto 'fusca' independente a partir da mesma classe Carro
        Carro fusca = new Carro();

        // Atribuindo valores específicos para este objeto
        fusca.ano = 1967;
        fusca.cor = "Amarelo";

        // Exibindo atributos e executando ações
        System.out.println("Carro Fusca");
        System.out.println("Ano: " + fusca.ano);
        System.out.println("Cor: " + fusca.cor);

        fusca.ligar();
        fusca.acelerar();
        fusca.desligar();
    }
}

```

---

**Exemplo 4: Modelando Elementos do Minecraft (`Minecraft.java` e `Steve.java`)**

**Classe Modelo (`Minecraft.java`):**

```java
package aula03poo;

/**
 * Classe modelo que representa um bloco/mecanismo do jogo Minecraft.
 */
public class Minecraft {
    
    // Atributos do elemento
    int resistencia;
    String textura;

    // Ações que podem ser executadas
    void construir() {
        System.out.println("Construindo.......");
    }

    void minerar() {
        System.out.println("Minerando........");
    }

    void craftar() {
        System.out.println("Criando o item...");
    }
}

```

**Classe Principal de Execução (`Steve.java`):**

```java
package aula03poo;

public class Steve {
    public static void main(String[] args) {
        // Instanciando o objeto 'steve' a partir da classe Minecraft
        Minecraft steve = new Minecraft();

        // Definindo as propriedades
        steve.resistencia = 1000000;
        steve.textura = "Cúbica";

        System.out.println("Personagem: Steve");
        System.out.println("Resistência: " + steve.resistencia);
        System.out.println("Textura: " + steve.textura);

        // Chamando as ações
        steve.construir();
        steve.minerar();
        steve.craftar();
    }
}

```

---

**Desmontando o Código**

Analisando a linha de criação de um objeto para entender como o Java opera na memória:

```java
Carro ferrari = new Carro();

```

1. **`Carro` (Tipo de Referência):** Informa ao Java que a variável `ferrari` será utilizada para fazer referência a um objeto criado a partir da classe `Carro`.
2. **`ferrari` (Nome do Objeto):** É a variável que guarda o endereço de memória onde o objeto real foi alocado.
3. **`=` (Atribuição):** Associa a variável ao objeto recém-criado na memória.
4. **`new` (Operador de Instanciação):** Comando crucial que solicita ao Java que reserve um espaço na memória RAM (**Heap**) para construir a nova estrutura.
5. **`Carro()` (Construtor):** Método especial que executa a inicialização do novo objeto.

Para acessar ou modificar os dados do objeto instanciado, utilizamos o **operador ponto (`.`)**:

* `ferrari.ano = 2026;` ➔ Acessa a variável de instância `ano` do objeto `ferrari` e atribui o valor 2026.
* `ferrari.ligar();` ➔ Executa o método `ligar()` pertencente exclusivamente ao objeto `ferrari`.

---

**Passo a Passo**

**Como Criar e Utilizar uma Estrutura Orientada a Objetos em Java**

1. **Passo 1: Criar o Pacote Dedicado:**
* Crie um pacote (ex: `aula03poo`) para agrupar as classes relacionadas.

2. **Passo 2: Criar a Classe Modelo (Blueprint):**
* Crie uma classe simples **sem o método `main**` (ex: `Carro`).
* Declare os atributos (variáveis de instância).

* Escreva os métodos com as ações que essa entidade poderá realizar.

3. **Passo 3: Criar a Classe Executável:**
* Crie uma nova classe contendo a opção `public static void main(String[] args)`.

4. **Passo 4: Instanciar e Usar:**
* Crie o objeto com a sintaxe `NomeDaClasse nomeDoObjeto = new NomeDaClasse();`.

* Manipule os valores e invoque os métodos usando `nomeDoObjeto.atributo` e `nomeDoObjeto.metodo()`.

---

## Tabelas Comparativas

**Classe vs. Objeto**

| Característica | Classe | Objeto |
| --- | --- | --- |
| **Definição** | Modelo / Planta baixa / Blueprint. | Instância concreta do modelo na memória. |
| **Existência na Memória** | Existe apenas como definição estática de código. | Ocupa espaço real alocado na memória RAM. |
| **Quantidade** | É única por arquivo/projeto. | Podem ser criados **infinitos** objetos a partir de uma só classe. |
| **Exemplo** | `Carro`<br> | `ferrari`, `fusca`<br> |

---

**Atributo vs. Método**

| Característica | Atributo | Método |
| --- | --- | --- |
| **Representa** | O que o objeto **é** / tem (estado/característica). | O que o objeto **faz** (comportamento/ação). |
| **Estrutura no Código** | Variável declarada dentro da classe. | Bloco de código com parênteses `()`. |
| **Sintaxe de Chamada** | `objeto.atributo = valor;` | `objeto.metodo();` |
| **Exemplo** | `cor = "Roxo";`<br> | `acelerar();`<br> |

---

## Erros Comuns e Cuidados

**Não Respeitar as Convenções do Java (*PascalCase* e *camelCase*)**

Nomes de classes devem sempre iniciar com **letra maiúscula** usando o padrão *PascalCase*.

```java
// ❌ INCORRETO:
public class minecraft { ... }

// ✅ CORRETO:
public class Minecraft { ... }

```

---

**Tentar Executar uma Classe Modelo sem o Método `main`**

Se você tentar rodar a classe `Carro.java` diretamente no Eclipse, ele apresentará uma mensagem de erro informando que o método `main` não foi encontrado.

* **Cuidado:** Classes modelos **não** precisam de `main`. O `main` fica em uma classe executável à parte (como `Ferrari.java` ou `Fusca.java`).

---

**Tentar Acessar Membros de uma Classe sem Instanciá-la**

Variáveis e métodos de instância pertencem ao objeto, não à classe abstrata.

```java
// ❌ INCORRETO (Tentando usar direto da classe):
Carro.cor = "Vermelho"; 
Carro.acelerar();

// ✅ CORRETO (Criando o objeto com 'new' primeiro):
Carro meuCarro = new Carro();
meuCarro.cor = "Vermelho";
meuCarro.acelerar();

```

---

## Conteúdo Complementar e Aprofundamento

**Alocação de Memória no Java: A Memória *Stack* e a Memória *Heap***

Para entender a POO no nível do sistema operacional, precisamos saber como a JVM lida com as variáveis e objetos na memória RAM:

1. **Memória Stack (Pilha):** Armazena as chamadas de métodos e as variáveis locais/referências. Quando declaramos `Carro ferrari`, o ponteiro chamado `ferrari` fica salvo na memória **Stack**.
2. **Memória Heap (Monte):** É a região da memória onde os objetos reais vivem. Quando executamos `new Carro()`, a JVM aloca espaço na **Heap** para guardar todos os atributos daquele objeto específico.

```
       [ MEMÓRIA STACK ]                 [ MEMÓRIA HEAP ]
+------------------------------+     +-------------------------------+
|  ferrari (Ponteiro/Endereço) | --> | Objeto Carro                  |
+------------------------------+     |  - ano: 2026                  |
|  fusca   (Ponteiro/Endereço) | --\ |  - cor: "Roxo"                |
+------------------------------+   | +-------------------------------+
                                   | 
                                   | +-------------------------------+
                                   \-> Objeto Carro                  |
                                     |  - ano: 1967                  |
                                     |  - cor: "Amarelo"             |
                                     +-------------------------------+

```

---

**Resumo Relâmpago**

1. A Programação Orientada a Objetos (POO) modela softwares baseando-se em entidades do mundo real.


2. Os quatro pilares da POO são Abstração, Encapsulamento, Herança e Polimorfismo.


3. Abstração é o pilar que modela e isola apenas as características essenciais de um objeto.


4. Uma classe funciona como o modelo ou planta baixa (*blueprint*) de uma estrutura.


5. Um objeto é uma instância real e concreta criada na memória a partir do modelo de uma classe.


6. Atributos representam as características ou dados guardados dentro de um objeto.


7. Métodos representam os comportamentos e as ações que um objeto pode executar.


8. A palavra reservada `new` é utilizada para instanciar e alocar um objeto na memória RAM.


9. O operador ponto (`.`) permite acessar e alterar atributos ou disparar métodos de um objeto.
10. Nomes de classes em Java devem obrigatoriamente seguir a convenção *PascalCase* (ex: `Minecraft`).

---

## Guia Rápido de Memorização

**Estrutura de uma Classe Modelo**

```java
public class NomeDaClasse {
    // Atributos
    tipo atributo1;
    
    // Métodos
    void nomeDoMetodo() {
        // Código do método
    }
}

```

**Instanciação e Acesso a Objeto**

```java
// Criar o objeto na memória
NomeDaClasse objeto = new NomeDaClasse();

// Atribuir valor
objeto.atributo1 = valor;

// Executar ação
objeto.nomeDoMetodo();

```

---

# Construtores, Herança, Polimorfismo e Modificadores de Acesso em Java

---

**Visão Geral**

Nesta aula, avancei significativamente no estudo da **Programação Orientada a Objetos (POO)** em Java. Explorei recursos essenciais para a construção de sistemas reais e profissionais:

1. **Métodos Construtores:** Como inicializar objetos com estado padrão ou valores obrigatórios logo no momento de sua criação (`new`).
2. **Uso da palavra-chave `this`:** Como diferenciar atributos do objeto de parâmetros locais.
3. **Inclusão da biblioteca `Random`:** Uso da classe nativa `java.util.Random` para gerar dados automáticos (como números de chassi).
4. **Herança (`extends`):** O segundo pilar da POO. Permite reutilizar atributos e métodos de uma classe mãe (superclasse) em uma classe filha (subclasse).
5. **Polimorfismo (Sobrescrevida de Método):** O terceiro pilar da POO. Permite redefinir e customizar o comportamento de um método herdado para que ele funcione de forma específica na subclasse.
6. **Modificadores de Acesso (`private`, *default*, `protected`, `public`):** A base do quarto pilar (Encapsulamento), controlando quais classes podem enxergar ou alterar atributos e métodos.
7. **Estruturação do Projeto "Agência Bancária":** Início da criação de uma nova estrutura de projeto organizada em múltiplos pacotes (`contas` e `seguros`).

---

**Entendendo o Conceito**

## Construtores

O **construtor** é um bloco especial de código executado automaticamente no momento exato em que o objeto nasce (quando usamos a palavra `new`).

> **Analogia da Certidão de Nascimento:**

Quando um bebê nasce, ele precisa sair do hospital com um registro inicial (nome, data, número de registro). O construtor funciona como esse registro de fábrica do objeto: ele garante que o objeto não nascerá "vazio" ou sem configurações essenciais.

## Herança (`extends`)

Permite criar novas classes baseando-se em classes já existentes, aproveitando todo o código já escrito.

> **Analogia da Genética:**

Um filho herda a cor dos olhos e a altura dos pais (atributos), além do talento para cozinhar (métodos). Porém, o filho também pode desenvolver características próprias (novos atributos) ou aprender habilidades exclusivas (novos métodos). Na POO, a classe `Aviao` herda características de um veículo genérico (`Carro`), mas adiciona asas (`envergadura`) e a capacidade de pousar (`aterrizar`).

## Polimorfismo (Sobrescrevida / *Overriding*)

A palavra "polimorfismo" significa "muitas formas". Na prática, permite que um método herdado se comporte de maneira totalmente diferente na classe filha.

> **Analogia do Acelerar:**

Tanto um Carro quanto um Avião podem executar a ação de **acelerar**. Porém, no Carro isso significa injetar combustível para girar as rodas ("Vrummmmm..."), enquanto no Avião significa dar potência às turbinas para ganhar velocidade na pista e decolar ("_______-------"). A ação tem o mesmo nome, mas o comportamento é diferente.

## Modificadores de Acesso

Servem para definir o nível de visibilidade e proteção de cada membro (variável ou método) da classe.

> **Analogia da Casa e do Condomínio:**

* `private`: Os seus objetos pessoais dentro do seu quarto (só você acessa).
* *default* (sem modificador): A área comum do seu apartamento (visível para quem mora no mesmo pacote/casa).
* `protected`: O salão de festas do condomínio (acessível por vizinhos e por parentes/herdeiros, mesmo que morem fora).
* `public`: A calçada da rua (qualquer pessoa que passar pode ver e usar).

---

**Conceitos Fundamentais**

## Construtores em Java

* Têm **obrigatoriamente o mesmo nome exato da classe**.
* **Não possuem tipo de retorno** (nem mesmo `void`).
* Podem ser **sobrecarregados** (*Constructor Overloading*): podemos criar um construtor sem parâmetros e outro com parâmetros na mesma classe.

## A Palavra-chave `this`

Dentro de um método ou construtor, a palavra `this` faz referência ao **atributo do próprio objeto atual**. É usada para eliminar ambiguidades quando o parâmetro do construtor tem o mesmo nome do atributo da classe.

```java
this.ano = ano; // 'this.ano' é o atributo da classe; 'ano' é o parâmetro recebido

```

## A Classe `java.util.Random`

É uma classe utilitária do Java usada para gerar números aleatórios. O método `nextInt(1000)` gera um número inteiro sorteado entre `0` e `999`.

## A Palavra-chave `extends` (Herança)

Indica que uma classe é filha de outra.

* Syntax: `public class Aviao extends Carro`
* A classe `Aviao` passa a ter acesso a todos os atributos e métodos não-privados de `Carro`.

## Polimorfismo por Sobrescrevida (*Method Overriding*)

Ocorre quando a classe filha reescreve o corpo de um método idêntico ao da classe mãe. É altamente recomendado utilizar a anotação `@Override` acima do método sobrescrito para indicar a alteração ao compilador.

---

### Código / Exemplos Práticos

**Exemplo 1: Classe Modelo com Construtores e Random (`Carro.java`)**

```java
package aula04;

import java.util.Random;

/**
 * Classe modelo 'Carro' demonstrando o uso de Construtores e da classe Random.
 * 
 * @author Bruss Loza
 */
public class Carro {
    
    // Atributos
    int ano;
    String cor;

    /**
     * Construtor Padrão (Sem parâmetros).
     * Executado quando fazemos: new Carro();
     */
    public Carro() {
        Random gerador = new Random();
        int chassi = gerador.nextInt(1000); // Gera um número aleatório entre 0 e 999
        System.out.println("Chassi: " + chassi);
    }

    /**
     * Construtor Sobregado (Com parâmetros).
     * Executado quando fazemos: new Carro(1988, "Roxo");
     * 
     * @param ano Ano de fabricação do veículo
     * @param cor Cor do veículo
     */
    public Carro(int ano, String cor) {
        this.ano = ano; // Uso do 'this' para atribuir o parâmetro ao atributo
        this.cor = cor;
        
        Random gerador = new Random();
        int chassi = gerador.nextInt(1000);
        System.out.println("Chassi: " + chassi);
    }

    // Métodos de comportamento
    void ligar() {
        System.out.println("Engine ON..........");
    }

    void desligar() {
        System.out.println("Engine OFF.........");
    }

    void acelerar() {
        System.out.println("Vrummmmm...........");
    }
}

```

---

**Exemplo 2: Instanciando com Construtor Parametrizado (`Brasilia.java`)**

```java
package aula04;

public class Brasilia {
    public static void main(String[] args) {
        // Chamada direta do construtor com parâmetros de inicialização
        Carro brasilia = new Carro(1988, "Roxo");

        System.out.println("Carro Brasília");
        System.out.println("Ano: " + brasilia.ano);
        System.out.println("Cor: " + brasilia.cor);

        // Executando métodos herdados/padrão
        brasilia.ligar();
        brasilia.acelerar();
        brasilia.desligar();
    }
}

```

---

**Exemplo 3: Herança e Polimorfismo (`Aviao.java`)**

```java
package aula04;

/**
 * Classe 'Aviao' que herda (extends) todas as características de 'Carro'.
 */
public class Aviao extends Carro {
    
    // Atributo específico de Aviao
    double envergadura;

    // Método específico de Aviao
    void aterrizar() {
        System.out.println("------_____");
    }

    /**
     * POLIMORFISMO (Sobrescrevida de Método):
     * O método acelerar() foi herdado da classe Carro, mas aqui ganha
     * um comportamento específico para aviões (decolagem).
     */
    @Override
    void acelerar() {
        System.out.println("_______-------");
    }
}

```

---

**Exemplo 4: Testando a Subclasse e o Polimorfismo (`Embraer.java`)**

```java
package aula04;

public class Embraer {
    public static void main(String[] args) {
        // Instanciação da subclasse Aviao
        Aviao embraer = new Aviao();

        // Atributos herdados da classe Carro
        embraer.ano = 2000;
        embraer.cor = "Amarelo";
        
        // Atributo próprio da classe Aviao
        embraer.envergadura = 11;

        System.out.println("Avião Embraer");
        System.out.println("Ano: " + embraer.ano);
        System.out.println("Cor: " + embraer.cor);
        System.out.println("Envergadura: " + embraer.envergadura + "m");

        // Métodos
        embraer.ligar();      // Herdado da classe Carro
        embraer.acelerar();   // Sobrescrito (Polimorfismo)! Imprime: _______-------
        embraer.aterrizar();  // Próprio da classe Aviao
        embraer.desligar();   // Herdado da classe Carro
    }
}

```

---

**Desmontando o Código**

**A. Desmontando o Construtor Parametrizado e o `this`**

```java
public Carro(int ano, String cor) {
    this.ano = ano;
    this.cor = cor;
}

```

1. **`public Carro`**: Construtor público. Tem o nome idêntico ao da classe.
2. **`(int ano, String cor)`**: Parâmetros recebidos de fora no momento da instanciação `new Carro(1988, "Roxo")`.
3. **`this.ano = ano;`**:
* **`this.ano`**: Refere-se à variável de instância (o atributo `int ano` declarado na classe).
* **`= ano`**: Atribui o valor da variável local recebida pelo parâmetro ao atributo do objeto.



---

**Desmontando a Declaração de Herança**

```java
public class Aviao extends Carro { ... }

```

1. **`public class Aviao`**: Nome da nova classe.
2. **`extends`**: Palavra reservada que estabelece o vínculo de herança.
3. **`Carro`**: A superclasse (classe mãe). Significa que `Aviao` herdará de forma automática `ano`, `cor`, `ligar()`, `desligar()` e `acelerar()`.

---

**Passo a Passo**

**Passo a Passo 1: Organizando Imports Automaticamente no Eclipse**

Quando digitamos `Random` pela primeira vez em uma classe, o Java acusa erro porque não conhece a classe utilitária de forma nativa.

1. Digite a palavra `Random gerador = new Random();`.
2. O Eclipse exibirá uma linha vermelha ondulada abaixo da palavra `Random`.
3. Pressione a combinação de teclas **`Ctrl + Shift + O`**:
* **O que acontece:** O Eclipse analisa todas as classes não reconhecidas no arquivo e adiciona automaticamente a instrução de importação no topo do arquivo: `import java.util.Random;`.
* Se houver mais de uma opção com o mesmo nome, o Eclipse abrirá uma janela para você selecionar a biblioteca oficial do Java (`java.util`).

---

**Passo a Passo 2: Criando a Estrutura do Novo Projeto "Agência Bancária"**

Para praticar Encapsulamento e Modificadores de Acesso na próxima etapa, preparei o novo projeto no Eclipse:

1. Vá em `File` ➔ `New` ➔ `Java Project`.
2. Nomeie o projeto como `AgenciaBancaria`.
3. Desmarque a caixa *Create module-info.java* e clique em **Finish**.
4. Expanda o projeto, clique com o botão direito na pasta `src` ➔ `New` ➔ `Package`.
5. Nomeie o primeiro pacote como `contas` e clique em **Finish**.
6. Clique com o botão direito na pasta `src` novamente ➔ `New` ➔ `Package`.
7. Nomeie o segundo pacote como `seguros` e clique em **Finish**.

---

## Tabelas Comparativas

**Matriz de Visibilidade dos Modificadores de Acesso em Java**

Esta é uma das tabelas mais importantes de toda a orientação a objetos em Java:

| Modificador de Acesso | Própria Classe | Classes do Mesmo Pacote | Subclasses em Outros Pacotes (Herança) | Qualquer Classe do Projeto |
| --- | --- | --- | --- | --- |
| **`private`** | Sim | ❌ Não | ❌ Não | ❌ Não |
| ***default*** *(Sem modificador)* | Sim | Sim | ❌ Não | ❌ Não |
| **`protected`** | Sim | Sim | Sim | ❌ Não |
| **`public`** | Sim | Sim | Sim | Sim |

---

## Erros Comuns e Cuidados

**Tentar Colocar Tipo de Retorno em Construtores**

Se você adicionar um tipo de retorno (como `void` ou `int`) antes do nome do construtor, o Java **não gerará erro de compilação**, mas transformará a estrutura em um **método comum**. Como resultado, o construtor não será executado no `new`!

```java
// ❌ INCORRETO (O Java interpreta isso como um método comum, NÃO como construtor):
public void Carro() {
    System.out.println("Criando carro...");
}

// ✅ CORRETO (Construtor sem tipo de retorno):
public Carro() {
    System.out.println("Criando carro...");
}

```

---

**Esquecer a Anotação `@Override` no Polimorfismo**

Se você cometer um erro de digitação ao tentar sobrescrever um método (ex: escrever `acelera()` em vez de `acelerar()`), sem o `@Override`, o Java entenderá que você está criando um **método novo** em vez de sobrescrever o método da classe mãe.

```java
// ❌ RISCO DE ERRO (Sem anotação):
void acelera() { ... } // Não sobrescreve 'acelerar()', cria um método diferente!

// ✅ SEGURO (Com anotação):
@Override
void acelerar() { ... } // O compilador avisa imediatamente se o nome estiver errado

```

---

## Conteúdo Complementar e Aprofundamento

**Herança Simples no Java (Por que não existe `extends` múltiplo?)**

Diferente de linguagens como C++, a linguagem Java **não suporta herança múltipla** de classes. Ou seja, uma subclasse só pode ter **uma única superclasse direta** na instrução `extends`.

```java
// ❌ PROIBIDO EM JAVA:
public class Aviao extends Carro, VeiculoAereo { ... }

// ✅ PERMITIDO (Cadeia de Herança Linear):
public class Veiculo { ... }
public class Carro extends Veiculo { ... }
public class Aviao extends Carro { ... }

```

**Por que essa limitação existe?**
Para evitar o famoso *"Problema do Diamante"* (*Diamond Problem*), que ocorre quando duas superclasses possuem métodos com o mesmo nome e o compilador não sabe qual deles a classe filha deve herdar. Para resolver cenários em que uma classe precisa ter múltiplos comportamentos, o Java utiliza **Interfaces** (conceito que estudaremos mais adiante).

---

**Resumo Relâmpago**

1. Construtores são métodos especiais com o mesmo nome da classe, executados na criação do objeto (`new`).
2. A sobrecarga de construtores permite instanciar objetos com ou sem parâmetros iniciais.
3. A palavra-chave `this` diferencia atributos da classe de variáveis locais/parâmetros com nomes idênticos.
4. A classe `java.util.Random` é utilizada para geração de números aleatórios em aplicações Java.
5. Herança (`extends`) permite que uma subclasse reaproveite atributos e métodos de uma superclasse.
6. Em Java, cada classe só pode herdar diretamente de uma única superclasse (Herança Simples).
7. Polimorfismo por sobrescrevida permite alterar o comportamento de um método herdado na classe filha.
8. A anotação `@Override` informa ao compilador que um método herdado está sendo redefinido.
9. Os modificadores de acesso controlam a visibilidade de membros: `private`, *default*, `protected` e `public`.
10. O atalho `Ctrl + Shift + O` no Eclipse organiza e insere as importações de bibliotecas automaticamente.

---

## Guia Rápido de Memorização

**Atalhos no Eclipse**

* **`Ctrl + Shift + O`** ➔ Importa bibliotecas ausentes e limpa imports não utilizados.
* **`Ctrl + F11`** ➔ Executa a aplicação Java ativa.

**Sintaxe de Herança e Sobrescrevida**

```java
// Classe Mãe (Superclasse)
public class Veiculo {
    void mover() { ... }
}

// Classe Filha (Subclasse)
public class Carro extends Veiculo {
    @Override
    void mover() {
        // Novo comportamento para Carro
    }
}

```

**Regra dos Modificadores de Acesso**

* **`private`:** Só a **própria classe** enxerga.
* ***default*:** Só quem está no **mesmo pacote** enxerga.
* **`protected`:** Mesmo pacote + **subclasses** de outros pacotes.
* **`public`:** **Todo o projeto** enxerga.

---

# Encapsulamento, Métodos Avançados e Modificadores de Acesso na Prática (Projeto Agência Bancária)

---

**Visão Geral**

Nesta aula, dei um grande passo no desenvolvimento orientado a objetos aplicando conceitos em um projeto prático do mundo real: o sistema de uma **Agência Bancária**.

O projeto foi dividido em dois pacotes (`contas` e `seguros`) para testar, na prática, como o Java se comporta quando tentamos acessar atributos e métodos entre pacotes diferentes.

Principais aprendizados da aula:

1. **Comprovação Prática dos Modificadores de Acesso:** Testei o comportamento de `public`, `private`, `protected` e do nível *default* (sem modificador) entre diferentes pacotes e relações de herança.
2. **Criação e Anatomia de Métodos:** Aprendi a criar métodos operacionais para saque, depósito, transferência de valores entre objetos e relatórios com retorno de dados.
3. **Passagem de Objetos como Parâmetros:** Entendi como um objeto pode receber outro objeto como parâmetro (ex: a conta de origem transferindo dinheiro diretamente para a conta de destino).
4. **Encapsulamento Completo:** Apliquei o quarto pilar da POO fechar totalmente os atributos da classe com `private` e liberando o acesso seguro através dos métodos **Getters** e **Setters**.

---

**Entendendo o Conceito**

## O Pilar do Encapsulamento

Encapsular significa **proteger os dados internos de um objeto** contra acessos não autorizados ou alterações indevidas feitas por outras partes do sistema.

> **Analogia do Cofre Eletrônico:**

Imagine um cofre de banco. O dinheiro (`saldo`) fica trancado dentro dele (`private`). Você não pode simplesmente enfiar a mão dentro do cofre para pegar o dinheiro ou colocar notas falsas. Para interagir com o cofre, você precisa usar o painel eletrônico (`getSaldo()`, `depositar()`, `sacar()`). O painel valida a operação antes de mexer no dinheiro que está lá dentro.

```
+-------------------------------------------------------------+
|                      CLASSE CONTA                           |
|                                                             |
|   [ ATRIBUTOS PRIVADOS ]                                    |
|   - clientes: String   <--- (Protegidos/Inacessíveis)       |
|   - saldo: double      <--- (Trancados contra uso direto)   |
|                                                             |
|   [ MÉTODOS PÚBLICOS - PAINEL DE ACESSO ]                  |
|   + getClientes() / setClientes()                           |
|   + getSaldo()    / setSaldo()                              |
|   + sacar()       / depositar()                             |
|   + transferir()                                            |
+-------------------------------------------------------------+

```

---

## Interação Entre Objetos (Transferência)

Na POO, métodos podem receber **variáveis primitivas** (como `double valor`) e também **objetos inteiros** (como `Conta destino`). Isso permite que dois objetos do sistema conversem diretamente entre si.

> **Analogia do Pix:**

Quando você faz um Pix, a sua conta (`this`) executa a ação de **sacar** o valor, e em seguida chama a conta do seu amigo (`destino`) para **depositar** aquele mesmo valor.

---

## A Jornada dos Modificadores de Acesso Entre Pacotes

Durante os testes da aula, observei o comportamento dos modificadores ao tentar acessar a classe `Conta` (do pacote `contas`) a partir da classe `SeguroPessoaFisica` (do pacote `seguros`):

1. ***Default* (Sem modificador):** Funciona apenas dentro do mesmo pacote (`contas`). A classe no pacote `seguros` gera erro de compilação.
2. **`public`:** Libera o acesso para qualquer pacote, mas deixa a classe vulnerável a alterações diretas sem validação.
3. **`private`:** Bloqueia o acesso direto para **TODAS** as outras classes, inclusive do mesmo pacote. Apenas a própria classe `Conta` enxerga.
4. **`protected`:** Libera o acesso para classes do mesmo pacote e para herdeiros (`extends`) localizados em outros pacotes.

---

**Conceitos Fundamentais**

## Métodos Getters e Setters

São métodos públicos criados para permitir a leitura e a escrita controlada de atributos privados:

* **Getter (`get...`):** Método de leitura. **Retorna** o valor atual do atributo.
* **Setter (`set...`):** Método de modificação. **Recebe um parâmetro** e atualiza o valor do atributo (usando o `this`).

## Métodos sem Retorno (`void`) vs. Métodos com Retorno

* **`void`:** Significa "vazio". O método executa uma instrução (ex: imprimir no console ou alterar uma variável) e **não devolve nenhum valor** para quem o chamou.
* **Com Retorno (ex: `double`, `String`, `int`):** O método faz um cálculo ou processamento e **obrigatoriamente devolve um resultado** através da instrução `return`.

---

### Código / Exemplos Práticos

Abaixo está o código completo, estruturado e corrigido do sistema bancário após a aplicação do **Encapsulamento** e dos novos métodos.

**Arquivo 1: `Conta.java` (Pacote `contas`)**

```java
package contas;

/**
 * Classe modelo que representa uma Conta Bancária totalmente encapsulada.
 * 
 * @author Bruss Loza
 */
public class Conta {

    // Atributos Privados (Encapsulamento)
    private String clientes;
    private double saldo;

    // Construtor
    public Conta() {
        System.out.println("Agência 0123");
    }

    // --- GETTERS E SETTERS ---
    public String getClientes() {
        return clientes;
    }

    public void setClientes(String clientes) {
        this.clientes = clientes;
    }

    public double getSaldo() {
        return saldo;
    }

    public void setSaldo(double saldo) {
        this.saldo = saldo;
    }

    // --- MÉTODOS OPERACIONAIS ---

    /**
     * Exibe o saldo formatado do cliente.
     */
    protected void exibirSaldo() {
        System.out.println("Saldo: R$ " + saldo);
    }

    /**
     * Realiza o débito de um valor no saldo da conta.
     */
    void sacar(double valor) {
        saldo -= valor;
        System.out.println("Débito: R$ " + valor);
    }

    /**
     * Realiza o crédito de um valor no saldo da conta.
     */
    void depositar(double valor) {
        saldo += valor;
        System.out.println("Crédito: R$ " + valor);
    }

    /**
     * Transfere um valor desta conta (this) para uma conta de destino.
     * 
     * @param destino Objeto da conta que receberá o valor
     * @param valor Valor a ser transferido
     */
    void transferir(Conta destino, double valor) {
        this.sacar(valor);         // Tira dinheiro da conta atual
        destino.depositar(valor);  // Coloca dinheiro na conta de destino
        System.out.println("Transferência: R$ " + valor);
    }

    /**
     * Método com retorno que calcula a soma do saldo de duas contas.
     * 
     * @return Soma total dos saldos
     */
    double soma(double cc1, double cc2) {
        double total = cc1 + cc2;
        return total; // Retorna o valor processado
    }
}

```

---

**Arquivo 2: `PessoaFisica.java` (Pacote `contas`)**

```java
package contas;

/**
 * Classe de execução para testar as operações da Conta no mesmo pacote.
 */
public class PessoaFisica {
    public static void main(String[] args) {
        
        // --- CLIENTE 1 ---
        Conta cc1 = new Conta();
        cc1.setClientes("Bruss Loza");
        cc1.setSaldo(100000);
        
        System.out.println("Cliente: " + cc1.getClientes());
        cc1.exibirSaldo();
        
        // Operação de Saque
        cc1.sacar(1000);
        cc1.exibirSaldo();

        System.out.println("\n---------------------------------");

        // --- CLIENTE 2 ---
        Conta cc2 = new Conta();
        cc2.setClientes("Sirlene Sanches");
        cc2.setSaldo(2500);
        
        System.out.println("Cliente: " + cc2.getClientes());
        cc2.exibirSaldo();
        
        // Operação de Depósito
        cc2.depositar(300);
        cc2.exibirSaldo();

        System.out.println("\n------------------------");
        System.out.println("Transferência");
        System.out.println("Cliente origem: " + cc2.getClientes());
        System.out.println("Favorecido: " + cc1.getClientes());
        
        // cc2 transfere R$ 500 para cc1
        cc2.transferir(cc1, 500);

        System.out.println("");
        System.out.println("Cliente: " + cc2.getClientes());
        cc2.exibirSaldo();
        System.out.println("Cliente: " + cc1.getClientes());
        cc1.exibirSaldo();

        System.out.println("------------------------");
        System.out.println("Relatório gerencial");
        
        // Uso de método com retorno
        Conta gerente = new Conta();
        double relatorio = gerente.soma(cc1.getSaldo(), cc2.getSaldo());
        System.out.println("Saldo total nas contas: R$ " + relatorio);
    }
}

```

---

**Arquivo 3: `SeguroPessoaFisica.java` (Pacote `seguros`)**

```java
package seguros;

import contas.Conta;

/**
 * Classe em outro pacote que herda (extends) de Conta para testar acessos.
 */
public class SeguroPessoaFisica extends Conta {
    public static void main(String[] args) {
        
        // Instanciação utilizando a própria subclasse para herdar os recursos
        SeguroPessoaFisica cc3 = new SeguroPessoaFisica();
        
        // Acesso via métodos Setters encapsulados
        cc3.setClientes("José de Assis");
        cc3.setSaldo(2000);
        
        System.out.println("Cliente: " + cc3.getClientes());
        cc3.exibirSaldo(); // Funciona por causa do 'protected' com herança!
    }
}

```

---

**Desmontando o Código**

**Desmontando o Método de Transferência (`transferir`)**

```java
void transferir(Conta destino, double valor) {
    this.sacar(valor);
    destino.depositar(valor);
    System.out.println("Transferência: R$ " + valor);
}

```

1. **`Conta destino`**: O primeiro parâmetro do método é uma **referência a outro objeto** da classe `Conta`.
2. **`this.sacar(valor);`**: A palavra `this` garante que o método `sacar()` será executado na conta de **origem** (a conta que chamou o método, ex: `cc2`).
3. **`destino.depositar(valor);`**: Chama o método `depositar()` diretamente no objeto recebido pelo parâmetro (`cc1`).
4. **Resultado:** O saldo de quem envia diminui e o saldo de quem recebe aumenta na mesma operação!

---

**Desmontando um Método com Retorno (`soma`)**

```java
double soma(double cc1, double cc2) {
    double total = cc1 + cc2;
    return total;
}

```

1. **`double` (Tipo de Retorno):** Declara que este método promete entregar um número decimal no final de sua execução.
2. **`double total = cc1 + cc2;`**: Soma as variáveis passadas via parâmetro e guarda na variável local `total`.
3. **`return total;`**: Envia o valor contido em `total` de volta para a linha onde o método foi chamado.
4. **Na chamada:** `double relatorio = gerente.soma(...)` captura esse retorno e armazena na variável `relatorio`.

---

**Desmontando Getters e Setters**

```java
public double getSaldo() {
    return saldo;
}

public void setSaldo(double saldo) {
    this.saldo = saldo;
}

```

* **`getSaldo()`**: Não recebe parâmetros, tem tipo de retorno `double` e entrega o valor do atributo privado `saldo`.
* **`setSaldo(double saldo)`**: Tem tipo `void` (não retorna nada), recebe o novo valor por parâmetro e atribui ao atributo interno `this.saldo = saldo`.

---

**Passo a Passo**

**Passo a Passo: Refatorando uma Classe para o Padrão Encapsulado**

Quando precisamos transformar um código antigo em um código profissional e seguro com encapsulamento, seguimos estes passos:

1. **Passo 1: Alterar Modificadores para `private`:**
* Mude a declaração dos atributos da classe de `String clientes;` para `private String clientes;`.


2. **Passo 2: Gerar os Métodos Getters e Setters:**
* Crie os métodos `getAtributo()` e `setAtributo(tipo valor)` para cada variável privada.
* *(Dica no Eclipse: Clicar com botão direito no código ➔ `Source` ➔ `Generate Getters and Setters...`).*


3. **Passo 3: Atualizar a Atribuição de Valores (Escrita):**
* Onde tínhamos `cc1.clientes = "Bruss";`, alteramos para `cc1.setClientes("Bruss");`.


4. **Passo 4: Atualizar a Leitura de Valores (Exibição):**
* Onde tínhamos `System.out.println(cc1.clientes);`, alteramos para `System.out.println(cc1.getClientes());`.


---

## Tabelas Comparativas

**Resumo dos Modificadores de Acesso Testados no Projeto**

| Modificador | Na Própria Classe (`Conta`) | No Mesmo Pacote (`PessoaFisica`) | Em Outro Pacote via Herança (`SeguroPessoaFisica`) | Em Outro Pacote Sem Herança |
| --- | --- | --- | --- | --- |
| **`public`** | Acessa | Acessa | Acessa | Acessa |
| **`protected`** | Acessa | Acessa | Acessa | ❌ Bloqueia |
| ***default*** | Acessa | Acessa | ❌ Bloqueia | ❌ Bloqueia |
| **`private`** | Acessa | ❌ Bloqueia | ❌ Bloqueia | ❌ Bloqueia |

---

**Métodos `void` vs. Métodos com Retorno**

| Característica | Métodos `void` | Métodos com Retorno (`double`, `String`, etc.) |
| --- | --- | --- |
| **Objetivo** | Executar uma ação ou comando sem devolver dados. | Processar uma informação e devolver o resultado. |
| **Uso da palavra `return**` | Não utiliza (ou usa apenas `return;` para sair antecipadamente). | **Obrigatório** usar `return valor;`. |
| **Exemplo de Chamada** | `cc1.exibirSaldo();` | `double total = gerente.soma(a, b);` |

---

## Erros Comuns e Cuidados

**Tentar Acessar Atributos Privados Diretamene**

Ao mudar um atributo para `private`, qualquer tentativa de acesso direto por outra classe gerará erro de compilação.

```java
// ❌ INCORRETO (Gera erro "The field Conta.saldo is not visible"):
cc1.saldo = 5000;

// ✅ CORRETO:
cc1.setSaldo(5000);

```

---

**Esquecer a Instrução `return` em Métodos Não-`void`**

Se um método declara um tipo de retorno diferente de `void`, o compilador exige que todas as rotas do código terminem com a palavra `return`.

```java
// ❌ INCORRETO (Erro de compilação: "This method must return a result of type double"):
double soma(double a, double b) {
    double total = a + b;
    // Esqueceu o return!
}

// ✅ CORRETO:
double soma(double a, double b) {
    double total = a + b;
    return total;
}

```

---

**Inverter a Ordem no `this` dentro do Setter**

Atribuir a variável na ordem invertida faz com que o atributo privado continue com o valor padrão/nulo.

```java
// ❌ INCORRETO (O atributo não é atualizado):
public void setClientes(String clientes) {
    clientes = this.clientes; 
}

// ✅ CORRETO:
public void setClientes(String clientes) {
    this.clientes = clientes; 
}

```

---

## Conteúdo Complementar e Aprofundamento

**Anatomia Completa da Linha `public static void main(String[] args)`**

Durante a aula, mencionei que os métodos possuem palavras reservadas como `main`, `static` e `void`. Vamos abrir a "caixa-preta" dessa linha histórica do Java:

* **`public`**: Modificador de acesso. Torna o método visível para a JVM conseguir iniciá-lo de fora.
* **`static`**: Indica que este método pertence à **classe** e não a um objeto específico. A JVM pode executá-lo sem precisar dar um `new` na classe.
* **`void`**: Tipo de retorno. Significa que o método executa a aplicação e não devolve nenhum resultado ao sistema operacional ao finalizar.
* **`main`**: Nome do método de entrada reconhecido mundialmente pelos compiladores Java.
* **`String[] args`**: Vetor de textos que permite receber dados via terminal na inicialização do programa.

---

**A Verdadeira Força do Encapsulamento: Validação nos Setters**

A verdadeira vantagem de não deixar o atributo `public` é que podemos impedir dados incorretos ou criminosos dentro do método `set`:

```java
// Exemplo de validação profissional dentro de um Setter:
public void setSaldo(double saldo) {
    if (saldo < 0) {
        System.out.println("ERRO: Não é permitido cadastrar saldo inicial negativo!");
    } else {
        this.saldo = saldo;
    }
}

```

Se a variável fosse `public`, qualquer um poderia fazer `cc1.saldo = -50000;` sem passar por validação alguma!

---

**Resumo Relâmpago**

1. O projeto bancário dividiu as classes nos pacotes `contas` e `seguros` para testar acessibilidade.
2. Atributos sem modificador (*default*) só podem ser acessados por classes do mesmo pacote.
3. O modificador `protected` permite o acesso entre pacotes distintos apenas se houver herança (`extends`).
4. Atributos marcados como `private` ficam ocultos para todas as outras classes do projeto.
5. Encapsulamento é o pilar que protege os atributos com `private` e libera acesso via Getters e Setters.
6. Os métodos Getters (`get...`) servem para ler e retornar o valor de um atributo privado.
7. Os métodos Setters (`set...`) servem para alterar o valor de um atributo privado com uso do `this`.
8. Métodos `void` executam tarefas sem devolver nenhum valor ao término de sua execução.
9. Métodos com tipo de retorno (`double`, `String`) exigem o uso da palavra-chave `return`.
10. Métodos podem receber outros objetos por parâmetro para realizar ações integradas (como transferências).

---

## Guia Rápido de Memorização

**Padrão de Encapsulamento em Java**

```java
public class Exemplo {
    // 1. Atributo Privado
    private String nome;

    // 2. Getter (Leitura)
    public String getNome() {
        return nome;
    }

    // 3. Setter (Escrita)
    public void setNome(String nome) {
        this.nome = nome;
    }
}

```

**Regra de Ouro dos Modificadores**

* **`private`** ➔ Somente a **própria classe**.
* ***default*** ➔ Somente o **mesmo pacote**.
* **`protected`** ➔ Mesmo pacote + **Subclasses (Herdeiras)**.
* **`public`** ➔ **Todo o sistema**.

---

# Impressão Térmica em Rede via Sockets e Comandos ESC/POS no Java

---

**Visão Geral**

Nesta aula, aprendi a integrar o Java diretamente com um hardware do mundo real: uma **impressora térmica não-fiscal de cupom** (do tipo utilizado em caixas de supermercado, farmácias e restaurantes em sistemas de PDV — Ponto de Venda).

Entendi que não precisamos instalar drivers complexos de impressão do sistema operacional para emitir um cupom simples. Podemos conectar a impressora diretamente na **rede local (TCP/IP)** e enviar comandos e textos em nível de **bytes** direto para a porta de impressão da máquina.

Nesta prática, conectei a aplicação Java à impressora pelo seu endereço de IP na rede, formatei um cupom com data e hora dinâmicas, apliquei estilos visuais ao texto (como negrito, centralização e aumento de fonte) e, ao final, enviei o comando para avanço e **corte automático do papel (guilhotina)**.

---

**Entendendo o Conceito**

## Comunicação via Sockets TCP/IP

Um **Socket** é a representação de um canal de comunicação de rede bidirecional entre duas máquinas.

* O **computador (software Java)** atua como o cliente que solicita a conexão.
* A **impressora térmica** atua como o servidor que escuta requisições em uma porta específica (geralmente a **porta 9100**, padrão da indústria para impressão *RAW/JetDirect*).

## O Protocolo e Linguagem ESC/POS

As impressoras térmicas utilizam um padrão de comandos chamado **ESC/POS** (desenvolvido originalmente pela Epson e adotado por marcas como Bematech, Daruma, Elgin e Diebold).

Esses comandos não são textos comuns, mas sim **sequências de bytes hexadecimais** iniciados quase sempre pelo caractere *Escape* (`0x1B` em hexa) ou *Group Separator* (`0x1D` em hexa). Ao receber esses bytes, a impressora intercepta o sinal e altera suas configurações físicas (ex: liga o negrito, gira a guilhotina ou altera o tamanho do caractere).

> **Analogia da Chamada Telefônica:**

Imagine que abrir um `Socket` é o mesmo que fazer uma ligação telefônica para o IP da impressora. Assim que ela "atende" no ramal 9100, nós não falamos português puro; enviamos pequenos "códigos Morse" (bytes ESC/POS) para comandar o hardware: um código para ajustar a máquina, o texto do cupom e um código final que aciona a lâmina para cortar o papel.

---

## Conceitos Fundamentais

**`java.net.Socket`**

Classe nativa do Java usada para estabelecer a conexão de rede TCP/IP com a impressora.

* **Sintaxe:** `Socket impressora = new Socket("IP_DA_IMPRESSORA", PORTA);`

**`java.io.OutputStream`**

Fluxo de saída de dados associado ao Socket. É o "cano" por onde enviamos os arrays de bytes para a impressora.

* **Sintaxe:** `OutputStream saida = impressora.getOutputStream();`

**Tabela de Codificação de Caracteres (`CP850`)**

Impressoras térmicas não utilizam o padrão moderno `UTF-8` por padrão para acentuação brasileira. Elas trabalham com tabelas de páginas de código (*Code Pages*). A tabela **`CP850`** (ou `IBM850`) é a utilizada no Brasil para garantir que letras com acento (á, é, ç, ã) e caracteres especiais sejam impressos corretamente sem virar símbolos estranhos.

## API de Data e Hora Moderna (`java.time`)

Para imprimir o momento exato da venda, utilizei as classes da API nativa do Java 8+:

* **`LocalDateTime.now()`**: Captura a data e a hora exatas do sistema.
* **`DateTimeFormatter`**: Define a máscara de exibição visual (ex: `"dd/MM/yy HH:mm:ss"`).

---

### Código / Exemplos Práticos

**Código Completo e Corrigido (`Impressora.java`)**

Abaixo está o código final ajustado, com o tratamento de exceção adequado, padrão de pacotes em letras minúsculas e espaçamentos corrigidos.

```java
package impressora;

import java.io.OutputStream;
import java.net.Socket; // Biblioteca para comunicação via rede TCP/IP
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Aplicação para envio de comandos de impressão e corte para impressora térmica de PDV.
 * 
 * @author Bruss Loza
 */
public class Impressora {

    public static void main(String[] args) {
        
        // Definição do IP da impressora na rede local e da porta padrão RAW (9100)
        String ipImpressora = "10.26.45.49";
        int portaImpressora = 9100;

        try {
            // 1. Conecta com a impressora via Socket de Rede
            System.out.println("Conectando à impressora no IP " + ipImpressora + "...");
            Socket impressora = new Socket(ipImpressora, portaImpressora);
            OutputStream saida = impressora.getOutputStream();

            // 2. Comando ESC/POS para Inicializar/Resetar a impressora (ESC @)
            saida.write(new byte[]{0x1B, 0x40});

            // 3. Captura e Formatação de Data e Hora atuais
            LocalDateTime agora = LocalDateTime.now();
            DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yy HH:mm:ss");
            String dataHora = "Data: " + agora.format(formato) + "\n";

            // Impressão da linha de Data e Hora no cabeçalho
            saida.write(dataHora.getBytes("CP850"));

            // 4. Configuração de Estilo do Título:
            // Aumentar o tamanho da fonte (GS ! 0x22 = Tamanho expandido)
            saida.write(new byte[]{0x1D, 0x21, 0x22});
            
            // Centralizar o texto (ESC a 0x01)
            saida.write(new byte[]{0x1B, 0x61, 0x01});
            
            // Ativar Negrito (ESC E 0x01)
            saida.write(new byte[]{0x1B, 0x45, 0x01});

            // Imprimir o Título em destaque (Obrigatorio o '\n' para dar quebra de linha)
            saida.write("PDV\n".getBytes("CP850"));

            // 5. Restaurar padrões normais de fonte para o corpo do texto:
            // Voltar tamanho normal da fonte (GS ! 0x00)
            saida.write(new byte[]{0x1D, 0x21, 0x00});
            
            // Desativar Negrito (opcional se enviar novo padrão, mantido o texto regular)
            saida.write("Bruss Loza\n".getBytes("CP850"));
            saida.write("SENAC Tatuapé\n".getBytes("CP850"));

            // 6. Comandos Finais de Papel:
            // Avançar 5 linhas de papel (ESC d 0x05)
            saida.write(new byte[]{0x1B, 0x64, 0x05});

            // Acionar o Corte de Papel / Guilhotina (GS V 0x00)
            saida.write(new byte[]{0x1D, 0x56, 0x00});

            // 7. Força o envio dos dados pendentes no buffer e encerra a conexão
            saida.flush();
            saida.close();
            impressora.close();

            System.out.println("Dados enviados com sucesso! Cupom impresso e cortado.");

        } catch (Exception e) {
            System.err.println("Erro ao se comunicar com a impressora: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

---

**Desmontando o Código**

Vamos entender os comandos hexadecimais em nível de hardware que enviamos dentro do array de bytes `saida.write(new byte[]{...})`:

1. **`new byte[]{0x1B, 0x40}` (ESC @ — Reseta Impressora):**
* Limpa o buffer interno da impressora e restaura as configurações padrão de fábrica antes de começar a imprimir o novo cupom.


2. **`saida.write("PDV\n".getBytes("CP850"))`:**
* Converte a String `"PDV\n"` para a tabela de caracteres `CP850`.
* **Importante:** O caractere `\n` (pula linha) é obrigatório. A impressora térmica imprime por linha; se você não enviar o `\n`, o texto fica preso na memória buffer e não sai no papel.


3. **`new byte[]{0x1D, 0x21, 0x22}` (GS ! n — Expansion):**
* Altera a escala da fonte. O byte `0x22` expande tanto a largura quanto a altura do texto, criando aquele efeito de título grande nos cupons.


4. **`new byte[]{0x1B, 0x61, 0x01}` (ESC a n — Alinhamento):**
* Define o alinhamento da linha: `0x00` = Esquerda, `0x01` = Centralizado, `0x02` = Direita.


5. **`new byte[]{0x1B, 0x45, 0x01}` (ESC E n — Negrito):**
* Ativa o modo de realce/negrito (`0x01` ativa, `0x00` desativa).


6. **`new byte[]{0x1B, 0x64, 0x05}` (ESC d n — Feed):**
* Alimenta e avança o papel em $n$ linhas (neste caso, `0x05` avança 5 linhas) para que o texto impresso passe da área da cabeça térmica e chegue até a lâmina.


7. **`new byte[]{0x1D, 0x56, 0x00}` (GS V m — Cut):**
* Comanda a guilhotina física para realizar o corte total do papel.


8. **`saida.flush()`**:
* Descarrega imediatamente qualquer byte residual mantido no buffer do Java diretamente para o cabo de rede.



---

**Passo a Passo**

**Roteiro de Execução e Teste de Impressão Térmica em Rede**

1. **Passo 1: Descobrir/Confirmar o IP da Impressora:**
* Imprima o teste de autodiagnostico da própria impressora (geralmente segurando o botão *FEED* enquanto liga a impressora) para ver o IP fixado nela (ex: `10.26.45.49`).


2. **Passo 2: Testar a Conectividade Físico/Rede via CMD (Windows):**
* Abra o terminal do Windows (`Cmd`) e digite o comando:



```cmd
     ping 10.26.45.49
     

```

* **O que esperar:** O terminal deve responder com *`Resposta de 10.26.45.49: bytes=32 tempo...`*. Se der tempo limite esgotado ou destino inacessível, o computador e a impressora não estão na mesma rede!

3. **Passo 3: Criar o Projeto e a Classe no Eclipse:**
* Crie o projeto `Impressora Termica`, o pacote `impressora` e a classe `Impressora`.


4. **Passo 4: Codificar o Fluxo Socket + ESC/POS + Formatação de Texto.**
5. **Passo 5: Executar o Código (`Ctrl + F11`):**
* O código abrirá o Socket, enviará o pacote de bytes pela rede, a impressora emitirá o som de impressão, avançará 5 linhas e acionará a lâmina de corte.
* No console do Eclipse aparecerá a mensagem: *"Dados enviados para a Impressora!"*.



---

## Tabelas Comparativas

**Dicionário de Comandos ESC/POS Fundamentais**

| Comando ESC/POS | Representação em Bytes (Hex) | Função / Efeito no Hardware |
| --- | --- | --- |
| **ESC @** | `new byte[]{0x1B, 0x40}` | Reseta/Inicializa a impressora limpando a memória. |
| **GS ! n** | `new byte[]{0x1D, 0x21, 0x00}` | Define tamanho Normal da Fonte (`0x00`). |
| **GS ! n** | `new byte[]{0x1D, 0x21, 0x22}` | Define tamanho Expandido 3X da Fonte (`0x22`). |
| **ESC a n** | `new byte[]{0x1B, 0x61, 0x01}` | Alinha o texto ao **Centro** (`0x01`). |
| **ESC a n** | `new byte[]{0x1B, 0x61, 0x00}` | Alinha o texto à **Esquerda** (`0x00`). |
| **ESC E n** | `new byte[]{0x1B, 0x45, 0x01}` | Ativa o modo **Negrito** (`0x01`). |
| **ESC d n** | `new byte[]{0x1B, 0x64, 0x05}` | Avança **5 linhas** de papel (`0x05`). |
| **GS V m** | `new byte[]{0x1D, 0x56, 0x00}` | Aciona a **Guilhotina** para corte total do papel. |

---

**Tabela de Opções de Alinhamento (ESC a n)**

| Byte de Parâmetro | Posição do Alinhamento |
| --- | --- |
| `0x00` | Alinhado à Esquerda (Padrão) |
| `0x01` | Centralizado no Cupom |
| `0x02` | Alinhado à Direita |

---

## Erros Comuns e Cuidados

**Falha na Conexão (`java.net.ConnectException` / Timeout)**

Ocorre quando o computador não consegue alcançar a impressora.

* **Causa:** O IP informado no código está errado, o cabo de rede está desconectado ou o computador está em um Wi-Fi/Rede diferente da impressora.
* **Solução:** Faça o teste do `ping IP` no CMD antes de rodar o programa Java.

**Esquecer de Colocar o `\n` ao Final das Frases**

* **Problema:** O texto é enviado, o programa finaliza sem erros, mas **nada é impresso no papel**.
* **Causa:** A impressora térmica aguarda o caractere de fim de linha (`\n`) para descarregar o texto da memória e queimar o papel.

**Acentos Virando Símbolos Estranhos**

* **Problema:** A palavra `"SÃO PAULO"` imprime como `"S├âO PAULO"`.
* **Causa:** Enviar os bytes usando a codificação padrão `UTF-8`.
* **Solução:** Use sempre `.getBytes("CP850")` para garantir a conversão correta da tabela de caracteres.

---

## Conteúdo Complementar e Aprofundamento

**Garantindo o Fechamento de Recursos com `try-with-resources`**

No código da aula, abrimos o `Socket` e o `OutputStream` dentro do bloco `try` e fechamos manualmente no final com `close()`. Se ocorresse um erro no meio da impressão, o código pularia direto para o `catch` e deixaria a porta da impressora presa/aberta na memória!

Uma boa prática do Java moderno (Java 7+) é utilizar a estrutura **`try-with-resources`**, que fecha conexões de rede e arquivos automaticamente ao final do bloco, mesmo se ocorrer uma exceção.

```java
// Exemplo de Boa Prática Profissional com Try-With-Resources:
try (Socket impressora = new Socket("10.26.45.49", 9100);
     OutputStream saida = impressora.getOutputStream()) {
     
    saida.write(new byte[]{0x1B, 0x40}); // Comandos...
    saida.write("Teste de Impressão Seguro\n".getBytes("CP850"));
    saida.flush();
    // O Java FECHA o Socket e o OutputStream AUTOMATICAMENTE aqui ao sair do bloco!
} catch (Exception e) {
    System.err.println("Erro na comunicação: " + e.getMessage());
}

```

---

**Resumo Relâmpago — 10 Linhas**

1. Impressoras térmicas de PDV podem ser controladas via rede TCP/IP através da classe `Socket`.
2. A porta padrão de comunicação RAW para impressoras térmicas na rede é a 9100.
3. Antes de executar o código Java, devemos validar a conectividade de rede usando o comando `ping IP` no CMD.
4. O protocolo ESC/POS envia sequências de bytes hexadecimais para comandar recursos físicos da impressora.
5. O comando `0x1B, 0x40` (ESC @) reinicia a impressora e restaura suas configurações padrões.
6. A codificação de caracteres `CP850` é necessária para imprimir textos acentuados corretamente no Brasil.
7. O envio do caractere `\n` ao final de cada linha de texto é obrigatório para que a impressora descarregue o buffer.
8. Para alterar estilos de fonte (tamanho, negrito, centralização), enviamos bytes de controle ESC/POS específicos.
9. O avanço de papel (`0x1B, 0x64, n`) garante que o texto saia da cabeça de impressão antes do corte.
10. O comando `0x1D, 0x56, 0x00` aciona a guilhotina física para realizar o corte automático do papel.

---

## Guia Rápido de Memorização

**Sequência do Cupom Térmico em Java**

```java
// 1. Abrir Canal
Socket socket = new Socket("10.26.45.49", 9100);
OutputStream out = socket.getOutputStream();

// 2. Resetar Impressora
out.write(new byte[]{0x1B, 0x40});

// 3. Imprimir Texto (Acentuação CP850 + Quebra de Linha \n)
out.write("Texto do Cupom\n".getBytes("CP850"));

// 4. Avançar 5 Linhas
out.write(new byte[]{0x1B, 0x64, 0x05});

// 5. Cortar Papel (Guilhotina)
out.write(new byte[]{0x1D, 0x56, 0x00});

// 6. Enviar e Fechar
out.flush();
socket.close();

```

---

# Alinhamentos de Texto, Colunas Manuais e Ajustes Finos na Impressão Térmica ESC/POS

---

**Visão Geral**

Nesta aula, aprofundei os conhecimentos em impressão térmica para PDV, focando no **posicionamento e alinhamento visual dos dados no cupom**.

Na aula anterior, já tínhamos conseguido conectar e imprimir textos básicos. Agora, evoluímos a estrutura do cupom para deixá-lo com cara de comprovante profissional. Aprendi a controlar o alinhamento do papel (esquerda, centro e direita) utilizando comandos de hardware **ESC/POS** e também aprendi uma técnica manual indispensável no dia a dia do desenvolvimento comercial: a **criação de colunas duplas na mesma linha** utilizando espaçamento por caracteres.

Além disso, atualizamos o endereço de IP da impressora do laboratório para `10.26.45.41`.

---

**Entendendo o Conceito**

## Como a Impressora Trata os Alinhamentos (`ESC a n`)

A impressora térmica processa informações **linha por linha**. Quando enviamos um comando de alinhamento, como o `ESC a n`, a impressora altera a posição de todo o texto que vier a seguir, até que outro comando de alinhamento seja enviado.

* **Esquerda (`0x00`):** Alinha o texto na margem esquerda da bobina (padrão).
* **Centro (`0x01`):** Centraliza o texto no meio da largura do papel.
* **Direita (`0x02`):** Empurra o texto para colar na margem direita.

**O Desafio da "Linha Única com Duas Colunas"**

Um dos maiores aprendizados desta aula foi perceber a limitação do comando de alinhamento por hardware: **ele afeta a linha inteira, e não palavras isoladas.**

Se eu tentar alinhar a palavra "Cliente" à esquerda e a palavra "SENAC" à direita usando dois comandos `ESC/POS` na mesma linha, o segundo comando vai sobresscrever o primeiro e empurrar a linha **inteira** para a direita!

> **Analogia da Máquina de Escrever:**
Imagine uma máquina de escrever antiga. Se você ajusta a margem para a direita, todo o texto que você digitar naquela linha irá para a direita. Para colocar um texto no canto esquerdo e outro no canto direito da **mesma linha**, você precisa colocar a margem na esquerda, digitar a primeira palavra, apertar a barra de espaço várias vezes até o carrinho chegar no canto direito e, só então, digitar a segunda palavra.

Fizemos exatamente isso em Java: configuramos o alinhamento para a esquerda e preenchemos o meio do texto com **espaços em branco manuais** até empurrar a segunda informação para a borda direita da bobina.

---

**Conceitos Fundamentais**

## Parâmetros do Comando `ESC a n` (Alinhamento)

O comando hexadecimal para alterar o alinhamento é `0x1B, 0x61, n`, onde o último byte `n` define a posição:

* `0x00`: Alinhamento à esquerda (*Left*).
* `0x01`: Alinhamento centralizado (*Center*).
* `0x02`: Alinhamento à direita (*Right*).

## Formatação por Espaçamento Manual (Colunas na Mesma Linha)

Para criar o efeito de tabela/colunas (por exemplo, `Nome do Produto` na esquerda e `Preço` na direita):

1. Definimos o alinhamento da impressora para a **esquerda** (`0x00`).
2. Escrevemos a primeira string.
3. Adicionamos a quantidade de espaços em branco necessária.
4. Escrevemos a segunda string.
5. Inserimos a quebra de linha `\n`.

---

### Código / Exemplos Práticos

**Código Completo e Atualizado (`Impressora.java`)**

```java
package impressora;

import java.io.OutputStream;
import java.net.Socket; // Importação para comunicação via rede TCP/IP
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Aplicação para testes de alinhamento e formatação visual em impressora térmica.
 * 
 * @author Bruss Loza
 */
public class Impressora {

    public static void main(String[] args) {
        
        // IP atualizado da impressora no laboratório e porta padrão 9100
        String ipImpressora = "10.26.45.41";
        int portaImpressora = 9100;

        try {
            // Conexão via Socket TCP/IP
            Socket impressora = new Socket(ipImpressora, portaImpressora);
            OutputStream saida = impressora.getOutputStream();

            // Ativa/Reseta a impressora para receber comandos ESC/POS (ESC @)
            saida.write(new byte[] {0x1B, 0x40});

            // --- CORPO DO DOCUMENTO ---

            // 1. Imprimir Data e Hora Atuais
            LocalDateTime agora = LocalDateTime.now();
            DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yy HH:mm:ss");
            String dataHora = "Data: " + agora.format(formato) + "\n";
            saida.write(dataHora.getBytes("CP850"));

            // 2. Formatação do Título Principal
            // Aumentar a fonte (GS ! 0x22 -> Tamanho expandido)
            saida.write(new byte[] {0x1D, 0x21, 0x22});

            // Centralizar (ESC a 0x01)
            saida.write(new byte[] {0x1B, 0x61, 0x01});

            // Ativar Negrito (ESC E 0x01)
            saida.write(new byte[] {0x1B, 0x45, 0x01});

            // Imprimir Título
            saida.write("PDV\n".getBytes("CP850")); // Obrigatório o "\n"

            // 3. Restaurar Fonte Normal
            saida.write(new byte[] {0x1D, 0x21, 0x00});

            // 4. Teste de Alinhamento à Esquerda (ESC a 0x00)
            saida.write(new byte[] {0x1B, 0x61, 0x00});
            saida.write("Bruss Loza\n".getBytes("CP850"));

            // 5. Teste de Alinhamento à Direita (ESC a 0x02)
            saida.write(new byte[] {0x1B, 0x61, 0x02});
            saida.write("SENAC Tatuapé\n".getBytes("CP850"));

            // 6. Alinhamento à Esquerda com Colunas Manuais (Truque de Espaços)
            saida.write(new byte[] {0x1B, 0x61, 0x00});
            saida.write("Bruss Loza                        SENAC Tatuapé\n".getBytes("CP850"));

            // 7. Avanço de Papel (5 linhas -> ESC d 0x05)
            saida.write(new byte[] {0x1B, 0x64, 0x05});

            // 8. Corte de Papel / Guilhotina (GS V 0x00)
            saida.write(new byte[] {0x1D, 0x56, 0x00});

            // --- FIM DO CORPO DO DOCUMENTO ---

            // Descarrega o buffer e encerra a conexão
            saida.flush();
            saida.close();
            impressora.close();

            System.out.println("Dados enviados para a Impressora!");

        } catch (Exception e) {
            System.err.println("Erro na comunicação com a impressora: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

---

**Desmontando o Código**

Analisando especificamente os novos trechos de código adicionados nesta aula:

**Mudança para Alinhamento à Esquerda**

```java
saida.write(new byte[] {0x1B, 0x61, 0x00});
saida.write("Bruss Loza\n".getBytes("CP850"));

```

* **`0x1B, 0x61, 0x00`**: O byte `0x00` diz para a impressora: *"A partir de agora, encoste todo texto na margem esquerda"*.
* **Resultado:** A frase `"Bruss Loza"` é impressa encostada no canto esquerdo da bobina.

---

**Mudança para Alinhamento à Direita**

```java
saida.write(new byte[] {0x1B, 0x61, 0x02});
saida.write("SENAC Tatuapé\n".getBytes("CP850"));

```

* **`0x1B, 0x61, 0x02`**: O byte `0x02` altera o modo para alinhamento à direita.
* **Resultado:** A frase `"SENAC Tatuapé"` salta para a extremidade direita do papel.

---

**Simulando Duas Colunas na Mesma Linha (Truque do Espaçamento)**

```java
saida.write(new byte[] {0x1B, 0x61, 0x00});
saida.write("Bruss Loza                        SENAC Tatuapé\n".getBytes("CP850"));

```

1. **`0x1B, 0x61, 0x00`**: Garante que a linha começará a ser impressa na margem esquerda.
2. **`"Bruss Loza"`**: Primeiro dado da coluna esquerda.
3. **`"                        "` (Vários espaços)**: Preenche o meio da linha com espaços em branco invisíveis.
4. **`"SENAC Tatuapé\n"`**: Segundo dado da coluna direita, empurrado até a borda.
5. **Resultado:** Ambas as informações saem impressas **na mesma linha física**, cada uma em um canto do cupom!

---

**Passo a Passo**

**Como Criar um Layout de Duas Colunas Alinhadas sem Quebrar a Linha**

Para montar uma linha estilo recibo (Exemplo: `Produto` de um lado e `Preço` do outro), siga esta sequência lógica:

1. **Passo 1: Garantir o Alinhamento à Esquerda:**
* Envie o comando `new byte[] {0x1B, 0x61, 0x00}`.


2. **Passo 2: Conhecer a Largura Máxima da Impressora:**
* A maioria das impressoras térmicas padrão de 80mm aceita **48 caracteres por linha** em fonte normal.


3. **Passo 3: Montar a String com Espaços Calculados:**
* Calcule o tamanho do texto da esquerda + tamanho do texto da direita.
* Preencha a diferença com espaços em branco entre eles.


4. **Passo 4: Finalizar obrigatoriamente com o `\n`:**
* Envie a linha inteira montada para o fluxo de saída usando `.getBytes("CP850")`.



---

## Tabelas Comparativas

**Guia dos Bytes de Alinhamento `ESC a n` (`0x1B, 0x61, n`)**

| Byte do Parâmetro (`n`) | Tipo de Alinhamento | Efeito no Papel | Uso Comum |
| --- | --- | --- | --- |
| **`0x00`** | **Esquerda** (*Left*) | Encosta o texto na margem esquerda. | Lista de itens, descrições, dados do cliente. |
| **`0x01`** | **Centralizado** (*Center*) | Posiciona o texto no centro da bobina. | Título do PDV, CNPJ, mensagens de agradecimento. |
| **`0x02`** | **Direita** (*Right*) | Encosta o texto na margem direita. | Totais, subtotais, datas de emissão no rodapé. |

---

**Alinhamento via Hardware vs. Alinhamento via String (Espaços)**

| Método | Como Funciona | Vantagem | Limitação |
| --- | --- | --- | --- |
| **Comando `ESC a n**` | Altera a configuração física da impressora. | Muito simples para centralizar ou alinhar blocos inteiros. | Afeta a **linha inteira**. Não permite alinhar dois dados em cantos opostos na mesma linha. |
| **Espaçamento por String** | Preenche a linha com caracteres de espaço (`' '`). | Permite criar **2 ou mais colunas na mesma linha física** (estilo tabela). | Exige calcular a quantidade exata de caracteres para não estourar a margem da bobina. |

---

## Erros Comuns e Cuidados

**Tentar Usar `ESC a 0x02` na Metade de Uma Linha**

Se você escrever `"Bruss Loza"`, mandar o comando `0x02` e depois escrever `"SENAC"`, a impressora não vai colocar a primeira palavra na esquerda e a segunda na direita. Ela vai empurrar **a linha inteira** para a direita!

* **Solução:** Use o truque de manter o alinhamento à esquerda (`0x00`) e inserir os espaços no meio da String.

**Exceder o Limite de Caracteres da Linha**

Se a sua impressora aceita 48 caracteres por linha e a sua String concatenada com espaços tiver 52 caracteres:

* A impressora cortará a palavra no final e jogará o restante para a **linha de baixo**, destruindo o visual do cupom.
* **Cuidado:** Sempre meça ou valide o tamanho total das Strings antes de imprimir.

**Grafia de Numerais Hexadecimais no Java**

No rascunho original, alguns bytes vieram escritos como `0X22` ou `0X01` (com 'X' maiúsculo).

* Embora o Java aceite a sintaxe com 'X' maiúsculo, a boa prática e convenção padrão em programação é escrever hexadecimais sempre em **letras minúsculas** (`0x22`, `0x01`, `0x00`).

---

## Conteúdo Complementar e Aprofundamento

**Gerando Colunas Perfeitas Dinamicamente com `String.format()` em Java**

Fazer o espaçamento "na raça" digitando vários espaços manualmente dentro da aspas (`"Bruss Loza                        SENAC Tatuapé"`) funciona para testes rápidos, mas é ruim em sistemas reais, pois se o nome do cliente for maior, o alinhamento quebra!

Podemos usar a função nativa **`String.format()`** do Java para calcular o alinhamento de colunas automaticamente com base na largura da bobina (ex: 48 colunas):

```java
// Exemplo de Função Profissional para Montar 2 Colunas em Bobina de 48 Colunas:
public static String montarLinhaDupla(String esquerda, String direita, int larguraMax) {
    int espacosNecessarios = larguraMax - esquerda.length() - direita.length();
    
    // Se o texto for maior que a linha, trunca para não quebrar o layout
    if (espacosNecessarios < 1) {
        return esquerda.substring(0, larguraMax - direita.length() - 1) + " " + direita + "\n";
    }
    
    // Gera a quantidade exata de espaços para empurrar o texto da direita para a margem
    String espacos = " ".repeat(espacosNecessarios);
    
    return esquerda + espacos + direita + "\n";
}

// Como usar no código:
String linhaFormatada = montarLinhaDupla("Bruss Loza", "SENAC Tatuapé", 48);
saida.write(linhaFormatada.getBytes("CP850"));

```

---

**Resumo Relâmpago**

1. O IP da impressora do laboratório foi atualizado no código para `10.26.45.41`.
2. O comando `0x1B, 0x61, 0x00` redefine o alinhamento da impressora para a margem esquerda.
3. O comando `0x1B, 0x61, 0x01` centraliza todo o texto emitido nas linhas seguintes.
4. O comando `0x1B, 0x61, 0x02` empurra o texto das linhas seguintes para a margem direita.
5. Os comandos de alinhamento ESC/POS afetam a linha inteira, e não palavras isoladas.
6. Para colocar informações em cantos opostos da mesma linha, usamos alinhamento à esquerda + espaços no meio.
7. O caractere `\n` é obrigatório no final de cada instrução para descarregar a linha da memória da impressora.
8. Uma impressora térmica padrão de 80mm aceita em média 48 caracteres por linha em fonte normal.
9. Se a quantidade de caracteres de uma linha ultrapassar a largura do papel, o texto é cortado para a linha de baixo.
10. A codificação `CP850` continua sendo indispensável para a impressão correta de acentos e caracteres especiais.

---

## Guia Rápido de Memorização

**Tabela Rápida de Bytes de Alinhamento**

* **`0x1B, 0x61, 0x00`** ➔ Esquerda (*Left*)
* **`0x1B, 0x61, 0x01`** ➔ Centro (*Center*)
* **`0x1B, 0x61, 0x02`** ➔ Direita (*Right*)

**Fórmula da Linha com Duas Colunas**

```
[Texto Esquerda] + [Espaços em Branco para Preencher] + [Texto Direita] + "\n"

```

---

# Arrays (Vetores), ArrayList e Interface Gráfica (Swing) (Indrodução do Projeto BL-PDV)

**O que é um Array?**

Um **Array**, também chamado de vetor, é uma estrutura de dados que permite armazenar vários valores em uma única variável, organizados por posições chamadas **índices**.

Em vez de criar uma variável para cada informação, podemos agrupar vários dados do mesmo tipo em um Array.

Exemplo sem Array:

```java
String carro1 = "Ferrari";
String carro2 = "Camaro";
String carro3 = "Fusca";
```

Exemplo utilizando Array:

```java
String[] carros = {"Ferrari", "Camaro", "Fusca"};
```

Assim, vários valores são armazenados dentro de uma única estrutura chamada `carros`.

**Características do Array**

- Armazena vários valores.
- Possui índices numéricos.
- O índice começa em `0`.
- Seu tamanho é definido na criação e não pode ser aumentado ou diminuído posteriormente.
- Os elementos armazenados possuem um tipo definido.

**Tipos de estruturas vistos na aula**

| Estrutura | Característica |
|---|---|
| Array (vetor) | Estrutura de tamanho fixo. |
| ArrayList | Estrutura de tamanho dinâmico. |
| Array multidimensional | Estrutura com mais de uma dimensão, como uma matriz. |

---

## Criando o projeto Vetor no Eclipse

Antes de começar:

1. No Eclipse, feche os projetos que estão abertos.
2. Clique com o botão direito em cada projeto.
3. Selecione `Close Project`.

Fechar projetos que não estão sendo utilizados ajuda a organizar o ambiente de trabalho.

**Criando o projeto**

1. Crie um novo `Java Project`.
2. Coloque o nome `Vetor`.
3. Crie um Package com o nome `Vetor`.
4. Dentro do Package, crie uma classe chamada `Vetor1`.
5. Escreva o código da aula.

---

**Classe Vetor1 — Trabalhando com Arrays**

### Código completo

```java
package Vetor;

public class Vetor1 {

    public static void main(String[] args) {

        String[] carros = {
            "ferrari",
            "camaro",
            "fusca",
            "combi",
            "brasilia",
            "porche"
        };

        // MOSTRA O TAMANHO DO ARRAY
        System.out.println("Tamanho do array: " + carros.length);

        // CHAMA A POSIÇÃO DESEJADA
        System.out.println("Carro: " + carros[3]);

        // MODIFICAR O ARRAY
        carros[3] = "gol";
        System.out.println("Carro: " + carros[3]);

        // MOSTRAR TODOS OS DADOS DO ARRAY
        System.out.println("");
        System.out.println("-------------------");
        System.out.println("Carros");
        System.out.println("");

        for (int i = 0; i < carros.length; i++) {
            System.out.println(carros[i]);
        }
    }
}
```

**Criando o Array**

```java
String[] carros = {
    "ferrari",
    "camaro",
    "fusca",
    "combi",
    "brasilia",
    "porche"
};
```

Vamos destrinchar:

- `String`: define o tipo dos valores que serão armazenados. Neste caso, textos.
- `[]`: indica que a variável será um Array.
- `carros`: nome da variável.
- `=`: atribui os valores à variável.
- `{}`: delimitam os elementos que fazem parte do Array.
- `,`: separa cada elemento.

O Array foi criado contendo seis carros.

**Visualizando os índices**

| Índice | Valor |
|---:|---|
| `0` | ferrari |
| `1` | camaro |
| `2` | fusca |
| `3` | combi |
| `4` | brasilia |
| `5` | porche |

O primeiro elemento está na posição `0`, e não na posição `1`.

Por isso, um Array com seis elementos possui índices de `0` até `5`.

---

**Descobrindo o tamanho do Array**

```java
System.out.println("Tamanho do array: " + carros.length);
```

O atributo `length` permite descobrir a quantidade de elementos existentes no Array.

Neste exemplo:

```java
carros.length
```

retorna `6`, porque existem seis carros armazenados.

Resultado:

```text
Tamanho do array: 6
```

## Diferença importante

No Array, utilizamos:

```java
carros.length
```

No `ArrayList`, utilizamos:

```java
contatos.size()
```

O Array utiliza o atributo `length`, enquanto o ArrayList utiliza o método `size()`.

---

**Acessando um elemento pelo índice**

```java
System.out.println("Carro: " + carros[3]);
```

Os colchetes permitem acessar um elemento específico do Array utilizando seu índice.

O índice `3` corresponde ao quarto elemento, porque a contagem começa em zero.

Portanto, o resultado será:

```text
Carro: combi
```

**Como acessar cada posição?**

```java
carros[0] // ferrari
carros[1] // camaro
carros[2] // fusca
carros[3] // combi
carros[4] // brasilia
carros[5] // porche
```

O índice permite acessar diretamente um elemento sem precisar percorrer todos os dados.

---

**Modificando um elemento do Array**

```java
carros[3] = "gol";

System.out.println("Carro: " + carros[3]);
```

O código altera o valor que está armazenado na posição `3`.

Antes:

```text
Índice 3 → combi
```

Depois:

```text
Índice 3 → gol
```

O Array continua com seis elementos. Apenas o valor de uma posição foi substituído.

Resultado:

```text
Carro: gol
```

**Atenção**

Modificar um elemento não significa adicionar um novo elemento.

O Array continua tendo o mesmo tamanho. Estamos apenas substituindo um valor já existente.

---

## Percorrendo o Array com `for`

```java
for (int i = 0; i < carros.length; i++) {
    System.out.println(carros[i]);
}
```

Esse `for` permite percorrer todas as posições do Array e imprimir os valores armazenados.

**Entendendo cada parte**

```java
int i = 0;
```

Cria a variável `i`, que será utilizada como índice, começando na posição zero.

```java
i < carros.length;
```

Define a condição para continuar repetindo.

Enquanto `i` for menor que o tamanho do Array, o laço continuará.

Como `carros.length` vale `6`, os índices válidos são de `0` a `5`.

```java
i++;
```

Incrementa o índice em uma unidade a cada repetição.

O valor de `i` passa por:

`0 → 1 → 2 → 3 → 4 → 5 → 6`

Quando chega a `6`, a condição `6 < 6` é falsa, e o laço termina.

```java
System.out.println(carros[i]);
```

Imprime o elemento correspondente à posição atual.

## Visualização das repetições

| Repetição | `i` | Elemento exibido |
|---:|---:|---|
| 1 | 0 | ferrari |
| 2 | 1 | camaro |
| 3 | 2 | fusca |
| 4 | 3 | gol |
| 5 | 4 | brasilia |
| 6 | 5 | porche |

---

**Resultado completo**

```text
Tamanho do array: 6
Carro: combi
Carro: gol

-------------------
Carros

ferrari
camaro
fusca
gol
brasilia
porche
```

O primeiro `Carro: combi` aparece antes da alteração. O segundo `Carro: gol` aparece depois da substituição.

---

# Exercício — Jogo de Carta

Agora vamos utilizar Arrays para sortear uma carta de um baralho.

### Código completo

```java
package Vetor;

public class JogoCarta {

    public static void main(String[] args) {

        String[] nipes = {
            "Ouros",
            "Copas",
            "Espadas",
            "Paus"
        };

        String[] faces = {
            "Az",
            "2",
            "3",
            "4",
            "5",
            "6",
            "7",
            "8",
            "9",
            "10",
            "Valete",
            "Dama",
            "Rei"
        };

        String nipe = nipes[(int) (Math.random() * 4)];

        String face = faces[(int) (Math.random() * faces.length)];

        System.out.println(face + " de " + nipe);
    }
}
```

<text color="success" weight="medium">Correção de nomenclatura:</text> na lista original estava `Valente`. O nome tradicional da carta é `Valete`, então foi corrigido no código.

**Criando os Arrays**

```java
String[] nipes = {"Ouros", "Copas", "Espadas", "Paus"};
```

Armazena os quatro naipes de um baralho.

| Índice | Nipe |
|---:|---|
| 0 | Ouros |
| 1 | Copas |
| 2 | Espadas |
| 3 | Paus |

```java
String[] faces = {
    "Az", "2", "3", "4", "5", "6", "7",
    "8", "9", "10", "Valete", "Dama", "Rei"
};
```

Armazena as treze faces possíveis.

São treze valores: o Ás, os números de 2 a 10 e as três figuras.

---

## Entendendo `Math.random()`

```java
Math.random()
```

Gera um número decimal aleatório maior ou igual a zero e menor que um.

Exemplos possíveis:

```text
0.1254
0.7231
0.9842
0.0017
```

O valor `1.0` não é incluído.

**Multiplicando por 4**

```java
Math.random() * 4
```

O resultado estará entre `0.0` e um valor menor que `4.0`.

Por exemplo:

| Número aleatório | Multiplicado por 4 |
|---:|---:|
| 0.10 | 0.40 |
| 0.30 | 1.20 |
| 0.60 | 2.40 |
| 0.90 | 3.60 |

---

**Convertendo para inteiro com `(int)`**

```java
(int) (Math.random() * 4)
```

O `(int)` realiza uma conversão de tipo, chamada **casting**, transformando o número decimal em inteiro.

Na conversão de `double` para `int`, as casas decimais são descartadas.

Exemplos:

| Valor decimal | Resultado em `int` |
|---:|---:|
| 0.40 | 0 |
| 1.20 | 1 |
| 2.40 | 2 |
| 3.60 | 3 |

Dessa forma, conseguimos gerar índices entre `0` e `3`, que são as posições válidas do Array `nipes`.

---

**Sorteando o naipe**

```java
String nipe = nipes[(int) (Math.random() * 4)];
```

Essa linha realiza três operações:

1. Gera um número aleatório.
2. Converte o resultado para inteiro.
3. Utiliza o inteiro como índice para acessar um elemento do Array `nipes`.

Exemplo:

Se o número sorteado for `2`, o programa acessará:

```java
nipes[2]
```

Resultado:

```text
Espadas
```

O valor encontrado é armazenado na variável `nipe`.

---

**Sorteando a face**

```java
String face = faces[(int) (Math.random() * faces.length)];
```

Essa linha utiliza a mesma lógica, mas em vez de multiplicar diretamente por `4`, utiliza:

```java
faces.length
```

Como o Array possui treze elementos, `faces.length` vale `13`.

O sorteio produzirá um índice entre `0` e `12`.

### Por que usar `faces.length`?

Porque o código se adapta automaticamente ao tamanho do Array.

Se adicionarmos ou removermos elementos, não precisaremos alterar manualmente o número utilizado no sorteio.

Essa é uma prática melhor do que deixar o número fixo.

---

**Exibindo a carta sorteada**

```java
System.out.println(face + " de " + nipe);
```

O operador `+` concatena os textos.

Exemplo:

```text
Rei de Copas
```

Outros resultados possíveis:

```text
Az de Ouros
10 de Espadas
Dama de Paus
Valete de Copas
```

A cada execução, a carta pode ser diferente.

**Observação importante**

Esse código sorteia uma face e um naipe de maneira independente. Portanto, ele pode gerar qualquer combinação de 52 cartas.

Porém, se fizermos vários sorteios consecutivos, uma mesma carta poderá aparecer novamente, pois o programa não controla quais cartas já foram sorteadas.

---

# ArrayList — Vetor Dinâmico

**O que é ArrayList?**

O `ArrayList` é uma estrutura de dados da linguagem Java que permite armazenar vários elementos e alterar seu tamanho dinamicamente.

Diferentemente do Array tradicional, ele pode crescer ou diminuir conforme adicionamos ou removemos elementos.

## Comparação

| Array | ArrayList |
|---|---|
| Tamanho fixo. | Tamanho dinâmico. |
| Usa `length`. | Usa `size()`. |
| Acessa elementos com `[índice]`. | Acessa elementos com `get(índice)`. |
| Modifica com `array[índice] = valor`. | Modifica com `set(índice, valor)`. |
| Não possui `add()` próprio. | Utiliza `add()` para adicionar. |
| Não possui `remove()` próprio. | Utiliza `remove()` para remover. |

O Array é útil quando sabemos previamente a quantidade de elementos ou quando ela não precisa mudar.

O ArrayList é útil quando a quantidade de elementos pode variar, como listas de contatos, produtos, alunos ou registros.

---

**Criando o projeto ArrayLista**

No Eclipse:

1. Crie uma classe chamada `ArrayLista`.
2. Utilize o Package `Vetor`.
3. Importe a biblioteca `ArrayList`.
4. Escreva o código abaixo.

### Código completo

```java
package Vetor;

import java.util.ArrayList;

public class ArrayLista {

    public static void main(String[] args) {

        ArrayList<String> contatos = new ArrayList<>();

        // ADICIONANDO DADOS
        contatos.add("Bruss Loza");
        contatos.add("11 1234-5678");
        contatos.add("bruasssloza@email.com");

        contatos.add("Sirlene Sanches");
        contatos.add("11 1234-1234");
        contatos.add("sirlenesanches@email.com");

        contatos.add("Leandro Ramos");
        contatos.add("11 8765-4321");
        contatos.add("ramos@email.com");

        // SABER O TAMANHO DO ARRAY
        System.out.println("Tamanho do array: " + contatos.size());
        System.out.println(contatos);

        // ACHAR ALGUM DADO
        System.out.println("Email -> Sirlene Sanches: (índice[5]) "
                + contatos.get(5));

        // TRAZER TODOS OS DADOS
        System.out.println("");
        System.out.println("===============================");

        for (int i = 0; i < contatos.size(); i++) {
            System.out.println(contatos.get(i));
        }
    }
}
```

---

**Importando a biblioteca**

```java
import java.util.ArrayList;
```

O `ArrayList` pertence ao pacote `java.util`.

O `import` permite utilizar a classe `ArrayList` no código sem precisar escrever seu nome completo com o pacote toda vez.

---

**Criando o ArrayList**

```java
ArrayList<String> contatos = new ArrayList<>();
```

Vamos entender:

- `ArrayList`: define a estrutura de dados que será utilizada.
- `<String>`: define que os elementos armazenados serão do tipo String.
- `contatos`: nome da variável.
- `new ArrayList<>()`: cria uma nova lista dinâmica.

O uso de `<String>` é chamado de **generics**. Ele define o tipo de elemento que a lista pode armazenar, ajudando a evitar erros de tipo.

Neste caso, a lista armazenará textos.

---

**Adicionando dados com `add()`**

```java
contatos.add("Bruss Loza");
contatos.add("11 1234-5678");
contatos.add("bruasssloza@email.com");
```

O método `add()` adiciona um elemento ao final da lista.

Cada chamada adiciona um novo elemento e aumenta a quantidade de itens da lista.

Depois de adicionar os três primeiros dados:

| Índice | Elemento |
|---:|---|
| 0 | Bruss Loza |
| 1 | 11 1234-5678 |
| 2 | bruasssloza@email.com |

Depois são adicionados os dados da Sirlene:

| Índice | Elemento |
|---:|---|
| 3 | Sirlene Sanches |
| 4 | 11 1234-1234 |
| 5 | sirlenesanches@email.com |

Depois são adicionados os dados do Leandro:

| Índice | Elemento |
|---:|---|
| 6 | Leandro Ramos |
| 7 | 11 8765-4321 |
| 8 | ramos@email.com |

No final, o ArrayList contém nove elementos.

**Importante:** neste exercício, cada contato ocupa três posições separadas. A lista não está armazenando um contato como um único objeto, mas sim nome, telefone e e-mail como elementos independentes.

---

**Descobrindo o tamanho com `size()`**

```java
System.out.println("Tamanho do array: " + contatos.size());
```

O método `size()` retorna a quantidade de elementos existentes no ArrayList.

Como foram adicionados nove elementos:

```text
Tamanho do array: 9
```

**Diferença entre `length` e `size()`**

```java
carros.length
```

Utilizado no Array.

```java
contatos.size()
```

Utilizado no ArrayList.

Não devemos confundir os dois.

---

**Exibindo o ArrayList inteiro**

```java
System.out.println(contatos);
```

Quando imprimimos um ArrayList diretamente, o Java apresenta os elementos da lista entre colchetes, separados por vírgulas.

Resultado:

```text
[Bruss Loza, 11 1234-5678, bruasssloza@email.com, Sirlene Sanches, 11 1234-1234, sirlenesanches@email.com, Leandro Ramos, 11 8765-4321, ramos@email.com]
```

Essa forma é útil para visualizar rapidamente todos os elementos, mas não é a melhor maneira de formatar os dados para o usuário.

---

**Encontrando um elemento com `get()`**

```java
contatos.get(5)
```

O método `get()` permite acessar um elemento utilizando seu índice.

No exercício, o índice `5` contém:

```text
sirlenesanches@email.com
```

Por isso:

```java
System.out.println("Email -> Sirlene Sanches: (índice[5]) "
        + contatos.get(5));
```

Resultado:

```text
Email -> Sirlene Sanches: (índice[5]) sirlenesanches@email.com
```

**Cuidado com os índices**

Se tentarmos acessar uma posição que não existe, ocorrerá um erro chamado:

```text
IndexOutOfBoundsException
```

Por exemplo, uma lista com nove elementos possui índices de `0` até `8`.

Acessar `contatos.get(9)` provocará um erro.

---

## Percorrendo o ArrayList com `for`

```java
for (int i = 0; i < contatos.size(); i++) {
    System.out.println(contatos.get(i));
}
```

O funcionamento é parecido com o `for` utilizado no Array.

A diferença é que:

- No Array, utilizamos `carros.length`.
- No ArrayList, utilizamos `contatos.size()`.
- No Array, acessamos com `carros[i]`.
- No ArrayList, acessamos com `contatos.get(i)`.

O laço começa em zero, percorre todos os índices existentes e imprime cada elemento.

Resultado:

```text
Bruss Loza
11 1234-5678
bruasssloza@email.com
Sirlene Sanches
11 1234-1234
sirlenesanches@email.com
Leandro Ramos
11 8765-4321
ramos@email.com
```

---

## Outros métodos importantes do ArrayList

**Adicionar**

```java
contatos.add("Novo contato");
```

Adiciona um elemento ao final da lista.

**Consultar**

```java
contatos.get(0);
```

Retorna o elemento que está no índice zero.

**Modificar**

```java
contatos.set(0, "Novo nome");
```

Substitui o elemento que está no índice zero.

**Remover**

```java
contatos.remove(0);
```

Remove o elemento que está no índice zero.

**Verificar quantidade**

```java
contatos.size();
```

Retorna a quantidade de elementos.

**Verificar se existe um elemento**

```java
contatos.contains("Bruss Loza");
```

Retorna `true` se o elemento estiver na lista e `false` caso contrário.

Esses métodos são fundamentais para trabalhar com listas dinâmicas em Java.

---

**Encerrando o projeto Vetor**

Depois de finalizar os exercícios:

1. Clique com o botão direito no projeto `Vetor`.
2. Selecione `Close Project`.

Agora será iniciado outro projeto, voltado para interface gráfica e futuramente integração com banco de dados.

---

# Introdução ao projeto BLPVD

Nesta etapa da aula, vamos criar um novo projeto Java chamado `blpvd`.

O objetivo inicial é criar uma janela gráfica utilizando o **Swing**, com auxílio do **WindowBuilder**, e instalar a biblioteca **FlatLaf** para personalização visual.

**Tecnologias utilizadas**

| Tecnologia | Função |
|---|---|
| Java | Linguagem utilizada para desenvolver a aplicação. |
| Swing | Biblioteca Java para criação de interfaces gráficas. |
| JFrame | Estrutura principal de uma janela gráfica. |
| WindowBuilder | Ferramenta visual para criar interfaces no Eclipse. |
| FlatLaf | Biblioteca para personalizar a aparência dos componentes Swing. |

---

## Criando o projeto BLPVD no Eclipse

**Passo 1 — Criar um Java Project**

No Eclipse:

1. Crie um novo `Java Project`.
2. Coloque o nome:

```text
blpvd
```

3. Finalize a criação do projeto.

---

**Passo 2 — Criar o Package `view`**

Dentro do projeto `blpvd`, crie um Package chamado:

```text
view
```

O nome `view` significa visualização.

É comum utilizar esse nome para organizar as classes responsáveis pelas telas e interfaces gráficas da aplicação.

---

**Criando a janela com WindowBuilder**

O WindowBuilder permite criar interfaces gráficas utilizando uma ferramenta visual, facilitando a construção de janelas e componentes.

**Passos**

1. Clique com o botão direito no Package `view`.
2. Selecione `New`.
3. Selecione `Other`.
4. Procure por `WindowBuilder`.
5. Entre em `Swing Designer`.
6. Selecione `JFrame`.
7. Clique duas vezes na opção.
8. No campo `Name`, coloque:

```text
Main
```

A classe será criada com o nome `Main`.

O Eclipse gerará uma estrutura de código para a janela.

**O que é JFrame?**

O `JFrame` é uma classe do Swing utilizada para criar uma janela principal de uma aplicação desktop.

É a estrutura que pode conter botões, campos de texto, menus, tabelas e outros componentes.

Exemplos de aplicações que podem utilizar JFrame:

- Sistema de cadastro.
- Sistema de vendas.
- Controle de estoque.
- Sistema de biblioteca.
- Aplicação de gerenciamento.

---

**Alternando entre Source e Design**

Na parte inferior do editor, haverá opções como:

- `Source`
- `Design`

**Source**

Exibe o código Java da interface.

É onde podemos visualizar e modificar a programação da janela.

**Design**

Exibe a interface gráfica visualmente.

Permite posicionar e configurar componentes sem precisar construir toda a interface manualmente por código.

O WindowBuilder trabalha com essas duas visualizações, permitindo que as alterações visuais sejam representadas no código Java.

---

# Instalando a biblioteca FlatLaf

**O que é FlatLaf?**

O FlatLaf é uma biblioteca que permite modificar a aparência dos componentes Swing, proporcionando uma interface mais moderna.

O Swing possui uma aparência padrão que pode ser modificada utilizando diferentes estilos.

O FlatLaf permite utilizar estilos visuais, como temas claros e escuros.

## Passo 1 — Baixar o arquivo

Baixe o arquivo da biblioteca:

```text
flatlaf.jar
```

Um arquivo `.jar` é um pacote utilizado no Java para reunir classes, recursos e componentes que podem ser utilizados em aplicações.

**Passo 2 — Criar a pasta `lib`**

No Eclipse:

1. Clique com o botão direito no projeto `blpvd`.
2. Selecione `New`.
3. Selecione `Folder`.
4. Coloque o nome:

```text
lib
```

5. Clique em `Finish`.

A pasta `lib` será utilizada para armazenar bibliotecas externas do projeto.

**Passo 3 — Colocar o FlatLaf na pasta**

Arraste o arquivo `flatlaf.jar` para dentro da pasta `lib`.

A estrutura ficará semelhante a:

```text
blpvd
│
├── src
│   └── view
│       └── Main.java
│
└── lib
    └── flatlaf.jar
```

**Passo 4 — Adicionar ao Build Path**

1. Clique com o botão direito no arquivo `flatlaf.jar`.
2. Selecione `Build Path`.
3. Clique em `Add to Build Path`.

O Eclipse adicionará a biblioteca ao caminho de compilação do projeto.

**O que é Build Path?**

O Build Path define quais bibliotecas e recursos o projeto Java pode utilizar durante a compilação e execução.

Quando adicionamos o FlatLaf ao Build Path, o Java passa a reconhecer suas classes, permitindo utilizá-las no código.

**Importante:** colocar um arquivo `.jar` na pasta do projeto não significa automaticamente que o Java está utilizando essa biblioteca. É necessário adicioná-la ao Build Path ou configurar o projeto de outra maneira.

---

**Configurando o tamanho da janela**

Na visualização `Design`, clique no `JFrame` principal.

Nas propriedades, configure o tamanho da janela para:

```text
Width: 800
Height: 600
```

Isso define as dimensões da janela.

Uma janela de 800 × 600 possui:

- 800 pixels de largura.
- 600 pixels de altura.

---

**Desativando o redimensionamento**

Nas propriedades do `JFrame`, procure:

```text
resizable
```

Altere o valor para:

```text
false
```

Isso impede que o usuário altere manualmente o tamanho da janela arrastando suas bordas.

**Comparação**

| Valor | Comportamento |
|---|---|
| `true` | Permite redimensionar a janela. |
| `false` | Impede redimensionar a janela. |

---

**Adicionando um ícone à janela**

Agora vamos configurar um ícone para a janela da aplicação.

**Passos**

1. Procure uma imagem com resolução de `64 × 64` pixels.
2. Clique no `JFrame` na visualização Design.
3. Nas propriedades, procure:

```text
iconImage
```

4. Clique nos três pontos (`...`).
5. Selecione a primeira opção, conforme a configuração apresentada na aula.
6. Procure e selecione a imagem.
7. Confirme clicando em `OK`.

**O que é `iconImage`?**

É a propriedade que define a imagem utilizada como ícone da janela.

O ícone pode aparecer na barra de título, na barra de tarefas ou em outros locais, dependendo do sistema operacional e da configuração da janela.

A imagem de 64 × 64 pixels é uma dimensão recomendada para o exercício, mas não é uma exigência universal do Java.

---

**Organização inicial do projeto BLPVD**

Ao final dessa etapa, a estrutura do projeto deve estar semelhante a:

```text
blpvd
│
├── src
│   └── view
│       └── Main.java
│
├── lib
│   └── flatlaf.jar
│
└── Referenced Libraries
    └── flatlaf.jar
```

A pasta `src` contém o código-fonte Java.

A pasta `view` organiza as classes relacionadas à interface.

A pasta `lib` armazena a biblioteca externa.

`Referenced Libraries` representa as bibliotecas reconhecidas e adicionadas ao projeto pelo Eclipse.

---

**O que será desenvolvido posteriormente?**

A aula está preparando o ambiente para um sistema Java com interface gráfica e conexão com banco de dados.

Até aqui, foram trabalhados:

- Arrays.
- ArrayList.
- Índices.
- Manipulação de elementos.
- Laços de repetição para percorrer estruturas.
- Sorteio de elementos com `Math.random()`.
- Criação de projetos Java no Eclipse.
- Criação de Packages e Classes.
- Introdução ao Swing.
- Criação de uma janela com JFrame.
- Utilização do WindowBuilder.
- Instalação de bibliotecas externas com `.jar`.
- Configuração de propriedades de uma janela.

Ainda não foi realizada a conexão com o banco de dados neste trecho da aula. A estrutura está sendo preparada para as próximas etapas.

---

**Resumo Relâmpago**

1. Array é uma estrutura que armazena vários valores e possui tamanho fixo.
2. Os índices de Arrays e ArrayLists começam em `0`.
3. `length` informa a quantidade de elementos de um Array.
4. `carros[3]` acessa o elemento que está no índice 3.
5. Arrays podem ter seus elementos modificados, mas não seu tamanho original.
6. ArrayList é uma estrutura dinâmica que pode crescer e diminuir.
7. `add()`, `get()`, `set()`, `remove()` e `size()` são métodos importantes do ArrayList.
8. `Math.random()` gera valores aleatórios, e o casting `(int)` converte o resultado em inteiro.
9. Swing e JFrame permitem criar interfaces gráficas, enquanto WindowBuilder facilita a construção visual.
10. FlatLaf é uma biblioteca de aparência para Swing, e deve ser adicionada ao Build Path para ser utilizada no projeto.

---

# JDBC, MySQL e Interface Gráfica (BL-PDV)

**Configurando o título da janela**

Continuando a configuração do `JFrame` no WindowBuilder:

1. Clique na janela principal na aba `Design`.
2. Procure a propriedade `title`.
3. Clique nos três pontos.
4. Digite o título:

```text
BL-PDV
```

5. Clique em `OK`.

A propriedade `title` define o título que será exibido na barra superior da janela.

---

# JDBC — Conexão entre Java e Banco de Dados

**O que é JDBC?**

**JDBC (Java Database Connectivity)** é uma API do Java que permite que aplicações Java se comuniquem com bancos de dados.

Por meio do JDBC, um programa Java pode:

- Conectar-se a um banco de dados.
- Executar comandos SQL.
- Consultar informações.
- Inserir registros.
- Alterar dados.
- Excluir registros.
- Receber resultados das consultas.

Por exemplo, um sistema de ponto de venda (PDV) pode utilizar Java para cadastrar produtos, consultar preços, registrar vendas e armazenar informações no MySQL.

**Como funciona a comunicação?**

<box border radius="lg" padding={3} gap={1}>
  <box background="#DCEBFA" theme="light" padding={2} radius="md" align="center">
    **Aplicação Java — BL-PDV**
    <caption>Interface gráfica e código do sistema</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" size="xl"/>
  </box>
  <box background="#E7E1F5" theme="light" padding={2} radius="md" align="center">
    **JDBC + MySQL Connector/J**
    <caption>API e driver de comunicação</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" size="xl"/>
  </box>
  <box background="#DDEBDD" theme="light" padding={2} radius="md" align="center">
    **Banco de Dados MySQL**
    <caption>Armazenamento e execução de SQL</caption>
  </box>
</box>

O Java utiliza o JDBC para solicitar operações ao banco de dados. O driver do MySQL traduz a comunicação necessária para que a aplicação consiga trabalhar com o banco.

## Principais componentes do JDBC

Na aula foram apresentados componentes relacionados à conexão:

| Classe/Interface | Função |
|---|---|
| `DriverManager` | Gerencia os drivers e ajuda a estabelecer conexões. |
| `Connection` | Representa uma conexão estabelecida com o banco de dados. |
| `Statement` | Executa instruções SQL. |
| `ResultSet` | Armazena os resultados de consultas SQL, permitindo percorrê-los. |

Esses componentes serão utilizados conforme o sistema for desenvolvido.

---

## Instalando o MySQL Connector/J

**O que é MySQL Connector/J?**

O **MySQL Connector/J** é o driver JDBC oficial para comunicação entre aplicações Java e bancos de dados MySQL.

O Java possui a API JDBC, mas precisa do driver correspondente para se comunicar adequadamente com o MySQL.

Pense no JDBC como uma linguagem comum de comunicação e no Connector/J como o componente que permite ao Java conversar especificamente com o MySQL.

## Passo a passo da instalação

**Acessar o site do MySQL**

No navegador:

1. Entre no site oficial do MySQL.
2. Acesse `Downloads`.
3. Selecione `MySQL Community (GPL)`.
4. Procure por `Connector/J`.

**Selecionar a versão**

Na aula, foi utilizada a versão:

```text
8.4.0
```

Selecione a plataforma:

```text
Platform Independent
```

Essa opção permite baixar o pacote que não está limitado a um sistema operacional específico.

**Baixar e extrair**

Baixe o arquivo ZIP e extraia seu conteúdo.

Dentro da pasta extraída, procure o arquivo:

```text
mysql-connector-j-8.4.0.jar
```

A extensão `.jar` representa um pacote Java que contém classes e recursos necessários para a biblioteca.

**Mostrar as extensões de arquivos no Windows**

Caso o Windows não esteja mostrando `.jar`:

1. Abra o Explorador de Arquivos.
2. Clique em `Visualizar`.
3. Entre em `Mostrar`.
4. Marque `Extensões de nome de arquivos`.

Assim será possível identificar o arquivo correto.

## Adicionar o Connector/J ao projeto

No Eclipse:

1. Abra o projeto `blpvd`.
2. Arraste o arquivo `mysql-connector-j-8.4.0.jar` para a pasta `lib`.
3. Clique com o botão direito no arquivo.
4. Selecione `Build Path`.
5. Clique em `Add to Build Path`.

O driver passará a fazer parte das bibliotecas utilizadas pelo projeto.

## Estrutura atual do projeto

```text
blpvd
│
├── src
│   └── view
│       └── Main.java
│
├── lib
│   ├── flatlaf.jar
│   └── mysql-connector-j-8.4.0.jar
│
└── Referenced Libraries
    ├── flatlaf.jar
    └── mysql-connector-j-8.4.0.jar
```

---

## Criando o banco de dados no MySQL Workbench

Agora vamos preparar o banco de dados que será utilizado pelo sistema Java.

Abra o MySQL Workbench e conecte-se à conexão que já estava sendo utilizada nas aulas.

**Criando o banco**

Execute o comando:

```sql
CREATE DATABASE blpdv
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```

**Explicação**

- `CREATE DATABASE`: cria um banco de dados.
- `blpdv`: nome do banco de dados.
- `DEFAULT CHARACTER SET utf8`: define a codificação padrão.
- `DEFAULT COLLATE utf8_general_ci`: define a regra de comparação e ordenação de textos.

A collation `utf8_general_ci` é uma configuração que permite comparações de texto sem diferenciar maiúsculas e minúsculas em muitos casos.

> **Atenção ao nome:** mantenha o nome do banco exatamente igual em todos os lugares. Nesta aula, utilizaremos `blpdv` no SQL e na URL do Java.

**Selecionando o banco**

```sql
USE blpdv;
```

O comando `USE` seleciona o banco de dados que será utilizado nos comandos SQL seguintes.

Assim, não será necessário escrever o nome do banco antes de cada tabela.

---

## Criando a tabela fornecedores

Execute:

```sql
CREATE TABLE fornecedores (
    idFornecedor INT AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    fone VARCHAR(20) NOT NULL,
    email VARCHAR(50),
    site VARCHAR(100),
    PRIMARY KEY (idFornecedor)
) DEFAULT CHARSET = utf8;
```

**Entendendo a estrutura da tabela**

| Campo | Tipo | Descrição |
|---|---|---|
| `idFornecedor` | `INT` | Identificador numérico do fornecedor. |
| `nome` | `VARCHAR(50)` | Nome do fornecedor, com até 50 caracteres. |
| `fone` | `VARCHAR(20)` | Telefone do fornecedor. |
| `email` | `VARCHAR(50)` | E-mail do fornecedor. |
| `site` | `VARCHAR(100)` | Endereço do site do fornecedor. |

**`INT`**

Armazena números inteiros.

**`AUTO_INCREMENT`**

Faz o MySQL gerar automaticamente um novo número para o identificador conforme os registros são inseridos.

Exemplo:

| idFornecedor | nome |
|---:|---|
| 1 | Fornecedor A |
| 2 | Fornecedor B |
| 3 | Fornecedor C |

Não precisamos inserir manualmente o identificador em cada cadastro.

**`VARCHAR(n)`**

Armazena textos com tamanho variável, limitado ao número definido.

Por exemplo:

```sql
nome VARCHAR(50)
```

Permite armazenar um texto com até 50 caracteres.

**`NOT NULL`**

Indica que o campo precisa receber um valor, não podendo ficar nulo.

Na tabela:

- `nome` é obrigatório.
- `fone` é obrigatório.
- `email` pode ficar sem valor.
- `site` pode ficar sem valor.

**`PRIMARY KEY`**

Define a chave primária da tabela.

O campo `idFornecedor` identifica cada fornecedor de forma única. Dois fornecedores não podem possuir a mesma chave primária.

---

## Criando a classe Database

Agora voltaremos ao Eclipse para criar a classe responsável pela conexão com o banco de dados.

**Passo a passo**

1. Abra o projeto `blpvd`.
2. Dentro de `src`, crie um Package chamado:

```text
database
```

3. Dentro dele, crie uma classe chamada:

```text
Database
```

Essa classe será responsável por centralizar as informações e os métodos de conexão com o MySQL.

### Código inicial

```java
package database;

import java.sql.Connection;
import java.sql.DriverManager;

public class Database {

    // INFORMAÇÕES DO BANCO DE DADOS
    private String driver = "com.mysql.cj.jdbc.Driver";
    private String url = "jdbc:mysql://localhost/blpdv";
    private String user = "root";
    private String password = "";

    public Connection conectar() {
        try {
            Class.forName(driver);
            return DriverManager.getConnection(url, user, password);

        } catch (Exception e) {
            System.out.println(e);
            return null;
        }
    }
}
```

---

**Entendendo o código Database**

**Importando as classes**

```java
import java.sql.Connection;
import java.sql.DriverManager;
```

**`Connection`**

Representa a conexão com o banco de dados.

Quando a conexão é estabelecida, podemos utilizá-la para realizar operações SQL.

**`DriverManager`**

É uma classe responsável por gerenciar os drivers JDBC e fornecer conexões com bancos de dados.

---

**Informações de conexão**

```java
private String driver = "com.mysql.cj.jdbc.Driver";
```

Armazena o nome da classe do driver JDBC do MySQL.

O Connector/J disponibiliza essa classe para que a aplicação Java possa utilizar o driver.

---

```java
private String url = "jdbc:mysql://localhost/blpdv";
```

A URL informa ao Java como localizar o banco de dados.

Vamos separar:

| Parte | Significado |
|---|---|
| `jdbc` | Indica o uso da API JDBC. |
| `mysql` | Indica o banco de dados MySQL. |
| `localhost` | Indica que o servidor está na própria máquina. |
| `blpdv` | Nome do banco de dados que será acessado. |

Se o MySQL estiver instalado no próprio computador, `localhost` representa a máquina local.

---

```java
private String user = "root";
```

Define o usuário que será utilizado para acessar o banco de dados.

Neste caso, o usuário é `root`.

---

```java
private String password = "";
```

Define a senha do usuário.

Na configuração utilizada em aula, a senha está vazia.

Em outros ambientes, o usuário pode possuir uma senha, e ela deverá ser informada corretamente.

**Segurança:** em aplicações reais, não é recomendado manter credenciais diretamente no código-fonte.

---

## Método `conectar()`

```java
public Connection conectar() {
    try {
        Class.forName(driver);
        return DriverManager.getConnection(url, user, password);

    } catch (Exception e) {
        System.out.println(e);
        return null;
    }
}
```

Esse método tenta estabelecer uma conexão com o banco de dados.

**`public Connection conectar()`**

- `public`: permite que outras classes acessem o método.
- `Connection`: define o tipo de retorno.
- `conectar()`: nome do método.

Se a conexão for estabelecida, ele retorna um objeto `Connection`.

Se ocorrer uma falha, retorna `null`.

---

## Bloco `try`

```java
try {
```

O `try` contém instruções que podem gerar exceções.

Como a conexão depende de várias condições, como banco ativo, driver instalado e credenciais corretas, existe a possibilidade de ocorrer um erro.

---

## Carregando o driver

```java
Class.forName(driver);
```

Solicita o carregamento da classe do driver JDBC especificada pela variável `driver`.

No projeto, o nome é:

```text
com.mysql.cj.jdbc.Driver
```

Essa classe pertence ao MySQL Connector/J.

**Observação:** em versões modernas do JDBC, o driver normalmente é carregado automaticamente quando está disponível no classpath. O comando `Class.forName()` ainda é utilizado em muitos exemplos didáticos e pode ser mantido na aula.

---

## Estabelecendo a conexão

```java
return DriverManager.getConnection(url, user, password);
```

O `DriverManager` tenta estabelecer a conexão utilizando:

- URL.
- Usuário.
- Senha.

Se conseguir, retorna um objeto `Connection`.

Esse objeto representa a conexão que poderá ser utilizada pela aplicação.

---

**Tratando erros**

```java
catch (Exception e) {
    System.out.println(e);
    return null;
}
```

Se ocorrer algum erro:

1. O programa entra no `catch`.
2. O erro é exibido no console.
3. O método retorna `null`.

O retorno `null` indica que não foi possível obter uma conexão válida.

Exemplos de problemas:

- Banco de dados inexistente.
- MySQL desligado.
- Driver não instalado.
- Usuário incorreto.
- Senha incorreta.
- Problema de rede.

---

## Criando o método testarConexao()

Agora vamos adicionar um método que verifica se a conexão com o MySQL está funcionando.

Código atualizado:

```java
package database;

import java.sql.Connection;
import java.sql.DriverManager;

public class Database {

    // INFORMAÇÕES DO BANCO DE DADOS
    private String driver = "com.mysql.cj.jdbc.Driver";
    private String url = "jdbc:mysql://localhost/blpdv";
    private String user = "root";
    private String password = "";

    public Connection conectar() {
        try {
            Class.forName(driver);
            return DriverManager.getConnection(url, user, password);

        } catch (Exception e) {
            System.out.println(e);
            return null;
        }
    }

    // MÉTODO PARA TESTAR A CONEXÃO COM O BANCO (STATUS)
    public boolean testarConexao() {
        Connection con = conectar();

        if (con == null) {
            return false;
        }

        try {
            con.close();
            return true;

        } catch (Exception e) {
            System.out.println(e);
            return false;
        }
    }
}
```

## Criando a conexão

```java
Connection con = conectar();
```

Chama o método `conectar()` e guarda o resultado na variável `con`.

Se a conexão funcionar, `con` receberá um objeto Connection.

Se falhar, `con` receberá `null`.

---

## Verificando se a conexão falhou

```java
if (con == null) {
    return false;
}
```

Verifica se a variável `con` está vazia, ou seja, se não recebeu uma conexão válida.

Se estiver `null`, o método retorna:

```java
false
```

Isso representa que o teste de conexão falhou.

O método termina imediatamente, sem tentar fechar uma conexão inexistente.

---

## Fechando a conexão

```java
con.close();
```

Fecha a conexão que foi aberta durante o teste.

Como o objetivo é apenas verificar se o banco está acessível, não precisamos manter essa conexão aberta.

Fechar conexões evita desperdício de recursos.

---

## Retornando `true`

```java
return true;
```

Se a conexão foi estabelecida e conseguiu ser fechada sem gerar uma exceção, o método retorna `true`.

Neste exercício, isso representa que o teste de conexão foi bem-sucedido.

---

## Tratando erros ao fechar

```java
catch (Exception e) {
    System.out.println(e);
    return false;
}
```

Caso ocorra um erro durante o fechamento da conexão:

- O erro é exibido.
- O método retorna `false`.

**Resumo do funcionamento**

| Situação | Retorno |
|---|---|
| Não conseguiu conectar | `false` |
| Conseguiu conectar e fechar | `true` |
| Erro ao fechar | `false` |

---

## Atualizando a classe Main

Agora vamos utilizar o método `testarConexao()` na interface gráfica para mostrar o status do banco de dados.

### Código completo atualizado

```java
package view;

import java.awt.EventQueue;
import java.awt.Toolkit;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;
import javax.swing.JLabel;
import javax.swing.ImageIcon;
import java.awt.Font;
import java.awt.Color;
import javax.swing.SwingConstants;

public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;

    // CRIAÇÃO
    Database db = new Database();

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Main frame = new Main();
                    frame.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Create the frame.
     */
    public Main() {

        setTitle("BL-PDV");

        setIconImage(
                Toolkit.getDefaultToolkit().getImage(
                        Main.class.getResource("/img/blpvd.png")
                )
        );

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
        setContentPane(contentPane);
        contentPane.setLayout(null);

        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(
                new ImageIcon(Main.class.getResource("/img/banco.jpg"))
        );
        lblDataBase.setBounds(10, 523, 15, 23);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("Bruss");
        lblMysql.setBounds(26, 538, 26, 8);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(56, 538, 7, 8);
        contentPane.add(lblStatus);

        if (db.testarConexao() == true) {

            System.out.println("Banco Conectado");

            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);

        } else {

            System.out.println("Erro na Conexão");

            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }
    }
}
```

---

**Entendendo as alterações da Main**

**Importando os componentes**

```java
import javax.swing.JLabel;
import javax.swing.ImageIcon;
import java.awt.Font;
import java.awt.Color;
import javax.swing.SwingConstants;
```

Essas importações permitem utilizar os novos elementos visuais.

| Classe | Função |
|---|---|
| `JLabel` | Exibe textos ou imagens. |
| `ImageIcon` | Representa uma imagem que pode ser utilizada em componentes Swing. |
| `Font` | Define características da fonte, como tamanho e estilo. |
| `Color` | Define cores. |
| `SwingConstants` | Fornece constantes para alinhamentos, como centralização. |

---

## Criando o objeto Database

```java
Database db = new Database();
```

Cria um objeto da classe `Database`.

Esse objeto permite acessar os métodos que foram definidos na classe Database.

Por exemplo:

```java
db.conectar();
```

ou:

```java
db.testarConexao();
```

A variável `db` será utilizada para verificar o estado da conexão com o banco.

---

## Configurando o FlatLaf

```java
FlatLightLaf.setup();
```

Inicializa o tema claro da biblioteca FlatLaf.

Isso altera a aparência visual dos componentes Swing para utilizar o estilo da biblioteca.

Esse comando é executado antes da criação da janela.

---

**Criando a janela**

```java
Main frame = new Main();
frame.setVisible(true);
```

A primeira linha cria um objeto da classe `Main`, que é a própria janela.

A segunda linha torna a janela visível.

Sem `setVisible(true)`, a janela seria criada, mas não apareceria na tela.

---

**Configurando o título**

```java
setTitle("BL-PDV");
```

Define o título da janela.

---

**Configurando o ícone da janela**

```java
setIconImage(
    Toolkit.getDefaultToolkit().getImage(
        Main.class.getResource("/img/blpvd.png")
    )
);
```

Esse comando utiliza a imagem armazenada no projeto para definir o ícone da janela.

**`Toolkit`**

```java
Toolkit.getDefaultToolkit()
```

Obtém o Toolkit padrão do ambiente gráfico, que fornece funcionalidades relacionadas ao sistema de interface.

**`getImage()`**

```java
.getImage(...)
```

Obtém uma imagem a partir do caminho informado.

**`Main.class.getResource()`**

```java
Main.class.getResource("/img/blpvd.png")
```

Localiza um recurso dentro do projeto.

O caminho:

```text
/img/blpvd.png
```

indica que a imagem está dentro da pasta `img`, localizada na raiz dos recursos do projeto.

---

## Criando o painel principal

```java
contentPane = new JPanel();
contentPane.setForeground(Color.RED);
contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
setContentPane(contentPane);
contentPane.setLayout(null);
```

**`JPanel`**

O `JPanel` é um painel utilizado para organizar e agrupar componentes dentro da janela.

É nele que serão colocados os Labels, botões, campos de texto e outros elementos.

**`setForeground(Color.RED)`**

Define a cor de primeiro plano do painel.

No caso de um painel sem texto, essa configuração pode não produzir uma alteração visual perceptível.

**`EmptyBorder`**

```java
new EmptyBorder(5, 5, 5, 5)
```

Cria uma borda vazia com espaçamento interno.

Os valores representam:

```text
topo, esquerda, inferior, direita
```

Neste exemplo, são cinco pixels em cada lado.

**`setContentPane(contentPane)`**

Define o painel como o conteúdo principal da janela.

**`setLayout(null)`**

Desativa o gerenciador de layout do painel.

Nesse modo, os componentes são posicionados manualmente utilizando coordenadas e dimensões com `setBounds()`.

**Cuidado**

Utilizar `setLayout(null)` pode facilitar a montagem inicial pelo WindowBuilder, mas torna a interface mais dependente das posições e dimensões fixas.

Em projetos maiores, gerenciadores de layout costumam facilitar a adaptação da interface a diferentes tamanhos de tela.

---

## Criando o indicador visual do banco

**JLabel para o ícone**

```java
JLabel lblDataBase = new JLabel("");
```

Cria um Label vazio, que será utilizado para exibir o ícone do banco de dados.

**`JLabel`**

Um JLabel é um componente Swing utilizado para exibir textos, imagens ou ambos.

---

```java
lblDataBase.setIcon(
    new ImageIcon(Main.class.getResource("/img/banco.jpg"))
);
```

Define a imagem que será exibida no Label.

O `ImageIcon` transforma o recurso de imagem em um objeto que pode ser utilizado pelo Swing.

---

```java
lblDataBase.setBounds(10, 523, 15, 23);
```

Define a posição e o tamanho do componente.

| Valor | Significado |
|---|---|
| `10` | Posição X. |
| `523` | Posição Y. |
| `15` | Largura. |
| `23` | Altura. |

---

```java
contentPane.add(lblDataBase);
```

Adiciona o Label ao painel principal.

Sem essa linha, o componente não seria incluído na janela.

---

**JLabel para o texto MySQL**

```java
JLabel lblMysql = new JLabel("Bruss");
```

Cria um Label que inicialmente possui o texto `Bruss`.

Esse texto será substituído posteriormente pelo status da conexão.

```java
lblMysql.setBounds(26, 538, 26, 8);
contentPane.add(lblMysql);
```

Define as dimensões e adiciona o componente à interface.

---

**JLabel para o indicador de status**

```java
JLabel lblStatus = new JLabel("•");
```

Cria um Label contendo um pequeno ponto.

Esse ponto será utilizado como indicador visual da conexão.

**Cor vermelha**

```java
lblStatus.setForeground(Color.RED);
```

Define a cor do texto como vermelho.

Inicialmente, o indicador está vermelho, representando visualmente uma conexão não confirmada.

**Centralização**

```java
lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
```

Centraliza horizontalmente o conteúdo dentro do JLabel.

**Fonte**

```java
lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
```

Define a fonte utilizada.

- `Tahoma`: nome da fonte.
- `Font.PLAIN`: estilo normal.
- `16`: tamanho da fonte.

**Posicionamento**

```java
lblStatus.setBounds(56, 538, 7, 8);
```

Define a posição e o tamanho do ponto na janela.

---

**Testando a conexão com o MySQL**

Esse é o trecho principal da nova funcionalidade:

```java
if (db.testarConexao() == true) {

    System.out.println("Banco Conectado");

    lblMysql.setText("MySQL Conectado");
    lblStatus.setForeground(Color.GREEN);

} else {

    System.out.println("Erro na Conexão");

    lblMysql.setText("MySQL Desconectado");
    lblStatus.setForeground(Color.RED);
}
```

**Chamando o método**

```java
db.testarConexao()
```

Executa o método da classe Database que verifica se a conexão está funcionando.

Ele retorna um valor booleano:

- `true`: teste bem-sucedido.
- `false`: teste falhou.

**Condição `if`**

```java
if (db.testarConexao() == true)
```

Se o resultado for verdadeiro, o programa executará o bloco do `if`.

Se for falso, executará o bloco do `else`.

**Quando conectado**

```java
System.out.println("Banco Conectado");
```

Exibe uma mensagem no console.

```java
lblMysql.setText("MySQL Conectado");
```

Atualiza o texto que aparece na interface.

```java
lblStatus.setForeground(Color.GREEN);
```

Altera a cor do ponto para verde.

**Quando desconectado**

```java
System.out.println("Erro na Conexão");
```

Exibe uma mensagem indicando que houve uma falha.

```java
lblMysql.setText("MySQL Desconectado");
```

Atualiza o texto do Label.

```java
lblStatus.setForeground(Color.RED);
```

Mantém o indicador visual vermelho.

**Fluxo da lógica**

```mermaid
flowchart TD
    A[Iniciar a janela Main] --> B[Testar conexão com MySQL]
    B --> C{Conexão funcionou?}
    C -->|Sim| D[Texto: MySQL Conectado]
    D --> E[Ponto verde]
    C -->|Não| F[Texto: MySQL Desconectado]
    F --> G[Ponto vermelho]
```

---

**Ajustando o Design da interface**

Agora vamos organizar os elementos visualmente.

**Removendo o texto inicial**

Na aba `Design`:

1. Selecione o Label que contém `Bruss`.
2. Procure a propriedade `text`.
3. Apague o texto.
4. Confirme.

O texto inicial ficará vazio, mas será atualizado pelo código quando a conexão for testada.

---

**Criando o indicador de conexão**

A interface terá:

- Imagem do banco de dados.
- Texto indicando o status do MySQL.
- Ponto colorido para indicar a conexão.

Exemplo visual:

<box border radius="lg" padding={2} gap={1}>
  <row align="center" gap={2}>
    <AsyncImage query="small database icon 16 pixel database cylinder" aspectRatio="1:1" maxWidth="32px"/>
    **MySQL Conectado**
    <text color="success" weight="medium">●</text>
  </row>
  <caption>Exemplo ilustrativo do indicador de conexão.</caption>
</box>

Quando a conexão funcionar, o ponto ficará verde.

Quando ocorrer uma falha, o ponto ficará vermelho.

---

**Adicionando o ícone de calendário**

Agora vamos começar a adicionar informações de data à interface.

**Passo 1 — Procurar a imagem**

Procure um ícone de calendário com tamanho aproximado de:

```text
24 × 24 pixels
```

Coloque a imagem na pasta `img` do projeto, junto das imagens utilizadas anteriormente.

**Passo 2 — Criar um JLabel**

Na aba `Design`:

1. Selecione `JLabel`.
2. Coloque o componente na janela.
3. Na propriedade `variable`, informe:

```text
lblCalendario
```

O nome da variável permite identificar o componente no código Java.

**Passo 3 — Remover o texto**

Na propriedade `text`, apague o texto existente.

O Label será utilizado para exibir somente a imagem.

**Passo 4 — Configurar o ícone**

Na propriedade `icon`:

1. Clique nos três pontos.
2. Selecione a opção de recurso do projeto.
3. Localize a imagem do calendário na pasta `img`.
4. Confirme.

**Passo 5 — Posicionar**

Arraste o ícone para o canto superior direito da janela.

---

**Criando o JLabel da data**

Agora crie outro JLabel.

Na propriedade `variable`, coloque:

```text
lblData
```

Na propriedade `text`, apague o texto inicial.

Posicione o Label ao lado do ícone do calendário.

Esse componente será utilizado para exibir a data ou a data e hora do sistema nas próximas etapas.

**Nesta parte da aula ainda não foi implementado o código que atualiza a data automaticamente.** Por enquanto, estamos apenas preparando os componentes visuais.

---

**Estrutura atual do projeto**

```text
blpvd
│
├── src
│   │
│   ├── database
│   │   └── Database.java
│   │
│   └── view
│       └── Main.java
│
├── lib
│   ├── flatlaf.jar
│   └── mysql-connector-j-8.4.0.jar
│
└── img
    ├── blpvd.png
    ├── banco.jpg
    └── calendario.png
```

A organização está separando:

- `database`: lógica relacionada ao banco de dados.
- `view`: interface gráfica.
- `lib`: bibliotecas externas.
- `img`: imagens utilizadas pela interface.

Essa separação facilita a manutenção do projeto.

---

**Executando e testando o projeto**

No Eclipse:

1. Abra o `Main.java`.
2. Vá para a aba `Design`, se desejar conferir a interface.
3. Pressione `Ctrl + F11`.
4. Execute a aplicação.

Se a conexão estiver funcionando, deverá aparecer:

```text
Banco Conectado
```

Na interface:

```text
MySQL Conectado
```

E o indicador deverá ficar verde.

Se a conexão falhar:

```text
Erro na Conexão
```

E o indicador deverá ficar vermelho.

**O que verificar caso apareça desconectado?**

- O MySQL está iniciado?
- O banco `blpdv` foi criado?
- O nome do banco está igual na URL?
- O usuário `root` está correto?
- A senha está correta?
- O Connector/J foi adicionado ao Build Path?
- A classe do driver está correta?
- O banco está acessível em `localhost`?

---

**Aprofundamento — Melhorias importantes para o projeto**

**1. O método `testarConexao()` fecha a conexão**

Isso é adequado para um teste simples. Porém, o sistema precisará abrir conexões novamente quando for realizar operações no banco.

**2. A conexão está sendo testada ao construir a janela**

O código realiza o teste dentro do construtor `Main()`.

Isso significa que o teste ocorre quando a janela é criada. Não é um monitoramento contínuo da conexão.

Se o MySQL desconectar depois que a janela foi aberta, o indicador não será atualizado automaticamente.

**3. `== true` é redundante**

A condição:

```java
if (db.testarConexao() == true)
```

pode ser escrita de forma mais simples:

```java
if (db.testarConexao())
```

Ambas funcionam, pois o método retorna `boolean`.

A segunda forma é mais comum em Java.

**4. O status verde representa um teste bem-sucedido**

O indicador verde mostra que o teste de conexão realizado naquele momento foi bem-sucedido. Ele não garante que o banco permanecerá conectado para sempre.

**5. A senha do banco**

Em projetos reais, devemos evitar deixar credenciais expostas no código-fonte. A forma de armazenamento depende do ambiente e da configuração da aplicação.

---

**Resumo Relâmpago**

1. JDBC é uma API Java utilizada para comunicação com bancos de dados.
2. `DriverManager` auxilia na obtenção de conexões.
3. `Connection` representa uma conexão estabelecida com o banco.
4. MySQL Connector/J é o driver que permite ao Java comunicar-se com MySQL.
5. `jdbc:mysql://localhost/blpdv` identifica o banco que será acessado localmente.
6. `conectar()` tenta estabelecer a conexão e retorna `Connection` ou `null`.
7. `testarConexao()` verifica se a conexão foi estabelecida e encerrada corretamente.
8. `JLabel` permite exibir textos e imagens na interface Swing.
9. `setText()` altera o texto, enquanto `setForeground()` altera a cor do componente.
10. O indicador verde ou vermelho mostra o resultado do teste de conexão realizado pelo sistema.

---

# BL-PDV: Data do sistema, menu lateral e janela Sobre

**Atualizando a data do sistema na janela principal**

Na classe `Main.java`, vamos adicionar comandos para obter a data atual do sistema operacional e exibi-la na interface gráfica.

Para isso, utilizaremos duas classes:

- `LocalDate`: obtém e trabalha com uma data, sem horário.
- `DateTimeFormatter`: permite definir o formato em que a data será exibida.

**Importando as classes**

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
```

Essas importações permitem trabalhar com datas de forma moderna, utilizando a API de datas do Java.

**Criando a variável JLabel**

Dentro da classe `Main`, adicionamos:

```java
private JLabel lblData;
```

Essa variável representa o componente visual que exibirá a data na janela.

O `private` significa que essa variável só poderá ser acessada diretamente dentro da própria classe `Main`.

---

## Criando o método atualizarData()

Dentro da classe `Main`, criamos o método:

```java
private void atualizarData() {
    // OBTER A DATA DO SISTEMA OPERACIONAL
    DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    String data = LocalDate.now().format(formatoData);

    // ALTERAR O TEXTO DE lblData
    lblData.setText(data);
}
```

**Explicando cada parte**

**1. Criando o formato da data**

```java
DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
```

O `DateTimeFormatter` define como a data será apresentada.

O padrão utilizado é:

| Símbolo | Significado | Exemplo |
|---|---|---|
| `dd` | Dia com dois dígitos | 05 |
| `MM` | Mês com dois dígitos | 11 |
| `yyyy` | Ano com quatro dígitos | 2026 |

O resultado será uma data no formato:

`18/11/2026`

**Atenção:** usamos `MM` maiúsculo para representar o mês. `mm` minúsculo representa minutos.

**2. Obtendo a data atual**

```java
String data = LocalDate.now().format(formatoData);
```

- `LocalDate.now()` obtém a data atual do sistema operacional.
- `.format(formatoData)` aplica o formato definido anteriormente.
- O resultado é armazenado na variável `data`.

**3. Atualizando o JLabel**

```java
lblData.setText(data);
```

O método `setText()` altera o texto exibido no JLabel.

Assim, a data obtida pelo sistema passa a aparecer na interface gráfica.

### Chamando o método

Dentro do construtor `Main()`, depois da criação dos componentes e da verificação de conexão, adicionamos:

```java
atualizarData();
```

Isso faz com que o método seja executado quando a janela principal é criada.

> **Observação:** nesse código, a data é atualizada somente quando a janela é aberta. Ela não fica atualizando automaticamente durante o dia. Para isso, seria necessário utilizar um temporizador.

---

### Código final da classe Main.java

```java
package view;

import java.awt.EventQueue;
import java.awt.Toolkit;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;
import javax.swing.JLabel;
import javax.swing.ImageIcon;
import java.awt.Font;
import java.awt.Color;
import javax.swing.SwingConstants;

public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;

    // CRIAÇÃO DO OBJETO PARA CONEXÃO COM O BANCO DE DADOS
    Database db = new Database();

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Main frame = new Main();
                    frame.setVisible(true);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Create the frame.
     */
    public Main() {

        setTitle("BL-PDV");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                Main.class.getResource("/img/blpvd.png")));

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));

        setContentPane(contentPane);
        contentPane.setLayout(null);

        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(
                Main.class.getResource("/img/banco.jpg")));
        lblDataBase.setBounds(10, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(35, 534, 103, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(135, 534, 20, 27);
        contentPane.add(lblStatus);

        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(
                Main.class.getResource("/img/calendario.jpg")));
        lblCalendario.setBounds(676, 11, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 11, 64, 36);
        contentPane.add(lblData);

        if (db.testarConexao() == true) {
            System.out.println("Banco Conectado");
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            System.out.println("Erro na Conexão");
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        // COMANDO O MÉTODO (FUNÇÃO) - atualizarData
        atualizarData();
    }

    // FUNÇÃO (MÉTODO) PARA ATUALIZAR A DATA DO SISTEMA
    private void atualizarData() {

        // OBTER A DATA DO SISTEMA OPERACIONAL
        DateTimeFormatter formatoData =
                DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        // ALTERAR O TEXTO DE lblData
        lblData.setText(data);
    }
}
```

---

**Criando o painel lateral (JPanel)**

Agora vamos começar a montagem visual do sistema através do **Design do WindowBuilder**.

**Passo a passo**

1. Abra `Main.java`.
2. Clique na aba **Design**.
3. Selecione `contentPane`.
4. Na aba de componentes, procure por **Containers**.
5. Selecione `JPanel`.
6. Desenhe um retângulo no lado esquerdo da janela.

**Configurando o painel**

Nas propriedades do painel, configure:

| Propriedade | Valor |
|---|---|
| `width` | 196 |
| `height` | 538 |
| `background` | Escolha uma cor |
| `layout` | Absolute |
| `variable` | `panelLateral` |

A propriedade `Bounds` controla as dimensões e a posição do componente.

- `x`: posição horizontal.
- `y`: posição vertical.
- `width`: largura.
- `height`: altura.

**O que é JPanel?**

O `JPanel` é um contêiner utilizado para agrupar componentes da interface gráfica.

Podemos colocar dentro dele:

- JLabel;
- JButton;
- JTextField;
- outros painéis;
- entre outros componentes Swing.

No projeto, ele será utilizado para criar a barra lateral, agrupando o logo, o nome do sistema e os botões.

**Layout Absolute**

O layout `absolute` permite posicionar os componentes manualmente através de coordenadas e dimensões.

Isso significa que podemos definir exatamente onde cada componente ficará.

É utilizado neste projeto para facilitar a montagem visual através do WindowBuilder.

> **Observação:** layouts absolutos facilitam a montagem inicial, mas podem dificultar adaptações para diferentes resoluções e tamanhos de janela.

---

**Criando a logo e o nome do sistema**

**JLabel da logo**

Dentro do painel lateral, adicione um `JLabel`.

Configure:

- `icon`: imagem do carrinho;
- `variable`: `lblLogo`;
- posicionamento: canto superior esquerdo do painel.

A imagem será utilizada como logo do sistema.

**JLabel BL-PDV**

Adicione outro `JLabel` ao lado da logo.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | BL-PDV |
| `font` | Arial |
| `style` | Bold |
| `size` | 25 |
| `foreground` | Cor desejada |
| `variable` | `lblBLPDV` |

**Font**

A propriedade `Font` define a aparência do texto.

Ela permite configurar:

- Tipo da fonte: Arial, Tahoma, etc.
- Estilo: Plain, Bold, Italic.
- Tamanho: por exemplo, 15, 20 ou 25.

`Bold` deixa o texto em negrito.

`Foreground` define a cor do texto.

---

**JLabel Sistema de PDV**

Adicione outro `JLabel` logo abaixo do nome BL-PDV.

Configure:

- `text`: Sistema de PDV
- `variable`: `lblSistema`

Esse componente servirá como subtítulo da logo.

---

## Criando o botão Fornecedores

No painel lateral, procure por `JButton` e adicione o componente abaixo da logo.

O botão será utilizado posteriormente para abrir a tela de cadastro e gerenciamento de fornecedores.

**Preparando o ícone**

1. Procure uma imagem de fornecedor com dimensão de 32 × 32 pixels.
2. Salve o arquivo com o nome `fornecedor`.
3. Arraste a imagem para a pasta `img` do projeto Eclipse.
4. Selecione o JButton no Design.
5. Na propriedade `icon`, selecione a imagem do fornecedor.

**Configurando o botão**

| Propriedade | Valor |
|---|---|
| `text` | Fornecedores |
| `font` | Arial |
| `style` | Bold |
| `size` | 15 |
| `background` | Cor desejada |
| `variable` | `btnFornecedores` |
| `icon` | Ícone fornecedor |

**O que é JButton?**

O `JButton` é um botão que permite ao usuário executar uma ação ao clicar nele.

Exemplos no BL-PDV:

- Abrir fornecedores;
- Abrir produtos;
- Abrir vendas;
- Abrir relatórios;
- Abrir informações do sistema.

Por enquanto, estamos apenas criando e configurando o botão visualmente. A ação de abrir outra tela será programada posteriormente.

---

## Removendo a borda do botão

Selecione o botão `btnFornecedores`.

1. Clique em **Show Advanced Properties**.
2. Procure a propriedade `borderPainted`.
3. Desmarque a opção, definindo como `false`.

**O que significa borderPainted?**

Essa propriedade determina se a borda do botão será desenhada.

- `true`: a borda será exibida.
- `false`: a borda não será desenhada.

Isso permite criar botões com uma aparência mais limpa, combinando com o design da barra lateral.

---

**Criando a separação e o botão Sobre**

**JLabel de separação**

Adicione um novo `JLabel` no painel lateral.

Na propriedade `text`, coloque vários hífens (`-`) para formar uma linha visual.

Posicione o componente próximo à parte inferior do painel, deixando um espaço entre ele e o final.

Essa linha servirá como uma divisão visual entre os botões principais e o botão Sobre.

**JButton Sobre**

Adicione outro `JButton` abaixo da linha de separação.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | Sobre |
| `font` | Arial |
| `style` | Bold |
| `size` | 15 |
| `icon` | Ícone Sobre de 32 × 32 |
| `variable` | Definir variável para o botão |

**Adicionando o ícone**

1. Procure uma imagem relacionada à opção Sobre, com tamanho 32 × 32 pixels.
2. Salve a imagem.
3. Arraste-a para a pasta `img` do Eclipse.
4. Selecione o botão Sobre.
5. Em `icon`, escolha a imagem.

O botão terá a função de abrir uma janela com informações sobre o sistema.

---

**Criando a janela Sobre (JDialog)**

Agora criaremos uma janela separada para apresentar as informações do BL-PDV.

**Criando a classe**

No Eclipse:

1. Clique com o botão direito no pacote `view`.
2. Vá em `New`.
3. Clique em `Other`.
4. Procure `WindowBuilder`.
5. Abra `Swing Designer`.
6. Selecione `JDialog`.
7. Clique em Next.
8. Digite o nome `Sobre`.
9. Finalize.

Será criada a classe `Sobre.java`.

**O que é JDialog?**

O `JDialog` é um componente Swing utilizado para criar janelas de diálogo.

Ele pode ser utilizado para:

- Exibir informações;
- Solicitar confirmação;
- Mostrar avisos;
- Apresentar configurações;
- Exibir informações sobre um programa.

Neste projeto, o JDialog será usado para exibir informações do BL-PDV.

## JFrame x JDialog

| JFrame | JDialog |
|---|---|
| Janela principal de uma aplicação | Janela auxiliar ou de diálogo |
| Geralmente representa a tela principal | Geralmente apresenta informações ou interações complementares |
| Exemplo: `Main` | Exemplo: `Sobre` |

---

## Configurando a janela Sobre

Abra `Sobre.java` e clique na aba `Design`.

**Removendo os botões padrão**

Caso o WindowBuilder tenha criado os botões `OK` e `Cancel`, selecione-os e exclua.

Eles não serão necessários nesta janela.

**Configurando o tamanho**

Selecione o componente principal `javax.swing.JDialog`.

Configure:

| Propriedade | Valor |
|---|---|
| Width | 270 |
| Height | 370 |
| `title` | Sobre |
| `iconImage` | Ícone Sobre |
| `layout` | Absolute |

A janela terá dimensões de 270 × 370 pixels.

**Configurando o ícone da janela**

Na propriedade `iconImage`, selecione a imagem do ícone Sobre que foi adicionada anteriormente à pasta `img`.

Essa imagem será exibida na barra de título da janela.

---

**JLabel BL-PDV na janela Sobre**

Adicione um `JLabel` à janela.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | BL-PDV |
| `horizontalAlignment` | Center |
| `font` | Arial |
| `style` | Bold |
| `size` | 15 |
| `variable` | `lblBLPDV` |

**horizontalAlignment**

Essa propriedade determina o alinhamento horizontal do texto dentro do JLabel.

- `LEFT`: alinhado à esquerda.
- `CENTER`: centralizado.
- `RIGHT`: alinhado à direita.

Nesse caso, utilizaremos `Center` para deixar o nome BL-PDV centralizado na janela.

---

**JLabel da descrição do sistema**

Adicione outro `JLabel` abaixo do nome BL-PDV.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | Sistema para gestão em estoque e PDV |
| `font` | Negrito |
| `size` | 12 |
| `variable` | `lblDescricao` |

Esse texto explica brevemente a finalidade do sistema.

**PDV significa Ponto de Venda**, sistema utilizado para realizar e gerenciar operações de vendas.

---

**JLabel do autor**

Adicione outro `JLabel`.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | Autor: Bruss Liza |
| `variable` | `lblAutor` |

Esse componente exibirá a identificação do autor do projeto.

---

**JLabel da versão**

Adicione outro `JLabel`.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | Versão 1.0 |
| `variable` | `lblVersao` |

A versão indica a identificação do lançamento do software.

Exemplo:

- 1.0 — primeira versão;
- 1.1 — atualização menor;
- 2.0 — versão com mudanças maiores.

Essa numeração é uma convenção de versionamento e pode ser definida pelo desenvolvedor.

---

## Guia rápido de memorização

| Componente / método | Função |
|---|---|
| `JFrame` | Janela principal |
| `JDialog` | Janela auxiliar |
| `JPanel` | Agrupa componentes |
| `JLabel` | Exibe textos e imagens |
| `JButton` | Botão de ação |
| `setText()` | Altera o texto de um componente |
| `setIcon()` | Define um ícone |
| `setBounds()` | Define posição e dimensões |
| `LocalDate.now()` | Obtém a data atual |
| `DateTimeFormatter` | Define o formato da data |
| `setForeground()` | Define a cor do texto |
| `setBackground()` | Define a cor de fundo |
| `borderPainted` | Controla a exibição da borda |
| `JDialog` | Cria uma janela de diálogo |

---

**Resumo Relâmpago**

1. `LocalDate.now()` obtém a data atual do sistema.
2. `DateTimeFormatter` define o formato de apresentação da data.
3. `lblData.setText(data)` exibe a data no JLabel.
4. `JPanel` é um contêiner utilizado para agrupar componentes.
5. `JLabel` exibe textos e imagens na interface.
6. `JButton` cria botões que podem executar ações.
7. `absolute` permite posicionar componentes manualmente.
8. `borderPainted = false` remove o desenho da borda do botão.
9. `JDialog` cria uma janela auxiliar, como a janela Sobre.
10. A janela Sobre apresenta o nome, descrição, autor e versão do BL-PDV.

---

# BL-PDV: Janela Sobre, Cadastro de Fornecedores e Model

**Finalizando a janela Sobre**

Na classe `Sobre.java`, vamos adicionar informações complementares do projeto, como o ícone da licença MIT, o ícone do GitHub, o endereço do repositório e um botão para fechar a janela.

**JLabel da licença MIT**

Adicione um novo `JLabel` na janela Sobre.

Configure a variável:

```java
lblMit
```

Procure um ícone relacionado à licença MIT com dimensão de 32 × 32 pixels, coloque-o na pasta `img` do Eclipse e configure a propriedade `icon` do JLabel para utilizar a imagem.

A propriedade `text` deve permanecer vazia.

**O que é a licença MIT?**

A MIT License é uma licença de software livre e de código aberto que permite, de forma ampla, utilizar, modificar e distribuir o software, inclusive comercialmente, desde que suas condições sejam respeitadas.

**Observação importante:** colocar o ícone da MIT na interface não substitui a inclusão do texto da licença no projeto. Se o BL-PDV for distribuído sob essa licença, será necessário incluir o arquivo com os termos da licença.

---

**JLabel do GitHub**

Adicione outro `JLabel`.

Configure a variável:

```java
lblGithub
```

Procure o ícone do GitHub em 32 × 32 pixels e coloque-o na pasta `img`.

Na propriedade `icon`, selecione a imagem.

Deixe a propriedade `text` vazia.

Esse JLabel será utilizado apenas para exibir o ícone do GitHub.

---

**JLabel do repositório**

Adicione outro JLabel.

Configure:

| Propriedade | Valor |
|---|---|
| `variable` | `lblRepositorio` |
| `text` | `github.com/lbruss` |

Esse componente exibirá o endereço do repositório do projeto.

Posteriormente, vamos adicionar um evento de clique para abrir o endereço no navegador padrão.

---

**JButton OK**

Adicione um `JButton`.

Configure:

| Propriedade | Valor |
|---|---|
| `variable` | `btnOK` |
| `text` | OK |

Esse botão será responsável por fechar a janela Sobre.

---

## Código inicial da classe Sobre.java

Depois de adicionar os componentes no Design, o código fica assim:

```java
package view;

import java.awt.Toolkit;

import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.ImageIcon;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatDarkLaf;

import java.awt.Font;

public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatDarkLaf.setup(); // MODO ESCURO
        // FlatLightLaf.setup(); // MODO CLARO

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Create the dialog.
     */
    public Sobre() {

        setTitle("Sobre");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                Sobre.class.getResource("/img/sobre.jpg")));

        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        {
            JLabel lblBLPDV = new JLabel("BL-PDV");
            lblBLPDV.setHorizontalAlignment(SwingConstants.CENTER);
            lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));
            lblBLPDV.setBounds(74, 11, 90, 24);
            getContentPane().add(lblBLPDV);
        }

        {
            JLabel lblDescricao = new JLabel(
                    "Sistema para gestão de estoque e PDV");
            lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
            lblDescricao.setBounds(10, 46, 221, 14);
            getContentPane().add(lblDescricao);
        }

        {
            JLabel lblAutor = new JLabel("Autor: Bruss Loza");
            lblAutor.setFont(new Font("Arial", Font.BOLD, 12));
            lblAutor.setBounds(10, 71, 101, 14);
            getContentPane().add(lblAutor);
        }

        {
            JLabel lblVersao = new JLabel("Versão 1.0");
            lblVersao.setFont(new Font("Arial", Font.BOLD, 14));
            lblVersao.setBounds(10, 96, 79, 14);
            getContentPane().add(lblVersao);
        }

        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(
                Sobre.class.getResource("/img/mit.jpg")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(
                Sobre.class.getResource("/img/github.jpg")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        JLabel lblRepositorio = new JLabel("github.com/lbruss");
        lblRepositorio.setBounds(50, 240, 113, 17);
        getContentPane().add(lblRepositorio);

        JButton btnOK = new JButton("OK");
        btnOK.setBounds(74, 285, 89, 23);
        getContentPane().add(btnOK);
    }
}
```

**Observação sobre os blocos entre chaves**

Você verá alguns trechos assim:

```java
{
    JLabel lblBLPDV = new JLabel("BL-PDV");

    // ...
}
```

Essas chaves delimitam um bloco de código.

Neste caso, são utilizadas para organizar os componentes dentro do construtor.

Também permitem que variáveis locais criadas dentro desses blocos tenham um escopo limitado ao próprio bloco.

---

## Adicionando o evento ao botão OK

Agora vamos fazer o botão funcionar.

## Procedimento no WindowBuilder

1. Abra `Sobre.java`.
2. Clique em `Design`.
3. Clique com o botão direito no botão OK.
4. Selecione `Add event handler`.
5. Entre em `action`.
6. Selecione `actionPerformed`.

O Eclipse criará automaticamente o evento do botão.

Dentro dele, adicionamos:

```java
// FECHAR A TELA SOBRE
dispose();
```

**O que é dispose()?**

O método `dispose()` fecha e libera os recursos gráficos utilizados pela janela.

Quando clicamos no botão OK, o evento é executado e a janela Sobre é encerrada.

```java
btnOK.addActionListener(new ActionListener() {

    public void actionPerformed(ActionEvent e) {

        // FECHAR A TELA SOBRE
        dispose();

    }
});
```

**O que é ActionListener?**

`ActionListener` é uma interface utilizada para receber e tratar eventos de ação.

Um evento de ação pode ocorrer quando:

- O usuário clica em um botão;
- Pressiona Enter em determinados componentes;
- Executa uma ação que gera um evento correspondente.

O método `actionPerformed()` é chamado quando a ação é disparada.

**O que é ActionEvent?**

O `ActionEvent` representa o evento de ação que aconteceu.

No código:

```java
public void actionPerformed(ActionEvent e)
```

O parâmetro `e` contém informações sobre o evento recebido.

---

## Centralizando a janela

Dentro do construtor `Sobre()`, adicione:

```java
setLocationRelativeTo(null);
```

Esse comando centraliza a janela na tela.

O `null` indica que a janela não será centralizada em relação a outro componente específico, mas sim em relação à tela.

Isso evita que a janela apareça em uma posição aleatória definida pelos valores anteriores.

---

### Código da janela Sobre com botão funcional

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatDarkLaf;

public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatDarkLaf.setup(); // MODO ESCURO
        // FlatLightLaf.setup(); // MODO CLARO

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Create the dialog.
     */
    public Sobre() {

        setTitle("Sobre");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                Sobre.class.getResource("/img/sobre.jpg")));

        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        {
            JLabel lblBLPDV = new JLabel("BL-PDV");
            lblBLPDV.setHorizontalAlignment(SwingConstants.CENTER);
            lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));
            lblBLPDV.setBounds(74, 11, 90, 24);
            getContentPane().add(lblBLPDV);
        }

        {
            JLabel lblDescricao = new JLabel(
                    "Sistema para gestão de estoque e PDV");
            lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
            lblDescricao.setBounds(10, 46, 221, 14);
            getContentPane().add(lblDescricao);
        }

        {
            JLabel lblAutor = new JLabel("Autor: Bruss Loza");
            lblAutor.setFont(new Font("Arial", Font.BOLD, 12));
            lblAutor.setBounds(10, 71, 101, 14);
            getContentPane().add(lblAutor);
        }

        {
            JLabel lblVersao = new JLabel("Versão 1.0");
            lblVersao.setFont(new Font("Arial", Font.BOLD, 14));
            lblVersao.setBounds(10, 96, 79, 14);
            getContentPane().add(lblVersao);
        }

        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(
                Sobre.class.getResource("/img/mit.jpg")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(
                Sobre.class.getResource("/img/github.jpg")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        JLabel lblRepositorio = new JLabel("github.com/lbruss");
        lblRepositorio.setBounds(50, 240, 113, 17);
        getContentPane().add(lblRepositorio);

        JButton btnOK = new JButton("OK");

        btnOK.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // FECHAR A TELA SOBRE
                dispose();

            }
        });

        btnOK.setBounds(74, 285, 89, 23);
        getContentPane().add(btnOK);

        // CENTRALIZAR A TELA AO ABRIR
        setLocationRelativeTo(null);
    }
}
```

---

## Transformando o endereço do GitHub em um link

Agora vamos permitir que o usuário clique no endereço do repositório para abrir o GitHub no navegador padrão.

Para isso, utilizaremos:

- `MouseListener`: permite detectar eventos relacionados ao mouse.
- `MouseAdapter`: facilita a implementação dos eventos do mouse.
- `MouseEvent`: representa o evento ocorrido com o mouse.
- `Desktop`: permite interagir com recursos do sistema operacional.
- `URI`: representa um endereço de recurso.

**Importando as classes**

Adicione:

```java
import java.awt.Desktop;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.net.URI;
```

**Adicionando o evento ao JLabel**

No Design:

1. Clique com o botão direito em `lblRepositorio`.
2. Vá em `Add event`.
3. Entre em `mouse`.
4. Escolha `mouseClicked`.

O Eclipse criará o método que será executado quando o JLabel receber um clique.

Adicione:

```java
// EVENTO DO LINK DO GITHUB
lblRepositorio.addMouseListener(new MouseAdapter() {

    @Override
    public void mouseClicked(MouseEvent e) {

        link("https://github.com/lbruss");

    }
});
```

**Explicando**

`addMouseListener()` adiciona um ouvinte de eventos de mouse ao JLabel.

`MouseAdapter` permite implementar somente o evento que precisamos, sem precisar escrever todos os métodos de uma interface de eventos de mouse.

`mouseClicked()` é executado quando o componente recebe um clique do mouse.

Quando o usuário clicar no endereço, será chamado:

```java
link("https://github.com/lbruss");
```

Esse comando chama o método `link()` que criamos para abrir o endereço.

---

## Criando o método link()

No final da classe `Sobre`, mas fora do construtor, adicione:

```java
// MÉTODO (FUNÇÃO) PARA ABRIR O LINK NO NAVEGADOR PADRÃO
private void link(String url) {

    // OBTÉM O DESKTOP DO CLIENTE
    Desktop desktop = Desktop.getDesktop();

    // USO DO TRY-CATCH PARA EXCEÇÕES
    try {

        URI uri = new URI(url);

        // ABRIR O LINK NO NAVEGADOR
        desktop.browse(uri);

    } catch (Exception e) {

        System.out.println(e);

    }
}
```

**Explicação detalhada**

**Criando o método**

```java
private void link(String url)
```

- `private`: o método pode ser acessado diretamente somente dentro da classe `Sobre`.
- `void`: não retorna nenhum valor.
- `link`: nome do método.
- `String url`: recebe o endereço que queremos abrir.

Exemplo de chamada:

```java
link("https://github.com/lbruss");
```

O endereço é enviado para o método através do parâmetro `url`.

## Obtendo o Desktop

```java
Desktop desktop = Desktop.getDesktop();
```

A classe `Desktop` permite que uma aplicação Java utilize algumas funcionalidades do sistema operacional.

Por exemplo:

- Abrir um navegador;
- Abrir arquivos;
- Abrir e-mails;
- Abrir outros recursos suportados pelo sistema.

## Criando uma URI

```java
URI uri = new URI(url);
```

A URI representa o endereço do recurso.

Neste exemplo:

```text
https://github.com/lbruss
```

A URI será utilizada para indicar ao sistema operacional qual endereço deverá ser aberto.

**Abrindo o navegador**

```java
desktop.browse(uri);
```

Esse comando solicita ao sistema operacional que abra o endereço utilizando o navegador padrão.

**Tratando erros**

```java
catch (Exception e) {
    System.out.println(e);
}
```

Caso ocorra algum problema, a exceção será capturada e exibida no console.

Podem ocorrer erros se o ambiente não permitir abrir o navegador ou se o endereço for inválido.

> **Aprofundamento — Boa prática:** em aplicações mais robustas, é interessante verificar se o recurso `Desktop` e a ação `BROWSE` são suportados antes de utilizá-los.

---

### Código final da classe Sobre.java

```java
package view;

import java.awt.Desktop;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.net.URI;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatDarkLaf;

public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatDarkLaf.setup(); // MODO ESCURO
        // FlatLightLaf.setup(); // MODO CLARO

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Create the dialog.
     */
    public Sobre() {

        setTitle("Sobre");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                Sobre.class.getResource("/img/sobre.jpg")));

        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        {
            JLabel lblBLPDV = new JLabel("BL-PDV");
            lblBLPDV.setHorizontalAlignment(SwingConstants.CENTER);
            lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));
            lblBLPDV.setBounds(74, 11, 90, 24);
            getContentPane().add(lblBLPDV);
        }

        {
            JLabel lblDescricao = new JLabel(
                    "Sistema para gestão de estoque e PDV");
            lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
            lblDescricao.setBounds(10, 46, 221, 14);
            getContentPane().add(lblDescricao);
        }

        {
            JLabel lblAutor = new JLabel("Autor: Bruss Loza");
            lblAutor.setFont(new Font("Arial", Font.BOLD, 12));
            lblAutor.setBounds(10, 71, 101, 14);
            getContentPane().add(lblAutor);
        }

        {
            JLabel lblVersao = new JLabel("Versão 1.0");
            lblVersao.setFont(new Font("Arial", Font.BOLD, 14));
            lblVersao.setBounds(10, 96, 79, 14);
            getContentPane().add(lblVersao);
        }

        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(
                Sobre.class.getResource("/img/mit.jpg")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(
                Sobre.class.getResource("/img/github.jpg")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        JLabel lblRepositorio = new JLabel("github.com/lbruss");

        // EVENTO DO LINK DO GITHUB
        lblRepositorio.addMouseListener(new MouseAdapter() {

            @Override
            public void mouseClicked(MouseEvent e) {

                link("https://github.com/lbruss");

            }
        });

        lblRepositorio.setBounds(50, 240, 113, 17);
        getContentPane().add(lblRepositorio);

        JButton btnOK = new JButton("OK");

        btnOK.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // FECHAR A TELA SOBRE
                dispose();

            }
        });

        btnOK.setBounds(75, 285, 89, 23);
        getContentPane().add(btnOK);

        // CENTRALIZAR A TELA AO ABRIR
        setLocationRelativeTo(null);

    }

    // MÉTODO (FUNÇÃO) PARA ABRIR O LINK NO NAVEGADOR PADRÃO
    private void link(String url) {

        // OBTÉM O DESKTOP DO CLIENTE
        Desktop desktop = Desktop.getDesktop();

        // USO DO TRY-CATCH PARA EXCEÇÕES
        try {

            URI uri = new URI(url);

            // ABRIR O LINK NO NAVEGADOR
            desktop.browse(uri);

        } catch (Exception e) {

            System.out.println(e);

        }
    }
}
```

---

## Integrando a janela Sobre à Main.java

Agora vamos fazer o botão Sobre da janela principal abrir a classe `Sobre`.

**Criando o evento**

No Eclipse:

1. Abra `Main.java`.
2. Clique em `Design`.
3. Clique com o botão direito no botão Sobre.
4. `Add event`.
5. `action`.
6. `actionPerformed`.

O Eclipse adicionará os imports e o código necessário para tratar o clique.

## Convert Field to Local

Selecione o botão Sobre no Design.

Nas propriedades, utilize a opção **Convert Field to Local**.

**O que significa?**

Uma variável de campo pertence à classe e pode ser acessada por diferentes métodos da classe, dependendo de sua visibilidade.

Uma variável local é criada dentro de um método ou bloco e existe somente naquele escopo.

Como não precisamos acessar o botão Sobre em outros métodos, ele pode ser uma variável local.

O Eclipse faz essa conversão para reduzir a quantidade de variáveis de campo desnecessárias.

---

## Código do evento do botão Sobre

```java
// EVENTO BOTÃO SOBRE
btnNewButton.addActionListener(new ActionListener() {

    public void actionPerformed(ActionEvent e) {

        // ABRIR TELA SOBRE
        Sobre sobre = new Sobre();
        sobre.setVisible(true);

    }
});
```

**Explicação**

```java
Sobre sobre = new Sobre();
```

Cria um novo objeto da classe `Sobre`.

```java
sobre.setVisible(true);
```

Torna a janela visível.

Quando o usuário clicar no botão Sobre da janela principal, uma nova janela Sobre será criada e exibida.

**Fluxo da execução**

```text
Main.java
   |
   | Clique no botão Sobre
   v
actionPerformed()
   |
   v
Sobre sobre = new Sobre()
   |
   v
sobre.setVisible(true)
   |
   v
Janela Sobre aberta
```

---

### Código atualizado da Main.java

```java
package view;

import java.awt.EventQueue;
import java.awt.Toolkit;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;

import javax.swing.JLabel;
import javax.swing.ImageIcon;
import java.awt.Font;
import java.awt.Color;
import javax.swing.SwingConstants;
import javax.swing.JButton;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;

public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;

    // CRIAÇÃO DO OBJETO PARA CONEXÃO COM O BANCO DE DADOS
    Database db = new Database();

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Main frame = new Main();
                    frame.setVisible(true);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Create the frame.
     */
    public Main() {

        setTitle("BL-PDV");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                Main.class.getResource("/img/blpvd.png")));

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);

        setContentPane(contentPane);
        contentPane.setLayout(null);

        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(
                Main.class.getResource("/img/banco.jpg")));
        lblDataBase.setBounds(10, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(35, 534, 103, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(135, 534, 20, 27);
        contentPane.add(lblStatus);

        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(
                Main.class.getResource("/img/calendario.jpg")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 64, 36);
        contentPane.add(lblData);

        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(
                Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblBLPDV);

        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(new Color(0, 0, 0));
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(
                Main.class.getResource("/img/fornecedor.jpg")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(new Color(255, 255, 255));
        lblSistema.setBounds(84, 45, 74, 30);
        panelLateral.add(lblSistema);

        JLabel lblNewLabel = new JLabel("-------------------------------------");
        lblNewLabel.setForeground(new Color(255, 255, 255));
        lblNewLabel.setBounds(18, 457, 168, 23);
        panelLateral.add(lblNewLabel);

        JButton btnNewButton = new JButton("Sobre");

        // EVENTO BOTÃO SOBRE
        btnNewButton.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // ABRIR TELA SOBRE
                Sobre sobre = new Sobre();
                sobre.setVisible(true);

            }
        });

        btnNewButton.setBackground(new Color(106, 90, 205));
        btnNewButton.setFont(new Font("Arial", Font.BOLD, 13));
        btnNewButton.setBorderPainted(false);
        btnNewButton.setHorizontalAlignment(SwingConstants.LEADING);
        btnNewButton.setIcon(new ImageIcon(
                Main.class.getResource("/img/sobre.jpg")));
        btnNewButton.setBounds(10, 479, 176, 48);
        panelLateral.add(btnNewButton);

        if (db.testarConexao() == true) {

            System.out.println("Banco Conectado");
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);

        } else {

            System.out.println("Erro na Conexão");
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);

        }

        // COMANDO O MÉTODO (FUNÇÃO) - atualizarData
        atualizarData();

    }

    // FUNÇÃO (MÉTODO) PARA ATUALIZAR A DATA DO SISTEMA
    private void atualizarData() {

        // OBTER A DATA DO SISTEMA OPERACIONAL
        DateTimeFormatter formatoData =
                DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        // ALTERAR O TEXTO DE lblData
        lblData.setText(data);
    }
}
```

---

# Criando a janela de fornecedores

Agora vamos criar uma nova janela para cadastrar e futuramente gerenciar os fornecedores do BL-PDV.

**Criando a classe frmFornecedor**

No Eclipse:

1. Clique com o botão direito no pacote `view`.
2. Clique em `New`.
3. `Other`.
4. Procure `WindowBuilder`.
5. `Swing Designer`.
6. Selecione `JDialog`.
7. Digite o nome `frmFornecedor`.
8. Clique em Finish.

A classe será criada no pacote `view`.

---

**Configurando o Design**

Na aba Design:

- Remova os componentes padrão que foram criados, mantendo o componente principal `javax.swing.JDialog` e o `getContentPane`.
- Configure o tamanho da janela para 680 × 480.
- Selecione o JDialog.
- Configure `iconImage` para o ícone de fornecedor.
- Configure `title` para Fornecedores.
- Configure `resizable` para `false`.
- Selecione o `getContentPane`.
- Configure `layout` para `absolute`.

**resizable**

Determina se o usuário poderá redimensionar a janela.

- `true`: permite redimensionamento.
- `false`: impede redimensionamento.

---

**Criando os componentes do cadastro**

O formulário será composto por campos para armazenar informações de fornecedores.

Os dados serão:

- ID;
- Nome;
- Telefone;
- E-mail;
- Site.

**JLabel ID**

Adicione um JLabel.

Configure:

| Propriedade | Valor |
|---|---|
| `variable` | `lblID` |
| `text` | ID |
| `enable` | `false` |

Depois, utilize `Convert Field to Local` conforme a orientação da aula.

**JTextField ID**

Adicione um `JTextField`.

Configure:

| Propriedade | Valor |
|---|---|
| `variable` | `textID` |
| `enable` | `false` |

O campo será utilizado para apresentar o identificador do fornecedor.

Como o ID será gerado automaticamente pelo banco de dados, o usuário não deverá digitá-lo manualmente.

---

**JLabel Nome**

Adicione um JLabel.

Configure:

| Propriedade | Valor |
|---|---|
| `variable` | `lblNome` |
| `text` | Nome |
| `enable` | `false` |

**JTextField Nome**

Adicione um `JTextField`.

Configure:

| Propriedade | Valor |
|---|---|
| `variable` | `textNome` |

Esse campo permitirá digitar o nome do fornecedor.

---

**Telefone**

Adicione um JTextField:

| Propriedade | Valor |
|---|---|
| `variable` | `textFone` |

Adicione também um JLabel:

| Propriedade | Valor |
|---|---|
| `variable` | `lblFone` |
| `text` | Fone |
| `enable` | `false` |

---

**E-mail**

Adicione um JTextField:

| Propriedade | Valor |
|---|---|
| `variable` | `textEmail` |

Adicione um JLabel:

| Propriedade | Valor |
|---|---|
| `variable` | `lblEmail` |
| `text` | Email |
| `enable` | `false` |

---

**Site**

Adicione um JTextField:

| Propriedade | Valor |
|---|---|
| `variable` | `textSite` |

Adicione um JLabel:

| Propriedade | Valor |
|---|---|
| `variable` | `lblSite` |
| `text` | Site |
| `enable` | `false` |

---

**O que é JTextField?**

O `JTextField` é um componente Swing utilizado para receber ou exibir textos em uma única linha.

Exemplos:

- Nome;
- Telefone;
- E-mail;
- Endereço;
- Código;
- Site.

**Exemplo**

```java
JTextField textNome = new JTextField();
```

Cria um campo de texto vazio.

Para obter o texto digitado:

```java
String nome = textNome.getText();
```

Para alterar o conteúdo:

```java
textNome.setText("Fornecedor ABC");
```

Para limpar:

```java
textNome.setText("");
```

**columns**

```java
textNome.setColumns(10);
```

Define a quantidade de colunas utilizada como referência para o tamanho preferencial do campo.

No entanto, quando usamos:

```java
textNome.setBounds(57, 43, 281, 20);
```

a largura e a altura reais do componente são definidas pelo `setBounds()`.

---

### Código final da classe frmFornecedor.java

```java
package view;

import javax.swing.JDialog;
import java.awt.Toolkit;
import javax.swing.JLabel;
import java.awt.Font;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

public class frmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatDarkLaf.setup();

        try {
            frmFornecedor dialog = new frmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Create the dialog.
     */
    public frmFornecedor() {

        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                frmFornecedor.class.getResource("/img/fornecedor.jpg")));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);

        // CENTRALIZAR A TELA AO ABRIR
        setLocationRelativeTo(null);

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setEnabled(false);
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setEnabled(false);
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setEnabled(false);
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setEnabled(false);
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);
    }
}
```

---

## Criando o pacote model

Agora vamos criar um novo pacote dentro do `src`.

No Eclipse:

1. Clique com o botão direito em `src`.
2. `New`.
3. `Package`.
4. Digite `model`.
5. Clique em Finish.

O pacote `model` será responsável por armazenar as classes que representam os dados do sistema.

**O que é Model?**

Em aplicações organizadas em camadas, o Model representa os dados e as regras relacionadas a esses dados.

No nosso projeto, por exemplo, a classe `Fornecedor` representará um fornecedor e suas informações.

A separação dos pacotes ajuda a organizar o sistema:

| Pacote | Responsabilidade |
|---|---|
| `view` | Interface gráfica |
| `database` | Conexão e acesso ao banco |
| `model` | Representação dos dados |

Essa organização facilita manutenção, compreensão e evolução do projeto.

---

## Criando a classe Fornecedor

Dentro do pacote `model`:

1. Clique com o botão direito.
2. `New`.
3. `Class`.
4. Nome: `Fornecedor`.
5. Clique em Finish.

A classe `Fornecedor` será responsável por representar os dados de um fornecedor.

**Atributos**

```java
private int idFornecedor;
private String nome;
private String fone;
private String email;
private String site;
```

Esses atributos correspondem às informações da tabela `fornecedores` criada anteriormente no MySQL.

| Java | Banco de dados | Tipo |
|---|---|---|
| `idFornecedor` | `idFornecedor` | INT |
| `nome` | `nome` | VARCHAR |
| `fone` | `fone` | VARCHAR |
| `email` | `email` | VARCHAR |
| `site` | `site` | VARCHAR |

**Por que os atributos são private?**

Utilizamos `private` para impedir que outras classes acessem diretamente os atributos.

Isso faz parte do conceito de **encapsulamento** da Programação Orientada a Objetos.

Em vez de acessar diretamente os atributos, outras classes utilizam métodos públicos para consultar ou alterar os valores.

---

## Getters e Setters

A classe `Fornecedor` possui métodos chamados getters e setters.

**Getter**

O Getter permite obter o valor armazenado em um atributo.

Exemplo:

```java
public String getNome() {
    return nome;
}
```

Esse método retorna o nome do fornecedor.

Quando outra classe chama:

```java
fornecedor.getNome();
```

ela recebe o valor armazenado no atributo `nome`.

**Setter**

O Setter permite alterar o valor de um atributo.

Exemplo:

```java
public void setNome(String nome) {
    this.nome = nome;
}
```

**Entendendo o this**

No código:

```java
this.nome = nome;
```

Existem dois elementos chamados `nome`:

- `this.nome`: atributo da classe.
- `nome`: parâmetro recebido pelo método.

O `this` indica que estamos nos referindo ao atributo do objeto atual.

Assim, o valor recebido pelo parâmetro é armazenado no atributo da classe.

---

### Código completo da classe Fornecedor.java

```java
package model;

public class Fornecedor {

    // MODELO DE DADOS DA TABELA FORNECEDORES

    private int idFornecedor;
    private String nome;
    private String fone;
    private String email;
    private String site;

    public int getIdFornecedor() {
        return idFornecedor;
    }

    public void setIdFornecedor(int idFornecedor) {
        this.idFornecedor = idFornecedor;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getFone() {
        return fone;
    }

    public void setFone(String fone) {
        this.fone = fone;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getSite() {
        return site;
    }

    public void setSite(String site) {
        this.site = site;
    }
}
```

---

## Utilizando a classe Fornecedor

A classe criada ainda não está conectada diretamente ao banco de dados.

Ela apenas representa os dados de um fornecedor dentro do Java.

Podemos criar um objeto e armazenar informações nele.

**Exemplo**

```java
Fornecedor fornecedor = new Fornecedor();

fornecedor.setNome("Loja ABC");
fornecedor.setFone("11999999999");
fornecedor.setEmail("contato@lojaabc.com");
fornecedor.setSite("www.lojaabc.com");
```

Agora o objeto possui os dados que foram definidos.

Para recuperar essas informações:

```java
System.out.println(fornecedor.getNome());
System.out.println(fornecedor.getFone());
System.out.println(fornecedor.getEmail());
System.out.println(fornecedor.getSite());
```

**Resultado**

```text
Loja ABC
11999999999
contato@lojaabc.com
www.lojaabc.com
```

O atributo `idFornecedor` não foi definido manualmente nesse exemplo. Quando o fornecedor for inserido no banco de dados, o MySQL poderá gerar o ID automaticamente por meio do `AUTO_INCREMENT`.

---

**Relação entre View, Model e Database**

Neste projeto, estamos começando a separar responsabilidades.

```text
┌─────────────────────┐
│        VIEW         │
│  Interface gráfica  │
│  Main               │
│  Sobre              │
│  frmFornecedor      │
└──────────┬──────────┘
           │
           │ Dados e interação
           v
┌─────────────────────┐
│        MODEL        │
│  Fornecedor         │
│  Representa dados   │
└─────────────────────┘

┌─────────────────────┐
│      DATABASE       │
│  Database.java      │
│  Conexão MySQL      │
└─────────────────────┘
```

A `View` apresenta a interface ao usuário.

O `Model` representa os dados utilizados pelo sistema.

O `Database` é responsável pela conexão com o banco de dados.

Posteriormente, essas partes serão integradas para que os dados digitados no formulário possam ser cadastrados, consultados, alterados e excluídos no banco.

---

**JLabel desabilitados**

No código, os labels recebem:

```java
lblNome.setEnabled(false);
```

Isso pode fazer com que o texto fique visualmente desabilitado, dependendo do Look and Feel.

Um JLabel normalmente não precisa ser desabilitado para impedir edição, porque ele não é um campo editável.

**Centralização das janelas**

Tanto `Sobre` quanto `frmFornecedor` utilizam:

```java
setLocationRelativeTo(null);
```

Isso centraliza as janelas na tela.

**O cadastro ainda não grava no banco**

A janela `frmFornecedor` possui os campos visuais, mas ainda não realiza operações SQL.

Até este ponto, temos:

- Interface do formulário;
- Campos para os dados;
- Classe Model `Fornecedor`;
- Conexão com o banco desenvolvida anteriormente.

O próximo passo será integrar esses componentes para realizar operações de cadastro.

---

## Guia Rápido de Memorização

| Código / conceito | Função |
|---|---|
| `dispose()` | Fecha e libera a janela |
| `ActionListener` | Trata eventos de ação |
| `actionPerformed()` | Executa quando uma ação é disparada |
| `MouseAdapter` | Facilita a implementação de eventos de mouse |
| `mouseClicked()` | Trata clique do mouse |
| `Desktop.getDesktop()` | Acessa funcionalidades do Desktop |
| `desktop.browse(uri)` | Solicita abertura de um endereço no navegador |
| `URI` | Representa um identificador/endereço de recurso |
| `setLocationRelativeTo(null)` | Centraliza a janela na tela |
| `JTextField` | Campo de entrada de texto |
| `getText()` | Obtém o texto de um componente |
| `setText()` | Altera o texto de um componente |
| `private` | Restringe acesso direto |
| `Getter` | Obtém o valor de um atributo |
| `Setter` | Altera o valor de um atributo |
| `this` | Referencia o objeto atual |
| `Model` | Representa dados e regras associadas |
| `View` | Interface gráfica da aplicação |

---

**Resumo Relâmpago**

1. `dispose()` fecha a janela atual e libera recursos gráficos.
2. `ActionListener` trata eventos de ação, como cliques em botões.
3. `MouseAdapter` facilita a criação de eventos relacionados ao mouse.
4. `Desktop.browse()` solicita que o navegador padrão abra uma URI.
5. `setLocationRelativeTo(null)` centraliza a janela na tela.
6. `JTextField` permite receber e exibir textos de uma linha.
7. Getters recuperam valores e setters alteram os atributos.
8. `this` referencia o objeto atual e diferencia atributos de parâmetros.
9. A classe `Fornecedor` representa os dados de um fornecedor no Java.
10. A separação entre `view`, `model` e `database` organiza as responsabilidades do projeto.

---

# BL-PDV: Validação de campos e cadastro de fornecedores

**Criando a classe Validador**

Nesta etapa, vamos criar uma classe responsável por controlar o que o usuário pode digitar nos campos de texto do sistema.

Por exemplo, podemos definir que:

- O campo Nome aceita até 50 caracteres.
- O campo Telefone aceita até 20 caracteres.
- Um campo numérico aceita somente números de 0 a 9.
- Um campo decimal aceita números com vírgula ou ponto como separador decimal.

Essa validação ajuda a evitar que o usuário digite informações fora do padrão esperado.

## Criando o package utils

Dentro da pasta `src`:

1. Clique com o botão direito.
2. Selecione **New → Package**.
3. Digite `utils`.
4. Clique em **Finish**.

Dentro desse package, crie uma classe chamada `Validador`.

O caminho ficará assim:

```text
src
└── utils
    └── Validador.java
```

### Código da classe Validador

```java
package utils;

import javax.swing.text.AttributeSet;
import javax.swing.text.BadLocationException;
import javax.swing.text.PlainDocument;

public class Validador extends PlainDocument {

    private static final long serialVersionUID = 1L;

    private int limite;
    private String tipo;

    public Validador(int limite) {
        super();
        this.limite = limite;
        this.tipo = "texto";
    }

    public Validador(int limite, String tipo) {
        super();
        this.limite = limite;
        this.tipo = tipo;
    }

    public void insertString(int ofs, String str, AttributeSet a)
            throws BadLocationException {

        // VERIFICAR SE O TEXTO É NULO
        if (str == null) {
            return;
        }

        // VERIFICA LIMITE DE CARACTERES
        if (getLength() + str.length() > limite) {
            return;
        }

        // VERIFICAR O TIPO DE TEXTO
        if (tipo.equals("texto")) {
            super.insertString(ofs, str, a);

        // VERIFICAR SE O NÚMERO É INTEIRO
        } else if (tipo.equals("inteiro")) {

            // ACEITA SOMENTE NÚMEROS DE 0 A 9
            if (str.matches("[0-9]+")) {
                super.insertString(ofs, str, a);
            }

        // VERIFICAR SE É DECIMAL
        } else if (tipo.equals("decimal")) {

            // TEXTO ATUAL NO CAMPO
            String textoAtual = getText(0, getLength());

            // TEXTO QUE SERÁ INSERIDO
            String novoTexto = textoAtual.substring(0, ofs)
                    + str
                    + textoAtual.substring(ofs);

            // ACEITA NÚMEROS E UMA VÍRGULA OU PONTO
            if (novoTexto.matches("[0-9]*([,.][0-9]*)?")) {
                super.insertString(ofs, str, a);
            }
        }
    }
}
```

**Entendendo a classe Validador**

**Herança de PlainDocument**

```java
public class Validador extends PlainDocument
```

A classe `Validador` herda de `PlainDocument`, uma classe do Java Swing responsável por controlar o conteúdo de documentos de texto.

Isso permite modificar o comportamento dos campos de texto, definindo regras para aquilo que pode ser digitado.

Em outras palavras, a classe `Validador` funciona como um filtro entre o teclado e o campo de texto.

**Atributos da classe**

```java
private int limite;
private String tipo;
```

- `limite`: determina a quantidade máxima de caracteres permitidos.
- `tipo`: determina qual regra de validação será utilizada.

O modificador `private` impede que esses atributos sejam acessados diretamente de outras classes.

**Primeiro construtor**

```java
public Validador(int limite) {
    super();
    this.limite = limite;
    this.tipo = "texto";
}
```

Esse construtor recebe apenas o limite de caracteres.

Como não foi informado um tipo específico, ele define automaticamente o tipo como `"texto"`.

Exemplo:

```java
new Validador(50);
```

Significa que o campo poderá receber texto com até 50 caracteres.

**Segundo construtor**

```java
public Validador(int limite, String tipo) {
    super();
    this.limite = limite;
    this.tipo = tipo;
}
```

Esse construtor recebe dois parâmetros:

- `limite`: quantidade máxima de caracteres.
- `tipo`: regra de validação que será aplicada.

Exemplo:

```java
new Validador(50, "texto");
```

Nesse caso, o campo terá limite de 50 caracteres e utilizará a validação de texto.

Também poderíamos utilizar:

```java
new Validador(10, "inteiro");
new Validador(10, "decimal");
```

**Método insertString()**

```java
public void insertString(int ofs, String str, AttributeSet a)
        throws BadLocationException
```

Esse método é chamado quando algum conteúdo é inserido no documento do campo de texto.

Seus parâmetros são:

| Parâmetro | Significado |
|---|---|
| `ofs` | Posição em que o conteúdo será inserido. |
| `str` | Texto que será inserido. |
| `a` | Atributos associados ao texto. |

A palavra `throws` indica que o método pode lançar uma exceção chamada `BadLocationException`, relacionada a uma posição inválida no documento.

Como estamos sobrescrevendo um método herdado de `PlainDocument`, podemos controlar o que acontece durante a inserção de conteúdo.

## Verificando se o texto é nulo

```java
if (str == null) {
    return;
}
```

Primeiro, verificamos se o conteúdo recebido é `null`.

Se for, o método utiliza `return` para interromper sua execução.

Isso evita tentar processar uma informação inexistente.

## Limitando a quantidade de caracteres

```java
if (getLength() + str.length() > limite) {
    return;
}
```

Aqui verificamos se a quantidade de caracteres ultrapassará o limite estabelecido.

- `getLength()`: retorna a quantidade de caracteres que já existem no campo.
- `str.length()`: retorna a quantidade de caracteres que estão sendo inseridos.
- `limite`: representa a quantidade máxima permitida.

Exemplo:

Se o limite for 50 e o campo já tiver 45 caracteres, não será possível inserir mais 6 caracteres de uma vez, pois o total chegaria a 51.

O `return` impede a inserção quando o limite é ultrapassado.

## Validando texto

```java
if (tipo.equals("texto")) {
    super.insertString(ofs, str, a);
}
```

Quando o tipo for `"texto"`, o conteúdo será inserido normalmente, respeitando o limite de caracteres.

O método `equals()` compara o conteúdo de duas Strings.

Já `super.insertString()` chama o método original da classe `PlainDocument`, realizando a inserção no campo.

## Validando números inteiros

```java
else if (tipo.equals("inteiro")) {

    if (str.matches("[0-9]+")) {
        super.insertString(ofs, str, a);
    }
}
```

Quando o tipo for `"inteiro"`, o sistema verifica se o conteúdo inserido contém somente números de 0 a 9.

O método `matches()` verifica se o texto corresponde a uma expressão regular (*Regex*).

A expressão:

```java
[0-9]+
```

Significa:

- `[0-9]`: aceita qualquer algarismo entre 0 e 9.
- `+`: exige pelo menos um caractere.

Exemplos:

| Entrada | Resultado |
|---|---|
| `123` | Aceita |
| `4567` | Aceita |
| `12a` | Rejeita |
| `abc` | Rejeita |
| `-10` | Rejeita |

Essa validação não permite números negativos, pois o sinal de menos não faz parte da expressão.

## Validando números decimais

```java
else if (tipo.equals("decimal")) {

    String textoAtual = getText(0, getLength());

    String novoTexto = textoAtual.substring(0, ofs)
            + str
            + textoAtual.substring(ofs);

    if (novoTexto.matches("[0-9]*([,.][0-9]*)?")) {
        super.insertString(ofs, str, a);
    }
}
```

Essa parte permite inserir números decimais utilizando vírgula ou ponto como separador.

Primeiro, obtemos o conteúdo que já existe no campo:

```java
String textoAtual = getText(0, getLength());
```

- `getText()`: recupera o conteúdo do documento.
- `0`: posição inicial da leitura.
- `getLength()`: quantidade total de caracteres existentes.

Depois, montamos uma String com o conteúdo que existiria após a inserção:

```java
String novoTexto = textoAtual.substring(0, ofs)
        + str
        + textoAtual.substring(ofs);
```

O método `substring()` permite obter partes de uma String.

A montagem considera três partes:

1. Texto que aparece antes da posição de inserção.
2. Novo conteúdo que será inserido.
3. Texto que aparece depois da posição de inserção.

Isso é importante porque a validação precisa considerar o resultado completo, não somente os caracteres novos.

**Entendendo a expressão regular**

```java
[0-9]*([,.][0-9]*)?
```

- `[0-9]*`: aceita zero ou mais números.
- `[,.]`: aceita vírgula ou ponto.
- `(...)`: agrupa uma parte da expressão.
- `?`: torna o grupo anterior opcional.

Exemplos:

| Entrada | Resultado |
|---|---|
| `100` | Aceita |
| `10,50` | Aceita |
| `10.50` | Aceita |
| `0,75` | Aceita |
| `10,50,20` | Rejeita |
| `10.50.20` | Rejeita |
| `10a` | Rejeita |

**Observação importante:** essa expressão também permite estados intermediários, como uma String vazia ou apenas um separador decimal. Isso pode ser útil durante a digitação, mas a validação final do valor deve ser feita antes de salvar os dados.

## Como utilizar a classe Validador

Depois de criar a classe, podemos utilizá-la em qualquer `JTextField`.

Exemplo:

```java
textNome.setDocument(new Validador(50));
```

Isso limita o campo a 50 caracteres.

Para aceitar somente números inteiros:

```java
textID.setDocument(new Validador(10, "inteiro"));
```

Para aceitar números decimais:

```java
textPreco.setDocument(new Validador(10, "decimal"));
```

**Atenção:** a classe `Validador` não altera automaticamente todos os campos do sistema. É necessário aplicar o validador individualmente em cada `JTextField`.

---

## Criando a classe FornecedorController

Agora vamos criar a classe responsável por fazer a comunicação entre a aplicação Java e o banco de dados.

Até aqui, temos três partes importantes:

- **View:** representa a interface gráfica que o usuário utiliza.
- **Model:** representa os dados e as informações do sistema.
- **Controller:** controla as operações e faz a comunicação entre a interface e o banco de dados.

Essa organização segue a ideia do padrão arquitetural MVC (*Model-View-Controller*).

## Criando o package controller

Dentro da pasta `src`:

1. Clique com o botão direito.
2. Selecione **New → Package**.
3. Digite `controller`.
4. Clique em **Finish**.

Dentro desse package, crie uma classe chamada `FornecedorController`.

A estrutura ficará assim:

```text
src
├── controller
│   └── FornecedorController.java
├── database
│   └── Database.java
├── model
│   └── Fornecedor.java
├── utils
│   └── Validador.java
└── view
    ├── Main.java
    ├── Sobre.java
    └── frmFornecedor.java
```

### Código da classe FornecedorController

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Fornecedor;

// SERÁ A CLASSE UTILIZADA PARA FAZER O CRUD
public class FornecedorController {

    // OBJETO DATABASE - ACESSO AO BANCO DE DADOS
    Database database = new Database();

    // MÉTODOS (FUNÇÕES) CRUD

    // ======================
    // ADICIONAR FORNECEDORES
    // ======================
    public void Adicionar(Fornecedor fornecedor) {

        try {

            String sql = """
                insert into fornecedores (nome, fone, email, site)
                values (?,?,?,?)
            """;

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // 1, 2, 3, 4 = (?, ?, ?, ?)
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            // FECHAR A CONEXÃO COM O BANCO
            stmt.close();
            con.close();

        } catch (Exception e) {
            System.out.println(2);
        }
    }
}
```

**Entendendo a classe FornecedorController**

**Importando as classes necessárias**

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Fornecedor;
```

Essas importações permitem utilizar recursos de diferentes partes do projeto.

| Importação | Finalidade |
|---|---|
| `Connection` | Representa uma conexão com o banco de dados. |
| `PreparedStatement` | Permite preparar e executar comandos SQL com parâmetros. |
| `Database` | Classe criada anteriormente para conectar ao MySQL. |
| `Fornecedor` | Classe Model que representa os dados de um fornecedor. |

**Criando o objeto Database**

```java
Database database = new Database();
```

Criamos um objeto da classe `Database`.

Esse objeto será utilizado para acessar o método `conectar()`, responsável por estabelecer a conexão com o banco de dados.

**Criando o método Adicionar()**

```java
public void Adicionar(Fornecedor fornecedor)
```

Esse método recebe um objeto da classe `Fornecedor`.

O objeto contém as informações que serão cadastradas:

- Nome.
- Telefone.
- E-mail.
- Site.

O tipo de retorno é `void`, ou seja, o método executa a operação, mas não devolve um resultado para quem o chamou.

**Criando o comando SQL**

```java
String sql = """
    insert into fornecedores (nome, fone, email, site)
    values (?,?,?,?)
""";
```

Esse comando realiza a inserção de um novo registro na tabela `fornecedores`.

A instrução SQL utilizada é:

```sql
INSERT INTO fornecedores (nome, fone, email, site)
VALUES (?, ?, ?, ?);
```

O comando `INSERT INTO` é utilizado para adicionar registros em uma tabela.

Os pontos de interrogação representam parâmetros que serão preenchidos posteriormente.

**Estabelecendo a conexão**

```java
Connection con = database.conectar();
```

Chamamos o método `conectar()` da classe `Database`.

O resultado é armazenado na variável `con`, que representa a conexão com o MySQL.

**Preparando o comando SQL**

```java
PreparedStatement stmt = con.prepareStatement(sql);
```

O `PreparedStatement` prepara o comando SQL para receber os valores.

Uma das vantagens desse recurso é permitir que os dados sejam enviados separadamente do comando SQL, reduzindo riscos de SQL Injection.

**Preenchendo os parâmetros**

```java
stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());
```

Aqui preenchemos os quatro parâmetros do comando SQL.

O primeiro argumento de `setString()` representa a posição do parâmetro, começando em 1.

O segundo argumento representa o valor que será enviado.

| Posição | Método | Informação |
|---|---|---|
| 1 | `getNome()` | Nome do fornecedor |
| 2 | `getFone()` | Telefone |
| 3 | `getEmail()` | E-mail |
| 4 | `getSite()` | Site |

Os métodos `getNome()`, `getFone()`, `getEmail()` e `getSite()` pertencem à classe `Fornecedor` e recuperam os valores armazenados no objeto.

**Executando o comando SQL**

```java
stmt.executeUpdate();
```

O método `executeUpdate()` executa comandos SQL que modificam os dados do banco.

É utilizado principalmente em operações como:

- `INSERT`: adicionar registros.
- `UPDATE`: atualizar registros.
- `DELETE`: excluir registros.

No nosso caso, ele executa o `INSERT`, adicionando o fornecedor à tabela.

**Fechando a conexão**

```java
stmt.close();
con.close();
```

Depois de executar o comando, fechamos o `PreparedStatement` e a conexão.

Isso libera os recursos utilizados pela aplicação.

**Tratamento de exceções**

```java
catch (Exception e) {
    System.out.println(2);
}
```

O `catch` captura possíveis erros que acontecerem dentro do bloco `try`.

Entretanto, imprimir apenas o número `2` não mostra qual foi o problema.

Uma forma mais útil de identificar o erro seria:

```java
catch (Exception e) {
    e.printStackTrace();
}
```

Assim, o Eclipse apresenta detalhes da exceção no console.

## Entendendo o CRUD

CRUD é uma sigla formada pelas quatro operações básicas utilizadas para manipular dados em um banco de dados.

| Letra | Operação | SQL | Finalidade |
|---|---|---|---|
| C | Create | `INSERT` | Criar ou adicionar registros. |
| R | Read | `SELECT` | Consultar registros. |
| U | Update | `UPDATE` | Atualizar registros. |
| D | Delete | `DELETE` | Excluir registros. |

Nesta etapa do projeto, estamos implementando a primeira operação: **Create**, responsável por adicionar fornecedores.

As demais operações serão implementadas posteriormente.

---

## Integrando o Controller à tela frmFornecedor

Agora vamos conectar a interface gráfica à classe responsável por salvar os dados no banco.

Para isso, precisamos criar dois objetos dentro do construtor de `frmFornecedor`.

**Importando as classes**

No início do arquivo `frmFornecedor.java`, adicione:

```java
import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;
```

Essas importações permitem utilizar o Controller, o Model e a classe de validação.

## Criando os objetos

Dentro do construtor `frmFornecedor()`, adicione:

```java
// OBJETO CONTROLLER
FornecedorController controller = new FornecedorController();

// OBJETO FORNECEDOR
Fornecedor fornecedor = new Fornecedor();
```

**Objeto Controller**

```java
FornecedorController controller = new FornecedorController();
```

Cria um objeto responsável por acessar os métodos de cadastro e demais operações do banco de dados.

**Objeto Fornecedor**

```java
Fornecedor fornecedor = new Fornecedor();
```

Cria um objeto que armazenará as informações digitadas pelo usuário.

O funcionamento será:

1. O usuário preenche os campos da tela.
2. Os valores são transferidos para o objeto `Fornecedor`.
3. O objeto é enviado ao `FornecedorController`.
4. O Controller executa o comando SQL.
5. O registro é inserido no banco de dados.

### 3.3. Aplicando a validação nos campos

Agora vamos configurar o limite de caracteres dos campos de texto.

No campo Nome:

```java
textNome.setDocument(new Validador(50));
```

No campo Telefone:

```java
textFone.setDocument(new Validador(20));
```

No campo E-mail:

```java
textEmail.setDocument(new Validador(50));
```

Cada linha associa um objeto `Validador` ao documento do respectivo campo.

Como estamos utilizando o construtor que recebe somente o limite, os campos utilizarão automaticamente o tipo `"texto"`.

**Observação:** apesar de o campo Telefone normalmente receber números, nesta configuração ele ainda aceita texto, pois estamos utilizando `new Validador(20)`, que define o tipo padrão como `"texto"`.

### Código da primeira versão de frmFornecedor

Nesta primeira etapa, a tela já possui os campos e suas respectivas validações, mas ainda não possui o botão de cadastro.

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

public class frmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatDarkLaf.setup();

        try {
            frmFornecedor dialog = new frmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Create the dialog.
     */
    public frmFornecedor() {

        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                frmFornecedor.class.getResource("/img/fornecedor.jpg")));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);

        // CENTRALIZAR A TELA AO ABRIR
        setLocationRelativeTo(null);

        // OBJETO CONTROLLER
        FornecedorController controller = new FornecedorController();

        // OBJETO FORNECEDOR
        Fornecedor fornecedor = new Fornecedor();

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setEnabled(false);
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);

        // VALIDAÇÃO DE NÚMERO MÁXIMO DE CARACTERES
        textNome.setDocument(new Validador(50));

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setEnabled(false);
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setEnabled(false);
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setEnabled(false);
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);
    }
}
```

---

## Configurando o botão Adicionar

Agora vamos adicionar um botão responsável por cadastrar os fornecedores.

**Adicionando o botão pelo WindowBuilder**

Abra `frmFornecedor.java` e vá para a aba **Design**.

Na área de componentes:

1. Localize `JButton`.
2. Arraste o botão para a tela de fornecedores.
3. Procure um ícone de adicionar com resolução de 64 × 64 pixels.
4. Coloque a imagem na pasta `img` do projeto.
5. Selecione o botão e configure suas propriedades.

Configure:

| Propriedade | Valor |
|---|---|
| `text` | Deixe vazio. |
| `icon` | Selecione a imagem de adicionar. |
| `variable` | `btnAdicionar` |
| `toolTipText` | `Adicionar` |
| `cursor` | `HAND_CURSOR` |

A propriedade `variable` define o nome da variável que representa o botão no código.

O `toolTipText` mostra uma pequena descrição quando o usuário posiciona o mouse sobre o botão.

O `HAND_CURSOR` altera o cursor para o formato de uma mão, indicando que o componente pode ser clicado.

**Entendendo o ActionListener**

Para fazer o botão executar uma ação, precisamos adicionar um evento.

No WindowBuilder:

1. Clique com o botão direito no botão Adicionar.
2. Selecione **Add**.
3. Entre em **Events**.
4. Selecione **action**.
5. Clique em **actionPerformed**.

O Eclipse criará uma estrutura semelhante a esta:

```java
btnAdicionar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        // CÓDIGO EXECUTADO AO CLICAR NO BOTÃO

    }
});
```

O `ActionListener` é responsável por escutar eventos de ação, como o clique em um botão.

O método `actionPerformed()` é executado quando o evento acontece.

Portanto, tudo que estiver dentro dele será executado quando o usuário clicar no botão.

---

## Configurando o botão Fornecedores e o botão Sobre no Main.java

Agora vamos melhorar a interação dos botões da tela principal.

Abra `Main.java` e vá para a aba **Design**.

Selecione o botão Fornecedores e configure:

| Propriedade | Valor |
|---|---|
| `cursor` | `HAND_CURSOR` |
| `toolTipText` | `Fornecedor` |

Faça o mesmo com o botão Sobre:

| Propriedade | Valor |
|---|---|
| `cursor` | `HAND_CURSOR` |
| `toolTipText` | `Sobre` |

Assim, os dois botões terão o mesmo comportamento visual de interação.

## Criando o evento do botão Fornecedores

Clique com o botão direito no botão Fornecedores.

Depois:

1. Selecione **Add**.
2. Entre em **Events**.
3. Selecione **action**.
4. Clique em **actionPerformed**.

Dentro do método criado, adicione:

```java
frmFornecedor fornecedor = new frmFornecedor();
fornecedor.setVisible(true);
```

**Entendendo os comandos**

```java
frmFornecedor fornecedor = new frmFornecedor();
```

Cria um novo objeto da classe `frmFornecedor`.

```java
fornecedor.setVisible(true);
```

Torna a janela visível para o usuário.

Assim, quando o usuário clicar no botão Fornecedores da tela principal, a janela de cadastro será aberta.

### Código completo de Main.java

```java
package view;

import java.awt.EventQueue;
import java.awt.Toolkit;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.JFrame;
import javax.swing.JPanel;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;
import javax.swing.JLabel;
import javax.swing.ImageIcon;
import java.awt.Font;
import java.awt.Color;
import javax.swing.SwingConstants;
import javax.swing.JButton;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import java.awt.Cursor;

public class Main extends JFrame {

    private static final long serialVersionUID = 1L;

    private JPanel contentPane;
    private JLabel lblData;

    // CRIAÇÃO DO OBJETO PARA CONEXÃO COM O BANCO DE DADOS
    Database db = new Database();

    private JButton btnNewButton;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Main frame = new Main();
                    frame.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Create the frame.
     */
    public Main() {

        setTitle("BL-PDV");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                Main.class.getResource("/img/blpvd.png")));

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        setContentPane(contentPane);
        contentPane.setLayout(null);

        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(
                Main.class.getResource("/img/banco.jpg")));
        lblDataBase.setBounds(10, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(35, 534, 103, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(135, 534, 20, 27);
        contentPane.add(lblStatus);

        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(
                Main.class.getResource("/img/calendario.jpg")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 64, 36);
        contentPane.add(lblData);

        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(
                Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblBLPDV);

        // BOTÃO FORNECEDOR
        JButton btnFornecedores = new JButton("Fornecedores");

        btnFornecedores.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {

                frmFornecedor fornecedor = new frmFornecedor();
                fornecedor.setVisible(true);
            }
        });

        btnFornecedores.setToolTipText("Fornecedor");
        btnFornecedores.setCursor(
                Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));

        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(new Color(0, 0, 0));
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));

        btnFornecedores.setIcon(new ImageIcon(
                Main.class.getResource("/img/fornecedor.jpg")));

        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(new Color(255, 255, 255));
        lblSistema.setBounds(84, 45, 74, 30);
        panelLateral.add(lblSistema);

        JLabel lblNewLabel = new JLabel("-------------------------------------");
        lblNewLabel.setForeground(new Color(255, 255, 255));
        lblNewLabel.setBounds(18, 457, 168, 23);
        panelLateral.add(lblNewLabel);

        btnNewButton = new JButton("Sobre");

        btnNewButton.setToolTipText("Sobre");
        btnNewButton.setCursor(
                Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));

        // EVENTO BOTÃO SOBRE
        btnNewButton.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // ABRIR TELA SOBRE
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });

        btnNewButton.setBackground(new Color(106, 90, 205));
        btnNewButton.setFont(new Font("Arial", Font.BOLD, 13));
        btnNewButton.setBorderPainted(false);
        btnNewButton.setHorizontalAlignment(SwingConstants.LEADING);

        btnNewButton.setIcon(new ImageIcon(
                Main.class.getResource("/img/sobre.jpg")));

        btnNewButton.setBounds(10, 479, 176, 48);
        panelLateral.add(btnNewButton);

        // VERIFICAR A CONEXÃO COM O BANCO DE DADOS
        if (db.testarConexao() == true) {

            System.out.println("Banco Conectado");

            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);

        } else {

            System.out.println("Erro na Conexão");

            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        // COMANDO O MÉTODO (FUNÇÃO) - atualizarData
        atualizarData();
    }

    // FUNÇÃO (MÉTODO) PARA ATUALIZAR A DATA DO SISTEMA
    private void atualizarData() {

        // OBTER A DATA DO SISTEMA OPERACIONAL
        DateTimeFormatter formatoData =
                DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        // ALTERAR O TEXTO DE lblData
        lblData.setText(data);
    }
}
```

**Entendendo o evento do botão Fornecedores**

O trecho principal é:

```java
btnFornecedores.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        frmFornecedor fornecedor = new frmFornecedor();
        fornecedor.setVisible(true);
    }
});
```

O funcionamento acontece da seguinte maneira:

1. `addActionListener()` registra um evento no botão.
2. `actionPerformed()` define o que será executado quando o botão for clicado.
3. `new frmFornecedor()` cria uma nova janela de fornecedores.
4. `setVisible(true)` exibe essa janela.

O botão Sobre utiliza a mesma lógica, mas cria um objeto da classe `Sobre`.

---

## Configurando a janela frmFornecedor como modal

Agora vamos alterar uma propriedade da janela de fornecedores.

Abra `frmFornecedor.java` e vá para a aba **Design**.

1. Clique na área principal da janela, não em um componente interno.
2. Na área de componentes, selecione `javax`.
3. Procure a propriedade `modal`.
4. Altere seu valor para `true`.
5. Volte para a aba **Source**.

O Eclipse deverá adicionar a seguinte linha ao construtor:

```java
setModal(true);
```

**O que significa uma janela modal?**

Uma janela modal impede que o usuário interaja com outras janelas da mesma aplicação enquanto ela estiver aberta.

No nosso projeto, isso significa que, ao abrir a janela Fornecedores, o usuário deverá finalizar ou fechar essa janela antes de voltar a utilizar a tela principal.

Isso é útil quando uma operação precisa ser concluída antes de continuar.

**Comparação:**

| Tipo de janela | Comportamento |
|---|---|
| Modal | Bloqueia a interação com outras janelas da aplicação. |
| Não modal | Permite utilizar outras janelas enquanto ela permanece aberta. |

No projeto BL-PDV, a janela de fornecedores será modal.

---

## Configurando a validação do campo Nome

Agora vamos modificar a linha de validação do campo Nome.

Antes:

```java
textNome.setDocument(new Validador(50));
```

Depois:

```java
textNome.setDocument(new Validador(50, "texto"));
```

A diferença é que agora estamos informando explicitamente o tipo de validação.

O resultado continua sendo um campo de texto com limite de 50 caracteres.

**Atenção à escrita:** em Java, a palavra-chave é `new`, sempre com letra minúscula. Portanto, `New Validador` está incorreto.

---

## Programando o botão Adicionar

Agora vamos implementar a parte mais importante desta etapa: o cadastro de fornecedores.

O objetivo é fazer com que o botão:

1. Verifique se o nome foi preenchido.
2. Verifique se o telefone foi preenchido.
3. Transfira as informações dos campos para o objeto `Fornecedor`.
4. Envie o objeto ao `FornecedorController`.
5. Mostre uma mensagem de confirmação.

**Importando as classes necessárias**

No início de `frmFornecedor.java`, adicione:

```java
import javax.swing.JOptionPane;
import javax.swing.JButton;
import javax.swing.ImageIcon;

import java.awt.Cursor;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
```

Essas classes são utilizadas para criar o botão, configurar seu comportamento e exibir mensagens.

| Classe | Finalidade |
|---|---|
| `JOptionPane` | Exibir caixas de diálogo e mensagens. |
| `JButton` | Criar botões. |
| `ImageIcon` | Exibir imagens e ícones. |
| `Cursor` | Alterar o formato do cursor do mouse. |
| `ActionListener` | Escutar eventos de ação. |
| `ActionEvent` | Representar o evento ocorrido. |

## Criando a variável do botão

Na declaração dos atributos da classe, adicione:

```java
private JButton btnAdicionar;
```

Essa variável representa o botão Adicionar.

## Criando o evento do botão

Dentro do construtor `frmFornecedor()`, depois da criação dos campos de texto, adicione:

```java
// EVENTO DO BOTÃO ADICIONAR
btnAdicionar = new JButton("");

btnAdicionar.addActionListener(new ActionListener() {

    public void actionPerformed(ActionEvent e) {

        if (textNome.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                    null,
                    "Preencha o nome do fornecedor."
            );

            textNome.requestFocus();

        } else if (textFone.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                    null,
                    "Preencha o telefone do fornecedor."
            );

        } else {

            // TRANSFERIR OS DADOS DA TELA PARA O OBJETO
            fornecedor.setNome(textNome.getText());
            fornecedor.setFone(textFone.getText());
            fornecedor.setEmail(textEmail.getText());
            fornecedor.setSite(textSite.getText());

            // ENVIAR O OBJETO PARA O CONTROLLER
            controller.Adicionar(fornecedor);

            // MENSAGEM DE CONFIRMAÇÃO
            JOptionPane.showMessageDialog(
                    null,
                    "Fornecedor adicionado com sucesso."
            );
        }
    }
});

btnAdicionar.setCursor(
        Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnAdicionar.setToolTipText("Adicionar");

btnAdicionar.setIcon(new ImageIcon(
        frmFornecedor.class.getResource("/img/adicionar.jpg")
));

btnAdicionar.setBounds(29, 338, 89, 73);

getContentPane().add(btnAdicionar);
```

**Entendendo a validação dos campos**

**Verificando o nome**

```java
if (textNome.getText().isBlank()) {
```

- `getText()`: recupera o conteúdo digitado no campo.
- `isBlank()`: verifica se a String está vazia ou contém somente espaços em branco.

Se o usuário não preencher o nome, a condição será verdadeira.

**Exibindo a mensagem**

```java
JOptionPane.showMessageDialog(
        null,
        "Preencha o nome do fornecedor."
);
```

O método `showMessageDialog()` exibe uma caixa de diálogo com uma mensagem.

O primeiro parâmetro representa a janela responsável pela mensagem. Quando utilizamos `null`, a mensagem não fica associada diretamente a uma janela específica.

O segundo parâmetro é o texto que será apresentado.

**Posicionando o cursor no campo**

```java
textNome.requestFocus();
```

O método `requestFocus()` solicita que o campo Nome receba o foco.

Isso permite que o usuário continue digitando diretamente no campo que precisa ser preenchido.

**Verificando o telefone**

```java
else if (textFone.getText().isBlank()) {
```

Se o nome estiver preenchido, o sistema verifica se o telefone está vazio.

Caso esteja, apresenta a mensagem:

```java
"Preencha o telefone do fornecedor."
```

O `else if` significa que essa segunda condição somente será verificada se a primeira condição for falsa.

## Transferindo os dados da tela para o objeto

Se o nome e o telefone estiverem preenchidos, o programa executará:

```java
fornecedor.setNome(textNome.getText());
fornecedor.setFone(textFone.getText());
fornecedor.setEmail(textEmail.getText());
fornecedor.setSite(textSite.getText());
```

Aqui acontece a transferência das informações da interface gráfica para o objeto `Fornecedor`.

Cada método `set` recebe o conteúdo de um campo.

| Campo da tela | Método utilizado |
|---|---|
| `textNome` | `setNome()` |
| `textFone` | `setFone()` |
| `textEmail` | `setEmail()` |
| `textSite` | `setSite()` |

Os métodos `setNome()`, `setFone()`, `setEmail()` e `setSite()` são *setters* da classe `Fornecedor`.

Eles permitem modificar os atributos privados do objeto.

**Exemplo prático:**

Imagine que o usuário digitou:

- Nome: Mercado Central.
- Telefone: 11999999999.
- E-mail: contato@mercadocentral.com.
- Site: www.mercadocentral.com.

Depois dos comandos `set`, o objeto `fornecedor` terá essas informações armazenadas em seus atributos.

## Enviando o objeto para o Controller

```java
controller.Adicionar(fornecedor);
```

Agora enviamos o objeto completo para o método `Adicionar()` da classe `FornecedorController`.

O Controller recebe os dados e utiliza o JDBC para executar o comando SQL no MySQL.

O caminho dos dados é:

```text
JTextField
    ↓
Objeto Fornecedor
    ↓
FornecedorController
    ↓
PreparedStatement
    ↓
MySQL
    ↓
Tabela fornecedores
```

Essa separação permite que a interface gráfica não precise executar diretamente os comandos SQL.

## Exibindo a mensagem de confirmação

```java
JOptionPane.showMessageDialog(
        null,
        "Fornecedor adicionado com sucesso."
);
```

Depois da chamada ao Controller, o programa apresenta uma mensagem informando que o fornecedor foi adicionado.

**Observação importante:** no código atual da aula, o método `Adicionar()` não retorna um resultado para a tela. Por isso, a mensagem pode aparecer mesmo se ocorrer algum erro durante a gravação no banco. Em uma versão mais completa do sistema, o Controller deverá retornar `true` ou `false` para confirmar se o cadastro realmente foi realizado.

---

### Código completo atualizado de frmFornecedor.java

Abaixo está o código reunindo a janela, os campos, as validações e o evento do botão Adicionar.

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

import javax.swing.JButton;
import javax.swing.ImageIcon;

import java.awt.Cursor;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;

public class frmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;
    private JButton btnAdicionar;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        // USO DA BIBLIOTECA FLATLAF (SWING MODERNO)
        FlatDarkLaf.setup();

        try {

            frmFornecedor dialog = new frmFornecedor();

            dialog.setDefaultCloseOperation(
                    JDialog.DISPOSE_ON_CLOSE
            );

            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Create the dialog.
     */
    public frmFornecedor() {

        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
                frmFornecedor.class.getResource("/img/fornecedor.jpg")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);

        // CENTRALIZAR A TELA AO ABRIR
        setLocationRelativeTo(null);

        // OBJETO CONTROLLER
        FornecedorController controller = new FornecedorController();

        // OBJETO FORNECEDOR
        Fornecedor fornecedor = new Fornecedor();

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setEnabled(false);
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);

        // VALIDAÇÃO DE NÚMERO MÁXIMO DE CARACTERES
        textNome.setDocument(new Validador(50, "texto"));

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setEnabled(false);
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setEnabled(false);
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setEnabled(false);
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);

        // EVENTO DO BOTÃO ADICIONAR
        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                            null,
                            "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                            null,
                            "Preencha o telefone do fornecedor."
                    );

                } else {

                    // TRANSFERIR OS DADOS DA TELA PARA O OBJETO
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    // ENVIAR O OBJETO PARA O CONTROLLER
                    controller.Adicionar(fornecedor);

                    // MENSAGEM DE CONFIRMAÇÃO
                    JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor adicionado com sucesso."
                    );
                }
            }
        });

        btnAdicionar.setCursor(
                Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
                frmFornecedor.class.getResource("/img/adicionar.jpg")
        ));

        btnAdicionar.setBounds(29, 338, 89, 73);

        getContentPane().add(btnAdicionar);
    }
}
```

---

**Testando o cadastro de fornecedores**

Agora que a interface e o Controller estão conectados, vamos testar se os dados estão sendo gravados corretamente no banco de dados.

**Executando o sistema**

1. Abra `Main.java`.
2. Clique com o botão direito no arquivo.
3. Selecione **Run As → Java Application**.
4. Aguarde a abertura da tela principal do BL-PDV.

**Abrindo a tela de fornecedores**

Na tela principal:

1. Clique no botão **Fornecedores**.
2. A janela de cadastro será aberta.
3. Preencha os campos Nome, Telefone, E-mail e Site.
4. Clique no botão Adicionar.

Exemplo de cadastro:

| Campo | Informação |
|---|---|
| Nome | Mercado Central |
| Telefone | 11999999999 |
| E-mail | contato@mercadocentral.com |
| Site | www.mercadocentral.com |

Se o nome ou telefone estiver vazio, o sistema deverá apresentar uma mensagem solicitando o preenchimento.

Se os dois campos obrigatórios estiverem preenchidos, o sistema enviará os dados para o Controller.

## Verificando os dados no MySQL Workbench

Agora vamos conferir se o fornecedor realmente foi cadastrado.

1. Abra o MySQL Workbench.
2. Acesse a conexão criada anteriormente.
3. Abra uma nova aba de consulta SQL.
4. Execute:

```sql
USE blpdv;
```

Esse comando seleciona o banco de dados `blpdv`.

Depois, execute:

```sql
SELECT * FROM fornecedores;
```

O comando `SELECT` consulta os registros da tabela.

O `*` significa que queremos visualizar todas as colunas disponíveis.

Se o cadastro tiver sido realizado corretamente, o fornecedor deverá aparecer no resultado da consulta.

Exemplo de resultado esperado:

| idFornecedor | nome | fone | email | site |
|---|---|---|---|---|
| 1 | Mercado Central | 11999999999 | contato@mercadocentral.com | www.mercadocentral.com |

O valor de `idFornecedor` é preenchido automaticamente pelo banco de dados, pois a coluna foi criada com `AUTO_INCREMENT`.

**Entendendo o caminho completo do cadastro**

Essa etapa é importante porque conecta praticamente todas as partes do projeto.

```text
USUÁRIO
   |
   | Preenche os campos
   v
frmFornecedor.java
   |
   | Validador verifica as entradas
   |
   | Dados são transferidos pelos setters
   v
model.Fornecedor
   |
   | Objeto enviado ao Controller
   v
controller.FornecedorController
   |
   | Prepara o comando SQL
   | Preenche os parâmetros
   v
PreparedStatement
   |
   | Executa INSERT
   v
MySQL
   |
   v
Tabela fornecedores
```

Cada classe possui uma responsabilidade:

| Classe | Responsabilidade |
|---|---|
| `frmFornecedor` | Exibir a tela e receber os dados do usuário. |
| `Validador` | Controlar o conteúdo digitado nos campos. |
| `Fornecedor` | Armazenar os dados do fornecedor. |
| `FornecedorController` | Executar a operação de cadastro. |
| `Database` | Estabelecer a conexão com o banco de dados. |

---

**Observações importantes e boas práticas**

**A mensagem de sucesso não garante que o cadastro foi realizado**

No código atual, temos:

```java
controller.Adicionar(fornecedor);

JOptionPane.showMessageDialog(
        null,
        "Fornecedor adicionado com sucesso."
);
```

O problema é que `Adicionar()` possui retorno `void`.

Isso significa que a tela não recebe nenhuma informação sobre o resultado da operação.

Se o banco estiver desconectado ou ocorrer um erro no comando SQL, a mensagem de sucesso ainda poderá aparecer.

Em uma evolução futura, o método poderá retornar um valor booleano:

- `true`: cadastro realizado.
- `false`: cadastro não realizado.

Assim, a interface poderá apresentar a mensagem correta.

**Melhorando o tratamento de erros**

Atualmente, o Controller utiliza:

```java
catch (Exception e) {
    System.out.println(2);
}
```

Essa instrução não informa a causa do erro.

Uma alternativa melhor para identificar problemas durante os testes é:

```java
catch (Exception e) {
    e.printStackTrace();
}
```

Isso permite visualizar a exceção e sua origem no console do Eclipse.

**Utilizando try-with-resources**

Uma boa prática em JDBC é utilizar `try-with-resources` para fechar automaticamente os recursos utilizados.

Exemplo de implementação aprimorada:

```java
public boolean adicionar(Fornecedor fornecedor) {

    String sql = """
        INSERT INTO fornecedores (nome, fone, email, site)
        VALUES (?, ?, ?, ?)
    """;

    try (
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql)
    ) {

        if (con == null) {
            return false;
        }

        stmt.setString(1, fornecedor.getNome());
        stmt.setString(2, fornecedor.getFone());
        stmt.setString(3, fornecedor.getEmail());
        stmt.setString(4, fornecedor.getSite());

        return stmt.executeUpdate() > 0;

    } catch (Exception e) {
        e.printStackTrace();
        return false;
    }
}
```

**Observação:** para utilizar essa versão, também será necessário ajustar o tratamento de uma conexão nula, pois o `try-with-resources` não aceita uma conexão inexistente como recurso. A implementação acima ilustra a ideia, mas a verificação de `null` deve ocorrer antes de criar o `PreparedStatement` em uma versão final.

O importante é entender que `try-with-resources` fecha automaticamente os recursos quando o bloco termina, mesmo se acontecer uma exceção.

**Limitações da validação atual**

A classe `Validador` foi criada para controlar a inserção de texto, mas existem alguns detalhes importantes:

- O telefone ainda aceita letras porque utiliza o tipo padrão `"texto"`.
- O campo E-mail limita a quantidade de caracteres, mas não verifica se o endereço possui formato válido.
- O campo Site não recebeu um `Validador` no código apresentado.
- O limite de caracteres precisa considerar situações como substituir um texto selecionado, não apenas inserir caracteres no final.
- A validação do campo não substitui a validação final antes de gravar no banco.

Essas melhorias podem ser implementadas em etapas posteriores.

---

## Guia rápido de memorização

| Recurso | Para que serve |
|---|---|
| `PlainDocument` | Controla o conteúdo de um documento de texto. |
| `insertString()` | Controla a inserção de caracteres. |
| `getLength()` | Retorna a quantidade de caracteres existentes. |
| `matches()` | Verifica se uma String corresponde a uma Regex. |
| `substring()` | Extrai uma parte de uma String. |
| `setDocument()` | Associa um documento ao campo de texto. |
| `PreparedStatement` | Prepara comandos SQL com parâmetros. |
| `setString()` | Preenche parâmetros do tipo String. |
| `executeUpdate()` | Executa comandos SQL que modificam dados. |
| `JOptionPane` | Exibe mensagens em caixas de diálogo. |
| `isBlank()` | Verifica se uma String está vazia ou contém somente espaços. |
| `requestFocus()` | Solicita foco para um componente. |
| `ActionListener` | Escuta eventos de ação. |
| `actionPerformed()` | Executa o código quando o evento acontece. |
| `setVisible(true)` | Torna uma janela visível. |
| `setModal(true)` | Define uma janela como modal. |
| `HAND_CURSOR` | Exibe o cursor em formato de mão. |

---

**Resumo Relâmpago**

1. A classe `Validador` herda de `PlainDocument` e controla o conteúdo digitado nos campos de texto.
2. O Validador permite estabelecer limites de caracteres e regras para texto, números inteiros e decimais.
3. A classe `FornecedorController` é responsável por executar as operações relacionadas ao cadastro no banco de dados.
4. O método `Adicionar()` recebe um objeto `Fornecedor` e utiliza JDBC para inserir seus dados no MySQL.
5. O `PreparedStatement` prepara o comando SQL e o `setString()` preenche seus parâmetros.
6. O `executeUpdate()` executa o comando `INSERT`, adicionando o fornecedor à tabela.
7. A tela `frmFornecedor` utiliza os objetos `FornecedorController` e `Fornecedor` para enviar os dados.
8. O botão Adicionar utiliza `ActionListener` para validar os campos e executar o cadastro.
9. O botão Fornecedores do `Main.java` abre a tela de cadastro, que foi configurada como modal.
10. O cadastro é conferido no MySQL Workbench utilizando `USE blpdv;` e `SELECT * FROM fornecedores;`.

---

# Projeto BL-PDV: CRUD de Fornecedores (Limpar, Buscar e Editar)

Nesta aula, continuamos o desenvolvimento do sistema **BL-PDV**, utilizando Java, Swing, MySQL e JDBC.

O objetivo é ampliar a tela de fornecedores, adicionando três funcionalidades:

- **Limpar:** apaga os dados preenchidos nos campos.
- **Buscar:** consulta um fornecedor cadastrado no banco de dados.
- **Editar:** atualiza as informações de um fornecedor existente.

Essas funcionalidades fazem parte do conceito de **CRUD**, utilizado para realizar operações básicas de manipulação de dados.

---

# Relembrando o CRUD

CRUD é uma sigla formada pelas quatro operações fundamentais utilizadas em sistemas que trabalham com bancos de dados.

| Operação | Significado | Função |
|---|---|---|
| Create | Criar | Cadastrar novos registros. |
| Read | Ler | Consultar registros existentes. |
| Update | Atualizar | Modificar registros cadastrados. |
| Delete | Excluir | Remover registros. |

No nosso projeto BL-PDV, estamos desenvolvendo essas operações para a tabela `fornecedores`.

Nesta aula, trabalharemos principalmente com:

- **Create:** já implementado anteriormente, por meio do botão Adicionar.
- **Read:** será implementado pelo botão Buscar.
- **Update:** será implementado pelo botão Editar.
- **Delete:** ainda será desenvolvido em uma próxima etapa.

## Criando o botão Limpar

A primeira funcionalidade será permitir que o usuário apague rapidamente todas as informações preenchidas na tela de fornecedores.

**Adicionando o botão no WindowBuilder**

No Eclipse, abra a classe `frmFornecedor.java` e acesse a aba **Design**.

Em seguida:

1. Procure na internet um ícone de limpeza com tamanho de 64 × 64 pixels.
2. Salve a imagem na pasta `img` do projeto.
3. Arraste um `JButton` para a tela.
4. Configure suas propriedades:

| Propriedade | Valor |
|---|---|
| Text | Vazio |
| Variable | `btnLimpar` |
| Icon | Imagem de limpeza |
| Cursor | `HAND_CURSOR` |
| ToolTipText | `Limpar campos` |

O cursor `HAND_CURSOR` altera o ponteiro do mouse para o formato de uma mão quando ele passa sobre o botão, indicando que o elemento pode ser clicado.

## Criando o evento do botão

Clique com o botão direito no botão Limpar e acesse:

**Add → Action → actionPerformed**

Dentro do evento, chamaremos um método responsável por limpar os campos:

```java
limparCampos();
```

Esse método será criado fora do construtor da classe:

```java
void limparCampos() {
    textID.setText(null);
    textNome.setText(null);
    textFone.setText(null);
    textEmail.setText(null);
    textSite.setText(null);

    btnAdicionar.setEnabled(true);
}
```

**Entendendo o método `limparCampos()`**

O método `limparCampos()` centraliza a operação de limpeza da tela.

- `textID.setText(null)`: apaga o conteúdo do campo de ID.
- `textNome.setText(null)`: apaga o nome.
- `textFone.setText(null)`: apaga o telefone.
- `textEmail.setText(null)`: apaga o e-mail.
- `textSite.setText(null)`: apaga o site.
- `btnAdicionar.setEnabled(true)`: habilita novamente o botão Adicionar.

**Por que habilitar o botão Adicionar?**

Quando buscamos um fornecedor, o botão Adicionar é desabilitado para evitar que o usuário confunda uma consulta com um novo cadastro.

Ao limpar os campos, queremos retornar a tela ao estado inicial. Por isso, habilitamos novamente o botão.

**Entendendo `setText(null)`**

O método `setText()` altera o conteúdo de um componente de texto.

```java
textNome.setText("Bruss Loza");
```

Coloca o texto `Bruss Loza` no campo.

```java
textNome.setText(null);
```

Apaga o conteúdo do campo.

**Entendendo `setEnabled()`**

O método `setEnabled()` habilita ou desabilita um componente.

```java
btnAdicionar.setEnabled(false);
```

Desabilita o botão.

```java
btnAdicionar.setEnabled(true);
```

Habilita o botão novamente.

## Integrando a limpeza ao cadastro

Depois que um fornecedor for cadastrado com sucesso, também chamaremos o método `limparCampos()`.

Assim, não será necessário clicar manualmente no botão Limpar após cada cadastro.

No evento do botão Adicionar:

```java
// MENSAGEM DE CONFIRMAÇÃO
JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");

// LIMPAR CAMPOS
limparCampos();
```

Dessa forma, após o cadastro, os campos serão apagados automaticamente.

---

## Criando a funcionalidade Buscar — CRUD READ

Agora vamos implementar a operação **Read**, responsável por consultar informações que já estão armazenadas no banco de dados.

O usuário poderá informar o nome de um fornecedor e clicar no botão Buscar. O sistema fará uma consulta no MySQL e preencherá os campos da tela com os dados encontrados.

## Adicionando o botão Buscar

Na aba Design de `frmFornecedor.java`:

1. Procure um ícone de lupa ou busca com tamanho de 24 × 24 pixels.
2. Coloque a imagem na pasta `img` do projeto.
3. Adicione um novo `JButton` à tela.
4. Configure as propriedades:

| Propriedade | Valor |
|---|---|
| Text | `Buscar` |
| Variable | `btnBuscar` |
| Icon | Ícone de busca |
| Cursor | `HAND_CURSOR` |
| Convert field to local | Ativado |

O botão será utilizado para iniciar a pesquisa do fornecedor.

## Criando o evento do botão Buscar

Clique com o botão direito no botão e acesse:

**Add → Action → actionPerformed**

Dentro do evento, adicione:

```java
// VALIDAÇÃO
if(textNome.getText().isBlank()) {

    JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor");
    textNome.requestFocus();

} else {

    String nome = textNome.getText();

    Fornecedor fornecedor = controller.buscar(nome);

    // SE EXISTIR UM FORNECEDOR CADASTRADO
    if(fornecedor != null) {

        textID.setText(String.valueOf(fornecedor.getIdFornecedor()));
        textNome.setText(fornecedor.getNome());
        textFone.setText(fornecedor.getFone());
        textEmail.setText(fornecedor.getEmail());
        textSite.setText(fornecedor.getSite());

        // DESABILITAR O BOTÃO ADICIONAR
        btnAdicionar.setEnabled(false);

    } else {

        JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado");
        limparCampos();

    }
}
```

**Entendendo a validação**

Antes de realizar a pesquisa, precisamos verificar se o usuário informou algum nome.

```java
if(textNome.getText().isBlank())
```

- `getText()`: obtém o conteúdo digitado no campo.
- `isBlank()`: verifica se o texto está vazio ou contém somente espaços em branco.
- `if`: executa o bloco de código caso a condição seja verdadeira.

Se o campo estiver vazio, será apresentada uma mensagem:

```java
JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor");
```

Depois:

```java
textNome.requestFocus();
```

O método `requestFocus()` coloca o foco no campo Nome, permitindo que o usuário digite sem precisar clicar novamente nele.

##  Obtendo o nome para a pesquisa

```java
String nome = textNome.getText();
```

Criamos uma variável `nome` para armazenar o texto digitado pelo usuário.

Em seguida:

```java
Fornecedor fornecedor = controller.buscar(nome);
```

Chamamos o método `buscar()` da classe `FornecedorController`, enviando o nome como parâmetro.

O método fará a consulta no banco de dados e retornará um objeto `Fornecedor`, caso encontre um resultado.

## Verificando se o fornecedor existe

```java
if(fornecedor != null)
```

Essa condição verifica se o método retornou um objeto válido.

- Se `fornecedor` for diferente de `null`, significa que um fornecedor foi encontrado.
- Se `fornecedor` for igual a `null`, significa que a consulta não retornou um fornecedor.

Quando o fornecedor é encontrado, seus dados são colocados nos campos da tela.

## Preenchendo os campos automaticamente

```java
textID.setText(String.valueOf(fornecedor.getIdFornecedor()));
textNome.setText(fornecedor.getNome());
textFone.setText(fornecedor.getFone());
textEmail.setText(fornecedor.getEmail());
textSite.setText(fornecedor.getSite());
```

Cada linha obtém uma informação do objeto `Fornecedor` e a apresenta no campo correspondente.

Observe que o ID utiliza:

```java
String.valueOf(fornecedor.getIdFornecedor())
```

Isso acontece porque `getIdFornecedor()` retorna um número inteiro, enquanto `JTextField.setText()` recebe uma `String`.

O método `String.valueOf()` converte o valor numérico para texto.

**Desabilitando o botão Adicionar**

```java
btnAdicionar.setEnabled(false);
```

Quando encontramos um fornecedor, desabilitamos o botão Adicionar.

Isso ajuda a evitar que o usuário cadastre novamente um fornecedor enquanto está consultando ou preparando a edição de um registro existente.

## Configurando a tecla Enter para buscar

Adicione esta linha no construtor:

```java
getRootPane().setDefaultButton(btnBuscar);
```

Ela define o botão Buscar como o botão padrão da janela.

Assim, quando o usuário pressionar **Enter**, o evento do botão Buscar será executado, sem precisar clicar nele com o mouse.

---

## Implementando o método `buscar()` no FornecedorController

Agora precisamos criar o método que realmente fará a consulta no banco de dados.

Abra:

`src → controller → FornecedorController.java`

Adicione o seguinte import:

```java
import java.sql.ResultSet;
```

O `ResultSet` é utilizado para armazenar e percorrer os resultados retornados por uma consulta SQL.

### Código do método Buscar

```java
public Fornecedor buscar(String nome) {
    try {

        String sql = """
            select idFornecedor, nome, fone, email, site
            from fornecedores
            where nome like ?
        """;

        Fornecedor fornecedor = null;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, "%" + nome + "%");

        ResultSet rs = stmt.executeQuery();

        // SE EXISTIR UM FORNECEDOR COM O NOME PESQUISADO
        if(rs.next()) {

            fornecedor = new Fornecedor();

            fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
            fornecedor.setNome(rs.getString("Nome"));
            fornecedor.setFone(rs.getString("Fone"));
            fornecedor.setEmail(rs.getString("Email"));
            fornecedor.setSite(rs.getString("Site"));

        }

        // FECHAR AS CONEXÕES
        rs.close();
        stmt.close();
        con.close();

        return fornecedor;

    } catch (Exception e) {

        System.out.println(e);
        return null;

    }
}
```

**Entendendo a consulta SQL**

```sql
select idFornecedor, nome, fone, email, site
from fornecedores
where nome like ?
```

Vamos entender cada parte:

**SELECT**

Define quais colunas queremos consultar.

```sql
select idFornecedor, nome, fone, email, site
```

Estamos solicitando o ID, nome, telefone, e-mail e site do fornecedor.

**FROM**

Define a tabela de onde os dados serão obtidos.

```sql
from fornecedores
```

A consulta será realizada na tabela `fornecedores`.

**WHERE**

Define uma condição para filtrar os resultados.

```sql
where nome like ?
```

A pesquisa será feita considerando a coluna `nome`.

O símbolo `?` representa um parâmetro que será preenchido pelo Java.

**Entendendo o operador LIKE**

O operador `LIKE` permite realizar pesquisas utilizando padrões de texto.

No nosso código:

```java
stmt.setString(1, "%" + nome + "%");
```

Estamos preenchendo o primeiro parâmetro da consulta com o nome informado pelo usuário, colocando o caractere `%` antes e depois.

O `%` é um caractere curinga do SQL. Ele representa qualquer sequência de caracteres.

Por exemplo, suponha que exista este fornecedor:

`Fornecedor: Mercado Central`

Se pesquisarmos:

`Central`

A consulta será equivalente a:

```sql
where nome like '%Central%'
```

Isso permite encontrar o fornecedor mesmo que o usuário não digite o nome completo.

Outros exemplos:

| Pesquisa | Padrão | Resultado esperado |
|---|---|---|
| `Mercado` | `%Mercado%` | Nomes que contenham Mercado. |
| `Central` | `%Central%` | Nomes que contenham Central. |
| `Mercado Central` | `%Mercado Central%` | Nomes que contenham essa expressão. |

**Observação importante:** dependendo da configuração de comparação do MySQL, a pesquisa pode não diferenciar letras maiúsculas e minúsculas.

**Entendendo o PreparedStatement**

```java
PreparedStatement stmt = con.prepareStatement(sql);
```

O `PreparedStatement` prepara uma instrução SQL que possui parâmetros.

Depois, utilizamos:

```java
stmt.setString(1, "%" + nome + "%");
```

O número `1` indica que estamos preenchendo o primeiro `?` da consulta.

Esse recurso evita que seja necessário montar a consulta SQL concatenando diretamente o texto digitado pelo usuário.

Além disso, o uso de parâmetros ajuda a prevenir ataques de SQL Injection.

**Executando a consulta**

```java
ResultSet rs = stmt.executeQuery();
```

O método `executeQuery()` executa uma consulta SQL que retorna resultados, como um `SELECT`.

O resultado é armazenado em um objeto `ResultSet`.

**Diferença importante:**

| Método | Utilização |
|---|---|
| `executeQuery()` | Consultas que retornam resultados, como SELECT. |
| `executeUpdate()` | Operações como INSERT, UPDATE e DELETE. |

## 4.6. Percorrendo o resultado com `rs.next()`

```java
if(rs.next()) {
```

O método `next()` movimenta o cursor do `ResultSet` para a próxima linha do resultado.

- Se existir uma linha disponível, retorna `true`.
- Se não existir, retorna `false`.

Como estamos verificando se há pelo menos um fornecedor encontrado, utilizamos `if`.

## Criando o objeto Fornecedor

```java
fornecedor = new Fornecedor();
```

Quando encontramos um registro, criamos um novo objeto da classe `Fornecedor`.

Depois, transferimos os dados retornados pelo banco para esse objeto:

```java
fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
fornecedor.setNome(rs.getString("Nome"));
fornecedor.setFone(rs.getString("Fone"));
fornecedor.setEmail(rs.getString("Email"));
fornecedor.setSite(rs.getString("Site"));
```

- `rs.getInt()`: obtém um valor inteiro.
- `rs.getString()`: obtém um valor textual.
- `setIdFornecedor()`, `setNome()` etc.: armazenam os valores nos atributos do objeto.

## Fechando as conexões

```java
rs.close();
stmt.close();
con.close();
```

Após utilizar os recursos do banco, precisamos fechá-los.

- `rs.close()`: fecha o conjunto de resultados.
- `stmt.close()`: fecha o comando SQL.
- `con.close()`: encerra a conexão com o banco de dados.

Isso evita manter recursos ocupados desnecessariamente.

**Retornando o fornecedor**

```java
return fornecedor;
```

O método retorna o objeto preenchido quando encontra um fornecedor.

Caso nenhum registro seja encontrado, a variável continuará com o valor `null`.

No bloco `catch`:

```java
catch (Exception e) {
    System.out.println(e);
    return null;
}
```

Se ocorrer uma exceção durante a consulta, o erro será apresentado no console e o método retornará `null`.

**Observação importante:** nesse exemplo, `null` pode representar tanto uma pesquisa sem resultados quanto uma falha na consulta. Em uma implementação mais robusta, é interessante tratar essas situações separadamente.

---

## Criando a funcionalidade Editar — CRUD UPDATE

Agora vamos implementar a operação **Update**, utilizada para modificar informações de registros que já existem no banco de dados.

No nosso sistema, o usuário primeiro buscará um fornecedor. Depois, poderá alterar seus dados e clicar no botão Editar para salvar as modificações.

## Adicionando o botão Editar

Na aba Design de `frmFornecedor.java`:

1. Procure um ícone de atualização, geralmente chamado de Update.
2. Utilize uma imagem de 64 × 64 pixels.
3. Coloque a imagem na pasta `img` do Eclipse.
4. Adicione um novo `JButton` na tela.
5. Configure as propriedades:

| Propriedade | Valor |
|---|---|
| Text | Vazio |
| Variable | `btnEditar` |
| Icon | Ícone de atualização |
| Cursor | `HAND_CURSOR` |
| ToolTipText | `Editar` |
| Convert field to local | Ativado |

Depois, clique com o botão direito no botão e acesse:

**Add → Action → actionPerformed**

## Criando a validação dos campos

Dentro do evento, adicione:

```java
if(textNome.getText().isBlank()) {

    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor");
    textNome.requestFocus();

} else if(textFone.getText().isBlank()) {

    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor");
    textFone.requestFocus();

} else if(textEmail.getText().isBlank()) {

    JOptionPane.showMessageDialog(null, "Preencha o email do fornecedor");
    textEmail.requestFocus();

} else if(textSite.getText().isBlank()) {

    JOptionPane.showMessageDialog(null, "Preencha o site do fornecedor");
    textSite.requestFocus();

} else {

    fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));
    fornecedor.setNome(textNome.getText());
    fornecedor.setFone(textFone.getText());
    fornecedor.setEmail(textEmail.getText());
    fornecedor.setSite(textSite.getText());

    // ENVIAR OS DADOS PARA O CONTROLLER
    controller.editarFornecedor(fornecedor);

    // MENSAGEM PARA O USUÁRIO
    JOptionPane.showMessageDialog(null, "Dados do fornecedor alterado");

    // LIMPAR CAMPOS
    limparCampos();

}
```

**Entendendo as validações**

Antes de editar, verificamos se os campos obrigatórios estão preenchidos.

As condições são executadas em sequência:

1. Verifica se o nome está vazio.
2. Verifica se o telefone está vazio.
3. Verifica se o e-mail está vazio.
4. Verifica se o site está vazio.

Se algum campo estiver vazio, o sistema apresenta uma mensagem e direciona o foco para o campo correspondente.

**Observação importante:** nessa implementação, e-mail e site também são tratados como obrigatórios, pois existe uma validação para impedir que esses campos fiquem vazios.

## Obtendo o ID do fornecedor

```java
fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));
```

Essa linha merece atenção.

O ID identifica exclusivamente o registro que será atualizado no banco de dados.

O campo `textID` é um `JTextField`, portanto seu conteúdo é uma `String`.

Porém, o atributo `idFornecedor` da classe `Fornecedor` é um número inteiro.

Por isso, utilizamos:

```java
Integer.parseInt(textID.getText())
```

Esse método converte o texto em um número do tipo `int`.

**Exemplo:**

```java
String id = "15";

int numero = Integer.parseInt(id);
```

Agora, a variável `numero` possui o valor inteiro `15`.

## Transferindo os dados para o objeto

```java
fornecedor.setNome(textNome.getText());
fornecedor.setFone(textFone.getText());
fornecedor.setEmail(textEmail.getText());
fornecedor.setSite(textSite.getText());
```

Essas linhas transferem os valores que estão na tela para o objeto `Fornecedor`.

Assim, o objeto passa a conter os dados atualizados que serão enviados ao Controller.

## Chamando o Controller

```java
controller.editarFornecedor(fornecedor);
```

Aqui, enviamos o objeto para o método `editarFornecedor()` da classe `FornecedorController`.

O Controller será responsável por executar o comando SQL que atualizará o registro no banco de dados.

---

## Implementando o método `editarFornecedor()` no Controller

Abra:

`src → controller → FornecedorController.java`

Adicione o método:

```java
public void editarFornecedor(Fornecedor fornecedor) {

    try {

        String sql = """
            update fornecedores
            set nome = ?, fone = ?, email = ?, site = ?
            where idFornecedor = ?
        """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        // OBTER OS DADOS DO FORNECEDOR (MODEL)
        stmt.setString(1, fornecedor.getNome());
        stmt.setString(2, fornecedor.getFone());
        stmt.setString(3, fornecedor.getEmail());
        stmt.setString(4, fornecedor.getSite());
        stmt.setInt(5, fornecedor.getIdFornecedor());

        // EXECUTA A ATUALIZAÇÃO NO BANCO
        stmt.executeUpdate();

        // ENCERRA AS CONEXÕES
        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);

    }
}
```

**Entendendo o comando UPDATE**

O comando SQL utilizado é:

```sql
UPDATE fornecedores
SET nome = ?, fone = ?, email = ?, site = ?
WHERE idFornecedor = ?
```

O `UPDATE` é utilizado para modificar registros existentes em uma tabela.

**UPDATE**

Indica qual tabela será atualizada.

```sql
UPDATE fornecedores
```

Estamos trabalhando com a tabela `fornecedores`.

**SET**

Define quais colunas receberão novos valores.

```sql
SET nome = ?, fone = ?, email = ?, site = ?
```

Estamos atualizando o nome, telefone, e-mail e site.

**WHERE**

Define qual registro será alterado.

```sql
WHERE idFornecedor = ?
```

Essa condição identifica o fornecedor pelo seu ID.

**Por que o WHERE é tão importante?**

Imagine que a tabela tenha estes registros:

| ID | Nome | Telefone |
|---:|---|---|
| 1 | Mercado Central | 1111-1111 |
| 2 | Padaria do Bairro | 2222-2222 |
| 3 | Loja de Informática | 3333-3333 |

Se executarmos um `UPDATE` sem a condição `WHERE`, o banco poderá atualizar todos os registros da tabela.

Por isso, utilizamos o ID para indicar exatamente qual fornecedor deve ser modificado.

**Regra importante:** em operações de atualização e exclusão, sempre confira a condição `WHERE` para evitar alterar ou remover registros indevidamente.

**Preenchendo os parâmetros do SQL**

```java
stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());
stmt.setInt(5, fornecedor.getIdFornecedor());
```

Cada comando `set` preenche um dos pontos de interrogação da consulta.

| Parâmetro | Método | Informação |
|---:|---|---|
| 1 | `setString()` | Nome |
| 2 | `setString()` | Telefone |
| 3 | `setString()` | E-mail |
| 4 | `setString()` | Site |
| 5 | `setInt()` | ID do fornecedor |

Observe que o último parâmetro é o ID, utilizado na condição `WHERE`.

**Executando a atualização**

```java
stmt.executeUpdate();
```

O método `executeUpdate()` executa o comando SQL de atualização.

Diferentemente do `executeQuery()`, ele não retorna um `ResultSet`.

Ele retorna um número inteiro que representa a quantidade de linhas afetadas pela operação.

Por exemplo:

- `1`: um registro foi atualizado.
- `0`: nenhum registro foi alterado.

**Fechando os recursos**

```java
stmt.close();
con.close();
```

Depois da atualização, fechamos o `PreparedStatement` e a conexão com o banco de dados.

**Aprofundamento — Boa prática:** em projetos maiores, é recomendado utilizar `try-with-resources` para fechar automaticamente conexões e comandos SQL, mesmo quando ocorre uma exceção.

---

### Código completo da classe FornecedorController

Após implementar os métodos Adicionar, Buscar e Editar, a classe `FornecedorController` ficará assim:

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

// SERÁ A CLASSE UTILIZADA PARA FAZER O CRUD
public class FornecedorController {

    // OBJETO DATABASE - ACESSO AO BANCO DE DADOS
    Database database = new Database();

    // MÉTODOS CRUD

    // ======================
    // ADICIONAR FORNECEDORES
    // CRUD CREATE
    // ======================
    public void Adicionar(Fornecedor fornecedor) {

        try {

            String sql = """
                insert into fornecedores (nome, fone, email, site)
                values (?,?,?,?)
            """;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // 1, 2, 3, 4 = (?, ?, ?, ?)
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            // FECHAR A CONEXÃO COM O BANCO
            stmt.close();
            con.close();

        } catch (Exception e) {

            System.out.println(2);

        }
    }

    // ===============================
    // BUSCAR FORNECEDORES
    // CRUD READ
    // ===============================
    public Fornecedor buscar(String nome) {

        try {

            String sql = """
                select idFornecedor, nome, fone, email, site
                from fornecedores
                where nome like ?
            """;

            Fornecedor fornecedor = null;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            // SE EXISTIR UM FORNECEDOR COM O NOME PESQUISADO
            if(rs.next()) {

                fornecedor = new Fornecedor();

                fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
                fornecedor.setNome(rs.getString("Nome"));
                fornecedor.setFone(rs.getString("Fone"));
                fornecedor.setEmail(rs.getString("Email"));
                fornecedor.setSite(rs.getString("Site"));

            }

            // FECHAR AS CONEXÕES
            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {

            System.out.println(e);
            return null;

        }
    }

    // ====================================
    // CRUD UPDATE - EDITAR FORNECEDORES
    // ====================================
    public void editarFornecedor(Fornecedor fornecedor) {

        try {

            String sql = """
                update fornecedores
                set nome = ?, fone = ?, email = ?, site = ?
                where idFornecedor = ?
            """;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // OBTER OS DADOS DO FORNECEDOR (MODEL)
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());
            stmt.setInt(5, fornecedor.getIdFornecedor());

            // EXECUTA A ATUALIZAÇÃO NO BANCO
            stmt.executeUpdate();

            // ENCERRA AS CONEXÕES
            stmt.close();
            con.close();

        } catch (Exception e) {

            System.out.println(e);

        }
    }

}
```

---

**Entendendo o funcionamento completo do sistema**

Agora temos três operações funcionando na estrutura do projeto:

```text
                 USUÁRIO
                    |
                    v
             frmFornecedor
                    |
          +---------+---------+
          |         |         |
          v         v         v
       ADICIONAR  BUSCAR    EDITAR
          |         |         |
          +---------+---------+
                    |
                    v
          FornecedorController
                    |
                    v
                Database
                    |
                    v
               MySQL
                    |
                    v
              fornecedores
```

Cada classe possui uma responsabilidade:

| Classe | Responsabilidade |
|---|---|
| `frmFornecedor` | Apresentar a tela e receber as ações do usuário. |
| `Fornecedor` | Representar os dados de um fornecedor. |
| `FornecedorController` | Executar as operações de cadastro, consulta e edição. |
| `Database` | Estabelecer a conexão com o MySQL. |
| `Validador` | Controlar a entrada de dados nos campos de texto. |

Essa organização ajuda a separar a interface, os dados e as operações do banco de dados.

# 9. Testando as funcionalidades

Depois de terminar as alterações, execute a classe `frmFornecedor` ou abra o sistema pela classe `Main`.

## Teste 1 — Adicionar fornecedor

1. Abra a tela Fornecedores.
2. Preencha os campos Nome e Telefone.
3. Clique em Adicionar.
4. Verifique se a mensagem de confirmação aparece.
5. Confira se os campos foram limpos.

No MySQL Workbench, execute:

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

Verifique se o fornecedor foi cadastrado.

**Teste 2 — Limpar campos**

1. Digite informações nos campos.
2. Clique no botão Limpar.
3. Verifique se todos os campos foram apagados.
4. Confira se o botão Adicionar voltou a ficar habilitado.

**Teste 3 — Buscar fornecedor**

1. Digite o nome de um fornecedor já cadastrado.
2. Clique em Buscar.
3. Verifique se os dados aparecem automaticamente nos campos.
4. Teste também pressionar Enter para realizar a busca.

Depois, pesquise um nome inexistente e verifique se aparece a mensagem:

`Fornecedor não cadastrado`

**Teste 4 — Editar fornecedor**

1. Pesquise um fornecedor existente.
2. Altere o nome, telefone, e-mail ou site.
3. Clique em Editar.
4. Verifique se aparece a mensagem de confirmação.
5. Confira se os campos foram limpos.

No Workbench, execute:

```sql
SELECT * FROM fornecedores;
```

Verifique se os dados foram atualizados e se o ID do registro permaneceu o mesmo.

---

# Guia Rápido de Memorização

| Código | Para que serve |
|---|---|
| `setText(null)` | Limpa o conteúdo de um campo. |
| `setEnabled(true)` | Habilita um componente. |
| `setEnabled(false)` | Desabilita um componente. |
| `requestFocus()` | Coloca o foco em um componente. |
| `isBlank()` | Verifica se o texto está vazio ou contém somente espaços. |
| `String.valueOf()` | Converte um valor para String. |
| `Integer.parseInt()` | Converte uma String para inteiro. |
| `LIKE` | Realiza pesquisas por padrões de texto no SQL. |
| `%` | Representa qualquer sequência de caracteres no LIKE. |
| `PreparedStatement` | Prepara comandos SQL com parâmetros. |
| `executeQuery()` | Executa consultas que retornam resultados. |
| `executeUpdate()` | Executa INSERT, UPDATE e DELETE. |
| `ResultSet` | Armazena os resultados de uma consulta. |
| `rs.next()` | Avança para a próxima linha do resultado. |
| `UPDATE` | Atualiza registros existentes. |
| `WHERE` | Define quais registros serão afetados. |

---

**Resumo Relâmpago**

1. O CRUD possui quatro operações: Create, Read, Update e Delete.
2. O botão Limpar utiliza `setText(null)` para apagar os campos.
3. O método `limparCampos()` centraliza a limpeza da tela.
4. O botão Buscar implementa a operação Read do CRUD.
5. O método `buscar()` utiliza SELECT e LIKE para consultar fornecedores.
6. O `PreparedStatement` permite trabalhar com parâmetros na consulta SQL.
7. O `ResultSet` armazena os resultados retornados pelo banco de dados.
8. O botão Editar implementa a operação Update do CRUD.
9. O comando SQL UPDATE modifica os dados de um registro identificado pelo WHERE.
10. O ID do fornecedor identifica qual registro deve ser atualizado no banco de dados.

---

# BL-PDV: Acesso a sites, geração de relatórios em PDF e início da tela de produtos

Nesta aula, continuamos o desenvolvimento do sistema **BL-PDV**, utilizando Java, Swing, Eclipse WindowBuilder, MySQL e bibliotecas externas.

O objetivo foi adicionar novas funcionalidades à tela de fornecedores, gerar relatórios em PDF e começar a construção da tela de produtos.

---

## Botão Acessar — Abrindo sites pelo Java

Na tela `frmFornecedor`, vamos adicionar um botão que permite abrir o site cadastrado para determinado fornecedor diretamente no navegador padrão do computador.

**Criando o botão**

No Eclipse:

1. Abra `frmFornecedor.java`.
2. Acesse a aba **Design**.
3. Arraste um novo `JButton` para a tela.
4. Configure as propriedades:

| Propriedade | Valor |
|---|---|
| Variable | `btnAcessar` |
| Text | `Acessar` |
| ToolTipText | `Acessar` |
| Cursor | `HAND_CURSOR` |

Depois, dê dois cliques no botão para criar o evento `actionPerformed`.

**Código do evento**

Dentro do evento do botão, adicione:

```java
String site = textSite.getText();
link(site);
```

**Entendendo o código:**

- `textSite.getText()` captura o endereço digitado no campo de site.
- `String site` armazena esse endereço em uma variável.
- `link(site)` chama um método responsável por abrir o endereço no navegador.

O método `link()` recebe o endereço como parâmetro.

## Criando o método `link()`

Adicione o método abaixo dentro da classe `frmFornecedor`, mas fora do construtor:

```java
private void link(String url) {
    Desktop desktop = Desktop.getDesktop();

    try {
        URI uri = new URI(url);

        desktop.browse(uri);

    } catch (Exception e) {
        JOptionPane.showMessageDialog(
            null,
            "Digite um formato válido de site\nExemplo: https://www.bruss.com.br"
        );

        textSite.requestFocus();
    }
}
```

**Entendendo cada parte**

**1. Criando o objeto Desktop**

```java
Desktop desktop = Desktop.getDesktop();
```

A classe `Desktop`, do pacote `java.awt`, permite que o Java interaja com recursos do sistema operacional.

Por meio dela, podemos abrir páginas na internet, arquivos e outros recursos utilizando os programas padrão do computador.

**2. Criando um objeto URI**

```java
URI uri = new URI(url);
```

`URI` significa *Uniform Resource Identifier* (Identificador Uniforme de Recursos).

É uma classe utilizada para representar identificadores de recursos, como endereços de páginas.

O construtor recebe o conteúdo da variável `url`.

**3. Abrindo o endereço**

```java
desktop.browse(uri);
```

O método `browse()` solicita ao sistema operacional que abra o endereço no navegador padrão.

**4. Tratamento de erros**

```java
catch (Exception e) {
```

Caso aconteça algum problema, o programa executa o bloco `catch`.

Por exemplo:
- Endereço com formato inválido.
- Navegador indisponível.
- Ambiente sem suporte à operação de navegação.

```java
JOptionPane.showMessageDialog(null, "Digite um formato válido de site...");
```

Exibe uma mensagem orientando o usuário a informar um endereço válido.

```java
textSite.requestFocus();
```

Devolve o foco ao campo de site, permitindo que o usuário corrija o endereço.

**Imports necessários**

No início de `frmFornecedor.java`, precisamos importar:

```java
import java.awt.Desktop;
import java.net.URI;
```

**Observação importante**

Para abrir um endereço corretamente, normalmente devemos informar o protocolo, como `https://`.

Exemplo:

```text
https://www.bruss.com.br
```

O método apresentado trata exceções, mas não verifica se o campo está vazio antes de tentar abrir o endereço. Essa validação pode ser adicionada posteriormente.

---

## Biblioteca OpenPDF — Gerando arquivos PDF

Agora vamos adicionar ao projeto uma biblioteca externa chamada **OpenPDF**, utilizada para criar documentos PDF por meio do Java.

**Baixando a biblioteca**

Acesse o endereço indicado na aula:

https://central.sonatype.com/artifact/com.github.librepdf/openpdf/2.2.5/overview

Baixe o arquivo:

```text
openpdf-2.2.5.jar
```

O arquivo `.jar` contém classes Java compiladas que podem ser utilizadas em outros projetos.

## Adicionando ao Eclipse

1. Abra o projeto `blpvd`.
2. Localize a pasta `lib`.
3. Arraste o arquivo `openpdf-2.2.5.jar` para dentro dela.
4. Clique com o botão direito no arquivo.
5. Acesse **Build Path**.
6. Clique em **Add to Build Path**.

Depois disso, o Eclipse poderá reconhecer as classes da biblioteca no projeto.

**O que é OpenPDF?**

A OpenPDF é uma biblioteca Java utilizada para criar e manipular documentos PDF.

Com ela, podemos:
- Criar documentos PDF.
- Adicionar textos e parágrafos.
- Configurar fontes e alinhamentos.
- Criar tabelas.
- Organizar informações em páginas.

No nosso sistema, ela será utilizada para gerar um relatório com os fornecedores cadastrados no banco de dados.

---

## Botão Relatório — Gerando o PDF de fornecedores

Vamos adicionar um botão na tela `frmFornecedor` para gerar um relatório contendo os fornecedores cadastrados.

**Criando o botão**

Na aba **Design** de `frmFornecedor`:

1. Arraste um novo `JButton`.
2. Configure:

| Propriedade | Valor |
|---|---|
| Variable | `btnRelatorio` |
| Text | Vazio |
| ToolTipText | `Gerar relatório` |

Procure um ícone de PDF com tamanho de 64 × 64 pixels e coloque-o na pasta `/img` do projeto.

Configure o ícone do botão para utilizar:

```text
/img/pdf.jpg
```

## Evento do botão

Dê dois cliques no botão e adicione:

```java
controller.gerarRelatorioFornecedores();
```

Esse comando chama o método `gerarRelatorioFornecedores()` da classe `FornecedorController`.

Assim, a tela fica responsável por receber o clique do usuário, enquanto o Controller executa a lógica de geração do relatório.

---

## Método gerarRelatorioFornecedores()

Agora vamos trabalhar na classe:

```text
controller/FornecedorController.java
```

Dentro dela, adicionaremos o método responsável por consultar os fornecedores no banco de dados, montar o documento PDF e abrir o arquivo gerado.

### Código completo do método

```java
public void gerarRelatorioFornecedores() {
    try {
        String sql = """
            select nome, fone, email, site
            from fornecedores
            order by nome
            """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        ResultSet rs = stmt.executeQuery();

        Document documento = new Document(PageSize.A4);

        String caminho = "fornecedor.pdf";

        PdfWriter.getInstance(documento, new FileOutputStream(caminho));

        documento.open();

        Font fonteTitulo = new Font(Font.getFamilyIndex("Helvetica"), 16, Font.BOLD);

        Paragraph titulo = new Paragraph("RELATÓRIO DE FORNECEDORES", fonteTitulo);

        titulo.setAlignment(Element.ALIGN_CENTER);
        documento.add(titulo);

        DateTimeFormatter formatoDataHora = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");

        String dataHora = LocalDateTime.now().format(formatoDataHora);

        Paragraph data = new Paragraph("Data de emissão: " + dataHora);
        data.setAlignment(Element.ALIGN_CENTER);

        documento.add(data);

        documento.add(new Paragraph(" "));

        // TABELA
        PdfPTable tabela = new PdfPTable(4);

        tabela.setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f});
        tabela.setWidthPercentage(100);

        // CABEÇALHO DA TABELA
        tabela.addCell("Nome");
        tabela.addCell("Fone");
        tabela.addCell("Email");
        tabela.addCell("Site");

        // DADOS DOS FORNECEDORES
        int quantidade = 0;

        while (rs.next()) {
            tabela.addCell(rs.getString("Nome"));
            tabela.addCell(rs.getString("Fone"));
            tabela.addCell(rs.getString("Email"));
            tabela.addCell(rs.getString("Site"));

            quantidade++;
        }

        documento.add(tabela);

        documento.add(new Paragraph(" "));

        Font fonteTotal = new Font(Font.getFamilyIndex("Helvetica"), 10, Font.BOLD);

        Paragraph total = new Paragraph("Total de fornecedores: " + quantidade, fonteTotal);
        total.setAlignment(Element.ALIGN_RIGHT);

        documento.add(total);

        documento.close();

        rs.close();
        stmt.close();
        con.close();

        // ABRIR O PDF AUTOMATICAMENTE
        File arquivo = new File(caminho);
        Desktop.getDesktop().open(arquivo);

    } catch (Exception e) {
        System.out.println(e);
    }
}
```

**Entendendo a consulta SQL**

```java
String sql = """
    select nome, fone, email, site
    from fornecedores
    order by nome
    """;
```

Essa consulta busca os dados dos fornecedores cadastrados.

- `SELECT`: seleciona as informações que queremos consultar.
- `nome, fone, email, site`: colunas que serão utilizadas no relatório.
- `FROM fornecedores`: indica a tabela de origem.
- `ORDER BY nome`: organiza os resultados em ordem alfabética pelo nome.

Não estamos utilizando `WHERE`, portanto a consulta retorna todos os fornecedores cadastrados.

**Executando a consulta**

```java
Connection con = database.conectar();
PreparedStatement stmt = con.prepareStatement(sql);

ResultSet rs = stmt.executeQuery();
```

Essas três linhas são responsáveis pela comunicação com o banco de dados.

- `Connection`: representa a conexão com o banco.
- `PreparedStatement`: prepara a instrução SQL.
- `ResultSet`: recebe os resultados retornados pela consulta.

O método `executeQuery()` é utilizado para executar consultas SQL que retornam resultados, como `SELECT`.

## Criando o documento PDF

```java
Document documento = new Document(PageSize.A4);
```

Cria um novo documento PDF com tamanho de página A4.

O objeto `Document` representa o documento que receberá os conteúdos do relatório.

```java
String caminho = "fornecedor.pdf";
```

Define o nome do arquivo que será gerado.

```java
PdfWriter.getInstance(documento, new FileOutputStream(caminho));
```

Cria o mecanismo responsável por escrever o documento PDF no arquivo indicado.

- `PdfWriter`: classe da OpenPDF que escreve o conteúdo no formato PDF.
- `FileOutputStream`: permite gravar os dados em um arquivo.
- `caminho`: indica o nome e o local do arquivo.

Como foi informado somente o nome do arquivo, ele será criado no diretório de trabalho utilizado pelo programa.

```java
documento.open();
```

Abre o documento para receber os elementos.

É importante chamar esse método antes de adicionar textos e tabelas.

**Criando o título**

```java
Font fonteTitulo = new Font(Font.getFamilyIndex("Helvetica"), 16, Font.BOLD);
```

Cria uma configuração de fonte para o título.

- `Helvetica`: família da fonte.
- `16`: tamanho da fonte.
- `Font.BOLD`: estilo em negrito.

```java
Paragraph titulo = new Paragraph("RELATÓRIO DE FORNECEDORES", fonteTitulo);
```

Cria um parágrafo contendo o título do relatório.

```java
titulo.setAlignment(Element.ALIGN_CENTER);
```

Centraliza o título horizontalmente.

```java
documento.add(titulo);
```

Adiciona o título ao documento PDF.

**Importante:** criar um elemento não significa que ele já está no documento. É necessário utilizar `documento.add()` para adicioná-lo.

## Adicionando data e horário

```java
DateTimeFormatter formatoDataHora = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
```

Define o formato da data e do horário.

| Símbolo | Significado |
|---|---|
| `dd` | Dia |
| `MM` | Mês |
| `yyyy` | Ano com quatro dígitos |
| `HH` | Hora no formato de 24 horas |
| `mm` | Minutos |

Exemplo:

```text
12/11/2026 14:32
```

```java
String dataHora = LocalDateTime.now().format(formatoDataHora);
```

- `LocalDateTime.now()` obtém a data e o horário atuais do computador.
- `.format(formatoDataHora)` transforma essa informação no formato definido.

```java
Paragraph data = new Paragraph("Data de emissão: " + dataHora);
```

Cria um parágrafo com a data e o horário de emissão.

```java
data.setAlignment(Element.ALIGN_CENTER);
documento.add(data);
```

Centraliza e adiciona o parágrafo ao PDF.

## Criando a tabela

```java
PdfPTable tabela = new PdfPTable(4);
```

Cria uma tabela com quatro colunas.

Cada coluna representará uma informação do fornecedor:

1. Nome.
2. Fone.
3. Email.
4. Site.

```java
tabela.setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f});
```

Define a proporção de largura entre as colunas.

Os valores representam larguras relativas, e não medidas fixas em centímetros.

Neste exemplo:

- Nome: proporção 3.
- Fone: proporção 2.
- Email: proporção 3.
- Site: proporção 4.

```java
tabela.setWidthPercentage(100);
```

Define que a tabela ocupará 100% da largura disponível na área do documento.

## Criando o cabeçalho

```java
tabela.addCell("Nome");
tabela.addCell("Fone");
tabela.addCell("Email");
tabela.addCell("Site");
```

Cada chamada de `addCell()` adiciona uma célula à tabela.

As primeiras quatro células formam o cabeçalho do relatório.

**Preenchendo a tabela com os fornecedores**

```java
int quantidade = 0;

while (rs.next()) {
    tabela.addCell(rs.getString("Nome"));
    tabela.addCell(rs.getString("Fone"));
    tabela.addCell(rs.getString("Email"));
    tabela.addCell(rs.getString("Site"));

    quantidade++;
}
```

Esse trecho percorre os registros retornados pelo banco de dados.

**Entendendo o `while`:**

```java
while (rs.next()) {
```

O método `rs.next()` avança o cursor do `ResultSet` para o próximo registro.

Enquanto houver registros disponíveis, o bloco será executado.

**Obtendo os dados:**

```java
rs.getString("Nome");
rs.getString("Fone");
rs.getString("Email");
rs.getString("Site");
```

Cada comando recupera o valor de uma coluna do registro atual.

**Adicionando as informações:**

```java
tabela.addCell(rs.getString("Nome"));
```

Adiciona o nome do fornecedor à tabela. O mesmo acontece com telefone, email e site.

**Contando os fornecedores:**

```java
quantidade++;
```

Incrementa a variável `quantidade` em uma unidade a cada fornecedor processado.

Assim, ao terminar o `while`, teremos o total de registros encontrados.

## 4.10. Adicionando a tabela ao PDF

```java
documento.add(tabela);
```

Adiciona a tabela completa ao documento.

Até esse momento, ela já contém o cabeçalho e os dados recuperados do banco.

## 4.11. Exibindo o total de fornecedores

```java
Font fonteTotal = new Font(Font.getFamilyIndex("Helvetica"), 10, Font.BOLD);
```

Cria uma fonte em negrito, tamanho 10.

```java
Paragraph total = new Paragraph("Total de fornecedores: " + quantidade, fonteTotal);
```

Cria um parágrafo que apresenta a quantidade de fornecedores.

```java
total.setAlignment(Element.ALIGN_RIGHT);
```

Alinha o texto à direita.

```java
documento.add(total);
```

Adiciona o total ao relatório.

## Finalizando o documento e abrindo o PDF

```java
documento.close();
```

Finaliza o documento PDF e grava o conteúdo pendente.

Depois, fechamos os recursos da consulta:

```java
rs.close();
stmt.close();
con.close();
```

- `rs.close()`: fecha o conjunto de resultados.
- `stmt.close()`: fecha a instrução SQL.
- `con.close()`: encerra a conexão com o banco de dados.

Por último:

```java
File arquivo = new File(caminho);
Desktop.getDesktop().open(arquivo);
```

- `File`: representa o arquivo no sistema operacional.
- `new File(caminho)`: cria uma referência ao PDF gerado.
- `Desktop.getDesktop().open(arquivo)`: solicita ao sistema operacional que abra o arquivo no programa padrão para PDFs.

**Imports necessários no FornecedorController**

Adicione os imports utilizados pelo método:

```java
import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;
```

**Observações importantes sobre o relatório**

- O nome do arquivo será `fornecedor.pdf`.
- O arquivo é criado no diretório de trabalho do programa, não necessariamente dentro da pasta `src`.
- Se o arquivo já existir, a gravação poderá substituir o conteúdo anterior.
- O método apresentado não verifica se a conexão com o banco foi estabelecida antes de utilizá-la.
- Os recursos da consulta deveriam ser fechados mesmo quando ocorre uma exceção. Uma evolução importante é utilizar `try-with-resources`.
- O código captura exceções, mas apenas as imprime no console. Uma melhoria futura seria exibir uma mensagem ao usuário quando o relatório não puder ser gerado.

---

## Atualizando o Main.java — Botão Produtos

Agora vamos melhorar o menu lateral da tela principal e adicionar uma nova opção chamada **Produtos**.

**Alterando o botão Fornecedores**

No `Main.java`, acesse a aba **Design**.

Selecione o botão Fornecedores e altere:

| Propriedade | Valor |
|---|---|
| Icon Text Gap | `12` |
| Cursor | `HAND_CURSOR` |

O `iconTextGap` define o espaço entre o ícone e o texto do botão.

## Criando o botão Produtos

Adicione um novo `JButton` ao painel lateral.

Configure:

| Propriedade | Valor |
|---|---|
| Variable | `btnProdutos` |
| Text | `Produtos` |
| ToolTipText | `Produtos` |
| Cursor | `HAND_CURSOR` |
| Icon Text Gap | `12` |

Procure um ícone de produto com tamanho de 32 × 32 pixels e coloque-o na pasta `/img` do projeto.

Configure o ícone para:

```text
/img/produtos.jpg
```

## Evento do botão Produtos

Dê dois cliques no botão e adicione:

```java
frmProduto produto = new frmProduto();
produto.setVisible(true);
```

**Entendendo o código:**

```java
frmProduto produto = new frmProduto();
```

Cria um novo objeto da classe `frmProduto`.

```java
produto.setVisible(true);
```

Torna a janela visível na tela.

Dessa forma, quando o usuário clicar em Produtos, o sistema abrirá a janela de cadastro de produtos.

---

**Criando a janela frmProduto**

Agora vamos criar uma nova janela para trabalhar com o cadastro de produtos.

**Criando um JDialog**

No Eclipse:

1. Acesse o menu **View**.
2. Entre em **Other**.
3. Procure **WindowBuilder**.
4. Acesse **Swing Designer**.
5. Selecione a opção para criar um novo `JDialog`.
6. Defina o nome da classe como `frmProduto`.
7. Coloque a classe dentro do pacote `view`.

O arquivo ficará assim:

```text
src
└── view
    ├── Main.java
    ├── Sobre.java
    ├── frmFornecedor.java
    └── frmProduto.java
```

**Configurando a janela**

Abra `frmProduto.java` na aba **Design**.

Remova os componentes desnecessários, mantendo a estrutura básica da janela.

Configure as propriedades do componente principal:

| Propriedade | Valor |
|---|---|
| Size | `640 × 480` |
| Title | `Produtos` |
| Modal | `true` |
| Resizable | `false` |
| Icon | Ícone de produtos |

No `getContentPane`, configure:

```text
Layout: Absolute
```

O layout absoluto permite posicionar os componentes manualmente por meio de coordenadas e dimensões.

**Atenção:** esse layout facilita a montagem visual da tela durante a aula, mas pode apresentar problemas de adaptação quando a janela é executada em diferentes resoluções ou quando os componentes mudam de tamanho.

---

**Montando os campos da tela de produtos**

Agora vamos adicionar os componentes que formarão o formulário de cadastro.

A tela terá informações como identificação, descrição, categoria, fornecedor, custo, preço de venda, quantidade e estoque mínimo.

**Campo ID do produto**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblidProduto` |
| Text | `ID` |

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textIDProduto` |
| Text | Vazio |
| ToolTipText | `Id Produto` |
| Enabled | `false` |

O campo de ID ficará desabilitado porque a identificação do produto normalmente será gerada automaticamente pelo banco de dados.

**Campo Descrição**

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textDescricao` |

Esse campo será utilizado para informar o nome ou a descrição do produto.

Exemplo:

```text
Teclado USB
```

**Campo Categoria**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblCategoria` |
| Text | `Categoria` |

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textCategoria` |

Esse campo será utilizado para informar a categoria do produto.

Exemplos:

- Informática.
- Periféricos.
- Acessórios.
- Eletrônicos.

**Campo Fornecedor**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblFornecedor` |
| Text | `Fornecedor` |

Adicione um `JComboBox`:

| Propriedade | Valor |
|---|---|
| Variable | `cboFornecedor` |

O `JComboBox` apresenta uma lista suspensa de opções.

Nesse caso, ele será utilizado para selecionar o fornecedor relacionado ao produto.

**Aprofundamento:** futuramente, poderemos preencher esse componente automaticamente com os fornecedores cadastrados na tabela `fornecedores` do banco de dados.

Isso evita que o usuário precise digitar novamente os dados de um fornecedor já existente.

**Campo Custo**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblCusto` |
| Text | `Custo` |

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textPrecoCusto` |

Esse campo armazenará o valor pelo qual o estabelecimento compra o produto.

Exemplo:

```text
50,00
```

**Campo Venda**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblVenda` |
| Text | `Venda` |

Adicione um `JTextField`.

**Correção de nomenclatura:** nas instruções da aula aparece `lblPrecoCusto` como variável do campo de venda. Como esse componente é um `JTextField` destinado ao preço de venda, o nome coerente é:

```text
textPrecoVenda
```

Assim, evitamos confundir o preço de custo com o preço de venda.

**Campo ID Fornecedor**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblIDFornecedore` |
| Text | `ID Fornecedor` |

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textIDFornecedor` |
| Enabled | `false` |

Esse campo representa o identificador do fornecedor associado ao produto.

**Observação:** o nome `textIDForecedor` aparece com erro de digitação nas instruções. A grafia recomendada é `textIDFornecedor`.

O campo ficará desabilitado para impedir alterações manuais no identificador.

**Campo Quantidade**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblQuantidade` |
| Text | `Quantidade` |

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textQuantidade` |

Esse campo será utilizado para registrar a quantidade de unidades disponíveis do produto.

Exemplo:

```text
25
```

**Campo Estoque mínimo**

Adicione um `JLabel`:

| Propriedade | Valor |
|---|---|
| Variable | `lblEstoqueMinino` |
| Text | `Estoque mínimo` |

Adicione um `JTextField`:

| Propriedade | Valor |
|---|---|
| Variable | `textEstoqueMinino` |

Esse campo representa a quantidade mínima de unidades que o estabelecimento deseja manter em estoque.

Exemplo:

```text
5
```

Se a quantidade disponível ficar abaixo desse valor, o sistema poderá futuramente emitir um alerta de estoque baixo.

**Correção de nomenclatura:** o termo correto é `mínimo`, e não `minino`. Para manter consistência no código, os nomes recomendados são `lblEstoqueMinimo` e `textEstoqueMinimo`.

---

**Organização dos componentes da tela frmProduto**

Até aqui, a estrutura dos componentes planejados é:

| Componente | Variável | Finalidade |
|---|---|---|
| JLabel | `lblidProduto` | Identificação do produto |
| JTextField | `textIDProduto` | ID automático |
| JTextField | `textDescricao` | Descrição do produto |
| JLabel | `lblCategoria` | Identificação da categoria |
| JTextField | `textCategoria` | Categoria do produto |
| JLabel | `lblFornecedor` | Identificação do fornecedor |
| JComboBox | `cboFornecedor` | Seleção do fornecedor |
| JLabel | `lblCusto` | Identificação do custo |
| JTextField | `textPrecoCusto` | Preço de custo |
| JLabel | `lblVenda` | Identificação do preço de venda |
| JTextField | `textPrecoVenda` | Preço de venda |
| JLabel | `lblIDFornecedore` | Identificação do ID do fornecedor |
| JTextField | `textIDFornecedor` | ID do fornecedor |
| JLabel | `lblQuantidade` | Identificação da quantidade |
| JTextField | `textQuantidade` | Quantidade disponível |
| JLabel | `lblEstoqueMinimo` | Identificação do estoque mínimo |
| JTextField | `textEstoqueMinimo` | Limite mínimo de estoque |

**Atenção:** a aula termina durante a montagem dos componentes da tela `frmProduto`. Ainda não foram apresentados o código completo dessa janela, a classe `Produto`, a tabela de produtos no MySQL ou as operações CRUD para produtos. Essas partes não devem ser consideradas implementadas ainda.

---

## Conceitos importantes aprendidos nesta aula

**Desktop**

Classe do Java utilizada para interagir com recursos do sistema operacional, como abrir páginas no navegador e arquivos.

**URI**

Identificador utilizado para representar recursos. No exemplo, é utilizado para representar o endereço do site do fornecedor.

**OpenPDF**

Biblioteca externa Java utilizada para criar documentos PDF.

**Document**

Representa o documento PDF que receberá os conteúdos.

**Paragraph**

Representa um parágrafo de texto dentro do PDF.

**PdfPTable**

Classe utilizada para construir tabelas dentro do documento PDF.

**ResultSet**

Objeto que armazena os resultados de uma consulta SQL e permite percorrer os registros retornados.

**JComboBox**

Componente Swing que apresenta uma lista suspensa de opções para o usuário selecionar.

**JDialog**

Janela secundária do Swing. Pode ser modal, impedindo a interação com outras janelas do aplicativo enquanto estiver aberta.

**CRUD**

Conjunto das quatro operações fundamentais de manipulação de dados:

| Operação | Significado | Exemplo no BL-PDV |
|---|---|---|
| Create | Criar | Adicionar fornecedor |
| Read | Ler | Buscar fornecedor |
| Update | Atualizar | Editar fornecedor |
| Delete | Excluir | Excluir fornecedor |

---

**Observações técnicas para o desenvolvimento**

1. **Acesso a sites:** o método `Desktop.browse()` depende do suporte do sistema operacional e da disponibilidade de um navegador.
2. **Geração de PDF:** a biblioteca OpenPDF precisa estar corretamente adicionada ao Build Path para que os imports sejam reconhecidos.
3. **Organização do projeto:** a geração do relatório foi colocada no Controller, separando a interface gráfica da lógica de acesso aos dados e criação do documento.
4. **Arquivos PDF:** o caminho `fornecedor.pdf` é relativo ao diretório de trabalho do programa.
5. **Banco de dados:** a consulta do relatório utiliza todos os fornecedores cadastrados, organizados pelo nome.
6. **JComboBox:** o componente `cboFornecedor` poderá ser preenchido com dados vindos do banco de dados.
7. **Estoque mínimo:** esse campo permitirá implementar futuramente uma lógica de alerta quando a quantidade de produtos estiver baixa.
8. **Preço de custo e preço de venda:** são informações diferentes e devem possuir campos separados.

---

**Resumo Relâmpago**
1. O botão Acessar utiliza `Desktop` e `URI` para abrir sites no navegador padrão.
2. O método `link()` recebe o endereço e tenta abri-lo, tratando possíveis exceções.
3. A biblioteca OpenPDF permite criar documentos PDF utilizando Java.
4. O `Document` representa o PDF, enquanto `Paragraph` adiciona textos.
5. O `PdfPTable` cria tabelas com colunas e células.
6. O `ResultSet` percorre os fornecedores retornados pela consulta SQL.
7. O método `gerarRelatorioFornecedores()` cria um relatório com dados, data e quantidade de fornecedores.
8. O botão Produtos abre a janela `frmProduto` por meio de um novo objeto.
9. A tela `frmProduto` começa a ser construída com campos de descrição, categoria, fornecedor e preços.
10. Os campos de quantidade e estoque mínimo serão utilizados no controle de estoque do BL-PDV.

---

# Cadastro de Produtos — Interface, Model e Integração com Fornecedores

Nesta aula, vamos iniciar a estrutura do cadastro de produtos do sistema **BL-PDV**.

O objetivo é criar a tela de produtos, preparar a classe responsável por armazenar seus dados e estabelecer a comunicação com o cadastro de fornecedores.

Também vamos aprender a preencher um `JComboBox` com os fornecedores cadastrados no banco de dados, permitindo selecionar um fornecedor e recuperar seu ID automaticamente.

---

## Criando a tela de produtos (`frmProduto`)

Primeiro, vamos criar a interface gráfica que será utilizada para cadastrar produtos.

No Eclipse, dentro do package `view`, crie uma nova classe chamada:

```java
frmProduto
```

Essa classe será responsável pela tela de cadastro de produtos e utilizará `JDialog`, assim como a tela de fornecedores.

## Adicionando o botão de cadastrar produto

Na pasta `img` do projeto, coloque um ícone de adicionar produto com tamanho de **64 × 64 pixels**.

No WindowBuilder:

1. Abra o arquivo `frmProduto` na opção Design.
2. Adicione um componente `JButton`.
3. Configure as propriedades:

| Propriedade | Valor |
|---|---|
| Variable | `btnAdicionarProduto` |
| Text | Vazio |
| Icon | Ícone de adicionar produto |
| ToolTipText | `Adicionar Produto` |
| Cursor | `HAND_CURSOR` |
| Convert field to local | Ativado |

Depois, clique duas vezes no botão para criar o evento `actionPerformed`.

Por enquanto, o evento ficará vazio. A lógica de cadastro será implementada posteriormente.

Exemplo:

```java
btnAdicionarProduto = new JButton("");
btnAdicionarProduto.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        
    }
});

btnAdicionarProduto.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnAdicionarProduto.setToolTipText("Adicionar Produto");

btnAdicionarProduto.setIcon(
    new ImageIcon(frmProduto.class.getResource("/img/addproduto.jpg"))
);

btnAdicionarProduto.setBounds(21, 338, 75, 73);
getContentPane().add(btnAdicionarProduto);
```

**Observação:** o caminho `/img/addproduto.jpg` precisa corresponder exatamente ao nome e à extensão do arquivo colocado na pasta `img`.

**Configurando o FlatLaf e a posição da janela**

No método `main`, utilizamos:

```java
FlatDarkLaf.setup();
```

Essa instrução configura o tema escuro da biblioteca FlatLaf para os componentes Swing.

No construtor `frmProduto()`, depois de configurar o tamanho da janela, utilizamos:

```java
setLocationRelativeTo(null);
```

Essa instrução centraliza a janela na tela.

Atenção à sintaxe: o correto é `setLocationRelativeTo(null);`, sem parênteses adicionais no final.

## Configurando os validadores dos campos

Vamos utilizar a classe `Validador`, criada anteriormente, para limitar a quantidade de caracteres e controlar quais tipos de dados podem ser digitados.

Adicione as seguintes instruções depois da criação e da adição dos respectivos campos:

```java
textDescricao.setDocument(new Validador(100));

textCategoria.setDocument(new Validador(100));

textPrecoCusto.setDocument(new Validador(10, "decimal"));

textPrecoVenda.setDocument(new Validador(10, "decimal"));

textQuantidade.setDocument(new Validador(10, "inteiro"));

textEstoqueMinino.setDocument(new Validador(10, "inteiro"));
```

Entenda o funcionamento:

| Campo | Validador | O que permite |
|---|---|---|
| Descrição | `new Validador(100)` | Até 100 caracteres de texto |
| Categoria | `new Validador(100)` | Até 100 caracteres de texto |
| Preço de custo | `new Validador(10, "decimal")` | Números com separador decimal |
| Preço de venda | `new Validador(10, "decimal")` | Números com separador decimal |
| Quantidade | `new Validador(10, "inteiro")` | Somente números inteiros |
| Estoque mínimo | `new Validador(10, "inteiro")` | Somente números inteiros |

**Atenção:** o validador decimal permite vírgula ou ponto como separador. Isso controla a digitação, mas não transforma automaticamente o conteúdo do campo em `double`. A conversão será necessária quando formos salvar os dados.

Outro detalhe: o validador de texto não impede que o usuário digite números. Ele apenas limita o tamanho do conteúdo.

**Estrutura dos campos da tela**

A tela terá os seguintes campos:

| Campo | Finalidade |
|---|---|
| ID | Identificador automático do produto |
| Produto | Descrição ou nome do produto |
| Categoria | Categoria à qual o produto pertence |
| Fornecedor | Seleção do fornecedor cadastrado |
| Custo | Preço de aquisição do produto |
| Venda | Preço de venda do produto |
| ID Fornecedor | Identificador do fornecedor selecionado |
| Quantidade | Quantidade atual em estoque |
| Estoque mínimo | Quantidade mínima desejada em estoque |

Os campos de ID do produto e ID do fornecedor são desabilitados porque seus valores serão preenchidos automaticamente pelo sistema.

O `JComboBox` será utilizado para selecionar um fornecedor existente, evitando que o usuário precise digitar manualmente seu identificador.

---

## Criando a classe Model `Produto`

Agora vamos criar a classe responsável por representar os produtos dentro do sistema.

No package `model`, crie uma classe chamada:

```java
Produto
```

Essa classe armazenará os atributos de um produto e disponibilizará métodos getters e setters para acessar e modificar seus valores.

### Código da classe Produto

```java
package model;

public class Produto {

    // ATRIBUTOS
    private int idProduto;
    private String codigoBarras;
    private String descricao;
    private String categoria;
    private double precoCusto;
    private double precoVenda;
    private int quantidade;
    private int estoqueMinimo;
    private int idFornecedor;

    public int getIdProduto() {
        return idProduto;
    }

    public void setIdProduto(int idProduto) {
        this.idProduto = idProduto;
    }

    public String getCodigoBarras() {
        return codigoBarras;
    }

    public void setCodigoBarras(String codigoBarras) {
        this.codigoBarras = codigoBarras;
    }

    public String getDescricao() {
        return descricao;
    }

    public void setDescricao(String descricao) {
        this.descricao = descricao;
    }

    public String getCategoria() {
        return categoria;
    }

    public void setCategoria(String categoria) {
        this.categoria = categoria;
    }

    public double getPrecoCusto() {
        return precoCusto;
    }

    public void setPrecoCusto(double precoCusto) {
        this.precoCusto = precoCusto;
    }

    public double getPrecoVenda() {
        return precoVenda;
    }

    public void setPrecoVenda(double precoVenda) {
        this.precoVenda = precoVenda;
    }

    public int getQuantidade() {
        return quantidade;
    }

    public void setQuantidade(int quantidade) {
        this.quantidade = quantidade;
    }

    public int getEstoqueMinimo() {
        return estoqueMinimo;
    }

    public void setEstoqueMinimo(int estoqueMinimo) {
        this.estoqueMinimo = estoqueMinimo;
    }

    public int getIdFornecedor() {
        return idFornecedor;
    }

    public void setIdFornecedor(int idFornecedor) {
        this.idFornecedor = idFornecedor;
    }
}
```

**Correção de nomenclatura:** no código original, o atributo estava escrito como `quatidade`. O correto é `quantidade`, assim como o método `getQuantidade()`.

**Entendendo os atributos**

| Atributo | Tipo | Significado |
|---|---|---|
| `idProduto` | `int` | Identificador do produto |
| `codigoBarras` | `String` | Código de barras do produto |
| `descricao` | `String` | Nome ou descrição do produto |
| `categoria` | `String` | Categoria do produto |
| `precoCusto` | `double` | Valor de aquisição |
| `precoVenda` | `double` | Valor de venda |
| `quantidade` | `int` | Quantidade disponível |
| `estoqueMinimo` | `int` | Limite mínimo de estoque |
| `idFornecedor` | `int` | Identificador do fornecedor relacionado |

**Por que o código de barras utiliza `String`?**

Mesmo que um código de barras seja formado por números, ele não representa uma quantidade que será calculada matematicamente.

Além disso, pode começar com zero. Se utilizássemos `int`, os zeros à esquerda seriam removidos.

Por isso, `String` é mais adequado.

**Por que utilizamos getters e setters?**

Os atributos são `private`, portanto não podem ser acessados diretamente de outras classes.

Os métodos getters permitem consultar os valores:

```java
produto.getDescricao();
```

Os métodos setters permitem modificar os valores:

```java
produto.setDescricao("Teclado Gamer");
```

Isso faz parte do princípio de **encapsulamento** da Programação Orientada a Objetos.

---

## Criando a classe ProdutoController

Agora vamos criar a classe responsável por controlar as operações relacionadas aos produtos.

No package `controller`, crie uma classe chamada:

```java
ProdutoController
```

Código inicial:

```java
package controller;

import database.Database;

public class ProdutoController {

    Database database = new Database();

}
```

**Entendendo o código**

```java
import database.Database;
```

Importa a classe `Database`, responsável pela conexão com o banco de dados MySQL.

```java
Database database = new Database();
```

Cria um objeto da classe `Database`.

Com esse objeto, futuramente poderemos utilizar os métodos de conexão para executar operações na tabela de produtos.

**Observação:** por enquanto, essa classe ainda não possui métodos para cadastrar, consultar, editar ou excluir produtos. Estamos apenas preparando sua estrutura.

---

## Conectando as classes à tela frmProduto

Agora precisamos fazer a tela de produtos ter acesso às classes que criamos.

No início da classe `frmProduto`, adicione os imports:

```java
import controller.FornecedorController;
import controller.ProdutoController;

import model.Fornecedor;
import model.Produto;
```

Depois, dentro da classe `frmProduto`, declare os objetos:

```java
FornecedorController controllerFornecedor = new FornecedorController();

ProdutoController controllerProduto = new ProdutoController();

Fornecedor fornecedor = new Fornecedor();

Produto produto = new Produto();
```

**Qual é a função de cada objeto?**

| Objeto | Classe | Responsabilidade |
|---|---|---|
| `controllerFornecedor` | `FornecedorController` | Consultar e controlar os fornecedores |
| `controllerProduto` | `ProdutoController` | Controlar as operações dos produtos |
| `fornecedor` | `Fornecedor` | Armazenar os dados de um fornecedor |
| `produto` | `Produto` | Armazenar os dados de um produto |

A separação entre Model e Controller ajuda a organizar o projeto.

- **Model:** representa os dados e as características dos objetos.
- **Controller:** executa as operações e faz a comunicação com outras partes do sistema.
- **View:** apresenta a interface gráfica e recebe as interações do usuário.

Esse tipo de organização facilita a manutenção e a evolução do sistema.

---

## Preenchendo o JComboBox com os fornecedores

Agora vamos implementar uma funcionalidade importante: carregar automaticamente os fornecedores cadastrados no banco de dados dentro do `JComboBox`.

Assim, ao cadastrar um produto, poderemos selecionar qual fornecedor está relacionado a ele.

**Importando ArrayList**

No início de `frmProduto`, adicione:

```java
import java.util.ArrayList;
```

O `ArrayList` permite armazenar uma coleção de objetos em uma lista dinâmica.

Neste caso, ele será utilizado para receber todos os fornecedores retornados pelo Controller.

## Criando o evento do JComboBox

No WindowBuilder:

1. Abra `frmProduto` na opção Design.
2. Clique com o botão direito no `cboFornecedor`.
3. Acesse `Add`.
4. Entre em `Action`.
5. Selecione `actionPerformed`.

Dentro do evento, adicione:

```java
String selecionado = (String) cboFornecedor.getSelectedItem();

if (selecionado != null && !selecionado.equals("Selecione")) {

    String id = selecionado.split(" - ")[0];

    textIDFornecedor.setText(id);

} else {

    textIDFornecedor.setText("");
}
```

**Entendendo o evento**

Primeiro, recuperamos o item selecionado:

```java
String selecionado = (String) cboFornecedor.getSelectedItem();
```

O método `getSelectedItem()` retorna o item atualmente selecionado no `JComboBox`.

Como o retorno é do tipo `Object`, utilizamos `(String)` para convertê-lo em texto.

Depois, verificamos se existe uma seleção válida:

```java
if (selecionado != null && !selecionado.equals("Selecione")) {
```

Aqui temos duas verificações:

- `selecionado != null`: verifica se existe algum item selecionado.
- `!selecionado.equals("Selecione")`: verifica se o item selecionado não é a opção padrão.

O operador `!` significa negação. Portanto, `!selecionado.equals("Selecione")` significa que o texto selecionado é diferente de `"Selecione"`.

Em seguida:

```java
String id = selecionado.split(" - ")[0];
```

O método `split()` divide um texto em partes utilizando um separador.

Imagine que o `JComboBox` tenha este item:

```text
3 - Fornecedor ABC
```

Ao utilizar:

```java
selecionado.split(" - ")
```

O texto será dividido em duas partes:

| Posição | Conteúdo |
|---|---|
| `[0]` | `3` |
| `[1]` | `Fornecedor ABC` |

Como queremos apenas o ID, utilizamos `[0]`.

Por último:

```java
textIDFornecedor.setText(id);
```

O ID do fornecedor selecionado é colocado automaticamente no campo `textIDFornecedor`.

Caso a seleção seja inválida, o campo será limpo:

```java
textIDFornecedor.setText("");
```

**Exemplo prático:**

<text>Imagine que o banco de dados tenha estes fornecedores:</text>

```text
1 - Distribuidora Central
2 - Informática Brasil
3 - Tech Solutions
```

Ao selecionar:

```text
2 - Informática Brasil
```

O campo `ID Fornecedor` será preenchido automaticamente com:

```text
2
```

Isso permite que o sistema associe o produto ao fornecedor correto utilizando o identificador dele.

## Criando o método carregarFornecedor()

Agora precisamos criar um método que consulte os fornecedores no banco de dados e preencha o `JComboBox`.

Dentro da classe `frmProduto`, mas fora do construtor, adicione:

```java
private void carregarFornecedor() {

    // LIMPAR O COMBOBOX
    cboFornecedor.removeAllItems();

    // OPÇÃO PADRÃO
    cboFornecedor.addItem("Selecione");

    ArrayList<Fornecedor> lista = controllerFornecedor.listarFornecedores();

    for (Fornecedor fornecedor : lista) {

        cboFornecedor.addItem(
            fornecedor.getIdFornecedor() + " - " + fornecedor.getNome()
        );
    }
}
```

**Entendendo o método**

**1. Remover os itens existentes**

```java
cboFornecedor.removeAllItems();
```

Remove todos os itens do `JComboBox`.

Isso evita duplicações caso o método seja chamado novamente.

**2. Adicionar uma opção padrão**

```java
cboFornecedor.addItem("Selecione");
```

Adiciona uma opção inicial para indicar que o usuário precisa selecionar um fornecedor.

**3. Buscar a lista de fornecedores**

```java
ArrayList<Fornecedor> lista = controllerFornecedor.listarFornecedores();
```

Aqui acontece a comunicação entre a View e o Controller.

O método `listarFornecedores()` consulta o banco de dados e retorna uma lista de objetos `Fornecedor`.

Essa lista é armazenada na variável `lista`.

**4. Percorrer os fornecedores**

```java
for (Fornecedor fornecedor : lista) {
```

Esse é um `for-each`, utilizado para percorrer todos os elementos de uma coleção.

A cada repetição, a variável `fornecedor` representa um dos objetos armazenados na lista.

**5. Adicionar os fornecedores ao JComboBox**

```java
cboFornecedor.addItem(
    fornecedor.getIdFornecedor() + " - " + fornecedor.getNome()
);
```

Recuperamos o ID e o nome de cada fornecedor e adicionamos essas informações ao `JComboBox`.

O resultado será semelhante a:

```text
Selecione
1 - Distribuidora Central
2 - Informática Brasil
3 - Tech Solutions
```

## Chamando o método no construtor

Dentro do construtor `frmProduto()`, depois de criar os componentes da interface, adicione:

```java
carregarFornecedor();
```

Assim, quando a tela for aberta, o sistema executará o método e carregará automaticamente os fornecedores.

**Importante:** o método precisa ser chamado depois que o `cboFornecedor` e os demais componentes necessários estiverem inicializados.

---

## Criando o método listarFornecedores() no FornecedorController

O método `carregarFornecedor()` depende de uma operação que ainda não existe no `FornecedorController`.

Por isso, agora vamos implementar o método `listarFornecedores()`.

Abra a classe `FornecedorController` e adicione os seguintes imports:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.util.ArrayList;
```

Alguns desses imports já podem existir na classe por causa dos métodos anteriores.

### Código do método listarFornecedores()

Adicione dentro da classe `FornecedorController`:

```java
// ===============================
// LISTAR FORNECEDORES -> PRODUTOS
// ===============================
public ArrayList<Fornecedor> listarFornecedores() {

    ArrayList<Fornecedor> lista = new ArrayList<>();

    try {

        String sql = """
            select idFornecedor, nome
            from fornecedores
            order by nome
            """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        ResultSet rs = stmt.executeQuery();

        while (rs.next()) {

            Fornecedor fornecedor = new Fornecedor();

            fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
            fornecedor.setNome(rs.getString("nome"));

            lista.add(fornecedor);
        }

        rs.close();
        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);
    }

    return lista;
}
```

**Correção importante:** no código enviado na aula, a última linha estava como `return listarFornecedores();`. Isso provocaria uma chamada recursiva infinita, porque o método chamaria a si próprio repetidamente até ocorrer um erro de estouro de pilha (`StackOverflowError`).

O correto é:

```java
return lista;
```

Assim, o método devolve a lista que acabou de preencher.

**Entendendo o método passo a passo**

## Criando a lista

```java
ArrayList<Fornecedor> lista = new ArrayList<>();
```

Cria uma lista vazia que armazenará objetos da classe `Fornecedor`.

O tipo `Fornecedor` indica que essa lista armazenará somente objetos dessa classe.

**Preparando a consulta SQL**

```sql
select idFornecedor, nome
from fornecedores
order by nome
```

Essa consulta busca duas informações da tabela `fornecedores`:

- `idFornecedor`: identificador do fornecedor.
- `nome`: nome do fornecedor.

O comando `ORDER BY nome` organiza os resultados em ordem alfabética crescente, por padrão.

Não precisamos consultar telefone, e-mail ou site porque a tela de produtos precisa apenas do ID e do nome para preencher o `JComboBox`.

**Abrindo a conexão**

```java
Connection con = database.conectar();
```

Solicita uma conexão com o banco de dados por meio da classe `Database`.

**Preparando a instrução SQL**

```java
PreparedStatement stmt = con.prepareStatement(sql);
```

Prepara a consulta SQL para ser executada.

**Observação:** no código original foi utilizado `prepareCall(sql)`. Para uma consulta SQL comum como essa, o mais adequado é `prepareStatement(sql)`. O método `prepareCall()` é destinado principalmente a chamadas de procedimentos armazenados (*stored procedures*).

**Executando a consulta**

```java
ResultSet rs = stmt.executeQuery();
```

Executa o `SELECT` e recebe os registros encontrados em um objeto `ResultSet`.

O `ResultSet` permite percorrer os resultados retornados pelo banco.

**Percorrendo os registros**

```java
while (rs.next()) {
```

O método `next()` avança para o próximo registro disponível.

O `while` continuará executando enquanto houver registros.

Diferentemente de um `if`, que executa seu bloco apenas uma vez, o `while` permite processar todos os fornecedores encontrados.

## Criando um objeto Fornecedor

```java
Fornecedor fornecedor = new Fornecedor();
```

Para cada registro encontrado, criamos um novo objeto `Fornecedor`.

Depois, preenchemos seus atributos:

```java
fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));

fornecedor.setNome(rs.getString("nome"));
```

- `getInt()` recupera um valor numérico inteiro.
- `getString()` recupera um valor textual.

**Adicionando o objeto à lista**

```java
lista.add(fornecedor);
```

Adiciona o fornecedor atual à lista.

O processo se repete até que todos os registros sejam percorridos.

**Fechando as conexões**

```java
rs.close();
stmt.close();
con.close();
```

Fecha os recursos utilizados na consulta:

1. `ResultSet`: resultado da consulta.
2. `PreparedStatement`: instrução SQL preparada.
3. `Connection`: conexão com o banco.

Por último:

```java
return lista;
```

Devolve a lista preenchida para quem chamou o método.

---

**Entendendo a comunicação entre as classes**

Agora temos uma sequência de comunicação entre três partes do sistema.

<escape>```text
frmProduto (View)
       |
       | chama carregarFornecedor()
       |
       v
FornecedorController (Controller)
       |
       | chama listarFornecedores()
       |
       v
Banco de Dados MySQL
       |
       | retorna os registros
       |
       v
FornecedorController
       |
       | devolve ArrayList<Fornecedor>
       |
       v
frmProduto (View)
       |
       | percorre a lista
       |
       v
cboFornecedor
       |
       | exibe ID + nome
       |
       v
Usuário seleciona um fornecedor
       |
       | evento actionPerformed
       |
       v
textIDFornecedor recebe o ID
```</escape>

O fluxo funciona assim:

1. A tela `frmProduto` é aberta.
2. O construtor chama `carregarFornecedor()`.
3. Esse método solicita a lista de fornecedores ao `FornecedorController`.
4. O Controller consulta o banco de dados.
5. Os registros são transformados em objetos `Fornecedor`.
6. Os objetos são armazenados em um `ArrayList`.
7. A lista retorna para a tela.
8. O `for-each` percorre a lista e adiciona os fornecedores ao `JComboBox`.
9. Quando o usuário seleciona um fornecedor, o evento recupera seu ID e preenche `textIDFornecedor`.

Esse processo permite reutilizar o cadastro de fornecedores sem precisar cadastrar novamente seus dados na tela de produtos.

---

# 8. Correções e cuidados importantes no código

Além da correção da recursão no método `listarFornecedores()`, existem alguns detalhes que precisam de atenção.

## 8.1. Texto da opção padrão do JComboBox

No método `carregarFornecedor()`, utilizamos:

```java
cboFornecedor.addItem("Selecione");
```

Portanto, no evento do `JComboBox`, a comparação também deve utilizar exatamente esse texto:

```java
!selecionado.equals("Selecione")
```

No código original, a comparação estava com `"Selecionado"`, o que é diferente de `"Selecione"`.

Se os textos não forem iguais, a condição poderá interpretar a opção padrão como se fosse um fornecedor válido.

**Ordem de inicialização dos componentes**

O `textIDFornecedor` precisa existir antes de o evento do `cboFornecedor` tentar utilizá-lo.

No código da aula, o método `carregarFornecedor()` é chamado no final do construtor, depois da criação dos campos. Isso evita que o carregamento inicial tente acessar um campo ainda não inicializado.

**Tratamento de erros na conexão**

O método `listarFornecedores()` captura exceções e imprime o erro no console:

```java
catch (Exception e) {
    System.out.println(e);
}
```

Isso ajuda a identificar problemas durante o desenvolvimento, mas não apresenta uma mensagem diretamente ao usuário.

Em uma evolução futura, podemos implementar um tratamento de erros mais completo e utilizar `try-with-resources` para garantir o fechamento dos recursos mesmo quando ocorre uma exceção.

**O campo ID Fornecedor não deve ser digitado manualmente**

O campo:

```java
textIDFornecedor.setEnabled(false);
```

Impede a edição direta pelo usuário.

Isso é adequado porque o ID deve corresponder ao fornecedor realmente selecionado no `JComboBox`.

---

**Testando a funcionalidade**

Agora vamos verificar se a integração entre a tela de produtos e o cadastro de fornecedores está funcionando.

**Passo 1 — Verificar os fornecedores**

Abra o `Main.java` e execute o sistema.

Entre na opção **Fornecedores** e confira se os fornecedores cadastrados aparecem corretamente.

**Passo 2 — Abrir a tela de produtos**

Volte à tela principal e clique em **Produtos**.

**Passo 3 — Verificar o JComboBox**

Na tela de produtos, abra a lista de fornecedores.

Ela deverá apresentar a opção padrão e os fornecedores cadastrados no banco de dados.

Exemplo:

```text
Selecione
1 - Distribuidora Central
2 - Informática Brasil
3 - Tech Solutions
```

**Passo 4 — Testar a seleção**

Selecione um fornecedor.

O campo `ID Fornecedor` deverá receber automaticamente o identificador correspondente.

Exemplo:

| Seleção | ID Fornecedor |
|---|---|
| `1 - Distribuidora Central` | `1` |
| `2 - Informática Brasil` | `2` |
| `3 - Tech Solutions` | `3` |

**Passo 5 — Testar a opção padrão**

Selecione novamente a opção `Selecione`.

O campo `ID Fornecedor` deverá ficar vazio.

<text color="success" weight="semibold">Resultado esperado:</text> a tela de produtos consegue consultar os fornecedores cadastrados e preencher automaticamente o identificador do fornecedor escolhido.

---

**Resumo Relâmpago**

1. A classe `frmProduto` representa a interface gráfica do cadastro de produtos.
2. O FlatLaf permite utilizar um tema escuro nos componentes Swing.
3. A classe `Validador` limita caracteres e controla os tipos de entrada.
4. A classe `Produto` representa os dados de cada produto.
5. Getters e setters permitem acessar e modificar atributos encapsulados.
6. A classe `ProdutoController` será responsável pelas operações dos produtos.
7. O `ArrayList<Fornecedor>` armazena uma lista dinâmica de fornecedores.
8. O método `listarFornecedores()` consulta o banco e devolve os registros encontrados.
9. O `JComboBox` apresenta os fornecedores e permite selecionar um deles.
10. O evento `actionPerformed` recupera o ID do fornecedor selecionado e preenche o campo correspondente.

---

# BL-PDV — Cadastro de Produtos e Busca pelo Código de Barras

Nesta etapa, o formulário `frmProduto` passa a permitir duas operações importantes:

1. **Cadastrar produtos:** validar os campos, converter os valores para os tipos corretos e salvar os dados no MySQL.
2. **Consultar produtos pelo código de barras:** digitar ou ler o código de barras e pressionar Enter para localizar um produto já cadastrado e preencher automaticamente os campos.

Com isso, começamos a implementar operações de **CRUD** na parte de produtos, utilizando Java Swing, JDBC e MySQL.

---

## Adicionando os componentes de código de barras no frmProduto

Primeiro, abra a classe `frmProduto` no Eclipse e entre na aba **Design** do WindowBuilder.

Adicione os seguintes componentes:

| Componente   | Variable      | Configuração                          |
| ------------ | ------------- | ------------------------------------- |
| `JTextField` | `textBarcode` | Campo para digitar o código de barras |
| `JLabel`     | `lblLupa`     | Ícone de busca                        |
| `JLabel`     | `lblBarcode`  | Ícone de leitor de código de barras   |

Para os ícones, procure imagens adequadas:

- Ícone de busca (lupa).
- Ícone de leitor de código de barras, com tamanho de 64 × 64 pixels.

Salve as imagens na pasta `img` do projeto.

Exemplo de organização:

```text
blpvd
└── src
    └── img
        ├── buscar.jpg
        ├── scanner.jpg
        ├── produtos.jpg
        ├── produtos2.jpg
        └── addproduto.jpg
```

**Observação:** os caminhos utilizados no código precisam corresponder exatamente aos nomes e à localização dos arquivos.

---

## Implementando a validação e o cadastro de produtos

Agora, dê dois cliques no botão de adicionar produto (`btnAdicionarProduto`) e implemente as validações dentro do evento `actionPerformed`.

## Validando os campos obrigatórios

Antes de cadastrar um produto, precisamos verificar se os campos necessários foram preenchidos.

```java
// VALIDAÇÕES DOS CAMPOS OBRIGATÓRIOS
if(textBarcode.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o código de barras");
    textBarcode.requestFocus();

}else if(textDescricao.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
    textDescricao.requestFocus();

}else if(textCategoria.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a categoria");
    textCategoria.requestFocus();

}else if(textPrecoCusto.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o preço de custo");
    textPrecoCusto.requestFocus();

}else if(textPrecoVenda.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a venda");
    textPrecoVenda.requestFocus();

}else if(textQuantidade.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a quantidade");
    textQuantidade.requestFocus();

}else if(textEstoqueMinimo.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o estoque mínimo");
    textEstoqueMinimo.requestFocus();

}else if(textIDFornecedor.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o fornecedor");
    cboFornecedor.requestFocus();
}
```

**Como funciona?**

A estrutura `if / else if` verifica as condições em sequência.

- Se o código de barras estiver vazio, apresenta uma mensagem e posiciona o cursor nesse campo.
- Caso contrário, verifica a descrição.
- Depois verifica a categoria e os valores.
- Continua até encontrar algum campo obrigatório vazio.

O método `isBlank()` verifica se uma String está vazia ou contém apenas espaços em branco.

Já o método `requestFocus()` direciona o foco do teclado para o componente indicado.

**Por que utilizar `else if`?**

Porque queremos identificar o primeiro campo inválido e interromper as verificações seguintes. Assim, o usuário corrige um problema de cada vez.

## Transferindo os dados para o objeto Produto

Se todas as validações forem aprovadas, os valores digitados serão transferidos para os atributos do objeto `produto`.

```java
produto.setCodigoBarras(textBarcode.getText());
produto.setDescricao(textDescricao.getText());
produto.setCategoria(textCategoria.getText());

// CONVERTER VÍRGULA PARA PONTO
produto.setPrecoCusto(
    Double.parseDouble(textPrecoCusto.getText().replace(",", "."))
);

produto.setPrecoVenda(
    Double.parseDouble(textPrecoVenda.getText().replace(",", "."))
);

produto.setQuatidade(Integer.parseInt(textQuantidade.getText()));
produto.setEstoqueMinimo(Integer.parseInt(textEstoqueMinimo.getText()));
produto.setIdFornecedor(Integer.parseInt(textIDFornecedor.getText()));
```

**Entendendo as conversões**

Os componentes `JTextField` armazenam os valores como texto (`String`). Entretanto, os atributos numéricos da classe `Produto` precisam receber valores numéricos.

Por isso, precisamos converter os dados.

| Método                 | Conversão                             |
| ---------------------- | ------------------------------------- |
| `getText()`            | Obtém o conteúdo do campo como String |
| `Double.parseDouble()` | Converte String para double           |
| `Integer.parseInt()`   | Converte String para int              |
| `replace(",", ".")`    | Substitui vírgula por ponto           |

**Por que substituir a vírgula por ponto?**

No Brasil, normalmente utilizamos vírgula para representar casas decimais:

```text
15,90
```

Porém, o método `Double.parseDouble()` espera o ponto como separador decimal:

```text
15.90
```

Por isso, utilizamos:

```java
textPrecoCusto.getText().replace(",", ".")
```

O método `replace()` substitui todas as ocorrências da vírgula por ponto antes da conversão.

**Exemplo:**

```java
String valor = "15,90";

double preco = Double.parseDouble(valor.replace(",", "."));
```

Resultado:

```text
15.9
```

O valor continua representando quinze reais e noventa centavos. A diferença está apenas na forma como o número é armazenado e exibido.

**Chamando o método adicionar()**

Depois de transferir os dados para o objeto `produto`, chamamos o método `adicionar()` da classe `ProdutoController`.

```java
boolean sucesso = controllerProduto.adicionar(produto);

if(sucesso == true) {
    JOptionPane.showMessageDialog(null, "Produto adicionado com sucesso!");

    limparCampos();

}else {
    JOptionPane.showMessageDialog(
        null,
        "Não foi possível adicionar o produto.\nCódigo de barras duplicado"
    );

    textBarcode.setText(null);
    textBarcode.requestFocus();
}
```

**Entendendo o retorno boolean**

O método `adicionar()` retorna um valor do tipo `boolean`, ou seja, pode retornar apenas:

- `true`: operação realizada com sucesso.
- `false`: ocorreu algum erro durante a operação.

A variável `sucesso` recebe esse retorno.

Se o cadastro funcionar, exibimos uma mensagem de sucesso e limpamos os campos.

Caso contrário, apresentamos uma mensagem de erro e limpamos o código de barras para que o usuário possa informar outro.

**Observação importante:** o `false` não significa necessariamente que o código de barras está duplicado. Pode indicar outro problema, como falha de conexão, erro SQL ou violação de uma chave estrangeira. A mensagem da interface é simplificada neste exercício.

---

## Criando o método limparCampos()

Para evitar repetir comandos de limpeza em vários eventos, criamos um método específico.

```java
void limparCampos() {
    textBarcode.setText(null);
    textDescricao.setText(null);
    textCategoria.setText(null);
    textPrecoCusto.setText(null);
    textPrecoVenda.setText(null);
    textQuantidade.setText(null);
    textEstoqueMinimo.setText(null);
    textIDFornecedor.setText(null);

    cboFornecedor.setSelectedItem("Selecione");

    textBarcode.requestFocus();
    btnAdicionarProduto.setEnabled(true);
}
```

**Explicação**

| Comando                        | Finalidade                              |
| ------------------------------ | --------------------------------------- |
| `setText(null)`                | Limpa o conteúdo do campo               |
| `setSelectedItem("Selecione")` | Retorna o ComboBox para a opção padrão  |
| `requestFocus()`               | Posiciona o cursor no código de barras  |
| `setEnabled(true)`             | Habilita novamente o botão de adicionar |

O método também é importante porque, quando localizarmos um produto existente, o botão de adicionar será desabilitado. Ao limpar o formulário, ele precisa ser habilitado novamente.

**Boa prática:** centralizar operações repetidas em métodos facilita a manutenção do código e evita duplicações.

---

## Código SQL — Criando a tabela produtos

Agora, abra o MySQL Workbench e selecione o banco de dados `blpdv`.

Execute o seguinte comando:

```sql
CREATE TABLE produtos (
    idProduto INT AUTO_INCREMENT,
    codigoBarras VARCHAR(20) UNIQUE,
    descricao VARCHAR(100) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    precoCusto DECIMAL(10, 2) NOT NULL,
    precoVenda DECIMAL(10, 2) NOT NULL,
    quantidade INT NOT NULL DEFAULT 0,
    estoqueMinimo INT NOT NULL DEFAULT 0,
    idFornecedor INT NOT NULL,

    PRIMARY KEY (idProduto),

    CONSTRAINT fk_produtos_fornecedores
    FOREIGN KEY (idFornecedor)
    REFERENCES fornecedores(idFornecedor)

) DEFAULT CHARSET = utf8;
```

**Entendendo a estrutura da tabela**

| Campo           | Tipo          | Finalidade                  |
| --------------- | ------------- | --------------------------- |
| `idProduto`     | INT           | Identificador do produto    |
| `codigoBarras`  | VARCHAR(20)   | Código de barras do produto |
| `descricao`     | VARCHAR(100)  | Nome ou descrição           |
| `categoria`     | VARCHAR(50)   | Categoria do produto        |
| `precoCusto`    | DECIMAL(10,2) | Valor pago na aquisição     |
| `precoVenda`    | DECIMAL(10,2) | Valor de venda              |
| `quantidade`    | INT           | Quantidade disponível       |
| `estoqueMinimo` | INT           | Limite mínimo de estoque    |
| `idFornecedor`  | INT           | Identificador do fornecedor |

**Restrições importantes**

**PRIMARY KEY**

```sql
PRIMARY KEY (idProduto)
```

Define `idProduto` como chave primária. Cada produto terá um identificador único.

**AUTO_INCREMENT**

```sql
idProduto INT AUTO_INCREMENT
```

Faz o MySQL gerar automaticamente o próximo identificador quando um produto for inserido.

**UNIQUE**

```sql
codigoBarras VARCHAR(20) UNIQUE
```

Impede que dois produtos tenham o mesmo código de barras.

**NOT NULL**

Determina que o campo não pode receber `NULL`, ou seja, precisa possuir um valor.

**DEFAULT**

```sql
quantidade INT NOT NULL DEFAULT 0
```

Define zero como valor padrão quando a inserção não informa uma quantidade.

**FOREIGN KEY**

```sql
CONSTRAINT fk_produtos_fornecedores
FOREIGN KEY(idFornecedor)
REFERENCES fornecedores(idFornecedor)
```

Cria um relacionamento entre as tabelas `produtos` e `fornecedores`.

Isso significa que cada produto precisa estar associado a um fornecedor que já exista na tabela `fornecedores`.

**Entendendo o relacionamento**

A relação entre essas tabelas é de **um para muitos (1\:N)**:

- Um fornecedor pode fornecer vários produtos.
- Cada produto está associado a um fornecedor.

O campo `idFornecedor` da tabela `produtos` é uma chave estrangeira que referencia a chave primária da tabela `fornecedores`.

---

## Implementando o ProdutoController — CRUD Create

Agora, abra a classe `ProdutoController`.

Vamos implementar o método responsável por inserir os produtos no banco de dados.

**Imports necessários**

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Produto;
```

Essas classes permitem:

- `Connection`: estabelecer e representar uma conexão com o banco.
- `PreparedStatement`: preparar e executar comandos SQL com parâmetros.
- `Database`: utilizar a classe responsável pela conexão.
- `Produto`: acessar os dados do produto.

**Método adicionar()**

```java
// ADICIONAR PRODUTO - CRUD CREATE
public boolean adicionar(Produto produto) {
    try {
        String sql = """
            INSERT INTO produtos(
                codigoBarras,
                descricao,
                categoria,
                precoCusto,
                precoVenda,
                quantidade,
                estoqueMinimo,
                idFornecedor
            )
            VALUES(?,?,?,?,?,?,?,?)
        """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        // VERIFICAR SE O CÓDIGO DE BARRAS ESTÁ VAZIO
        if(produto.getCodigoBarras().isBlank()) {
            stmt.setNull(1, java.sql.Types.VARCHAR);
        } else {
            stmt.setString(1, produto.getCodigoBarras());
        }

        stmt.setString(2, produto.getDescricao());
        stmt.setString(3, produto.getCategoria());
        stmt.setDouble(4, produto.getPrecoCusto());
        stmt.setDouble(5, produto.getPrecoVenda());
        stmt.setInt(6, produto.getQuatidade());
        stmt.setInt(7, produto.getEstoqueMinimo());
        stmt.setInt(8, produto.getIdFornecedor());

        stmt.executeUpdate();

        stmt.close();
        con.close();

        return true;

    } catch (Exception e) {
        System.out.println("Erro ao adicionar o produto: " + e);
        return false;
    }
}
```

**Entendendo o PreparedStatement**

Observe o comando SQL:

```sql
INSERT INTO produtos(
    codigoBarras,
    descricao,
    categoria,
    precoCusto,
    precoVenda,
    quantidade,
    estoqueMinimo,
    idFornecedor
)
VALUES(?,?,?,?,?,?,?,?)
```

Os pontos de interrogação (`?`) representam parâmetros que serão preenchidos posteriormente.

Isso permite separar o comando SQL dos valores recebidos pelo programa.

Depois, utilizamos os métodos `setString()`, `setDouble()` e `setInt()` para preencher cada parâmetro.

| Posição | Método        | Dado             |
| ------- | ------------- | ---------------- |
| 1       | `setString()` | Código de barras |
| 2       | `setString()` | Descrição        |
| 3       | `setString()` | Categoria        |
| 4       | `setDouble()` | Preço de custo   |
| 5       | `setDouble()` | Preço de venda   |
| 6       | `setInt()`    | Quantidade       |
| 7       | `setInt()`    | Estoque mínimo   |
| 8       | `setInt()`    | ID do fornecedor |

**Atenção:** a numeração dos parâmetros começa em 1, não em 0.

## Verificando o código de barras

```java
if(produto.getCodigoBarras().isBlank()) {
    stmt.setNull(1, java.sql.Types.VARCHAR);
}else {
    stmt.setString(1, produto.getCodigoBarras());
}
```

Esse trecho verifica se o código de barras está vazio.

- Se estiver vazio, o parâmetro recebe `NULL`.
- Se estiver preenchido, recebe o código informado.

O método `setNull()` permite enviar um valor nulo ao banco de dados.

**Observação importante:** no formulário desenvolvido nesta aula, o código de barras é obrigatório. Portanto, essa verificação funciona como uma proteção adicional no Controller. Além disso, o campo SQL permite `NULL` porque não possui `NOT NULL`.

**Executando a inserção**

```java
stmt.executeUpdate();
```

O método `executeUpdate()` executa comandos SQL que modificam os dados do banco, como:

- `INSERT`: inserir registros.
- `UPDATE`: atualizar registros.
- `DELETE`: excluir registros.

Nesse caso, ele insere um novo produto.

Se a operação terminar sem lançar uma exceção, o método retorna `true`.

Se ocorrer algum erro, o `catch` captura a exceção e retorna `false`.

---

**Testando o cadastro de produtos**

Com a tabela criada e o método `adicionar()` implementado:

1. Execute o `main` do projeto.
2. Acesse a tela de produtos.
3. Preencha o código de barras.
4. Informe a descrição e a categoria.
5. Preencha os preços de custo e venda.
6. Informe a quantidade e o estoque mínimo.
7. Selecione um fornecedor.
8. Clique no botão de adicionar.

Se tudo estiver funcionando, o sistema deverá apresentar:

```text
Produto adicionado com sucesso!
```

Depois, os campos serão limpos automaticamente.

Também é possível conferir os registros diretamente no MySQL Workbench:

```sql
SELECT * FROM produtos;
```

---

## Implementando a busca pelo código de barras

Agora vamos implementar uma funcionalidade de consulta.

A ideia é permitir que o usuário digite o código de barras no campo `textBarcode` e pressione Enter.

O sistema pesquisará o produto no banco de dados.

- Se encontrar, preencherá os campos automaticamente.
- Se não encontrar, perguntará se o usuário deseja cadastrar o produto.

Essa operação corresponde ao **CRUD Read (leitura/consulta)**.

## Criando o evento keyPressed

No Eclipse:

1. Abra `frmProduto` na aba Design.
2. Clique com o botão direito no campo `textBarcode`.
3. Acesse `Add`.
4. Selecione `Key`.
5. Escolha `keyPressed`.

O Eclipse criará um evento que será executado quando uma tecla for pressionada enquanto o campo estiver selecionado.

Adicione a importação:

```java
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
```

**Verificando se a tecla pressionada foi Enter**

```java
if(e.getKeyCode() == KeyEvent.VK_ENTER) {
    // Código da consulta
}
```

O método `getKeyCode()` identifica qual tecla foi pressionada.

A constante `KeyEvent.VK_ENTER` representa a tecla Enter.

Portanto, o bloco só será executado quando o usuário pressionar Enter.

**Capturando o código de barras**

```java
String barcode = textBarcode.getText();

Produto produto = controllerProduto.buscarCodigoBarras(barcode);
```

Primeiro, capturamos o conteúdo do campo `textBarcode`.

Depois, enviamos esse valor para o método `buscarCodigoBarras()` do Controller.

O resultado é armazenado em uma variável do tipo `Produto`.

Essa variável poderá conter:

- Um objeto `Produto`, se o registro for encontrado.
- `null`, se nenhum produto corresponder ao código informado.

**Preenchendo os campos automaticamente**

Se o produto existir:

```java
if(produto != null) {
    textIDProduto.setText(String.valueOf(produto.getIdProduto()));
    textDescricao.setText(produto.getDescricao());
    textCategoria.setText(produto.getCategoria());
    textPrecoCusto.setText(String.valueOf(produto.getPrecoCusto()));
    textPrecoVenda.setText(String.valueOf(produto.getPrecoVenda()));
    textQuantidade.setText(String.valueOf(produto.getQuatidade()));
    textEstoqueMinimo.setText(String.valueOf(produto.getEstoqueMinimo()));
    textIDFornecedor.setText(String.valueOf(produto.getIdFornecedor()));
}
```

O método `setText()` preenche os campos de texto.

Já `String.valueOf()` converte valores numéricos para String, pois o `JTextField` trabalha com texto.

Por exemplo:

```java
int id = 10;

textIDProduto.setText(String.valueOf(id));
```

O número `10` é convertido para `"10"` antes de ser colocado no campo.

## Selecionando automaticamente o fornecedor

Além de preencher os campos, precisamos localizar o fornecedor correspondente no `JComboBox`.

```java
for(int i = 0; i < cboFornecedor.getItemCount(); i++) {
    String item = cboFornecedor.getItemAt(i);

    if(item.startsWith(produto.getIdFornecedor() + " - ")) {
        cboFornecedor.setSelectedIndex(i);
    }
}
```

**Entendendo o funcionamento**

**`getItemCount()`**

Retorna a quantidade de itens existentes no ComboBox.

**`getItemAt(i)`**

Obtém o item localizado na posição indicada.

**`startsWith()`**

Verifica se uma String começa com determinado texto.

**`setSelectedIndex(i)`**

Seleciona o item que está na posição indicada.

Exemplo de itens do ComboBox:

```text
Selecione
1 - Fornecedor A
2 - Fornecedor B
3 - Fornecedor C
```

Se o produto estiver relacionado ao fornecedor de ID `2`, o código procura um item que comece com:

```text
2 -
```

Quando encontra, seleciona automaticamente:

```text
2 - Fornecedor B
```

**Desabilitando o botão de adicionar**

```java
btnAdicionarProduto.setEnabled(false);
```

Quando um produto já existe, o botão de adicionar é desabilitado.

Isso evita que o usuário tente cadastrar novamente o mesmo produto pela tela.

Para voltar a habilitá-lo, utilizamos o método `limparCampos()`:

```java
btnAdicionarProduto.setEnabled(true);
```

**Quando o produto não existe**

Se a consulta retornar `null`, significa que não foi encontrado nenhum produto com aquele código de barras.

Nesse caso:

```java
else {
    int resposta = JOptionPane.showConfirmDialog(
        null,
        "Produto não cadastrado.\nDeseja cadastrar este produto?",
        "Aviso!",
        JOptionPane.YES_NO_OPTION
    );

    if(resposta == JOptionPane.NO_OPTION) {
        limparCampos();
    }else {
        textDescricao.requestFocus();
    }
}
```

O método `showConfirmDialog()` apresenta uma janela de confirmação com as opções Sim e Não.

O resultado é armazenado na variável `resposta`.

- `JOptionPane.NO_OPTION`: o usuário escolheu Não.
- `JOptionPane.YES_OPTION`: o usuário escolheu Sim.

Se escolher Não, o formulário será limpo.

Se escolher Sim, o cursor será direcionado para o campo de descrição, permitindo continuar o cadastro.

---

## Implementando o método buscarCodigoBarras() no ProdutoController

Agora precisamos criar o método que realmente consulta o banco de dados.

Abra a classe `ProdutoController`.

**Adicionando o import**

```java
import java.sql.ResultSet;
```

O `ResultSet` representa o conjunto de resultados retornado por uma consulta SQL.

Ele permite percorrer e recuperar os registros encontrados.

## Criando o método de consulta

```java
public Produto buscarCodigoBarras(String codigoBarras) {
    try {
        String sql = """
            SELECT idProduto, descricao, categoria, precoCusto,
                   precoVenda, quantidade, estoqueMinimo, idFornecedor
            FROM produtos
            WHERE codigoBarras = ?
        """;

        Produto produto = null;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, codigoBarras);

        ResultSet rs = stmt.executeQuery();

        // SE EXISTIR UM PRODUTO CADASTRADO
        if(rs.next()) {
            produto = new Produto();

            produto.setIdProduto(rs.getInt("idProduto"));
            produto.setDescricao(rs.getString("descricao"));
            produto.setCategoria(rs.getString("categoria"));
            produto.setPrecoCusto(rs.getDouble("precoCusto"));
            produto.setPrecoVenda(rs.getDouble("precoVenda"));
            produto.setQuatidade(rs.getInt("quantidade"));
            produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
            produto.setIdFornecedor(rs.getInt("idFornecedor"));
        }

        rs.close();
        stmt.close();
        con.close();

        return produto;

    } catch (Exception e) {
        System.out.println("Erro ao buscar o produto: " + e);
        return null;
    }
}
```

**Entendendo a consulta SQL**

```sql
SELECT idProduto, descricao, categoria, precoCusto,
       precoVenda, quantidade, estoqueMinimo, idFornecedor
FROM produtos
WHERE codigoBarras = ?
```

Esse comando solicita ao MySQL os dados de um produto específico.

A cláusula `WHERE` filtra os registros:

```sql
WHERE codigoBarras = ?
```

O ponto de interrogação será substituído pelo código de barras informado pelo usuário.

```java
stmt.setString(1, codigoBarras);
```

Assim, o banco procura um registro cujo código de barras seja igual ao valor recebido.

\**Por que não utilizamos SELECT ?*

Porque podemos selecionar somente as colunas necessárias para a operação. Isso deixa a consulta mais explícita e facilita a manutenção.

**Entendendo o ResultSet**

```java
ResultSet rs = stmt.executeQuery();
```

O método `executeQuery()` executa uma consulta SQL e retorna um `ResultSet`.

Em seguida:

```java
if(rs.next()) {
```

O método `next()` avança para o próximo registro do resultado.

- Se existir um registro, retorna `true`.
- Se não existir, retorna `false`.

Como o código de barras foi definido como `UNIQUE`, a consulta deverá encontrar no máximo um produto.

**Criando e preenchendo o objeto**

```java
produto = new Produto();
```

Se o registro existir, criamos um novo objeto da classe `Produto`.

Depois, recuperamos cada coluna do banco e transferimos seu valor para o atributo correspondente.

Exemplo:

```java
produto.setDescricao(rs.getString("descricao"));
```

Nesse caso:

1. `rs.getString("descricao")` recupera a descrição do banco.
2. `setDescricao()` armazena o valor no atributo do objeto.

O mesmo processo é utilizado para os demais campos.

**Retornando o resultado**

```java
return produto;
```

Ao final, o método retorna o objeto preenchido.

Se nenhum registro for encontrado, a variável continuará com o valor inicial:

```java
Produto produto = null;
```

Portanto, retornará `null`.

Essa é a informação que permite ao formulário identificar se o produto já está cadastrado.

---

## Fluxo completo da busca e do cadastro

Veja como as classes trabalham juntas:

```text
USUÁRIO
   |
   | Digita o código de barras e pressiona Enter
   v
frmProduto
   |
   | Chama buscarCodigoBarras(barcode)
   v
ProdutoController
   |
   | Executa SELECT no MySQL
   v
BANCO DE DADOS
   |
   | Retorna o resultado da consulta
   v
ProdutoController
   |
   | Cria e retorna um objeto Produto
   v
frmProduto
   |
   +---- Produto encontrado
   |        |
   |        v
   |    Preenche os campos automaticamente
   |    Seleciona o fornecedor
   |    Desabilita o botão Adicionar
   |
   +---- Produto não encontrado
            |
            v
        Pergunta se deseja cadastrar
            |
            +---- Sim: direciona para a descrição
            |
            +---- Não: limpa o formulário
```

Essa separação de responsabilidades é importante:

- **View (`frmProduto`):** apresenta a interface e recebe as ações do usuário.
- **Controller (`ProdutoController`):** executa as operações e consultas no banco.
- **Model (`Produto`):** representa os dados do produto.
- **Database:** estabelece a conexão com o MySQL.

---

### Código completo atualizado do ProdutoController

Depois das implementações, a classe `ProdutoController` ficará assim:

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Produto;

public class ProdutoController {

    Database database = new Database();

    // ===============================
    // ADICIONAR PRODUTO - CRUD CREATE
    // ===============================
    public boolean adicionar(Produto produto) {
        try {
            String sql = """
                INSERT INTO produtos(
                    codigoBarras, descricao, categoria,
                    precoCusto, precoVenda, quantidade,
                    estoqueMinimo, idFornecedor
                )
                VALUES(?,?,?,?,?,?,?,?)
            """;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // VERIFICAR SE O CÓDIGO DE BARRAS ESTÁ VAZIO
            if(produto.getCodigoBarras().isBlank()) {
                stmt.setNull(1, java.sql.Types.VARCHAR);
            } else {
                stmt.setString(1, produto.getCodigoBarras());
            }

            stmt.setString(2, produto.getDescricao());
            stmt.setString(3, produto.getCategoria());
            stmt.setDouble(4, produto.getPrecoCusto());
            stmt.setDouble(5, produto.getPrecoVenda());
            stmt.setInt(6, produto.getQuatidade());
            stmt.setInt(7, produto.getEstoqueMinimo());
            stmt.setInt(8, produto.getIdFornecedor());

            stmt.executeUpdate();

            stmt.close();
            con.close();

            return true;

        } catch (Exception e) {
            System.out.println("Erro ao adicionar o produto: " + e);
            return false;
        }
    }

    // ==================================================
    // BUSCAR PRODUTO PELO CÓDIGO DE BARRAS - CRUD READ
    // ==================================================
    public Produto buscarCodigoBarras(String codigoBarras) {
        try {
            String sql = """
                SELECT idProduto, descricao, categoria, precoCusto,
                       precoVenda, quantidade, estoqueMinimo, idFornecedor
                FROM produtos
                WHERE codigoBarras = ?
            """;

            Produto produto = null;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, codigoBarras);

            ResultSet rs = stmt.executeQuery();

            // SE EXISTIR UM PRODUTO CADASTRADO
            if(rs.next()) {
                produto = new Produto();

                produto.setIdProduto(rs.getInt("idProduto"));
                produto.setDescricao(rs.getString("descricao"));
                produto.setCategoria(rs.getString("categoria"));
                produto.setPrecoCusto(rs.getDouble("precoCusto"));
                produto.setPrecoVenda(rs.getDouble("precoVenda"));
                produto.setQuatidade(rs.getInt("quantidade"));
                produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
                produto.setIdFornecedor(rs.getInt("idFornecedor"));
            }

            rs.close();
            stmt.close();
            con.close();

            return produto;

        } catch (Exception e) {
            System.out.println("Erro ao buscar o produto: " + e);
            return null;
        }
    }
}
```

---

**Testando a busca pelo código de barras**

Agora execute o `main` do projeto.

1. Abra a tela de produtos.
2. Digite o código de barras completo de um produto já cadastrado.
3. Pressione Enter.
4. Observe se os campos são preenchidos automaticamente.
5. Confira se o fornecedor correspondente também é selecionado.

Depois, faça outro teste com um código de barras que ainda não esteja cadastrado.

O sistema deverá perguntar se deseja cadastrar o produto.

## Problemas que podem aparecer

| Problema                          | Possível causa                                               |
| --------------------------------- | ------------------------------------------------------------ |
| Produto não encontrado            | Código de barras digitado incorretamente                     |
| Erro ao inserir                   | Código de barras duplicado                                   |
| Erro de chave estrangeira         | Fornecedor inexistente                                       |
| Campos não preenchidos            | Falha na consulta ou nos nomes das colunas                   |
| ComboBox não seleciona fornecedor | ID do fornecedor não corresponde aos itens carregados        |
| Erro de conexão                   | MySQL desligado ou configuração incorreta no `Database.java` |

---

**Observações técnicas e melhorias importantes**

**Corrigir a comparação do ComboBox**

No código da aula aparece:

```java
if(selecionado != null && !selecionado.equals("Selecionado")) {
```

Mas a opção padrão cadastrada no ComboBox é:

```java
cboFornecedor.addItem("Selecione");
```

Portanto, a comparação correta é:

```java
if(selecionado != null && !selecionado.equals("Selecione")) {
```

Caso contrário, o programa poderá tentar interpretar `"Selecione"` como se fosse um ID de fornecedor.

**Corrigir o nome do método no comentário**

No código da aula, o método de busca foi identificado como:

```java
// BUSCAR PRODUTO PELO CÓDIGO DE BARRAS - CRUD CREATE
```

O correto é:

```java
// BUSCAR PRODUTO PELO CÓDIGO DE BARRAS - CRUD READ
```

Isso porque:

- `CREATE`: criação de registros.
- `READ`: leitura e consulta de registros.
- `UPDATE`: atualização de registros.
- `DELETE`: exclusão de registros.

**Cuidado com o objeto Produto dentro do evento**

Na classe `frmProduto`, já existe um atributo:

```java
Produto produto = new Produto();
```

Entretanto, dentro do evento `keyPressed`, a aula declara novamente:

```java
Produto produto = controllerProduto.buscarCodigoBarras(barcode);
```

Essa segunda declaração cria uma variável local com o mesmo nome, que oculta temporariamente o atributo da classe dentro daquele bloco.

O Java permite isso, mas pode gerar confusão durante a manutenção.

Uma alternativa mais clara é utilizar outro nome:

```java
Produto produtoEncontrado = controllerProduto.buscarCodigoBarras(barcode);
```

E utilizar `produtoEncontrado` nas verificações e preenchimentos daquele evento.

**Melhorando o fechamento da conexão**

Na aula, os recursos são fechados manualmente:

```java
rs.close();
stmt.close();
con.close();
```

Isso funciona quando o fluxo chega normalmente até esses comandos. Porém, se ocorrer uma exceção antes, algum recurso poderá permanecer aberto.

**Aprofundamento — try-with-resources**

Em projetos Java, uma alternativa mais segura é utilizar `try-with-resources`, que fecha automaticamente os recursos:

```java
try (
    Connection con = database.conectar();
    PreparedStatement stmt = con.prepareStatement(sql)
) {
    // Operação com o banco de dados
}
```

Quando houver um `ResultSet`, ele também poderá ser incluído nos recursos gerenciados.

Essa melhoria pode ser aplicada posteriormente ao Controller.

**Atenção ao tratamento de erros##

O método `adicionar()` retorna `false` para qualquer exceção.

Isso significa que o formulário não consegue distinguir se houve:

- Código de barras duplicado.
- Falha de conexão.
- Violação de chave estrangeira.
- Erro de sintaxe SQL.
- Outro problema no banco.

A mensagem de código de barras duplicado é uma simplificação da aula. Em uma versão mais completa, podemos identificar especificamente a violação da restrição `UNIQUE` e apresentar mensagens diferentes para cada situação.

**Atenção ao campo preço**

O projeto utiliza `double` para representar os preços:

```java
produto.setPrecoCusto(Double.parseDouble(...));
```

Para aplicações comerciais e financeiras, a recomendação é utilizar `BigDecimal`, pois ele oferece maior precisão no tratamento de valores decimais.

O MySQL já utiliza `DECIMAL(10,2)`, que é apropriado para armazenar valores monetários. A conversão para `BigDecimal` pode ser uma melhoria futura na classe `Produto` e no Controller.

---

**O que foi implementado nesta aula?**

| Funcionalidade                | Classe ou local     | Operação               |
| ----------------------------- | ------------------- | ---------------------- |
| Validação dos campos          | `frmProduto`        | Verificação de dados   |
| Conversão de valores          | `frmProduto`        | String para números    |
| Limpeza do formulário         | `frmProduto`        | Reutilização de método |
| Cadastro de produtos          | `ProdutoController` | CRUD Create            |
| Criação da tabela             | MySQL Workbench     | Estrutura do banco     |
| Relacionamento com fornecedor | MySQL Workbench     | Chave estrangeira      |
| Evento da tecla Enter         | `frmProduto`        | Captura de teclado     |
| Busca por código de barras    | `ProdutoController` | CRUD Read              |
| Preenchimento automático      | `frmProduto`        | Exibição dos dados     |
| Seleção do fornecedor         | `JComboBox`         | Localização pelo ID    |

---

**Resumo Relâmpago**

1. O `textBarcode` recebe o código de barras do produto.
2. Os campos obrigatórios são verificados com `isBlank()`.
3. O método `requestFocus()` direciona o cursor para o campo que precisa ser preenchido.
4. Os valores são transferidos para o objeto `Produto` por meio dos setters.
5. `Double.parseDouble()` e `Integer.parseInt()` convertem textos em números.
6. O método `adicionar()` utiliza `PreparedStatement` para inserir os dados no MySQL.
7. A tabela `produtos` possui uma chave estrangeira que referencia `fornecedores`.
8. O evento `keyPressed` identifica quando a tecla Enter é pressionada.
9. O método `buscarCodigoBarras()` realiza uma consulta SQL e retorna um objeto `Produto` ou `null`.
10. Se o produto existir, os campos são preenchidos automaticamente; caso contrário, o sistema oferece a opção de cadastrá-lo.

---

# BL-PDV — Cadastro de Produtos: Editar, Excluir e Buscar

Nesta etapa do projeto **BL-PDV**, vamos ampliar o formulário `frmProduto` e o controlador `ProdutoController`. Até aqui, já conseguimos cadastrar produtos e pesquisar pelo código de barras. Agora, vamos implementar as operações de edição, exclusão e busca pela descrição.

Essas operações completam as quatro ações básicas do CRUD:

| Operação | Significado | Método |
|---|---|---|
| Create | Cadastrar um produto | `adicionar()` |
| Read | Consultar um produto | `buscarCodigoBarras()` e `buscarProduto()` |
| Update | Editar um produto | `editar()` |
| Delete | Excluir um produto | `deletar()` |

---

# Adicionando os botões Editar e Deletar

No Eclipse, abra o formulário `frmProduto` na aba **Design**.

Adicione dois componentes `JButton`:

| Propriedade | Botão Editar | Botão Deletar |
|---|---|---|
| Variable | `btnUpdate` | `btnDelete` |
| Text | Vazio | Vazio |
| Icon | Ícone de editar | Ícone de deletar |

Os ícones serão utilizados para identificar visualmente a função de cada botão.

No código da classe, o WindowBuilder cria as variáveis:

```java
private JButton btnUpdate;
private JButton btnDelete;
```

**Por que utilizar ícones?**

Os ícones ajudam o usuário a identificar rapidamente as ações disponíveis. Isso deixa a interface mais intuitiva e reduz a quantidade de texto nos botões.

---

## Implementando a edição de produtos no formulário

A edição permite modificar as informações de um produto que já está cadastrado no banco de dados.

Para isso, precisamos recuperar o produto, alterar seus dados e enviar as novas informações ao banco.

No botão `btnUpdate`, adicione um evento `ActionListener`.

## Validando os campos obrigatórios

Antes de atualizar o produto, precisamos verificar se os campos necessários foram preenchidos.

```java
// VALIDAÇÕES DOS CAMPOS OBRIGATÓRIOS
if(textBarcode.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o código de barras");
    textBarcode.requestFocus();

}else if(textDescricao.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
    textDescricao.requestFocus();

}else if(textCategoria.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a categoria");
    textCategoria.requestFocus();

}else if(textPrecoCusto.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o preço de custo");
    textPrecoCusto.requestFocus();

}else if(textPrecoVenda.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a venda");
    textPrecoVenda.requestFocus();

}else if(textQuantidade.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a quantidade");
    textQuantidade.requestFocus();

}else if(textEstoqueMinimo.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o estoque mínimo");
    textEstoqueMinimo.requestFocus();

}else if(textIDFornecedor.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o fornecedor");
    cboFornecedor.requestFocus();

}else {
    // Atualização do produto
}
```

Cada condição verifica um campo. Caso esteja vazio, o sistema exibe uma mensagem e direciona o cursor para o campo que precisa ser preenchido.

O `else` final é executado somente quando todas as validações são aprovadas.

## Transferindo os dados para o objeto Produto

Dentro do último `else`, precisamos atualizar os atributos do objeto `produto` com as informações digitadas no formulário.

```java
produto.setIdProduto(Integer.parseInt(textIDProduto.getText()));
produto.setCodigoBarras(textBarcode.getText());
produto.setDescricao(textDescricao.getText());
produto.setCategoria(textCategoria.getText());

// Converter vírgula para ponto antes de transformar em Double
produto.setPrecoCusto(Double.parseDouble(
    textPrecoCusto.getText().replace(",", ".")
));

produto.setPrecoVenda(Double.parseDouble(
    textPrecoVenda.getText().replace(",", ".")
));

produto.setQuatidade(Integer.parseInt(textQuantidade.getText()));
produto.setEstoqueMinimo(Integer.parseInt(textEstoqueMinimo.getText()));
produto.setIdFornecedor(Integer.parseInt(textIDFornecedor.getText()));
```

**Entendendo os principais comandos:**

- `setIdProduto()`: informa qual produto será atualizado. O ID é fundamental para localizar o registro correto no banco.
- `setCodigoBarras()`: atualiza o código de barras.
- `setDescricao()`: atualiza o nome ou descrição do produto.
- `setCategoria()`: atualiza a categoria.
- `setPrecoCusto()` e `setPrecoVenda()`: recebem os preços convertidos para `double`.
- `setQuatidade()`: atualiza a quantidade disponível.
- `setEstoqueMinimo()`: atualiza o limite mínimo de estoque.
- `setIdFornecedor()`: informa o fornecedor relacionado ao produto.

## Chamando o método de edição

Depois de preencher o objeto, chamamos o método `editar()` do controlador:

```java
boolean sucesso = controllerProduto.editar(produto);

if(sucesso == true) {
    JOptionPane.showMessageDialog(null, "Produto editado com sucesso!");
    limparCampos();

}else {
    JOptionPane.showMessageDialog(null,
        "Não foi possível editar o produto.\nCódigo de barras duplicado");

    textBarcode.requestFocus();
}
```

O método retorna um valor booleano:

- `true`: a operação foi executada sem lançar uma exceção.
- `false`: ocorreu algum erro durante a operação.

Se a edição for bem-sucedida, o formulário será limpo. Caso contrário, o sistema exibirá uma mensagem de erro.

**Observação importante:** a mensagem de erro menciona código de barras duplicado, mas nem todo erro de edição será causado por isso. Também pode ocorrer uma falha de conexão ou outro problema no banco de dados. Em uma versão mais completa, seria melhor identificar e apresentar cada erro separadamente.

---

## Implementando o método editar() no ProdutoController

Agora precisamos criar o método responsável por atualizar os dados diretamente no MySQL.

Abra `ProdutoController.java` e adicione o método:

```java
// ===============================
// EDITAR PRODUTO - CRUD UPDATE
// ===============================
public boolean editar(Produto produto) {
    try {
        String sql = """
            update produtos
            set codigoBarras = ?, descricao = ?, categoria = ?,
                precoCusto = ?, precoVenda = ?, quantidade = ?,
                estoqueMinimo = ?, idFornecedor = ?
            where idProduto = ?
            """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        // Verificar se o código de barras está vazio
        if(produto.getCodigoBarras().isBlank()) {
            stmt.setNull(1, java.sql.Types.VARCHAR);
        }else {
            stmt.setString(1, produto.getCodigoBarras());
        }

        stmt.setString(2, produto.getDescricao());
        stmt.setString(3, produto.getCategoria());
        stmt.setDouble(4, produto.getPrecoCusto());
        stmt.setDouble(5, produto.getPrecoVenda());
        stmt.setInt(6, produto.getQuatidade());
        stmt.setInt(7, produto.getEstoqueMinimo());
        stmt.setInt(8, produto.getIdFornecedor());
        stmt.setInt(9, produto.getIdProduto());

        stmt.executeUpdate();

        stmt.close();
        con.close();

        return true;

    } catch (Exception e) {
        System.out.println("Erro ao editar o produto: " + e);
        return false;
    }
}
```

**Entendendo o comando SQL UPDATE**

O comando utilizado é:

```sql
UPDATE produtos
SET codigoBarras = ?,
    descricao = ?,
    categoria = ?,
    precoCusto = ?,
    precoVenda = ?,
    quantidade = ?,
    estoqueMinimo = ?,
    idFornecedor = ?
WHERE idProduto = ?;
```

O `UPDATE` modifica informações de um registro que já existe.

- `UPDATE produtos`: informa qual tabela será modificada.
- `SET`: define quais colunas receberão novos valores.
- `WHERE idProduto = ?`: identifica exatamente qual produto será atualizado.

**Atenção ao WHERE:** sem essa condição, o comando poderia atualizar todos os produtos da tabela, em vez de modificar apenas o produto selecionado.

**Entendendo os parâmetros do PreparedStatement**

Os pontos de interrogação são parâmetros que recebem valores por meio dos métodos `setString()`, `setDouble()` e `setInt()`.

| Parâmetro | Informação | Método |
|---|---|---|
| 1 | Código de barras | `setString()` ou `setNull()` |
| 2 | Descrição | `setString()` |
| 3 | Categoria | `setString()` |
| 4 | Preço de custo | `setDouble()` |
| 5 | Preço de venda | `setDouble()` |
| 6 | Quantidade | `setInt()` |
| 7 | Estoque mínimo | `setInt()` |
| 8 | ID do fornecedor | `setInt()` |
| 9 | ID do produto | `setInt()` |

O ID do produto ocupa o nono parâmetro porque é utilizado na condição `WHERE`.

**Por que utilizar setNull()?**

```java
stmt.setNull(1, java.sql.Types.VARCHAR);
```

Esse comando informa ao banco de dados que o valor da primeira coluna deve ser `NULL`.

Já:

```java
stmt.setString(1, produto.getCodigoBarras());
```

envia o código de barras normalmente.

Isso é importante porque a coluna `codigoBarras` foi criada permitindo valores nulos.

---

## Implementando a exclusão de produtos

O método `deletar()` também pertence ao `ProdutoController`.

Ele recebe o ID do produto e utiliza esse identificador para excluir o registro correspondente.

```java
// ===============================
// DELETAR PRODUTO - CRUD DELETE
// ===============================
public boolean deletar(int idProduto) {
    try {
        String sql = """
            delete from produtos
            where idProduto = ?
            """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setInt(1, idProduto);

        stmt.executeUpdate();

        stmt.close();
        con.close();

        return true;

    } catch (Exception e) {
        System.out.println("Erro ao deletar o produto: " + e);
        return false;
    }
}
```

**Entendendo o comando SQL DELETE**

```sql
DELETE FROM produtos
WHERE idProduto = ?;
```

- `DELETE FROM produtos`: indica que queremos excluir um registro da tabela `produtos`.
- `WHERE idProduto = ?`: identifica qual registro será excluído.

Assim como no `UPDATE`, a condição `WHERE` é essencial. Sem ela, todos os registros da tabela poderiam ser excluídos.

## Parâmetro do método

```java
public boolean deletar(int idProduto)
```

O método recebe um número inteiro, que representa o identificador do produto.

Por exemplo:

```java
controllerProduto.deletar(5);
```

Esse comando solicita a exclusão do produto cujo `idProduto` é `5`.

**Observação:** o código da aula apresenta o método `deletar()` no controlador, mas não apresenta o evento completo do botão `btnDelete`. Portanto, para concluir a exclusão pela interface, ainda precisamos programar o evento desse botão.

Uma implementação possível é:

```java
btnDelete.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if(textIDProduto.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Busque um produto antes de excluir");
            textDescricao.requestFocus();

        }else {
            int resposta = JOptionPane.showConfirmDialog(
                null,
                "Deseja realmente excluir este produto?",
                "Confirmar exclusão",
                JOptionPane.YES_NO_OPTION
            );

            if(resposta == JOptionPane.YES_OPTION) {

                int id = Integer.parseInt(textIDProduto.getText());

                boolean sucesso = controllerProduto.deletar(id);

                if(sucesso) {
                    JOptionPane.showMessageDialog(null, "Produto excluído com sucesso!");
                    limparCampos();

                }else {
                    JOptionPane.showMessageDialog(null, "Não foi possível excluir o produto.");
                }
            }
        }
    }
});
```

Esse evento solicita confirmação antes de excluir o registro. Se o usuário confirmar, o sistema chama `deletar()` e verifica o resultado.

---

# Implementando a busca de produtos pela descrição

Além da pesquisa pelo código de barras, vamos adicionar uma segunda maneira de localizar produtos: pela descrição.

No `frmProduto`, abra a aba **Design** e adicione um `JButton` com as seguintes propriedades:

| Propriedade | Valor |
|---|---|
| Variable | `btnBuscar` |
| Text | `Buscar` |
| Icon | Ícone de busca |

Depois, clique duas vezes no botão para criar seu evento.

## Validando a descrição

Primeiro, verificamos se o campo de descrição foi preenchido:

```java
if(textDescricao.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
    textDescricao.requestFocus();

}else {
    // Realizar a busca
}
```

A busca só será executada quando o usuário informar uma descrição.

## Chamando o controlador

Dentro do `else`, capturamos o texto digitado e chamamos o método `buscarProduto()`:

```java
String descricao = textDescricao.getText();

Produto produto = controllerProduto.buscarProduto(descricao);
```

O método recebe a descrição e retorna um objeto `Produto`, caso encontre um registro correspondente.

## Preenchendo os campos automaticamente

Se o produto existir, o sistema utiliza os métodos `setText()` para preencher os campos do formulário:

```java
if(produto != null) {

    textIDProduto.setText(String.valueOf(produto.getIdProduto()));
    textBarcode.setText(produto.getCodigoBarras());
    textDescricao.setText(produto.getDescricao());
    textCategoria.setText(produto.getCategoria());
    textPrecoCusto.setText(String.valueOf(produto.getPrecoCusto()));
    textPrecoVenda.setText(String.valueOf(produto.getPrecoVenda()));
    textQuantidade.setText(String.valueOf(produto.getQuatidade()));
    textEstoqueMinimo.setText(String.valueOf(produto.getEstoqueMinimo()));
    textIDFornecedor.setText(String.valueOf(produto.getIdFornecedor()));

    // Localizar e selecionar o fornecedor a partir do ID
    for(int i = 0; i < cboFornecedor.getItemCount(); i++) {

        String item = cboFornecedor.getItemAt(i);

        if(item.startsWith(produto.getIdFornecedor() + " - ")) {
            cboFornecedor.setSelectedIndex(i);
        }
    }

    // Desabilitar o botão Adicionar e habilitar Editar/Deletar
    btnAdicionarProduto.setEnabled(false);
    btnUpdate.setEnabled(true);
    btnDelete.setEnabled(true);

}else {
    JOptionPane.showMessageDialog(null, "Produto não cadastrado");
    textDescricao.requestFocus();
}
```

**Entendendo os comandos**

**`String.valueOf()`**

Transforma um valor em texto.

Por exemplo:

```java
int id = 10;

textIDProduto.setText(String.valueOf(id));
```

O método `setText()` recebe uma `String`. Por isso, quando o valor original é um número, utilizamos `String.valueOf()` para convertê-lo.

**`produto != null`**

Verifica se o controlador encontrou um produto.

Se o resultado for diferente de `null`, significa que o objeto foi encontrado e pode ser utilizado.

**`for`**

Percorre os itens existentes no `JComboBox`:

```java
for(int i = 0; i < cboFornecedor.getItemCount(); i++)
```

- `int i = 0`: começa pelo primeiro item.
- `i < cboFornecedor.getItemCount()`: continua enquanto houver itens.
- `i++`: avança para o próximo item.

**`startsWith()`**

Verifica se um texto começa com determinado conteúdo:

```java
item.startsWith(produto.getIdFornecedor() + " - ")
```

Como os fornecedores são apresentados no formato `ID - Nome`, esse comando permite localizar o fornecedor pelo ID.

**`setSelectedIndex(i)`**

Seleciona o fornecedor encontrado no `JComboBox`.

## Controle dos botões

Depois de encontrar um produto, precisamos impedir que o usuário tente cadastrá-lo novamente e liberar as opções de edição e exclusão.

```java
btnAdicionarProduto.setEnabled(false);
btnUpdate.setEnabled(true);
btnDelete.setEnabled(true);
```

O método `setEnabled()` controla se um componente pode ser utilizado:

- `false`: desabilita o botão.
- `true`: habilita o botão.

---

## Criando o método buscarProduto() no ProdutoController

Agora precisamos implementar a consulta no banco de dados.

Adicione o seguinte método ao `ProdutoController`:

```java
// ===========================================
// BUSCAR PRODUTO PELA DESCRIÇÃO - CRUD READ
// ===========================================
public Produto buscarProduto(String descricao) {
    try {
        String sql = """
            select idProduto, codigoBarras, descricao, categoria,
                   precoCusto, precoVenda, quantidade, estoqueMinimo,
                   idFornecedor
            from produtos
            where descricao = ?
            """;

        Produto produto = null;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, descricao);

        ResultSet rs = stmt.executeQuery();

        // SE EXISTIR UM PRODUTO CADASTRADO
        if(rs.next()) {
            produto = new Produto();

            produto.setIdProduto(rs.getInt("idProduto"));
            produto.setCodigoBarras(rs.getString("codigoBarras"));
            produto.setDescricao(rs.getString("descricao"));
            produto.setCategoria(rs.getString("categoria"));
            produto.setPrecoCusto(rs.getDouble("precoCusto"));
            produto.setPrecoVenda(rs.getDouble("precoVenda"));
            produto.setQuatidade(rs.getInt("quantidade"));
            produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
            produto.setIdFornecedor(rs.getInt("idFornecedor"));
        }

        rs.close();
        stmt.close();
        con.close();

        return produto;

    } catch (Exception e) {
        System.out.println("Erro ao buscar o produto: " + e);
        return null;
    }
}
```

**Entendendo o SELECT**

```sql
SELECT idProduto, codigoBarras, descricao, categoria,
       precoCusto, precoVenda, quantidade, estoqueMinimo,
       idFornecedor
FROM produtos
WHERE descricao = ?;
```

Esse comando consulta a tabela `produtos` e retorna as informações do registro cuja descrição corresponde ao valor informado.

O `WHERE descricao = ?` limita a busca à descrição recebida pelo método.

**Entendendo o ResultSet**

```java
ResultSet rs = stmt.executeQuery();
```

O `ResultSet` armazena o resultado de uma consulta `SELECT`.

Para verificar se existe algum registro:

```java
if(rs.next()) {
```

O método `next()` avança para a próxima linha do resultado.

- Se existir uma linha, retorna `true`.
- Se não existir, retorna `false`.

Quando encontra um registro, criamos um novo objeto:

```java
produto = new Produto();
```

Depois, transferimos os dados do banco para os atributos desse objeto.

Por exemplo:

```java
produto.setDescricao(rs.getString("descricao"));
```

Esse comando lê o valor da coluna `descricao` no banco e coloca essa informação no objeto `produto`.

Ao final:

```java
return produto;
```

Retornamos o objeto preenchido. Se nenhum produto for encontrado, o valor continua sendo `null`.

---

**Diferença entre buscar pelo código de barras e pela descrição**

O projeto agora possui dois métodos de consulta.

| Método | Campo utilizado na busca | Objetivo |
|---|---|---|
| `buscarCodigoBarras()` | `codigoBarras` | Localizar pelo código de barras |
| `buscarProduto()` | `descricao` | Localizar pela descrição |

Ambos utilizam `SELECT`, `PreparedStatement` e `ResultSet`.

A principal diferença está na coluna utilizada na condição `WHERE`.

**Observação importante:** a consulta apresentada utiliza `descricao = ?`, ou seja, exige uma descrição correspondente ao valor pesquisado. Ela não realiza uma busca parcial.

Se quisermos encontrar produtos mesmo digitando apenas parte do nome, podemos utilizar:

```sql
WHERE descricao LIKE ?
```

E no Java:

```java
stmt.setString(1, "%" + descricao + "%");
```

Por exemplo, uma pesquisa por `café` poderia encontrar `Café em pó`, `Café solúvel` e `Café especial`.

---

## Fluxo de funcionamento do cadastro de produtos

Com as novas funcionalidades, o fluxo do formulário fica assim:

1. O usuário informa o código de barras ou a descrição.
2. O sistema consulta o banco de dados.
3. Se encontrar o produto, preenche os campos automaticamente.
4. O sistema desabilita o botão Adicionar.
5. Os botões Editar e Deletar ficam disponíveis.
6. Se o usuário editar, o método `editar()` atualiza o registro.
7. Se o usuário excluir e confirmar, o método `deletar()` remove o registro.
8. Depois de uma operação bem-sucedida, `limparCampos()` prepara o formulário para uma nova operação.


---

**Testes práticos**

Depois de implementar os métodos, execute o projeto e faça os seguintes testes:

- Cadastre um produto.
- Pesquise o produto pelo código de barras e pressione Enter.
- Verifique se os campos são preenchidos automaticamente.
- Pesquise o produto pela descrição utilizando o botão Buscar.
- Verifique se o fornecedor correto é selecionado no `JComboBox`.
- Edite o preço de um produto e confirme se a alteração foi salva.
- Tente editar um produto com um código de barras já utilizado por outro.
- Exclua um produto e confirme a operação.
- Verifique no MySQL Workbench se as alterações foram realizadas.

---

## Guia Rápido de Memorização

| Comando | Função |
|---|---|
| `UPDATE` | Atualiza registros existentes |
| `SET` | Define os novos valores das colunas |
| `WHERE` | Determina qual registro será alterado ou excluído |
| `DELETE` | Exclui registros |
| `SELECT` | Consulta informações |
| `PreparedStatement` | Prepara comandos SQL com parâmetros |
| `executeUpdate()` | Executa INSERT, UPDATE e DELETE |
| `executeQuery()` | Executa consultas SELECT |
| `ResultSet` | Armazena os resultados de uma consulta |
| `rs.next()` | Avança para a próxima linha do resultado |
| `setEnabled()` | Habilita ou desabilita componentes |
| `String.valueOf()` | Converte valores para texto |
| `startsWith()` | Verifica o início de uma String |
| `setSelectedIndex()` | Seleciona um item do JComboBox |

**Resumo Relâmpago**

1. O CRUD é formado por Create, Read, Update e Delete.
2. `adicionar()` cadastra novos produtos no banco de dados.
3. `buscarCodigoBarras()` localiza produtos pelo código de barras.
4. `buscarProduto()` localiza produtos pela descrição.
5. `editar()` utiliza UPDATE para modificar informações existentes.
6. `deletar()` utiliza DELETE para excluir um produto.
7. O WHERE identifica qual registro será alterado ou excluído.
8. O PreparedStatement envia os parâmetros para os comandos SQL.
9. O ResultSet permite acessar os dados retornados pelo SELECT.
10. O formulário utiliza os controladores para realizar as operações no banco de dados.

---

# Projeto BL-PDV: Botões Limpar e Gerar Relatório de Produtos

Nesta aula, adicionamos duas funcionalidades à tela `frmProduto`:

1. **Limpar campos:** permite apagar os dados preenchidos no formulário e retornar ao estado inicial.
2. **Gerar relatório:** consulta os produtos cadastrados no banco de dados e cria um arquivo PDF com as informações.

Essas funcionalidades complementam o CRUD do módulo de produtos.

---

# Botão Limpar Campos

O primeiro botão será responsável por limpar todos os campos da tela de produtos.

**Criando o botão no WindowBuilder**

No Eclipse, abra `frmProduto.java` e acesse a aba **Design**.

Adicione um componente `JButton` e configure:

| Propriedade | Valor |
|---|---|
| Variable | `btnLimpar` |
| ToolTipText | `Limpar` |
| Text | Vazio |
| Icon | `/img/limpar.jpg` |

O `ToolTipText` é o texto exibido quando posicionamos o cursor do mouse sobre o botão.

O ícone representa visualmente a função de limpeza.

## Adicionando o evento

Clique duas vezes no botão para criar seu evento `ActionListener` e adicione:

```java
limparCampos();
```

O método `limparCampos()` já existe na classe `frmProduto`. Portanto, não precisamos criar outro método.

Ele executa as seguintes operações:

- Apaga o ID do produto.
- Limpa o código de barras.
- Limpa a descrição e a categoria.
- Apaga os preços de custo e venda.
- Limpa a quantidade e o estoque mínimo.
- Limpa o ID do fornecedor.
- Retorna o `JComboBox` para a opção `"Selecione"`.
- Coloca o foco no campo de código de barras.
- Habilita o botão Adicionar.
- Desabilita os botões Editar e Deletar.

**Importante:** o método também redefine o estado dos botões. Isso evita que o usuário tente editar ou excluir um produto depois de limpar os dados.

### Código do botão

```java
// BOTÃO LIMPAR CAMPOS
btnLimpar = new JButton("");

btnLimpar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        limparCampos();
    }
});

btnLimpar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnLimpar.setToolTipText("Limpar campos");
btnLimpar.setIcon(new ImageIcon(frmProduto.class.getResource("/img/limpar.jpg")));
btnLimpar.setBounds(292, 338, 75, 73);
getContentPane().add(btnLimpar);
```

---

# Botão Gerar Relatório

O segundo botão será responsável por gerar um relatório dos produtos cadastrados no banco de dados.

O relatório será criado em formato PDF, contendo:

- Título centralizado e em negrito.
- Data e horário de emissão.
- Tabela com os produtos cadastrados.
- Categoria de cada produto.
- Preço de venda.
- Quantidade em estoque.
- Total de produtos listados.

Para gerar o PDF, utilizaremos a biblioteca **OpenPDF**, que já foi utilizada anteriormente no projeto.

**Criando o botão no WindowBuilder**

Na aba **Design** de `frmProduto.java`, adicione outro `JButton`.

Configure as propriedades:

| Propriedade | Valor |
|---|---|
| Variable | `btnRelatorio` |
| ToolTipText | `Gerar Relatório` |
| Text | Vazio |
| Icon | `/img/pdf.jpg` |

## Adicionando o evento

Clique duas vezes no botão e adicione:

```java
controllerProduto.gerarRelatorioProdutos();
```

Esse comando chama o método `gerarRelatorioProdutos()` da classe `ProdutoController`.

A partir daí, o controller será responsável por consultar o banco de dados, montar o documento PDF e abrir o arquivo gerado.

### Código do botão

```java
// BOTÃO RELATÓRIO DE PRODUTOS
btnRelatorio = new JButton("");

btnRelatorio.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        controllerProduto.gerarRelatorioProdutos();
    }
});

btnRelatorio.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnRelatorio.setToolTipText("Relatório de Produtos");
btnRelatorio.setIcon(new ImageIcon(frmProduto.class.getResource("/img/pdf.jpg")));
btnRelatorio.setBounds(377, 338, 75, 73);
getContentPane().add(btnRelatorio);
```

---

## Método gerarRelatorioProdutos() — ProdutoController

Agora vamos implementar a geração do relatório na classe `ProdutoController`.

O método utiliza a biblioteca OpenPDF para criar o documento e o JDBC para buscar as informações no MySQL.

**Imports necessários**

No início de `ProdutoController.java`, precisamos das seguintes importações:

```java
import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.text.SimpleDateFormat;
import java.util.Date;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPCell;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;
```

Cada classe possui uma responsabilidade:

| Classe | Finalidade |
|---|---|
| `Desktop` | Permite abrir arquivos utilizando os programas padrão do sistema. |
| `File` | Representa um arquivo no computador. |
| `FileOutputStream` | Permite gravar dados em um arquivo. |
| `Connection` | Representa a conexão com o banco de dados. |
| `PreparedStatement` | Executa comandos SQL preparados. |
| `ResultSet` | Armazena os resultados de uma consulta SQL. |
| `SimpleDateFormat` | Formata datas e horários. |
| `Date` | Representa uma data e horário. |
| `Document` | Representa o documento PDF. |
| `Element` | Fornece constantes de alinhamento e outras propriedades. |
| `Font` | Define a fonte, o tamanho e o estilo do texto. |
| `Paragraph` | Representa um parágrafo no PDF. |
| `PdfPCell` | Representa uma célula da tabela PDF. |
| `PdfPTable` | Cria uma tabela dentro do PDF. |
| `PdfWriter` | Escreve o documento no arquivo PDF. |

### Código completo do método

Adicione o método dentro da classe `ProdutoController`:

```java
//====================================
// GERAR RELATÓRIO DE PRODUTOS - PDF
//====================================
public void gerarRelatorioProdutos() {
    Document document = new Document();

    try {
        // CRIAR O ARQUIVO PDF
        PdfWriter.getInstance(document, new FileOutputStream("produtos.pdf"));
        document.open();

        // TÍTULO CENTRALIZADO E EM NEGRITO
        Font fonteTitulo = new Font(Font.HELVETICA, 16, Font.BOLD);
        Paragraph titulo = new Paragraph("RELATÓRIO DE PRODUTOS", fonteTitulo);
        titulo.setAlignment(Element.ALIGN_CENTER);
        document.add(titulo);

        // DATA E HORA DE EMISSÃO CENTRALIZADA
        SimpleDateFormat formatador = new SimpleDateFormat("dd/MM/yyyy HH:mm");
        Paragraph dataEmissao = new Paragraph(
            "Data de emissão: " + formatador.format(new Date())
        );
        dataEmissao.setAlignment(Element.ALIGN_CENTER);
        document.add(dataEmissao);

        // ESPAÇO ANTES DA TABELA
        document.add(new Paragraph(" "));

        // CRIAR TABELA (4 COLUNAS)
        PdfPTable tabela = new PdfPTable(4);
        tabela.setWidthPercentage(100);

        // CABEÇALHO DA TABELA
        PdfPCell col1 = new PdfPCell(new Paragraph("Produto"));
        PdfPCell col2 = new PdfPCell(new Paragraph("Categoria"));
        PdfPCell col3 = new PdfPCell(new Paragraph("Preço Venda"));
        PdfPCell col4 = new PdfPCell(new Paragraph("Quantidade"));

        tabela.addCell(col1);
        tabela.addCell(col2);
        tabela.addCell(col3);
        tabela.addCell(col4);

        // CONSULTA AO BANCO DE DADOS
        String sql = """
            select descricao, categoria, precoVenda, quantidade
            from produtos
            order by descricao
            """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();

        int total = 0;

        while (rs.next()) {
            tabela.addCell(rs.getString("descricao"));
            tabela.addCell(rs.getString("categoria"));
            tabela.addCell(rs.getString("precoVenda"));
            tabela.addCell(rs.getString("quantidade"));
            total++;
        }

        document.add(tabela);

        // ESPAÇO APÓS A TABELA
        document.add(new Paragraph(" "));

        // TOTAL DE PRODUTOS ALINHADO À DIREITA
        Font fonteTotal = new Font(Font.HELVETICA, 12, Font.BOLD);
        Paragraph rodape = new Paragraph("Total de produtos: " + total, fonteTotal);
        rodape.setAlignment(Element.ALIGN_RIGHT);
        document.add(rodape);

        rs.close();
        stmt.close();
        con.close();

    } catch (Exception e) {
        System.out.println("Erro ao gerar relatório: " + e);
    } finally {
        document.close();
    }

    // ABRIR O PDF NO LEITOR PADRÃO DO SISTEMA
    try {
        Desktop.getDesktop().open(new File("produtos.pdf"));
    } catch (Exception e) {
        System.out.println("Erro ao abrir o relatório: " + e);
    }
}
```

---

**Entendendo o funcionamento do relatório**

Vamos separar o método em etapas para entender como o PDF é construído.

## Criando o documento PDF

```java
Document document = new Document();
```

Cria um objeto `Document`, que representa o documento PDF que será montado.

```java
PdfWriter.getInstance(document, new FileOutputStream("produtos.pdf"));
document.open();
```

- `FileOutputStream("produtos.pdf")`: cria ou abre o arquivo para gravação.
- `PdfWriter.getInstance()`: associa o documento ao arquivo de saída.
- `document.open()`: abre o documento para receber conteúdo.

O arquivo será chamado `produtos.pdf`.

**Observação importante:** como o caminho não foi especificado, o arquivo será criado no diretório de trabalho atual da aplicação, que normalmente é a pasta do projeto quando executado pelo Eclipse.

**Criando o título**

```java
Font fonteTitulo = new Font(Font.HELVETICA, 16, Font.BOLD);
```

Define a formatação do título:

- `Font.HELVETICA`: tipo de fonte.
- `16`: tamanho da fonte.
- `Font.BOLD`: texto em negrito.

```java
Paragraph titulo = new Paragraph("RELATÓRIO DE PRODUTOS", fonteTitulo);
titulo.setAlignment(Element.ALIGN_CENTER);
document.add(titulo);
```

Cria um parágrafo com o título, centraliza e adiciona ao documento.

**Inserindo a data e o horário**

```java
SimpleDateFormat formatador = new SimpleDateFormat("dd/MM/yyyy HH:mm");
```

Define como a data e o horário serão apresentados.

| Símbolo | Significado |
|---|---|
| `dd` | Dia |
| `MM` | Mês |
| `yyyy` | Ano com quatro dígitos |
| `HH` | Hora no formato de 24 horas |
| `mm` | Minutos |

```java
formatador.format(new Date())
```

Obtém a data e o horário atuais e aplica a formatação definida.

Exemplo:

`25/11/2026 16:23`

A data e o horário são inseridos em um parágrafo centralizado.

**Criando a tabela**

```java
PdfPTable tabela = new PdfPTable(4);
tabela.setWidthPercentage(100);
```

- `PdfPTable(4)`: cria uma tabela com quatro colunas.
- `setWidthPercentage(100)`: faz a tabela ocupar 100% da largura disponível da página.

As quatro colunas serão:

1. Produto.
2. Categoria.
3. Preço Venda.
4. Quantidade.

Cada coluna é criada com `PdfPCell`, que representa uma célula da tabela.

```java
PdfPCell col1 = new PdfPCell(new Paragraph("Produto"));
```

Nesse exemplo, criamos uma célula contendo o texto `"Produto"`.

Depois, usamos:

```java
tabela.addCell(col1);
```

Para adicionar essa célula à tabela.

O mesmo procedimento é repetido para as outras três colunas.

**Consultando os produtos no banco de dados**

```java
String sql = """
    select descricao, categoria, precoVenda, quantidade
    from produtos
    order by descricao
    """;
```

Essa consulta SQL seleciona quatro informações da tabela `produtos`:

| Campo | Informação |
|---|---|
| `descricao` | Nome ou descrição do produto. |
| `categoria` | Categoria do produto. |
| `precoVenda` | Preço de venda. |
| `quantidade` | Quantidade disponível. |

O comando:

```sql
order by descricao
```

Organiza os produtos em ordem alfabética crescente pela descrição.

Em seguida:

```java
Connection con = database.conectar();
PreparedStatement stmt = con.prepareStatement(sql);
ResultSet rs = stmt.executeQuery();
```

Estabelece a conexão, prepara a consulta e executa o SELECT.

O resultado fica armazenado no objeto `ResultSet`.

**Percorrendo os resultados**

```java
int total = 0;

while (rs.next()) {
    tabela.addCell(rs.getString("descricao"));
    tabela.addCell(rs.getString("categoria"));
    tabela.addCell(rs.getString("precoVenda"));
    tabela.addCell(rs.getString("quantidade"));
    total++;
}
```

O `while` percorre os registros retornados pelo banco de dados.

O método `rs.next()` avança para o próximo registro. Enquanto houver registros, o bloco será executado.

Em cada repetição:

- `rs.getString("descricao")`: obtém a descrição do produto.
- `rs.getString("categoria")`: obtém a categoria.
- `rs.getString("precoVenda")`: obtém o preço de venda.
- `rs.getString("quantidade")`: obtém a quantidade.

Cada informação é adicionada à tabela PDF.

A variável `total` começa em zero e é incrementada em uma unidade para cada produto encontrado.

**Atenção:** o total representa a quantidade de registros de produtos cadastrados, e não a soma das unidades existentes no estoque.

**Inserindo a tabela no documento**

```java
document.add(tabela);
```

Adiciona a tabela preenchida ao documento PDF.

Até esse momento, o documento já contém o título, a data de emissão e a tabela de produtos.

**Criando o rodapé**

```java
Font fonteTotal = new Font(Font.HELVETICA, 12, Font.BOLD);
```

Define uma fonte tamanho 12 e em negrito.

```java
Paragraph rodape = new Paragraph("Total de produtos: " + total, fonteTotal);
rodape.setAlignment(Element.ALIGN_RIGHT);
document.add(rodape);
```

Cria um parágrafo informando a quantidade de produtos encontrados e alinha o texto à direita.

Exemplo:

`Total de produtos: 15`

**Fechando os recursos**

```java
rs.close();
stmt.close();
con.close();
```

Fecha os recursos utilizados na consulta ao banco de dados:

- `ResultSet`: libera o resultado da consulta.
- `PreparedStatement`: libera o comando preparado.
- `Connection`: encerra a conexão com o banco.

Já o comando:

```java
document.close();
```

Finaliza o documento PDF e grava seu conteúdo.

Ele está dentro do `finally`, que é executado mesmo quando ocorre uma exceção durante o processamento.

**Abrindo o arquivo PDF**

```java
Desktop.getDesktop().open(new File("produtos.pdf"));
```

Utiliza a classe `Desktop` para abrir o arquivo no programa padrão do sistema operacional para leitura de PDFs.

Por exemplo, o Windows pode abrir o arquivo no navegador ou em um leitor de PDF instalado.

---

**Testando os botões**

Agora vamos testar as duas funcionalidades diretamente na aplicação.

**Teste do botão Limpar**

1. Execute o projeto.
2. Abra a tela de produtos.
3. Preencha alguns campos com informações.
4. Clique no botão Limpar.
5. Verifique se todos os campos foram apagados.
6. Confira se o campo de código de barras recebeu o foco.
7. Verifique se Adicionar ficou habilitado e Editar e Deletar ficaram desabilitados.

<badge color="success">Resultado esperado</badge>

A tela deve retornar ao estado inicial, pronta para cadastrar outro produto.

**Teste do botão Gerar Relatório**

Antes do teste, certifique-se de que existem produtos cadastrados na tabela `produtos`.

1. Execute o projeto.
2. Abra a tela de produtos.
3. Clique no botão Gerar Relatório.
4. Aguarde a criação do arquivo.
5. Verifique se o leitor padrão de PDF foi aberto.
6. Confira as informações exibidas no relatório.

<badge color="success">Resultado esperado</badge>

O arquivo `produtos.pdf` deve apresentar:

- Título centralizado.
- Data e horário de emissão.
- Tabela com quatro colunas.
- Produtos organizados em ordem alfabética.
- Total de registros listados.

**Conferindo o PDF**

O relatório deverá apresentar uma estrutura semelhante a esta:

| Produto | Categoria | Preço Venda | Quantidade |
|---|---|---:|---:|
| Arroz 5kg | Alimentos | 28.90 | 20 |
| Café 500g | Alimentos | 18.50 | 15 |
| Detergente | Limpeza | 3.50 | 30 |

<text color="secondary" size="xs">Dados ilustrativos para demonstrar a aparência do relatório.</text>

**Observação:** se o PDF não abrir, verifique primeiro se ele foi criado no diretório de trabalho da aplicação. Também confira se existe um leitor de PDF associado ao sistema.

---

## Observações técnicas importantes

O código apresentado segue a lógica da aula. Existem alguns pontos que merecem atenção para evitar problemas durante a execução.

**Nome do método**

Na instrução inicial da aula aparece:

```java
controllerProduto.gerarRelatorioProduto();
```

Mas o método efetivamente declarado no controller é:

```java
public void gerarRelatorioProdutos()
```

A chamada correta é a que utiliza `Produtos`, no plural:

```java
controllerProduto.gerarRelatorioProdutos();
```

Os nomes precisam ser exatamente iguais para o Java localizar o método.

**Verificação da conexão com o banco**

O método utiliza:

```java
Connection con = database.conectar();
```

Se a conexão falhar e retornar `null`, a próxima instrução poderá gerar uma `NullPointerException`.

Em uma versão mais robusta, é importante verificar se a conexão foi estabelecida antes de executar a consulta.

**Fechamento dos recursos**

O código da aula fecha os recursos manualmente. Uma boa prática é utilizar `try-with-resources`, que fecha automaticamente conexões, comandos e resultados, inclusive quando ocorre uma exceção.

Isso será especialmente útil quando o projeto crescer.

**Abertura do PDF mesmo quando ocorre erro**

No código atual, a tentativa de abrir `produtos.pdf` acontece depois do bloco de geração, mesmo que tenha ocorrido uma falha.

Isso pode fazer o programa tentar abrir um PDF antigo ou inexistente.

Em uma implementação mais segura, a abertura deve acontecer somente depois que a geração do arquivo for concluída com sucesso.

**Sobrescrita do arquivo**

O nome utilizado é sempre:

```java
produtos.pdf
```

Portanto, cada nova geração substitui o relatório anterior, caso o arquivo já exista.

Se futuramente quisermos guardar o histórico dos relatórios, poderemos incluir a data e o horário no nome do arquivo.

---

# Resumo do funcionamento

| Botão | Método executado | Responsabilidade |
|---|---|---|
| Limpar | `limparCampos()` | Limpa os campos e redefine os botões. |
| Gerar Relatório | `gerarRelatorioProdutos()` | Consulta os produtos, cria o PDF e abre o arquivo. |

**Relação com o CRUD**

O módulo de produtos agora possui as operações fundamentais do CRUD:

| Operação | Método | Função |
|---|---|---|
| Create | `adicionar()` | Cadastrar produto. |
| Read | `buscarCodigoBarras()` / `buscarProduto()` | Consultar produto. |
| Update | `editar()` | Atualizar produto. |
| Delete | `deletar()` | Excluir produto. |

O relatório é uma funcionalidade adicional de consulta e apresentação dos dados, enquanto o botão Limpar é uma funcionalidade de apoio à utilização do formulário.

---

**Resumo Relâmpago**

1. `btnLimpar` é o botão responsável por limpar os campos do formulário.
2. Seu evento executa o método `limparCampos()`.
3. O método apaga os dados e redefine o estado dos botões.
4. `btnRelatorio` é o botão responsável por gerar o relatório de produtos.
5. Seu evento chama `controllerProduto.gerarRelatorioProdutos()`.
6. A biblioteca OpenPDF permite criar documentos PDF pelo Java.
7. `PdfPTable` cria tabelas e `PdfPCell` representa suas células.
8. `ResultSet` permite percorrer os registros retornados pelo MySQL.
9. `SimpleDateFormat` formata a data e o horário de emissão.
10. `Desktop.getDesktop().open()` abre o PDF no programa padrão do sistema.

---

# BL-PDV — Dashboard, Indicadores de Estoque e Botão Sair

## Criação do Dashboard na tela principal

Nesta etapa do projeto BL-PDV, vamos adicionar um **Dashboard** à tela principal (`Main.java`). Ele exibirá indicadores importantes sobre os produtos cadastrados no banco de dados.

O Dashboard terá três cards:

1. **Produtos:** quantidade total de produtos cadastrados.
2. **Estoque baixo:** quantidade de produtos cuja quantidade está abaixo ou igual ao estoque mínimo, desde que ainda exista alguma unidade.
3. **Sem estoque:** quantidade de produtos cuja quantidade é igual a zero.

Esses indicadores serão consultados diretamente no MySQL e apresentados na interface usando componentes Swing.

## Criando o primeiro card — Produtos

No Eclipse, abra `Main.java` e acesse a aba **Design**.

1. Arraste um `JPanel` para a área branca da janela.
2. Desenhe um painel retangular para representar o card.
3. Na propriedade `variable`, coloque `panelCard1`.
4. Na propriedade `layout`, selecione `absolute`.
5. Dentro do painel, adicione os seguintes componentes:

| Componente | Configuração |
|---|---|
| `JLabel` | Ícone de produto, tamanho 32 × 32 e texto vazio |
| `JLabel` | Texto `Produtos`, com fonte Arial e tamanho adequado |
| `JLabel` | Texto inicial `0`, fonte Arial tamanho 24 e variável `lblDashQuantidade` |
| `JLabel` | Texto `Total de produtos cadastrados` |

No campo que exibirá o número, clique em **Convert field to local** para transformá-lo em um atributo da classe. Assim, será possível alterar seu texto pelo código Java.

**Por que usar uma variável no JLabel?**

Porque o número exibido não será fixo. Ele será atualizado conforme a quantidade de produtos existente no banco de dados.

## Criando o segundo card — Estoque baixo

Copie o primeiro `JPanel` e cole uma segunda versão ao lado dele.

Altere os elementos para representar os produtos que precisam de reposição:

- Título: `Estoque baixo`.
- Ícone: alerta.
- Cor dos textos: amarelo ou outra cor de destaque.
- Número inicial: `0`.
- Descrição: `Produtos com estoque abaixo do mínimo`.

No JLabel que apresenta o número:

1. Clique em **Convert field to local**.
2. Defina a variável como `lblDashRepor`.

## Criando o terceiro card — Sem estoque

Copie novamente o painel e coloque-o ao lado do segundo.

Configure os componentes:

- Título: `Sem Estoque`.
- Ícone: estoque zerado.
- Cor dos textos: vermelho.
- Número inicial: `0`.
- Descrição: `Produtos sem estoque`.

No JLabel que apresenta o número:

1. Clique em **Convert field to local**.
2. Defina a variável como `lblDashZerado`.

**Resultado esperado**

A tela principal terá três indicadores visuais, cada um apresentando uma informação diferente sobre o estoque.

---

# Criando o objeto ProdutoController na classe Main

Para consultar os dados do banco de dados, a classe `Main` precisa utilizar os métodos da classe `ProdutoController`.

No início da classe `Main`, junto aos atributos, declare:

```java
ProdutoController controllerProduto = new ProdutoController();
```

**Entendendo o código:**

- `ProdutoController`: tipo da variável, correspondente à classe responsável pelas operações relacionadas aos produtos.
- `controllerProduto`: nome do objeto que será utilizado para acessar os métodos da classe.
- `new ProdutoController()`: cria uma nova instância da classe.

Com esse objeto, a tela principal poderá chamar métodos como:

```java
controllerProduto.contarProdutos();
controllerProduto.contarEstoqueBaixo();
controllerProduto.contarEstoqueZerado();
```

**Importante:** o nome correto da palavra-chave Java é `new`, sempre em letras minúsculas. Java diferencia letras maiúsculas de minúsculas (*case-sensitive*).

---

# Criando o método atualizarDashboard()

Ainda na classe `Main.java`, localize o construtor `Main()`.

Depois da chamada ao método `atualizarData();`, adicione:

```java
atualizarDashboard();
```

Essa chamada executará o método responsável por atualizar os números dos três cards.

Agora, antes da última chave `}` da classe `Main`, crie o método:

```java
// MÉTODO PARA ATUALIZAR O DASHBOARD
private void atualizarDashboard() {

    // CARD QUANTIDADE DE PRODUTOS
    int totalProdutos = controllerProduto.contarProdutos();
    lblDashQuantidade.setText(String.valueOf(totalProdutos));

    // CARD QUANTIDADE DE PRODUTOS - ESTOQUE BAIXO
    int estoqueBaixo = controllerProduto.contarEstoqueBaixo();
    lblDashRepor.setText(String.valueOf(estoqueBaixo));

    // CARD QUANTIDADE DE PRODUTOS - ESTOQUE ZERADO
    int estoqueZerado = controllerProduto.contarEstoqueZerado();
    lblDashZerado.setText(String.valueOf(estoqueZerado));
}
```

**Entendendo o método**

**Primeiro indicador:**

```java
int totalProdutos = controllerProduto.contarProdutos();
lblDashQuantidade.setText(String.valueOf(totalProdutos));
```

1. `int totalProdutos`: cria uma variável inteira para armazenar a quantidade total de produtos.
2. `controllerProduto.contarProdutos()`: chama o método do controller que consulta o banco de dados.
3. `lblDashQuantidade.setText(...)`: altera o texto do JLabel.
4. `String.valueOf(totalProdutos)`: converte o número inteiro em uma String, pois o método `setText()` recebe texto.

**Segundo indicador:**

```java
int estoqueBaixo = controllerProduto.contarEstoqueBaixo();
lblDashRepor.setText(String.valueOf(estoqueBaixo));
```

Consulta quantos produtos estão com estoque baixo e apresenta o resultado no card correspondente.

**Terceiro indicador:**

```java
int estoqueZerado = controllerProduto.contarEstoqueZerado();
lblDashZerado.setText(String.valueOf(estoqueZerado));
```

Consulta quantos produtos estão sem nenhuma unidade disponível e apresenta o resultado no terceiro card.

## O que significa private?

A palavra-chave `private` determina que o método só pode ser acessado diretamente de dentro da própria classe.

Nesse caso, `atualizarDashboard()` é um método interno da classe `Main`, utilizado para atualizar os componentes da interface.

---

## Criando os métodos de consulta na ProdutoController

Agora vamos acessar `ProdutoController.java`.

No final da classe, antes da última chave `}`, serão adicionados três métodos responsáveis por consultar as quantidades no banco de dados.

Esses métodos utilizam SQL e JDBC para executar as consultas.

## Primeiro método — Contar todos os produtos

Adicione:

```java
// CARD QUANTIDADE TOTAL DE PRODUTOS
public int contarProdutos() {
    try {
        String sql = """
            SELECT COUNT(*) AS total
            FROM produtos
        """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();

        int total = 0;

        if (rs.next()) {
            total = rs.getInt("total");
        }

        rs.close();
        stmt.close();
        con.close();

        return total;

    } catch (Exception e) {
        System.out.println("Erro ao contar produtos: " + e);
        return 0;
    }
}
```

**Entendendo a consulta SQL:**

```sql
SELECT COUNT(*) AS total
FROM produtos;
```

- `SELECT`: indica que será realizada uma consulta.
- `COUNT(*)`: conta quantas linhas existem no resultado.
- `AS total`: define o nome `total` para a coluna retornada.
- `FROM produtos`: informa que a consulta será realizada na tabela `produtos`.

O resultado será a quantidade total de registros da tabela.

**Entendendo o Java:**

```java
Connection con = database.conectar();
```

Cria uma conexão com o banco de dados utilizando a classe `Database`.

```java
PreparedStatement stmt = con.prepareStatement(sql);
```

Prepara a instrução SQL para execução.

```java
ResultSet rs = stmt.executeQuery();
```

Executa a consulta e armazena o resultado em um objeto `ResultSet`.

```java
int total = 0;
```

Cria uma variável inteira que começa com o valor zero.

```java
if (rs.next()) {
    total = rs.getInt("total");
}
```

- `rs.next()`: posiciona o cursor no primeiro resultado disponível.
- `rs.getInt("total")`: recupera o valor inteiro da coluna chamada `total`.

```java
return total;
```

Retorna a quantidade encontrada para quem chamou o método.

Se ocorrer algum erro, o `catch` apresenta a mensagem no console e retorna `0`.

**Observação importante:** como `COUNT(*)` retorna uma linha mesmo quando não existem produtos, o resultado será zero quando a tabela estiver vazia.

## Segundo método — Contar produtos com estoque baixo

Adicione:

```java
// CARD QUANTIDADE DE PRODUTOS - ESTOQUE BAIXO
public int contarEstoqueBaixo() {
    try {
        String sql = """
            SELECT COUNT(*) AS total
            FROM produtos
            WHERE quantidade <= estoqueMinimo
            AND quantidade != 0
        """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();

        int total = 0;

        if (rs.next()) {
            total = rs.getInt("total");
        }

        rs.close();
        stmt.close();
        con.close();

        return total;

    } catch (Exception e) {
        System.out.println("Erro ao contar produtos: " + e);
        return 0;
    }
}
```

**Entendendo a consulta SQL:**

```sql
SELECT COUNT(*) AS total
FROM produtos
WHERE quantidade <= estoqueMinimo
AND quantidade != 0;
```

Essa consulta conta os produtos que precisam de reposição.

- `WHERE`: estabelece uma condição para selecionar os registros.
- `quantidade <= estoqueMinimo`: seleciona produtos cuja quantidade atual é menor ou igual ao estoque mínimo.
- `AND`: exige que outra condição também seja verdadeira.
- `quantidade != 0`: exclui os produtos que estão completamente sem estoque.

**Exemplo prático:**

| Produto | Quantidade | Estoque mínimo | Resultado |
|---|---:|---:|---|
| Teclado | 3 | 5 | Estoque baixo |
| Mouse | 10 | 5 | Estoque normal |
| Monitor | 5 | 5 | Estoque baixo |
| Headset | 0 | 5 | Sem estoque |

Nesse exemplo, o método retornaria `2`, pois dois produtos possuem estoque maior que zero e quantidade menor ou igual ao mínimo.

**Por que utilizar `AND quantidade != 0`?**

Porque os produtos com quantidade zero devem aparecer somente no indicador de estoque zerado, evitando que sejam contabilizados também no card de estoque baixo.

## Terceiro método — Contar produtos sem estoque

Adicione:

```java
// CARD QUANTIDADE DE PRODUTOS - ESTOQUE ZERADO
public int contarEstoqueZerado() {
    try {
        String sql = """
            SELECT COUNT(*) AS total
            FROM produtos
            WHERE quantidade = 0
        """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();

        int total = 0;

        if (rs.next()) {
            total = rs.getInt("total");
        }

        rs.close();
        stmt.close();
        con.close();

        return total;

    } catch (Exception e) {
        System.out.println("Erro ao contar produtos: " + e);
        return 0;
    }
}
```

**Entendendo a consulta SQL:**

```sql
SELECT COUNT(*) AS total
FROM produtos
WHERE quantidade = 0;
```

A consulta conta todos os registros da tabela `produtos` cuja coluna `quantidade` possui exatamente o valor `0`.

O resultado será utilizado no card `Sem Estoque`.

# Diferença entre os três métodos

| Método | O que conta |
|---|---|
| `contarProdutos()` | Todos os produtos cadastrados |
| `contarEstoqueBaixo()` | Produtos com quantidade menor ou igual ao mínimo, mas diferente de zero |
| `contarEstoqueZerado()` | Produtos cuja quantidade é igual a zero |

Os três métodos retornam um valor do tipo `int`, que será apresentado nos respectivos JLabels.

---

# Criando o botão Sair

Agora vamos adicionar à interface um botão para encerrar o sistema.

No Eclipse, abra `Main.java` e acesse a aba **Design**.

## Configurando o botão

1. Copie o botão `Produtos` e cole uma nova versão na área desejada do painel lateral.
2. Altere o texto para `Sair`.
3. Na propriedade `toolTipText`, escreva `Sair`.
4. Coloque um ícone de saída.
5. Na propriedade `variable`, defina `btnSair`.
6. Clique em **Convert field to local** para disponibilizar o componente como variável local, conforme a configuração utilizada na aula.

## Programando o evento do botão

Dê dois cliques no botão `Sair` para abrir o evento `actionPerformed`.

Adicione:

```java
int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja realmente sair do sistema?",
    "Confirmar saída",
    JOptionPane.YES_NO_OPTION
);

System.out.println(resposta);

if (resposta == JOptionPane.YES_OPTION) {
    System.exit(0);
}
```

Também será necessário importar a classe `JOptionPane` no início do arquivo:

```java
import javax.swing.JOptionPane;
```

**Entendendo o código**

**Exibindo a confirmação:**

```java
int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja realmente sair do sistema?",
    "Confirmar saída",
    JOptionPane.YES_NO_OPTION
);
```

O método `showConfirmDialog()` apresenta uma janela de confirmação ao usuário.

Seus parâmetros são:

| Parâmetro | Função |
|---|---|
| `null` | Não define uma janela específica como referência para posicionamento |
| `"Deseja realmente sair do sistema?"` | Mensagem apresentada |
| `"Confirmar saída"` | Título da janela |
| `JOptionPane.YES_NO_OPTION` | Exibe as opções Sim e Não |

O resultado da escolha é armazenado na variável `resposta`.

**Verificando a escolha:**

```java
if (resposta == JOptionPane.YES_OPTION) {
    System.exit(0);
}
```

- `if`: verifica se uma condição é verdadeira.
- `JOptionPane.YES_OPTION`: representa a opção Sim.
- `System.exit(0)`: encerra a execução da aplicação.

Se o usuário selecionar **Sim**, o programa será encerrado.

Se selecionar **Não**, a condição será falsa e a aplicação continuará aberta.

**Observação:** o valor `0` também representa a opção Sim nesse diálogo, mas utilizar `JOptionPane.YES_OPTION` deixa o código mais claro e evita depender de um número fixo.

---

## Conceitos importantes desta aula

**Dashboard**

Um Dashboard é uma área visual que apresenta informações importantes de um sistema por meio de indicadores, gráficos, tabelas ou cards.

No BL-PDV, ele permite visualizar rapidamente a situação do estoque sem precisar abrir a tela de produtos.

**JLabel e setText()**

O `JLabel` é um componente Swing utilizado para apresentar textos ou imagens na interface.

O método:

```java
lblDashQuantidade.setText("10");
```

Altera o texto exibido pelo componente.

Como os valores retornados pelo controller são inteiros, utilizamos:

```java
String.valueOf(totalProdutos);
```

para convertê-los em texto.

**COUNT(*) no SQL**

A função `COUNT(*)` retorna a quantidade de registros encontrados em uma consulta.

Exemplo:

```sql
SELECT COUNT(*)
FROM produtos;
```

Se a tabela possuir 15 registros, o resultado será `15`.

Quando combinada com `WHERE`, a função conta somente os registros que atendem à condição.

**ResultSet**

O `ResultSet` representa os dados retornados por uma consulta SQL executada pelo JDBC.

Exemplo:

```java
ResultSet rs = stmt.executeQuery();
```

Para acessar os registros, utilizamos:

```java
rs.next();
```

E para recuperar os valores:

```java
rs.getInt("total");
rs.getString("descricao");
rs.getDouble("precoVenda");
```

Cada método recupera o conteúdo da coluna indicada, convertendo-o para o tipo correspondente.

**JOptionPane**

`JOptionPane` é uma classe do Swing que permite apresentar janelas de diálogo, como mensagens informativas, alertas, erros e confirmações.

Neste projeto, foi utilizado `showConfirmDialog()` para confirmar a saída do sistema.

**System.exit()**

O comando:

```java
System.exit(0);
```

encerra a aplicação Java.

O número `0` indica encerramento normal. Outros valores podem ser utilizados para indicar situações de encerramento diferentes.

---


**4. Criação do objeto ProdutoController**

O correto é:

```java
ProdutoController controllerProduto = new ProdutoController();
```

Em Java, `new` deve ser escrito com letras minúsculas.

**5. Encerramento do programa**

É preferível utilizar:

```java
if (resposta == JOptionPane.YES_OPTION)
```

em vez de comparar diretamente com `0`, pois o código fica mais legível.

**Boa prática — Fechamento das conexões**

Nos exemplos da aula, os objetos `ResultSet`, `PreparedStatement` e `Connection` são fechados manualmente:

```java
rs.close();
stmt.close();
con.close();
```

Isso é importante porque libera recursos utilizados pelo banco de dados.

Em projetos mais robustos, é recomendável utilizar `try-with-resources`, que fecha esses recursos automaticamente, inclusive quando ocorre uma exceção.

---

**Testando o funcionamento do Dashboard**

Depois de concluir as alterações, execute o projeto BL-PDV.

Faça os seguintes testes:

1. Verifique se a tela principal abre normalmente.
2. Confira se o indicador de produtos apresenta a quantidade total cadastrada.
3. Cadastre produtos com quantidades diferentes.
4. Configure alguns produtos com quantidade abaixo ou igual ao estoque mínimo.
5. Cadastre ou altere um produto para quantidade zero.
6. Execute novamente a aplicação e confira os três indicadores.
7. Clique no botão `Sair`.
8. Selecione `Não` e confira se o sistema continua aberto.
9. Clique novamente em `Sair` e selecione `Sim` para encerrar a aplicação.

**Observação sobre a atualização:** neste código, `atualizarDashboard()` é chamado durante a inicialização da tela principal. Portanto, os números são consultados quando o sistema abre. Se os produtos forem alterados enquanto a aplicação estiver aberta, será necessário chamar esse método novamente para atualizar os cards.

---

**Resumo Relâmpago**

1. O Dashboard apresenta informações importantes do sistema por meio de indicadores visuais.
2. O BL-PDV possui três cards: produtos cadastrados, estoque baixo e estoque zerado.
3. Os componentes `JLabel` exibem os números consultados no banco de dados.
4. O objeto `ProdutoController` permite acessar os métodos responsáveis pelas consultas.
5. O método `atualizarDashboard()` atualiza os valores apresentados nos três cards.
6. A função SQL `COUNT(*)` conta a quantidade de registros encontrados.
7. A cláusula `WHERE` filtra os registros de acordo com as condições estabelecidas.
8. O `ResultSet` permite recuperar os resultados retornados pelas consultas JDBC.
9. O `JOptionPane.showConfirmDialog()` apresenta uma janela para confirmar a saída.
10. O comando `System.exit(0)` encerra a aplicação Java quando o usuário confirma a saída.

---

# BL-PDV — Cadastro de Clientes (Última Etapa do Projeto)

**Objetivo da etapa**

Nesta última etapa do projeto **BL-PDV**, será desenvolvida a janela de cadastro de clientes, utilizando como referência a janela de fornecedores (`frmFornecedor`).

A ideia é reaproveitar a estrutura e a lógica já utilizadas no cadastro de fornecedores, adaptando os campos, comandos SQL e métodos para trabalhar com os dados dos clientes.

Com essa implementação, o sistema passa a ter mais uma funcionalidade de gerenciamento de cadastros.

**Funcionalidades da janela de clientes**

A janela permitirá:

- **Adicionar:** cadastrar um novo cliente no banco de dados.
- **Buscar:** localizar um cliente pelo nome.
- **Editar:** alterar os dados de um cliente já cadastrado.
- **Excluir:** remover um cliente do banco de dados.
- **Limpar campos:** apagar as informações preenchidas na tela.
- **Acessar site:** abrir o endereço informado no navegador.
- **Gerar relatório:** criar um arquivo PDF com os clientes cadastrados.

## Arquivos criados no Eclipse

Foram criados três arquivos principais:

| Arquivo | Pacote | Responsabilidade |
|---|---|---|
| `frmCliente.java` | `view` | Interface gráfica e interação com o usuário |
| `Cliente.java` | `model` | Representação dos dados de um cliente |
| `ClienteController.java` | `controller` | Operações com o banco de dados e geração do PDF |

Também foi necessário adicionar o comando SQL para criar a tabela `clientes` no banco de dados.

---

## Criando a tabela clientes no MySQL Workbench

Antes de utilizar a janela no Eclipse, é necessário criar a tabela responsável por armazenar os dados dos clientes.

No MySQL Workbench, execute o seguinte comando:

```sql
CREATE TABLE clientes (
    idCliente INT AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    fone VARCHAR(20) NOT NULL,
    email VARCHAR(50),
    site VARCHAR(100),
    PRIMARY KEY (idCliente)
) DEFAULT CHARSET = utf8;
```

**Entendendo a estrutura da tabela**

| Campo | Tipo | Função |
|---|---|---|
| `idCliente` | `INT AUTO_INCREMENT` | Identificador único gerado automaticamente |
| `nome` | `VARCHAR(50)` | Armazena o nome do cliente |
| `fone` | `VARCHAR(20)` | Armazena o telefone |
| `email` | `VARCHAR(50)` | Armazena o e-mail |
| `site` | `VARCHAR(100)` | Armazena o endereço do site |

**Explicação dos principais comandos:**

- `CREATE TABLE clientes`: cria uma tabela chamada `clientes`.
- `INT`: define um campo que armazena números inteiros.
- `AUTO_INCREMENT`: gera automaticamente um novo número para cada cliente cadastrado.
- `VARCHAR(n)`: define um campo de texto com limite de caracteres.
- `NOT NULL`: determina que o campo é obrigatório.
- `PRIMARY KEY`: define a chave primária, que identifica cada registro.
- `DEFAULT CHARSET = utf8`: define o conjunto de caracteres utilizado pela tabela.

**Observação importante:** os campos `email` e `site` não possuem `NOT NULL`. Portanto, podem ficar sem preenchimento no banco de dados. Já `nome` e `fone` são obrigatórios.

---

## Classe Main.java — Acesso à janela de clientes

A classe `Main.java`, localizada no pacote `view`, representa a janela principal do BL-PDV.

Nela, foi adicionado um botão chamado `btnClientes`, responsável por abrir a janela de cadastro de clientes.

**Código do botão Clientes**

```java
JButton btnClientes = new JButton("Clientes");

btnClientes.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        frmCliente cliente = new frmCliente();
        cliente.setVisible(true);
    }
});

btnClientes.setHorizontalAlignment(SwingConstants.LEFT);
btnClientes.setToolTipText("Clientes");
btnClientes.setIconTextGap(12);
btnClientes.setIcon(new ImageIcon(Main.class.getResource("/img/cliente.jpg")));
btnClientes.setForeground(Color.BLACK);
btnClientes.setFont(new Font("Arial", Font.BOLD, 15));
btnClientes.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnClientes.setBorderPainted(false);
btnClientes.setBackground(new Color(123, 104, 238));
btnClientes.setBounds(10, 206, 176, 41);

panelLateral.add(btnClientes);
```

**Entendendo o código**

1. `new JButton("Clientes")`: cria o botão com o texto Clientes.
2. `addActionListener()`: registra um evento para detectar quando o usuário clicar no botão.
3. `actionPerformed()`: executa os comandos definidos para o clique.
4. `new frmCliente()`: cria uma instância da janela de clientes.
5. `setVisible(true)`: torna a janela visível.
6. `setIcon()`: adiciona o ícone localizado em `/img/cliente.jpg`.
7. `setCursor()`: altera o cursor para o formato de mão ao passar sobre o botão.
8. `setBounds()`: define a posição e as dimensões do botão.
9. `panelLateral.add()`: adiciona o botão ao painel lateral da janela principal.

**Resultado:** ao clicar em Clientes no menu lateral do BL-PDV, a janela de cadastro será aberta.

**Outros recursos presentes na Main.java**

Além do botão de clientes, a classe principal também possui:

- Verificação da conexão com o MySQL por meio de `db.testarConexao()`.
- Exibição do status da conexão com o banco de dados.
- Atualização da data do sistema pelo método `atualizarData()`.
- Atualização dos indicadores do Dashboard pelo método `atualizarDashboard()`.
- Botões para acessar fornecedores, produtos, informações sobre o sistema e sair.

O Dashboard utiliza os métodos da classe `ProdutoController` para apresentar a quantidade de produtos cadastrados, produtos com estoque baixo e produtos sem estoque.

---

### Classe Cliente.java — Modelo de dados

A classe `Cliente.java`, localizada no pacote `model`, representa os dados de um cliente.

Ela funciona como um modelo que organiza as informações que serão utilizadas pelo restante do sistema.

**Código completo**

```java
package model;

public class Cliente {

    // MODELO DE DADOS DA TABELA CLIENTES

    private int idCliente;
    private String nome;
    private String fone;
    private String email;
    private String site;

    public int getIdCliente() {
        return idCliente;
    }

    public void setIdCliente(int idCliente) {
        this.idCliente = idCliente;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getFone() {
        return fone;
    }

    public void setFone(String fone) {
        this.fone = fone;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getSite() {
        return site;
    }

    public void setSite(String site) {
        this.site = site;
    }
}
```

**Atributos da classe**

Os atributos representam as informações armazenadas na tabela `clientes`.

- `idCliente`: identificador do cliente.
- `nome`: nome do cliente.
- `fone`: telefone do cliente.
- `email`: endereço de e-mail.
- `site`: endereço do site.

Todos os atributos são `private`, ou seja, não podem ser acessados diretamente de outras classes.

Para acessar ou modificar esses valores, são utilizados os métodos Getters e Setters.

**Getters e Setters**

**Getter:** método responsável por retornar o valor de um atributo.

Exemplo:

```java
public String getNome() {
    return nome;
}
```

Esse método devolve o nome armazenado no objeto.

**Setter:** método responsável por alterar o valor de um atributo.

Exemplo:

```java
public void setNome(String nome) {
    this.nome = nome;
}
```

O parâmetro `nome` recebe o valor informado, enquanto `this.nome` representa o atributo da própria classe.

Esse mecanismo faz parte do encapsulamento, um dos princípios da Programação Orientada a Objetos.

**Exemplo de utilização**

```java
Cliente cliente = new Cliente();

cliente.setNome("Bruss Loza");
cliente.setFone("11999999999");
cliente.setEmail("bruss@email.com");
cliente.setSite("https://www.bruss.com.br");

System.out.println(cliente.getNome());
```

Nesse exemplo, criamos um objeto `Cliente`, armazenamos algumas informações nele e depois recuperamos o nome utilizando `getNome()`.

---

## Classe frmCliente.java — Interface gráfica

A classe `frmCliente.java`, localizada no pacote `view`, é responsável pela janela de cadastro e gerenciamento de clientes.

Ela foi desenvolvida utilizando Java Swing, com a biblioteca FlatLaf para personalizar a aparência da interface.

**Estrutura inicial**

```java
package view;

import java.awt.Cursor;
import java.awt.Desktop;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.net.URI;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.ClienteController;
import model.Cliente;
import utils.Validador;
```

Os imports disponibilizam as classes e funcionalidades utilizadas na janela.

| Importação | Finalidade |
|---|---|
| `Cursor` | Altera o formato do cursor |
| `Desktop` | Permite abrir páginas no navegador |
| `Font` | Configura fontes dos componentes |
| `Toolkit` | Acessa recursos do sistema operacional |
| `ActionEvent` | Representa eventos de ação |
| `ActionListener` | Detecta ações, como cliques |
| `URI` | Representa endereços de recursos na internet |
| `ImageIcon` | Carrega imagens e ícones |
| `JButton` | Cria botões |
| `JDialog` | Cria janelas de diálogo |
| `JLabel` | Exibe textos e imagens |
| `JOptionPane` | Exibe mensagens e confirmações |
| `JTextField` | Cria campos de texto |
| `FlatDarkLaf` | Aplica o tema escuro do FlatLaf |
| `ClienteController` | Permite executar operações do cadastro |
| `Cliente` | Permite armazenar os dados do cliente em um objeto |
| `Validador` | Controla o preenchimento dos campos |

**Declaração da classe e dos componentes**

```java
public class frmCliente extends JDialog {

    private static final long serialVersionUID = 1L;

    private JTextField textNomeCli;
    private JTextField textFoneCli;
    private JTextField textEmailCli;
    private JTextField textSiteCli;
    private JTextField textIDCli;

    private JLabel lblIDCli;
    private JLabel lblNomeCli;
    private JLabel lblFoneCli;
    private JLabel lblEmailCli;
    private JLabel lblSiteCli;

    private JButton btnAdicionarCli;
    private JButton btnLimparCli;
    private JButton btnBuscarCli;
    private JButton btnEditarCli;
    private JButton btnAcessar2;
    private JButton btnRelatorioCli;
    private JButton btnDeletarCli;

    private JLabel lblNewLabel;
}
```

A classe herda de `JDialog`, permitindo criar uma janela de diálogo.

Os componentes são declarados como atributos da classe para que possam ser utilizados em diferentes métodos e eventos.

**Campos de texto:**

- `textIDCli`: exibe o identificador do cliente.
- `textNomeCli`: recebe o nome.
- `textFoneCli`: recebe o telefone.
- `textEmailCli`: recebe o e-mail.
- `textSiteCli`: recebe o endereço do site.

**Botões:**

- `btnAdicionarCli`: cadastra um cliente.
- `btnLimparCli`: limpa os campos.
- `btnBuscarCli`: procura um cliente.
- `btnEditarCli`: altera os dados.
- `btnAcessar2`: abre o site informado.
- `btnRelatorioCli`: gera o relatório em PDF.
- `btnDeletarCli`: exclui um cliente.

`serialVersionUID` é um identificador utilizado pelo mecanismo de serialização do Java.

**Método main da janela**

```java
public static void main(String[] args) {

    FlatDarkLaf.setup();

    try {
        frmCliente dialog = new frmCliente();

        dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
        dialog.setVisible(true);

    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Esse método permite executar a janela de clientes individualmente, sem precisar iniciar o sistema inteiro pela classe `Main`.

- `FlatDarkLaf.setup()`: aplica o tema escuro.
- `new frmCliente()`: cria a janela.
- `setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE)`: fecha e libera a janela quando ela é encerrada.
- `setVisible(true)`: exibe a janela.
- `try/catch`: permite capturar e apresentar erros ocorridos durante a inicialização.

**Construtor da janela**

```java
public frmCliente() {

    setModal(true);
    setResizable(false);
    setTitle("Clientes");

    setIconImage(Toolkit.getDefaultToolkit()
        .getImage(frmCliente.class.getResource("/img/cliente.jpg")));

    setBounds(100, 100, 680, 480);
    getContentPane().setLayout(null);

    setLocationRelativeTo(null);

    ClienteController controller = new ClienteController();
    Cliente cliente = new Cliente();
}
```

O construtor configura a janela e prepara os objetos necessários para o funcionamento do cadastro.

**Configurações:**

- `setModal(true)`: impede a interação com a janela principal enquanto a janela de clientes estiver aberta.
- `setResizable(false)`: impede que o usuário altere o tamanho da janela.
- `setTitle("Clientes")`: define o título.
- `setIconImage()`: configura o ícone da janela.
- `setBounds()`: define posição e tamanho.
- `setLayout(null)`: permite posicionar os componentes manualmente.
- `setLocationRelativeTo(null)`: centraliza a janela na tela.

**Criação dos objetos:**

```java
ClienteController controller = new ClienteController();
Cliente cliente = new Cliente();
```

O primeiro objeto permite acessar os métodos da classe `ClienteController`.

O segundo representa o cliente cujos dados serão preenchidos e enviados ao controller.

---

## Campos de identificação e cadastro

A janela possui campos para identificar e preencher os dados do cliente.

**Campo ID**

```java
lblIDCli = new JLabel("ID");
lblIDCli.setFont(new Font("Arial", Font.BOLD, 14));
lblIDCli.setEnabled(false);

textIDCli = new JTextField();
textIDCli.setEnabled(false);
textIDCli.setColumns(10);
textIDCli.setBounds(37, 31, 96, 20);

getContentPane().add(textIDCli);
```

O ID é preenchido automaticamente quando um cliente é localizado.

Por isso, o campo é desabilitado para impedir que o usuário altere manualmente o identificador.

**Campo Nome**

```java
textNomeCli = new JTextField();
textNomeCli.setColumns(10);
textNomeCli.setBounds(56, 110, 281, 33);

getContentPane().add(textNomeCli);

textNomeCli.setDocument(new Validador(50, "texto"));
```

O campo recebe o nome do cliente.

O `Validador` limita o preenchimento a 50 caracteres e utiliza a configuração `"texto"` para aplicar a validação correspondente.

**Campo Telefone**

```java
textFoneCli = new JTextField();
textFoneCli.setColumns(10);
textFoneCli.setBounds(57, 154, 148, 26);

getContentPane().add(textFoneCli);

textFoneCli.setDocument(new Validador(20));
```

Recebe o telefone do cliente e limita a quantidade de caracteres a 20.

**Campo E-mail**

```java
textEmailCli = new JTextField();
textEmailCli.setColumns(10);
textEmailCli.setBounds(57, 191, 281, 26);

getContentPane().add(textEmailCli);

textEmailCli.setDocument(new Validador(50));
```

Recebe o endereço de e-mail, permitindo até 50 caracteres.

**Campo Site**

```java
textSiteCli = new JTextField();
textSiteCli.setColumns(10);
textSiteCli.setBounds(57, 236, 281, 27);

getContentPane().add(textSiteCli);
```

Recebe o endereço do site do cliente.

**Observação:** no código apresentado, esse campo não recebeu uma configuração de `Validador`. Portanto, diferentemente dos demais campos, não existe nele um limite adicional configurado pela classe `Validador`.

---

**Botão Adicionar — Cadastro de clientes**

O botão Adicionar envia os dados preenchidos na interface para o banco de dados.

### Código do evento

```java
btnAdicionarCli = new JButton("");

btnAdicionarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o nome do cliente."
            );

            textNomeCli.requestFocus();

        } else if (textFoneCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o telefone do cliente."
            );

        } else {

            // TRANSFERIR OS DADOS DA TELA PARA O OBJETO

            cliente.setNome(textNomeCli.getText());
            cliente.setFone(textFoneCli.getText());
            cliente.setEmail(textEmailCli.getText());
            cliente.setSite(textSiteCli.getText());

            // ENVIAR O OBJETO PARA O CONTROLLER

            controller.Adicionar(cliente);

            // MENSAGEM DE CONFIRMAÇÃO

            JOptionPane.showMessageDialog(
                null,
                "Cliente adicionado com sucesso."
            );

            limparCampos();
        }
    }
});
```

**Entendendo a validação**

Antes de cadastrar, o programa verifica se os campos obrigatórios foram preenchidos.

```java
textNomeCli.getText().isBlank()
```

Verifica se o campo de nome está vazio ou contém somente espaços em branco.

Caso esteja vazio, o sistema apresenta uma mensagem e utiliza:

```java
textNomeCli.requestFocus();
```

Esse comando posiciona o cursor no campo Nome.

A mesma lógica é utilizada para verificar o telefone.

**Transferência dos dados para o objeto**

```java
cliente.setNome(textNomeCli.getText());
cliente.setFone(textFoneCli.getText());
cliente.setEmail(textEmailCli.getText());
cliente.setSite(textSiteCli.getText());
```

Aqui acontece a transferência das informações da interface gráfica para o objeto `Cliente`.

Cada `getText()` recupera o conteúdo de um campo, enquanto cada `set...()` armazena esse conteúdo no atributo correspondente do objeto.

**Envio para o controller**

```java
controller.Adicionar(cliente);
```

O objeto preenchido é enviado ao método `Adicionar()` da classe `ClienteController`, que executa o comando SQL para inserir os dados na tabela.

Após isso, o programa apresenta a mensagem de confirmação e chama:

```java
limparCampos();
```

**Observação importante:** no código apresentado, `Adicionar()` não retorna um resultado que confirme se o cadastro foi realizado. Por isso, a mensagem de sucesso aparece mesmo que ocorra algum erro no banco de dados. Em uma versão mais robusta, o método deve retornar `boolean`, e a interface deve apresentar a mensagem de sucesso somente quando a operação realmente funcionar.

**Configurações visuais do botão**

```java
btnAdicionarCli.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnAdicionarCli.setToolTipText("Adicionar");

btnAdicionarCli.setIcon(
    new ImageIcon(frmCliente.class.getResource("/img/addcliente.jpg"))
);

btnAdicionarCli.setBounds(17, 342, 89, 73);

getContentPane().add(btnAdicionarCli);
```

O botão utiliza um ícone de adição, apresenta uma dica ao passar o mouse e altera o cursor para uma mão.

---

### Botão Limpar — Limpeza dos campos

O botão Limpar apaga as informações preenchidas na janela, permitindo iniciar um novo cadastro ou uma nova busca.

**Código do evento**

```java
btnLimparCli = new JButton("");

btnLimparCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        limparCampos();
    }
});

btnLimparCli.setToolTipText("Limpar campos");

btnLimparCli.setIcon(
    new ImageIcon(frmCliente.class.getResource("/img/limpar.jpg"))
);

btnLimparCli.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnLimparCli.setBounds(417, 346, 89, 73);

getContentPane().add(btnLimparCli);
```

Ao clicar, o botão chama o método `limparCampos()`.

**Método limparCampos()**

```java
void limparCampos() {

    textIDCli.setText(null);
    textNomeCli.setText(null);
    textFoneCli.setText(null);
    textEmailCli.setText(null);
    textSiteCli.setText(null);

    btnAdicionarCli.setEnabled(true);
}
```

O método limpa os campos utilizando `setText(null)`.

Depois, habilita novamente o botão Adicionar.

**Atenção:** na versão apresentada, o método não redefine o estado dos botões Editar e Excluir. Para que a tela volte completamente ao estado inicial, também é recomendável desabilitar esses dois botões ao limpar os campos.

---

## Botão Buscar — Localização de clientes

O botão Buscar permite procurar um cliente pelo nome informado.

**Código do evento**

```java
btnBuscarCli = new JButton("Buscar");

btnBuscarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Informe o nome do cliente"
            );

            textNomeCli.requestFocus();

        } else {

            String nome = textNomeCli.getText();

            Cliente cliente = controller.buscar(nome);

            if (cliente != null) {

                textIDCli.setText(
                    String.valueOf(cliente.getIdCliente())
                );

                textNomeCli.setText(cliente.getNome());
                textFoneCli.setText(cliente.getFone());
                textEmailCli.setText(cliente.getEmail());
                textSiteCli.setText(cliente.getSite());

                btnAdicionarCli.setEnabled(false);

            } else {

                JOptionPane.showMessageDialog(
                    null,
                    "Cliente não cadastrado"
                );

                limparCampos();
            }
        }
    }
});
```

**Funcionamento da busca**

Primeiramente, o programa verifica se o campo Nome foi preenchido.

Caso esteja vazio, apresenta uma mensagem solicitando que o usuário informe o nome.

Se houver um nome, ele é armazenado na variável:

```java
String nome = textNomeCli.getText();
```

Em seguida, o controller é chamado:

```java
Cliente cliente = controller.buscar(nome);
```

O método `buscar()` consulta o banco de dados e retorna um objeto `Cliente` quando encontra um registro.

**Verificação do resultado**

```java
if (cliente != null)
```

Verifica se a busca encontrou algum cliente.

Se o objeto não for `null`, significa que os dados foram encontrados e podem ser apresentados nos campos da interface.

**Preenchimento automático**

```java
textIDCli.setText(String.valueOf(cliente.getIdCliente()));
textNomeCli.setText(cliente.getNome());
textFoneCli.setText(cliente.getFone());
textEmailCli.setText(cliente.getEmail());
textSiteCli.setText(cliente.getSite());
```

Os métodos `get...()` recuperam as informações armazenadas no objeto.

O método `String.valueOf()` converte o ID, que é um número inteiro, para texto, permitindo preencher o `JTextField`.

Depois da busca:

```java
btnAdicionarCli.setEnabled(false);
```

O botão Adicionar é desabilitado para evitar que o usuário cadastre novamente o mesmo registro enquanto está trabalhando com um cliente localizado.

**Observação importante:** o código apresentado não habilita explicitamente os botões Editar e Excluir após uma busca. Caso eles estejam desabilitados inicialmente, será necessário habilitá-los quando um cliente for encontrado.

---

## Botão Editar — Alteração dos dados

O botão Editar permite modificar as informações de um cliente já cadastrado.

**Código do evento**

```java
btnEditarCli = new JButton("");

btnEditarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o nome do cliente"
            );

            textNomeCli.requestFocus();

        } else if (textFoneCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o telefone do cliente"
            );

            textFoneCli.requestFocus();

        } else if (textEmailCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o email do cliente"
            );

            textEmailCli.requestFocus();

        } else if (textSiteCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o site do cliente"
            );

            textSiteCli.requestFocus();

        } else {

            cliente.setIdCliente(
                Integer.parseInt(textIDCli.getText())
            );

            cliente.setNome(textNomeCli.getText());
            cliente.setFone(textFoneCli.getText());
            cliente.setEmail(textEmailCli.getText());
            cliente.setSite(textSiteCli.getText());

            controller.editarCliente(cliente);

            JOptionPane.showMessageDialog(
                null,
                "Dados do cliente alterado"
            );

            limparCampos();
        }
    }
});
```

**Funcionamento**

Antes de editar, o programa verifica os campos preenchidos.

Se algum deles estiver vazio, apresenta uma mensagem solicitando a correção.

Depois, recupera o ID do cliente:

```java
cliente.setIdCliente(
    Integer.parseInt(textIDCli.getText())
);
```

O método `getText()` retorna uma String, mas o atributo `idCliente` é do tipo `int`.

Por isso, é utilizado:

```java
Integer.parseInt()
```

Esse método converte um texto numérico em um número inteiro.

Em seguida, os dados atualizados são armazenados no objeto `Cliente` e enviados ao controller:

```java
controller.editarCliente(cliente);
```

O controller executa um comando `UPDATE` no banco de dados.

Ao terminar, a interface apresenta a mensagem e limpa os campos.

**Observação importante:** embora a tabela permita que `email` e `site` fiquem vazios, a validação apresentada no botão Editar exige o preenchimento dos dois campos. Se a intenção for manter esses campos opcionais também na interface, essas duas verificações devem ser retiradas.

---

**Botão Acessar — Abrir o site do cliente**

O botão Acessar permite abrir no navegador o endereço informado no campo Site.

**Código do evento**

```java
btnAcessar2 = new JButton("Acessar");

btnAcessar2.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        String site = textSiteCli.getText();

        link(site);
    }
});
```

Primeiro, o programa recupera o conteúdo do campo Site e armazena na variável `site`.

Depois, chama o método `link()`.

**Método link()**

```java
private void link(String url) {

    Desktop desktop = Desktop.getDesktop();

    try {

        URI uri = new URI(url);

        desktop.browse(uri);

    } catch (Exception e) {

        JOptionPane.showMessageDialog(
            null,
            "Digite um formato válido de site\nExemplo: https://www.bruss.com.br"
        );

        textSiteCli.requestFocus();
    }
}
```

**Entendendo os comandos:**

- `Desktop.getDesktop()`: acessa os recursos de integração com o ambiente gráfico do sistema operacional.
- `new URI(url)`: cria um objeto URI a partir do endereço informado.
- `desktop.browse(uri)`: solicita a abertura do endereço no navegador padrão.
- `catch`: captura possíveis erros durante a criação ou abertura do endereço.
- `requestFocus()`: retorna o cursor ao campo Site.

O endereço deve ser informado em um formato válido, preferencialmente incluindo o protocolo `https://`.

**Boa prática:** em aplicações mais robustas, é recomendável verificar se o recurso Desktop está disponível antes de utilizá-lo, por meio de `Desktop.isDesktopSupported()`.

---

## Botão Gerar Relatório — PDF de clientes

O botão Relatório permite gerar um documento PDF contendo os clientes cadastrados no banco de dados.

**Código do evento**

```java
btnRelatorioCli = new JButton("");

btnRelatorioCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        controller.gerarRelatorioFornecedores();

    }
});
```

O botão chama um método da classe `ClienteController`.

**Correção importante:** apesar de o código apresentado chamar `gerarRelatorioFornecedores()`, o relatório é de clientes. Para manter a organização e evitar confusão, o método deve ser renomeado para:

```java
controller.gerarRelatorioClientes();
```

A alteração deve ser feita tanto na classe `ClienteController` quanto na chamada realizada pela interface.

**Configurações visuais**

```java
btnRelatorioCli.setToolTipText("Gerar relatório");

btnRelatorioCli.setIcon(
    new ImageIcon(frmCliente.class.getResource("/img/pdf.jpg"))
);

btnRelatorioCli.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnRelatorioCli.setBounds(316, 343, 89, 73);

getContentPane().add(btnRelatorioCli);
```

O botão utiliza o ícone de PDF e apresenta a dica Gerar relatório.

---

## Botão Excluir — Remoção de clientes

O botão Excluir permite remover um cliente já cadastrado.

**Código do evento**

```java
btnDeletarCli = new JButton("");

btnDeletarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Digite o nome do cliente"
            );

            textNomeCli.requestFocus();

        } else {

            int idCliente = Integer.parseInt(textIDCli.getText());

            int resposta = JOptionPane.showConfirmDialog(
                null,
                "Deseja realmente excluir este cliente?",
                "Atenção!",
                JOptionPane.YES_NO_OPTION
            );

            if (resposta == JOptionPane.YES_OPTION) {

                controller.excluir(idCliente);

                limparCampos();

                JOptionPane.showMessageDialog(
                    null,
                    "Cliente excluído com sucesso."
                );
            }
        }
    }
});
```

**Funcionamento da exclusão**

Primeiro, o programa verifica se o campo Nome está preenchido.

Depois, recupera o identificador do cliente:

```java
int idCliente = Integer.parseInt(textIDCli.getText());
```

O ID será utilizado para identificar exatamente qual registro deve ser removido.

**Confirmação antes de excluir**

```java
int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja realmente excluir este cliente?",
    "Atenção!",
    JOptionPane.YES_NO_OPTION
);
```

O `showConfirmDialog()` apresenta uma caixa de diálogo solicitando a confirmação do usuário.

O resultado é armazenado na variável `resposta`.

```java
if (resposta == JOptionPane.YES_OPTION)
```

A exclusão somente acontece quando o usuário seleciona Sim.

Caso confirme, o programa chama:

```java
controller.excluir(idCliente);
```

Depois, limpa os campos e apresenta a mensagem de confirmação.

**Observação importante:** a exclusão utiliza o ID, que é mais seguro do que utilizar o nome, pois podem existir clientes diferentes com nomes iguais. Também é importante verificar se o ID está preenchido antes de executar `Integer.parseInt()`.

---

**Classe ClienteController.java — Operações com o banco de dados**

A classe `ClienteController.java`, localizada no pacote `controller`, é responsável por realizar as operações de cadastro, consulta, edição, exclusão e geração do relatório.

Ela faz a comunicação entre a interface gráfica e o banco de dados MySQL.

**Importações**

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

import database.Database;
import model.Cliente;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;
```

Essas importações permitem trabalhar com banco de dados, arquivos, datas e geração de documentos PDF.

| Classe | Finalidade |
|---|---|
| `Connection` | Representa a conexão com o banco |
| `PreparedStatement` | Executa comandos SQL parametrizados |
| `ResultSet` | Armazena os resultados de uma consulta |
| `Desktop` | Permite abrir o PDF no sistema |
| `File` | Representa um arquivo |
| `FileOutputStream` | Permite gravar dados em um arquivo |
| `LocalDateTime` | Obtém data e hora |
| `DateTimeFormatter` | Formata datas e horários |
| `Database` | Gerencia a conexão com o MySQL |
| `Cliente` | Representa os dados do cliente |
| `Document` | Cria o documento PDF |
| `Element` | Define propriedades de alinhamento |
| `Font` | Configura fontes do PDF |
| `PageSize` | Define o tamanho da página |
| `Paragraph` | Adiciona parágrafos ao documento |
| `PdfPTable` | Cria tabelas no PDF |
| `PdfWriter` | Escreve o conteúdo no arquivo PDF |

**Criação do objeto Database**

```java
public class ClienteController {

    Database database = new Database();
}
```

O objeto `database` permite utilizar os métodos da classe `Database`, principalmente `conectar()`, responsável por estabelecer a conexão com o MySQL.

---

**Método Adicionar — INSERT**

O método `Adicionar()` insere um novo cliente na tabela `clientes`.

**Código**

```java
public void Adicionar(Cliente cliente) {

    try {

        String sql = """
            INSERT INTO clientes (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
        """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, cliente.getNome());
        stmt.setString(2, cliente.getFone());
        stmt.setString(3, cliente.getEmail());
        stmt.setString(4, cliente.getSite());

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);
    }
}
```

**Entendendo o comando SQL**

```sql
INSERT INTO clientes (nome, fone, email, site)
VALUES (?, ?, ?, ?)
```

O comando `INSERT INTO` insere um novo registro na tabela.

Os pontos de interrogação representam parâmetros que serão preenchidos pelo Java.

Não é necessário informar o campo `idCliente`, pois ele é gerado automaticamente pelo `AUTO_INCREMENT`.

**PreparedStatement**

```java
PreparedStatement stmt = con.prepareStatement(sql);
```

O `PreparedStatement` prepara o comando SQL para receber os valores.

Em seguida, os parâmetros são preenchidos:

```java
stmt.setString(1, cliente.getNome());
stmt.setString(2, cliente.getFone());
stmt.setString(3, cliente.getEmail());
stmt.setString(4, cliente.getSite());
```

Cada número representa a posição de um ponto de interrogação no comando SQL.

| Posição | Informação |
|---|---|
| 1 | Nome |
| 2 | Telefone |
| 3 | E-mail |
| 4 | Site |

**Execução**

```java
stmt.executeUpdate();
```

Executa o comando de inserção no banco de dados.

O método `executeUpdate()` é utilizado em operações que modificam os dados, como `INSERT`, `UPDATE` e `DELETE`.

Por fim, são encerrados o comando e a conexão:

```java
stmt.close();
con.close();
```

---

**Método buscar — SELECT**

O método `buscar()` consulta a tabela `clientes` e procura registros pelo nome.

**Código**

```java
public Cliente buscar(String nome) {

    try {

        String sql = """
            SELECT idCliente, nome, fone, email, site
            FROM clientes
            WHERE nome LIKE ?
        """;

        Cliente cliente = null;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, "%" + nome + "%");

        ResultSet rs = stmt.executeQuery();

        if (rs.next()) {

            cliente = new Cliente();

            cliente.setIdCliente(rs.getInt("idCliente"));
            cliente.setNome(rs.getString("nome"));
            cliente.setFone(rs.getString("fone"));
            cliente.setEmail(rs.getString("email"));
            cliente.setSite(rs.getString("site"));
        }

        rs.close();
        stmt.close();
        con.close();

        return cliente;

    } catch (Exception e) {

        System.out.println(e);

        return null;
    }
}
```

**Entendendo o SELECT**

```sql
SELECT idCliente, nome, fone, email, site
FROM clientes
WHERE nome LIKE ?
```

- `SELECT`: seleciona informações.
- `FROM clientes`: indica a tabela consultada.
- `WHERE`: estabelece uma condição para filtrar os resultados.
- `LIKE`: permite realizar buscas por correspondência de texto.

**Utilização do LIKE**

```java
stmt.setString(1, "%" + nome + "%");
```

O caractere `%` representa qualquer sequência de caracteres.

Isso permite procurar parte do nome, em vez de exigir que o texto seja exatamente igual ao conteúdo armazenado.

Exemplo:

Se existir o cliente `Bruss Loza`, uma busca por `Bruss` poderá encontrar esse registro.

**ResultSet**

```java
ResultSet rs = stmt.executeQuery();
```

O `ResultSet` recebe os resultados da consulta.

O método:

```java
rs.next()
```

avança para o próximo registro encontrado e retorna `true` quando existe um resultado disponível.

Se encontrar um cliente, o programa cria um objeto:

```java
cliente = new Cliente();
```

Depois, utiliza os métodos `set...()` para preencher os atributos com os valores retornados pelo banco.

**Retorno**

```java
return cliente;
```

Se encontrar um cliente, retorna o objeto preenchido.

Se não encontrar nenhum registro, o objeto continuará com valor `null`.

**Observação importante:** como a busca utiliza `LIKE`, podem existir vários resultados para o mesmo trecho de nome. O código apresentado utiliza somente o primeiro resultado encontrado, pois não percorre todos os registros. Para uma pesquisa mais completa, seria necessário apresentar uma lista de resultados ou utilizar um identificador único.

---

**Método editarCliente — UPDATE**

O método `editarCliente()` atualiza as informações de um cliente já cadastrado.

**Código**

```java
public void editarCliente(Cliente cliente) {

    try {

        String sql = """
            UPDATE clientes
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idCliente = ?
        """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, cliente.getNome());
        stmt.setString(2, cliente.getFone());
        stmt.setString(3, cliente.getEmail());
        stmt.setString(4, cliente.getSite());

        stmt.setInt(5, cliente.getIdCliente());

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);
    }
}
```

**Entendendo o UPDATE**

```sql
UPDATE clientes
SET nome = ?, fone = ?, email = ?, site = ?
WHERE idCliente = ?
```

O comando `UPDATE` modifica informações de registros existentes.

- `UPDATE clientes`: informa qual tabela será atualizada.
- `SET`: define os campos que receberão novos valores.
- `WHERE idCliente = ?`: determina qual cliente será alterado.

O `WHERE` é fundamental. Sem ele, o comando poderia modificar todos os registros da tabela.

**Preenchimento dos parâmetros**

Os quatro primeiros parâmetros representam os novos dados do cliente.

O quinto parâmetro representa o ID utilizado para localizar o registro correto.

```java
stmt.setInt(5, cliente.getIdCliente());
```

Como o ID é um número inteiro, utilizamos `setInt()`.

Depois, o comando é executado por:

```java
stmt.executeUpdate();
```

---

**Método gerarRelatorioClientes — Relatório em PDF**

O relatório permite visualizar os clientes cadastrados em um documento PDF.

O projeto utiliza a biblioteca OpenPDF para criar o arquivo.

**Atenção:** no código recebido, o método está chamado `gerarRelatorioFornecedores()`. Como ele consulta a tabela `clientes` e gera um relatório de clientes, o nome correto para esta etapa é `gerarRelatorioClientes()`.

**Código completo com o nome corrigido**

```java
public void gerarRelatorioClientes() {

    try {

        String sql = """
            SELECT nome, fone, email, site
            FROM clientes
            ORDER BY nome
        """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        ResultSet rs = stmt.executeQuery();

        Document documento = new Document(PageSize.A4);

        String caminho = "clientes.pdf";

        PdfWriter.getInstance(
            documento,
            new FileOutputStream(caminho)
        );

        documento.open();

        Font fonteTitulo = new Font(
            Font.getFamilyIndex("Helvetica"),
            16,
            Font.BOLD
        );

        Paragraph titulo = new Paragraph(
            "RELATÓRIO DE CLIENTES",
            fonteTitulo
        );

        titulo.setAlignment(Element.ALIGN_CENTER);

        documento.add(titulo);

        DateTimeFormatter formatoDataHora =
            DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");

        String dataHora = LocalDateTime.now()
            .format(formatoDataHora);

        Paragraph data = new Paragraph(
            "Data de emissão: " + dataHora
        );

        data.setAlignment(Element.ALIGN_CENTER);

        documento.add(data);

        documento.add(new Paragraph(" "));

        // TABELA

        PdfPTable tabela = new PdfPTable(4);

        tabela.setWidths(new float[] {
            3.0f, 2.0f, 3.0f, 4.0f
        });

        tabela.setWidthPercentage(100);

        // CABEÇALHO DA TABELA

        tabela.addCell("Nome");
        tabela.addCell("Fone");
        tabela.addCell("Email");
        tabela.addCell("Site");

        // DADOS DOS CLIENTES

        int quantidade = 0;

        while (rs.next()) {

            tabela.addCell(rs.getString("nome"));
            tabela.addCell(rs.getString("fone"));
            tabela.addCell(rs.getString("email"));
            tabela.addCell(rs.getString("site"));

            quantidade++;
        }

        documento.add(tabela);

        documento.add(new Paragraph(" "));

        Font fonteTotal = new Font(
            Font.getFamilyIndex("Helvetica"),
            10,
            Font.BOLD
        );

        Paragraph total = new Paragraph(
            "Total de clientes: " + quantidade,
            fonteTotal
        );

        total.setAlignment(Element.ALIGN_RIGHT);

        documento.add(total);

        documento.close();

        rs.close();
        stmt.close();
        con.close();

        // ABRIR O PDF AUTOMATICAMENTE

        File arquivo = new File(caminho);

        Desktop.getDesktop().open(arquivo);

    } catch (Exception e) {

        System.out.println(e);
    }
}
```

**Consulta ao banco de dados**

```sql
SELECT nome, fone, email, site
FROM clientes
ORDER BY nome
```

O comando recupera os dados dos clientes cadastrados.

`ORDER BY nome` organiza os registros em ordem alfabética pelo nome.

**Criação do documento**

```java
Document documento = new Document(PageSize.A4);

String caminho = "clientes.pdf";

PdfWriter.getInstance(
    documento,
    new FileOutputStream(caminho)
);
```

- `Document`: representa o documento PDF.
- `PageSize.A4`: define o tamanho da página.
- `caminho`: determina o nome do arquivo.
- `FileOutputStream`: permite gravar o arquivo no computador.
- `PdfWriter.getInstance()`: associa o documento ao arquivo de saída.

**Abertura do documento**

```java
documento.open();
```

Abre o documento para receber os elementos que serão adicionados.

**Título do relatório**

```java
Font fonteTitulo = new Font(
    Font.getFamilyIndex("Helvetica"),
    16,
    Font.BOLD
);

Paragraph titulo = new Paragraph(
    "RELATÓRIO DE CLIENTES",
    fonteTitulo
);

titulo.setAlignment(Element.ALIGN_CENTER);

documento.add(titulo);
```

Primeiro, é criada uma fonte Helvetica, tamanho 16 e em negrito.

Depois, o título é criado por meio de `Paragraph`.

`Element.ALIGN_CENTER` centraliza o texto na página.

Por fim, `documento.add()` adiciona o título ao PDF.

**Data e horário de emissão**

```java
DateTimeFormatter formatoDataHora =
    DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");

String dataHora = LocalDateTime.now()
    .format(formatoDataHora);
```

`LocalDateTime.now()` recupera a data e a hora atuais do computador.

O `DateTimeFormatter` define como essas informações serão apresentadas.

| Símbolo | Significado |
|---|---|
| `dd` | Dia |
| `MM` | Mês |
| `yyyy` | Ano |
| `HH` | Hora |
| `mm` | Minutos |

Exemplo de resultado: `01/12/2026 21:30`.

Depois, a informação é adicionada ao documento:

```java
Paragraph data = new Paragraph(
    "Data de emissão: " + dataHora
);

data.setAlignment(Element.ALIGN_CENTER);

documento.add(data);
```

**Criação da tabela**

```java
PdfPTable tabela = new PdfPTable(4);
```

Cria uma tabela com quatro colunas.

```java
tabela.setWidths(new float[] {
    3.0f, 2.0f, 3.0f, 4.0f
});
```

Define a proporção de largura entre as colunas.

```java
tabela.setWidthPercentage(100);
```

Determina que a tabela ocupará 100% da largura disponível no documento.

**Cabeçalho da tabela**

```java
tabela.addCell("Nome");
tabela.addCell("Fone");
tabela.addCell("Email");
tabela.addCell("Site");
```

Adiciona os títulos das quatro colunas.

**Preenchimento dos dados**

```java
int quantidade = 0;

while (rs.next()) {

    tabela.addCell(rs.getString("nome"));
    tabela.addCell(rs.getString("fone"));
    tabela.addCell(rs.getString("email"));
    tabela.addCell(rs.getString("site"));

    quantidade++;
}
```

O `while` percorre todos os registros retornados pelo banco de dados.

A cada repetição:

1. `rs.next()` avança para o próximo cliente.
2. `rs.getString("nome")` recupera o nome.
3. `rs.getString("fone")` recupera o telefone.
4. `rs.getString("email")` recupera o e-mail.
5. `rs.getString("site")` recupera o site.
6. `tabela.addCell()` adiciona cada informação à tabela.
7. `quantidade++` aumenta o contador de clientes.

Quando não existem mais registros, o laço termina.

**Total de clientes**

```java
documento.add(tabela);

documento.add(new Paragraph(" "));

Font fonteTotal = new Font(
    Font.getFamilyIndex("Helvetica"),
    10,
    Font.BOLD
);

Paragraph total = new Paragraph(
    "Total de clientes: " + quantidade,
    fonteTotal
);

total.setAlignment(Element.ALIGN_RIGHT);

documento.add(total);
```

Primeiro, a tabela é adicionada ao PDF.

Depois, é criado um parágrafo com a quantidade total de clientes encontrados.

`Element.ALIGN_RIGHT` alinha o total à direita.

**Finalização e abertura do PDF**

```java
documento.close();

rs.close();
stmt.close();
con.close();
```

O documento é finalizado e os recursos utilizados na consulta são encerrados.

Depois:

```java
File arquivo = new File(caminho);

Desktop.getDesktop().open(arquivo);
```

O arquivo é localizado pelo caminho informado e aberto automaticamente no programa padrão para PDFs.

**Observação importante:** o método original não verifica se a conexão retornada por `database.conectar()` é válida antes de utilizá-la. Também é recomendável garantir o fechamento de `ResultSet`, `PreparedStatement` e `Connection` mesmo quando ocorre uma exceção, utilizando `try-with-resources`. O documento deve ser fechado após sua abertura, inclusive quando houver falhas durante a geração.

---

**Método excluir — DELETE**

O método `excluir()` remove um cliente da tabela `clientes` utilizando seu ID.

**Código**

```java
public void excluir(int idCliente) {

    try {

        String sql = """
            DELETE FROM clientes
            WHERE idCliente = ?
        """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setInt(1, idCliente);

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);
    }
}
```

**Entendendo o DELETE**

```sql
DELETE FROM clientes
WHERE idCliente = ?
```

- `DELETE FROM`: remove registros de uma tabela.
- `clientes`: informa a tabela onde ocorrerá a exclusão.
- `WHERE`: determina qual registro será removido.
- `idCliente = ?`: identifica o cliente pelo ID.

O valor é preenchido por:

```java
stmt.setInt(1, idCliente);
```

Como o ID é inteiro, utiliza-se `setInt()`.

Depois, o comando é executado:

```java
stmt.executeUpdate();
```

Por fim, o comando e a conexão são encerrados.

**Atenção:** o `WHERE` é indispensável. Sem ele, o comando poderia excluir todos os registros da tabela.

---

**Entendendo a relação entre as três classes**

O funcionamento do cadastro depende da comunicação entre `frmCliente`, `Cliente` e `ClienteController`.

Cada classe possui uma responsabilidade específica.

```
┌──────────────────────────────┐
│          frmCliente          │
│                              │
│ Interface gráfica            │
│ Campos, botões e eventos     │
└──────────────┬───────────────┘
               │
               │ Envia e recebe dados
               ▼
┌──────────────────────────────┐
│            Cliente           │
│                              │
│ Modelo de dados              │
│ ID, nome, fone, email, site  │
└──────────────┬───────────────┘
               │
               │ Objeto utilizado
               ▼
┌──────────────────────────────┐
│       ClienteController      │
│                              │
│ INSERT, SELECT, UPDATE,      │
│ DELETE e geração de PDF      │
└──────────────┬───────────────┘
               │
               │ JDBC / SQL
               ▼
┌──────────────────────────────┐
│          MySQL               │
│                              │
│         Tabela               │
│          clientes            │
└──────────────────────────────┘
```

## Resumo das responsabilidades

**frmCliente — View**

É a parte visual. Recebe os dados digitados, apresenta mensagens e chama os métodos do controller.

**Cliente — Model**

Representa os dados do cliente por meio de atributos, Getters e Setters.

**ClienteController — Controller**

Executa as operações necessárias no banco de dados e gera o relatório em PDF.

Essa separação facilita a organização e a manutenção do sistema, pois cada classe possui uma responsabilidade definida.

---

## Testes finais do cadastro de clientes

Depois de criar a tabela e finalizar as classes, é importante testar cada funcionalidade.

**Adicionar cliente**

1. Abra o BL-PDV.
2. Clique em Clientes.
3. Preencha o nome e o telefone.
4. Preencha também o e-mail e o site, se desejar.
5. Clique em Adicionar.
6. Confira se o registro foi inserido na tabela `clientes`.

Consulta para verificar:

```sql
SELECT * FROM clientes;
```

**Teste 2 — Buscar cliente**

1. Informe um nome ou parte dele.
2. Clique em Buscar.
3. Confira se os dados aparecem nos campos.
4. Verifique se o ID foi preenchido corretamente.

**Teste 3 — Editar cliente**

1. Busque um cliente cadastrado.
2. Altere alguma informação.
3. Clique em Editar.
4. Consulte novamente a tabela no Workbench.
5. Verifique se os dados foram atualizados.

**Teste 4 — Excluir cliente**

1. Busque o cliente que deseja excluir.
2. Clique em Excluir.
3. Confirme a operação.
4. Consulte a tabela e verifique se o registro foi removido.

**Teste 5 — Limpar campos**

1. Preencha alguns campos.
2. Clique em Limpar.
3. Confira se as informações foram apagadas.
4. Verifique se os botões retornaram ao estado inicial.

**Teste 6 — Acessar site**

1. Informe um endereço válido no campo Site.
2. Clique em Acessar.
3. Confira se o navegador padrão foi aberto no endereço informado.

**Teste 7 — Gerar relatório PDF**

1. Cadastre alguns clientes.
2. Clique no botão de relatório.
3. Verifique se o arquivo `clientes.pdf` foi criado.
4. Confira o título, a data, os dados dos clientes e o total apresentado.

---

## Conclusão — Finalização do projeto BL-PDV

A implementação da janela de clientes representa a última etapa de desenvolvimento do projeto BL-PDV apresentada nesta sequência de aulas.

A estrutura utilizada segue o mesmo padrão do cadastro de fornecedores, reaproveitando os conhecimentos de Java Swing, Programação Orientada a Objetos, JDBC, SQL e geração de documentos PDF.

Com essa etapa, o sistema passa a contar com três áreas principais de gerenciamento:

- **Fornecedores:** cadastro e gerenciamento dos fornecedores.
- **Produtos:** cadastro e gerenciamento dos produtos e informações de estoque.
- **Clientes:** cadastro e gerenciamento dos clientes.

Também foram trabalhados conceitos importantes:

- Criação de tabelas e definição de campos no MySQL.
- Utilização de chave primária com `AUTO_INCREMENT`.
- Criação de classes Model, View e Controller.
- Encapsulamento com atributos privados, Getters e Setters.
- Eventos de botões com `ActionListener`.
- Validação de campos com `isBlank()`.
- Operações CRUD: Create, Read, Update e Delete.
- Consultas SQL com `SELECT`, `LIKE`, `INSERT`, `UPDATE` e `DELETE`.
- Conexão com o MySQL utilizando JDBC.
- Geração de relatórios em PDF com OpenPDF.
- Manipulação de arquivos e abertura automática de documentos.

## Guia rápido de memorização

| Operação | Comando SQL | Função |
|---|---|---|
| Adicionar | `INSERT` | Insere um novo cliente |
| Buscar | `SELECT` | Consulta os dados |
| Editar | `UPDATE` | Altera os dados |
| Excluir | `DELETE` | Remove um registro |
| Relatório | `SELECT` + OpenPDF | Consulta e gera o PDF |

**Próximo passo:** realizar os testes finais no Eclipse e no MySQL Workbench, corrigir os pontos identificados e confirmar o funcionamento completo da janela de clientes.

**Resumo Relâmpago**

1. A última etapa do BL-PDV consiste na criação da janela de cadastro de clientes.
2. A tabela `clientes` foi criada no MySQL com ID, nome, telefone, e-mail e site.
3. A classe `frmCliente` pertence ao pacote `view` e representa a interface gráfica.
4. A classe `Cliente` pertence ao pacote `model` e armazena os dados do cliente.
5. A classe `ClienteController` pertence ao pacote `controller` e realiza as operações com o banco.
6. O botão Adicionar utiliza `INSERT` para cadastrar novos clientes.
7. O botão Buscar utiliza `SELECT` e `LIKE` para localizar clientes pelo nome.
8. O botão Editar utiliza `UPDATE`, enquanto o botão Excluir utiliza `DELETE`.
9. O botão Limpar apaga os campos, e o botão Acessar abre o site informado no navegador.
10. O botão Relatório utiliza OpenPDF para gerar o arquivo `clientes.pdf`, finalizando as funcionalidades previstas para o projeto.
