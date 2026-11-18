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

# Estruturas de Dados em Java (Arrays e ArrayList) e Introdução a Interfaces Gráficas com Swing e WindowBuilder (Introdução do Projeto BL-PDV)

---

**Visão Geral**

Nesta aula, explorei o armazenamento e a manipulação de dados em memória através das estruturas de **Arrays (Vetores)** e **ArrayLists (Vetores Dinâmicos)** em Java.

Aprendi a diferença fundamental entre gerenciar coleções de tamanho fixo na memória e trabalhar com coleções flexíveis que crescem dinamicamente conforme a necessidade da aplicação. Para praticar, desenvolvi um exemplo de manipulação de vetores, um sorteador aleatório de cartas de baralho e um cadastro dinâmico de contatos.

Na segunda parte da aula, fechei os projetos anteriores para manter a área de trabalho do Eclipse organizada e iniciei a construção de uma **Interface Gráfica (GUI)** para um sistema de Ponto de Venda (PDV - `blpvd`). Configurei a ferramenta visual **WindowBuilder**, criei uma janela `JFrame` customizada e importei a biblioteca externa **FlatLaf** (`flatlaf.jar`) para aplicar um visual moderno aos componentes gráficos.

---

**Entendendo o Conceito**

## Array Estático (Vetor) vs. Array Dinâmico (ArrayList)

Um **Array (Vetor)** é uma estrutura de dados **indexada**, sequencial e de **tamanho fixo**. No momento em que um array estático é criado na memória RAM, precisamos definir exatamente quantas posições ele terá, e esse limite não pode ser alterado durante a execução do programa.

Por outro lado, o **ArrayList** é uma classe nativa do Java (`java.util.ArrayList`) que implementa um vetor **dinâmico**. Ele permite adicionar, remover e pesquisar elementos sem que seja necessário definir um limite máximo de tamanho previamente.

> **Analogia da Caixa de Ovos vs. Mochila Expansível:**

* **Array Estático:** É como uma caixa de ovos de papelão com 6 compartimentos fixos. Cada posição tem um número (índice de $0$ a $5$). Você não pode colocar o 7º ovo na mesma caixa sem rasgá-la; se precisar de mais espaço, terá que comprar uma caixa inteira nova.
* **ArrayList:** É como uma mochila expansível inteligente. À medida que você vai colocando objetos dentro dela, ela se estica automaticamente para abrir mais espaço; se você tirar itens, ela encolhe.

---

## Interface Gráfica (Swing e WindowBuilder)

Até agora, nossas aplicações rodavam e exibiam resultados apenas através do terminal (console). Com a biblioteca **Java Swing** e a ferramenta **WindowBuilder**, passamos a construir janelas visuais com botões, campos de texto, ícones e menus editáveis de forma drag-and-drop (arrastar e soltar).

---

**Conceitos Fundamentais**

## Índices e Posições em Arrays

Toda estrutura indexada em Java é **baseada em zero (zero-indexed)**. Isso significa que:

* O primeiro elemento sempre fica no índice `0`.
* O segundo elemento fica no índice `1`.
* O último elemento de um array de tamanho $N$ fica no índice $N - 1$.

## Atributo `.length` vs. Método `.size()`

* **`array.length`**: É uma **propriedade/atributo** de arrays estáticos que informa a quantidade total de posições reservadas.
* **`list.size()`**: É um **método** de coleções dinâmicas (`ArrayList`) que retorna a quantidade atual de elementos armazenados na lista.

## Sorteios Aleatórios com `Math.random()`

O método `Math.random()` gera um número decimal do tipo `double` dentro do intervalo de $0.0$ até $0.999...$ (maior ou igual a 0.0 e estritamente menor que 1.0).
Para sortear um índice válido de um array:

1. Multiplicamos o resultado pelo tamanho do array.
2. Fazemos o *casting* explícito para `(int)`, descartando as casas decimais.

## Componentes da Interface Gráfica (`JFrame` e `FlatLaf`)

* **`JFrame`**: Classe do Java Swing que representa a janela principal de uma aplicação desktop (com barra de título, botões de fechar, minimizar e redimensionar).
* **`flatlaf.jar`**: Biblioteca externa (*Look and Feel*) moderna para Java Swing. Por padrão, a interface nativa do Swing tem um visual antigo; o FlatLaf aplica temas visuais limpos e modernos aos componentes.

---

### Código / Exemplos Práticos

**Exemplo 1: Manipulação de Vetores Estáticos (`Vetor1.java`)**

```java
package vetor;

/**
 * Exemplo prático de criação, leitura, alteração e iteração em Vetor Estático.
 * 
 * @author Bruss Loza
 */
public class Vetor1 {

    public static void main(String[] args) {
        // Declaração e inicialização direta de um array de Strings com 6 posições (índices 0 a 5)
        String[] carros = {"Ferrari", "Camaro", "Fusca", "Kombi", "Brasília", "Porsche"};

        // Exibe o tamanho total reservado no array (.length)
        System.out.println("Tamanho do array: " + carros.length);

        // Acessa e exibe o elemento na posição de índice 3 ("Kombi")
        System.out.println("Carro na posição 3: " + carros[3]);

        // Modifica o valor armazenado na posição 3
        carros[3] = "Gol";
        System.out.println("Carro alterado na posição 3: " + carros[3]);

        System.out.println("\n-------------------");
        System.out.println("Lista Completa de Carros:");
        System.out.println("-------------------");

        // Laço de repetição for tradicional para percorrer todo o vetor do índice 0 até length - 1
        for (int i = 0; i < carros.length; i++) {
            System.out.println("Índice " + i + ": " + carros[i]);
        }
    }
}

```

---

**Exemplo 2: Sorteador de Cartas com `Math.random()` (`JogoCarta.java`)**

```java
package vetor;

/**
 * Aplicação que utiliza arrays e geração de números aleatórios para sortear uma carta de baralho.
 */
public class JogoCarta {

    public static void main(String[] args) {
        // Vetores com os elementos do baralho
        String[] nipes = {"Ouros", "Copas", "Espadas", "Paus"};
        String[] faces = {"Ás", "2", "3", "4", "5", "6", "7", "8", "9", "10", "Valete", "Dama", "Rei"};

        // Sorteia um índice válido para os nipes (entre 0 e 3)
        String nipe = nipes[(int) (Math.random() * nipes.length)];

        // Sorteia um índice válido para as faces (entre 0 e 12)
        String face = faces[(int) (Math.random() * faces.length)];

        // Exibe a carta sorteada
        System.out.println("Carta sorteada: " + face + " de " + nipe);
    }
}

```

---

**Exemplo 3: Manipulação de Vetores Dinâmicos com `ArrayList` (`ArrayLista.java`)**

```java
package vetor;

import java.util.ArrayList; // Importação obrigatória para usar a coleção dinânica

/**
 * Exemplo prático de criação, adição, contagem e busca com ArrayList.
 */
public class ArrayLista {

    public static void main(String[] args) {
        // Criação de um ArrayList que aceita apenas objetos do tipo String (Generics)
        ArrayList<String> contatos = new ArrayList<>();

        // Adicionando dados dinamicamente usando o método .add()
        contatos.add("Bruss Loza");
        contatos.add("11 1234-5678");
        contatos.add("brussloza@email.com");

        contatos.add("Sirlene Sanches");
        contatos.add("11 1234-1234");
        contatos.add("sirlenesanches@email.com");

        contatos.add("Leandro Ramos");
        contatos.add("11 8765-4321");
        contatos.add("ramos@email.com");

        // Exibe a quantidade de itens atualmente armazenados (.size())
        System.out.println("Tamanho do ArrayList: " + contatos.size());
        
        // Exibe a representação textual completa do ArrayList
        System.out.println("Conteúdo bruto: " + contatos);

        // Acessa um elemento específico pelo seu índice usando o método .get(index)
        System.out.println("\nE-mail da Sirlene Sanches (índice 5): " + contatos.get(5));

        System.out.println("\n===============================");
        System.out.println("Iteração Completa do ArrayList:");
        System.out.println("===============================");
        
        // Laço for para percorrer a lista do índice 0 até size() - 1
        for (int i = 0; i < contatos.size(); i++) {
            System.out.println("Posição [" + i + "]: " + contatos.get(i));
        }
    }
}

```

---

**Desmontando o Código**

**Desmontando o Sorteio de Índice em `JogoCarta.java`**

```java
String face = faces[(int) (Math.random() * faces.length)];

```

1. **`Math.random()`**: Devolve um número decimal no intervalo $[0.0, 1.0)$. Suponha que sorteou $0.725$.
2. **`* faces.length`**: Multiplica pelo tamanho do array `faces` ($13$ elementos).

$$\text{Resultado} = 0.725 \times 13 = 9.425$$


3. **`(int) (...)`**: Faz o *casting* (conversão forçada) cortando toda a parte decimal.

$$\text{Resultado Inteiro} = 9$$


4. **`faces[9]`**: Acessa o 10º elemento do array `faces` (que corresponde ao valor `"10"`).

---

**Desmontando a Busca em `ArrayLista.java`**

```java
System.out.println(contatos.get(5));

```

1. **`contatos`**: Nome da variável que faz referência à instância de `ArrayList`.
2. **`.get(5)`**: Método utilizado para resgatar o dado presente no índice $5$.
* Em arrays estáticos, usaríamos colchetes: `array[5]`.
* Em `ArrayList`, é **obrigatório** utilizar o método `.get(5)`.



---

## Passo a Passo

**Passo a Passo 1: Como Fechar Projetos Inativos no Eclipse**

Para economizar memória RAM e evitar poluição no painel *Package Explorer*:

1. Clique com o **botão direito** sobre a pasta do projeto que deseja fechar.
2. Selecione a opção **Close Project**.
3. O ícone da pasta do projeto ficará cinza/fechado, liberando recursos do ambiente de desenvolvimento.

---

**Passo a Passo 2: Configuração Inicial da Interface Gráfica no Eclipse (Projeto `blpvd`)**

1. **Criar o Projeto e Pacote:**
* Crie um novo projeto Java (`File` ➔ `New` ➔ `Java Project`) chamado `blpvd`.
* Crie um pacote chamado `view` dentro da pasta `src`.


2. **Criar a Janela `JFrame` com WindowBuilder:**
* Clique com o botão direito no pacote `view` ➔ `New` ➔ `Other...`.
* Expanda a pasta **WindowBuilder** ➔ **Swing Designer** ➔ selecione **JFrame** e clique em **Next**.
* Nomeie a classe como `Main` (com M maiúsculo) e clique em **Finish**.


3. **Adicionar a Biblioteca Externa (`flatlaf.jar`):**
* Clique com o botão direito na raiz do projeto `blpvd` ➔ `New` ➔ `Folder` ➔ nomeie como `lib` e clique em **Finish**.
* Arraste o arquivo `flatlaf.jar` baixado no computador para dentro da pasta `lib` recém-criada no Eclipse.
* Clique com o botão direito sobre o arquivo `flatlaf.jar` dentro da pasta `lib` ➔ selecione **Build Path** ➔ **Add to Build Path**.
* *(O Eclipse criará uma pasta chamada "Referenced Libraries" confirmando a importação).*


4. **Configurar as Propriedades do `JFrame` no Modo Design:**
* Alterne para a aba **Design** na parte inferior do editor do Eclipse.
* Clique na estrutura `javax.swing.JFrame` no painel *Components*.
* Na aba **Properties** (lado esquerdo):
* Altere os valores de dimensão da janela para **800 x 600** pixels.
* Procure a propriedade `resizable` e altere para **`false`** (impede que o usuário desfigure a tela redimensionando-a).
* Procure a propriedade `iconImage`, clique no botão de três pontos (`...`), selecione a opção de imagem do projeto e escolha o arquivo de ícone de **64x64** pixels.

---

## Tabelas Comparativas

**Array Estático vs. ArrayList (Vetor Dinâmico)**

| Recurso / Operação | Array Estático (`String[]`) | ArrayList Dinâmico (`ArrayList<String>`) |
| --- | --- | --- |
| **Tamanho** | Fixo (definido no momento da criação). | Dinâmico (cresce e encolhe automaticamente). |
| **Performance** | Levemente mais rápido e consome menos memória. | Adiciona pequena sobrecarga por usar objetos internos. |
| **Adicionar Item** | `array[posicao] = valor;` | `list.add(valor);` |
| **Ler Item** | `array[index]` | `list.get(index)` |
| **Saber o Tamanho** | Propriedade `.length` | Método `.size()` |
| **Tipos Suportados** | Aceita tipos Primitivos (`int`, `double`) e Objetos. | Aceita **apenas Objetos** (requer *Wrapper Classes* para primitivos). |

---

**Leitura de Tamanho e Acesso por Estrutura**

| Estrutura de Dado | Como Saber o Tamanho? | Como Acessar um Elemento por Índice? |
| --- | --- | --- |
| **Array Estático** | `array.length` *(Atributo sem parênteses)* | `array[index]` |
| **`ArrayList`** | `list.size()` *(Método com parênteses)* | `list.get(index)` |
| **`String`** | `texto.length()` *(Método com parênteses)* | `texto.charAt(index)` |

---

## Erros Comuns e Cuidados

**Erro de Índice Fora dos Limites (`ArrayIndexOutOfBoundsException` / `IndexOutOfBoundsException`)**

Ocorre quando tentamos acessar uma posição de índice que não existe na estrutura.

```java
String[] carros = {"Ferrari", "Camaro"}; // Possui 2 elementos (índices 0 e 1)

// ❌ INCORRETO (Gera ArrayIndexOutOfBoundsException: Index 2 out of bounds for length 2):
System.out.println(carros[2]); 

// ✅ CORRETO (O último elemento sempre fica em length - 1):
System.out.println(carros[carros.length - 1]);

```

---

**Erro de Parênteses no Casting de `Math.random()`**

Esquecer de isolar a multiplicação nos parênteses fará o *casting* zerar a expressão antes de multiplicar!

```java
// ❌ INCORRETO (O casting para int ocorre PRIMEIRO no Math.random(), resultando em 0 * 4 = 0 SEMPRE):
int indice = (int) Math.random() * 4; 

// ✅ CORRETO (A multiplicação é feita primeiro, e o resultado final é convertido em int):
int indice = (int) (Math.random() * 4);

```

---

**Tentar Acessar Posições do `ArrayList` com Colchetes**

A sintaxe de colchetes `[]` é exclusiva de arrays estáticos. Em `ArrayList`, usar colchetes gera erro de compilação.

```java
ArrayList<String> contatos = new ArrayList<>();
contatos.add("Bruss");

// ❌ INCORRETO (Erro de compilação):
System.out.println(contatos[0]);

// ✅ CORRETO:
System.out.println(contatos.get(0));

```

---

## Conteúdo Complementar e Aprofundamento

**Percorrendo Arrays com o Laço For-Each (*Enhanced For*)**

Além do laço `for` tradicional com variável contadora `i`, o Java possui uma sintaxe muito mais limpa para percorrer todos os elementos de um Array ou `ArrayList` quando não precisamos controlar o número do índice:

```java
String[] carros = {"Ferrari", "Camaro", "Fusca"};

// Sintaxe do For-Each: para cada 'carro' do tipo String contido no vetor 'carros'
for (String carro : carros) {
    System.out.println("Carro: " + carro);
}

```

---

**Aplicando o Tema FlatLaf no Código Java Swing**

Para que a biblioteca `flatlaf.jar` que adicionamos à pasta `lib` realmente altere o visual da janela `JFrame` ao rodar a aplicação, adicionamos a seguinte linha de instrução logo no início do método `main`:

```java
import com.formdev.flatlaf.FlatDarkLaf;

public static void main(String[] args) {
    try {
        // Ativa o tema escuro moderno do FlatLaf na interface Swing
        FlatDarkLaf.setup();
    } catch (Exception e) {
        e.printStackTrace();
    }

    // Inicializa a janela JFrame
    Main frame = new Main();
    frame.setVisible(true);
}

```

---

**Resumo Relâmpago**

1. Arrays são estruturas de dados indexadas e de tamanho fixo alocadas na memória.
2. Todo array em Java inicia seu primeiro elemento no índice 0 e vai até o índice `length - 1`.
3. O atributo `.length` informa o número total de posições de um array estático.
4. O método `Math.random()` gera decimais entre $0.0$ e $0.999...$ e exige conversão explícita `(int)`.
5. O `ArrayList` é uma coleção dinâmica que ajusta seu tamanho automaticamente ao adicionar elementos.
6. Em um `ArrayList`, utilizamos o método `.add()` para inserir e `.get(index)` para recuperar dados.
7. O método `.size()` retorna a quantidade atual de elementos presentes em um `ArrayList`.
8. Janelas gráficas em Java utilizam a classe `JFrame` pertencente à biblioteca Java Swing.
9. O WindowBuilder é um construtor visual para arrastar e configurar componentes de interface gráfica.
10. A biblioteca `flatlaf.jar` é adicionada ao *Build Path* para aplicar um visual moderno (*Look & Feel*) ao Swing.

---

## Guia Rápido de Memorização

**Sintaxe de Arrays vs. ArrayList**

```java
// ARRAY ESTÁTICO
String[] vetor = new String[5];        // Criação com tamanho fixo
String[] nomes = {"A", "B", "C"};     // Inicialização direta
int tam = nomes.length;               // Tamanho
String item = nomes[0];                // Leitura

// ARRAYLIST DINÂMICO
ArrayList<String> lista = new ArrayList<>(); // Criação
lista.add("A");                              // Inserção
int tam = lista.size();                      // Tamanho
String item = lista.get(0);                  // Leitura

```

---

# Integrando Java com MySQL via JDBC e Indicador de Status Visual no Java Swing (Projeto BL-PDV)


**Visão Geral**

Nesta aula, dei um dos passos mais importantes no desenvolvimento do sistema **BL-PDV**: integrei a aplicação Java Swing a um banco de dados relacional **MySQL** através do **JDBC** (*Java Database Connectivity*).

Para realizar essa ponte entre o código Java e o banco de dados, utilizei o driver oficial **MySQL Connector/J 8.4.0**, adicionando-o à pasta `lib` e ao *Build Path* do projeto.

Em seguida:

1. criei o banco de dados `blpdv` e a tabela `fornecedores` no **MySQL Workbench**;
2. desenvolvi a classe `Database.java` com métodos para estabelecer a conexão e realizar o teste de disponibilidade (*status*) da base;
3. construí visualmente no **WindowBuilder** um rodapé dinâmico no `Main.java` com ícones, labels e um indicador colorido (`•`) que altera sua cor para **verde** (conectado) ou **vermelho** (desconectado) em tempo real ao iniciar o sistema;
4. iniciei a montagem do cabeçalho adicionando os componentes visuais para data (`lblCalendario` e `lblData`).

---

**Entendendo o Conceito**

## JDBC e funcionamento da conexão com MySQL

O **JDBC** é a especificação padrão da linguagem Java para execução de instruções SQL e integração com Banco de Dados Relacionais. Como o Java é neutro e não conhece as particularidades de cada banco por padrão, precisamos de um **Driver JDBC** específico (fornecido pelo fabricante do banco, no nosso caso o `mysql-connector-j-8.4.0.jar`).

> **Analogia da Tomada e do Adaptador:**

Imagine que o seu código Java é um aparelho eletrônico fabricado no padrão brasileiro e o MySQL é uma tomada da parede do modelo europeu. O JDBC é o padrão elétrico interno do seu aparelho, e o arquivo `.jar` do driver funciona como o **adaptador físico** perfeito que permite ligar o aparelho na tomada sem queimá-lo.

---

## O Indicador Visual de Status da Conexão

Em sistemas comerciais de Ponto de Venda (PDV), o operador precisa saber instantaneamente se o sistema está comunicando com o banco de dados antes de iniciar uma venda.

Se o banco estiver operacional, o método `testarConexao()` abre uma sessão rápida, fecha em seguida, retorna `true` e a interface altera a cor do componente gráfico para **verde** exibindo `"MySQL Conectado"`. Caso o serviço do MySQL esteja desligado, a tentativa gera uma exceção, o método retorna `false` e a interface exibe `"MySQL Desconectado"` com o ponto em **vermelho**.

---

**Conceitos Fundamentais**

## As 4 Classes e Interfaces Principais do JDBC

* **`DriverManager`:** Classe utilitária que gerencia os drivers instalados e tenta estabelecer a conexão com a URL informada.
* **`Connection`:** Interface que representa a sessão ativa de comunicação entre o Java e o banco de dados.
* **`Statement` / `PreparedStatement`:** Interfaces para enviar e executar comandos SQL (SELECT, INSERT, UPDATE, DELETE).
* **`ResultSet`:** Objeto que guarda a tabela de resultados devolvida por uma consulta `SELECT`.

## URL de Conexão JDBC (`url`)

A String de conexão especifica o protocolo, o driver, o host e o nome da base de dados:


$$\text{jdbc:mysql://localhost/blpdv}$$

* **`jdbc:mysql://`**: Protocolo de comunicação.
* **`localhost`**: Endereço do servidor onde o MySQL está rodando (máquina local).
* **`blpdv`**: Nome exato da base de dados criada no MySQL Workbench.

## Absolute Layout no WindowBuilder (`setLayout(null)`)

Para desenhar componentes no rodapé e no cabeçalho com posições exatas pixel a pixel, alteramos o layout do `contentPane` para **Absolute Layout**. Isso nos permite definir manualmente as coordenadas $(X, Y)$ e o tamanho $(\text{largura}, \text{altura})$ de cada `JLabel` via método `setBounds()`.

---

### Código / Exemplos Práticos

**Arquivo 1: Script de Criação da Base no MySQL Workbench (`script_blpdv.sql`)**

```sql
-- Criação do Banco de Dados com suporte a caracteres acentuados (UTF-8)
CREATE DATABASE blpdv
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE blpdv;

-- Criação da tabela de Fornecedores
CREATE TABLE fornecedores (
    idFornecedor INT AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    fone VARCHAR(20) NOT NULL,
    email VARCHAR(50),
    site VARCHAR(100),
    PRIMARY KEY (idFornecedor)
) DEFAULT CHARSET = utf8;

```

---

**Arquivo 2: Classe de Conexão e Teste de Status (`Database.java`)**

```java
package database;

import java.sql.Connection;
import java.sql.DriverManager;

/**
 * Classe responsável pelo gerenciamento da conexão com o banco de dados MySQL.
 * 
 * @author Bruss Loza
 */
public class Database {

    // Informações de acesso ao banco de dados MySQL
    private String driver = "com.mysql.cj.jdbc.Driver";
    private String url = "jdbc:mysql://localhost/blpdv";
    private String user = "root";
    private String password = ""; // Senha padrão do XAMPP/Workbench é vazia

    /**
     * Estabelece e retorna uma conexão ativa com o banco de dados.
     * 
     * @return Objeto Connection ou null em caso de falha
     */
    public Connection conectar() {
        try {
            // Carrega dinamicamente a classe do Driver JDBC do MySQL na memória
            Class.forName(driver);
            // Solicita a conexão ao DriverManager
            return DriverManager.getConnection(url, user, password);
            
        } catch (Exception e) {
            System.err.println("Erro ao conectar ao banco: " + e.getMessage());
            return null;
        }
    }

    /**
     * Método utilitário para testar o status da conexão sem manter o canal aberto.
     * 
     * @return true se o banco estiver online; false caso contrário.
     */
    public boolean testarConexao() {
        Connection con = conectar();
        
        if (con == null) {
            return false;
        }
        
        try {
            con.close(); // Fecha a conexão de teste imediatamente para não vazar recursos
            return true;
        } catch (Exception e) {
            System.err.println("Erro ao fechar conexão de teste: " + e.getMessage());
            return false;
        }
    }
}

```

---

**Arquivo 3: Interface Principal com Status Visual (`Main.java`)**

```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Janela Principal da Aplicação BL-PDV.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;

    // Instanciação do objeto da camada de banco de dados
    private Database db = new Database();

    /**
     * Ponto de entrada do programa.
     */
    public static void main(String[] args) {
        // Aplica o visual moderno do Swing via FlatLaf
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
     * Construtor do Frame Principal.
     */
    public Main() {
        // Configurações Globais da Janela Principal
        setTitle("BL-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/blpvd.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        // Painel de Conteúdo com Layout Absoluto
        contentPane = new JPanel();
        contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // --- RODAPÉ: COMPONENTES DE STATUS DO BANCO DE DADOS ---

        // Ícone do Banco de Dados (16x16)
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(10, 530, 16, 23);
        contentPane.add(lblDataBase);

        // Label de Texto para o Status da Conexão
        JLabel lblMysql = new JLabel("");
        lblMysql.setFont(new Font("Tahoma", Font.PLAIN, 11));
        lblMysql.setBounds(32, 533, 130, 18);
        contentPane.add(lblMysql);

        // Ponto Indicador Colorido (Status em Verde ou Vermelho)
        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setFont(new Font("Tahoma", Font.BOLD, 20));
        lblStatus.setBounds(165, 533, 15, 18);
        contentPane.add(lblStatus);

        // --- CABEÇALHO: COMPONENTES DE DATA E CALENDÁRIO ---

        // Ícone do Calendário (24x24)
        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(620, 15, 24, 24);
        contentPane.add(lblCalendario);

        // Label de Texto para Exibição da Data Formatada
        JLabel lblData = new JLabel("");
        lblData.setFont(new Font("Tahoma", Font.PLAIN, 12));
        lblData.setBounds(650, 18, 120, 18);
        contentPane.add(lblData);

        // --- TESTE LÓGICO DE CONEXÃO AO INICIALIZAR A JANELA ---
        if (db.testarConexao()) {
            System.out.println("Banco de Dados Conectado com Sucesso!");
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(new Color(0, 150, 0)); // Verde
        } else {
            System.err.println("Erro ao Conectar com o Banco de Dados!");
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED); // Vermelho
        }
    }
}

```

---

**Desmontando o Código**

**Desmontando a Classe `Database.java`**

```java
Class.forName(driver);
return DriverManager.getConnection(url, user, password);

```

1. **`Class.forName("com.mysql.cj.jdbc.Driver")`**: Força o Java a carregar na memória a classe do driver MySQL vindo do arquivo `.jar`.
2. **`DriverManager.getConnection(...)`**: Solicita ao gerenciador do Java que abra o canal TCP com o MySQL no endereço `jdbc:mysql://localhost/blpdv`. Se a porta, usuário ou senha estiverem errados, o método dispara uma exceção `SQLException`.

---

**Desmontando o Teste de Conexão Segura** (`testarConexao()`)

```java
public boolean testarConexao() {
    Connection con = conectar();
    if (con == null) return false;
    try {
        con.close();
        return true;
    } catch (Exception e) {
        return false;
    }
}

```

1. **`Connection con = conectar();`**: Chama o método principal de conexão.
2. **`if (con == null)`**: Se a conexão falhou, retorna `false` imediatamente.
3. **`con.close();`**: **Essencial.** Fecha a conexão de teste imediatamente após confirmar que o banco está vivo. Se não fecharmos a conexão de teste, o banco esgotará o número máximo de conexões permitidas (*Connection Leak*).

---

**Desmontando a Troca Dinâmica de Cores no Swing**

```java
if (db.testarConexao()) {
    lblMysql.setText("MySQL Conectado");
    lblStatus.setForeground(new Color(0, 150, 0));
} else {
    lblMysql.setText("MySQL Desconectado");
    lblStatus.setForeground(Color.RED);
}

```

* **`lblMysql.setText(...)`**: Altera a legenda textual dinamicamente durante a execução.
* **`lblStatus.setForeground(...)`**: Altera a cor de primeiro plano do caractere `•`. Usamos `new Color(0, 150, 0)` para um verde escuro legível ou `Color.RED` para falhas.

---

**Passo a Passo**

**Passo a Passo 1: Download e Importação do Driver MySQL no Eclipse**

1. Acesse o site oficial do MySQL e navegue até a opção **Connector/J**.
2. Selecione a versão **8.4.0**, plataforma **Independent**, e baixe o arquivo `.zip`.
3. Extraia o pacote e localize o arquivo compilado **`mysql-connector-j-8.4.0.jar`**.
4. No Eclipse, abra a estrutura do projeto `blpvd`.
5. Arraste o arquivo `mysql-connector-j-8.4.0.jar` para dentro da pasta **`lib`**.
6. Clique com o botão direito no arquivo `.jar` ➔ **Build Path** ➔ **Add to Build Path**.

---

**Passo a Passo 2: Construção da Base no MySQL Workbench**

1. Abra o **MySQL Workbench** e conecte-se à sua instância local (`Local instance 3306`).
2. Abra uma nova aba de Query e execute o script SQL:
* `CREATE DATABASE blpdv DEFAULT CHARACTER SET utf8;`
* `USE blpdv;`
* `CREATE TABLE fornecedores (...);`


3. Pressione `Ctrl + Shift + Enter` para rodar todas as instruções e confirme a criação no painel *Schemas*.

---

**Passo a Passo 3: Desenhando o Rodapé de Status no WindowBuilder**

1. No Eclipse, abra a classe `Main.java` e alterne para a aba **Design**.
2. Clique no `contentPane`, vá na aba *Properties*, selecione `Layout` e mude para **`Absolute Layout`** (ou `null`).
3. **Ícone do Banco:**
* Na paleta de componentes, selecione `JLabel`, clique no rodapé esquerdo da tela.
* Na propriedade `variable`, renomeie para `lblDataBase`.
* Na propriedade `icon`, selecione a imagem `banco.png` (16x16) da pasta `img`. Apague o texto do label.


4. **Legenda do Banco:**
* Insira uma nova `JLabel` ao lado do ícone.
* Na propriedade `variable`, renomeie para `lblMysql`. Deixe o texto vazio no design.


5. **Ponto de Status:**
* Insira uma terceira `JLabel` ao lado da legenda.
* Na propriedade `variable`, renomeie para `lblStatus`.
* Na propriedade `text`, digite o caractere `•` (`Alt + 7` do teclado numérico).
* Altere a fonte para **Tahoma, Bold, 20** e o alinhamento horizontal para `Center`.


6. **Salvamento:**
* Salve o arquivo (`Ctrl + S`) e alterne para a aba **Source** para validar as condicionais.

---

## Tabelas Comparativas

**Resumo das Ferramentas da Arquitetura JDBC**

| Componente JDBC | Função na Aplicação | Arquivo / Classe Utilizada |
| --- | --- | --- |
| **Driver JDBC** | Biblioteca externa que traduz o código Java para o MySQL. | `mysql-connector-j-8.4.0.jar` |
| **Driver Class Name** | Nome da classe carregada via `Class.forName()`. | `com.mysql.cj.jdbc.Driver` |
| **Connection String (URL)** | Endereço de rede e porta de escuta da base de dados. | `jdbc:mysql://localhost/blpdv` |
| **Connection Object** | Objeto da sessão ativa usado para enviar queries ao MySQL. | `java.sql.Connection` |

---

**Estados do Indicador de Conexão na Interface Swing**

| Condição Lógica | Retorno de `testarConexao()` | Texto exibido na `lblMysql` | Cor da `lblStatus` (`•`) |
| --- | --- | --- | --- |
| **MySQL Rodando (Porta 3306)** | `true` | `"MySQL Conectado"` | **Verde** (`#009600`) |
| **MySQL Parado / Senha Errada** | `false` | `"MySQL Desconectado"` | **Vermelho** (`Color.RED`) |

---

## Erros Comuns e Cuidados

**Erro `ClassNotFoundException: com.mysql.cj.jdbc.Driver`**

Ocorre quando tentamos executar o método `Class.forName()` sem ter adicionado o arquivo `.jar` do MySQL ao *Build Path*.

* **Solução:** Verifique se o arquivo `mysql-connector-j-8.4.0.jar` está dentro da pasta `Referenced Libraries` do projeto no Eclipse.

---

**Erro de Texto Cortado na `JLabel` no Swing (`setBounds`)**

Ao alterar o texto da `lblMysql` via código de `""` para `"MySQL Desconectado"`, se a largura configurada no `setBounds()` for muito pequena (ex: 26 pixels), a palavra ficará cortada ou invisível na tela.

* **Solução:** Na criação do componente, defina uma largura suficiente (mínimo de 120 pixels) no quarto parâmetro do `setBounds(X, Y, Largura, Altura)`.

---

**Esqueceu de Criar o Banco no MySQL Workbench**

Se a classe `Database.java` tentar conectar em `jdbc:mysql://localhost/blpdv` e o banco `blpdv` ainda não tiver sido criado no MySQL, o Java retornará a exceção `Unknown database 'blpdv'`.

* **Solução:** Execute o comando `CREATE DATABASE blpdv;` no MySQL Workbench antes de testar a aplicação Java.

---

## Conteúdo Complementar e Aprofundamento

**Exibindo a Data Atual dinamicamente no Cabeçalho (`lblData`)**

Para preencher a `lblData` do cabeçalho que criamos junto com o ícone do calendário, podemos adicionar o código de formatação de data direto dentro do construtor da classe `Main.java`:

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

// Trecho para incluir dentro do construtor do Main.java:
LocalDateTime hoje = LocalDateTime.now();
DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");

// Atualiza a Label da data criada no WindowBuilder
lblData.setText(hoje.format(formatoData));

```

---

**Resumo Relâmpago**

1. O JDBC possibilita a integração nativa entre aplicações Java e Bancos de Dados Relacionais.
2. O driver `mysql-connector-j-8.4.0.jar` precisa ser adicionado à pasta `lib` e ao *Build Path*.
3. A URL de conexão `jdbc:mysql://localhost/blpdv` define a tecnologia, o host e a base de dados.
4. O método `Class.forName()` carrega a classe do driver do MySQL na memória RAM do Java.
5. O método `DriverManager.getConnection()` realiza a autenticação e abre a sessão com o banco.
6. A função `testarConexao()` abre e fecha uma sessão rápida para verificar a disponibilidade do banco.
7. O layout do `contentPane` deve ser configurado como Absolute (`null`) para posicionamento exato.
8. Componentes `JLabel` com ícones (16x16 e 24x24) são adicionados ao rodapé e cabeçalho da janela.
9. A cor e o texto do ponto indicador (`•`) alternam dinamicamente entre verde (online) e vermelho (offline).
10. É indispensável definir uma largura adequada no `setBounds()` para evitar que mensagens de status sejam cortadas.

---

## Guia Rápido de Memorização

**Estrutura Base de Conexão JDBC**

```java
Class.forName("com.mysql.cj.jdbc.Driver");
Connection con = DriverManager.getConnection("jdbc:mysql://localhost/nome_banco", "usuario", "senha");

```

**Script Básico de Banco MySQL**

```sql
CREATE DATABASE blpdv DEFAULT CHARACTER SET utf8;
USE blpdv;
CREATE TABLE tabela ( id INT AUTO_INCREMENT PRIMARY KEY );

```

---

# Painel Lateral de Navegação, Refatoração de Escopo e Janelas Secundárias com `JDialog` (Projeto BL-PDV)


**Visão Geral**

Nesta aula, continuei a evolução da interface gráfica do sistema **BL-PDV**, avançando na organização estrutural e no design visual do programa.

Três grandes frentes foram trabalhadas nesta etapa:

1. **Refatoração do Escopo de Variáveis e Método Dinâmico de Data:** Promovi a variável `lblData` de variável local para **atributo de classe** (`private JLabel lblData`). Isso me permitiu criar o método modular `atualizarData()`, que obtém a data atual do sistema operacional via `LocalDate` e `DateTimeFormatter` e preenche o cabeçalho dinamicamente.
2. **Construção do Painel Lateral (`panelLateral`):** Utilizei um `JPanel` com layout absoluto para criar uma barra vertical de navegação. Adicionei a logo do sistema, os títulos (`BL-PDV` e `Sistema de PDV`), botões estilizados (`btnFornecedores` e `btnSobre`) e linhas divisórias de separação.
3. **Criação de Janelas Secundárias com `JDialog` (`Sobre.java`):** Aprendi a criar janelas de diálogo independentes usando a classe `JDialog`. Modelei uma tela de informações sobre o sistema contendo logotipo, autor, versão e descrição simplificada do software.

---

**Entendendo o Conceito**

## Escopo de Variáveis em Interfaces Gráficas (Local vs. Atributo)

Quando um componente visual (como um `JLabel` ou `JTextField`) é declarado **dentro do construtor**, ele é uma **variável local**. Isso significa que ele só existe enquanto o construtor estiver sendo executado. Se tentarmos criar um método fora do construtor (como o `atualizarData()`) para modificar o texto desse rótulo, o Java não encontrará a variável.

Para resolver isso, **promovemos a variável a um atributo de classe** (`private JLabel lblData`). Assim, o componente passa a ser um campo visível por todos os métodos dentro daquela classe.

```
+-------------------------------------------------------------------+
|                        CLASSE Main (JFrame)                       |
|                                                                   |
|  [ Atributos da Classe ]                                          |
|  private JLabel lblData;  <--- (Acessível por qualquer método)   |
|                                                                   |
|  public Main() {                                                  |
|      lblData = new JLabel("");                                    |
|      atualizarData();  <----------------------+                   |
|  }                                            |                   |
|                                               | (Chamada)         |
|  private void atualizarData() {               |                   |
|      lblData.setText(...);  <-----------------+                   |
|  }                                                                |
+-------------------------------------------------------------------+

```

---

## `JFrame` vs. `JDialog`

* **`JFrame` (Janela Principal):** É a janela dona da aplicação. Possui botões de minimizar, maximizar e fechar, e representa a tela principal do sistema.
* **`JDialog` (Janela de Diálogo / Secundária):** É uma janela auxiliar projetada para exibir mensagens, confirmações, sobrevisos ou formulários curtos. Geralmente não possui botão de minimizar e pode ser configurada como **modal** (bloqueia a interação com a janela principal até que seja fechada).

> **Analogia da Casa e da Janela Pop-up:**

O `JFrame` é a estrutura da sua casa inteira (a tela do PDV onde as vendas acontecem). O `JDialog` é um aviso de recado colado na porta de entrada (a tela "Sobre" ou uma caixa de confirmação de exclusão): ele aparece para passar uma informação rápida e depois é dispensado (`dispose()`).

---

**Conceitos Fundamentais**

## Promoção de Escopo de Componentes

Sempre que um componente Swing precisar ter seu valor alterado dinamicamente durante a execução (via eventos de botão, banco de dados ou relógios), ele **deve ser declarado como atributo de instância** no topo da classe.

## O Atributo `borderPainted(false)` em `JButton`

Por padrão, o Swing desenha uma borda cinza elevada em volta dos botões. Para criar botões com design plano moderno (*flat design*), definimos a propriedade `borderPainted` para `false`. O botão passa a exibir apenas o ícone, o texto e a cor de fundo limpa.

## A Classe `JDialog`

Classe do pacote `javax.swing` especializada em janelas secundárias.

* Utiliza o método `setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE)`, que fecha e destrói **apenas a janela de diálogo**, mantendo a janela principal (`JFrame`) aberta e rodando na memória.

---

### Código / Exemplos Práticos

**Arquivo 1: Classe Principal com Painel Lateral e Data (`Main.java`)**

```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Janela Principal da Aplicação BL-PDV contendo Menu Lateral e Data Dinâmica.
 * 
 * @author Bruss Loza
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    
    // ATRIBUTO PROMOVIDO: Acessível por métodos fora do construtor
    private JLabel lblData;

    // Objeto para manipulação e testes do Banco de Dados
    Database db = new Database();

    /**
     * Execução principal do programa.
     */
    public static void main(String[] args) {
        // Aplica o tema moderno do FlatLaf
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
     * Construtor da janela principal.
     */
    public Main() {
        setTitle("BL-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/blpvd.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // --- PAINEL LATERAL (MENU DE NAVEGAÇÃO) ---
        JPanel panelLateral = new JPanel();
        panelLateral.setBackground(new Color(40, 45, 60)); // Cor personalizada escura
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        // Logo (Carrinho de Compras)
        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/carrinho.png")));
        lblLogo.setBounds(10, 11, 48, 48);
        panelLateral.add(lblLogo);

        // Título BL-PDV
        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(Color.WHITE);
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(65, 11, 120, 30);
        panelLateral.add(lblBLPDV);

        // Subtítulo
        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(Color.LIGHT_GRAY);
        lblSistema.setFont(new Font("Arial", Font.PLAIN, 12));
        lblSistema.setBounds(65, 38, 120, 14);
        panelLateral.add(lblSistema);

        // Botão Fornecedores
        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 90, 176, 40);
        btnFornecedores.setBorderPainted(false); // Remove a borda padrão do botão
        panelLateral.add(btnFornecedores);

        // Divisória Decorativa
        JLabel lblDivisor = new JLabel("----------------------------------");
        lblDivisor.setForeground(Color.GRAY);
        lblDivisor.setBounds(10, 450, 176, 14);
        panelLateral.add(lblDivisor);

        // Botão Sobre
        JButton btnSobre = new JButton("Sobre");
        btnSobre.setFont(new Font("Arial", Font.BOLD, 15));
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 475, 176, 40);
        btnSobre.setBorderPainted(false);
        panelLateral.add(btnSobre);

        // --- RODAPÉ: STATUS DO BANCO DE DADOS ---
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);
        contentPane.add(lblStatus);

        // --- CABEÇALHO: DATA DO SISTEMA ---
        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(676, 11, 24, 36);
        contentPane.add(lblCalendario);

        // Instanciação da Label de Data (promovida a atributo)
        lblData = new JLabel("");
        lblData.setFont(new Font("Tahoma", Font.BOLD, 12));
        lblData.setBounds(710, 11, 74, 36);
        contentPane.add(lblData);

        // Teste de conexão ao carregar a janela
        if (db.testarConexao()) {
            System.out.println("Banco Conectado");
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            System.out.println("Erro na Conexão");
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        // Executa o método para atualizar a data da interface
        atualizarData();
    }

    /**
     * Método responsável por obter a data do SO e formatá-la no componente lblData.
     */
    private void atualizarData() {
        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String data = LocalDate.now().format(formatoData);
        lblData.setText(data);
    }
}

```

---

**Arquivo 2: Janela de Diálogo "Sobre" (`Sobre.java`)**

```java
package view;

import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

/**
 * Janela Secundária de Diálogo (JDialog) exibindo informações do sistema.
 * 
 * @author Bruss Loza
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {
        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Sobre dialog = new Sobre();
                    dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
                    dialog.setVisible(true);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Construtor da janela de diálogo Sobre.
     */
    public Sobre() {
        setTitle("Sobre");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Sobre.class.getResource("/img/sobre.png")));
        setModal(true); // Impede interação com a janela principal enquanto aberta
        setResizable(false);
        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        // Título
        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));
        lblBLPDV.setHorizontalAlignment(SwingConstants.CENTER);
        lblBLPDV.setBounds(10, 20, 234, 25);
        getContentPane().add(lblBLPDV);

        // Descrição do Sistema
        JLabel lblDescricao = new JLabel("Sistema para gestão em estoque e PDV");
        lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
        lblDescricao.setHorizontalAlignment(SwingConstants.CENTER);
        lblDescricao.setBounds(10, 55, 234, 20);
        getContentPane().add(lblDescricao);

        // Autor
        JLabel lblAutor = new JLabel("Autor: Bruss Loza");
        lblAutor.setFont(new Font("Arial", Font.PLAIN, 12));
        lblAutor.setBounds(20, 100, 200, 20);
        getContentPane().add(lblAutor);

        // Versão
        JLabel lblVersao = new JLabel("Versão 1.0");
        lblVersao.setFont(new Font("Arial", Font.PLAIN, 12));
        lblVersao.setBounds(20, 130, 200, 20);
        getContentPane().add(lblVersao);
    }
}

```

---

**Desmontando o Código**

**Desmontando o Método `atualizarData()`**

```java
private void atualizarData() {
    DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    String data = LocalDate.now().format(formatoData);
    lblData.setText(data);
}

```

1. **`DateTimeFormatter.ofPattern("dd/MM/yyyy")`**: Cria uma máscara de exibição visual contendo dia com 2 dígitos, mês com 2 dígitos e ano com 4 dígitos separados por barra.
2. **`LocalDate.now()`**: Captura a data exata do sistema operacional sem informações de horário.
3. **`.format(formatoData)`**: Aplica a máscara e converte o objeto de data para uma `String` formatada (ex: `"27/10/2026"`).
4. **`lblData.setText(data)`**: Altera o texto do componente `lblData` que foi declarado como **atributo de classe**.

---

**Desmontando a Janela `Sobre.java` (`JDialog`)**

```java
public class Sobre extends JDialog { ... }

```

1. **`extends JDialog`**: Indica que esta classe é uma janela de diálogo secundária e não um `JFrame` independente.
2. **`setModal(true)`**: Configuração essencial. Faz com que a janela assuma o foco total da tela, impedindo que o usuário clique no `JFrame` principal enquanto a tela "Sobre" estiver aberta.
3. **`getContentPane().setLayout(null)`**: Aplica o layout absoluto dentro da área de conteúdo do `JDialog`.

---

**Passo a Passo**

**Passo a Passo 1: Construindo o Painel Lateral (`panelLateral`) no WindowBuilder"**

1. No Eclipse, abra a classe `Main.java` e alterne para a aba **Design**.
2. Na paleta *Containers*, selecione **`JPanel`** e clique dentro do `contentPane`.
3. Na aba *Properties*:
* Em `variable`, renomeie para `panelLateral`.
* Em `bounds`, defina a posição e dimensão: $X=0, Y=0, \text{largura}=196, \text{altura}=538$.
* Em `background`, escolha uma cor de fundo escura (ex: RGB `40, 45, 60`).
* Em `layout`, altere para **`absolute`**.


4. **Adicionando Elementos no Painel:**
* Insira uma `JLabel` com a imagem `carrinho.png` (`lblLogo`).
* Insira uma `JLabel` com o texto `"BL-PDV"`, fonte **Arial, Bold, 25**, cor branca (`lblBLPDV`).
* Insira uma `JLabel` com o texto `"Sistema de PDV"`, fonte **Arial, Plain, 12**, cor cinza claro (`lblSistema`).


5. **Adicionando o Botão Fornecedores (`btnFornecedores`):**
* Selecione `JButton` na paleta e clique dentro do `panelLateral`.
* Em `variable`, defina `btnFornecedores`.
* Em `text`, digite `"Fornecedores"`.
* Em `icon`, selecione a imagem `fornecedor.png` (32x32).
* Clique no ícone de **Show advanced properties** (símbolo de engrenagem/filtro) e desmarque a propriedade **`borderPainted`** (defina como `false`).


6. **Adicionando a Divisória e o Botão Sobre (`btnSobre`):**
* Insira uma `JLabel` com uma sequência de traços (`------------------`) próximo ao rodapé do painel.
* Insira outro `JButton` abaixo da linha com o texto `"Sobre"`, ícone `sobre.png` (32x32), e também com `borderPainted = false`.

---

**Passo a Passo 2: Criando a Janela `JDialog` (`Sobre.java`) no Eclipse**

1. Clique com o botão direito no pacote `view` ➔ **New** ➔ **Other...**.
2. Expanda **WindowBuilder** ➔ **Swing Designer** ➔ selecione **JDialog** e clique em **Next**.
3. Nomeie a classe como **`Sobre`** e clique em **Finish**.
4. Abra a classe `Sobre.java` na aba **Design**:
* Selecione os botões padrão que o WindowBuilder cria na parte inferior (`OK` e `Cancel`) e **delete-os**.
* Clique na estrutura `javax.swing.JDialog` no painel *Components* e defina o tamanho em `bounds` para **270 x 370**.
* Na propriedade `title`, digite `"Sobre"`.
* Na propriedade `iconImage`, selecione a imagem `sobre.png`.
* Na propriedade `layout` do `getContentPane()`, mude para **`absolute`**.


5. **Adicionando os Textos da Tela Sobre:**
* Adicione a `JLabel` `lblBLPDV`: texto `"BL-PDV"`, alinhamento centralizado, Arial Bold 15.
* Adicione a `JLabel` `lblDescricao`: texto `"Sistema para gestão em estoque e PDV"`, alinhamento centralizado, Arial Bold 12.
* Adicione a `JLabel` `lblAutor`: texto `"Autor: Bruss Loza"`, Arial Plain 12.
* Adicione a `JLabel` `lblVersao`: texto `"Versão 1.0"`, Arial Plain 12.



---

## Tabelas Comparativas

**`JFrame` vs. `JDialog`**

| Característica | `JFrame` | `JDialog` |
| --- | --- | --- |
| **Tipo de Janela** | Janela principal da aplicação. | Janela de diálogo/secundária. |
| **Comportamento no Fechamento** | `EXIT_ON_CLOSE` (Encerra toda a aplicação). | `DISPOSE_ON_CLOSE` (Fecha apenas a janela atual). |
| **Modalidade** | Não pode ser modal. | Pode ser **Modal** (`setModal(true)`). |
| **Uso Típico** | Tela de vendas do PDV, Dashboard. | Tela "Sobre", Avisos, Formulários Pop-up. |

---

**Variável Local vs. Atributo de Classe em GUIs**

| Característica | Variável Local (Dentro do Construtor) | Atributo de Classe (`private`) |
| --- | --- | --- |
| **Declaração** | `JLabel lblData = new JLabel("");` | `private JLabel lblData;` (No topo da classe) |
| **Escopo** | Existe apenas durante a execução do construtor. | Visível por **todos os métodos** da classe. |
| **Acesso Externo** | Impossível acessar fora do bloco onde foi criada. | Permite modificação dinâmica por métodos como `atualizarData()`. |

---

## Erros Comuns e Cuidados

**Tentar Acessar uma Label em Outro Método sem Promovê-la a Atributo**

Se você tentar escrever `lblData.setText("...")` dentro de `atualizarData()` mantendo `JLabel lblData` como variável local do construtor, o compilador exibirá o erro:

* `lblData cannot be resolved to a variable`.
* **Solução:** Declare `private JLabel lblData;` no topo da classe (fora do construtor) e apenas instancie `lblData = new JLabel("")` dentro do construtor.

---

**Esquecer de Remover os Botões Padrão do `JDialog`**

O WindowBuilder cria uma barra inferior (`buttonPane`) com os botões `OK` e `Cancel` por padrão ao gerar um `JDialog`.

* Em janelas puramente informativas (como a tela "Sobre"), esses botões poluem a interface. Lembre-se de selecioná-los e apagá-los na aba Design.

---

**Não Configurar a Janela Secundária como Modal**

Se você abrir a janela `Sobre` sem definir `setModal(true)`, o usuário poderá clicar na janela principal do PDV atrás dela. A janela de diálogo ficará escondida atrás do programa principal, causando confusão.

---

## Conteúdo Complementar e Aprofundamento

**Ligando o Botão "Sobre" da Tela Principal à Abertura do `JDialog`**

Para fazer com que a janela `Sobre.java` abra automaticamente quando o usuário clicar no botão `btnSobre` da tela `Main.java`, adicionamos um evento de clique (**`ActionListener`**) ao botão:

```java
// Código para adicionar no construtor da classe Main.java:
btnSobre.addActionListener(new java.awt.event.ActionListener() {
    public void actionPerformed(java.awt.event.ActionEvent e) {
        // Instancia e exibe a janela de diálogo Sobre
        Sobre telaSobre = new Sobre();
        telaSobre.setLocationRelativeTo(null); // Centraliza a janela na tela
        telaSobre.setVisible(true);
    }
});

```

---

**Resumo Relâmpago**

1. Promover um componente a atributo (`private JLabel lblData`) permite alterá-lo em qualquer método da classe.
2. O método `atualizarData()` utiliza `LocalDate.now()` e `DateTimeFormatter` para capturar a data do sistema.
3. O painel lateral foi criado com `JPanel`, layout absoluto e cor de fundo personalizada (`#282D3C`).
4. Botões de menu (`JButton`) recebem ícones de 32x32 pixels e formatação de texto em destaque.
5. A propriedade `borderPainted(false)` remove a borda padrão do botão, deixando o design plano (*flat*).
6. A classe `JDialog` é utilizada para criar janelas secundárias e auxiliares no Java Swing.
7. Ao fechar um `JDialog`, a aplicação utiliza `DISPOSE_ON_CLOSE` para não encerrar o programa principal.
8. Definir `setModal(true)` no `JDialog` impede a interação com a janela principal enquanto a caixa estiver aberta.
9. O método `setLocationRelativeTo(null)` é utilizado para centralizar a janela no meio do monitor.
10. Janelas informativas de "Sobre" contêm nome do sistema, descrição, nome do autor e número da versão.

---

## Guia Rápido de Memorização

**Capturando e Formatando Data Atual**

```java
DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String dataHoje = LocalDate.now().format(formato);
lblData.setText(dataHoje);

```

**Abrindo um JDialog a partir de um Evento de Botão**

```java
Sobre tela = new Sobre();
tela.setLocationRelativeTo(null); // Centraliza na tela
tela.setVisible(true);            // Exibe a janela

```

---

# Eventos de Interface, Integração com o Sistema Operacional, Formulário de Fornecedores e Padrão Model (Projeto BL-PDV)


**Visão Geral**

Nesta aula, avancei significativamente na interatividade da interface gráfica e na arquitetura do sistema **BL-PDV**.

Aprimorei a janela `Sobre.java` transformando a interface estática em uma tela interativa. Aprendi a programar eventos de clique: o botão `OK` agora encerra a janela usando o método `dispose()`, e o rótulo do GitHub funciona como um **hiperlink real**, invocando a classe `java.awt.Desktop` para abrir o navegador padrão do sistema operacional diretamente na URL do meu repositório.

Também integrei a janela `Sobre` à tela principal (`Main.java`), adicionando o evento de clique no botão "Sobre" do menu lateral.

Na segunda metade da aula, dei início ao módulo de cadastros do sistema:

1. criei a nova janela de diálogo `FrmFornecedor.java` (`JDialog`) com campos de texto (`JTextField`) e rótulos (`JLabel`) para manipular dados de fornecedores;
2. criei o novo pacote `model` e a classe JavaBean `Fornecedor.java`, aplicando o conceito de **Padrão Model** para mapear em memória os campos da tabela `fornecedores` do banco de dados MySQL.

---

**Entendendo o Conceito**

## Programação Orientada a Eventos (Event-Driven Programming)

Em interfaces gráficas, o código não roda de forma sequencial do início ao fim. O sistema entra em estado de espera (*Event Loop*) aguardando uma ação do usuário (clique do mouse, digitação no teclado, movimento da janela).

Quando o usuário clica em um componente, um **Evento** é disparado. Para responder a esse evento, registramos um **Listener** (ouvidor) no componente, que executa um bloco de código específico.

* **`ActionListener`:** Usado principalmente para cliques em botões (`JButton`).
* **`MouseListener` / `MouseAdapter`:** Usado para capturar interações do mouse (clique, passagem do ponteiro, clique duplo) em componentes que não são botões padrão, como um `JLabel`.

---

## Integração com a Área de Trabalho (`java.awt.Desktop`)

A classe `Desktop` do Java permite que a aplicação interaja diretamente com os aplicativos nativos do sistema operacional do cliente (navegador web padrão, leitor de e-mail ou gerenciador de arquivos).

> **Analogia da Secretária:** Imagine que sua aplicação Java é um executivo em uma reunião. Quando ele precisa abrir uma página da web, ele não constrói um navegador dentro da sua sala; ele apenas pede para a secretária (`Desktop.getDesktop()`) abrir o navegador que já está instalado no computador e navegar até o endereço desejado (`browse(uri)`).

---

## A Camada Model no Padrão MVC

O pacote `model` representa a camada de dados da aplicação. A classe `Fornecedor.java` é um **JavaBean** ou **DTO (Data Transfer Object)**. Ela não possui inteligência visual nem código de banco de dados; ela serve unicamente como um "container" trancado (atributos privados com Getters e Setters) para transportar as informações de um fornecedor entre a tela visual (`view`) e o banco de dados (`database`).

```
+------------------------------------+        +------------------------------------+
|            CAMADA VIEW             |        |            CAMADA MODEL            |
|       (frmFornecedor.java)         |        |          (Fornecedor.java)         |
|                                    |        |                                    |
| [TextID]    -> "1"                 |        | private int idFornecedor = 1;      |
| [TextNome]  -> "Empresa X"         | -----> | private String nome = "Empresa X"; |
| [TextFone]  -> "11 9999-9999"      |        | private String fone = "...";       |
|                                    |        | (Getters & Setters)                |
+------------------------------------+        +------------------------------------+

```

---

**Conceitos Fundamentais**

## O Método `dispose()`

Diferente de `System.exit(0)` (que encerra todo o programa Java e fecha todas as janelas), o método `dispose()` libera os recursos gráficos da janela atual e fecha **apenas a janela especificada**, mantendo as demais telas ativas.

## O Método `setLocationRelativeTo(null)`

Quando inserido no construtor de uma janela (`JFrame` ou `JDialog`), este comando instrui o sistema operacional a calcular as dimensões do monitor e posicionar a janela **exatamente no centro da tela**.

## As Classes `java.awt.Desktop` e `java.net.URI`

* **`URI` (Uniform Resource Identifier):** Representa e valida a sintaxe do endereço web (ex: `"[https://github.com/lbruss](https://github.com/lbruss)"`).
* **`Desktop.getDesktop().browse(uri)`:** Abre o navegador web padrão do SO e carrega a URI informada.

## Campos Desabilitados em Formulários (`setEnabled(false)`)

No formulário `FrmFornecedor`, o campo `textID` e seu rótulo foram configurados com `setEnabled(false)`. Isso impede que o operador digite um código manualmente, pois a chave primária (`idFornecedor`) é gerada automaticamente pelo banco de dados via `AUTO_INCREMENT`.

---

### Código / Exemplos Práticos

**Exemplo 1: Janela de Diálogo Interativa (`Sobre.java`)**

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

/**
 * Janela de diálogo 'Sobre' com interatividade de links e modo escuro.
 * 
 * @author Bruss Loza
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Execução de teste individual da janela Sobre.
     */
    public static void main(String[] args) {
        // Ativa o visual escuro do FlatLaf para testes
        FlatDarkLaf.setup();

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Construtor da janela Sobre.
     */
    public Sobre() {
        setTitle("Sobre");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Sobre.class.getResource("/img/sobre.png")));
        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        // Rótulos do Cabeçalho
        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setHorizontalAlignment(SwingConstants.CENTER);
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));
        lblBLPDV.setBounds(74, 11, 90, 24);
        getContentPane().add(lblBLPDV);

        JLabel lblDescricao = new JLabel("Sistema para gestão de estoque e PDV");
        lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
        lblDescricao.setBounds(10, 46, 235, 14);
        getContentPane().add(lblDescricao);

        JLabel lblAutor = new JLabel("Autor: Bruss Loza");
        lblAutor.setFont(new Font("Arial", Font.BOLD, 12));
        lblAutor.setBounds(10, 71, 150, 14);
        getContentPane().add(lblAutor);

        JLabel lblVersao = new JLabel("Versão 1.0");
        lblVersao.setFont(new Font("Arial", Font.BOLD, 14));
        lblVersao.setBounds(10, 96, 100, 14);
        getContentPane().add(lblVersao);

        // Ícones de Licença e Repositório
        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(Sobre.class.getResource("/img/mit.png")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(Sobre.class.getResource("/img/github.png")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        // Hiperlink do GitHub com Evento de Clique do Mouse
        JLabel lblRepositorio = new JLabel("github.com/lbruss");
        lblRepositorio.setFont(new Font("Tahoma", Font.PLAIN, 11));
        lblRepositorio.setBounds(50, 233, 150, 17);
        
        // Registra o evento de clique no rótulo
        lblRepositorio.addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                link("https://github.com/lbruss");
            }
        });
        getContentPane().add(lblRepositorio);

        // Botão OK com Evento de Fechamento da Tela
        JButton btnOK = new JButton("OK");
        btnOK.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Descarta e fecha apenas a janela atual (Sobre)
                dispose();
            }
        });
        btnOK.setBounds(85, 285, 89, 23);
        getContentPane().add(btnOK);

        // Centraliza a janela no centro da tela ao abrir
        setLocationRelativeTo(null);
    }

    /**
     * Método utilitário para abrir URLs externas no navegador padrão do SO.
     * 
     * @param url Endereço web completo (ex: https://github.com/...)
     */
    private void link(String url) {
        Desktop desktop = Desktop.getDesktop();
        try {
            URI uri = new URI(url);
            desktop.browse(uri); // Abre a URI no navegador nativo
        } catch (Exception e) {
            System.err.println("Erro ao abrir o navegador: " + e.getMessage());
        }
    }
}

```

---

**Exemplo 2: Atualização da Tela Principal com Evento (`Main.java`)**

```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Janela Principal conectada às janelas secundárias através de eventos.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre; // Promovido a atributo para gerenciar propriedades

    Database db = new Database();

    public static void main(String[] args) {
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

    public Main() {
        setTitle("BL-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/blpvd.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Painel Lateral
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblBLPDV);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(new Color(255, 255, 255));
        lblSistema.setBounds(84, 45, 100, 30);
        panelLateral.add(lblSistema);

        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);
        panelLateral.add(lblDivisor);

        // Botão Sobre com evento configurado
        btnSobre = new JButton("Sobre");
        btnSobre.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Instancia e abre a janela de diálogo Sobre
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });
        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 479, 176, 48);
        panelLateral.add(btnSobre);

        // Rodapé de Status do Banco
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);
        contentPane.add(lblStatus);

        // Cabeçalho de Data
        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);
        contentPane.add(lblData);

        if (db.testarConexao()) {
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {
        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String data = LocalDate.now().format(formatoData);
        lblData.setText(data);
    }
}

```

---

**Exemplo 3: Formulário de Cadastro de Fornecedores (`FrmFornecedor.java`)**

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Interface gráfica (Formulário) para o Cadastro de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;
    
    // Componentes de entrada de texto declarados como atributos
    private JTextField textID;
    private JTextField textNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JTextField textSite;

    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null); // Centraliza na tela

        // Campo ID (Desabilitado)
        JLabel lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 30, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false); // Impede edição direta do operador
        textID.setBounds(57, 10, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        // Campo Nome
        JLabel lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);

        // Campo Fone
        JLabel lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 150, 20);
        getContentPane().add(textFone);

        // Campo Email
        JLabel lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);

        // Campo Site
        JLabel lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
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

**Exemplo 4: Classe de Modelo de Dados (`Fornecedor.java`)**

```java
package model;

/**
 * JavaBean que representa o Modelo de Dados da tabela 'fornecedores'.
 * 
 * @author Bruss Loza
 */
public class Fornecedor {

    // Atributos privados correspondentes às colunas da tabela MySQL
    private int idFornecedor;
    private String nome;
    private String fone;
    private String email;
    private String site;

    // --- GETTERS E SETTERS ---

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

**Desmontando o Código**

**Desmontando a Abertura de Link Web (`link(String url)`)**

```java
private void link(String url) {
    Desktop desktop = Desktop.getDesktop();
    try {
        URI uri = new URI(url);
        desktop.browse(uri);
    } catch (Exception e) {
        System.out.println(e);
    }
}

```

1. **`Desktop desktop = Desktop.getDesktop();`**: Obtém a instância compartilhada da área de trabalho do sistema operacional atual.
2. **`URI uri = new URI(url);`**: Valida a String `"[https://github.com/lbruss](https://github.com/lbruss)"` e constrói um objeto do tipo `URI`.
3. **`desktop.browse(uri);`**: Solicita ao SO que inicie a aplicação associada ao protocolo `https://` (o navegador padrão).
4. **`try-catch`**: É obrigatório porque a conversão da URI pode lançar a exceção `URISyntaxException` ou o SO pode não suportar a ação (`IOException`).

---

**Desmontando o Fechamento da Janela com `dispose()`**

```java
btnOK.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        dispose();
    }
});

```

1. **`btnOK.addActionListener(...)`**: Anexa um listener de evento de clique ao botão OK.
2. **`actionPerformed(ActionEvent e)`**: Método executado automaticamente no instante do clique.
3. **`dispose();`**: Destrói o objeto da janela `Sobre` e libera a memória alocada, deixando a janela `Main` aberta em segundo plano.

---

**Passo a Passo**

**Passo a Passo 1: Adicionando Evento de Mouse no Rótulo do GitHub no WindowBuilder**

1. Na aba **Design** do arquivo `Sobre.java`, selecione o rótulo `lblRepositorio`.
2. Clique com o botão direito sobre ele ➔ **Add event handler** ➔ **mouse** ➔ **mouseClicked**.
3. O Eclipse criará o método `mouseClicked(MouseEvent e)` no código-fonte.
4. Dentro do método gerado, insira a chamada: `link("[https://github.com/lbruss](https://github.com/lbruss)");`.

---

**Passo a Passo 2: Criando o Formulário `FrmFornecedor` no Eclipse**

1. Clique com o botão direito no pacote `view` ➔ **New** ➔ **Other...** ➔ **WindowBuilder** ➔ **Swing Designer** ➔ **JDialog**.
2. Defina o nome como `FrmFornecedor` (seguindo a convenção *PascalCase*).
3. Na aba **Design**:
* Defina as dimensões da janela para **680 x 480**.
* Configure `resizable = false` e defina a imagem de ícone `fornecedor.png`.
* Mude o layout do `getContentPane()` para **`absolute`**.


4. **Criando os Campos do Formulário:**
* Adicione `lblID` e `textID`. Selecione ambos e marque a propriedade `enabled` como **`false`**.
* Adicione os pares de `JLabel` e `JTextField` para: `Nome`, `Fone`, `Email` e `Site`.

---

**Passo a Passo 3: Criando a Camada Model (`Fornecedor.java`)**

1. No painel *Package Explorer*, clique com o botão direito na pasta `src` ➔ **New** ➔ **Package**.
2. Nomeie o pacote como **`model`**.
3. Clique com o botão direito no pacote `model` ➔ **New** ➔ **Class**.
4. Nomeie a classe como **`Fornecedor`**.
5. Declare os atributos privados com os mesmos nomes das colunas da tabela MySQL (`idFornecedor`, `nome`, `fone`, `email`, `site`).
6. Gere os métodos Getters e Setters (*Botão direito no editor ➔ Source ➔ Generate Getters and Setters*).

---

## Tabelas Comparativas

**`ActionListener` vs. `MouseAdapter`**

| Recurso | `ActionListener` | `MouseAdapter` / `MouseListener` |
| --- | --- | --- |
| **Foco de Uso** | Botões (`JButton`), Menus (`JMenuItem`). | Componentes genéricos (`JLabel`, `JPanel`, Imagens). |
| **Evento Principal** | Clique de ação padrão (`actionPerformed`). | Múltiplos eventos de mouse (`mouseClicked`, `mouseEntered`, `mouseExited`). |
| **Uso Comum no PDV** | Disparar ações de botões como "Salvar" ou "OK". | Transformar textos e imagens em links clicáveis. |

---

**Ações de Encerramento de Janela**

| Comando | O que faz no Sistema? | Aplicação Ideal |
| --- | --- | --- |
| **`dispose()`** | Destrói **apenas a janela atual**, mantendo as demais abertas. | Janelas secundárias (`JDialog`) como "Sobre" e "Cadastro". |
| **`setVisible(false)`** | Apenas **oculta a janela** da tela, mas mantém o objeto na memória RAM. | Janelas que precisam ser reaproveitadas rapidamente sem recalcular componentes. |
| **`System.exit(0)`** | **Encerra totalmente a JVM** e mata a aplicação inteira. | Botão de Sair da Tela Principal (`JFrame`). |

---

## Erros Comuns e Cuidados

**Nomenclatura de Classes Java (`frmFornecedor` vs `FrmFornecedor`)**

Na convenção oficial da linguagem Java, todas as classes devem começar obrigatoriamente com **letra maiúscula** (*PascalCase*).

* **Incorreto:** `public class frmFornecedor extends JDialog`
* **Correto:** `public class FrmFornecedor extends JDialog`

**Esquecer de Tratar Exceções ao Usar `Desktop.getDesktop()`**

Tentar abrir uma URL sem o bloco `try-catch` gerará erro de compilação, pois o método `.browse()` dispara exceções checadas (`IOException` e `URISyntaxException`).


---

##  Conteúdo Complementar e Aprofundamento

**Aprofundando a Arquitetura MVC (Model-View-Controller)**

Com a criação do pacote `model`, iniciamos a estruturação de um sistema profissional em **camadas**:

1. **`view` (Visão):** Contém as janelas `Main.java`, `Sobre.java` e `FrmFornecedor.java`. Responsável apenas pela interface visual e interação com o usuário.
2. **`model` (Modelo):** Contém a classe `Fornecedor.java`. Responsável pela representação dos dados na memória.
3. **`database` (Persistência / DAO):** Contém a classe `Database.java`. Responsável por conversar diretamente com o servidor MySQL.

Essa separação impede que o código de banco de dados fique misturado com os botões da tela, facilitando modificações futuras sem quebrar a interface gráfica.

---

**Resumo Relâmpago**

1. O método `dispose()` fecha e libera os recursos da janela atual sem encerrar o programa.
2. O comando `setLocationRelativeTo(null)` centraliza a janela no meio da tela do monitor.
3. Eventos de botões são capturados via `ActionListener` através do método `actionPerformed()`.
4. Eventos em componentes de texto ou imagem utilizam o escutador `MouseAdapter` com `mouseClicked()`.
5. A classe `java.awt.Desktop` permite abrir o navegador nativo do SO a partir de uma `URI`.
6. O botão "Sobre" na janela `Main` foi conectado para instanciar e exibir a caixa `Sobre`.
7. A janela `FrmFornecedor` (`JDialog`) foi criada para receber os dados cadastrais de fornecedores.
8. Campos de chave primária (`textID`) recebem `setEnabled(false)` por serem autoincrementados pelo banco.
9. O pacote `model` armazena as classes JavaBeans que mapeiam as tabelas da base de dados.
10. A classe `Fornecedor.java` utiliza atributos privados com Getters e Setters para proteger o transporte dos dados.

---

## Guia Rápido de Memorização

**Abrir URL Externa no Navegador**

```java
Desktop.getDesktop().browse(new URI("https://github.com/lbruss"));

```

**Fechar Janela Secundária**

```java
dispose();

```

**Centralizar Janela na Tela**

```java
setLocationRelativeTo(null);

```

---

# Validação de Campos (PlainDocument), Camada Controller (CRUD) e Inserção de Dados via JDBC (Projeto BL-PDV)

**Visão Geral**

Nesta aula, dei um salto fundamental na arquitetura do sistema **BL-PDV**: implementei a camada de negócio (**Controller**) e conectei o formulário de fornecedores ao banco de dados MySQL para realizar a primeira operação de um **CRUD** (Create, Read, Update, Delete) — a **inserção de dados (Create)**.

Para garantir a integridade dos dados antes mesmo que eles cheguem ao banco, criei uma classe utilitária personalizada (`Validador`) que estende `PlainDocument`. Ela limita a quantidade máxima de caracteres e restringe o tipo de dado digitado nos campos de texto (`JTextField`).

Além disso:

1. criei a classe `FornecedorController` no pacote `controller`, utilizando `PreparedStatement` com comandos SQL parametrizados para evitar falhas de segurança;
2. conectei a tela `FrmFornecedor` à camada Controller, adicionando validações de campos obrigatórios com `isBlank()` e `requestFocus()`;
3. configurei a janela do formulário para o modo **modal** (`setModal(true)`), bloqueando a janela principal enquanto o cadastro está aberto;
4. aprimorei a experiência do usuário (UX) adicionando o cursor em formato de mãozinha (`HAND_CURSOR`) e textos de dica (`ToolTipText`) nos botões;
5. validei a persistência dos dados realizando consultas `SELECT * FROM fornecedores;` no **MySQL Workbench**.

---

**Entendendo o Conceito**

## Validação de Entrada com `PlainDocument`

No Java Swing, o comportamento padrão de um `JTextField` permite que o usuário digite quantos caracteres quiser. Se o campo de telefone no banco de dados suporta no máximo 20 caracteres e o usuário digitar 25, o banco disparará uma exceção de estouro de limite (*Data truncation*).

Para evitar isso, usamos a classe `PlainDocument`. Ela intercepta cada caractere **antes** de ele ser desenhado na tela.

> **Analogia da Catraca Inteligente:**
O `PlainDocument` funciona como uma catraca com contador e detector de metal na entrada de um evento. Se a catraca atingir o limite de pessoas (número máximo de caracteres) ou detectar um item não permitido (letras onde só deveriam entrar números), a catraca simplesmente não gira e a entrada é bloqueada na hora.

---

## O Padrão MVC em Ação (Model-View-Controller)

Nesta aula, a arquitetura em três camadas do sistema ficou totalmente funcional:

```
+---------------------+           +---------------------+           +--------------------------+
|     CAMADA VIEW     |  (Objeto) |    CAMADA MODEL     |  (Objeto) |    CAMADA CONTROLLER     |
|   (FrmFornecedor)   | --------> |    (Fornecedor)     | --------> |  (FornecedorController)  |
|  [Interface Visual] |           | [Transporte Dados]  |           |   [Regra de Negócio/SQL] |
+---------------------+           +---------------------+           +--------------------------+
                                                                                  |
                                                                                  | (PreparedStatement)
                                                                                  v
                                                                    +--------------------------+
                                                                    |     BANCO DE DADOS       |
                                                                    |     (MySQL - blpdv)      |
                                                                    +--------------------------+

```

1. **View (`FrmFornecedor`):** Captura os dados digitados nos campos, valida se os obrigatórios foram preenchidos e monta o objeto `Fornecedor`.
2. **Model (`Fornecedor`):** Carrega os dados encapsulados via Getters e Setters.
3. **Controller (`FornecedorController`):** Recebe o objeto Model, abre a conexão com o banco, monta a query SQL parametrizada (`?`) e executa o salvamento.

---

## Segurança no Banco com `PreparedStatement`

Em vez de concatenar Strings diretamente no SQL (ex: `"INSERT INTO ... VALUES ('" + nome + "')"`), utilizamos a interface **`PreparedStatement`** com curingas (`?`).

> **Analogia dos Envelopes Numerados:**
Imaginar a instrução SQL com `?` é como enviar uma carta para o banco de dados com envelopes numerados lacrados (`?1`, `?2`, `?3`, `?4`). O banco compila o comando SQL primeiro e só depois insere o conteúdo dos envelopes nas posições certas. Isso impede que comandos maliciosos digitados pelo usuário sejam executados como código SQL (**Prevenção contra SQL Injection**).

---

**Conceitos Fundamentais**

## Interceptação via `insertString()`

O método `insertString(int ofs, String str, AttributeSet a)` da classe `PlainDocument` é disparado sempre que um novo caractere é inserido no campo. Se chamarmos `super.insertString()`, o texto é aceito e exibido; se dermos um `return` antecipado, o caractere é descartado.

## Expressões Regulares (RegEx) para Filtros

Utilizamos expressões regulares no `Validador` para verificar a validade da digitação:

* **`str.matches("[0-9]+")`**: Permite apenas números inteiros de 0 a 9.
* **`novoTexto.matches("[0-9]*([,.][0-9]*)?")`**: Permite apenas números com no máximo um separador decimal (ponto ou vírgula).

## Validação com `isBlank()` e `requestFocus()`

* **`text.getText().isBlank()`**: Verifica se o campo está vazio ou se contém apenas espaços em branco (recurso do Java 11+).
* **`text.requestFocus()`**: Coloca o cursor de digitação piscando diretamente dentro do campo incorreto, melhorando a agilidade do operador.

## Janelas Modais (`setModal(true)`)

Ao definir `setModal(true)` em um `JDialog`, a janela assume controle total. O usuário fica impossibilitado de clicar na janela principal (`Main`) atrás dela até que a janela modal seja fechada.

---

### Código / Exemplos Práticos

**Arquivo 1: Classe Utilitária de Validação de Campos (`Validador.java`)**

```java
package utils;

import javax.swing.text.AttributeSet;
import javax.swing.text.BadLocationException;
import javax.swing.text.PlainDocument;

/**
 * Classe utilitária para limitação de caracteres e filtro de tipos em JTextFields.
 * 
 * @author Bruss Loza
 */
public class Validador extends PlainDocument {

    private static final long serialVersionUID = 1L;
    private int limite;
    private String tipo;

    /**
     * Construtor para limitação simples de caracteres (tipo padrão: texto).
     * 
     * @param limite Quantidade máxima de caracteres permitidos
     */
    public Validador(int limite) {
        super();
        this.limite = limite;
        this.tipo = "texto";
    }

    /**
     * Construtor para limitação de caracteres e tipo específico.
     * 
     * @param limite Quantidade máxima de caracteres
     * @param tipo Tipo de validação ("texto", "inteiro", "decimal")
     */
    public Validador(int limite, String tipo) {
        super();
        this.limite = limite;
        this.tipo = tipo;
    }

    @Override
    public void insertString(int ofs, String str, AttributeSet a) throws BadLocationException {
        // Se o texto inserido for nulo, encerra a execução
        if (str == null) {
            return;
        }

        // Verifica se o tamanho atual + novo texto excede o limite estipulado
        if (getLength() + str.length() > limite) {
            return;
        }

        // Validação por tipo de conteúdo
        if (tipo.equals("texto")) {
            super.insertString(ofs, str, a);
            
        } else if (tipo.equals("inteiro")) {
            // Aceita somente dígitos numéricos de 0 a 9 (não aceita números negativos)
            if (str.matches("[0-9]+")) {
                super.insertString(ofs, str, a);
            }
            
        } else if (tipo.equals("decimal")) {
            // Monta o texto como ficaria após a inserção para validar a máscara
            String textoAtual = getText(0, getLength());
            String novoTexto = textoAtual.substring(0, ofs) + str + textoAtual.substring(ofs);

            // Permite dígitos e apenas um ponto ou vírgula como separador decimal
            if (novoTexto.matches("[0-9]*([,.][0-9]*)?")) {
                super.insertString(ofs, str, a);
            }
        }
    }
}

```

---

**Arquivo 2: Camada Controller do Fornecedor (`FornecedorController.java`)**

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Fornecedor;

/**
 * Classe responsável por intermediar as regras de negócio e operações CRUD de Fornecedores.
 * 
 * @author Bruss Loza
 */
public class FornecedorController {

    // Instanciação da classe de banco de dados
    private Database database = new Database();

    // =========================================================================
    // MÉTODO CRUD: ADICIONAR FORNECEDOR
    // =========================================================================
    
    /**
     * Insere um novo registro de Fornecedor na tabela 'fornecedores' do MySQL.
     * 
     * @param fornecedor Objeto Model preenchido com os dados da tela
     */
    public void adicionar(Fornecedor fornecedor) {
        // SQL com parâmetros posicionais (?) para prevenção de SQL Injection
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // Substituição dos parâmetros ? pelos valores do objeto Model
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            // Executa o comando de inserção no banco de dados
            stmt.executeUpdate();

            // Encerra os recursos de conexão
            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor no banco: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

---

**Arquivo 3: Formulário de Cadastro de Fornecedor (`FrmFornecedor.java`)**

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Formulário Modal para Cadastro de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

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
     * Teste de execução direta da janela.
     */
    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Construtor da tela de fornecedores.
     */
    public FrmFornecedor() {
        setModal(true); // Bloqueia a janela principal enquanto esta estiver aberta
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null); // Centraliza a janela na tela

        // Instanciação dos objetos da camada MVC
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // Componentes do Campo ID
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

        // Componentes do Campo Nome + Validação
        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto")); // Máximo 50 caracteres

        // Componentes do Campo Fone + Validação
        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20)); // Máximo 20 caracteres

        // Componentes do Campo Email + Validação
        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50)); // Máximo 50 caracteres

        // Componentes do Campo Site
        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);

        // BOTÃO ADICIONAR E EVENTO DE SALVAMENTO
        btnAdicionar = new JButton("");
        btnAdicionar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Validação de campos obrigatórios
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
                    textNome.requestFocus(); // Aponta o foco para o campo Nome
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor.");
                    textFone.requestFocus();
                } else {
                    // Transferência dos dados da tela para o objeto Model
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    // Envio do objeto Model para a camada Controller
                    controller.adicionar(fornecedor);

                    // Mensagem de confirmação
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAdicionar.setToolTipText("Adicionar");
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png")));
        btnAdicionar.setBounds(29, 338, 89, 73);
        getContentPane().add(btnAdicionar);
    }
}

```

---

**Arquivo 4: Janela Principal com Integração do Menu (`Main.java`)**

```java
package view;

import java.awt.Color;
import java.awt.Cursor;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Tela principal conectada à abertura de formulários do sistema.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre;

    Database db = new Database();

    public static void main(String[] args) {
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

    public Main() {
        setTitle("BL-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/blpvd.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Painel Lateral de Navegação
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblBLPDV);

        // BOTÃO FORNECEDORES COM CURSOR E EVENTO DE ABERTURA
        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Instancia e abre o formulário de Fornecedores em modo modal
                FrmFornecedor fornecedor = new FrmFornecedor();
                fornecedor.setVisible(true);
            }
        });
        btnFornecedores.setToolTipText("Fornecedor");
        btnFornecedores.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(Color.WHITE);
        lblSistema.setBounds(84, 45, 100, 30);
        panelLateral.add(lblSistema);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);
        panelLateral.add(lblDivisor);

        // BOTÃO SOBRE
        btnSobre = new JButton("Sobre");
        btnSobre.setToolTipText("Sobre");
        btnSobre.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnSobre.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });
        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 479, 176, 48);
        panelLateral.add(btnSobre);

        // Rodapé e Cabeçalho
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);
        contentPane.add(lblStatus);

        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);
        contentPane.add(lblData);

        if (db.testarConexao()) {
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {
        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String data = LocalDate.now().format(formatoData);
        lblData.setText(data);
    }
}

```

---

**Desmontando o Código**

**Desmontando o `PreparedStatement` no `FornecedorController`**

```java
String sql = "INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)";
PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());

stmt.executeUpdate();

```

1. **`VALUES (?, ?, ?, ?)`**: Os pontos de interrogação reservam espaço na instrução compilada no banco.
2. **`stmt.setString(1, fornecedor.getNome());`**: Substitui o **primeiro `?**` pela String retornada por `getNome()`. **Atenção:** No JDBC, os índices dos parâmetros do `PreparedStatement` começam em **1**, e não em 0!
3. **`stmt.executeUpdate();`**: Método utilizado para executar comandos SQL que **modificam a base de dados** (INSERT, UPDATE, DELETE). Retorna a quantidade de linhas afetadas.
4. **`stmt.close(); con.close();`**: Libera o objeto de instrução e fecha a sessão TCP ativada com o servidor MySQL.

---

**Desmontando o Evento do Botão Adicionar em `FrmFornecedor`**

```java
if (textNome.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
    textNome.requestFocus();
} else {
    fornecedor.setNome(textNome.getText());
    // ...
    controller.adicionar(fornecedor);
    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
}

```

1. **`textNome.getText().isBlank()`**: Garante que o usuário não cadastre um fornecedor sem nome ou preenchido apenas com espaços em branco.
2. **`textNome.requestFocus()`**: Força a interface visual a colocar o cursor de digitação piscando na caixa `textNome`.
3. **`fornecedor.setNome(...)`**: Lê os componentes visuais da `View` e transfere seus conteúdos para a classe `Model`.
4. **`controller.adicionar(fornecedor)`**: Invoca o método da camada de controle passando o modelo preenchido.
5. **`JOptionPane.showMessageDialog(...)`**: Exibe uma caixa de diálogo avisando que a operação foi concluída.

---

**Passo a Passo**

**Passo a Passo: Teste Completo de Inserção e Verificação no Workbench**

1. **Passo 1: Executar a Aplicação no Eclipse:**
* Abra a classe `Main.java` e pressione `Ctrl + F11`.


2. **Passo 2: Navegar até o Cadastro:**
* Na tela principal do PDV, passe o mouse sobre o botão **Fornecedores** (observe o cursor mudando para a mãozinha `HAND_CURSOR`) e clique.


3. **Passo 3: Preencher o Formulário Modal:**
* Tente clicar na janela principal atrás (observe que a tela `FrmFornecedor` bloqueia o clique por ser modal).
* Digite o nome do fornecedor (ex: `"Distribuidora Tatuapé"`). Tente digitar um texto com mais de 50 caracteres (observe que o `Validador` impede a digitação do 51º caractere).
* Preencha o telefone (ex: `"11 2222-3333"`), e-mail e site.


4. **Passo 4: Confirmar o Salvamento:**
* Clique no botão **Adicionar**.
* Observe a mensagem de confirmação: `"Fornecedor adicionado com sucesso."`.


5. **Passo 5: Validar a Persistência no MySQL Workbench:**
* Abra o MySQL Workbench e conecte-se à base local.
* Digite os comandos na aba Query:



```sql
     USE blpdv;
     SELECT * FROM fornecedores;
     

```

* Pressione `Ctrl + Shift + Enter`.
* **Resultado Esperado:** A tabela de resultados exibirá o fornecedor cadastrado com o `idFornecedor` autoincrementado (ex: `ID 1`), confirmando a integração completa entre View, Model, Controller e Banco de Dados!

---

## Tabelas Comparativas

**Tipos de Validação Suportados pela Classe `Validador`**

| Tipo Configurado | RegEx Utilizada | Comportamento no Campo de Texto |
| --- | --- | --- |
| **`"texto"`** | *(Sem filtro de tipo)* | Permite letras, números, símbolos e acentos até o limite de caracteres. |
| **`"inteiro"`** | `"[0-9]+"` | Permite **apenas dígitos de 0 a 9**. Rejeita letras, espaços e sinais de menos (`-`). |
| **`"decimal"`** | `"[0-9]*([,.][0-9]*)?"` | Permite dígitos e **no máximo um ponto ou vírgula** como separador decimal. |

---

**`executeUpdate()` vs. `executeQuery()` em JDBC**

| Método JDBC | Para quais comandos SQL serve? | O que retorna? |
| --- | --- | --- |
| **`executeUpdate()`** | `INSERT`, `UPDATE`, `DELETE` | Retorna um inteiro (`int`) indicando quantas linhas foram alteradas na tabela. |
| **`executeQuery()`** | `SELECT` | Retorna um objeto **`ResultSet`** contendo os dados consultados do banco. |

---

## Erros Comuns e Cuidados

**Erro de Índice em `PreparedStatement` (`SQLIndexOutOfBoundsException`)**

No JDBC, a contagem dos parâmetros `?` começa em **1** (e não em 0, como nos vetores do Java).

```java
// ❌ INCORRETO (Dispara exceção Parameter index out of bounds):
stmt.setString(0, fornecedor.getNome());

// ✅ CORRETO (Primeiro parâmetro '?' da query):
stmt.setString(1, fornecedor.getNome());

```

---

**Esquecer de Tratar o Tratamento de Erros no Catch do Controller**

No rascunho original, o bloco `catch` trazia a instrução `System.out.println(2);`. Em ambientes reais, isso esconde a falha do desenvolvedor.

* **Solução:** Substitua por `e.printStackTrace();` ou `System.err.println(...)` para visualizar a mensagem real de erro do SQL no console do Eclipse.

---

**Falha de Extensão das Imagens (`.jpg` vs `.png`)**

Ao carregar imagens via `getResource("/img/adicionar.jpg")`, se a imagem gravada na pasta `img` for `.png`, o Java não encontrará o arquivo e o botão ficará sem ícone.

* **Cuidado:** Verifique a extensão exata dos arquivos na pasta `img`.

---

## Conteúdo Complementar e Aprofundamento

**Limpando os Campos da Tela Após o Cadastro**

Após salvar um fornecedor com sucesso, uma excelente prática de usabilidade (UX) é **limpar todos os campos de texto** e reposicionar o foco no campo `textNome` para permitir um novo cadastro sem ter que apagar o texto antigo manualmente:

```java
// Método utilitário para incluir na classe FrmFornecedor.java:
private void limparCampos() {
    textID.setText("");
    textNome.setText("");
    textFone.setText("");
    textEmail.setText("");
    textSite.setText("");
    textNome.requestFocus(); // Coloca o cursor piscando no campo Nome
}

// Como chamar dentro da ação do botão Adicionar:
controller.adicionar(fornecedor);
JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
limparCampos(); // Limpa a tela para o próximo cadastro

```

---

**Resumo Relâmpago**

1. A classe `Validador` estende `PlainDocument` para limitar caracteres e filtrar tipos em `JTextFields`.
2. A interceptação de caracteres ocorre no método `insertString()` antes da exibição na tela.
3. A camada `controller.FornecedorController` contém a regra de negócio e os métodos de banco (CRUD).
4. O uso de `PreparedStatement` com parâmetros `?` impede ataques de SQL Injection no banco de dados.
5. Os índices dos parâmetros `?` no `PreparedStatement` iniciam em 1 (`stmt.setString(1, ...)`).
6. O método `stmt.executeUpdate()` é utilizado para executar comandos `INSERT`, `UPDATE` e `DELETE`.
7. O método `isBlank()` verifica se um campo de texto está vazio ou preenchido apenas com espaços.
8. O método `text.requestFocus()` posiciona o cursor de digitação diretamente no campo desejado.
9. Janelas modais (`setModal(true)`) impedem a interação com outras telas até que o diálogo seja fechado.
10. O teste final no MySQL Workbench via `SELECT * FROM fornecedores;` confirma a gravação do registro.

---

## Guia Rápido de Memorização

**Inserção de Dados via JDBC (`PreparedStatement`)**

```java
String sql = "INSERT INTO tabela (c1, c2) VALUES (?, ?)";
PreparedStatement stmt = con.prepareStatement(sql);
stmt.setString(1, model.getCampo1());
stmt.setString(2, model.getCampo2());
stmt.executeUpdate();
stmt.close();

```

**Aplicando Validação no `JTextField`**

```java
// Limita a 50 caracteres do tipo texto
textCampo.setDocument(new Validador(50, "texto"));

// Limita a 10 dígitos inteiros
textCampo.setDocument(new Validador(10, "inteiro"));

```

---

# Operações CRUD: Pesquisa (Read), Edição (Update) e Limpeza de Formulário em Java Swing (Projeto BL-PDV)


**Visão Geral**

Nesta aula, dei continuidade à construção do módulo de fornecedores do **BL-PDV**, avançando na implementação dos métodos **Read (Leitura/Busca)** e **Update (Atualização/Edição)** do ciclo **CRUD**.

Foram integradas as seguintes funcionalidades à aplicação:

1. **Limpeza de Campos (`limparCampos()`):** Implementação de um método utilitário acionado pelo botão `btnLimpar` para redefinir o estado dos componentes visuais e reabilitar o botão `btnAdicionar`.
2. **Pesquisa por Nome (`buscar()`):** Consulta ao banco de dados MySQL utilizando a instrução SQL `LIKE %...%` e a interface `ResultSet`. Caso o fornecedor seja encontrado, seus dados preenchem a tela e o botão `btnAdicionar` é desabilitado para evitar duplicidade.
3. **Mapeamento da Tecla Enter (`setDefaultButton`):** Associação do botão `btnBuscar` ao acionamento da tecla **Enter** do teclado no formulário.
4. **Edição de Dados (`editarFornecedor()`):** Execução do comando SQL `UPDATE` filtrado pela chave primária (`idFornecedor`), permitindo alterar nome, telefone, e-mail e site de registros existentes.

---

**Entendendo o Conceito**

## O Ciclo de Vida dos Estados do Formulário (Inserção vs. Edição)

Em formulários de cadastro comerciais, a interface deve alternar dinamicamente entre dois modos de operação para evitar erros do usuário:

* **Modo Inserção (Novo Registro):** O campo `textID` está vazio e o botão `btnAdicionar` está **habilitado**. O operador digite os dados e clica em "Adicionar" para gerar um novo registro no banco.
* **Modo Edição (Registro Existente):** Ao realizar uma busca com sucesso, os dados do fornecedor são carregados na tela, o `textID` exibe o código gravado e o botão `btnAdicionar` fica **desabilitado**. Nesse estado, o operador só pode **Editar** os dados existentes ou **Limpar** o formulário para voltar ao modo de inserção.

```
                  +--------------------------+
                  |  Formulário Inicializado |
                  | (btnAdicionar Habilitado)|
                  +--------------------------+
                               |
            +------------------+------------------+
            |                                     |
    [Clique em Buscar]                    [Clique em Limpar]
            |                                     |
            v                                     v
+-----------------------+              +---------------------+
|  Fornecedor Encontrado|              |  Campos Resetados   |
| (btnAdicionar FALSE)  |              | (btnAdicionar TRUE) |
+-----------------------+              +---------------------+

```

---

## Pesquisa Flexível com o Operador SQL `LIKE`

Em vez de exigir que o usuário digite o nome exato e completo do fornecedor, utilizamos o operador SQL `LIKE ?` concatenado com o caractere coringa `%`.

Isso permite localizar fornecedores mesmo que o operador digite apenas parte do nome (ex: pesquisar `"Tatuapé"` encontra `"Distribuidora Senac Tatuapé Ltda"`).

---

## A Interface `ResultSet` (Navegação de Resultados)

Quando executamos um `SELECT` no banco através do método `stmt.executeQuery()`, o MySQL devolve uma tabela temporária de resultados encapsulada no objeto **`ResultSet`**.

O método `rs.next()` desloca o ponteiro da tabela para a primeira linha encontrada:

* Se retornar `true`: indica que o registro existe e extraímos seus valores com `rs.getInt()` e `rs.getString()`.
* Se retornar `false`: indica que a consulta não retornou resultados.

---

**Conceitos Fundamentais**

## Associação da Tecla Enter via `getRootPane().setDefaultButton()`

Permite configurar um botão padrão para ser acionado automaticamente quando o usuário pressionar a tecla **Enter** em qualquer campo do formulário `JDialog`.

## O Método SQL `UPDATE` com Filtro `WHERE`

A instrução SQL para alteração de dados **exige obrigatoriamente** a cláusula `WHERE idFornecedor = ?`. Sem a cláusula `WHERE`, o banco de dados atualizará **todos os registros da tabela** indiscriminadamente.

## Conversão de Tipos com `Integer.parseInt()` e `String.valueOf()`

* **`String.valueOf(int)`:** Converte o ID numérico vindo do banco em `String` para exibição no `JTextField`.
* **`Integer.parseInt(String)`:** Converte o ID textual da tela de volta para `int` antes de enviá-lo à instrução SQL do Controller.

---

### Código / Exemplos Práticos

**Arquivo 1: Camada Controller Atualizada (`FornecedorController.java`)**

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo processamento de regras de negócio e operações CRUD de Fornecedores.
 * 
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================
    public void adicionar(Fornecedor fornecedor) {
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor: " + e.getMessage());
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================
    public Fornecedor buscar(String nome) {
        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;
        
        Fornecedor fornecedor = null;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // Adiciona os caracteres coringa % para busca parcial
            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            // Se encontrar ao menos um registro correspondente
            if (rs.next()) {
                fornecedor = new Fornecedor();
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
                fornecedor.setNome(rs.getString("nome"));
                fornecedor.setFone(rs.getString("fone"));
                fornecedor.setEmail(rs.getString("email"));
                fornecedor.setSite(rs.getString("site"));
            }

            // Encerramento ordenado dos recursos de banco
            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {
            System.err.println("Erro ao buscar fornecedor: " + e.getMessage());
            e.printStackTrace();
            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================
    public void editarFornecedor(Fornecedor fornecedor) {
        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // Preenchimento dos parâmetros ordenados (1 a 5)
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());
            stmt.setInt(5, fornecedor.getIdFornecedor());

            // Executa a alteração na tabela
            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao editar fornecedor: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

---

**Arquivo 2: Formulário Modal de Fornecedores (`FrmFornecedor.java`)**

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Interface Gráfica de Cadastro, Consulta, Edição e Limpeza de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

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
    
    // Botões de Ação
    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;

    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {
        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Instanciação da camada MVC
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- CAMPOS DO FORMULÁRIO ---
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
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);

        // --- BOTÃO BUSCAR (CRUD READ) ---
        btnBuscar = new JButton("Buscar");
        btnBuscar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor");
                    textNome.requestFocus();
                } else {
                    String nome = textNome.getText();
                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {
                        textID.setText(String.valueOf(f.getIdFornecedor()));
                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        // Bloqueia adição de duplicados
                        btnAdicionar.setEnabled(false);
                    } else {
                        JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado");
                        limparCampos();
                    }
                }
            }
        });
        btnBuscar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnBuscar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/buscar.png")));
        btnBuscar.setBounds(350, 37, 126, 33);
        getContentPane().add(btnBuscar);

        // Associa a tecla Enter ao botão Buscar
        getRootPane().setDefaultButton(btnBuscar);

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---
        btnAdicionar = new JButton("");
        btnAdicionar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
                    textNome.requestFocus();
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor.");
                    textFone.requestFocus();
                } else {
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.adicionar(fornecedor);
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
                    limparCampos();
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAdicionar.setToolTipText("Adicionar");
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png")));
        btnAdicionar.setBounds(29, 338, 89, 73);
        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR (CRUD UPDATE) ---
        btnEditar = new JButton("");
        btnEditar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor");
                    textNome.requestFocus();
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor");
                    textFone.requestFocus();
                } else if (textEmail.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o email do fornecedor");
                    textEmail.requestFocus();
                } else if (textSite.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o site do fornecedor");
                    textSite.requestFocus();
                } else {
                    fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);
                    JOptionPane.showMessageDialog(null, "Dados do fornecedor alterados com sucesso.");
                    limparCampos();
                }
            }
        });
        btnEditar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnEditar.setToolTipText("Editar");
        btnEditar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/editar.png")));
        btnEditar.setBounds(135, 338, 89, 73);
        getContentPane().add(btnEditar);

        // --- BOTÃO LIMPAR CAMPOS ---
        btnLimpar = new JButton("");
        btnLimpar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });
        btnLimpar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnLimpar.setToolTipText("Limpar campos");
        btnLimpar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/limpar.png")));
        btnLimpar.setBounds(241, 338, 89, 73);
        getContentPane().add(btnLimpar);
    }

    /**
     * Reseta todos os campos de texto do formulário e reabilita o botão Adicionar.
     */
    void limparCampos() {
        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);
        btnAdicionar.setEnabled(true);
        textNome.requestFocus();
    }
}

```

---

**Desmontando o Código**

**Desmontando a Busca com `ResultSet` em `FornecedorController`**

```java
stmt.setString(1, "%" + nome + "%");
ResultSet rs = stmt.executeQuery();

if (rs.next()) {
    fornecedor = new Fornecedor();
    fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
    fornecedor.setNome(rs.getString("nome"));
    // ...
}

```

1. **`"%" + nome + "%"`**: Se o usuário pesquisar por `"Senac"`, a query enviada ao MySQL será `WHERE nome LIKE '%Senac%'`, encontrando qualquer registro que contenha a palavra "Senac" no meio do nome.
2. **`ResultSet rs = stmt.executeQuery()`**: Executa a consulta de leitura (`SELECT`) e retorna a tabela de resultados.
3. **`if (rs.next())`**: Avança o ponteiro do `ResultSet` para a primeira linha encontrada. Se a busca retornar dados, instancia o objeto `Fornecedor` e preenche seus atributos usando os nomes das colunas da tabela SQL (`rs.getInt("idFornecedor")`, `rs.getString("nome")`).

---

**Desmontando a Edição SQL (`editarFornecedor`)**

```java
String sql = "UPDATE fornecedores SET nome = ?, fone = ?, email = ?, site = ? WHERE idFornecedor = ?";
PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());
stmt.setInt(5, fornecedor.getIdFornecedor());

stmt.executeUpdate();

```

1. **Mapeamento de Índices (1 a 5):**
* Parâmetro **1** ➔ `nome`
* Parâmetro **2** ➔ `fone`
* Parâmetro **3** ➔ `email`
* Parâmetro **4** ➔ `site`
* Parâmetro **5** ➔ `idFornecedor` (utilizado na cláusula `WHERE`)


2. **`stmt.setInt(5, ...)`**: Passa a chave primária inteira resgatada do campo `textID` da tela para garantir que apenas aquele registro específico seja atualizado no banco de dados.

---

**Passo a Passo**

**Passo a Passo: Testando o Ciclo de Busca, Edição e Limpeza**

1. **Passo 1: Iniciar a Aplicação e Abrir o Cadastro:**
* Execute `Main.java` e clique no botão **Fornecedores**.


2. **Passo 2: Realizar uma Busca por Nome (Read):**
* No campo **Nome**, digite o nome de um fornecedor já cadastrado (ou parte dele) e pressione a tecla **Enter** (acionando o `btnBuscar`).
* Observe que os campos `ID`, `Fone`, `Email` e `Site` são preenchidos automaticamente.
* Observe que o botão **Adicionar** fica desabilitado (cinza), impedindo duplicidades.


3. **Passo 3: Editar os Dados (Update):**
* Altere o número de telefone no campo `textFone` ou o e-mail no `textEmail`.
* Clique no botão **Editar** (`btnEditar`).
* Confirme a mensagem `"Dados do fornecedor alterados com sucesso."`.
* Note que o método `limparCampos()` é chamado automaticamente, limpando a tela e reabilitando o botão **Adicionar**.


4. **Passo 4: Confirmar as Alterações no MySQL Workbench:**
* No MySQL Workbench, execute a query:



```sql
     USE blpdv;
     SELECT * FROM fornecedores;
     

```

* Verifique se as alterações foram gravadas corretamente na linha correspondente ao `idFornecedor`.

---

## Tabelas Comparativas

**Métodos CRUD Implementados até o Momento**

| Operação CRUD | Comando SQL | Método no Controller | Método no JDBC | Ação na Interface |
| --- | --- | --- | --- | --- |
| **Create (Criar)** | `INSERT INTO` | `adicionar(fornecedor)` | `executeUpdate()` | Botão `btnAdicionar` |
| **Read (Ler)** | `SELECT ... WHERE` | `buscar(nome)` | `executeQuery()` | Botão `btnBuscar` / Tecla Enter |
| **Update (Editar)** | `UPDATE ... WHERE` | `editarFornecedor(fornecedor)` | `executeUpdate()` | Botão `btnEditar` |

---

**Controle de Interface Conforme o Estado da Busca**

| Estado da Tela | `textID` | `btnAdicionar` | Botão `btnEditar` / `btnLimpar` |
| --- | --- | --- | --- |
| **Inicial / Após Limpar** | Vazio | **Habilitado** (`true`) | Disponíveis para uso |
| **Após Busca com Sucesso** | Preenchido com ID | **Desabilitado** (`false`) | Prontos para editar ou limpar |

---

## Erros Comuns e Cuidados

**Esquecer a Cláusula `WHERE` no SQL de Update**

```sql
-- ❌ PERIGO EXTREMO (Atualiza TODOS os fornecedores da base com os mesmos dados!):
UPDATE fornecedores SET nome = 'Empresa X', fone = '11 0000-0000';

-- ✅ CORRETO (Filtra apenas o fornecedor selecionado pelo ID):
UPDATE fornecedores SET nome = ?, fone = ? WHERE idFornecedor = ?;

```

---

**Erro de Conversão `NumberFormatException` na Edição**

Se o usuário tentar clicar no botão **Editar** com o formulário em branco (sem ter feito uma busca prévia), o campo `textID` estará vazio. Ao tentar executar `Integer.parseInt(textID.getText())`, o Java disparará a exceção `NumberFormatException`.

* **Solução:** Certifique-se de preencher o modelo com o ID apenas quando o campo `textID` não estiver vazio ou execute uma validação prévia.

---

**Falha de Extensão das Imagens dos Botões**

No rascunho original, as imagens oscilavam entre `.jpg` e `.png` (ex: `limpeza.jpg` vs `limpar.jpg`).

* **Cuidado:** Mantenha os nomes dos arquivos e as extensões padronizados na pasta `img` (ex: `adicionar.png`, `buscar.png`, `editar.png`, `limpar.png`).

---

## Conteúdo Complementar e Aprofundamento

**Exibindo Mensagem Específica Quando a Busca Encontra Múltiplos Registros**

O operador `LIKE "%" + nome + "%"` pode retornar mais de um fornecedor caso haja nomes parecidos na base (ex: `"Distribuidora A"` e `"Distribuidora B"`).

Atualmente, o laço `if (rs.next())` pega apenas o **primeiro** registro retornado. Em módulos futuros do sistema, evoluiremos essa funcionalidade para exibir uma lista de seleção ou tabela (`JTable`) quando a busca encontrar mais de um resultado.

---

**Resumo Relâmpago**

1. O método `limparCampos()` apaga os textos do formulário e reabilita o botão `btnAdicionar`.
2. A busca utiliza o operador SQL `LIKE ?` concatenado com `%` para pesquisas parciais.
3. O método `stmt.executeQuery()` executa o `SELECT` e retorna um objeto `ResultSet`.
4. O método `rs.next()` avança o ponteiro e verifica se existem resultados na consulta.
5. O comando `getRootPane().setDefaultButton(btnBuscar)` vincula o acionamento da tecla Enter ao botão Buscar.
6. Ao localizar um fornecedor, o botão `btnAdicionar` é desabilitado (`setEnabled(false)`) para evitar duplicidade.
7. O comando SQL `UPDATE fornecedores SET ... WHERE idFornecedor = ?` altera os dados no banco.
8. A conversão da chave primária para a atualização é feita via `Integer.parseInt(textID.getText())`.
9. É obrigatório incluir a cláusula `WHERE` no `UPDATE` para evitar alterar todas as linhas da tabela.
10. O teste final no MySQL Workbench via `SELECT * FROM fornecedores;` valida a gravação das edições.

---

## Guia Rápido de Memorização

**Consulta SQL Parcial (Read)**

```java
String sql = "SELECT * FROM fornecedores WHERE nome LIKE ?";
stmt.setString(1, "%" + nome + "%");
ResultSet rs = stmt.executeQuery();
if (rs.next()) { /* Carrega dados */ }

```

**Alteração SQL por ID (Update)**

```java
String sql = "UPDATE fornecedores SET nome=?, fone=?, email=?, site=? WHERE idFornecedor=?";
PreparedStatement stmt = con.prepareStatement(sql);
stmt.setString(1, f.getNome());
// ...
stmt.setInt(5, f.getIdFornecedor());
stmt.executeUpdate();

```

---

# Conclusão do CRUD: Exclusão de Registros (Delete) com Confirmação Visual em Java Swing (Projeto BL-PDV)


**Visão Geral**

Nesta aula, finalizei o ciclo completo do **CRUD** (Create, Read, Update, Delete) no cadastro de fornecedores do **BL-PDV** ao implementar a funcionalidade de **Exclusão de Registros (Delete)**.

Com este avanço:

1. criei o botão de exclusão (`btnExcluir`) na interface gráfica `FrmFornecedor.java`, integrando uma caixa de diálogo de confirmação com `JOptionPane.showConfirmDialog()`;
2. implementei o método `excluir(int idFornecedor)` na classe `FornecedorController.java`, utilizando o comando SQL `DELETE FROM fornecedores WHERE idFornecedor = ?` acionado via `PreparedStatement`;
3. completei a validação do fluxo end-to-end (View ➔ Controller ➔ Banco de Dados), testando a busca, confirmação visual de exclusão, limpeza automática da tela e verificação final da tabela no **MySQL Workbench**.

---

**Entendendo o Conceito**

## Operações Destrutivas e Caixas de Confirmação

No desenvolvimento de sistemas de gestão, a exclusão física de um registro da base de dados é uma ação **irreversível**. Se o operador clicar no botão "Excluir" por engano, os dados serão perdidos permanentemente caso não haja uma camada de segurança.

Por esse motivo, **nunca devemos executar um `DELETE` diretamente ao clicar no botão**.

Utilizamos uma caixa de diálogo de confirmação visual (`showConfirmDialog`). O sistema só envia a instrução ao banco se o usuário clicar explicitamente na opção **SIM** (`YES_OPTION`).

> **Analogia da Lixeira do Sistema Operacional:**

Imagine que você selecionou um arquivo importante no seu computador. Quando você aperta a tecla *Delete*, o sistema operacional exibe a pergunta: *"Tem certeza que deseja mover este arquivo para a lixeira?"*. A caixa `JOptionPane.showConfirmDialog` funciona exatamente como esse aviso de confirmação.

---

## O Ciclo Completo do CRUD no Projeto BL-PDV

Com a adição da funcionalidade de exclusão, o padrão de arquitetura em 3 camadas do módulo de fornecedores atinge sua forma completa:

```
                                 +------------------------+
                                 |  FORMULÁRIO (VIEW)     |
                                 |   (FrmFornecedor.java) |
                                 +------------------------+
                                              |
      +-------------------+-------------------+-------------------+-------------------+
      |                   |                   |                   |                   |
 [1. CREATE]         [2. READ]           [3. UPDATE]         [4. DELETE]              |
btnAdicionar         btnBuscar           btnEditar           btnExcluir               |
      |                   |                   |                   |                   v
      v                   v                   v                   v          (Confirmação YES)
+-------------------------------------------------------------------------------------+
|                             CAMADA CONTROLLER                                        |
|                          (FornecedorController.java)                                |
+-------------------------------------------------------------------------------------+
      |                   |                   |                   |
      | INSERT INTO       | SELECT FROM       | UPDATE SET        | DELETE FROM
      v                   v                   v                   v
+-------------------------------------------------------------------------------------+
|                              BANCO DE DADOS MYSQL                                   |
|                                (Tabela fornecedores)                                |
+-------------------------------------------------------------------------------------+

```

---

**Conceitos Fundamentais**

## `JOptionPane.showConfirmDialog()`

Método estático do Swing responsável por exibir uma janela pop-up de confirmação contendo botões como "Sim", "Não" e "Cancelar".

* **Sintaxe:** `JOptionPane.showConfirmDialog(parent, mensagem, titulo, tipoDeOpcao)`
* **Retorno:** Retorna um valor inteiro representando a escolha do usuário (`JOptionPane.YES_OPTION`, `JOptionPane.NO_OPTION` ou `JOptionPane.CANCEL_OPTION`).

## `DELETE FROM` com `WHERE`

Comando da linguagem SQL para remoção de linhas em tabelas relacioanais:


$$\text{DELETE FROM fornecedores WHERE idFornecedor = ?}$$

* **Atenção Crítica:** A inclusão do filtro `WHERE idFornecedor = ?` é estritamente obrigatória. Omitir a cláusula `WHERE` provocará o apagamento de **todos os registros** contidos na tabela.

## Captura do ID para Exclusão

Diferente da busca que utiliza o campo textual do nome, o processo de exclusão deve ser realizado **exclusivamente através da chave primária (`idFornecedor`)**, garantindo que apenas o registro exato carregado na tela seja removido da base.

---

### Código / Exemplos Práticos

**Arquivo 1: Camada Controller com CRUD Completo (`FornecedorController.java`)**

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo processamento do CRUD completo da tabela 'fornecedores'.
 * 
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================
    public void adicionar(Fornecedor fornecedor) {
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor: " + e.getMessage());
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================
    public Fornecedor buscar(String nome) {
        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {
                fornecedor = new Fornecedor();
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
                fornecedor.setNome(rs.getString("nome"));
                fornecedor.setFone(rs.getString("fone"));
                fornecedor.setEmail(rs.getString("email"));
                fornecedor.setSite(rs.getString("site"));
            }

            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {
            System.err.println("Erro ao buscar fornecedor: " + e.getMessage());
            e.printStackTrace();
            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================
    public void editarFornecedor(Fornecedor fornecedor) {
        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());
            stmt.setInt(5, fornecedor.getIdFornecedor());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao editar fornecedor: " + e.getMessage());
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR POR ID
    // =========================================================================
    public void excluir(int idFornecedor) {
        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // Define a chave primária a ser removida
            stmt.setInt(1, idFornecedor);

            // Executa a instrução DELETE no MySQL
            stmt.executeUpdate();

            // Encerra os recursos de banco de dados
            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao excluir fornecedor: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

---

**Arquivo 2: Formulário Modal de Fornecedores (`FrmFornecedor.java`)**

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Interface Gráfica com Suporte Completo ao CRUD de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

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

    // Botões de Ação do CRUD
    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;
    private JButton btnExcluir;

    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {
        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Instanciação da camada de controle e modelo
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- COMPONENTES VISUAIS DA TELA ---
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
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);

        // --- BOTÃO BUSCAR (CRUD READ) ---
        btnBuscar = new JButton("Buscar");
        btnBuscar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor");
                    textNome.requestFocus();
                } else {
                    String nome = textNome.getText();
                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {
                        textID.setText(String.valueOf(f.getIdFornecedor()));
                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        // Bloqueia adição de registros duplicados
                        btnAdicionar.setEnabled(false);
                    } else {
                        JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado");
                        limparCampos();
                    }
                }
            }
        });
        getRootPane().setDefaultButton(btnBuscar); // Tecla Enter associada à Busca
        btnBuscar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnBuscar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/buscar.png")));
        btnBuscar.setBounds(368, 37, 126, 33);
        getContentPane().add(btnBuscar);

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---
        btnAdicionar = new JButton("");
        btnAdicionar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
                    textNome.requestFocus();
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor.");
                    textFone.requestFocus();
                } else {
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.adicionar(fornecedor);
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
                    limparCampos();
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAdicionar.setToolTipText("Adicionar");
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png")));
        btnAdicionar.setBounds(29, 338, 89, 73);
        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR (CRUD UPDATE) ---
        btnEditar = new JButton("");
        btnEditar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor");
                    textNome.requestFocus();
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor");
                    textFone.requestFocus();
                } else {
                    fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);
                    JOptionPane.showMessageDialog(null, "Dados do fornecedor alterados com sucesso.");
                    limparCampos();
                }
            }
        });
        btnEditar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnEditar.setToolTipText("Editar");
        btnEditar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/editar.png")));
        btnEditar.setBounds(135, 338, 89, 73);
        getContentPane().add(btnEditar);

        // --- BOTÃO EXCLUIR (CRUD DELETE) ---
        btnExcluir = new JButton("");
        btnExcluir.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Validação: Garante que um fornecedor foi selecionado/buscado previamente
                if (textNome.getText().isBlank() || textID.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Selecione ou busque um fornecedor para excluir.");
                    textNome.requestFocus();
                } else {
                    // Resgata a chave primária
                    int idFornecedor = Integer.parseInt(textID.getText());

                    // Caixa de confirmação de exclusão
                    int resposta = JOptionPane.showConfirmDialog(
                        null, 
                        "Deseja realmente excluir este fornecedor?", 
                        "Atenção!", 
                        JOptionPane.YES_NO_OPTION,
                        JOptionPane.QUESTION_MESSAGE
                    );

                    // Executa a exclusão somente se a confirmação for positiva
                    if (resposta == JOptionPane.YES_OPTION) {
                        controller.excluir(idFornecedor);
                        limparCampos();
                        JOptionPane.showMessageDialog(null, "Fornecedor excluído com sucesso.");
                    }
                }
            }
        });
        btnExcluir.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnExcluir.setToolTipText("Excluir");
        btnExcluir.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/excluir.png")));
        btnExcluir.setBounds(241, 338, 89, 73);
        getContentPane().add(btnExcluir);

        // --- BOTÃO LIMPAR CAMPOS ---
        btnLimpar = new JButton("");
        btnLimpar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });
        btnLimpar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnLimpar.setToolTipText("Limpar campos");
        btnLimpar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/limpar.png")));
        btnLimpar.setBounds(347, 338, 89, 73);
        getContentPane().add(btnLimpar);
    }

    /**
     * Reseta os campos do formulário e restaura a interface para o modo Inserção.
     */
    void limparCampos() {
        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);
        btnAdicionar.setEnabled(true);
        textNome.requestFocus();
    }
}

```

---

**Desmontando o Código**

**Desmontando o Evento de Confirmação e Exclusão (`btnExcluir`)**

```java
int idFornecedor = Integer.parseInt(textID.getText());

int resposta = JOptionPane.showConfirmDialog(
    null, 
    "Deseja realmente excluir este fornecedor?", 
    "Atenção!", 
    JOptionPane.YES_NO_OPTION
);

if (resposta == JOptionPane.YES_OPTION) {
    controller.excluir(idFornecedor);
    limparCampos();
    JOptionPane.showMessageDialog(null, "Fornecedor excluído com sucesso.");
}

```

1. **`Integer.parseInt(textID.getText())`**: Obtém o número do ID retornado pela busca inicial e exibido no campo `textID`.
2. **`showConfirmDialog(...)`**: Exibe o pop-up com as opções "Sim" e "Não".
3. **`if (resposta == JOptionPane.YES_OPTION)`**: Avalia se a escolha do operador foi a confirmação positiva. Se o usuário clicar em "Não" ou fechar a janela no 'X', o bloco dentro do `if` é ignorado e a exclusão não ocorre.
4. **`controller.excluir(idFornecedor)`**: Envia o ID para o método de exclusão no Controller.
5. **`limparCampos()`**: Limpa a tela imediatamente para impedir tentativas de alterar ou reexcluir um registro que já não existe mais no banco.

---

**Desmontando a Instrução SQL de Deleção em `FornecedorController`**

```java
String sql = "DELETE FROM fornecedores WHERE idFornecedor = ?";
PreparedStatement stmt = con.prepareStatement(sql);

stmt.setInt(1, idFornecedor);
stmt.executeUpdate();

stmt.close();
con.close();

```

1. **`DELETE FROM fornecedores WHERE idFornecedor = ?`**: Instrução compilada no servidor MySQL. O caractere `?` especifica a chave primária que será apagada.
2. **`stmt.setInt(1, idFornecedor)`**: Vincula a variável inteira capturada na View ao primeiro `?` da query.
3. **`stmt.executeUpdate()`**: Dispara o comando `DELETE` no banco. Retorna o número de linhas removidas na tabela (neste caso, exatamente 1).
4. **`stmt.close(); con.close();`**: Garante que o recurso de instrução e a conexão com a porta do banco sejam encerrados com segurança.

---

**Passo a Passo**

**Passo a Passo: Testando a Exclusão Completa de um Fornecedor**

1. **Passo 1: Iniciar o Sistema:**
* Execute a classe `Main.java` no Eclipse (`Ctrl + F11`) e clique no botão **Fornecedores**.


2. **Passo 2: Localizar o Fornecedor a ser Excluído:**
* No campo **Nome**, digite o nome de um fornecedor de teste previamente cadastrado.
* Pressione **Enter** (acionando o botão `btnBuscar`).
* Confirme que os dados do fornecedor e o código numérico no campo `textID` foram carregados na tela.


3. **Passo 3: Disparar a Exclusão Visual:**
* Clique no botão **Excluir** (`btnExcluir`).
* Observe a mensagem da caixa de diálogo: `"Deseja realmente excluir este fornecedor?"`.


4. **Passo 4: Testar o Cancelamento:**
* Clique no botão **Não**.
* Verifique que os dados continuam preenchidos na tela e que nenhuma instrução SQL foi enviada ao banco.


5. **Passo 5: Confirmar a Exclusão:**
* Clique novamente no botão **Excluir** e desta vez clique em **Sim**.
* Observe a mensagem de sucesso: `"Fornecedor excluído com sucesso."`.
* Note que todos os campos da tela foram limpos e o botão **Adicionar** voltou a ficar ativo.


6. **Passo 6: Validação Final no MySQL Workbench:**
* Abra o MySQL Workbench e execute a query:



```sql
     USE blpdv;
     SELECT * FROM fornecedores;
     

```

* **Resultado Esperado:** O registro correspondente ao `idFornecedor` removido não deverá mais figurar na tabela de resultados, confirmando que a operação CRUD Delete foi executada com total sucesso!

---

## Tabelas Comparativas

**Quadro Resumo do CRUD Completo do Projeto BL-PDV**

| Operação | Método no Controller | Comando SQL Utilizado | Método JDBC | Ação Visual na View |
| --- | --- | --- | --- | --- |
| **Create** (Criar) | `adicionar(fornecedor)` | `INSERT INTO fornecedores ...` | `executeUpdate()` | Botão `btnAdicionar` |
| **Read** (Ler) | `buscar(nome)` | `SELECT ... WHERE nome LIKE ?` | `executeQuery()` | Botão `btnBuscar` / Enter |
| **Update** (Editar) | `editarFornecedor(fornecedor)` | `UPDATE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnEditar` |
| **Delete** (Excluir) | `excluir(idFornecedor)` | `DELETE FROM ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnExcluir` |

---

**Tipos de Caixas de Mensagem da Classe `JOptionPane`**

| Método | Objetivo | Retorno |
| --- | --- | --- |
| **`showMessageDialog(...)`** | Exibe um aviso informativo ou mensagem de erro simples. | `void` (Apenas fecha ao clicar em OK). |
| **`showConfirmDialog(...)`** | Solicita uma tomada de decisão ao usuário (Sim, Não, Cancelar). | `int` (`YES_OPTION`, `NO_OPTION`, `CANCEL_OPTION`). |
| **`showInputDialog(...)`** | Solicita a digitação de um texto através de uma caixa de entrada. | `String` (Texto digitado ou `null`). |

---

## Erros Comuns e Cuidados

**Executar `DELETE` Sem a Cláusula `WHERE`**

```sql
-- ❌ ERRO GRAVÍSSIMO (Elimina permanentemente TODOS os registros do banco):
DELETE FROM fornecedores;

-- ✅ CORRETO (Filtra estritamente pelo ID do fornecedor em exibição):
DELETE FROM fornecedores WHERE idFornecedor = ?;

```

---

**Tentar Excluir com o Campo ID Vazio**

Se o usuário clicar no botão **Excluir** sem antes buscar um fornecedor, o campo `textID` estará vazio. Tentar executar `Integer.parseInt(textID.getText())` resultará em uma exceção `NumberFormatException`.

* **Solução:** Adicione uma validação na View verificando se `textID.getText().isBlank()` antes de prosseguir com a conversão e confirmação.

---

**Escrever `JOptionPane.YES_OPTION` de Forma Incorreta no `if`**

Tratar a resposta com números fixos (ex: `if (resposta == 0)`) torna o código frágil, pois a ordem das opções pode variar dependendo do sistema operacional ou da versão do Java.

* **Solução:** Use sempre a constante oficial `JOptionPane.YES_OPTION`.


---

## Conteúdo Complementar e Aprofundamento

**Exclusão Física (*Hard Delete*) vs. Exclusão Lógica (*Soft Delete*)**

Neste módulo, implementamos a **Exclusão Física (*Hard Delete*)**, na qual a linha é removida de fato do disco rígido do servidor MySQL através do comando `DELETE`.

Em sistemas corporativos avançados, é comum adotar a **Exclusão Lógica (*Soft Delete*)**:

* A tabela ganha uma coluna indicadora chamada `ativo (TINYINT / BOOLEAN)`.
* Em vez de rodar um `DELETE`, a aplicação roda um `UPDATE fornecedores SET ativo = false WHERE idFornecedor = ?`.
* Dessa forma, o registro deixa de aparecer para o operador na interface, mas o histórico financeiro e fiscal da empresa é preservado no banco de dados.

---

**Resumo Relâmpago**

1. O ciclo CRUD foi concluído com a adição do método de exclusão (`Delete`).
2. A exclusão exige o uso de caixas de confirmação (`JOptionPane.showConfirmDialog`).
3. A constante `JOptionPane.YES_OPTION` valida se o usuário confirmou a operação.
4. O método `excluir(int idFornecedor)` no Controller recebe apenas a chave primária.
5. O comando SQL `DELETE FROM fornecedores WHERE idFornecedor = ?` remove a linha no banco.
6. A omissão da cláusula `WHERE` em um comando `DELETE` apaga toda a tabela.
7. O método `stmt.executeUpdate()` dispara a instrução `DELETE` no servidor MySQL.
8. Após a exclusão, a função `limparCampos()` reseta a interface gráfica.
9. A conversão da chave primária textual da tela para inteiro é feita via `Integer.parseInt()`.
10. A consulta `SELECT * FROM fornecedores;` no Workbench confirma a remoção do registro.

---

## Guia Rápido de Memorização

**Exclusão SQL com PreparedStatement**

```java
String sql = "DELETE FROM fornecedores WHERE idFornecedor = ?";
PreparedStatement stmt = con.prepareStatement(sql);
stmt.setInt(1, idFornecedor);
stmt.executeUpdate();
stmt.close();

```

**Caixa de Confirmação em Java Swing**

```java
int resposta = JOptionPane.showConfirmDialog(null, "Deseja excluir?", "Atenção", JOptionPane.YES_NO_OPTION);
if (resposta == JOptionPane.YES_OPTION) {
    // Executa a exclusão
}

```

---

# Integração Web, Geração de Relatórios PDF com OpenPDF e Início do Módulo de Produtos (Projeto BL-PDV)


**Visão Geral**

Nesta aula, expandi os recursos profissionais do sistema **BL-PDV**, finalizando funcionalidades avançadas no módulo de fornecedores e dando início ao módulo de gerenciamento de **Produtos**.

As principais entregas desta etapa foram:

1. **Acesso Direto ao Site do Fornecedor (`btnAcessar`):** Implementei um botão de ação ao lado do campo `textSite` em `FrmFornecedor.java` que utiliza a classe `java.awt.Desktop` para abrir o endereço web do fornecedor no navegador padrão do sistema operacional, contando com tratamento de exceção caso a URL seja inválida.
2. **Geração de Relatórios em PDF (`OpenPDF`):** Adicionei a biblioteca externa `openpdf-2.2.5.jar` ao projeto e desenvolvi o método `gerarRelatorioFornecedores()` no `FornecedorController.java`. O sistema consulta os fornecedores ordenados alfabeticamente, monta um documento A4 estruturado com título, data/hora de emissão, tabela formatada (`PdfPTable`) e totalizador, abrindo o arquivo PDF automaticamente na tela.
3. **Atualização do Menu Principal e Início de `FrmProduto`:** Adicionei o botão **Produtos** (`btnProdutos`) no painel lateral da `Main.java` (ajustando o espaçamento entre ícone e texto via `iconTextGap(12)`) e criei a estrutura visual inicial da janela modal `FrmProduto.java` (`JDialog`), preparando os campos para cadastro de mercadorias, preços, estoque e vínculo com fornecedores (`JComboBox`).

---

**Entendendo o Conceito**

## Integração com Aplicativos Nativos (`Desktop`) para URLs e Arquivos

A classe `java.awt.Desktop` atua como uma ponte entre a aplicação Java e o sistema operacional do usuário. Nesta aula, ela foi utilizada para duas finalidades distintas:

* **`desktop.browse(uri)`:** Aciona o **navegador web padrão** para abrir uma endereço HTTP/HTTPS digitado no cadastro.
* **`desktop.open(arquivo)`:** Aciona o **leitor de PDF padrão** do computador (como Adobe Reader, Edge ou Chrome) para exibir o relatório recém-gerado em disco.

---

## Geração Programática de Documentos PDF com OpenPDF

A biblioteca **OpenPDF** (`com.lowagie.text`) permite criar arquivos PDF linha por linha através de objetos Java, funcionando como uma linha de montagem editorial:

```
+-----------------------+      +-----------------------+      +-----------------------+
|   1. DOCUMENTO        |      |   2. ESCRITOR         |      |   3. CONTEÚDO         |
|  Document(PageSize.A4)| ---> | PdfWriter.getInstance | ---> | Paragraph & PdfPTable |
| (Define o papel)      |      | (Grava no arquivo)    |      | (Escreve textos/dados)|
+-----------------------+      +-----------------------+      +-----------------------+

```

> **Analogia da Gráfica:**

* O objeto `Document` é a folha de papel A4 em branco colocada sobre a mesa.
* O `PdfWriter` é a impressora conectada ao arquivo `fornecedor.pdf` no disco rígido.
* O `documento.open()` liga a máquina, os comandos `documento.add(...)` imprimem os parágrafos e tabelas na folha, e o `documento.close()` finaliza e encaderna o arquivo para que possa ser aberto.

---

## Relacionamento Visual com `JComboBox`

No formulário `FrmProduto`, introduzimos o componente **`JComboBox`** (`cboFornecedor`). Em bancos de dados relacionais, um produto pertence a um fornecedor (chave estrangeira). Em vez de obrigar o operador a decorar o número de ID do fornecedor, a caixa de seleção permite escolher o fornecedor pelo nome em uma lista suspensa.

---

**Conceitos Fundamentais**

## Classes Principais da Biblioteca OpenPDF (`com.lowagie.text`)

* **`Document`:** Representa o arquivo PDF em memória e define suas dimensões (`PageSize.A4`).
* **`PdfWriter`:** Vincula o `Document` a um fluxo de saída de arquivo (`FileOutputStream`), gravando os bytes no disco.
* **`Paragraph`:** Bloco de texto com suporte a alinhamento (`Element.ALIGN_CENTER`, `Element.ALIGN_RIGHT`) e fontes customizadas (`Font`).
* **`PdfPTable`:** Estrutura de grade tabular para exibir registros do banco de dados organizados em colunas proporcionais (`setWidths`).

## Espaçamento de Botões com `setIconTextGap()`

Nos botões do menu lateral (`btnFornecedores` e `btnProdutos`), utilizamos `setIconTextGap(12)` para definir uma margem exata de 12 pixels entre o ícone de 32x32 e o rótulo de texto, melhorando o alinhamento visual do menu.

## Tratamento de URLs Malformadas

O construtor `new URI(url)` exige que a String contenha o protocolo completo (ex: `[https://www.site.com.br](https://www.site.com.br)`). Caso o usuário digite apenas `[www.site.com](https://www.site.com).br` ou deixe o campo em branco, o Java lança uma exceção capturada pelo bloco `catch`, alertando o usuário com um exemplo válido.

---

### Código / Exemplos Práticos

**Arquivo 1: Controller com Geração de Relatório PDF (`FornecedorController.java`)**

```java
package controller;

import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

import javax.swing.JOptionPane;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo CRUD e geração de relatórios de Fornecedores.
 * 
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================
    public void adicionar(Fornecedor fornecedor) {
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================
    public Fornecedor buscar(String nome) {
        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {
                fornecedor = new Fornecedor();
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
                fornecedor.setNome(rs.getString("nome"));
                fornecedor.setFone(rs.getString("fone"));
                fornecedor.setEmail(rs.getString("email"));
                fornecedor.setSite(rs.getString("site"));
            }

            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDORES
    // =========================================================================
    public void editarFornecedor(Fornecedor fornecedor) {
        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());
            stmt.setInt(5, fornecedor.getIdFornecedor());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR
    // =========================================================================
    public void excluir(int idFornecedor) {
        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setInt(1, idFornecedor);
            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 5. RELATÓRIO PDF - GERAR RELATÓRIO DE FORNECEDORES (OPENPDF)
    // =========================================================================
    public void gerarRelatorioFornecedores() {
        String sql = """
            SELECT nome, fone, email, site
            FROM fornecedores
            ORDER BY nome
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);
            ResultSet rs = stmt.executeQuery();

            // Configura o documento PDF no padrão de folha A4
            Document documento = new Document(PageSize.A4);
            String caminho = "fornecedor.pdf";

            // Vincula o documento ao arquivo físico de saída
            PdfWriter.getInstance(documento, new FileOutputStream(caminho));
            documento.open();

            // Cabeçalho: Título do Relatório
            Font fonteTitulo = new Font(Font.getFamilyIndex("Helvetica"), 16, Font.BOLD);
            Paragraph titulo = new Paragraph("RELATÓRIO DE FORNECEDORES", fonteTitulo);
            titulo.setAlignment(Element.ALIGN_CENTER);
            documento.add(titulo);

            // Cabeçalho: Data e Hora da Emissão
            DateTimeFormatter formatoDataHora = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
            String dataHora = LocalDateTime.now().format(formatoDataHora);
            Paragraph data = new Paragraph("Data de emissão: " + dataHora);
            data.setAlignment(Element.ALIGN_CENTER);
            documento.add(data);

            // Espaçamento em branco
            documento.add(new Paragraph(" "));

            // Criação da Tabela com 4 colunas
            PdfPTable tabela = new PdfPTable(4);
            tabela.setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f}); // Proporção das colunas
            tabela.setWidthPercentage(100); // Ocupa 100% da largura útil da página

            // Células do Cabeçalho da Tabela
            tabela.addCell("Nome");
            tabela.addCell("Fone");
            tabela.addCell("Email");
            tabela.addCell("Site");

            // Preenchimento dinâmico com os dados do ResultSet
            int quantidade = 0;
            while (rs.next()) {
                tabela.addCell(rs.getString("nome"));
                tabela.addCell(rs.getString("fone"));
                tabela.addCell(rs.getString("email"));
                tabela.addCell(rs.getString("site"));
                quantidade++;
            }

            documento.add(tabela);

            // Rodapé: Totalizador de Registros
            documento.add(new Paragraph(" "));
            Font fonteTotal = new Font(Font.getFamilyIndex("Helvetica"), 10, Font.BOLD);
            Paragraph total = new Paragraph("Total de fornecedores: " + quantidade, fonteTotal);
            total.setAlignment(Element.ALIGN_RIGHT);
            documento.add(total);

            // Fecha o documento PDF e os recursos do banco
            documento.close();
            rs.close();
            stmt.close();
            con.close();

            // Abre o arquivo PDF automaticamente no leitor padrão do sistema operacional
            File arquivo = new File(caminho);
            Desktop.getDesktop().open(arquivo);

        } catch (Exception e) {
            JOptionPane.showMessageDialog(null, "Erro ao gerar relatório PDF: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

---

**Arquivo 2: Formulário de Fornecedores Atualizado (`FrmFornecedor.java`)**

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

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Tela de Fornecedores com acesso direto ao site e emissão de relatório PDF.
 */
public class FrmFornecedor extends JDialog {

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
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;
    private JButton btnExcluir;
    private JButton btnAcessar;
    private JButton btnRelatorio;

    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {
        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- CAMPOS DO FORMULÁRIO ---
        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 40, 19, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(52, 39, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 96, 48, 26);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 94, 281, 33);
        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 156, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(56, 149, 148, 26);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 211, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 207, 281, 26);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 260, 32, 26);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 259, 281, 27);
        getContentPane().add(textSite);

        // --- BOTÕES DE CRUD ---
        btnAdicionar = new JButton("");
        btnAdicionar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
                    textNome.requestFocus();
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor.");
                    textFone.requestFocus();
                } else {
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.adicionar(fornecedor);
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
                    limparCampos();
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAdicionar.setToolTipText("Adicionar");
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png")));
        btnAdicionar.setBounds(10, 338, 89, 73);
        getContentPane().add(btnAdicionar);

        btnEditar = new JButton("");
        btnEditar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor");
                    textNome.requestFocus();
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor");
                    textFone.requestFocus();
                } else if (textEmail.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o email do fornecedor");
                    textEmail.requestFocus();
                } else if (textSite.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o site do fornecedor");
                    textSite.requestFocus();
                } else {
                    fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);
                    JOptionPane.showMessageDialog(null, "Dados do fornecedor alterados.");
                    limparCampos();
                }
            }
        });
        btnEditar.setToolTipText("Editar");
        btnEditar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/update.png")));
        btnEditar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnEditar.setBounds(109, 338, 84, 73);
        getContentPane().add(btnEditar);

        btnExcluir = new JButton("");
        btnExcluir.setToolTipText("Excluir");
        btnExcluir.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank() || textID.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Busque um fornecedor antes de excluir.");
                    textNome.requestFocus();
                } else {
                    int idFornecedor = Integer.parseInt(textID.getText());
                    int resposta = JOptionPane.showConfirmDialog(
                        null, "Deseja realmente excluir este fornecedor?", "Atenção!", JOptionPane.YES_NO_OPTION
                    );
                    if (resposta == JOptionPane.YES_OPTION) {
                        controller.excluir(idFornecedor);
                        limparCampos();
                        JOptionPane.showMessageDialog(null, "Fornecedor excluído com sucesso.");
                    }
                }
            }
        });
        btnExcluir.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnExcluir.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/excluir.png")));
        btnExcluir.setBounds(203, 338, 89, 73);
        getContentPane().add(btnExcluir);

        btnLimpar = new JButton("");
        btnLimpar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });
        btnLimpar.setToolTipText("Limpar campos");
        btnLimpar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnLimpar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/limpar.png")));
        btnLimpar.setBounds(304, 338, 89, 73);
        getContentPane().add(btnLimpar);

        btnBuscar = new JButton("Buscar");
        btnBuscar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor");
                    textNome.requestFocus();
                } else {
                    String nome = textNome.getText();
                    Fornecedor f = controller.buscar(nome);
                    if (f != null) {
                        textID.setText(String.valueOf(f.getIdFornecedor()));
                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());
                        btnAdicionar.setEnabled(false);
                    } else {
                        JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado");
                        limparCampos();
                    }
                }
            }
        });
        getRootPane().setDefaultButton(btnBuscar);
        btnBuscar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnBuscar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/buscar.png")));
        btnBuscar.setBounds(368, 94, 126, 33);
        getContentPane().add(btnBuscar);

        // --- BOTÃO ACESSAR SITE NO NAVEGADOR ---
        btnAcessar = new JButton("Acessar");
        btnAcessar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                String site = textSite.getText();
                link(site);
            }
        });
        btnAcessar.setToolTipText("Acessar");
        btnAcessar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAcessar.setBounds(368, 258, 126, 33);
        getContentPane().add(btnAcessar);

        // --- BOTÃO GERAR RELATÓRIO PDF ---
        btnRelatorio = new JButton("");
        btnRelatorio.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                controller.gerarRelatorioFornecedores();
            }
        });
        btnRelatorio.setToolTipText("Gerar relatório");
        btnRelatorio.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/pdf.png")));
        btnRelatorio.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnRelatorio.setBounds(403, 338, 89, 73);
        getContentPane().add(btnRelatorio);

        // --- ILUSTRAÇÃO DECORATIVA DA TELA ---
        JLabel lblBannerFornecedor = new JLabel("");
        lblBannerFornecedor.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/fornecedor_banner.png")));
        lblBannerFornecedor.setBounds(525, 30, 115, 95);
        getContentPane().add(lblBannerFornecedor);
    }

    /**
     * Limpa os campos do formulário e reabilita o botão Adicionar.
     */
    void limparCampos() {
        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);
        btnAdicionar.setEnabled(true);
    }

    /**
     * Abre uma URL no navegador padrão do sistema operacional com validação.
     * 
     * @param url Endereço web completo (ex: https://www.bruss.com.br)
     */
    private void link(String url) {
        Desktop desktop = Desktop.getDesktop();

        try {
            if (url == null || url.isBlank()) {
                throw new IllegalArgumentException("URL vazia");
            }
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
}

```

---

**Arquivo 3: Tela Principal com Botão de Produtos (`Main.java`)**

```java
package view;

import java.awt.Color;
import java.awt.Cursor;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Janela Principal do Sistema BL-PDV com acesso a Fornecedores e Produtos.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre;
    private JButton btnProdutos;

    Database db = new Database();

    public static void main(String[] args) {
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

    public Main() {
        setTitle("BL-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/blpvd.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Rodapé Status Banco
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);
        contentPane.add(lblStatus);

        // Cabeçalho Data
        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);
        contentPane.add(lblData);

        // Painel Lateral
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblBLPDV);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(Color.WHITE);
        lblSistema.setBounds(84, 45, 100, 30);
        panelLateral.add(lblSistema);

        // BOTÃO FORNECEDORES
        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.setIconTextGap(12);
        btnFornecedores.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                FrmFornecedor fornecedor = new FrmFornecedor();
                fornecedor.setVisible(true);
            }
        });
        btnFornecedores.setToolTipText("Fornecedor");
        btnFornecedores.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        // BOTÃO PRODUTOS
        btnProdutos = new JButton("Produtos");
        btnProdutos.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                FrmProduto produto = new FrmProduto();
                produto.setVisible(true);
            }
        });
        btnProdutos.setIconTextGap(12);
        btnProdutos.setToolTipText("Produtos");
        btnProdutos.setIcon(new ImageIcon(Main.class.getResource("/img/produtos.png")));
        btnProdutos.setForeground(Color.BLACK);
        btnProdutos.setFont(new Font("Arial", Font.BOLD, 15));
        btnProdutos.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnProdutos.setBorderPainted(false);
        btnProdutos.setBackground(new Color(123, 104, 238));
        btnProdutos.setBounds(10, 154, 176, 41);
        panelLateral.add(btnProdutos);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);
        panelLateral.add(lblDivisor);

        // BOTÃO SOBRE
        btnSobre = new JButton("Sobre");
        btnSobre.setToolTipText("Sobre");
        btnSobre.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnSobre.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });
        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 479, 176, 48);
        panelLateral.add(btnSobre);

        if (db.testarConexao()) {
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {
        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String data = LocalDate.now().format(formatoData);
        lblData.setText(data);
    }
}

```

---

**Arquivo 4: Estrutura Visual Inicial de Produtos (`FrmProduto.java`)**

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JComboBox;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Formulário Modal para Cadastro e Gestão de Produtos.
 */
public class FrmProduto extends JDialog {

    private static final long serialVersionUID = 1L;
    private JTextField textIDProduto;
    private JTextField textDescricao;
    private JTextField textCategoria;
    private JComboBox<String> cboFornecedor;
    private JTextField textIDFornecedor;
    private JTextField textPrecoCusto;
    private JTextField textPrecoVenda;
    private JTextField textQuantidade;
    private JTextField textEstoqueMinimo;

    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmProduto dialog = new FrmProduto();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmProduto() {
        setModal(true);
        setResizable(false);
        setTitle("Produtos");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmProduto.class.getResource("/img/produtos.png")));
        setBounds(100, 100, 640, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // --- CAMPO ID PRODUTO ---
        JLabel lblidProduto = new JLabel("ID");
        lblidProduto.setFont(new Font("Arial", Font.BOLD, 14));
        lblidProduto.setBounds(15, 20, 25, 20);
        getContentPane().add(lblidProduto);

        textIDProduto = new JTextField();
        textIDProduto.setToolTipText("Id Produto");
        textIDProduto.setEnabled(false);
        textIDProduto.setBounds(45, 20, 80, 22);
        getContentPane().add(textIDProduto);
        textIDProduto.setColumns(10);

        // --- CAMPO DESCRIÇÃO ---
        JLabel lblDescricao = new JLabel("Descrição");
        lblDescricao.setFont(new Font("Arial", Font.BOLD, 14));
        lblDescricao.setBounds(15, 60, 75, 20);
        getContentPane().add(lblDescricao);

        textDescricao = new JTextField();
        textDescricao.setBounds(95, 60, 320, 22);
        getContentPane().add(textDescricao);
        textDescricao.setColumns(10);

        // --- CAMPO CATEGORIA ---
        JLabel lblCategoria = new JLabel("Categoria");
        lblCategoria.setFont(new Font("Arial", Font.BOLD, 14));
        lblCategoria.setBounds(15, 100, 75, 20);
        getContentPane().add(lblCategoria);

        textCategoria = new JTextField();
        textCategoria.setBounds(95, 100, 200, 22);
        getContentPane().add(textCategoria);
        textCategoria.setColumns(10);

        // --- SELEÇÃO DE FORNECEDOR (JComboBox + ID Vinculado) ---
        JLabel lblFornecedor = new JLabel("Fornecedor");
        lblFornecedor.setFont(new Font("Arial", Font.BOLD, 14));
        lblFornecedor.setBounds(15, 140, 85, 20);
        getContentPane().add(lblFornecedor);

        cboFornecedor = new JComboBox<>();
        cboFornecedor.setBounds(105, 140, 230, 22);
        getContentPane().add(cboFornecedor);

        JLabel lblIDFornecedor = new JLabel("ID Fornecedor");
        lblIDFornecedor.setFont(new Font("Arial", Font.BOLD, 14));
        lblIDFornecedor.setBounds(355, 140, 105, 20);
        getContentPane().add(lblIDFornecedor);

        textIDFornecedor = new JTextField();
        textIDFornecedor.setEnabled(false);
        textIDFornecedor.setBounds(465, 140, 70, 22);
        getContentPane().add(textIDFornecedor);
        textIDFornecedor.setColumns(10);

        // --- CAMPOS DE PREÇO (CUSTO E VENDA) ---
        JLabel lblCusto = new JLabel("Custo");
        lblCusto.setFont(new Font("Arial", Font.BOLD, 14));
        lblCusto.setBounds(15, 185, 50, 20);
        getContentPane().add(lblCusto);

        textPrecoCusto = new JTextField();
        textPrecoCusto.setBounds(70, 185, 100, 22);
        getContentPane().add(textPrecoCusto);
        textPrecoCusto.setColumns(10);

        JLabel lblVenda = new JLabel("Venda");
        lblVenda.setFont(new Font("Arial", Font.BOLD, 14));
        lblVenda.setBounds(195, 185, 50, 20);
        getContentPane().add(lblVenda);

        textPrecoVenda = new JTextField();
        textPrecoVenda.setBounds(250, 185, 100, 22);
        getContentPane().add(textPrecoVenda);
        textPrecoVenda.setColumns(10);

        // --- CAMPOS DE ESTOQUE (QUANTIDADE E MÍNIMO) ---
        JLabel lblQuantidade = new JLabel("Quantidade");
        lblQuantidade.setFont(new Font("Arial", Font.BOLD, 14));
        lblQuantidade.setBounds(15, 230, 85, 20);
        getContentPane().add(lblQuantidade);

        textQuantidade = new JTextField();
        textQuantidade.setBounds(105, 230, 80, 22);
        getContentPane().add(textQuantidade);
        textQuantidade.setColumns(10);

        JLabel lblEstoqueMinimo = new JLabel("Estoque mínimo");
        lblEstoqueMinimo.setFont(new Font("Arial", Font.BOLD, 14));
        lblEstoqueMinimo.setBounds(205, 230, 115, 20);
        getContentPane().add(lblEstoqueMinimo);

        textEstoqueMinimo = new JTextField();
        textEstoqueMinimo.setBounds(325, 230, 80, 22);
        getContentPane().add(textEstoqueMinimo);
        textEstoqueMinimo.setColumns(10);
    }
}

```

---

**Desmontando o Código**

**Desmontando a Tabela Dinâmica no OpenPDF (`PdfPTable`)**

```java
PdfPTable tabela = new PdfPTable(4);
tabela.setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f});
tabela.setWidthPercentage(100);

tabela.addCell("Nome");
// ...
while (rs.next()) {
    tabela.addCell(rs.getString("nome"));
    // ...
    quantidade++;
}
documento.add(tabela);

```

1. **`new PdfPTable(4)`**: Inicializa uma grade tabular configurada para exatamente **4 colunas**.
2. **`setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f})`**: Define a largura relativa de cada coluna. A coluna *Site* (`4.0f`) recebe o dobro da largura da coluna *Fone* (`2.0f`).
3. **`tabela.addCell(...)`**: As 4 primeiras chamadas preenchem a linha de cabeçalho. As chamadas subsequentes dentro do laço `while (rs.next())` vão preenchendo automaticamente as linhas seguintes da esquerda para a direita.
4. **`quantidade++`**: Contador simples que contabiliza quantos fornecedores foram lidos do banco para exibir o resumo no rodapé.

---

**Desmontando a Abertura Automática do PDF**

```java
documento.close();
// ...
File arquivo = new File(caminho);
Desktop.getDesktop().open(arquivo);

```

1. **`documento.close()`**: **Passo obrigatório antes de abrir.** Finaliza a escrita no disco e libera o bloqueio do arquivo `fornecedor.pdf`.
2. **`Desktop.getDesktop().open(arquivo)`**: Solicita ao sistema operacional que abra o arquivo com o programa padrão associado à extensão `.pdf`.

---

**Passo a Passo**

**Passo a Passo 1: Importando a Biblioteca OpenPDF no Eclipse**

1. Acesse o repositório Maven Central (`central.sonatype.com`) e baixe o arquivo **`openpdf-2.2.5.jar`**.
2. Arraste o arquivo `.jar` para dentro da pasta **`lib`** do projeto `blpvd` no Eclipse.
3. Clique com o botão direito sobre `openpdf-2.2.5.jar` ➔ **Build Path** ➔ **Add to Build Path**.
4. Confirme que o arquivo apareceu dentro de **Referenced Libraries**.

---

**Passo a Passo 2: Testando o Relatório PDF e Acesso Web**

1. Execute a aplicação pela classe `Main.java` (`Ctrl + F11`) e abra **Fornecedores**.
2. **Teste do Botão Acessar:**
* Busque um fornecedor que possua um site cadastrado com protocolo (ex: `[https://www.google.com](https://www.google.com)`) e clique em **Acessar**. O navegador padrão abrirá a página.
* Apague o campo site (ou digite um texto sem `https://`) e clique em **Acessar**. A caixa de diálogo exibirá o exemplo de formato válido.


3. **Teste do Relatório PDF:**
* Clique no ícone de PDF (`btnRelatorio`).
* O arquivo `fornecedor.pdf` será gerado na pasta raiz do projeto no Eclipse e aberto imediatamente no seu leitor de PDF.



---

## Tabelas Comparativas

**Principais Classes do OpenPDF (`com.lowagie.text`)**

| Classe | Papel na Geração do PDF | Exemplo de Uso |
| --- | --- | --- |
| **`Document`** | Define o formato e margens da página. | `new Document(PageSize.A4)` |
| **`PdfWriter`** | Conecta o documento ao destino em disco. | `PdfWriter.getInstance(doc, out)` |
| **`Paragraph`** | Adiciona blocos de texto e títulos. | `new Paragraph("Título", fonte)` |
| **`PdfPTable`** | Cria tabelas estruturadas em linhas e colunas. | `new PdfPTable(4)` |

---

**Métodos da Classe `java.awt.Desktop`**

| Método | Parâmetro | O que executa no Sistema Operacional? |
| --- | --- | --- |
| **`browse(URI)`** | Objeto `java.net.URI` | Abre o **navegador web padrão** na URL especificada. |
| **`open(File)`** | Objeto `java.io.File` | Abre um **arquivo local** (PDF, TXT, imagem) no programa padrão. |

---

## Erros Comuns e Cuidados

**Abrir URL sem o Protocolo `http://` ou `https://`**

Ao clicar no botão `btnAcessar`, se o campo `textSite` contiver apenas `"[www.empresa.com](https://www.empresa.com).br"`, a classe `URI` ou o método `desktop.browse()` lançará uma exceção, pois o sistema operacional não sabe qual protocolo usar.

* **Cuidado:** Sempre cadastre sites começando com `https://`.

---

**`FileNotFoundException` ao Gerar Relatório com PDF Aberto**

Se você gerar o relatório `fornecedor.pdf` uma vez, deixá-lo aberto no seu leitor de PDF (como Adobe Reader) e clicar novamente em **Gerar Relatório**, o Windows bloqueará a sobrescrita do arquivo e o Java lançará `FileNotFoundException (O arquivo já está sendo usado por outro processo)`.

* **Solução:** Feche a aba do PDF no visualizador antes de gerar uma nova versão do relatório.

---

**Importar a Classe `Font` Errada no `FornecedorController`**

Existem duas classes chamadas `Font` disponíveis no Java:

* `java.awt.Font` (usada nas telas Swing)
* `com.lowagie.text.Font` (usada no OpenPDF)
* **Cuidado:** Na classe `FornecedorController`, certifique-se de importar **`com.lowagie.text.Font`**.

---

## Conteúdo Complementar e Aprofundamento

**Preparando a Tabela `produtos` no MySQL Workbench**

Como iniciamos a interface gráfica `FrmProduto`, o próximo passo natural no banco de dados `blpdv` será criar a tabela `produtos` relacionada à tabela `fornecedores` através de uma **Chave Estrangeira (`FOREIGN KEY`)**:

```sql
USE blpdv;

CREATE TABLE produtos (
    idProduto INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    precoCusto DECIMAL(10, 2) NOT NULL,
    precoVenda DECIMAL(10, 2) NOT NULL,
    quantidade INT NOT NULL,
    estoqueMinimo INT NOT NULL,
    idFornecedor INT NOT NULL,
    -- Relacionamento com a tabela fornecedores
    CONSTRAINT fk_produto_fornecedor FOREIGN KEY (idFornecedor)
    REFERENCES fornecedores(idFornecedor)
) DEFAULT CHARSET = utf8;

```

---

**Resumo Relâmpago**

1. O botão `btnAcessar` utiliza `Desktop.getDesktop().browse(new URI(url))` para abrir o site no navegador.
2. URLs abertas via `java.awt.Desktop` exigem o protocolo completo (`https://`) para não gerar exceção.
3. A biblioteca `openpdf-2.2.5.jar` permite criar documentos PDF programaticamente em Java.
4. A classe `Document(PageSize.A4)` define o formato da folha e `PdfWriter` grava o arquivo em disco.
5. O componente `PdfPTable` organiza os registros do banco em colunas proporcionais no relatório.
6. É obrigatório chamar `documento.close()` antes de abrir o PDF gerado com `Desktop.getDesktop().open()`.
7. A propriedade `setIconTextGap(12)` ajusta o espaçamento em pixels entre o ícone e o texto do botão.
8. O botão `btnProdutos` foi adicionado ao painel lateral da `Main` para abrir a tela de produtos.
9. A janela `FrmProduto` (`JDialog`) foi criada em modo modal e com layout absoluto.
10. O componente `JComboBox` (`cboFornecedor`) será usado para vincular cada produto ao seu fornecedor.

---

## Guia Rápido de Memorização

**Estrutura Básica de Geração de PDF (OpenPDF)**

```java
Document doc = new Document(PageSize.A4);
PdfWriter.getInstance(doc, new FileOutputStream("relatorio.pdf"));
doc.open();
doc.add(new Paragraph("Título do Documento"));
doc.close();
Desktop.getDesktop().open(new File("relatorio.pdf"));

```

**Abrir Link Externo com Tratamento de Erro**

```java
try {
    Desktop.getDesktop().browse(new URI(textSite.getText()));
} catch (Exception e) {
    JOptionPane.showMessageDialog(null, "URL inválida! Use https://...");
}

```

---

# Validação Avançada de Produtos, Arquitetura MVC para Estoque e Carregamento Dinâmico de `JComboBox` (Projeto BL-PDV)


**Visão Geral**

Nesta aula, estruturei a arquitetura completa em três camadas (**MVC**) para o módulo de **Produtos** do sistema **BL-PDV** e integrei o formulário `FrmProduto.java` ao banco de dados para carregar dinamicamente a lista de fornecedores cadastrados.

As principais evoluções realizadas nesta etapa foram:

1. **Validação Tipada no Formulário de Produtos (`FrmProduto.java`):** Apliquei a classe utilitária `Validador` nos campos de entrada do cadastro de produtos, restringindo textos a 100 caracteres, preços de custo e venda ao formato `"decimal"` e quantidades de estoque ao formato `"inteiro"`. Adicionei também o botão de ação `btnAdicionarProduto` e o ícone ilustrativo da tela.
2. **Criação da Camada Model e Controller de Produtos:** Criei a classe JavaBean `Produto.java` no pacote `model` (mapeando atributos como código de barras, descrição, preços, estoque e a chave estrangeira `idFornecedor`) e inicializei a classe `ProdutoController.java` no pacote `controller`.
3. **Listagem Dinâmica com `ArrayList` e `JComboBox`:** Implementei o método `listarFornecedores()` no `FornecedorController.java` para consultar todos os fornecedores em ordem alfabética e devolvê-los em uma coleção dinâmica (`ArrayList<Fornecedor>`). Na interface `FrmProduto`, criei o método `carregarFornecedor()` para preencher o componente suspenso `cboFornecedor` no formato `"ID - Nome"`.
4. **Extração Automática da Chave Estrangeira (`split`):** Programei um evento `ActionListener` no `cboFornecedor` que intercepta a seleção do usuário, separa a String usando o método `.split(" - ")` e preenche automaticamente o campo bloqueado `textIDFornecedor` com o código numérico do fornecedor escolhido.

---

**Entendendo o Conceito**

## Relacionamento Visual entre Tabelas (`JComboBox` + Chave Estrangeira)

Em um banco de dados relacional, a tabela `produtos` não armazena o nome completo do fornecedor; ela armazena apenas o código identificador dele (**Chave Estrangeira / `idFornecedor**`). Porém, para o operador do PDV, decorar números de ID é inviável.

Para resolver esse problema de usabilidade, criamos uma ponte visual entre o **nome legível** e o **ID relacional**:

```
+-----------------------------------+       +--------------------------------------+
|      BANCO DE DADOS (MySQL)       |       |       CONTROLLER (ArrayList)         |
|  idFornecedor: 3                  | ----> |  Fornecedor(id=3, nome="Distrib. X") |
|  nome: "Distribuidora X"          |       +--------------------------------------+
+-----------------------------------+                          |
                                                               v
+-----------------------------------+       +--------------------------------------+
|    CAMPO OCULTO/BLOQUEADO         |       |        JCOMBOBOX (Interface)         |
|  textIDFornecedor: "3"            | <---- |  Item exibido: "3 - Distribuidora X" |
| (Usado no INSERT do Produto)      | split |  (Selecionado pelo operador)         |
+-----------------------------------+       +--------------------------------------+

```

> **Analogia da Etiqueta com Código de Barras:**
O `JComboBox` funciona como a prateleira de uma loja onde o cliente escolhe o produto olhando para o nome impresso na embalagem (`"3 - Distribuidora X"`). Por baixo dos panos, o leitor `.split(" - ")[0]` lê apenas o código numérico (`"3"`) e o envia para o caixa (`textIDFornecedor`) registrar a operação no sistema.

---

## Manipulação de Strings com `.split()`

O método `String.split(separador)` divide um texto em várias partes sempre que encontra o padrão delimitador informado, devolvendo um **Array estático (`String[]`)** com os pedaços recortados:

* **Texto original:** `"15 - Atacadão São Paulo"`
* **Comando:** `selecionado.split(" - ")`
* **Resultado em memória:** `["15", "Atacadão São Paulo"]`
* Índice `[0]` ➔ `"15"` (O ID que vai para `textIDFornecedor`)
* Índice `[1]` ➔ `"Atacadão São Paulo"` (O nome do fornecedor)

---

**Conceitos Fundamentais**

## Regras de Validação no Cadastro de Produtos

Cada tipo de dado de um produto exige uma regra de negócio específica na interface gráfica:

* **`new Validador(100)`**: Usado em `textDescricao` e `textCategoria`, limitando o tamanho ao limite do `VARCHAR(100)` do banco.
* **`new Validador(10, "decimal")`**: Usado em `textPrecoCusto` e `textPrecoVenda`, permitindo apenas números e um único separador decimal (ponto ou vírgula).
* **`new Validador(10, "inteiro")`**: Usado em `textQuantidade` e `textEstoqueMinimo`, bloqueando letras, sinais negativos ou números fracionados.

## Coleções Dinâmicas no Retorno de Consultas (`ArrayList<Fornecedor>`)

Quando uma consulta SQL retorna múltiplas linhas (como todos os fornecedores cadastrados), não sabemos previamente quantos registros existem na tabela. Por isso, o método `listarFornecedores()` instancia um `ArrayList<Fornecedor>`, percorre o `ResultSet` com um laço `while (rs.next())` e adiciona cada objeto à lista dinâmica.

## Encapsulamento na Classe Model `Produto`

A classe `Produto.java` reúne todos os atributos de uma mercadoria (incluindo `codigoBarras`, `precoCusto`, `precoVenda`, `quantidade`, `estoqueMinimo` e `idFornecedor`), utilizando modificadores `private` e métodos públicos `get` e `set` para trafegar dados com segurança entre a `View` e o `Controller`.

---

### Código / Exemplos Práticos

**Arquivo 1: Modelo de Dados de Produto (`Produto.java`)**

```java
package model;

/**
 * JavaBean que representa o Modelo de Dados da tabela 'produtos'.
 * 
 * @author Bruss Loza
 */
public class Produto {

    // Atributos privados mapeados conforme as colunas do banco de dados
    private int idProduto;
    private String codigoBarras;
    private String descricao;
    private String categoria;
    private double precoCusto;
    private double precoVenda;
    private int quantidade;
    private int estoqueMinimo;
    private int idFornecedor;

    // --- GETTERS E SETTERS ---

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

---

**Arquivo 2: Controller Inicial de Produtos (`ProdutoController.java`)**

```java
package controller;

import database.Database;

/**
 * Classe responsável por gerenciar as regras de negócio e operações CRUD de Produtos.
 * 
 * @author Bruss Loza
 */
public class ProdutoController {

    // Instância de acesso ao banco de dados MySQL
    Database database = new Database();

    // Métodos CRUD de Produtos serão implementados nas próximas etapas
}

```

---

**Arquivo 3: Controller de Fornecedores com Listagem (`FornecedorController.java`)**

```java
package controller;

import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;

import database.Database;
import model.Fornecedor;

/**
 * Controller de Fornecedores contendo CRUD completo, Relatório PDF e Listagem para ComboBox.
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================
    public void adicionar(Fornecedor fornecedor) {
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================
    public Fornecedor buscar(String nome) {
        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {
                fornecedor = new Fornecedor();
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
                fornecedor.setNome(rs.getString("nome"));
                fornecedor.setFone(rs.getString("fone"));
                fornecedor.setEmail(rs.getString("email"));
                fornecedor.setSite(rs.getString("site"));
            }

            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDORES
    // =========================================================================
    public void editarFornecedor(Fornecedor fornecedor) {
        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());
            stmt.setInt(5, fornecedor.getIdFornecedor());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR
    // =========================================================================
    public void excluir(int idFornecedor) {
        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setInt(1, idFornecedor);
            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 5. RELATÓRIO DE FORNECEDORES (PDF)
    // =========================================================================
    public void gerarRelatorioFornecedores() {
        String sql = """
            SELECT nome, fone, email, site
            FROM fornecedores
            ORDER BY nome
            """;

        try {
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

            PdfPTable tabela = new PdfPTable(4);
            tabela.setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f});
            tabela.setWidthPercentage(100);

            tabela.addCell("Nome");
            tabela.addCell("Fone");
            tabela.addCell("Email");
            tabela.addCell("Site");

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
            Font fonteTotal = new Font(Font.getFamilyIndex("Helvetica"), 10, Font.BOLD);
            Paragraph total = new Paragraph("Total de fornecedores: " + quantidade, fonteTotal);
            total.setAlignment(Element.ALIGN_RIGHT);
            documento.add(total);

            documento.close();
            rs.close();
            stmt.close();
            con.close();

            File arquivo = new File(caminho);
            Desktop.getDesktop().open(arquivo);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 6. LISTAR FORNECEDORES -> PREENCHIMENTO DE COMBOBOX EM PRODUTOS
    // =========================================================================
    public ArrayList<Fornecedor> listarFornecedores() {
        ArrayList<Fornecedor> lista = new ArrayList<>();
        String sql = """
            SELECT idFornecedor, nome
            FROM fornecedores
            ORDER BY nome
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);
            ResultSet rs = stmt.executeQuery();

            // Percorre todos os registros retornados pelo SELECT
            while (rs.next()) {
                Fornecedor fornecedor = new Fornecedor();
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
                fornecedor.setNome(rs.getString("nome"));

                // Adiciona o objeto preenchido à lista dinâmica
                lista.add(fornecedor);
            }

            rs.close();
            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }

        // Retorna a lista preenchida para a camada View
        return lista;
    }
}

```

---

**Arquivo 4: Formulário de Cadastro de Produtos (`FrmProduto.java`)**

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.util.ArrayList;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JComboBox;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import controller.ProdutoController;
import model.Fornecedor;
import model.Produto;
import utils.Validador;

/**
 * Formulário Modal para Cadastro e Gestão de Produtos com Seleção Dinâmica de Fornecedores.
 * 
 * @author Bruss Loza
 */
public class FrmProduto extends JDialog {

    private static final long serialVersionUID = 1L;

    // Instâncias da camada MVC
    private FornecedorController controllerFornecedor = new FornecedorController();
    private ProdutoController controllerProduto = new ProdutoController();
    private Fornecedor fornecedor = new Fornecedor();
    private Produto produto = new Produto();

    // Componentes da Interface Gráfica
    private JTextField textIDProduto;
    private JTextField textDescricao;
    private JTextField textCategoria;
    private JLabel lblCategoria;
    private JLabel lblProduto;
    private JLabel lblFornecedor;
    private JTextField textPrecoCusto;
    private JLabel lblCusto;
    private JComboBox<String> cboFornecedor;
    private JTextField textPrecoVenda;
    private JLabel lblVenda;
    private JTextField textIDFornecedor;
    private JLabel lblIDFornecedor;
    private JTextField textQuantidade;
    private JLabel lblQuantidade;
    private JTextField textEstoqueMinimo;
    private JButton btnAdicionarProduto;

    /**
     * Execução de teste individual da janela.
     */
    public static void main(String[] args) {
        FlatDarkLaf.setup();

        try {
            FrmProduto dialog = new FrmProduto();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Construtor da tela de Produtos.
     */
    public FrmProduto() {
        setModal(true);
        setResizable(false);
        setTitle("Produtos");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmProduto.class.getResource("/img/produtos.png")));
        setBounds(100, 100, 640, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null); // Centraliza a tela ao abrir

        // --- CAMPO ID PRODUTO ---
        JLabel lblidProduto = new JLabel("ID");
        lblidProduto.setFont(new Font("Arial", Font.BOLD, 14));
        lblidProduto.setBounds(10, 24, 30, 20);
        getContentPane().add(lblidProduto);

        textIDProduto = new JTextField();
        textIDProduto.setEnabled(false);
        textIDProduto.setToolTipText("Id Produto");
        textIDProduto.setBounds(36, 25, 86, 20);
        getContentPane().add(textIDProduto);
        textIDProduto.setColumns(10);

        // --- CAMPO DESCRIÇÃO DO PRODUTO ---
        lblProduto = new JLabel("Produto");
        lblProduto.setFont(new Font("Arial", Font.BOLD, 14));
        lblProduto.setBounds(10, 60, 62, 20);
        getContentPane().add(lblProduto);

        textDescricao = new JTextField();
        textDescricao.setFont(new Font("Arial", Font.BOLD, 12));
        textDescricao.setBounds(80, 56, 404, 30);
        getContentPane().add(textDescricao);
        textDescricao.setColumns(10);
        textDescricao.setDocument(new Validador(100)); // Máximo 100 caracteres

        // --- CAMPO CATEGORIA ---
        lblCategoria = new JLabel("Categoria");
        lblCategoria.setFont(new Font("Arial", Font.BOLD, 14));
        lblCategoria.setBounds(10, 106, 75, 20);
        getContentPane().add(lblCategoria);

        textCategoria = new JTextField();
        textCategoria.setFont(new Font("Arial", Font.BOLD, 12));
        textCategoria.setColumns(10);
        textCategoria.setBounds(92, 107, 180, 20);
        getContentPane().add(textCategoria);
        textCategoria.setDocument(new Validador(100)); // Máximo 100 caracteres

        // --- SELEÇÃO DE FORNECEDOR (JCOMBOBOX) ---
        lblFornecedor = new JLabel("Fornecedor");
        lblFornecedor.setFont(new Font("Arial", Font.BOLD, 14));
        lblFornecedor.setBounds(282, 106, 86, 20);
        getContentPane().add(lblFornecedor);

        cboFornecedor = new JComboBox<String>();
        cboFornecedor.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Captura o item selecionado no formato "ID - Nome"
                String selecionado = (String) cboFornecedor.getSelectedItem();
                
                if (selecionado != null && !selecionado.equals("Selecione")) {
                    // Extrai apenas o ID antes do separador " - "
                    String id = selecionado.split(" - ")[0];
                    textIDFornecedor.setText(id);
                } else {
                    textIDFornecedor.setText("");
                }
            }
        });
        cboFornecedor.setBounds(378, 106, 180, 22);
        getContentPane().add(cboFornecedor);

        // --- CAMPO ID DO FORNECEDOR VINCULADO ---
        lblIDFornecedor = new JLabel("ID Fornecedor");
        lblIDFornecedor.setFont(new Font("Arial", Font.BOLD, 14));
        lblIDFornecedor.setBounds(496, 180, 103, 20);
        getContentPane().add(lblIDFornecedor);

        textIDFornecedor = new JTextField();
        textIDFornecedor.setEnabled(false);
        textIDFornecedor.setFont(new Font("Arial", Font.BOLD, 12));
        textIDFornecedor.setColumns(10);
        textIDFornecedor.setBounds(496, 139, 100, 30);
        getContentPane().add(textIDFornecedor);

        // --- CAMPOS DE PREÇO (CUSTO E VENDA) ---
        lblCusto = new JLabel("Custo");
        lblCusto.setFont(new Font("Arial", Font.BOLD, 14));
        lblCusto.setBounds(10, 142, 47, 20);
        getContentPane().add(lblCusto);

        textPrecoCusto = new JTextField();
        textPrecoCusto.setFont(new Font("Arial", Font.BOLD, 12));
        textPrecoCusto.setColumns(10);
        textPrecoCusto.setBounds(59, 138, 100, 30);
        getContentPane().add(textPrecoCusto);
        textPrecoCusto.setDocument(new Validador(10, "decimal")); // Validação decimal

        lblVenda = new JLabel("Venda");
        lblVenda.setFont(new Font("Arial", Font.BOLD, 14));
        lblVenda.setBounds(195, 142, 47, 20);
        getContentPane().add(lblVenda);

        textPrecoVenda = new JTextField();
        textPrecoVenda.setFont(new Font("Arial", Font.BOLD, 12));
        textPrecoVenda.setColumns(10);
        textPrecoVenda.setBounds(252, 138, 100, 30);
        getContentPane().add(textPrecoVenda);
        textPrecoVenda.setDocument(new Validador(10, "decimal")); // Validação decimal

        // --- CAMPOS DE CONTROLE DE ESTOQUE ---
        lblQuantidade = new JLabel("Quantidade");
        lblQuantidade.setFont(new Font("Arial", Font.BOLD, 14));
        lblQuantidade.setBounds(10, 202, 86, 20);
        getContentPane().add(lblQuantidade);

        textQuantidade = new JTextField();
        textQuantidade.setFont(new Font("Arial", Font.BOLD, 12));
        textQuantidade.setColumns(10);
        textQuantidade.setBounds(101, 198, 100, 30);
        getContentPane().add(textQuantidade);
        textQuantidade.setDocument(new Validador(10, "inteiro")); // Validação inteiro

        JLabel lblEstoqueMinimo = new JLabel("Estoque Mínimo");
        lblEstoqueMinimo.setFont(new Font("Arial", Font.BOLD, 14));
        lblEstoqueMinimo.setBounds(224, 202, 120, 20);
        getContentPane().add(lblEstoqueMinimo);

        textEstoqueMinimo = new JTextField();
        textEstoqueMinimo.setFont(new Font("Arial", Font.BOLD, 12));
        textEstoqueMinimo.setColumns(10);
        textEstoqueMinimo.setBounds(345, 198, 100, 30);
        getContentPane().add(textEstoqueMinimo);
        textEstoqueMinimo.setDocument(new Validador(10, "inteiro")); // Validação inteiro

        // --- ILUSTRAÇÃO DECORATIVA ---
        JLabel lblIlustracao = new JLabel("");
        lblIlustracao.setIcon(new ImageIcon(FrmProduto.class.getResource("/img/produtos2.png")));
        lblIlustracao.setBounds(471, 302, 128, 128);
        getContentPane().add(lblIlustracao);

        // --- BOTÃO ADICIONAR PRODUTO ---
        btnAdicionarProduto = new JButton("");
        btnAdicionarProduto.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Evento de inserção será conectado na próxima aula
            }
        });
        btnAdicionarProduto.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAdicionarProduto.setToolTipText("Adicionar Produto");
        btnAdicionarProduto.setIcon(new ImageIcon(FrmProduto.class.getResource("/img/addproduto.png")));
        btnAdicionarProduto.setBounds(21, 338, 75, 73);
        getContentPane().add(btnAdicionarProduto);

        // Carrega os fornecedores do banco para o JComboBox assim que a tela abre
        carregarFornecedor();
    }

    /**
     * Consulta o banco de dados via Controller e preenche o cboFornecedor.
     */
    private void carregarFornecedor() {
        // Limpa itens anteriores
        cboFornecedor.removeAllItems();

        // Adiciona a instrução padrão na primeira posição
        cboFornecedor.addItem("Selecione");

        // Busca a lista ordenada no banco de dados
        ArrayList<Fornecedor> lista = controllerFornecedor.listarFornecedores();

        // Percorre a lista adicionando no formato "ID - Nome"
        for (Fornecedor fornecedor : lista) {
            cboFornecedor.addItem(fornecedor.getIdFornecedor() + " - " + fornecedor.getNome());
        }
    }
}

```

---

**Desmontando o Código**

**Desmontando o Carregamento Dinâmico (`carregarFornecedor()`)**

```java
cboFornecedor.removeAllItems();
cboFornecedor.addItem("Selecione");

ArrayList<Fornecedor> lista = controllerFornecedor.listarFornecedores();

for (Fornecedor fornecedor : lista) {
    cboFornecedor.addItem(fornecedor.getIdFornecedor() + " - " + fornecedor.getNome());
}

```

1. **`cboFornecedor.removeAllItems()`**: Esvazia a caixa de seleção antes de preenchê-la, evitando duplicação de itens caso o método seja chamado mais de uma vez.
2. **`cboFornecedor.addItem("Selecione")`**: Insere um texto orientativo na posição 0, garantindo que nenhum fornecedor fique selecionado por engano ao abrir a tela.
3. **`for (Fornecedor fornecedor : lista)`**: Utiliza o laço *For-Each* para percorrer cada objeto `Fornecedor` retornado do MySQL e concatenar seu ID e nome em uma única String legível.

---

**Desmontando a Extração do ID com `.split()`**

```java
String selecionado = (String) cboFornecedor.getSelectedItem();

if (selecionado != null && !selecionado.equals("Selecione")) {
    String id = selecionado.split(" - ")[0];
    textIDFornecedor.setText(id);
} else {
    textIDFornecedor.setText("");
}

```

1. **`(String) cboFornecedor.getSelectedItem()`**: Obtém o item atualmente selecionado na caixa suspensa e faz o *casting* para `String`.
2. **`!selecionado.equals("Selecione")`**: Verifica se o usuário escolheu um fornecedor real e não deixou na opção inicial `"Selecione"`.
3. **`selecionado.split(" - ")[0]`**: Quebra a String onde houver `" - "` e pega exclusivamente o elemento de índice `0` (o número do ID), preenchendo o campo `textIDFornecedor`.

---

**Passo a Passo**

**Passo a Passo: Testando o Vínculo Dinâmico de Fornecedores em `FrmProduto`**

1. **Passo 1: Iniciar a Aplicação:**
* No Eclipse, abra `Main.java` e execute (`Ctrl + F11`).


2. **Passo 2: Abrir o Módulo de Produtos:**
* Clique no botão **Produtos** no painel lateral.
* Assim que a janela `FrmProduto` abrir, o método `carregarFornecedor()` será executado automaticamente no construtor.


3. **Passo 3: Validar o Preenchimento do `JComboBox`:**
* Clique na seta do campo **Fornecedor** (`cboFornecedor`).
* Verifique se a primeira opção é `"Selecione"` e se logo abaixo aparecem todos os fornecedores cadastrados no banco de dados ordenados alfabeticamente no formato `"1 - Nome da Empresa"`.


4. **Passo 4: Testar a Extração Automática do ID:**
* Selecione um dos fornecedores da lista.
* Observe o campo bloqueado **ID Fornecedor** (`textIDFornecedor`) ao lado direito: ele deve exibir imediatamente apenas o número identificador correspondente àquele fornecedor.
* Volte a selecionar `"Selecione"` e confirme que o campo `textIDFornecedor` fica vazio novamente.


5. **Passo 5: Testar as Validações dos Campos:**
* Tente digitar letras nos campos **Custo**, **Venda**, **Quantidade** ou **Estoque Mínimo** e confirme que a classe `Validador` bloqueia os caracteres inválidos.

---

## Tabelas Comparativas

**Configuração dos Validadores em `FrmProduto.java`**

| Campo (`JTextField`) | Configuração do `Validador` | O que aceita? | O que bloqueia? |
| --- | --- | --- | --- |
| **`textDescricao`** | `new Validador(100)` | Qualquer caractere até 100 posições. | Caracteres além da 100ª posição. |
| **`textCategoria`** | `new Validador(100)` | Qualquer caractere até 100 posições. | Caracteres além da 100ª posição. |
| **`textPrecoCusto`** | `new Validador(10, "decimal")` | Dígitos `0-9` e até uma vírgula/ponto. | Letras, espaços, múltiplos pontos/vírgulas. |
| **`textPrecoVenda`** | `new Validador(10, "decimal")` | Dígitos `0-9` e até uma vírgula/ponto. | Letras, espaços, múltiplos pontos/vírgulas. |
| **`textQuantidade`** | `new Validador(10, "inteiro")` | Apenas dígitos inteiros `0-9`. | Letras, pontos, vírgulas, sinais negativos. |
| **`textEstoqueMinimo`** | `new Validador(10, "inteiro")` | Apenas dígitos inteiros `0-9`. | Letras, pontos, vírgulas, sinais negativos. |

---

**Métodos de Execução de Queries no JDBC**

| Método na Interface `Connection` | Finalidade | Uso Recomendado |
| --- | --- | --- |
| **`con.prepareStatement(sql)`** | Compila instruções SQL padrão (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). | **Padrão** para todas as operações CRUD em tabelas. |
| **`con.prepareCall(sql)`** | Prepara chamadas para *Stored Procedures* armazenadas no banco. | Apenas quando executar procedures (`CALL nome_procedure()`). |

---

## Erros Comuns e Cuidados

**Loop Infinito (`StackOverflowError`) por Chamada Recursiva Acidental**

No final do método `listarFornecedores()`, escrever `return listarFornecedores();` em vez de `return lista;` faz com que o método chame a si mesmo infinitamente até estourar a memória da pilha de execução do Java:

```java
// ❌ ERRO GRAVE (Gera java.lang.StackOverflowError e trava o programa!):
public ArrayList<Fornecedor> listarFornecedores() {
    ArrayList<Fornecedor> lista = new ArrayList<>();
    // ...
    return listarFornecedores(); 
}

// ✅ CORRETO (Devolve a coleção preenchida):
public ArrayList<Fornecedor> listarFornecedores() {
    ArrayList<Fornecedor> lista = new ArrayList<>();
    // ...
    return lista; 
}

```

---

**Inconsistência de Texto na Verificação do `JComboBox`**

Se o método `carregarFornecedor()` adiciona o item `"Selecione"`, mas o evento `ActionListener` verifica `!selecionado.equals("Selecionado")`, a condição será sempre verdadeira quando o usuário voltar para a opção padrão, fazendo o `.split(" - ")[0]` escrever a palavra `"Selecione"` dentro do campo numérico `textIDFornecedor`!

* **Solução:** Garanta que a String comparada no `if` seja exatamente idêntica à String adicionada no início da lista (`"Selecione"`).


---

## Conteúdo Complementar e Aprofundamento

**Preparando o Banco de Dados para o CRUD de Produtos**

Com a classe `Produto.java` modelada contendo o atributo `codigoBarras`, vale atualizar a estrutura da tabela `produtos` no **MySQL Workbench** para incluir essa coluna antes de programarmos o método `adicionar()` no `ProdutoController`:

```sql
USE blpdv;

CREATE TABLE produtos (
    idProduto INT AUTO_INCREMENT PRIMARY KEY,
    codigoBarras VARCHAR(50),
    descricao VARCHAR(100) NOT NULL,
    categoria VARCHAR(100) NOT NULL,
    precoCusto DECIMAL(10, 2) NOT NULL,
    precoVenda DECIMAL(10, 2) NOT NULL,
    quantidade INT NOT NULL,
    estoqueMinimo INT NOT NULL,
    idFornecedor INT NOT NULL,
    CONSTRAINT fk_produto_fornecedor FOREIGN KEY (idFornecedor)
    REFERENCES fornecedores(idFornecedor)
) DEFAULT CHARSET = utf8;

```

---

**Resumo Relâmpago**

1. Os campos de `FrmProduto` receberam instâncias da classe `Validador` para restringir tamanhos e tipos.
2. Preços (`textPrecoCusto` e `textPrecoVenda`) utilizam a validação `"decimal"`, enquanto estoques utilizam `"inteiro"`.
3. A classe `Produto.java` no pacote `model` encapsula todos os atributos e a chave estrangeira `idFornecedor`.
4. A classe `ProdutoController.java` foi criada no pacote `controller` para centralizar o CRUD de mercadorias.
5. O método `listarFornecedores()` consulta o banco e retorna uma coleção dinâmica `ArrayList<Fornecedor>`.
6. Em métodos que retornam listas, deve-se retornar a variável da coleção (`return lista;`) e nunca chamar o próprio método recursivamente.
7. O método `carregarFornecedor()` limpa o `JComboBox`, adiciona `"Selecione"` e popula os itens no formato `"ID - Nome"`.
8. O evento `ActionListener` do `cboFornecedor` captura a escolha do usuário usando `getSelectedItem()`.
9. O método `.split(" - ")[0]` extrai apenas o código numérico antes do hífen e o exibe em `textIDFornecedor`.
10. O campo `textIDFornecedor` permanece desabilitado (`setEnabled(false)`) para evitar alterações manuais na chave estrangeira.

---

## Guia Rápido de Memorização

**Preencher `JComboBox` a partir de um `ArrayList`**

```java
cboFornecedor.removeAllItems();
cboFornecedor.addItem("Selecione");
for (Fornecedor f : controllerFornecedor.listarFornecedores()) {
    cboFornecedor.addItem(f.getIdFornecedor() + " - " + f.getNome());
}

```

**Extrair ID de um Item `"ID - Nome"` no `JComboBox`**

```java
String selecionado = (String) cboFornecedor.getSelectedItem();
if (selecionado != null && !selecionado.equals("Selecione")) {
    textIDFornecedor.setText(selecionado.split(" - ")[0]);
} else {
    textIDFornecedor.setText("");
}

```
