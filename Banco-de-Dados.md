# Banco de Dados (MySQL)

**Ideia principal**

Comecei a aprender **Banco de Dados**, entendendo como armazenar informações de forma organizada utilizando o **MySQL**.

Utilizar o **XAMPP**, que simula um servidor local, e o **MySQL Workbench**, que facilita a escrita e execução dos comandos SQL.

Criar bancos de dados, tabelas, inserir registros e compreendi por que uma **Chave Primária (Primary Key)** é indispensável para identificar cada registro de forma única.

---

**O que é um Banco de Dados?**

Um **Banco de Dados (Database)** é um sistema utilizado para armazenar informações de forma organizada.

Essas informações normalmente vêm de formulários, sistemas, aplicativos ou sites.

- **Exemplo**

Imagine um cadastro de uma escola.

Cada aluno preenche um formulário contendo:

* nome;
* data de nascimento;
* sexo;
* altura;
* peso;
* nacionalidade.

Esses dados precisam ser guardados em algum lugar.

Esse lugar é o **Banco de Dados**.

---

> Analogia

Imagine um grande arquivo de escritório.

- O armário inteiro seria o **Banco de Dados**.

- Cada gaveta seria uma **Tabela**.

- Cada folha seria um **Registro**.

Cada informação escrita na folha corresponde aos **campos** da tabela.

---

## Estrutura de um Banco de Dados

A organização normalmente segue esta estrutura:

```
Banco de Dados
│
├── Tabela Pessoas
│      ├── Registro 1
│      ├── Registro 2
│      └── Registro 3
│
├── Tabela Produtos
│
└── Tabela Funcionários
```

Ou seja:

* Um banco possui várias tabelas.
* Cada tabela possui vários registros.
* Cada registro possui vários campos.

---

**O que é um Registro?**

Um registro representa uma única informação cadastrada.

- **Exemplo**

| Nome  | Nascimento | Sexo |
| ----- | ---------- | ---- |
| Bruss | 29/05/2007 | M    |

Toda essa linha é um registro.

---

**O que é uma Tabela?**

A tabela organiza informações do mesmo tipo.

- **Exemplo:**

Tabela **Pessoas**

| Nome | Nascimento | Sexo | Peso |
| ---- | ---------- | ---- | ---- |

Cada coluna possui um tipo específico de dado.

---

# XAMPP

**O que é?**

O **XAMPP** é um pacote de programas que permite criar um **servidor local**.

Servidor local significa que tudo funciona apenas no próprio computador.

Ele é muito utilizado durante o desenvolvimento de projetos.

---

**Por que usar um servidor local?**

Antes de colocar um sistema na internet, é importante testá-lo.

O XAMPP permite fazer isso sem precisar contratar uma hospedagem.

É como montar uma "internet particular" dentro do computador.

---

**Componentes utilizados**

Foram utilizados dois serviços:

**Apache**

Responsável pelo servidor web.

Ele interpreta páginas PHP e disponibiliza o sistema.

---

**MySQL**

Responsável pelo Banco de Dados.

É ele quem armazena todas as informações.

---

## Iniciando o XAMPP

Abrir o XAMPP.

Depois clicar em:

```
Start → Apache
```

Em seguida:

```
Start → MySQL
```

Quando ambos estiverem em verde, significa que estão funcionando corretamente.

---

**Abrindo o phpMyAdmin**

Depois de iniciar o MySQL:

```
Admin
```

Será aberto automaticamente o navegador.

O sistema aberto chama-se:

```
phpMyAdmin
```

---

**O que é o phpMyAdmin?**

É uma interface gráfica para administrar bancos de dados.

Com ela é possível:

* criar bancos;
* criar tabelas;
* inserir dados;
* excluir informações;
* alterar estruturas.

Tudo isso utilizando uma interface visual.

---

# Criando um Banco de Dados pelo phpMyAdmin

No menu esquerdo:

```
Novo
```

Depois:

* escolher um nome;
* clicar em **Criar**.

Automaticamente o phpMyAdmin abrirá a tela para criação da primeira tabela.

---

# MySQL Workbench

**O que é?**

O **MySQL Workbench** é um programa utilizado para escrever comandos SQL.

Ele facilita muito o desenvolvimento porque possui:

* destaque de sintaxe;
* organização dos comandos;
* execução rápida;
* visualização de erros.

Na prática, ele funciona como um editor especializado em SQL.

---

**Criando a conexão**

Ao abrir o Workbench:

Clicar em:

```
+
```

Preencher:

**Connection Name**

Pode ser qualquer nome.

- **Exemplo:**

```
Servidor Local
```

---

**Hostname**

Normalmente permanece:

```
localhost
```

ou

```
127.0.0.1
```

Ambos representam o próprio computador.

---

**Porta**

A porta padrão do MySQL é:

```text
3306
```

Ela também pode ser consultada no XAMPP.

---

**Usuário**

```text
root
```

Por padrão, o usuário administrador criado pelo XAMPP é o **root**.

---

Depois basta clicar em:

```
OK
```

E abrir a conexão criada.

---

## Área do Workbench

No Workbench existem três áreas principais.

**Editor SQL**

Onde escrevemos os comandos.

---

**Resultado**

Na parte inferior aparece:

* erros;
* mensagens;
* resultado das consultas.

Isso facilita identificar problemas nos comandos.

---

**Schemas**

No canto esquerdo inferior existe a área:

```
Schemas
```

Ela mostra todos os bancos existentes.

---

# Criando um Banco pelo Workbench

Também é possível criar um banco diretamente pelo Workbench.

Clicar com o botão direito em:

```
Schemas
```

Depois:

```
Create Schema...
```

Escolher um nome.

Depois:

```
Apply
Apply
Finish
```

O banco será criado.

---

# Conceito importante

**Banco → Tabelas → Registros**

Essa é uma relação muito importante.

- **Exemplo:**

```
Banco:
Navio
```

Dentro dele:

```
Tabela:
Container
```

Dentro da tabela:

```
Registro:
Pessoa cadastrada
```

Ou seja:

Um banco contém várias tabelas.

Cada tabela contém vários registros.

---

# Criando um Banco via SQL

```sql
CREATE DATABASE cadastro;
```

Depois executar utilizando:

```
Ctrl + Enter
```

ou o botão do raio.

---

# Criando uma tabela

Na anotação original aparece `create tables`, mas o comando correto é:

```sql
CREATE TABLE pessoas (
    nome VARCHAR(30),
    idade INT,
    sexo CHAR(1),
    peso FLOAT,
    altura FLOAT,
    nacionalidade VARCHAR(30)
);
```

**Explicação linha por linha**

**CREATE TABLE**

Cria uma nova tabela.

---

**pessoas**

Nome da tabela.

---

**nome VARCHAR(30)**

Cria um campo chamado **nome**.

Pode armazenar até 30 caracteres.

---

**idade INT**

Armazena números inteiros.

> **Observação:** Na anotação original foi usado `Idade(11)`, mas a sintaxe correta é `INT`. O número entre parênteses não define a quantidade máxima de dígitos armazenados.

---

**sexo CHAR(1)**

Armazena apenas um caractere.

- **Exemplo:**

```
M
F
O
```

---

**peso FLOAT**

Armazena números com casas decimais.

---

**altura FLOAT**

Também armazena números decimais.

---

**nacionalidade VARCHAR(30)**

Texto com até 30 caracteres.

---

**Por que ocorreu erro?**

Ao executar o comando, apareceu um erro.

Isso aconteceu porque o MySQL não sabia em qual banco deveria criar a tabela.

Antes de criar a tabela é necessário selecionar o banco.

---

## Selecionando o banco

```
USE cadastro;
```

Esse comando informa:

> "Todos os próximos comandos serão executados dentro do banco chamado **cadastro**."

Depois disso:

```sql
CREATE TABLE pessoas (...);
```

funcionará normalmente.

---

# Atualizando o painel

Após criar a tabela:

Atualizar a lista de **Schemas**.

A tabela aparecerá no banco selecionado.

---

# Tipos de dados

**VARCHAR**

Armazena textos de tamanho variável.

Exemplo:

```
João
Maria
Alexandre
```

Cada registro ocupa apenas o espaço necessário.

---

**CHAR**

Armazena textos com tamanho fixo.

Muito utilizado para:

* sexo;
* UF;
* siglas.

---

**INT**

Armazena números inteiros.

Exemplo:

```
10
250
5000
```

---

**FLOAT**

Armazena números decimais.

Exemplo:

```
72.5
1.80
```

---

**DECIMAL**

Também armazena números decimais, porém com maior precisão.

É o tipo recomendado para:

* dinheiro;
* peso;
* medidas.

---

**DATE**

Armazena datas.

Formato:

```
AAAA-MM-DD
```

Exemplo:

```
2007-05-29
```

---

## Visualizando a estrutura da tabela

```sql
DESCRIBE pessoas;
```

ou

```sql
DESC pessoas;
```

O MySQL exibirá:

* nomes dos campos;
* tipos;
* restrições;
* chaves.

---

# Melhorando a modelagem

Durante a aula foi feita uma observação muito importante.

**Idade não é um bom campo**

A idade muda todos os anos.

Se hoje uma pessoa possui 18 anos, no próximo ano terá 19.

Isso obrigaria atualizar todos os registros constantemente.

Por isso o correto é armazenar:

```
Data de nascimento
```

A idade pode ser calculada automaticamente quando necessário.

Essa é uma prática utilizada em sistemas profissionais.

---

# Chave Primária (Primary Key)

Outro problema identificado foi que duas pessoas poderiam ser cadastradas várias vezes.

Como diferenciá-las?

A solução é utilizar uma **Chave Primária**.

---

**O que é?**

É um campo que identifica cada registro de forma única.

Nenhum valor pode se repetir.

---

- **Exemplos**

* CPF
* RG
* Matrícula
* Código do funcionário
* ID gerado automaticamente

Na maioria dos sistemas utiliza-se um campo chamado:

```sql
id
```

com incremento automático.

---

### Excluindo uma tabela

```sql
DROP TABLE pessoas;
```

Executar:

```text
Ctrl + Enter
```

A tabela será removida permanentemente.

---

### Excluindo um banco

```sql
DROP DATABASE cadastro;
```

Também remove todas as tabelas existentes dentro dele.

**Esse comando deve ser usado com cuidado, pois apaga todo o banco de dados.**

---

# Criando um banco configurado para UTF-8

```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```

- **Explicação**

**DEFAULT CHARACTER SET utf8**

Define a codificação padrão.

Permite armazenar corretamente:

* acentos;
* cedilha;
* caracteres especiais.

---

**DEFAULT COLLATE utf8_general_ci**

Define as regras de comparação dos textos.

`ci` significa:

```
Case Insensitive
```

Ou seja:

```text
Bruss
BRUSS
bruss
```

são considerados equivalentes em muitas comparações.

---

# Criando a tabela (versão melhorada)

```sql
USE cadastro;

CREATE TABLE pessoas (
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro'
) DEFAULT CHARSET=utf8;
```

**Melhorias**

* `NOT NULL` impede que o nome fique vazio.
* `DATE` substitui idade.
* `ENUM` limita os valores permitidos para o sexo.
* `DECIMAL` é mais preciso que `FLOAT`.
* `DEFAULT` define um valor padrão caso nenhum seja informado.

---

## Inserindo um registro

```sql
INSERT INTO pessoas
(nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Bruss','2007-05-29','m',70.00,1.65,'Brasileiro');
```

**O que faz?**

Adiciona uma nova linha na tabela `pessoas`.

Cada valor corresponde à coluna indicada.

---

# Consultando os dados

```sql
SELECT * FROM pessoas;
```

- **Explicação**

* `SELECT` → selecionar dados.
* `*` → todas as colunas.
* `FROM pessoas` → da tabela `pessoas`.

O resultado será uma lista com todos os registros cadastrados.

---

**Problema encontrado**

Mesmo após inserir um registro, ainda existe um problema.

Nada impede que a mesma pessoa seja cadastrada várias vezes.

Isso acontece porque **a tabela ainda não possui uma Chave Primária**.

Por esse motivo, o banco foi apagado para, na próxima etapa, recriar a estrutura corretamente utilizando uma chave primária.

---

**Dicas importantes**

* Sempre execute `USE nome_do_banco;` antes de criar tabelas.
* Prefira `DATE` em vez de armazenar idade.
* Utilize `DECIMAL` para valores que exigem precisão, como peso, altura e dinheiro.
* Todo banco de dados deve possuir uma **Chave Primária**, pois ela garante que cada registro seja único.
* Use `SELECT * FROM tabela;` para conferir se os dados foram gravados corretamente.

---

# Em resumo

Nesta aula aprendi os conceitos fundamentais de Banco de Dados utilizando MySQL. Configurei um servidor local com o XAMPP, acessei o phpMyAdmin e conectei o MySQL Workbench ao banco de dados. Criei bancos e tabelas, conheci os principais tipos de dados, inseri meu primeiro registro utilizando `INSERT INTO` e consultei as informações com `SELECT`. Também compreendi a importância de utilizar uma Chave Primária para impedir registros duplicados e por que armazenar a data de nascimento é uma solução melhor do que armazenar a idade.

---

**Resumo Relâmpago**

1. Um Banco de Dados armazena informações organizadas em tabelas.
2. O XAMPP cria um servidor local para testes, utilizando Apache e MySQL.
3. O phpMyAdmin permite administrar bancos de dados por uma interface gráfica.
4. O MySQL Workbench facilita a escrita e execução de comandos SQL.
5. `CREATE DATABASE` cria um novo banco de dados.
6. `USE cadastro;` seleciona o banco onde os próximos comandos serão executados.
7. `CREATE TABLE` cria tabelas com diferentes tipos de dados.
8. `INSERT INTO` adiciona novos registros e `SELECT *` exibe todos os dados.
9. A data de nascimento é melhor que a idade, pois não muda com o tempo.
10. Toda tabela deve possuir uma **Chave Primária**, garantindo que cada registro seja único.

---

# Chave Primária, AUTO_INCREMENT e Inserção de Registros

**Ideia principal**

Corrigido um problema importante da tabela **pessoas**: a ausência de uma **Chave Primária (Primary Key)**.

Criar um campo identificador chamado **id**, configurá-lo como **AUTO_INCREMENT**, inserir registros automaticamente e cadastrar vários dados utilizando um único comando `INSERT`.

Também criei um novo banco de dados chamado **vendas**, contendo uma tabela de produtos.

---

**Revisando o problema da tabela anterior**

Na tabela criada anteriormente existia um problema:

Duas pessoas poderiam ser cadastradas várias vezes sem nenhuma forma de diferenciá-las.

- **Exemplo:**

| Nome  | Nascimento |
| ----- | ---------- |
| Bruss | 29/05/2007 |
| Bruss | 29/05/2007 |

Como os dados são iguais, o banco não sabe qual registro é qual.

Em sistemas reais isso gera diversos problemas.

Por isso existe a **Chave Primária**.

---

**O que é uma Chave Primária?**

A **Primary Key (PK)** é um campo que identifica cada registro de forma única.

Ela possui duas características principais:

* não pode possuir valores repetidos;
* não pode possuir valores nulos (`NULL`).

Cada linha da tabela terá um identificador exclusivo.

---

> Analogia

Imagine uma sala de aula.

Mesmo que existam dois alunos chamados João, cada um possui um **RA (Registro Acadêmico)** diferente.

O banco de dados funciona da mesma forma.

O nome pode repetir.

O identificador nunca.

---

**Apagando a tabela antiga**

Como a tabela foi criada sem uma Chave Primária, o primeiro passo é removê-la.

```sql
DROP TABLE pessoas;
```

- **Explicação**

**DROP TABLE**

Remove completamente uma tabela do banco de dados.

Todos os registros armazenados nela serão apagados.

Por isso esse comando deve ser utilizado com cuidado.

---

## Criando uma tabela corretamente

Agora a tabela será recriada com um identificador único.

```sql
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```

---

**Explicação linha por linha**

**id INT**

Cria uma coluna chamada **id**.

Ela armazenará apenas números inteiros.

---

**NOT NULL**

Impede que o campo fique vazio.

Todo registro obrigatoriamente terá um valor.

---

**AUTO_INCREMENT**

Esse recurso faz com que o MySQL gere automaticamente um novo número para cada registro inserido.

- **Exemplo**

Primeira pessoa:

```
id = 1
```

Segunda:

```
id = 2
```

Terceira:

```
id = 3
```

E assim sucessivamente.

O desenvolvedor não precisa controlar essa numeração manualmente.

---

**PRIMARY KEY (id)**

Define que o campo **id** será a Chave Primária da tabela.

Isso garante que:

* nenhum ID será repetido;
* cada registro poderá ser identificado individualmente.

---

**Verificando a estrutura**

Depois de criar a tabela:

```sql
DESCRIBE pessoas;
```

ou

```sql
DESC pessoas;
```

Esse comando mostra:

* nome das colunas;
* tipo dos dados;
* se aceitam valores nulos;
* qual é a Chave Primária;
* outras características da tabela.

É muito útil para conferir se a estrutura foi criada corretamente.

---

**Inserindo um registro informando o ID**

Primeiro exemplo:

```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(1, 'Bruss', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro');
```

Depois:

```sql
SELECT * FROM pessoas;
```

O MySQL exibirá todos os registros da tabela.

---

**Por que informar o ID manualmente não é o ideal?**

Mesmo utilizando `AUTO_INCREMENT`, ainda é possível informar um número manualmente.

Porém isso não é recomendado.

Imagine que eu escolha um número já existente.

O banco retornará um erro informando que a Chave Primária está duplicada.

Além disso, o objetivo do `AUTO_INCREMENT` é justamente gerar esse número automaticamente.

---

**Utilizando DEFAULT**

O correto é utilizar:

```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Bruss', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro');
```

## DEFAULT

Quando utilizo `DEFAULT` na coluna `id`, estou dizendo ao MySQL:

> "Utilize o valor padrão definido para essa coluna."

Como ela possui `AUTO_INCREMENT`, o próprio banco gera o próximo número disponível.

Essa é a forma mais utilizada em sistemas profissionais.

---

**Consultando os registros**

Depois da inserção:

```sql
SELECT * FROM pessoas;
```

O resultado será semelhante a:

| id | nome  | nascimento |
| -: | ----- | ---------- |
|  1 | Bruss | 2007-05-29 |

Caso eu insira outra pessoa utilizando `DEFAULT`, o próximo ID será:

```
2
```

Depois:

```
3
```

E assim por diante.

> **Observação:** Na anotação original aparece que o ID seria um "número aleatório". Na verdade, com `AUTO_INCREMENT`, o MySQL gera um número **sequencial**, normalmente 1, 2, 3, 4... (salvo situações específicas, como exclusões ou alterações da sequência).

---

# Inserindo vários registros ao mesmo tempo

Uma grande vantagem do SQL é permitir inserir diversos registros utilizando apenas um comando.

A sintaxe correta é:

```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Bruss',   '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro'),
(DEFAULT, 'João',    '2007-07-10', 'm', 78.00, 1.73, DEFAULT),
(DEFAULT, 'Douglas', '2003-09-17', 'm', 70.00, 1.35, DEFAULT),
(DEFAULT, 'Cleiton', '2001-05-13', 'm', 64.00, 1.85, DEFAULT),
(DEFAULT, 'Jones',   '2009-02-19', 'm', 69.00, 1.76, 'Espanhol'),
(DEFAULT, 'Lucas',   '2006-02-20', 'm', 86.00, 1.95, 'Estadunidense');
```

---

**Consultando os dados**

Após inserir os registros:

```sql
SELECT * FROM pessoas;
```

O banco exibirá todos os cadastros armazenados.

---

# Fluxo completo de criação do banco

**1. Criar o banco**

```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```

---

**2. Selecionar o banco**

```sql
USE cadastro;
```

---

**3. Criar a tabela**

```sql
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```

---

**4. Conferir a estrutura**

```sql
DESCRIBE pessoas;
```

---

**5. Inserir registros**

```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Bruss', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro');
```

---

**6. Consultar os dados**

```sql
SELECT * FROM pessoas;
```

---

# Projeto Prático — Banco de Dados de Vendas

Depois dos exercícios anteriores, foi criado um novo banco de dados para armazenar produtos.

---

**Criando o banco**

```sql
CREATE DATABASE vendas
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```

Depois:

```sql
USE vendas;
```

---

**Criando a tabela de produtos**

```sql
CREATE TABLE produtos (
    codigoProduto INT NOT NULL AUTO_INCREMENT,
    nomeProduto VARCHAR(50) NOT NULL,
    precoProduto DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (codigoProduto)
) DEFAULT CHARSET=utf8;
```

- **Explicação**

**codigoProduto**

Identificador único do produto.

---

**AUTO_INCREMENT**

Cada novo produto recebe automaticamente um código exclusivo.

---

**nomeProduto**

Armazena o nome do produto.

---

**precoProduto**

Armazena o preço do produto com duas casas decimais.

Foi utilizado `DECIMAL(10,2)` porque é o tipo mais indicado para valores monetários, evitando problemas de precisão que podem ocorrer com `FLOAT`.

---

**Conferindo a estrutura*

```sql
DESCRIBE produtos;
```

---

**Inserindo produtos**

```sql
INSERT INTO produtos
(codigoProduto, nomeProduto, precoProduto)
VALUES
(DEFAULT, 'Arroz', 23.50),
(DEFAULT, 'Feijão', 50.00),
(DEFAULT, 'Salgadinho', 12.00),
(DEFAULT, 'Café', 70.00),
(DEFAULT, 'Chocolate', 40.00),
(DEFAULT, 'Picanha', 100.99),
(DEFAULT, 'Frango', 32.40),
(DEFAULT, 'Chiclete', 10.50),
(DEFAULT, 'Sorvete', 49.99),
(DEFAULT, 'Refrigerante', 20.78);
```

> **Observação:** Os valores numéricos não precisam estar entre aspas. O MySQL até pode convertê-los automaticamente, mas a prática recomendada é armazená-los como números.

---

**Consultando os produtos**

```sql
SELECT * FROM produtos;
```

Esse comando exibirá todos os produtos cadastrados juntamente com seus códigos e preços.

---

**Dicas importantes**

* Toda tabela deve possuir uma **Chave Primária**.
* Sempre utilize `AUTO_INCREMENT` quando precisar gerar identificadores automaticamente.
* Prefira `DEFAULT` em vez de informar manualmente o valor da chave primária.
* Utilize `DECIMAL` para armazenar preços e outros valores monetários.
* Antes de inserir grandes quantidades de dados, confira a estrutura da tabela com `DESCRIBE`.

---

# Em resumo

Nesta aula aprendi a criar tabelas utilizando uma **Chave Primária** com `AUTO_INCREMENT`, garantindo que cada registro tenha um identificador único. Também compreendi a diferença entre informar o ID manualmente e utilizar `DEFAULT`, que permite ao MySQL gerar o próximo valor automaticamente. Além disso, aprendi a inserir vários registros em um único comando `INSERT`, consultar os dados com `SELECT` e desenvolvi um segundo projeto criando um banco de dados de vendas para armazenar produtos.

---

**Resumo Relâmpago**

1. A Chave Primária identifica cada registro de forma única.
2. `AUTO_INCREMENT` gera automaticamente um novo ID para cada registro.
3. `PRIMARY KEY (id)` impede IDs duplicados.
4. `DESCRIBE` mostra a estrutura da tabela.
5. `DEFAULT` permite que o MySQL gere automaticamente o valor do ID.
6. `INSERT INTO` pode inserir um ou vários registros de uma só vez.
7. `SELECT * FROM` exibe todos os registros da tabela.
8. `DECIMAL` é o tipo ideal para armazenar preços.
9. O banco **vendas** foi criado para armazenar produtos com código, nome e preço.
10. Utilizar uma estrutura correta desde o início evita erros e facilita o desenvolvimento de sistemas maiores.

---

# Alterando a Estrutura das Tabelas (ALTER TABLE)

**Ideia principal**

Utilizando o comando **`ALTER TABLE`**, responsável por modificar a estrutura de uma tabela já existente.

Com ele é possível:

* adicionar colunas;
* remover colunas;
* alterar o tipo de um campo;
* modificar restrições (*constraints*);
* renomear colunas;
* renomear tabelas;
* alterar a posição das colunas;
* adicionar Chaves Primárias.

Esse comando é um dos mais importantes do SQL, pois permite evoluir um banco de dados sem precisar recriá-lo do zero.

---

**O que é ALTER TABLE?**

O comando:

```sql
ALTER TABLE
```

serve para modificar uma tabela que já existe.

Enquanto o `CREATE TABLE` cria uma tabela nova, o `ALTER TABLE` faz alterações em uma tabela já criada.

> Analogia

Imagine que uma tabela seja uma casa.

* `CREATE TABLE` → construir a casa.
* `ALTER TABLE` → reformar a casa.

Você pode adicionar quartos, remover paredes ou trocar portas, sem precisar demolir tudo.

---

# Selecionando o banco

Antes de qualquer alteração, é necessário informar ao MySQL qual banco será utilizado.

```sql
USE cadastro;
```

A partir desse momento, todos os comandos serão executados dentro do banco **cadastro**.

---

**Estrutura inicial da tabela**

A tabela utilizada na aula foi:

```sql
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```

---

## Adicionando uma nova coluna

Para adicionar uma coluna chamada **profissao**:

```sql
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20);
```

- **Explicação**

**ALTER TABLE pessoas**

Indica qual tabela será modificada.

**ADD COLUMN**

Adiciona uma nova coluna.

**profissao**

Nome da nova coluna.

**VARCHAR(20)**

Permite armazenar até 20 caracteres.

---

**Onde a coluna será criada?**

Quando nenhuma posição é informada, o MySQL adiciona a coluna **no final da tabela**.

- **Exemplo:**

Antes:

| id | nome | nascimento | sexo |
| -- | ---- | ---------- | ---- |

Depois:

| id | nome | nascimento | sexo | profissão |

---

**Verificando a estrutura**

Após qualquer alteração, é recomendado executar:

```sql
DESCRIBE pessoas;
```

ou

```sql
DESC pessoas;
```

Assim é possível conferir se a alteração foi aplicada corretamente.

---

# Mudando a posição da coluna

Caso a coluna tenha sido criada no lugar errado, posso removê-la e criá-la novamente na posição desejada.

```sql
ALTER TABLE pessoas
DROP COLUMN profissao;
```

Depois:

```sql
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20) AFTER nome;
```

---

**O que significa AFTER?**

O comando:

```sql
AFTER nome
```

faz com que a nova coluna seja criada **logo após a coluna `nome`**.

Resultado:

| id | nome | profissão | nascimento |

---

**Observação importante**

No MySQL existe apenas o comando:

```sql
AFTER
```

Não existe um comando chamado `BEFORE` para posicionar colunas antes de outra.

Para colocar uma coluna no início da tabela utiliza-se outro comando, visto a seguir.

---

## Adicionando uma coluna no início

```sql
ALTER TABLE pessoas
ADD COLUMN codigo INT FIRST;
```

**O que faz?**

A palavra:

```sql
FIRST
```

coloca a nova coluna como a primeira da tabela.

Resultado:

| codigo | id | nome | profissão | nascimento |

---

# Removendo uma coluna

Se ela não for mais necessária:

```sql
ALTER TABLE pessoas
DROP COLUMN codigo;
```

A coluna será removida da estrutura da tabela.

> **Atenção:** Ao remover uma coluna, todos os dados armazenados nela também são apagados.

---

# Alterando o tipo de uma coluna

Também é possível alterar o tipo de um campo já existente.

- **Exemplo:**

```sql
ALTER TABLE pessoas
MODIFY COLUMN profissao VARCHAR(30) NOT NULL;
```

**O que aconteceu?**

* o tamanho passou de 20 para 30 caracteres;
* o campo passou a ser obrigatório (`NOT NULL`).

---

**Por que apareceu um aviso??*

Apareceu um símbolo de alerta (⚠️).

Isso aconteceu porque já existiam registros cadastrados.

Esses registros não possuíam valor na coluna **profissao**.

Como a coluna passou a ser obrigatória (`NOT NULL`), o MySQL encontrou valores vazios e gerou um aviso.

Esse aviso é conhecido como **truncation warning** ou aviso de conversão/truncamento de dados, dependendo da situação.

---

## Corrigindo o problema

Para evitar esse aviso, pode-se definir um valor padrão.

```sql
ALTER TABLE pessoas
MODIFY COLUMN profissao VARCHAR(30) NOT NULL DEFAULT '';
```

**O que significa?**

Sempre que um novo registro não informar a profissão, o MySQL armazenará uma string vazia (`''`) como valor padrão.

Isso impede que o campo fique nulo.

---

# Renomeando uma coluna

Também posso alterar o nome de uma coluna.

```sql
ALTER TABLE pessoas
CHANGE COLUMN profissao prof VARCHAR(30) NOT NULL DEFAULT '';
```

- **Explicação**

Ao utilizar `CHANGE COLUMN`, é obrigatório informar novamente:

* o novo nome;
* o tipo de dado;
* as restrições (*constraints*).

**Antes**

```text
profissao
```

**Depois**

```text
prof
```

---

**Verificando a alteração**

```sql
DESCRIBE pessoas;
```

Assim é possível conferir se o novo nome foi aplicado corretamente.

---

# Renomeando uma tabela

Também é possível alterar o nome da tabela.

```sql
ALTER TABLE pessoas
RENAME TO estudantes;
```

Agora a tabela deixa de se chamar **pessoas** e passa a se chamar **estudantes**.

---

**Conferindo**

```sql
DESCRIBE estudantes;
```

Se o comando funcionar, significa que a tabela foi renomeada corretamente.

---

# Criando uma nova tabela — cursos

Foi criada uma nova tabela chamada **cursos**.

```sql
CREATE TABLE IF NOT EXISTS cursos (
    nome VARCHAR(50) NOT NULL UNIQUE,
    descricao TEXT,
    carga INT UNSIGNED,
    totalaulas INT,
    ano YEAR DEFAULT 2026
) DEFAULT CHARSET=utf8;
```

---

**Explicando cada campo**

- IF NOT EXISTS

Evita erro caso a tabela já exista.

O MySQL simplesmente ignora a criação.

---

- nome

```sql
VARCHAR(50)
```

Nome do curso.

---

- UNIQUE

Impede nomes repetidos.

- **Exemplo:**

```
Informática
Informática
```

O segundo cadastro será recusado.

---

- descricao

```sql
TEXT
```

Utilizado para textos longos.

É ideal para descrições completas.

---

- carga

```sql
INT UNSIGNED
```

Armazena apenas números positivos.

Como carga horária nunca será negativa, `UNSIGNED` é uma escolha adequada.

---

- totalaulas

Quantidade de aulas do curso.

---

- ano

```sql
YEAR
```

Armazena apenas o ano.

Caso nenhum valor seja informado, será utilizado:

```
2026
```

---

## Adicionando um ID

Depois foi adicionada uma coluna identificadora.

```sql
ALTER TABLE cursos
ADD COLUMN idcurso INT FIRST;
```

Ela será criada na primeira posição da tabela.

---

## Criando a Chave Primária

O comando:

```sql
ALTER TABLE cursos
ADD PRIMARY KEY (idcurso);
```

Agora `idcurso` passa a identificar cada curso de forma única.

---

## Transformando em AUTO_INCREMENT

Depois:

```sql
ALTER TABLE cursos
MODIFY COLUMN idcurso INT NOT NULL AUTO_INCREMENT;
```

Agora o próprio MySQL gera automaticamente o código de cada curso.

---

## Conferindo a estrutura

```sql
DESC cursos;
```

Esse comando exibirá toda a estrutura da tabela, incluindo:

* tipos de dados;
* chave primária;
* valores padrão;
* restrições.

---

# Tuplas

Durante os estudos pode aparecer o termo:

```
Tupla
```

**O que é uma tupla**

No contexto de Banco de Dados, **tupla** é simplesmente um **registro**, ou seja, uma linha da tabela.

- **Exemplo:**

| id | nome  |
| -- | ----- |
| 1  | Bruss |

Toda essa linha corresponde a uma tupla.

Hoje em dia é muito mais comum utilizar o termo **registro**, mas ambos possuem o mesmo significado.

---

# Resumo dos principais comandos ALTER TABLE

| Comando           | Função                                                       |
| ----------------- | ------------------------------------------------------------ |
| `ADD COLUMN`      | Adiciona uma nova coluna.                                    |
| `DROP COLUMN`     | Remove uma coluna.                                           |
| `MODIFY COLUMN`   | Altera o tipo de dado ou as restrições de uma coluna.        |
| `CHANGE COLUMN`   | Renomeia uma coluna e permite alterar seu tipo e restrições. |
| `RENAME TO`       | Renomeia a tabela.                                           |
| `FIRST`           | Coloca uma coluna como a primeira da tabela.                 |
| `AFTER coluna`    | Posiciona uma nova coluna após outra coluna específica.      |
| `ADD PRIMARY KEY` | Define uma Chave Primária para a tabela.                     |

---

# Passo a passo

**1.**

Selecionar o banco.

```sql
USE cadastro;
```

**2.**

Adicionar uma coluna.

```sql
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20);
```

**3.**

Conferir.

```sql
DESCRIBE pessoas;
```

**4.**

Remover a coluna.

```sql
ALTER TABLE pessoas
DROP COLUMN profissao;
```

**5.**

Criá-la novamente após `nome`.

```sql
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20) AFTER nome;
```

**6.**

Adicionar uma coluna no início.

```sql
ALTER TABLE pessoas
ADD COLUMN codigo INT FIRST;
```

**7.**

Remover essa coluna.

```sql
ALTER TABLE pessoas
DROP COLUMN codigo;
```

**8.**

Alterar o tipo da coluna.

```sql
ALTER TABLE pessoas
MODIFY COLUMN profissao VARCHAR(30) NOT NULL DEFAULT '';
```

**9.**

Renomear a coluna.

```sql
ALTER TABLE pessoas
CHANGE COLUMN profissao prof VARCHAR(30) NOT NULL DEFAULT '';
```

**10.**

Renomear a tabela.

```sql
ALTER TABLE pessoas
RENAME TO estudantes;
```

---

**Dicas importantes**

* Sempre utilize `DESCRIBE` ou `DESC` após alterar a estrutura de uma tabela para verificar se tudo foi aplicado corretamente.
* Evite remover colunas (`DROP COLUMN`) sem necessidade, pois todos os dados armazenados nelas serão perdidos.
* Utilize `DEFAULT` quando transformar um campo em `NOT NULL`, principalmente se já existirem registros na tabela.
* `CHANGE COLUMN` exige que o tipo de dado e as restrições sejam informados novamente.
* `ALTER TABLE` modifica apenas a **estrutura** da tabela; os registros permanecem, exceto quando uma coluna é removida.

---

# Em resumo

Nesta aula aprendi a utilizar o comando `ALTER TABLE` para modificar tabelas existentes. Adicionei, removi e reposicionei colunas, alterei tipos de dados e restrições, renomeei colunas e tabelas e compreendi como adicionar uma Chave Primária em uma tabela já criada. Também criei a tabela **cursos**, utilizando recursos como `UNIQUE`, `UNSIGNED`, `YEAR`, `AUTO_INCREMENT` e `IF NOT EXISTS`, entendendo como essas configurações tornam a estrutura do banco mais organizada e segura.

---

**Resumo Relâmpago**

1. `ALTER TABLE` modifica a estrutura de tabelas já existentes.
2. `ADD COLUMN` adiciona uma nova coluna.
3. `DROP COLUMN` remove uma coluna e seus dados.
4. `AFTER` posiciona uma coluna após outra, e `FIRST` a coloca no início da tabela.
5. `MODIFY COLUMN` altera o tipo de dado ou as restrições de uma coluna.
6. `CHANGE COLUMN` renomeia uma coluna e exige informar novamente seu tipo e restrições.
7. `RENAME TO` altera o nome da tabela.
8. `ADD PRIMARY KEY` define a chave primária de uma tabela.
9. `AUTO_INCREMENT` gera automaticamente identificadores únicos para novos registros.
10. O termo **tupla** é sinônimo de **registro**, representando uma linha da tabela.

---

# UPDATE, DELETE, TRUNCATE e Backup

**Ideia principal**

* `UPDATE` → altera dados;
* `DELETE` → remove registros específicos;
* `TRUNCATE` → remove todos os registros, mantendo a tabela;
* `DROP` → remove a própria tabela ou banco;
* **Backup/Export** → salva uma cópia do banco para poder restaurá-lo posteriormente.

Além disso, criei novamente o banco `cadastro`, com as tabelas `estudantes` e `cursos`, inseri vários registros e aprendi a exportar e importar o banco pelo MySQL Workbench.

---

## 1. Inserindo dados na tabela `cursos`

A tabela `cursos` já estava criada.

Para inserir um curso:

```sql
INSERT INTO cursos
(idcurso, nome, descricao, carga, totalaulas, ano)
VALUES
(DEFAULT, 'Algorritmoss', 'Lógica de programação. Você aprenderá sobre o desenvolvimento de soluções com aplicações da lógica...', 40, 10, 2026);
```

Nesse exemplo, foi cometido um erro de digitação:

```
Algorritmoss
```

O correto seria:

```
Algoritmos
```

Para corrigir um dado que já foi inserido, utilizamos o comando `UPDATE`.

---

## 2. UPDATE — Alterando dados

```sql
UPDATE cursos
SET nome = 'Algoritmos'
WHERE idcurso = 1;
```

Depois:

```
Ctrl + Enter
```

**O que aconteceu?**

O comando procurou o curso cujo:

```
idcurso = 1
```

e alterou o valor da coluna `nome`.

**Antes**

```
Algorritmoss
```

**Depois**

```
Algoritmos
```

---

# Entendendo o UPDATE

A estrutura básica é:

```sql
UPDATE tabela
SET coluna = novo_valor
WHERE condição;
```

**`UPDATE cursos`**

Informa qual tabela será alterada.

**`SET`**

Define o que será modificado.

**`WHERE`**

Define **qual registro** será alterado.

Isso é extremamente importante.

Sem o `WHERE`, podemos alterar todos os registros da tabela.

---

# Cuidado com o WHERE

Imagine:

```sql
UPDATE cursos
SET nome = 'Algoritmos';
```

Nesse caso, não existe `WHERE`.

Consequentemente, **todos os cursos terão o nome alterado para `Algoritmos`**.

Por isso, quando queremos alterar apenas um registro, normalmente utilizamos a Chave Primária:

```sql
WHERE idcurso = 1;
```

A Chave Primária torna a identificação do registro muito mais precisa.

---

## 3. Alterando vários campos ao mesmo tempo

Também é possível modificar várias colunas utilizando um único `UPDATE`.

```sql
UPDATE cursos
SET nome = 'Algoritmos',
    carga = 24,
    totalaulas = 6
WHERE idcurso = 1;
```

As alterações são separadas por vírgulas.

Nesse caso, o registro de `idcurso = 1` terá três campos modificados:

* `nome`;
* `carga`;
* `totalaulas`.

---

## 4. Safe Update Mode do MySQL Workbench

O MySQL Workbench possui um mecanismo de proteção chamado **Safe Updates**.

Ele evita comandos perigosos de `UPDATE` e `DELETE` que não possuem uma condição suficientemente restritiva.

Isso ajuda a evitar situações como:

```sql
UPDATE cursos
SET nome = 'Algoritmos';
```

ou:

```sql
DELETE FROM cursos;
```

sem perceber que estamos afetando a tabela inteira.

---

## Desativando o Safe Updates

No MySQL Workbench:

```
Edit
↓
Preferences
↓
SQL Editor
```

No final da tela, desmarque:

```
Safe Updates (reject UPDATEs and DELETEs with no restrictions)
```

Depois clique em:

```text
OK
```

Para a alteração entrar em funcionamento, é necessário **reconectar ao servidor**.

---

**Importante**

Não é recomendado desativar essa proteção sem necessidade.

O Safe Updates existe justamente para evitar acidentes.

Um comando errado pode modificar ou excluir **milhares de registros de uma vez**.

Se for necessário realizar uma operação em toda a tabela, é melhor ter certeza absoluta do que está sendo feito antes de desativar a proteção.

---

## 5. Alterando dados diretamente pela tabela

Existe outra maneira de corrigir vários dados utilizando a interface do Workbench.

Primeiro:

```sql
SELECT * FROM cursos;
```

Depois:

```
Ctrl + Enter
```

O Workbench mostrará os registros em formato de tabela.

É possível editar os valores diretamente na grade.

Depois de fazer as alterações:

```
Apply
```

O Workbench mostrará o SQL que será executado.

Depois clique novamente em:

```
Apply
```

para confirmar.

Essa opção é bastante útil quando precisamos corrigir visualmente vários registros.

---

## 6. DELETE — Excluindo registros

Para excluir um registro específico:

```sql
DELETE FROM cursos
WHERE idcurso = 1;
```

Depois:

```
Ctrl + Enter
```

O registro cujo `idcurso` é `1` será removido.

---

**DELETE não apaga a tabela**

Isso é importante.

```sql
DELETE FROM cursos
WHERE idcurso = 1;
```

remove apenas o **registro selecionado**.

A tabela continua existindo.

Sua estrutura também continua existindo.

- **Por exemplo:**

```
Tabela cursos
├── idcurso
├── nome
├── descricao
├── carga
├── totalaulas
└── ano
```

Apenas uma das linhas será removida.

---

# DELETE sem WHERE

Também é possível escrever:

```sql
DELETE FROM cursos;
```

Porém isso remove **todos os registros da tabela**.

A tabela continua existindo, mas ficará sem nenhuma linha.

Por isso, `DELETE` sem `WHERE` deve ser utilizado com extremo cuidado.

---

## 7. TRUNCATE TABLE

Outro comando é:

```sql
TRUNCATE TABLE cursos;
```

Esse comando remove **todos os registros da tabela**.

Porém, diferentemente de `DROP TABLE`, a tabela continua existindo.

---

# DELETE x TRUNCATE x DROP

Essa diferença é fundamental.

| Comando          | O que acontece                                     |
| ---------------- | -------------------------------------------------- |
| `DELETE`         | Remove registros específicos ou todos os registros |
| `TRUNCATE TABLE` | Remove todos os registros rapidamente              |
| `DROP TABLE`     | Remove a tabela inteira                            |
| `DROP DATABASE`  | Remove o banco de dados inteiro                    |

---

**`DELETE`**

```sql
DELETE FROM cursos
WHERE idcurso = 1;
```

Remove apenas o registro indicado.

---

**`TRUNCATE`**

```sql
TRUNCATE TABLE cursos;
```

Remove todas as linhas.

A estrutura continua:

```
cursos
├── idcurso
├── nome
├── descricao
├── carga
├── totalaulas
└── ano
```

Mas não existem mais registros.

---

**`DROP`**

```sql
DROP TABLE cursos;
```

Aqui a própria tabela deixa de existir.

Não sobra nem a estrutura.

---

> Analogia

Imagine um caderno.

**DELETE**

Você apaga algumas linhas.

**TRUNCATE**

Você apaga todas as anotações, mas continua com o caderno.

**DROP**

Você joga o caderno fora.

Essa diferença ajuda a memorizar os três comandos.

---

## 8. Criando novamente o banco `cadastro`

Agora foi criado novamente um banco para praticar com duas tabelas:

* `estudantes`;
* `cursos`.

```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```

Depois:

```sql
USE cadastro;
```

---

## 9. Criando a tabela `estudantes`

```sql
CREATE TABLE estudantes (
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro'
) DEFAULT CHARSET=utf8;
```

Nesse momento a tabela ainda não possui um identificador.

Então adicionamos `profissao`:

```sql
ALTER TABLE estudantes
ADD COLUMN profissao VARCHAR(50) AFTER nome;
```

A coluna ficará logo depois de `nome`.

---

## 10. Adicionando a Chave Primária

```sql
ALTER TABLE estudantes
ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST;
```

Esse comando faz três coisas ao mesmo tempo:

**`ADD COLUMN`**

Adiciona a coluna `id`.

**`AUTO_INCREMENT`**

Gera automaticamente os números.

**`PRIMARY KEY`**

Transforma `id` na Chave Primária.

**`FIRST`**

Coloca a coluna no início da tabela.

A estrutura fica aproximadamente:

```
id
nome
profissao
nascimento
sexo
peso
altura
nacionalidade
```

---

## 11. Criando a tabela `cursos`

```sql
CREATE TABLE IF NOT EXISTS cursos (
    nome VARCHAR(50) NOT NULL UNIQUE,
    descricao TEXT,
    carga INT UNSIGNED,
    totalaulas INT,
    ano YEAR DEFAULT 2026
) DEFAULT CHARSET=utf8;
```

Depois adicionamos o identificador:

```sql
ALTER TABLE cursos
ADD COLUMN idcurso INT AUTO_INCREMENT PRIMARY KEY FIRST;
```

Agora temos duas tabelas independentes:

```
cadastro
│
├── estudantes
│
└── cursos
```

---

## 12. Inserindo vários cursos

```sql
INSERT INTO cursos
(nome, descricao, carga, totalaulas, ano)
VALUES
('Algoritmos', 'Lógica de programação para desenvolvimento de algoritmos e soluções computacionais.', 40, 10, 2026),
('Excel Essencial', 'Criação de planilhas, gráficos, fórmulas, funções e armazenamento em nuvem.', 40, 10, 2027),
('Excel Avançado I', 'Funções avançadas para cálculos, relatórios, gráficos e banco de dados.', 24, 6, 2028),
('Excel Avançado II', 'Recursos avançados do Excel para automação e análise de dados.', 24, 6, 2025),
('Formação Excel do Básico ao Avançado', 'Curso completo de Excel 365 do nível básico ao avançado.', 72, 18, 2026),
('Desenvolvedor Web Front-end I', 'Desenvolvimento de sites responsivos utilizando HTML e CSS.', 60, 15, 2027),
('Desenvolvedor Web Front-end II JavaScript', 'Desenvolvimento de interatividade em páginas web utilizando JavaScript.', 40, 12, 2028),
('PHP com MySQL', 'Desenvolvimento de sistemas web utilizando PHP e banco de dados MySQL.', 40, 12, 2025),
('Lógica de Programação com PHP', 'Desenvolvimento de algoritmos utilizando a linguagem PHP.', 40, 12, 2026);
```

O `idcurso` não precisa ser informado.

Isso acontece porque ele possui:

```sql
AUTO_INCREMENT
```

O MySQL gera automaticamente os IDs.

---

## 13. Inserindo vários estudantes

```sql
INSERT INTO estudantes
(nome, profissao, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Ana Beatriz Almeida Souza', 'Enfermeira', '1998-03-15', 'f', 58, 1.65, 'Brasileira'),
('Carlos Eduardo Pereira Lima', 'Engenheiro', '1995-07-22', 'm', 82, 1.78, 'Português'),
('Mariana Oliveira Santos', 'Professora', '2001-11-09', 'f', 64, 1.70, 'Brasileira'),
('João Victor Rodrigues Costa', 'Analista de Sistemas', '1997-01-30', 'm', 85, 1.80, 'Angolano'),
('Fernanda Martins Ribeiro', 'Enfermeira', '1999-05-18', 'f', 55, 1.62, 'Brasileira'),
('Lucas Henrique Alves Rocha', 'Advogado', '1996-12-03', 'm', 76, 1.75, 'Argentino'),
('Juliana Ferreira Gomes', 'Médica', '2000-08-27', 'f', 60, 1.68, 'Brasileira'),
('Pedro Henrique Barbosa Silva', 'Contador', '1994-04-14', 'm', 88, 1.82, 'Chileno'),
('Camila Dias Carvalho', 'Designer', '2002-09-06', 'f', 52, 1.60, 'Colombiana'),
('Rafael Moreira Araújo', 'Administrador', '1993-02-25', 'm', 79, 1.77, 'Brasileiro'),
('Bruna Cardoso Monteiro', 'Psicóloga', '1998-10-12', 'f', 59, 1.66, 'Portuguesa'),
('Felipe Nascimento Teixeira', 'Desenvolvedor', '1997-06-19', 'm', 90, 1.83, 'Brasileiro'),
('Larissa Batista Correia', 'Arquiteta', '2001-03-08', 'f', 63, 1.69, 'Mexicana'),
('Gabriel Mendes Lopes', 'Técnico em Informática', '1995-11-21', 'm', 74, 1.74, 'Brasileiro'),
('Isabela Ramos Fernandes', 'Nutricionista', '1999-07-02', 'f', 57, 1.63, 'Espanhola'),
('Thiago Gonçalves Vieira', 'Policial', '1996-01-17', 'm', 84, 1.79, 'Brasileiro'),
('Amanda Castro Moura', 'Farmacêutica', '2000-12-29', 'f', 61, 1.67, 'Italiana'),
('Daniel Freitas Andrade', 'Empresário', '1994-05-10', 'm', 87, 1.81, 'Brasileiro');
```

Novamente, o `id` não foi informado porque o `AUTO_INCREMENT` cuida dele.

---

## 14. Conferindo as tabelas

Para verificar a estrutura:

```sql
DESC estudantes;
```

e:

```sql
DESC cursos;
```

Para visualizar os dados:

```sql
SELECT * FROM estudantes;
```

e:

```sql
SELECT * FROM cursos;
```

---

# Backup do banco de dados

Depois de criar e preencher o banco, aprendi a fazer um **backup**.

Backup é uma cópia dos dados que pode ser utilizada posteriormente para recuperar o banco.

Isso é fundamental porque bancos de dados podem conter informações muito importantes.

---

## Exportando o banco pelo MySQL Workbench

No Workbench:

```
Server
↓
Data Export
```

Depois:

1. Selecionar o banco de dados.
2. Selecionar **Dump Structure and Data**.
3. Manter a primeira opção selecionada.
4. Selecionar **Export to Self-Contained File**.
5. Marcar **Include Create Schema**.
6. Escolher o local onde o arquivo será salvo.
7. Clicar em **Start Export**.
8. Continuar a operação quando solicitado.
9. Informar a senha, caso seja solicitada.

---

**O que significa "Dump Structure and Data"?**

Essa opção é muito importante.

Ela salva:

**Structure**

A estrutura do banco:

* tabelas;
* colunas;
* tipos;
* chaves;
* configurações.

**Data**

Os registros armazenados nas tabelas.

Ou seja, o backup contém tanto:

```
Como o banco deve ser criado
```

quanto:

```
Quais dados estavam dentro dele
```

---

**O que é Self-Contained File?**

Significa que o backup será armazenado em **um único arquivo**.

Esse arquivo pode posteriormente ser utilizado para restaurar o banco.

É muito mais conveniente do que depender de vários arquivos separados.

---

# Importando o banco novamente

Para restaurar/importar o backup:

```
Server
↓
Data Import
```

Depois:

1. Selecionar **Import from Self-Contained File**.
2. Clicar nos três pontos `...`.
3. Localizar o arquivo de backup.
4. Selecionar o arquivo.
5. Clicar em **Start Import**.
6. Aguardar a conclusão.

Depois disso, o banco poderá ser restaurado no MySQL.

---

# Backup na prática

Podemos imaginar:

```
Banco original
      ↓
   EXPORT
      ↓
Arquivo de backup
      ↓
    IMPORT
      ↓
Banco restaurado
```

O **Export** tira uma cópia do banco.

O **Import** utiliza essa cópia para reconstruir o banco.

---

# Importância do Backup 

Imagine que eu tenha um banco com:

* 10.000 clientes;
* 5.000 produtos;
* milhares de vendas.

Se eu executar acidentalmente:

```sql
DROP DATABASE cadastro;
```

todos esses dados poderão ser perdidos.

Se existir um backup, posso restaurar o banco.

Por isso, em ambientes profissionais, backup é uma parte essencial da administração de bancos de dados.

---

# Comandos fundamentais desta aula

| Comando             | Função                                |
| ------------------- | ------------------------------------- |
| `INSERT INTO`       | Insere registros                      |
| `UPDATE`            | Altera registros                      |
| `SET`               | Define os novos valores               |
| `WHERE`             | Define quais registros serão afetados |
| `DELETE`            | Exclui registros                      |
| `TRUNCATE TABLE`    | Remove todos os registros             |
| `DROP TABLE`        | Remove a tabela                       |
| `SELECT`            | Consulta dados                        |
| `DESC` / `DESCRIBE` | Mostra a estrutura da tabela          |

---

# Diferença fundamental: UPDATE, DELETE, TRUNCATE e DROP

```
UPDATE
   ↓
Altera dados

DELETE
   ↓
Remove registros

TRUNCATE
   ↓
Remove todos os registros
   ↓
Mantém a tabela

DROP
   ↓
Remove a própria tabela
```

Essa diferença precisa estar muito bem entendida, porque esses comandos possuem consequências completamente diferentes.

---

**Dicas importantes**

* Sempre confira o `WHERE` antes de executar um `UPDATE` ou `DELETE`.
* Utilize a **Chave Primária** no `WHERE` quando quiser atingir um registro específico.
* Não desative o **Safe Updates** sem necessidade.
* `TRUNCATE` remove todos os registros, mas mantém a estrutura.
* `DROP TABLE` remove a tabela inteira.
* `DROP DATABASE` remove o banco inteiro.
* Faça backups antes de operações importantes.
* `AUTO_INCREMENT` permite que o MySQL controle automaticamente os identificadores.
* `INSERT` permite cadastrar vários registros de uma vez.
* O `SELECT` é útil para conferir se uma alteração realmente funcionou.

---

# Resumo final

Nesta aula aprendi a trabalhar diretamente com os **dados** das tabelas. Utilizei `UPDATE` para corrigir e alterar registros, `DELETE` para remover registros específicos e `TRUNCATE TABLE` para limpar completamente uma tabela sem apagar sua estrutura. Também compreendi a diferença entre essas operações e `DROP`, que remove a própria tabela. Depois recriei o banco `cadastro`, com as tabelas `estudantes` e `cursos`, inseri diversos registros e utilizei `SELECT` e `DESC` para verificar os resultados. Por fim, aprendi a realizar **backup e restauração** pelo MySQL Workbench usando Data Export e Data Import.

---

**Resumo Relâmpago**

1. `INSERT INTO` insere novos registros no banco.
2. `UPDATE` altera registros existentes.
3. `SET` define quais valores serão modificados.
4. `WHERE` determina exatamente quais registros serão afetados.
5. `DELETE` remove registros específicos ou todos os registros.
6. `TRUNCATE TABLE` remove todas as linhas, mas mantém a estrutura da tabela.
7. `DROP TABLE` remove a tabela inteira.
8. `AUTO_INCREMENT` gera automaticamente os IDs das novas linhas.
9. Backup salva uma cópia da estrutura e dos dados para recuperação futura.
10. No Workbench, **Data Export** cria o backup e **Data Import** permite restaurá-lo.

---

# Filtrando e Ordenando Registros

**Ideia principal**

Aprendi a **consultar registros de uma tabela de forma mais específica**.

Até agora, eu já conseguia fazer:

```sql
SELECT * FROM cursos;
```

Isso mostra **todos os registros e todas as colunas**.

Agora comecei a controlar melhor o resultado da consulta, podendo:

* ordenar registros;
* escolher quais colunas quero visualizar;
* filtrar registros;
* trabalhar com intervalos;
* procurar valores específicos;
* combinar condições;
* procurar palavras ou partes de palavras;
* utilizar operadores lógicos;
* utilizar padrões com `LIKE`.

Esse processo é chamado de **consulta** ou **Query**.

---

# Query

Uma **Query** é uma consulta feita ao banco de dados para pedir alguma informação.

É como fazer uma pergunta ao banco:

> "Quais cursos existem?"

```sql
SELECT * FROM cursos;
```

Ou uma pergunta mais específica:

> "Quais cursos são de 2028?"

```sql
SELECT * FROM cursos
WHERE ano = 2028;
```

Ou ainda:

> "Quais cursos de 2028 possuem quais cargas horárias?"

```sql
SELECT nome, carga
FROM cursos
WHERE ano = 2028;
```

Portanto, uma Query é basicamente uma forma de **pedir ao banco exatamente a informação que eu preciso**.

---

# Ordenando os registros com ORDER BY

O comando:

```sql
ORDER BY
```

serve para **organizar os resultados da consulta**.

---

## Ordem crescente

```sql
SELECT * FROM cursos
ORDER BY nome;
```

Nesse caso, os cursos serão organizados pelo campo `nome`.

Por padrão, o MySQL utiliza a ordem **crescente**.

Para textos, normalmente será:

```
A
B
C
D
...
Z
```

Para números:

```
1
2
3
4
5
...
```

---

## Ordem decrescente

Para inverter a ordem:

```sql
SELECT * FROM cursos
ORDER BY nome DESC;
```

`DESC` significa **descending**, ou seja, descendente/decrescente.

O resultado ficará aproximadamente:

```
Z
Y
X
...
C
B
A
```

---

## ASC e DESC

Também posso escrever explicitamente:

```sql
ORDER BY nome ASC;
```

`ASC` significa **ascending**, ou seja, crescente.

Portanto:

| Comando              | Ordem                |
| -------------------- | -------------------- |
| `ORDER BY nome ASC`  | Crescente            |
| `ORDER BY nome DESC` | Decrescente          |
| `ORDER BY nome`      | Crescente por padrão |

---

## Escolhendo quais colunas visualizar

Eu não preciso mostrar todas as colunas.

- **Por exemplo:**

```sql
SELECT nome, carga, ano
FROM cursos
ORDER BY nome;
```

Aqui estou pedindo somente:

* `nome`;
* `carga`;
* `ano`.

A coluna `idcurso`, por exemplo, não aparecerá no resultado.

---

# `SELECT *` x `SELECT coluna`

**Todas as colunas**

```sql
SELECT * FROM cursos;
```

O `*` significa:

> "Quero todas as colunas."

**Apenas algumas colunas**

```sql
SELECT nome, carga
FROM cursos;
```

Significa:

> "Quero somente `nome` e `carga`."

---

# Filtrando com WHERE

O comando:

```sql
WHERE
```

é utilizado para **filtrar os registros**.

> Por exemplo:

```sql
SELECT * FROM cursos
WHERE ano = 2028
ORDER BY nome;
```

Aqui estou dizendo:

> "Mostre os cursos cujo ano seja 2028 e organize os resultados pelo nome."

---

## Entendendo a Query por partes

```sql
SELECT * FROM cursos
WHERE ano = 2028
ORDER BY nome;
```

**`SELECT *`**

Quero todas as colunas.

**`FROM cursos`**

Os dados devem ser procurados na tabela `cursos`.

**`WHERE ano = 2028`**

Quero somente registros cujo ano seja `2028`.

**`ORDER BY nome`**

Depois de filtrar, organize o resultado pelo nome.

---

# Filtrando e escolhendo colunas

Também posso combinar `WHERE` com a seleção de colunas:

```sql
SELECT nome, carga
FROM cursos
WHERE ano = 2028
ORDER BY nome;
```

Agora o resultado mostrará somente:

```
nome
carga
```

e somente os cursos de:

```
2028
```

ordenados pelo nome.

---

# Operadores de comparação

No `WHERE`, posso utilizar vários operadores.

| Operador | Significado    |
| -------- | -------------- |
| `=`      | Igual          |
| `>`      | Maior que      |
| `<`      | Menor que      |
| `>=`     | Maior ou igual |
| `<=`     | Menor ou igual |
| `<>`     | Diferente de   |

---

- **Exemplos**

**Igual**

```sql
WHERE ano = 2028
```

Ano exatamente igual a 2028.

**Maior que**

```sql
WHERE carga > 24
```

Carga maior que 24.

**Menor que**

```sql
WHERE carga < 24
```

Carga menor que 24.

**Maior ou igual**

```sql
WHERE carga >= 24
```

Carga de 24 ou mais.

**Menor ou igual**

```sql
WHERE carga <= 24
```

Carga de 24 ou menos.

**Diferente**

```sql
WHERE ano <> 2028
```

Todos os registros cujo ano seja diferente de 2028.

---

# BETWEEN — Trabalhando com intervalo

Quando quero procurar valores dentro de um intervalo, posso utilizar:

```sql
BETWEEN
```

- **Exemplo:**

```sql
SELECT * FROM cursos
WHERE totalaulas BETWEEN 20 AND 30
ORDER BY nome;
```

Isso significa:

> "Mostre os cursos que possuem entre 20 e 30 aulas."

O `BETWEEN` inclui os limites.

Ou seja:

```
20 ≤ totalaulas ≤ 30
```

Então tanto `20` quanto `30` podem aparecer.

---

# IN — Procurando valores específicos

Também posso procurar vários valores específicos utilizando:

```sql
IN
```

- **Exemplo:**

```sql
SELECT nome, carga
FROM cursos
WHERE carga IN (16, 24)
ORDER BY nome;
```

Isso significa:

> "Mostre os cursos cuja carga seja 16 ou 24."

É como fazer:

```sql
WHERE carga = 16 OR carga = 24
```

Porém `IN` deixa a consulta mais organizada quando existem vários valores.

---

# Operadores lógicos

Também posso combinar condições utilizando operadores lógicos.

Os principais são:

* `AND`
* `OR`
* `NOT`

---

**AND**

`AND` significa **E**.

As duas condições precisam ser verdadeiras.

```sql
SELECT nome, carga, totalaulas
FROM cursos
WHERE carga > 24
AND totalaulas < 16
ORDER BY nome;
```

Estou procurando cursos que:

```
carga > 24
```

**E**

```
totalaulas < 16
```

As duas condições precisam ser atendidas pelo mesmo registro.

---

**OR**

`OR` significa **OU**.

```sql
SELECT nome, carga, totalaulas
FROM cursos
WHERE carga > 24
OR totalaulas < 16
ORDER BY nome;
```

Agora basta uma das condições ser verdadeira.

O curso será mostrado se:

```
carga > 24
```

**OU**

```
totalaulas < 16
```

---

**AND x OR**

Uma forma simples de memorizar:

**AND**

> "Precisa cumprir os dois requisitos."

**OR**

> "Pode cumprir qualquer um dos requisitos."

---

# Procurando um nome específico

Posso procurar um valor exato:

```sql
SELECT * FROM cursos
WHERE nome = 'Algoritmos';
```

Aqui o MySQL procurará um registro cujo nome seja exatamente:

```
Algoritmos
```

---

# LIKE — Procurando padrões

Quando não quero procurar um valor exatamente igual, posso utilizar:

```sql
LIKE
```

O `LIKE` é utilizado principalmente para **pesquisar textos através de padrões**.

Ele fica ainda mais poderoso quando combinado com:

```
%
_
```

Esses são chamados de **caracteres curinga** (*wildcards*).

---

# O símbolo `%`

O símbolo:

```
%
```

representa **zero ou mais caracteres**.

Por exemplo:

```sql
SELECT * FROM cursos
WHERE nome LIKE 'E%';
```

Significa:

> "O nome deve começar com `E`."

Pode encontrar:

```
Excel Essencial
Excel Avançado I
Excel Avançado II
```

porque todos começam com `E`.

---

# Procurando pela última letra

```sql
SELECT * FROM cursos
WHERE nome LIKE '%E';
```

Agora o `%` está no começo.

Isso significa:

> "Pode existir qualquer quantidade de caracteres antes, mas o nome precisa terminar com `E`."

- **Por exemplo:**

```
...E
```

---

# Procurando uma letra em qualquer posição

```sql
SELECT * FROM cursos
WHERE nome LIKE '%E%';
```

Agora o `E` pode aparecer em qualquer posição.

O padrão significa:

```
qualquer coisa + E + qualquer coisa
```

Então pode encontrar palavras como:

```
Excel
Desenvolvedor
PHP
```

desde que tenham `E` no texto.

---

# Procurando palavras que NÃO possuem determinada letra

Podemos utilizar `NOT LIKE`:

```sql
SELECT * FROM cursos
WHERE nome NOT LIKE '%E%';
```

Isso significa:

> "Mostre os cursos cujo nome não contém a letra `E`."

---

# Procurando duas letras em posições específicas

```sql
SELECT * FROM cursos
WHERE nome LIKE 'E%L%';
```

Aqui estou procurando um nome que:

1. comece com `E`;
2. depois tenha qualquer quantidade de caracteres;
3. depois tenha `L`;
4. depois possa ter qualquer quantidade de caracteres.

Representação:

```
E + qualquer coisa + L + qualquer coisa
```

---

# O símbolo `_`

Além do `%`, existe:

```
_
```

O sublinhado representa **exatamente um caractere**.

Essa é uma diferença muito importante:

| Símbolo | Significado             |
| ------- | ----------------------- |
| `%`     | Zero ou mais caracteres |
| `_`     | Exatamente um caractere |

---

# Combinando `%` e `_`

- **Exemplo:**

```sql
SELECT * FROM cursos
WHERE nome LIKE 'C%_';
```

Aqui:

```
C
```

precisa estar no começo.

Depois:

```
%
```

permite qualquer quantidade de caracteres.

E no final:

```
_
```

exige pelo menos **um caractere** naquela posição.

---

# Outro exemplo com `LIKE`

```sql
SELECT * FROM cursos
WHERE nome LIKE 'php%p_';
```

O padrão procura um nome que:

* comece com `php`;
* depois tenha zero ou mais caracteres;
* depois tenha `p`;
* depois tenha exatamente mais um caractere.

É importante observar que o `LIKE` trabalha com **padrões**, e não com uma simples comparação.

---

# Dois caracteres entre letras

```sql
SELECT * FROM cursos
WHERE nome LIKE 'P__T%';
```

Aqui temos:

```
P __ T %
```

O primeiro caractere precisa ser:

```
P
```

Depois temos:

```
__
```

Cada `_` representa exatamente um caractere.

Portanto, existem **dois caracteres entre `P` e `T`**.

Depois do `T`:

```
%
```

permite qualquer quantidade de caracteres.

---

# Procurando uma palavra em qualquer posição

```sql
SELECT * FROM cursos
WHERE nome LIKE '%silva%';
```

Aqui estou procurando `silva` em qualquer parte do texto.

Pode ser:

```
Silva
```

ou:

```
João Silva
```

ou:

```
Silva Desenvolvimento Web
```

dependendo dos dados existentes.

O padrão:

```
%silva%
```

significa:

```
qualquer coisa + silva + qualquer coisa
```

---

# Tabela de padrões do LIKE

| Query            | O que procura                                               |
| ---------------- | ----------------------------------------------------------- |
| `LIKE 'E%'`      | Começa com E                                                |
| `LIKE '%E'`      | Termina com E                                               |
| `LIKE '%E%'`     | Contém E em qualquer posição                                |
| `NOT LIKE '%E%'` | Não contém E                                                |
| `LIKE 'E%L%'`    | Começa com E e possui L depois                              |
| `LIKE 'C%_'`     | Começa com C e termina com exatamente um caractere após `%` |
| `LIKE 'P__T%'`   | Começa com P, possui dois caracteres e depois T             |
| `LIKE '%silva%'` | Contém "silva" em qualquer posição                          |

---

# `%` x `_`

Essa diferença é uma das coisas mais importantes desta aula.

Imagine:

```
%
```

como uma **caixa que pode receber qualquer quantidade de caracteres**.

Já:

```
_
```

é como um **espaço reservado para apenas um caractere**.

`%`

```
%
```

Pode representar:

```
nada
A
ABC
ABCDEFG
```

`_`

```
_
```

Representa somente:

```
A
```

um único caractere.

---

# Estrutura geral de uma consulta

Uma Query pode juntar várias dessas ferramentas:

```sql
SELECT colunas
FROM tabela
WHERE condição
ORDER BY coluna;
```

- **Por exemplo:**

```sql
SELECT nome, carga
FROM cursos
WHERE ano = 2028
ORDER BY nome;
```

Podemos interpretar como uma sequência:

```
SELECT
↓
O que quero ver?

FROM
↓
De onde vou pegar?

WHERE
↓
Quais registros quero?

ORDER BY
↓
Como quero organizar o resultado?
```

Essa estrutura é extremamente importante para entender SQL.

---

# Exemplo completo

Imagine que eu queira:

> "Mostrar o nome e a carga dos cursos de 2028, somente aqueles com carga maior que 24, organizados alfabeticamente."

A Query seria:

```sql
SELECT nome, carga
FROM cursos
WHERE ano = 2028
AND carga > 24
ORDER BY nome;
```

Aqui estou combinando:

* `SELECT` → escolhe as colunas;
* `FROM` → escolhe a tabela;
* `WHERE` → filtra;
* `AND` → adiciona outra condição;
* `ORDER BY` → organiza o resultado.

---

## Ordem lógica de uma consulta

Uma forma de pensar em uma Query é:

```
                 BANCO DE DADOS
                       ↓
                    TABELA
                       ↓
                     FROM
                       ↓
                  WHERE
               ┌───────┴───────┐
             FILTRO       CONDIÇÕES
                       ↓
                    SELECT
                       ↓
                 COLUNAS DESEJADAS
                       ↓
                  ORDER BY
                       ↓
                RESULTADO FINAL
```

Na escrita da Query, normalmente usamos:

```sql
SELECT
FROM
WHERE
ORDER BY
```

Mas conceitualmente estou dizendo:

> **De onde pegar → quais registros considerar → quais informações mostrar → como organizar.**

---

**Uma observação importante sobre textos**

Quando comparo um texto diretamente, utilizo aspas simples:

```sql
WHERE nome = 'Algoritmos';
```

Enquanto números normalmente são escritos sem aspas:

```sql
WHERE ano = 2028;
```

Embora o MySQL possa fazer algumas conversões automaticamente, é uma boa prática manter os tipos corretamente.

---

# Principais comandos desta aula

| Comando/Operador | Função                                         |
| ---------------- | ---------------------------------------------- |
| `SELECT`         | Escolhe os dados que serão exibidos            |
| `FROM`           | Indica a tabela consultada                     |
| `WHERE`          | Filtra registros                               |
| `ORDER BY`       | Ordena o resultado                             |
| `ASC`            | Ordem crescente                                |
| `DESC`           | Ordem decrescente                              |
| `=`              | Igual                                          |
| `>`              | Maior que                                      |
| `<`              | Menor que                                      |
| `>=`             | Maior ou igual                                 |
| `<=`             | Menor ou igual                                 |
| `<>`             | Diferente                                      |
| `BETWEEN`        | Procura dentro de um intervalo                 |
| `IN`             | Procura valores específicos                    |
| `AND`            | Todas as condições precisam ser verdadeiras    |
| `OR`             | Pelo menos uma condição precisa ser verdadeira |
| `LIKE`           | Procura padrões em textos                      |
| `NOT LIKE`       | Exclui textos que correspondem ao padrão       |
| `%`              | Zero ou mais caracteres                        |
| `_`              | Exatamente um caractere                        |

---

# O que é preciso memorizar

A estrutura:

```sql
SELECT ...
FROM ...
WHERE ...
ORDER BY ...;
```

é uma das bases das consultas SQL.

E preciso lembrar principalmente:

```
SELECT → o que quero ver
FROM → de onde vem
WHERE → o que quero filtrar
ORDER BY → como quero organizar
```

Além disso:

```
% → qualquer quantidade de caracteres
_ → exatamente um caractere
```

---

# Resumo final

Nesta aula aprendi a transformar consultas simples em consultas mais específicas. Utilizei `ORDER BY` para organizar registros em ordem crescente ou decrescente e aprendi que `SELECT` pode mostrar somente as colunas que realmente preciso. Com `WHERE`, consigo filtrar registros utilizando operadores como `=`, `>`, `<`, `>=`, `<=` e `<>`. Também aprendi `BETWEEN` para intervalos, `IN` para valores específicos e `AND`/`OR` para combinar condições. Por fim, conheci o `LIKE`, que permite pesquisar padrões em textos utilizando `%` e `_`, tornando as consultas muito mais flexíveis.

---

**Resumo Relâmpago**

1. **Query** é uma consulta feita ao banco de dados para obter informações.
2. `SELECT` define quais colunas quero visualizar.
3. `FROM` informa de qual tabela os dados serão retirados.
4. `WHERE` filtra os registros de acordo com uma condição.
5. `ORDER BY` organiza o resultado; `ASC` é crescente e `DESC` é decrescente.
6. `BETWEEN` pesquisa valores dentro de um intervalo, incluindo os limites.
7. `IN` permite procurar vários valores específicos.
8. `AND` exige que todas as condições sejam verdadeiras; `OR` permite qualquer uma.
9. `LIKE` pesquisa padrões em textos; `NOT LIKE` faz o contrário.
10. No `LIKE`, `%` representa zero ou mais caracteres e `_` representa exatamente um caractere.

---

# DISTINCT e Funções de Agregação

**Ideia principal**

Aprendi a **resumir informações do banco de dados** em vez de simplesmente mostrar todos os registros.

Até agora, eu estava principalmente consultando registros individuais:

```sql
SELECT * FROM cursos;
```

Agora aprendi a fazer perguntas mais gerais ao banco, como:

* Quais valores existem sem repetição?
* Quantos cursos existem?
* Quantos cursos possuem determinada característica?
* Qual é a maior carga horária?
* Qual é a menor quantidade de aulas?
* Qual é a soma das cargas horárias?
* Qual é a média?

Para isso, vou utilizar principalmente:

```
DISTINCT
COUNT()
MAX()
MIN()
SUM()
AVG()
```

Essas funções são chamadas de **funções de agregação**, porque pegam vários registros e produzem um **resultado resumido**.

---

# DISTINCT — Removendo valores repetidos

Para trazer valores sem repetição:

```sql
SELECT DISTINCT carga
FROM cursos
ORDER BY carga;
```

---

**O que o DISTINCT faz?**

Imagine que a tabela tenha:

| nome             | carga |
| ---------------- | ----: |
| Algoritmos       |    40 |
| Excel Essencial  |    40 |
| Excel Avançado I |    24 |
| PHP com MySQL    |    40 |
| Front-end I      |    60 |

Se eu fizer:

```sql
SELECT carga FROM cursos;
```

o resultado poderá ser:

```
40
40
24
40
60
```

Existem valores repetidos.

Agora:

```sql
SELECT DISTINCT carga
FROM cursos;
```

retorna:

```
24
40
60
```

O `DISTINCT` elimina as repetições do resultado.

---

> Analogia

Imagine que eu tenha uma lista de compras:

```
Arroz
Feijão
Arroz
Café
Café
Café
```

Se eu quiser saber **quais produtos diferentes existem**, não preciso ver o arroz três vezes e o café três vezes.

O resultado seria:

```
Arroz
Feijão
Café
```

É exatamente essa ideia do `DISTINCT`.

---

# COUNT() — Contando registros

Agora comecei a utilizar funções de agregação.

A primeira é:

```sql
COUNT()
```

Ela serve para **contar**.

- **Exemplo:**

```sql
SELECT COUNT(*)
FROM cursos;
```

Isso retorna a quantidade de registros existentes na tabela `cursos`.

---

**O que significa COUNT(*)?**

O `*` significa que quero considerar **todas as linhas**.

Então:

```sql
SELECT COUNT(*)
FROM cursos;
```

pode ser interpretado como:

> "Quantos registros existem na tabela `cursos`?"

Se houver 9 cursos:

```
9
```

será o resultado.

---

# COUNT() com WHERE

Posso combinar `COUNT()` com filtros.

```sql
SELECT COUNT(*)
FROM cursos
WHERE carga > 40;
```

Agora a pergunta é:

> "Quantos cursos possuem carga maior que 40 horas?"

O banco primeiro aplica:

```sql
WHERE carga > 40
```

e depois conta os registros encontrados.

---

**Como o banco pensa nessa consulta?**

```sql
SELECT COUNT(*)
FROM cursos
WHERE carga > 40;
```

Podemos imaginar:

```
Todos os cursos
      ↓
Filtrar carga > 40
      ↓
Cursos que sobraram
      ↓
COUNT(*)
      ↓
Quantidade
```

Essa lógica de **filtrar primeiro e agregar depois** é muito importante.

---

# COUNT(nome)

Também posso utilizar uma coluna dentro do `COUNT()`:

```sql
SELECT COUNT(nome)
FROM cursos
WHERE carga >= 60;
```

Isso conta quantos registros possuem `nome` preenchido dentro do conjunto que atende:

```sql
carga >= 60
```

Como `nome` foi definido como:

```sql
nome VARCHAR(50) NOT NULL
```

nesse caso, `COUNT(nome)` e `COUNT(*)` produzirão o mesmo resultado.

---

# COUNT(*) x COUNT(coluna)

Existe uma diferença importante.

**`COUNT(*)`**

Conta as linhas.

```sql
COUNT(*)
```

**`COUNT(coluna)`**

Conta os valores **não nulos** daquela coluna.

- **Por exemplo:**

```sql
SELECT COUNT(nome)
FROM cursos;
```

contará somente registros em que `nome` não seja `NULL`.

---

## Uma diferença importante

Se uma tabela tivesse:

| id | nome       |
| -: | ---------- |
|  1 | Algoritmos |
|  2 | Excel      |
|  3 | NULL       |

Então:

```sql
COUNT(*)
```

retornaria:

```
3
```

Mas:

```sql
COUNT(nome)
```

retornaria:

```
2
```

porque o terceiro registro possui `nome = NULL`.

---

## Contando estudantes brasileiros

Também posso utilizar `COUNT()` em outra tabela:

```sql
SELECT COUNT(*)
FROM estudantes
WHERE nacionalidade = 'Brasileiro';
```

Essa consulta responde:

> "Quantos estudantes possuem nacionalidade igual a Brasileiro?"

---

# MAX() — Encontrando o maior valor

Outra função de agregação é:

```sql
MAX()
```

Ela retorna o **maior valor** encontrado.

- **Exemplo:**

```sql
SELECT MAX(carga)
FROM cursos;
```

Isso responde:

> "Qual é a maior carga horária entre os cursos?"

Se as cargas forem:

```
24
40
40
60
72
```

o resultado será:

```
72
```

---

# MAX() com filtro

Também posso restringir a pesquisa:

```sql
SELECT MAX(totalaulas)
FROM cursos
WHERE ano = 2026;
```

Agora estou perguntando:

> "Entre os cursos de 2026, qual possui a maior quantidade de aulas?"

O `WHERE` limita os registros para 2026.

Depois o `MAX()` procura o maior valor de `totalaulas`.

---

## Ver os cursos de 2026 ordenados pelas aulas

Também posso simplesmente visualizar os cursos:

```sql
SELECT *
FROM cursos
WHERE ano = 2026
ORDER BY totalaulas;
```

Nesse caso, não estou obtendo apenas o maior valor.

Estou vendo **todos os cursos de 2026**, organizados pela quantidade de aulas.

Por padrão:

```sql
ORDER BY totalaulas
```

é crescente.

Se quiser do maior para o menor:

```sql
SELECT *
FROM cursos
WHERE ano = 2026
ORDER BY totalaulas DESC;
```

---

# MIN() — Encontrando o menor valor

Se `MAX()` encontra o maior, `MIN()` encontra o menor.

```sql
SELECT MIN(totalaulas)
FROM cursos
WHERE ano = 2026;
```

Essa consulta responde:

> "Qual é a menor quantidade de aulas entre os cursos de 2026?"

---

# MAX() x MIN()

| Função  | Retorna     |
| ------- | ----------- |
| `MAX()` | Maior valor |
| `MIN()` | Menor valor |

- **Exemplo:**

```
24
40
40
60
72
```

```sql
MAX(carga)
```

→ `72`

```sql
MIN(carga)
```

→ `24`

---

# SUM() — Somando valores

A função:

```sql
SUM()
```

serve para **somar os valores de uma coluna**.

- **Exemplo:**

```sql
SELECT SUM(carga)
FROM cursos;
```

Isso soma todas as cargas horárias dos cursos.

Imagine:

```
40 + 40 + 24 + 24 + 72
```

O banco calcula automaticamente o resultado.

---

# SUM() com WHERE

Também posso fazer uma soma específica:

```sql
SELECT SUM(carga)
FROM cursos
WHERE ano = 2027;
```

Agora estou perguntando:

> "Qual é a soma das cargas horárias de todos os cursos de 2027?"

O processo é:

```
Todos os cursos
      ↓
Selecionar somente ano = 2027
      ↓
Pegar a coluna carga
      ↓
Somar os valores
      ↓
Resultado
```

---

# AVG() — Calculando a média

A função:

```sql
AVG()
```

calcula a **média aritmética** dos valores.

- **Exemplo:**

```sql
SELECT AVG(carga)
FROM cursos;
```

Se tivermos:

```
40
40
24
60
```

a média será:

```
(40 + 40 + 24 + 60) / 4
```

Resultado:

```
41
```

O MySQL realiza esse cálculo automaticamente.

---

# AVG() com filtro

Também posso calcular uma média somente de determinados registros.

```sql
SELECT AVG(totalaulas)
FROM cursos
WHERE ano = 2028;
```

Essa consulta responde:

> "Qual é a média da quantidade de aulas dos cursos de 2028?"

---

# As cinco principais funções de agregação

As principais funções foram:

```
COUNT()
MAX()
MIN()
SUM()
AVG()
```

Uma forma simples de memorizar:

| Função    | Pergunta          |
| --------- | ----------------- |
| `COUNT()` | **Quantos?**      |
| `MAX()`   | **Qual o maior?** |
| `MIN()`   | **Qual o menor?** |
| `SUM()`   | **Qual o total?** |
| `AVG()`   | **Qual a média?** |

---

# DISTINCT x funções de agregação

É importante não confundir os dois.

**DISTINCT**

Remove valores repetidos do resultado:

```sql
SELECT DISTINCT carga
FROM cursos;
```

Resultado:

```
24
40
60
72
```

---

**COUNT()**

Conta:

```sql
SELECT COUNT(*)
FROM cursos;
```

Resultado:

```
9
```

Ou seja:

* `DISTINCT` → **quais valores diferentes existem?**
* `COUNT` → **quantos registros existem?**

---

# WHERE + funções de agregação

Uma característica importante é que posso combinar filtros com praticamente todas essas funções.

**COUNT**

```sql
SELECT COUNT(*)
FROM cursos
WHERE carga > 40;
```

**MAX**

```sql
SELECT MAX(carga)
FROM cursos
WHERE ano = 2026;
```

**MIN**

```sql
SELECT MIN(carga)
FROM cursos
WHERE ano = 2026;
```

**SUM**

```sql
SELECT SUM(carga)
FROM cursos
WHERE ano = 2027;
```

**AVG**

```sql
SELECT AVG(carga)
FROM cursos
WHERE ano = 2028;
```

A lógica é sempre parecida:

```
Tabela
 ↓
WHERE
 ↓
Registros filtrados
 ↓
Função de agregação
 ↓
Resultado
```

---

# Uma diferença importante: resultado resumido x registros

Veja:

```sql
SELECT *
FROM cursos
WHERE ano = 2026
ORDER BY totalaulas;
```

Essa consulta retorna **várias linhas**.

Ela mostra os cursos encontrados.

Já:

```sql
SELECT MAX(totalaulas)
FROM cursos
WHERE ano = 2026;
```

retorna apenas **um valor**.

Ela não mostra qual curso possui esse valor, apenas informa qual é o maior número de aulas.

Isso é importante.

Se eu quiser descobrir **qual curso possui a maior quantidade de aulas**, `MAX()` sozinho não é suficiente. Ele me dá o número máximo, não necessariamente os dados completos do curso.

---

> Analogia

Imagine uma sala com vários alunos.

**`COUNT()`**

> "Quantos alunos existem?"

**`MAX()`**

> "Qual foi a maior nota?"

**`MIN()`**

> "Qual foi a menor nota?"

**`SUM()`**

> "Qual é a soma de todas as notas?"

**`AVG()`**

> "Qual é a média das notas?"

**`DISTINCT`**

> "Quais notas diferentes apareceram, sem repetir?"

Essa é exatamente a função dessas operações no banco.

---

# Principais consultas

Valores sem repetição

```sql
SELECT DISTINCT carga
FROM cursos
ORDER BY carga;
```

**Quantidade de cursos**

```sql
SELECT COUNT(*)
FROM cursos;
```

**Quantidade com filtro**

```sql
SELECT COUNT(*)
FROM cursos
WHERE carga > 40;
```

**Quantidade de estudantes brasileiros**

```sql
SELECT COUNT(*)
FROM estudantes
WHERE nacionalidade = 'Brasileiro';
```

**Maior carga**

```sql
SELECT MAX(carga)
FROM cursos;
```

**Maior quantidade de aulas em 2026**

```sql
SELECT MAX(totalaulas)
FROM cursos
WHERE ano = 2026;
```

**Menor quantidade de aulas em 2026**

```sql
SELECT MIN(totalaulas)
FROM cursos
WHERE ano = 2026;
```

**Soma das cargas**

```sql
SELECT SUM(carga)
FROM cursos;
```

**Soma das cargas de 2027**

```sql
SELECT SUM(carga)
FROM cursos
WHERE ano = 2027;
```

**Média das cargas**

```sql
SELECT AVG(carga)
FROM cursos;
```

**Média das aulas de 2028**

```sql
SELECT AVG(totalaulas)
FROM cursos
WHERE ano = 2028;
```

---

**Um detalhe importante sobre AVG()**

Dependendo dos valores, o resultado de `AVG()` pode possuir casas decimais.

- **Por exemplo:**

```
20
30
40
```

A média é:

```
30
```

Mas:

```
20
30
41
```

resulta em:

```
30,333...
```

O MySQL pode apresentar várias casas decimais dependendo do tipo dos dados e da forma como o resultado é exibido.

Se posteriormente eu quiser controlar a quantidade de casas decimais, posso utilizar funções como `ROUND()`.

---

# Resumo Geral 

Até aqui, as consultas começaram a ficar muito mais poderosas.

Antes:

```sql
SELECT * FROM cursos;
```

> "Mostre tudo."

Agora posso perguntar coisas muito mais específicas:

```sql
SELECT COUNT(*)
FROM cursos
WHERE ano = 2026;
```

> "Quantos cursos existem em 2026?"

Ou:

```sql
SELECT MAX(carga)
FROM cursos
WHERE ano = 2026;
```

> "Qual é a maior carga horária dos cursos de 2026?"

Ou:

```sql
SELECT AVG(carga)
FROM cursos
WHERE ano = 2028;
```

> "Qual é a média da carga horária dos cursos de 2028?"

É justamente aí que o banco de dados começa a deixar de ser apenas um lugar para **guardar informações** e passa a ser uma ferramenta para **analisar informações**.

---

**Resumo Relâmpago**

1. `DISTINCT` remove valores repetidos do resultado.
2. `COUNT()` conta registros ou valores não nulos de uma coluna.
3. `COUNT(*)` conta as linhas da consulta.
4. `MAX()` retorna o maior valor encontrado.
5. `MIN()` retorna o menor valor encontrado.
6. `SUM()` soma os valores de uma coluna.
7. `AVG()` calcula a média dos valores.
8. `WHERE` pode ser utilizado antes da agregação para filtrar os registros analisados.
9. Funções de agregação normalmente retornam um resultado resumido, e não todos os registros.
10. `DISTINCT`, `COUNT`, `MAX`, `MIN`, `SUM` e `AVG` permitem transformar dados armazenados em informações úteis para análise.

---

# GROUP BY e HAVING

Até agora eu já sabia filtrar registros com `WHERE` e fazer cálculos com funções como `COUNT()`, `AVG()`, `MAX()`, `MIN()` e `SUM()`.

Agora o `GROUP BY` permite responder perguntas como:

> "Quais registros possuem o mesmo valor e quantos existem em cada grupo?"

---

# GROUP BY — Agrupando registros

O comando básico é:

```sql
SELECT carga
FROM cursos
GROUP BY carga;
```

O `GROUP BY` agrupa os registros que possuem o mesmo valor na coluna indicada.

Se eu tiver:

| curso      | carga |
| ---------- | ----: |
| Algoritmos |    40 |
| Excel      |    40 |
| PHP        |    24 |
| Front-end  |    60 |
| JavaScript |    40 |
| MySQL      |    24 |

Ao executar:

```sql
SELECT carga
FROM cursos
GROUP BY carga;
```

o resultado será algo parecido com:

| carga |
| ----: |
|    24 |
|    40 |
|    60 |

Ou seja, os valores iguais foram colocados no mesmo grupo.

---

# GROUP BY x DISTINCT

Nesse exemplo, existe uma semelhança importante:

```sql
SELECT DISTINCT carga
FROM cursos;
```

e:

```sql
SELECT carga
FROM cursos
GROUP BY carga;
```

podem produzir os mesmos valores.

Mas a finalidade do `GROUP BY` é mais ampla.

O `GROUP BY` é especialmente útil quando eu quero **fazer cálculos sobre cada grupo**.

- **Por exemplo:**

```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga;
```

Agora consigo descobrir quantos cursos existem em cada carga horária.

---

# GROUP BY + COUNT()

```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga;
```

Essa consulta faz duas coisas:

**`carga`**

Define os grupos.

**`COUNT(*)`**

Conta quantos registros existem dentro de cada grupo.

- **Por exemplo:**

| carga | COUNT(*) |
| ----: | -------: |
|    24 |        2 |
|    40 |        4 |
|    60 |        2 |
|    72 |        1 |

Isso significa:

* Existem 2 cursos com 24 horas.
* Existem 4 cursos com 40 horas.
* Existem 2 cursos com 60 horas.
* Existe 1 curso com 72 horas.

---

**Deixando o resultado organizado com ORDER BY**

Posso ordenar o resultado:

```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga
ORDER BY carga;
```

O resultado será organizado pela carga horária, do menor para o maior.

Também posso usar:

```sql
ORDER BY carga DESC;
```

para mostrar do maior para o menor.

---

# GROUP BY com WHERE

Também posso filtrar os registros **antes de agrupá-los**.

- **Exemplo:**

```sql
SELECT carga, totalaulas
FROM cursos
WHERE totalaulas = 8
GROUP BY carga
ORDER BY carga;
```

Aqui o processo é:

```
Todos os cursos
      ↓
WHERE totalaulas = 8
      ↓
Somente cursos com 8 aulas
      ↓
GROUP BY carga
      ↓
Agrupa pela carga
      ↓
ORDER BY carga
      ↓
Organiza o resultado
```

---

# HAVING — Filtrando grupos

Agora entra uma diferença muito importante:

* `WHERE` → filtra **registros**
* `HAVING` → filtra **grupos**

- **Exemplo:**

```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga
HAVING COUNT(carga) >= 30
ORDER BY carga;
```

Aqui existe um problema lógico: se `COUNT(carga)` estiver contando a quantidade de cursos em cada carga, exigir `>= 30` significa procurar grupos com **30 ou mais cursos**, o que provavelmente não corresponde aos dados dessa tabela.

A sintaxe está correta, mas a condição provavelmente não produzirá resultados com a quantidade de cursos que tenho.

Um exemplo mais adequado seria:

```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga
HAVING COUNT(*) >= 2
ORDER BY carga;
```

Isso significa:

> "Agrupe os cursos pela carga e mostre somente as cargas que possuem pelo menos 2 cursos."

---

# WHERE x HAVING

Essa é uma das diferenças mais importantes desta aula.

**WHERE**

Filtra os registros **antes do agrupamento**.

```sql
SELECT ano, COUNT(*)
FROM cursos
WHERE carga >= 40
GROUP BY ano;
```

Podemos interpretar:

> "Pegue somente cursos com carga maior ou igual a 40 e depois agrupe esses cursos por ano."

---

**HAVING**

Filtra os grupos **depois do agrupamento**.

```sql
SELECT ano, COUNT(*)
FROM cursos
GROUP BY ano
HAVING ano > 2026;
```

Aqui:

```
GROUP BY
   ↓
Cria os grupos por ano
   ↓
HAVING
   ↓
Mantém somente os grupos cujo ano > 2026
```

---

# GROUP BY + HAVING + ORDER BY

- **Um exemplo completo:**

```sql
SELECT ano, COUNT(*)
FROM cursos
GROUP BY ano
HAVING ano > 2026
ORDER BY ano;
```

Cada parte possui uma função:

```
SELECT
↓
O que quero visualizar

FROM
↓
De onde vêm os dados

GROUP BY
↓
Como os dados serão agrupados

HAVING
↓
Quais grupos permanecem

ORDER BY
↓
Como o resultado será organizado
```

---

# WHERE + GROUP BY + HAVING

Posso usar os dois tipos de filtro na mesma consulta:

```sql
SELECT ano, COUNT(*)
FROM cursos
WHERE carga >= 40
GROUP BY ano
HAVING ano > 2026
ORDER BY ano;
```

Aqui acontece uma sequência muito importante:

```
1. FROM
   ↓
2. WHERE
   ↓
3. GROUP BY
   ↓
4. HAVING
   ↓
5. SELECT
   ↓
6. ORDER BY
```

De forma simplificada:

> Primeiro filtro os registros → depois agrupo → depois filtro os grupos → finalmente organizo o resultado.

---

# Usando AVG() junto com GROUP BY

Agora posso combinar `GROUP BY` com `AVG()`.

- **Por exemplo:**

```sql
SELECT AVG(carga)
FROM cursos;
```

Essa consulta calcula a média da carga horária de todos os cursos.

No meu exemplo, o resultado é aproximadamente:

```
42,38
```

Mas posso fazer análises mais específicas utilizando agrupamento.

---

## Subconsulta — Usando AVG() dentro de outra consulta

Uma consulta interessante é:

```sql
SELECT ano, carga, COUNT(*)
FROM cursos
WHERE ano > 2026
GROUP BY carga
HAVING carga > (SELECT AVG(carga) FROM cursos);
```

Aqui aparece um conceito novo:

# Subconsulta

Uma **subconsulta** é uma consulta dentro de outra consulta.

Neste trecho:

```sql
(SELECT AVG(carga) FROM cursos)
```

o MySQL executa primeiro essa consulta:

```sql
SELECT AVG(carga)
FROM cursos;
```

Ela produz aproximadamente:

```
42,38
```

Então a consulta principal passa a funcionar como se fosse:

```sql
HAVING carga > 42.38
```

Ou seja:

> "Mostre os grupos cuja carga seja maior que a média geral dos cursos."

---

**Por que usar uma subconsulta?**

Eu poderia escrever diretamente:

```sql
HAVING carga > 42.38
```

Mas existe um problema.

Se eu adicionar novos cursos ou alterar as cargas existentes, a média pode mudar.

- **Por exemplo, hoje:**

```
Média = 42,38
```

Amanhã, depois de adicionar vários cursos:

```
Média = 45,20
```

Se eu deixei:

```sql
HAVING carga > 42.38
```

o valor continuará sendo `42.38`.

Já com:

```sql
HAVING carga > (SELECT AVG(carga) FROM cursos)
```

o banco **calcula novamente a média sempre que a consulta for executada**.

Isso torna a consulta dinâmica.

---

**Entendendo a subconsulta por partes**

A consulta:

```sql
SELECT ano, carga, COUNT(*)
FROM cursos
WHERE ano > 2026
GROUP BY carga
HAVING carga > (SELECT AVG(carga) FROM cursos);
```

pode ser desmontada assim.

**FROM**

```sql
FROM cursos
```

Estou trabalhando com a tabela `cursos`.

---

**WHERE**

```sql
WHERE ano > 2026
```

Seleciono somente cursos posteriores a 2026.

---

**GROUP BY**

```sql
GROUP BY carga
```

Agrupo os registros pela carga horária.

---

**Subconsulta**

```sql
(SELECT AVG(carga) FROM cursos)
```

Calculo a média geral da carga horária.

---

**HAVING**

```sql
HAVING carga > (SELECT AVG(carga) FROM cursos)
```

Mantenho somente os grupos cuja carga seja maior que a média.

---

**COUNT(*)**

```sql
COUNT(*)
```

Conto quantos registros existem em cada grupo.

---

**Um detalhe importante nessa última consulta**

Existe uma questão conceitual na combinação:

```sql
WHERE ano > 2026
GROUP BY carga
HAVING carga > (SELECT AVG(carga) FROM cursos)
```

A média da subconsulta é calculada sobre **todos os cursos**, porque ela não possui:

```sql
WHERE ano > 2026
```

Portanto, estou comparando:

> **cargas dos cursos de 2027+**
> contra
> **média de todos os cursos**

Isso pode ser exatamente o que eu quero.

Se eu quisesse comparar os cursos de 2027+ apenas contra a **média dos cursos de 2027+**, precisaria colocar o mesmo filtro dentro da subconsulta:

```sql
SELECT ano, carga, COUNT(*)
FROM cursos
WHERE ano > 2026
GROUP BY carga
HAVING carga > (
    SELECT AVG(carga)
    FROM cursos
    WHERE ano > 2026
);
```

Essa diferença é importante porque muda completamente o significado da análise.

---

# O papel de cada comando

Agora tenho uma visão mais completa:

| Comando    | Função                       |
| ---------- | ---------------------------- |
| `WHERE`    | Filtra registros             |
| `GROUP BY` | Agrupa registros semelhantes |
| `HAVING`   | Filtra os grupos             |
| `ORDER BY` | Ordena o resultado           |
| `COUNT()`  | Conta                        |
| `SUM()`    | Soma                         |
| `AVG()`    | Calcula média                |
| `MAX()`    | Encontra o maior             |
| `MIN()`    | Encontra o menor             |
| `DISTINCT` | Remove repetições            |

---

## WHERE e HAVING — diferença essencial

Essa diferença vale muito a pena memorizar:

```
WHERE
 ↓
Filtra registros
 ↓
GROUP BY
 ↓
Cria grupos
 ↓
HAVING
 ↓
Filtra grupos
```

- **Exemplo:**

```sql
SELECT ano, COUNT(*)
FROM cursos
WHERE carga >= 40
GROUP BY ano
HAVING COUNT(*) >= 2
ORDER BY ano;
```

Tradução:

> "Pegue somente cursos com pelo menos 40 horas, agrupe-os por ano, mantenha somente os anos que possuem pelo menos 2 cursos e organize os anos em ordem crescente."

---

# GROUP BY não é apenas para COUNT()

Posso utilizar várias funções de agregação:

**Contar**

```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga;
```

**Média**

```sql
SELECT ano, AVG(carga)
FROM cursos
GROUP BY ano;
```

**Soma**

```sql
SELECT ano, SUM(carga)
FROM cursos
GROUP BY ano;
```

**Maior valor**

```sql
SELECT ano, MAX(carga)
FROM cursos
GROUP BY ano;
```

**Menor valor**

```sql
SELECT ano, MIN(carga)
FROM cursos
GROUP BY ano;
```

O `GROUP BY` determina **quais grupos serão analisados**, enquanto a função de agregação determina **o que será calculado dentro de cada grupo**.

---

**Analogia para memorizar**

Imagine uma escola com várias turmas.

Eu posso dizer:

> "Separe os alunos por turma."

Isso é:

```sql
GROUP BY turma
```

Depois:

> "Conte quantos alunos existem em cada turma."

Isso é:

```sql
COUNT(*)
```

Depois:

> "Mostre somente as turmas que possuem mais de 30 alunos."

Isso é:

```sql
HAVING COUNT(*) > 30
```

A lógica fica:

```
Alunos
  ↓
Separar por turma
  ↓
GROUP BY
  ↓
Contar alunos de cada turma
  ↓
COUNT()
  ↓
Eliminar turmas com poucos alunos
  ↓
HAVING
```

---

**Resumo Relâmpago**

1. `GROUP BY` serve para **agrupar registros que possuem valores iguais**.
2. Ele fica especialmente útil quando combinado com funções como `COUNT()`, `SUM()` e `AVG()`.
3. `COUNT(*)` pode mostrar quantos registros existem em cada grupo.
4. `WHERE` filtra os registros **antes** do agrupamento.
5. `HAVING` filtra os grupos **depois** do `GROUP BY`.
6. `ORDER BY` organiza o resultado final.
7. `GROUP BY carga` cria grupos de cursos com a mesma carga horária.
8. `HAVING COUNT(*) >= 2` pode manter somente grupos que possuem pelo menos dois registros.
9. Uma subconsulta é uma consulta colocada dentro de outra consulta.
10. `HAVING carga > (SELECT AVG(carga) FROM cursos)` compara cada grupo com uma média calculada dinamicamente pelo banco.

---

# Modelo Relacional e Relacionamentos em Banco de Dados

Nesta parte comecei a entender como **as tabelas de um banco de dados se relacionam entre si**.

Até agora, eu estava trabalhando principalmente com a criação das tabelas e manipulação dos dados. Agora o foco passa a ser entender **a estrutura do banco como um todo**, incluindo entidades, relacionamentos, cardinalidade, chaves estrangeiras e transações.

---

# Modelo Relacional

O **modelo relacional** é uma forma de organizar os dados em um banco utilizando **tabelas relacionadas entre si**.

Uma tabela normalmente representa uma **entidade** ou um conjunto de entidades do sistema.

Por exemplo, no banco que criei:

```
ESTUDANTES
CURSOS
```

Eu tenho duas entidades principais:

* `estudantes` → informações dos estudantes;
* `cursos` → informações dos cursos.

Cada tabela possui **colunas**, que representam os atributos, e **linhas**, que representam os registros.

- **Exemplo**

```
ESTUDANTES

id | nome | nascimento | profissão
---|------|-------------|-----------
1  | Bruss | 2007-05-29 | ...
2  | João  | 2007-07-10 | ...
```

Aqui:

* `estudantes` → entidade/tabela;
* `id`, `nome`, `nascimento`, `profissão` → atributos;
* cada linha → uma ocorrência/registro;
* cada registro também pode ser chamado de **tupla** no modelo relacional.

> **Importante:** tecnicamente, uma tabela representa uma relação no modelo relacional; "entidade" é um conceito do modelo conceitual/DER. Na prática das aulas, é comum falar que uma tabela representa uma entidade.

---

# As linguagens do SQL

O SQL pode ser dividido em categorias de acordo com o tipo de operação realizada.

**DDL — Data Definition Language**

**Linguagem de Definição de Dados.**

É utilizada para criar e modificar a **estrutura** do banco de dados.

- **Exemplos:**

```sql
CREATE DATABASE cadastro;
```

Cria um banco.

```sql
CREATE TABLE estudantes (...);
```

Cria uma tabela.

```sql
ALTER TABLE estudantes ...;
```

Modifica a estrutura da tabela.

```sql
DROP TABLE estudantes;
```

Exclui uma tabela.

**Resumindo:**

> **DDL = estrutura do banco.**

---

**DML — Data Manipulation Language**

**Linguagem de Manipulação de Dados.**

É utilizada para trabalhar com os **dados que estão dentro das tabelas**.

- **Exemplos:**

```sql
INSERT INTO estudantes (...);
```

Insere registros.

```sql
UPDATE estudantes
SET nome = 'Bruss'
WHERE id = 1;
```

Atualiza registros.

```sql
DELETE FROM estudantes
WHERE id = 1;
```

Exclui registros.

**Resumindo:**

> **DML = manipulação dos dados.**

---

**DQL — Data Query Language**

**Linguagem de Consulta de Dados.**

É utilizada para **consultar informações** no banco.

O principal comando é:

```sql
SELECT
```

- **Exemplo:**

```sql
SELECT * FROM estudantes;
```

Isso significa:

> "Mostre todos os registros da tabela `estudantes`."

Também posso utilizar:

```sql
SELECT nome, profissão
FROM estudantes
WHERE sexo = 'f';
```

Aqui estou fazendo uma consulta mais específica.

**Resumindo:**

> **DQL = consultar dados.**

---

**DCL — Data Control Language**

**Linguagem de Controle de Dados.**

É relacionada ao **controle de acesso e permissões** do banco.

Alguns comandos:

```sql
GRANT
REVOKE
```

- `GRANT`

Concede permissões.

- `REVOKE`

Remove permissões.

Por exemplo, um administrador pode permitir que determinado usuário consulte uma tabela, mas não possa alterá-la.

**Resumindo:**

> **DCL = permissões e controle de acesso.**

---

**DTL — Data Transaction Language**

Também é chamada em muitos materiais de **TCL — Transaction Control Language**.

É utilizada para controlar **transações**.

Uma transação é um conjunto de operações que deve ser tratado como uma unidade.

Os comandos mais conhecidos são:

```sql
COMMIT
ROLLBACK
```

**COMMIT**

Confirma definitivamente as alterações.

**ROLLBACK**

Desfaz alterações que ainda não foram confirmadas.

- **Exemplo conceitual:**

```
Começo da transação
       ↓
Alterações
       ↓
Tudo certo?
   ↙       ↘
 SIM       NÃO
 ↓          ↓
COMMIT    ROLLBACK
 ↓          ↓
Confirma   Desfaz
```

---

# Resumo das categorias

| Categoria   | Significado                                   | Principal finalidade |
| ----------- | --------------------------------------------- | -------------------- |
| **DDL**     | Data Definition Language                      | Estrutura            |
| **DML**     | Data Manipulation Language                    | Manipulação          |
| **DQL**     | Data Query Language                           | Consulta             |
| **DCL**     | Data Control Language                         | Permissões           |
| **DTL/TCL** | Data Transaction/Transaction Control Language | Transações           |

Uma forma fácil de memorizar:

```
DDL  → estrutura
DML  → dados
DQL  → consulta
DCL  → controle
DTL  → transação
```

---

# DER — Diagrama Entidade-Relacionamento

**DER** significa:

> **Diagrama Entidade-Relacionamento**

Ele é uma representação visual do banco de dados.

Em vez de enxergar apenas o código SQL, eu consigo visualizar:

* entidades;
* atributos;
* relacionamentos;
* chaves;
* cardinalidades.

É como se fosse uma **planta do banco de dados**.

Antes de construir uma casa, eu faço a planta.

Da mesma forma, antes ou durante a construção de um banco, posso utilizar o DER para visualizar como as informações estarão organizadas.

---

## Visualizando o DER no MySQL Workbench

No MySQL Workbench posso gerar um diagrama a partir de um banco já existente.

O caminho é:

```
Database
   ↓
Reverse Engineer
   ↓
Next
   ↓
Escolher a conexão
   ↓
Next
   ↓
Selecionar o banco
   ↓
Next
   ↓
Next
   ↓
Finish
```

O Workbench analisa a estrutura existente do banco e gera uma representação visual.

Esse processo é chamado de **engenharia reversa (Reverse Engineering)** porque estou fazendo o caminho:

```
Banco existente
      ↓
Estrutura
      ↓
Diagrama
```

Em vez de:

```
Diagrama
      ↓
Estrutura
      ↓
Banco
```

---

### O problema do nosso banco

Eu tenho:

```
ESTUDANTES
```

e:

```
CURSOS
```

Mas existe um problema.

Eu sei quem são os estudantes:

```
Bruss
João
Douglas
...
```

E sei quais são os cursos:

```
Algoritmos
Excel
PHP
...
```

Mas o banco ainda não sabe:

> **Qual estudante está fazendo qual curso?**

- **Por exemplo:**

```
Bruss → Algoritmos
João → Excel
Douglas → PHP
```

Essa informação representa um **relacionamento** entre as tabelas.

---

# Relacionamento

Um relacionamento indica como duas entidades estão associadas.

- **Por exemplo:**

```
ESTUDANTE ───── CURSO
```

Podemos interpretar:

> Um estudante participa de um curso.

Mas precisamos descobrir **quantos cursos um estudante pode fazer** e **quantos estudantes podem fazer um curso**.

É aí que entra a **cardinalidade**.

---

# Cardinalidade

A **cardinalidade** indica quantas ocorrências de uma entidade podem estar relacionadas com ocorrências de outra entidade.

- **Por exemplo:**

```
1
```

significa **um**.

```
N
```

significa **muitos**.

Também podemos encontrar:

```
0
```

representando nenhuma ocorrência.

Por isso, posso encontrar relacionamentos como:

```
1 : 1
1 : N
N : N
```

---

## Relacionamento 1 : 1

Significa:

> **Um para um.**

Uma ocorrência de uma entidade está relacionada com apenas uma ocorrência da outra.

- **Exemplo:**

```
PESSOA ───── DOCUMENTO
   1            1
```

Uma pessoa pode possuir um determinado registro de documento, e esse registro pertence a uma pessoa.

Nesse tipo de relacionamento, dependendo da regra de negócio, pode fazer sentido manter as informações em uma única tabela.

Mas **não é obrigatório juntar as tabelas**. A decisão depende do modelo e das regras do sistema.

---

## Relacionamento 1 : N

Significa:

> **Um para muitos.**

Uma ocorrência de uma tabela pode estar relacionada a várias ocorrências de outra tabela.

- **Exemplo:**

```text
CLIENTE ───── PEDIDO
   1            N
```

Um cliente pode fazer vários pedidos.

Mas cada pedido pertence a um cliente.

Visualmente:

```
Cliente 1
   ├── Pedido 1
   ├── Pedido 2
   ├── Pedido 3
   └── Pedido 4
```

Esse é um dos relacionamentos mais comuns em bancos de dados.

---

# Chave estrangeira no relacionamento 1 : N

Aqui entra a **Foreign Key (FK)**, ou **chave estrangeira**.

Imagine:

```
CLIENTE
id_cliente
nome
```

e:

```
PEDIDO
id_pedido
data
```

A chave primária do lado `1`:

```
CLIENTE.id_cliente
```

é levada para o lado `N`:

```
PEDIDO.id_cliente
```

Então:

```
CLIENTE
---------
id_cliente ← PK
nome
```

```
PEDIDO
---------
id_pedido ← PK
data
id_cliente ← FK
```

Agora cada pedido consegue indicar **qual cliente fez aquele pedido**.

---

# Chave primária e chave estrangeira

**Primary Key — PK**

A **chave primária** identifica unicamente um registro dentro da própria tabela.

- **Exemplo:**

```sql
id INT NOT NULL AUTO_INCREMENT PRIMARY KEY
```

Cada estudante possui um `id` diferente.

---

**Foreign Key — FK**

A **chave estrangeira** é um campo utilizado para criar uma relação com outra tabela.

- **Exemplo:**

```
estudantes
id
nome
```

```
matriculas
id
id_estudante
```

Nesse caso:

```
matriculas.id_estudante
```

pode referenciar:

```
estudantes.id
```

> **Regra importante**

A coluna da FK deve ser compatível com a coluna referenciada, principalmente em tipo e atributos relevantes.

- **Por exemplo:**

```
estudantes.id
INT
```

e:

```
matriculas.id_estudante
INT
```

Além disso, a FK normalmente referencia uma **PK** ou outra chave que tenha uma restrição de unicidade adequada.

---

## Relacionamento N : N

Agora chegamos ao caso mais interessante.

**N : N = muitos para muitos.**

- **No meu exemplo:**

```
ESTUDANTES
      N
      │
      │
      N
    CURSOS
```

Isso significa:

> Um estudante pode fazer vários cursos.

E:

> Um curso pode ter vários estudantes.

- **Por exemplo:**

```
Bruss
 ├── Algoritmos
 ├── Excel
 └── PHP
```

Enquanto:

```
Algoritmos
 ├── Bruss
 ├── João
 └── Douglas
```

Portanto:

```
Estudante → vários cursos
Curso → vários estudantes
```

---

## O problema do N : N

No modelo relacional, não é recomendado representar diretamente esse relacionamento N:N apenas colocando uma FK de um lado no outro.

A solução é criar uma **terceira tabela**.

Essa tabela representa o relacionamento.

- **Por exemplo:**

```
ESTUDANTES
     │
     │ 1
     │
     N
MATRICULAS
     N
     │
     │ 1
     │
   CURSOS
```

Agora o N:N foi transformado em dois relacionamentos 1:N.

---

## Tabela associativa

A tabela criada para representar o relacionamento pode ser chamada de:

```
matriculas
```

Ela pode possuir:

```
id
id_estudante
id_curso
```

- **Por exemplo:**

| id | id_estudante | id_curso |
| -: | -----------: | -------: |
|  1 |            1 |        1 |
|  2 |            1 |        2 |
|  3 |            2 |        1 |
|  4 |            3 |        3 |

Podemos interpretar:

```
Estudante 1 → Curso 1
Estudante 1 → Curso 2
Estudante 2 → Curso 1
Estudante 3 → Curso 3
```

Isso resolve o relacionamento N:N.

---

**Por que o N:N vira duas relações 1:N?**

Antes:

```
ESTUDANTES N : N CURSOS
```

Depois:

```
ESTUDANTES 1 : N MATRICULAS N : 1 CURSOS
```

Ou, olhando individualmente:

```
ESTUDANTES 1 : N MATRICULAS
```

e:

```
CURSOS 1 : N MATRICULAS
```

Portanto, o relacionamento N:N é **resolvido por uma entidade associativa**.

Essa é uma das ideias mais importantes desta parte.

---

# A tabela de relacionamento também pode possuir atributos

A tabela associativa não serve apenas para guardar as duas chaves.

Ela pode possuir informações próprias do relacionamento.

- **Por exemplo:**

```
MATRICULAS
----------------
id
id_estudante
id_curso
data_matricula
status
nota
```

Isso é importante porque:

> `data_matricula`, `status` e `nota` não são necessariamente atributos do estudante ou do curso. Eles são atributos da **relação entre estudante e curso**.

- **Por exemplo:**

```
Bruss → Algoritmos
```

pode ter:

```
data_matricula = 2026-08-26
nota = 8.5
status = 'Ativo'
```

---

# Resumindo as regras de relacionamento

**1 : 1**

```
Tabela A 1 ───── 1 Tabela B
```

Existe uma relação de um para um.

A chave estrangeira pode ser colocada em um dos lados, conforme as regras do sistema.

---

**1 : N**

```
Tabela A 1 ───── N Tabela B
```

A PK do lado `1` é colocada como FK no lado `N`.

```
A
PK
 ↓
B
FK
```

---

**N : N**

```
Tabela A N ───── N Tabela B
```

Crio uma terceira tabela:

```
Tabela A 1 ───── N Tabela Associativa N ───── 1 Tabela B
```

As duas chaves estrangeiras ficam na tabela associativa.

---

# Tuplas

No modelo relacional, uma **tupla** corresponde a uma linha/registro da relação.

- **Por exemplo:**

```text
id | nome | profissão
---|------|-----------
1  | Bruss | Desenvolvedor
```

Essa linha representa uma tupla.

Uma tabela pode possuir:

```
0 tuplas
1 tupla
10 tuplas
1000 tuplas
...
```

As tuplas podem estar relacionadas a outras tuplas através das chaves.

---

# InnoDB

O **InnoDB** é um mecanismo de armazenamento (*storage engine*) do MySQL.

Ele é importante porque oferece recursos como:

* transações;
* `COMMIT`;
* `ROLLBACK`;
* controle de concorrência;
* recuperação após falhas;
* **chaves estrangeiras**.

Por isso, quando estou trabalhando com relacionamentos e integridade referencial, o InnoDB é especialmente importante.

- **Exemplo:**

```sql
CREATE TABLE cursos (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    PRIMARY KEY (id)
) ENGINE = InnoDB;
```

---

# Integridade referencial

Quando utilizo uma chave estrangeira, o banco pode garantir que os relacionamentos sejam válidos.

- **Por exemplo:**

```
estudantes
id = 1
```

e:

```
matriculas
id_estudante = 1
```

Isso é válido porque o estudante `1` existe.

Mas se eu tentar:

```
id_estudante = 999
```

e o estudante `999` não existir, o banco pode impedir essa operação, dependendo das restrições configuradas.

Isso é chamado de **integridade referencial**.

A ideia é evitar registros "órfãos".

---

# ACID

**ACID** reúne quatro propriedades fundamentais das transações em bancos de dados:

```
A → Atomicity
C → Consistency
I → Isolation
D → Durability
```

Em português:

```
A → Atomicidade
C → Consistência
I → Isolamento
D → Durabilidade
```

---

## A — Atomicidade

**Atomicidade** significa:

> A transação acontece por completo ou não acontece.

Imagine uma transferência bancária:

```
Conta A → -R$100
Conta B → +R$100
```

Não pode acontecer apenas a primeira operação.

Se o dinheiro for retirado da conta A, mas não chegar à conta B, teremos um problema.

Então as duas operações devem ser tratadas como uma única transação.

```
Tudo certo
   ↓
COMMIT
   ↓
Confirma tudo
```

Se houver erro:

```
Erro
 ↓
ROLLBACK
 ↓
Desfaz a transação
```

---

## C — Consistência

A transação deve levar o banco de um **estado válido para outro estado válido**.

As regras e restrições do banco devem continuar sendo respeitadas.

- **Por exemplo:**

Se uma coluna possui:

```sql
PRIMARY KEY
```

não posso terminar uma transação criando duas linhas com a mesma chave primária.

A consistência protege as **regras de integridade do banco**.

---

## I — Isolamento

**Isolamento** significa que transações executadas simultaneamente não devem interferir indevidamente umas nas outras.

Imagine duas pessoas acessando e alterando os mesmos dados ao mesmo tempo.

O banco precisa controlar essas operações para evitar resultados inconsistentes.

O MySQL/InnoDB utiliza mecanismos de controle de concorrência e níveis de isolamento para lidar com esse problema.

---

## D — Durabilidade

Depois que uma transação foi confirmada com:

```sql
COMMIT;
```

as alterações devem permanecer gravadas mesmo se ocorrer uma falha posteriormente.

- **Por exemplo:**

```
INSERT
   ↓
COMMIT
   ↓
Dados confirmados
   ↓
Servidor reinicia
   ↓
Dados continuam existindo
```

Essa é a ideia da durabilidade.

---

> Analogia do ACID

Posso imaginar uma compra em uma loja:

**Atomicidade**

A compra inteira acontece ou é cancelada.

**Consistência**

O estoque, pagamento e pedido devem continuar obedecendo às regras.

**Isolamento**

Duas compras simultâneas não devem causar conflito incorreto no estoque.

**Durabilidade**

Depois de confirmar a compra, ela continua registrada mesmo se o sistema reiniciar.

---

# Visão geral

Agora consigo enxergar o banco de dados em vários níveis:

```
BANCO DE DADOS
      │
      ├── Tabelas
      │      │
      │      ├── Colunas → atributos
      │      │
      │      └── Linhas → tuplas/registros
      │
      ├── Chaves
      │      ├── PK → identifica
      │      └── FK → relaciona
      │
      └── Relacionamentos
             │
             ├── 1 : 1
             ├── 1 : N
             └── N : N
                    ↓
              tabela associativa
```

E o DER serve para representar visualmente essa estrutura.

---

**Resumo Relâmpago**

1. **Modelo relacional** organiza dados em tabelas relacionadas.
2. **DDL** define e modifica a estrutura do banco.
3. **DML** insere, altera e exclui dados.
4. **DQL** consulta dados, principalmente com `SELECT`.
5. **DCL** controla permissões de acesso.
6. **DTL/TCL** controla transações, usando comandos como `COMMIT` e `ROLLBACK`.
7. **DER** representa visualmente entidades, atributos e relacionamentos.
8. **Cardinalidade** indica quantas ocorrências podem participar de um relacionamento.
9. `1:N` usa a PK do lado 1 como FK no lado N; `N:N` precisa de uma tabela associativa.
10. **ACID** significa Atomicidade, Consistência, Isolamento e Durabilidade — propriedades fundamentais das transações.

---

# Relacionamento Muitos-para-Muitos (N:N)

Nesta etapa, vou trabalhar com o relacionamento entre as tabelas **`estudantes`**, **`cursos`** e a tabela intermediária **`prefere`**.

O objetivo é entender como relacionar vários estudantes a vários cursos usando **chaves estrangeiras**, **JOINs** e uma **tabela associativa**.

---

**Relembrando o relacionamento N:N**

Temos duas entidades principais:

* **Estudantes**
* **Cursos**

Um estudante pode estar relacionado a vários cursos.

- **Por exemplo:**

> Bruss pode fazer Algoritmos, Banco de Dados e JavaScript.

Ao mesmo tempo, um curso pode ter vários estudantes:

> O curso de Algoritmos pode ter Bruss, Ana, Carlos, João etc.

Portanto:

```
ESTUDANTE N ───── N CURSO
```

Isso é um relacionamento:

> **Muitos-para-Muitos (N:N)**

O problema é que não podemos simplesmente colocar uma chave estrangeira em apenas uma das duas tabelas para representar corretamente todos esses relacionamentos.

Por isso, criamos uma **terceira tabela**.

---

## Tabela intermediária `prefere`

A tabela `prefere` funciona como uma espécie de **ponte** entre estudantes e cursos.

Ela terá:

* o ID do estudante;
* o ID do curso;
* a data do relacionamento;
* seu próprio identificador.

```sql
create table prefere(
    idpref int auto_increment primary key,
    datas date,
    idest int,
    idcurso int,
    foreign key (idest) references estudantes(id),
    foreign key (idcurso) references cursos(idcurso)
) default charset = utf8;
```

**Destrinchando**

**`create table prefere`**

Cria uma nova tabela chamada `prefere`.

Essa tabela não representa exatamente uma pessoa ou um curso.

Ela representa **o relacionamento entre eles**.

---

**`idpref int auto_increment primary key`**

```sql
idpref int auto_increment primary key
```

Cria o identificador da própria tabela.

* `idpref` → nome da coluna.
* `int` → número inteiro.
* `auto_increment` → o MySQL gera automaticamente o próximo número.
* `primary key` → identifica exclusivamente cada registro.

- **Por exemplo:**

| idpref | idest | idcurso |
| -----: | ----: | ------: |
|      1 |     1 |       2 |
|      2 |     2 |       5 |
|      3 |     3 |      10 |

---

**`datas date`**

```sql
datas date
```

Armazena a data em que o relacionamento foi registrado.

- **Exemplo:**

```
2026-08-31
```

O tipo `DATE` representa uma data no formato:

```
AAAA-MM-DD
```

---

**`idest int`**

```sql
idest int
```

Armazena o ID do estudante.

Esse valor será relacionado à coluna:

```
estudantes.id
```

---

**`idcurso int`**

```sql
idcurso int
```

Armazena o ID do curso.

Esse valor será relacionado à coluna:

```
cursos.idcurso
```

---

##  Chaves estrangeiras

Agora aparecem duas partes muito importantes:

```sql
foreign key (idest) references estudantes(id),
foreign key (idcurso) references cursos(idcurso)
```

**Primeira chave estrangeira**

```sql
foreign key (idest) references estudantes(id)
```

Significa:

> O valor colocado em `prefere.idest` precisa corresponder a um ID existente em `estudantes.id`.

- **Por exemplo:**

```
idest = 1
```

significa que estamos falando do estudante cujo:

```
estudantes.id = 1
```

---

**Segunda chave estrangeira**

```sql
foreign key (idcurso) references cursos(idcurso)
```

Significa:

> O valor colocado em `prefere.idcurso` precisa corresponder a um curso existente em `cursos.idcurso`.

Assim conseguimos ligar:

```
estudante → prefere → curso
```

---

# Visualizando a estrutura

Podemos imaginar:

```
┌──────────────┐
│  estudantes  │
├──────────────┤
│ id           │
│ nome         │
│ ...          │
└──────┬───────┘
       │
       │ 1
       │
       │ N
┌──────▼───────┐
│    prefere   │
├──────────────┤
│ idpref       │
│ datas        │
│ idest        │
│ idcurso      │
└──────┬───────┘
       │
       │ N
       │
       │ 1
┌──────▼───────┐
│    cursos    │
├──────────────┤
│ idcurso      │
│ nome         │
│ ...          │
└──────────────┘
```

O relacionamento original:

```
N : N
```

foi transformado em:

```t
1 : N       N : 1
```

Isso é exatamente o que fazemos com um relacionamento muitos-para-muitos em um banco relacional.

---

# Inserindo relacionamentos

Agora podemos preencher a tabela `prefere`:

```sql
insert into prefere
(idpref, datas, idest, idcurso)
values
(default, '2026-08-31', 1, 2),
(default, '2026-08-28', 2, 5),
(default, '2026-08-25', 3, 10),
(default, '2026-08-24', 4, 25);
```

Aqui estamos criando **quatro relacionamentos**.

Podemos interpretar:

| idpref | data       | estudante | curso |
| -----: | ---------- | --------: | ----: |
|      1 | 2026-08-31 |         1 |     2 |
|      2 | 2026-08-28 |         2 |     5 |
|      3 | 2026-08-25 |         3 |    10 |
|      4 | 2026-08-24 |         4 |    25 |

O importante é perceber que `prefere` não guarda o nome do estudante nem o nome do curso.

Ela guarda os **IDs**.

Isso evita ficar repetindo informações.

---

# Consultando estudantes + `prefere`

Podemos juntar `estudantes` com `prefere`:

```sql
select * from estudantes
join prefere
on estudantes.id = prefere.idest;
```

**O que está acontecendo?**

**`select *`**

```sql
select *
```

Pede todas as colunas selecionadas pelas tabelas envolvidas.

**`from estudantes`**

```sql
from estudantes
```

Define `estudantes` como a tabela principal da consulta.

**`join prefere`**

```sql
join prefere
```

Diz:

> Quero juntar a tabela `estudantes` com a tabela `prefere`.

**`on`**

```sql
on estudantes.id = prefere.idest;
```

Define **como as tabelas serão relacionadas**.

Estamos dizendo:

```
estudantes.id
       =
prefere.idest
```

---

# Consultando cursos + `prefere`

Podemos fazer a mesma coisa com cursos:

```sql
select * from cursos
join prefere
on cursos.idcurso = prefere.idcurso;
```

Agora o relacionamento é:

```
cursos.idcurso
       =
prefere.idcurso
```

Assim descobrimos quais cursos estão relacionados aos registros da tabela `prefere`.

---

# Selecionando somente as informações necessárias

Não precisamos sempre utilizar:

```sql
select *
```

Podemos escolher exatamente o que queremos visualizar.

```sql
select e.nome, e.id, p.idest, p.datas
from estudantes as e
join prefere as p
on e.id = p.idest;
```

Aqui usamos **apelidos para as tabelas**.

---

# Apelidos com `AS`

```sql
from estudantes as e
```

Significa:

> Durante essa consulta, posso chamar `estudantes` simplesmente de `e`.

E:

```sql
join prefere as p
```

significa:

> Durante essa consulta, posso chamar `prefere` de `p`.

Assim:

```sql
e.nome
```

é:

```
estudantes.nome
```

E:

```sql
p.datas
```

é:

```
prefere.datas
```

Isso deixa consultas grandes muito mais fáceis de escrever e ler.

---

# Juntando as três tabelas

Agora chegamos à parte mais importante.

Queremos descobrir:

> **Qual estudante está relacionado a qual curso?**

Temos três tabelas:

```
estudantes
     ↓
   prefere
     ↓
   cursos
```

Então fazemos:

```sql
select * from estudantes
join prefere
on estudantes.id = prefere.idest
join cursos
on cursos.idcurso = prefere.idcurso
order by estudantes.nome;
```

**Destrinchando**

Primeiro:

```sql
from estudantes
```

Começamos pela tabela dos estudantes.

Depois:

```sql
join prefere
on estudantes.id = prefere.idest
```

Encontramos os relacionamentos daquele estudante.

Depois:

```sql
join cursos
on cursos.idcurso = prefere.idcurso
```

Encontramos o curso correspondente.

Por fim:

```sql
order by estudantes.nome;
```

Organizamos o resultado pelo nome do estudante.

---

## Consulta mais limpa

Em vez de mostrar todas as colunas:

```sql
select *
```

podemos mostrar somente aquilo que interessa:

```sql
select estudantes.nome, cursos.nome
from estudantes
join prefere
on estudantes.id = prefere.idest
join cursos
on cursos.idcurso = prefere.idcurso
order by estudantes.nome;
```

O resultado será conceitualmente parecido com:

| Estudante                   | Curso                                |
| --------------------------- | ------------------------------------ |
| Ana Beatriz Almeida Souza   | Excel Essencial                      |
| Carlos Eduardo Pereira Lima | Formação Excel do Básico ao Avançado |
| ...                         | ...                                  |

Agora o banco não está mostrando apenas IDs.

Ele está **cruzando as informações das três tabelas** para produzir uma informação útil.

---

# A ideia mais importante do `JOIN`

É importante entender o `JOIN` como uma operação de **ligação entre informações**.

Imagine três fichas:

```text
Ficha do estudante
        ↓
"ID 5"
        ↓
Ficha de relacionamento
        ↓
"ID do curso 10"
        ↓
Ficha do curso
        ↓
"PHP Básico"
```

O banco percorre essas relações e consegue responder:

> O estudante de ID 5 está relacionado ao curso de ID 10, cujo nome é PHP Básico.

Ou seja, o banco **não precisa repetir o nome do curso dentro da tabela de estudantes**.

Ele guarda apenas a referência.

---

**DER desse relacionamento**

Depois de criar as três tabelas, podemos visualizar o relacionamento no **DER — Diagrama Entidade-Relacionamento** do MySQL Workbench.

A estrutura será aproximadamente:

```
ESTUDANTES
    │
    │ 1
    │
    │ N
PREFERE
    │
    │ N
    │
    │ 1
CURSOS
```

O relacionamento original:

```
ESTUDANTES N : N CURSOS
```

foi dividido:

```
ESTUDANTES 1 : N PREFERE
```

e:

```
PREFERE N : 1 CURSOS
```

Essa transformação permite representar corretamente um relacionamento N:N dentro do modelo relacional.

---

## Resumo das chaves

Neste exemplo temos:

**Tabela `estudantes`**

```sql
id
```

é a **chave primária**.

---

**Tabela `cursos`**

```sql
idcurso
```

é a **chave primária**.

---

**Tabela `prefere`**

```sql
idpref
```

é a **chave primária**.

E:

```sql
idest
```

é uma **chave estrangeira** para:

```sql
estudantes(id)
```

Enquanto:

```sql
idcurso
```

é uma **chave estrangeira** para:

```sql
cursos(idcurso)
```

Portanto:

```
prefere.idest
      ↓
estudantes.id
```

e:

```
prefere.idcurso
      ↓
cursos.idcurso
```

---

**Por que não colocar tudo em `estudantes`**

Imagine que fizéssemos:

```
estudantes

id | nome | curso
```

O problema apareceria quando um estudante fizesse vários cursos.

Teríamos algo como:

```
1 | Bruss | Algoritmos, MySQL, JavaScript
```

Isso não representa bem um modelo relacional.

Ou poderíamos repetir o estudante:

```
1 | Bruss | Algoritmos
1 | Bruss | MySQL
1 | Bruss | JavaScript
```

Agora estamos repetindo dados do estudante.

A tabela intermediária resolve isso:

```
estudantes
1 | Bruss

prefere
1 | 1 | 2
2 | 1 | 5
3 | 1 | 10

cursos
2 | Excel Essencial
5 | Formação Excel...
10 | PHP Básico
```

O estudante aparece **uma vez** e seus relacionamentos ficam registrados separadamente.

---

# Conceito de normalização

Essa organização está relacionada à ideia de **normalização de bancos de dados**.

A normalização busca, entre outras coisas:

* reduzir repetição de dados;
* evitar inconsistências;
* organizar as informações;
* separar entidades diferentes;
* facilitar alterações;
* manter os relacionamentos através de chaves.

Por exemplo, se o nome de um curso mudar, não precisamos alterar o nome em dezenas de registros de estudantes.

Alteramos apenas:

```
cursos.nome
```

Os relacionamentos continuam apontando para o mesmo `idcurso`.

---

# Consulta final recomendada

Para visualizar os estudantes e os cursos relacionados, uma consulta bem organizada seria:

```sql
select
    estudantes.nome,
    cursos.nome
from estudantes
join prefere
    on estudantes.id = prefere.idest
join cursos
    on cursos.idcurso = prefere.idcurso
order by estudantes.nome;
```

**Linha por linha**

```sql
select
```

Define quais informações queremos mostrar.

```sql
estudantes.nome,
```

Mostra o nome do estudante.

```sql
cursos.nome
```

Mostra o nome do curso.

```sql
from estudantes
```

Começa a consulta pela tabela `estudantes`.

```sql
join prefere
```

Junta os relacionamentos registrados na tabela intermediária.

```sql
on estudantes.id = prefere.idest
```

Liga o estudante ao seu registro na tabela `prefere`.

```sql
join cursos
```

Depois junta a tabela de cursos.

```sql
on cursos.idcurso = prefere.idcurso
```

Liga o relacionamento ao curso correspondente.

```sql
order by estudantes.nome;
```

Ordena o resultado pelo nome do estudante.

---

**Resumo Relâmpago**

1. **N:N** significa muitos-para-muitos.
2. Um estudante pode estar relacionado a vários cursos.
3. Um curso pode estar relacionado a vários estudantes.
4. Para representar N:N, criamos uma **tabela intermediária**.
5. Neste exemplo, a tabela intermediária é `prefere`.
6. `idest` é chave estrangeira para `estudantes.id`.
7. `idcurso` é chave estrangeira para `cursos.idcurso`.
8. O `JOIN` combina informações relacionadas entre tabelas.
9. `ON` determina quais colunas serão usadas para fazer a ligação.
10. Três tabelas permitem transformar N:N em dois relacionamentos **1:N**.

---

# Biblioteca: Chaves Estrangeiras e Relacionamentos

Nesta atividade, pratiquei **chaves estrangeiras** no banco `biblioteca`. Primeiro, relacionei **livros** com **autores** e, depois, criei uma tabela própria para **categorias** e substituí a categoria armazenada diretamente em `livros` por uma referência à nova tabela.

---

**Selecionando o banco**

```sql
use biblioteca;
```

O comando `USE` define qual banco de dados será utilizado pelos próximos comandos.

Neste caso:

```
biblioteca
```

passa a ser o banco ativo.

Isso é importante porque comandos como `CREATE TABLE`, `ALTER TABLE`, `INSERT` etc. serão executados dentro desse banco.

---

**Criando a tabela `autores`**

```sql
create table autores(
    id_autor int not null auto_increment,
    nome varchar(100) not null,
    nacionalidade varchar(50),
    data_nascimento date,
    primary key (id_autor)
) default charset = utf8;
```

Essa tabela representa a entidade **Autor**.

**Estrutura**

| Campo             | Tipo           | Função                 |
| ----------------- | -------------- | ---------------------- |
| `id_autor`        | `INT`          | Identificador do autor |
| `nome`            | `VARCHAR(100)` | Nome do autor          |
| `nacionalidade`   | `VARCHAR(50)`  | Nacionalidade          |
| `data_nascimento` | `DATE`         | Data de nascimento     |

**`id_autor`**

```sql
id_autor int not null auto_increment
```

* `INT` → número inteiro.
* `NOT NULL` → não pode ficar vazio.
* `AUTO_INCREMENT` → o MySQL gera automaticamente o próximo número.

E:

```sql
primary key (id_autor)
```

define `id_autor` como **chave primária**.

Assim, cada autor possui um identificador único.

---

**Verificando a tabela**

```sql
desc autores;
```

`DESC` é uma forma abreviada de `DESCRIBE`.

Ele mostra a **estrutura da tabela**, incluindo:

* campos;
* tipos;
* possibilidade de `NULL`;
* chaves;
* valores padrão;
* outras propriedades.

Já:

```sql
select * from autores;
```

mostra os **registros** existentes.

---

**Inserindo os autores**

```sql
insert into autores
(id_autor, nome, nacionalidade, data_nascimento)
values
(default, 'J.K. Rowling', 'Britânica', '1965-07-31'),
(default, 'Dan Brown', 'Americana', '1964-06-22'),
(default, 'Markus Zusak', 'Australiana', '1975-06-23'),
(default, 'Stephenie Meyer', 'Americana', '1973-12-24'),
(default, 'Suzanne Collins', 'Americana', '1962-08-10'),
(default, 'Rick Riordan', 'Americana', '1964-06-05'),
(default, 'Patrick Rothfuss', 'Americana', '1973-06-06'),
(default, 'John Green', 'Americana', '1977-08-24'),
(default, 'R.J. Palacio', 'Americana', '1963-07-13'),
(default, 'Carlos Ruiz Zafón', 'Espanhola', '1964-09-25');
```

Como `id_autor` é `AUTO_INCREMENT`, usamos:

```sql
default
```

para deixar o MySQL gerar os IDs.

O resultado será semelhante a:

| id_autor | nome              | nacionalidade |
| -------: | ----------------- | ------------- |
|        1 | J.K. Rowling      | Britânica     |
|        2 | Dan Brown         | Americana     |
|        3 | Markus Zusak      | Australiana   |
|      ... | ...               | ...           |
|       10 | Carlos Ruiz Zafón | Espanhola     |

Esses IDs serão importantes posteriormente para criar o relacionamento com `livros`.

---

**Adicionando o autor à tabela `livros`**

Agora a tabela `livros` precisa ter uma coluna capaz de guardar **qual autor escreveu cada livro**.

```sql
alter table livros
add column id_autor int;
```

**`ALTER TABLE`**

O comando:

```sql
alter table
```

modifica a **estrutura de uma tabela que já existe**.

**`ADD COLUMN`**

```sql
add column id_autor int;
```

adiciona uma nova coluna chamada `id_autor`.

Inicialmente, ela é apenas uma coluna `INT`.

Ainda falta dizer ao banco que ela será uma **chave estrangeira**.

---

**Criando a chave estrangeira**

```sql
alter table livros
add foreign key (id_autor)
references autores(id_autor);
```

Aqui acontece o relacionamento.

Estamos dizendo:

> O valor de `livros.id_autor` deve fazer referência a um valor existente em `autores.id_autor`.

Visualmente:

```
AUTORES
┌─────────────┐
│ id_autor PK │
│ nome        │
│ ...         │
└──────┬──────┘
       │
       │ 1
       │
       │ N
┌──────▼──────┐
│   LIVROS    │
├─────────────┤
│ id_livro PK │
│ titulo      │
│ ...         │
│ id_autor FK │
└─────────────┘
```

Isso representa:

> **Um autor pode ter vários livros.**

Enquanto cada livro, nesse modelo, referencia um autor.

Portanto:

```
AUTORES 1 ───── N LIVROS
```

---

**Inserindo livros com seus autores**

Agora podemos cadastrar livros já indicando seus autores:

```sql
INSERT INTO livros
(id_livro, titulo, editora, categoria, paginas, preco, estoque, lingua, ano, disponivel, id_autor)
VALUES
(default, 'Inferno', 'Arqueiro', 'Suspense', 448, 54.90, 14, 'Português', 2013, default, 2),
(default, 'O Mar de Monstros', 'Intrínseca', 'Fantasia', 304, 42.90, 16, 'Português', 2006, default, 6),
(default, 'O Teorema Katherine', 'Intrínseca', 'Romance', 304, 39.90, 10, 'Português', 2006, default, 8);
```

O ponto importante está no último valor de cada registro:

```
2
6
8
```

Esses números são os IDs dos autores.

- **Por exemplo:**

```
Inferno → id_autor = 2
```

E o autor com ID 2 é:

```
Dan Brown
```

Portanto, temos:

```
Dan Brown
    ↓
Inferno
```

Da mesma maneira:

```
Rick Riordan
    ↓
O Mar de Monstros
```

e:

```
John Green
    ↓
O Teorema Katherine
```

---

**Criando uma tabela própria para categorias**

Na segunda parte da atividade, foi feita uma melhoria na estrutura do banco.

Em vez de guardar diretamente o texto:

```
categoria = "Fantasia"
```

dentro de `livros`, foi criada uma entidade própria:

```
categoria
```

```sql
create table categoria(
    id_categoria int not null auto_increment,
    nome varchar(100) not null,
    descricao text,
    primary key (id_categoria)
) default charset = utf8;
```

Agora temos uma tabela específica para armazenar as categorias.

---

**Estrutura da tabela `categoria`**

```
categoria
├── id_categoria
├── nome
└── descricao
```

**`id_categoria`**

```sql
id_categoria int not null auto_increment
```

É o identificador único da categoria.

**`nome`**

```sql
nome varchar(100) not null
```

Armazena o nome:

```
Fantasia
Suspense
Drama
Romance
...
```

**`descricao`**

```sql
descricao text
```

Permite armazenar uma descrição maior sobre a categoria.

---

**Inserindo as categorias**

```sql
insert into categoria
(id_categoria, nome, descricao)
values
(default, 'Fantasia', 'Livros que apresentam elementos mágicos, mundos imaginários e criaturas fantásticas.'),
(default, 'Suspense', 'Livros que apresentam mistério, tensão e situações que prendem a atenção do leitor.'),
(default, 'Drama', 'Livros que abordam conflitos emocionais, sociais ou pessoais dos personagens.'),
(default, 'Romance', 'Livros que têm relacionamentos amorosos e questões afetivas como parte importante da história.'),
(default, 'Ficção Científica', 'Livros que exploram ciência, tecnologia, futuro e conceitos científicos imaginários ou especulativos.'),
(default, 'Distopia', 'Livros que apresentam sociedades fictícias marcadas por controle, desigualdade ou condições sociais negativas.');
```

O `AUTO_INCREMENT` gera automaticamente:

```
1 → Fantasia
2 → Suspense
3 → Drama
4 → Romance
5 → Ficção Científica
6 → Distopia
```

---

**Alterando a tabela `livros`**

Agora precisamos substituir o campo antigo `categoria`.

Primeiro adicionamos a nova coluna:

```sql
alter table livros
add column id_categoria int;
```

Agora `livros` passa a ter:

```
id_categoria
```

Essa coluna armazenará o ID da categoria.

---

**Removendo a coluna antiga**

```sql
alter table livros
drop column categoria;
```

A coluna:

```
categoria
```

é removida da tabela `livros`.

Antes:

```
livros
├── id_livro
├── titulo
├── categoria
├── preco
└── ...
```

Depois:

```
livros
├── id_livro
├── titulo
├── id_categoria
├── preco
└── ...
```

Agora `livros` não guarda mais o nome da categoria diretamente.

Guarda apenas sua referência.

---

### Criando a chave estrangeira da categoria

```sql
alter table livros
add constraint fk_livros_categorias
foreign key (id_categoria)
references categoria(id_categoria);
```

Aqui foi usado:

```sql
add constraint
```

para criar uma **restrição** com um nome específico.

O nome escolhido foi:

```
fk_livros_categorias
```

`fk` é uma abreviação bastante utilizada para **Foreign Key**.

A relação criada é:

```
categoria.id_categoria
          ↑
          │
          │
livros.id_categoria
```

Ou, visualmente:

```
CATEGORIA
┌─────────────────┐
│ id_categoria PK │
│ nome            │
│ descricao       │
└────────┬────────┘
         │
         │ 1
         │
         │ N
┌────────▼────────┐
│     LIVROS      │
├─────────────────┤
│ id_livro PK     │
│ titulo          │
│ ...             │
│ id_categoria FK │
└─────────────────┘
```

Portanto:

> Uma categoria pode estar associada a vários livros.

---

**O que mudou no banco?**

Antes tínhamos algo parecido com:

```
livros
┌──────────────────────┐
│ titulo               │
│ categoria            │
├──────────────────────┤
│ Inferno              │
│ Suspense             │
│ O Mar de Monstros    │
│ Fantasia             │
└──────────────────────┘
```

A categoria era armazenada diretamente como texto.

Agora temos:

```
categoria
┌────┬───────────────┐
│ id │ nome          │
├────┼───────────────┤
│ 1  │ Fantasia      │
│ 2  │ Suspense      │
│ 3  │ Drama         │
│ 4  │ Romance       │
└────┴───────────────┘
```

E:

```
livros
┌───────────────┬──────────────┐
│ titulo        │ id_categoria │
├───────────────┼──────────────┤
│ Inferno       │ 2            │
│ O Mar...      │ 1            │
└───────────────┴──────────────┘
```

Assim:

```
livros.id_categoria = 2
             ↓
categoria.id_categoria = 2
             ↓
categoria.nome = "Suspense"
```

Esse modelo evita repetir informações e facilita a manutenção do banco.

---

# Estrutura final do relacionamento

Ao final dessa atividade, temos pelo menos três entidades relacionadas:

```
                    ┌──────────────┐
                    │   AUTORES    │
                    ├──────────────┤
                    │ id_autor PK  │
                    │ nome         │
                    │ ...          │
                    └──────┬───────┘
                           │
                           │ 1:N
                           ▼
                    ┌──────────────┐
                    │    LIVROS    │
                    ├──────────────┤
                    │ id_livro PK  │
                    │ titulo       │
                    │ id_autor FK  │
                    │ id_categoria │
                    │ ...          │
                    └──────┬───────┘
                           │
                           │ N:1
                           ▼
                    ┌──────────────┐
                    │  CATEGORIA   │
                    ├──────────────┤
                    │ id_categoria │
                    │ nome         │
                    │ descricao    │
                    └──────────────┘
```

A ideia fundamental é:

```
AUTORES ───────< LIVROS >─────── CATEGORIA
```

Um autor pode escrever vários livros, e uma categoria pode classificar vários livros.

---

**Um detalhe importante sobre a atividade**

Depois de criar:

```sql
id_categoria
```

e remover:

```sql
categoria
```

os livros que já existiam precisam receber seus respectivos `id_categoria` para que a relação fique completa.

- **Por exemplo:**

```sql
update livros
set id_categoria = 2
where titulo = 'Inferno';
```

Aqui:

```
2 = Suspense
```

Então `Inferno` passa a apontar para a categoria `Suspense`.

Da mesma forma, os demais livros podem receber seus IDs correspondentes.

---

**O que aprendemos com essa atividade?**

Essa atividade junta vários conceitos que já vimos:

**`CREATE TABLE`**

Cria uma tabela.

**`ALTER TABLE`**

Modifica a estrutura de uma tabela existente.

**`ADD COLUMN`**

Adiciona uma coluna.

**`DROP COLUMN`**

Remove uma coluna.

**`PRIMARY KEY`**

Identifica exclusivamente cada registro.

**`FOREIGN KEY`**

Cria uma ligação entre tabelas.

**`REFERENCES`**

Indica qual tabela e qual coluna são referenciadas.

**`CONSTRAINT`**

Permite definir uma restrição e dar um nome a ela.

**`AUTO_INCREMENT`**

Gera IDs automaticamente.

**`JOIN`**

Posteriormente, podemos usar `JOIN` para transformar os IDs novamente em informações úteis, como:

```
Livro → Autor → Categoria
```

---

**Resumo Relâmpago**

1. Criei a tabela `autores` para armazenar os autores.
2. `id_autor` é a chave primária de `autores`.
3. Adicionei `id_autor` à tabela `livros`.
4. Transformei `livros.id_autor` em chave estrangeira.
5. Assim, **um autor pode ter vários livros**.
6. Criei a tabela `categoria` para organizar as categorias.
7. Adicionei `id_categoria` à tabela `livros`.
8. Removi a antiga coluna textual `categoria`.
9. `livros.id_categoria` referencia `categoria.id_categoria`.
10. O banco agora está mais organizado e preparado para relacionamentos entre entidades.

## Resumo final

O principal aprendizado dessa atividade é entender que **uma chave estrangeira conecta tabelas**.

Em vez de repetir informações:

```
Livro → "Suspense"
Livro → "Suspense"
Livro → "Suspense"
```

podemos armazenar uma referência:

```
Livro → id_categoria = 2
                  ↓
          Categoria → Suspense
```

Da mesma forma:

```
Livro → id_autor = 2
                 ↓
          Autor → Dan Brown
```

Ou seja, **as tabelas armazenam as informações separadamente e as chaves estrangeiras permitem relacioná-las**. Isso é fundamental para construir bancos de dados relacionais bem estruturados.

---

# BANCO JAPDV

---

**Visão Geral**

Nesta prática, iniciamos do zero a construção do banco de dados **`japdv`**, projetado para atender às necessidades reais de um **Sistema de Ponto de Venda (PDV)** e controle de estoque de uma loja.

O foco da aula foi estabelecer o relacionamento **1:N (Um-para-Muitos)** entre a tabela pai (**`fornecedores`**) e a tabela filho (**`produtos`**), além de aplicar tipos de dados e restrições fundamentais para sistemas comerciais:

* Uso de **`DECIMAL(8,2)`** para precisão em valores monetários.
* Uso da restrição **`UNIQUE`** no código de barras para evitar duplicidade de itens.
* Cruzamento de dados entre produto e seu respectivo fornecedor utilizando o **`INNER JOIN`**.

---

**Entendendo o Conceito**

**O Cenário de Negócio do PDV**

Em uma loja, os produtos vendidos no caixa precisam estar associados a quem os forneceu.

* **Um fornecedor** pode nos fornecer **vários produtos** ($1:N$).
* **Um produto** específico vem de apenas **um fornecedor principal** cadastrado.

**Por que usar `DECIMAL(8,2)` para Preços?**

Tipos numéricos como `FLOAT` e `DOUBLE` utilizam representação de ponto flutuante, o que pode gerar pequenas imprecisões de arredondamento em operações matemáticas (ex: $0.1 + 0.2 = 0.30000000000000004$). Em sistemas financeiros e de PDV, onde cada centavo importa, o tipo **`DECIMAL(M,D)`** é obrigatório por armazenar os números de forma exata.

* `DECIMAL(8,2)` significa: **8 dígitos no total**, dos quais **2 são decimais** (permite valores até $999.999,99$).

## A Restrição `UNIQUE` (Unicidade)

Ao contrário da Chave Primária (`PRIMARY KEY`), que identifica a linha inteira na tabela, a restrição **`UNIQUE`** pode ser aplicada a qualquer coluna para garantir que não existam dois registros com o mesmo valor nesse campo.

* **Aplicação no PDV:** O campo `codigoBarras` (GTIN/EAN) recebe a restrição `UNIQUE` para que o sistema impeça o cadastro acidental de dois produtos diferentes com o mesmo código de barras.

---

## Conceitos Fundamentais

* **`DECIMAL(P, D)`**: Tipo numérico exato. `P` é a precisão (total de dígitos) e `D` é a escala (casas decimais).
* **`UNIQUE`**: Restrição que impede valores duplicados em uma coluna específica na tabela.
* **Chave Estrangeira (`idFornecedor`)**: Coluna na tabela `produtos` que garante que o produto só seja cadastrado se apontar para um fornecedor válido.
* **`ORDER BY nome`**: Cláusula que ordena o resultado da consulta em ordem alfabética crescente (A-Z).
* **`INNER JOIN`**: Cláusula de junção que combina as linhas da tabela `produtos` com a tabela `fornecedores` onde a chave estrangeira for igual à chave primária.

---

### Código / Exemplos Práticos

**Script Completo de Criação, Povoamento e Consulta do Banco `japdv`**

```sql
-- 1. Criação e seleção do banco de dados JAPDV
CREATE DATABASE japdv
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE japdv;

-- 2. Criação da Tabela Pai: FORNECEDORES
CREATE TABLE fornecedores (
    idFornecedor INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    fone VARCHAR(50),
    email VARCHAR(100),
    PRIMARY KEY (idFornecedor)
) DEFAULT CHARSET = utf8;

-- Inserção de fornecedores para o sistema
INSERT INTO fornecedores
(idFornecedor, nome, fone, email)
VALUES
(DEFAULT, 'Tech Supplies LTDA', '(11) 987654321', 'contato@techsupplies.com.br'),
(DEFAULT, 'Distribuidora Silva S/A', '(21) 34567890', 'vendas@distribuidorasilva.com'),
(DEFAULT, 'Comércio de Embalagens Brasil', '(31) 991234567', 'atendimento@embalagensbrasil.com.br');

-- Listagem de fornecedores ordenada alfabeticamente
SELECT * FROM fornecedores
ORDER BY nome;

-- 3. Criação da Tabela Filho: PRODUTOS (com UNIQUE e FOREIGN KEY)
CREATE TABLE produtos (
    idProduto INT NOT NULL AUTO_INCREMENT,
    codigoBarras VARCHAR(100) UNIQUE,
    descricao TEXT NOT NULL,
    categoria VARCHAR(100),
    precoCusto DECIMAL(8,2) NOT NULL,
    precoVenda DECIMAL(8,2) NOT NULL,
    quantidade INT NOT NULL,
    estoqueMinimo INT NOT NULL,
    idFornecedor INT,
    FOREIGN KEY (idFornecedor) REFERENCES fornecedores(idFornecedor),
    PRIMARY KEY (idProduto)
) DEFAULT CHARSET = utf8;

-- Inserção de produtos vinculados aos seus fornecedores (IDs 1, 2 e 3)
INSERT INTO produtos
(idProduto, codigoBarras, descricao, categoria, precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor)
VALUES
(DEFAULT, '7891234567890', 'Mouse Sem Fio óptico', 'Periféricos', 25.00, 49.90, 20, 5, 1),
(DEFAULT, '7891234567891', 'Teclado Mecânico RGB', 'Periféricos', 110.00, 199.90, 12, 3, 1),
(DEFAULT, '7891234567892', 'Suporte Ergonomico para Notebook', 'Acessórios', 35.00, 69.90, 15, 4, 2),
(DEFAULT, '7891234567893', 'Cabo HDMI 2.0 2 Metros', 'Cabos', 12.00, 29.90, 50, 10, 2),
(DEFAULT, '7891234567894', 'Caixa de Papelão 30x30x30 (10 Unid)', 'Embalagens', 18.00, 35.00, 100, 20, 3),
(DEFAULT, '7891234567895', 'Fita Adesiva Transparente 45mm x 45m', 'Embalagens', 4.50, 12.00, 80, 15, 3);

-- 4. Consulta Relatório de Estoque com INNER JOIN
SELECT 
    produtos.idProduto, 
    produtos.descricao, 
    produtos.categoria, 
    produtos.precoVenda, 
    produtos.quantidade, 
    produtos.estoqueMinimo, 
    fornecedores.nome AS fornecedor
FROM produtos
INNER JOIN fornecedores
ON fornecedores.idFornecedor = produtos.idFornecedor;

```

---

**Desmontando o Código**

* `codigoBarras VARCHAR(100) UNIQUE`: Adiciona a coluna de código de barras impondo a regra de unicidade. Se tentar inserir um segundo produto com o código `'7891234567890'`, o banco gera um erro de violação de chave única (*Duplicate entry*).
* `precoCusto DECIMAL(8,2) NOT NULL`: Permite registrar custos até `999999.99` garantindo exatidão centesimal.
* `FOREIGN KEY (idFornecedor) REFERENCES fornecedores(idFornecedor)`: Cria o vínculo de integridade referencial com a tabela de fornecedores.
* `fornecedores.nome AS fornecedor`: Atribui um apelido de coluna (*column alias*) para que no resultado da busca a coluna `nome` do fornecedor apareça com o título clareador **`fornecedor`**.

---

## Tabelas Comparativas

**`PRIMARY KEY` vs `UNIQUE`**

| Característica | `PRIMARY KEY` (Chave Primária) | `UNIQUE` (Restrição de Unicidade) |
| --- | --- | --- |
| **Identificação** | Identificador principal e obrigatório da linha. | Garante que valores de uma coluna não se repitam. |
| **Quantidade por Tabela** | Apenas **uma** por tabela. | Pode haver **múltiplas** em uma mesma tabela. |
| **Aceita Valores Nulos (`NULL`)** | **Não** (Sempre é `NOT NULL`). | **Sim** (Pode aceitar `NULL`, dependendo da declaração). |
| **Exemplo no JAPDV** | `idProduto` | `codigoBarras` |

---

**Tipos de Dados Numéricos para Valores Financeiros**

| Tipo de Dado | Precisão | Uso Recomendado |
| --- | --- | --- |
| **`FLOAT` / `DOUBLE**` | Ponto Flutuante (Aproximado) | Medições científicas, peso, altura, coordenadas GPS. |
| **`DECIMAL(M,D)`** | Numérico Exato (Fixo) | **Valores monetários**, preços, saldos bancários, impostos. |
| **`INT`** | Inteiro Sem Decimais | Quantidades em estoque, IDs, contadores. |

---

## Erros Comuns e Cuidados

**Usar `FLOAT` para Guardar Preços de Produtos**

Utilizar `FLOAT` pode fazer com que um preço de `R$ 49.90` seja salvo no disco como `49.89999961853027`. Ao calcular totais de vendas e relatórios de fechamento de caixa, o sistema acumulará diferenças de centavos. Use sempre `DECIMAL(8,2)`.

**Tentar Inserir Código de Barras Duplicado**

```sql
-- INCORRETO (Gera Erro 1062: Duplicate entry '7891234567890' for key 'codigoBarras')
INSERT INTO produtos (codigoBarras, descricao, ...) 
VALUES ('7891234567890', 'Mouse Gamer', ...);

```

* **Motivo:** A restrição `UNIQUE` impede a gravação de um código que já existe em outro produto cadastrado.

---

**Guia Rápido de Memorização**

* **Criar Banco:** `CREATE DATABASE japdv DEFAULT CHARACTER SET utf8;`
* **Definir Preço Exato:** `precoVenda DECIMAL(8,2) NOT NULL`
* **Evitar Código Duplicado:** `codigoBarras VARCHAR(100) UNIQUE`
* **Criar FK na Tabela:** `FOREIGN KEY (idFornecedor) REFERENCES fornecedores(idFornecedor)`
* **Consulta com Fornecedor:** `SELECT ... FROM produtos INNER JOIN fornecedores ON fornecedores.idFornecedor = produtos.idFornecedor;`

---

**Resumo Relâmpago**

1. O banco `japdv` foi criado para gerenciar o estoque e os fornecedores de um sistema de Ponto de Venda (PDV).
2. A tabela `fornecedores` atua como tabela pai e a tabela `produtos` atua como tabela filho no relacionamento 1:N.
3. A ordenação dos fornecedores foi realizada com a cláusula `ORDER BY nome`.
4. O tipo `DECIMAL(8,2)` foi utilizado nos preços para garantir precisão exata de centavos sem erros de arredondamento.
5. A restrição `UNIQUE` no `codigoBarras` impede que o mesmo código GTIN/EAN seja cadastrado duas vezes.
6. A chave estrangeira `idFornecedor` na tabela `produtos` garante a integridade referencial com os fornecedores.
7. O povoamento incluiu 3 fornecedores e 6 produtos devidamente vinculados por seus respectivos IDs.
8. O comando `INNER JOIN` cruzou as duas tabelas para exibir os detalhes dos produtos ao lado do nome do fornecedor.
9. A cláusula `ON fornecedores.idFornecedor = produtos.idFornecedor` estabelece a condição de igualdade da junção.
10. O uso de apelidos (`AS fornecedor`) melhora a legibilidade e a apresentação dos relatórios de consulta.Compreendido.

---

# Tabela de Vendas, Itens da Venda, Exclusão em Cascata (ON DELETE CASCADE), Data e hora automático (CURRENT_TIMESTAMP) e Agregação com COUNT() no Banco JAPDV

---

**Visão Geral**

Nesta etapa do desenvolvimento do banco de dados **`japdv`**, avançamos para o registro de transações comerciais completas, construindo a estrutura de **Cabeçalho e Itens de Venda** (relacionamento Mestre/Detalhe).

Aprendemos a automatizar o registro temporal usando **`DATETIME DEFAULT CURRENT_TIMESTAMP`**, dominamos a regra de integridade referencial com remoção em cascata (**`ON DELETE CASCADE`**), registramos 5 vendas completas com seus respectivos itens e introduzimos as primeiras consultas estatísticas utilizando a função de agregação **`COUNT()`**.

---

**Entendendo o Conceito**

**Estrutura Mestre/Detalhe (`vendas` e `itens_venda`)**

Em sistemas de PDV e e-commerce, uma venda nunca é gravada em uma única tabela. Ela é dividida em duas:

* **`vendas` (Cabeçalho/Mestre):** Guarda as informações gerais do cupom fiscal, como número da venda, data/hora e o valor total cobrado.
* **`itens_venda` (Detalhes/Itens):** Guarda cada produto individual comprado naquela venda, junto com a quantidade e o preço unitário praticado no momento da compra.

## O Carimbo de Data/Hora Automático (`CURRENT_TIMESTAMP`)

Em vez de depender da digitação manual da data pelo operador de caixa ou pela aplicação, definimos o valor padrão da coluna `dataVenda` como **`CURRENT_TIMESTAMP`**. O próprio MySQL consulta o relógio do servidor no momento do `INSERT` e grava a data e a hora exatas da transação.

## Exclusão em Cascata (`ON DELETE CASCADE`)

Por padrão, o MySQL bloqueia a exclusão de uma venda que possua itens cadastrados. Ao adicionar a instrução **`ON DELETE CASCADE`** na Chave Estrangeira de `idVenda`:

* Quando uma venda for cancelada/excluída da tabela `vendas`, o banco de dados **apaga automaticamente todos os itens dessa venda** na tabela `itens_venda`, mantendo o banco limpo e sem registros órfãos.

## A Função de Agregação `COUNT()`

A função **`COUNT()`** serve para contar a quantidade de linhas que atendem a um determinado critério na consulta, sendo essencial para levantar dados de estoque e relatórios operacionais.

> Analogia

> Pense em um **Cupom Fiscal de Supermercado**:
> * O **topo do cupom** (Número da Venda, Data/Hora e Total Pago) é a tabela **`vendas`**.
> * Cada **linha de produto impresso** no cupom (Ex: *2x Refrigerante R$ 5,00*) é um registro na tabela **`itens_venda`**.
> * Se a venda for cancelada e o cupom for jogado no lixo (**`DELETE FROM vendas`**), todas as linhas impressas nele somem juntas (**`ON DELETE CASCADE`**).
> 
> 

---

# Conceitos Fundamentais

* **`DATETIME DEFAULT CURRENT_TIMESTAMP`**: Preenche a coluna automaticamente com a data e o horário atual do servidor.
* **`ON DELETE CASCADE`**: Regra de integridade referencial que remove automaticamente os registros filhos ao excluir o registro pai.
* **`itens_venda`**: Tabela associativa que conecta `vendas` e `produtos`, permitindo que uma venda tenha múltiplos produtos e um produto esteja em múltiplas vendas ($N:N$).
* **Congelamento do Preço (`precoUnitario`)**: Armazena o preço do produto **no momento da venda**, impedindo que alterações futuras no cadastro do produto alterem o histórico de vendas passadas.
* **`COUNT(*)`**: Função de agregação que conta o total de registros retornados por uma consulta SQL.

---

### Código / Exemplos Práticos

**Script Completo de Transações, Tabelas e Consultas de Agregação**

```sql
USE japdv;

-- 1. Criação da Tabela de Vendas (Cabeçalho da Transação)
CREATE TABLE vendas (
    idVenda INT NOT NULL AUTO_INCREMENT,
    dataVenda DATETIME DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10,2) NOT NULL,
    PRIMARY KEY(idVenda)
) DEFAULT CHARSET = utf8;

-- 2. Criação da Tabela de Itens da Venda (com Exclusão em Cascata)
CREATE TABLE itens_venda (
    idItem INT NOT NULL AUTO_INCREMENT,
    idVenda INT NOT NULL,
    FOREIGN KEY (idVenda) REFERENCES vendas(idVenda) ON DELETE CASCADE,
    idProduto INT NOT NULL,
    FOREIGN KEY (idProduto) REFERENCES produtos(idProduto),
    quantidade INT NOT NULL,
    precoUnitario DECIMAL(10,2) NOT NULL,
    PRIMARY KEY(idItem)
) DEFAULT CHARSET = utf8;

-- 3. Registro das Transações de Venda (DML)

-- Venda 1
INSERT INTO vendas (total) VALUES (16.00);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(1, 1, 2, 3.00),
(1, 4, 1, 10.00);

-- Venda 2
INSERT INTO vendas (total) VALUES (199.90);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(2, 2, 1, 199.90);

-- Venda 3
INSERT INTO vendas (total) VALUES (165.70);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(3, 1, 2, 49.90),
(3, 4, 1, 29.90),
(3, 6, 3, 12.00);

-- Venda 4
INSERT INTO vendas (total) VALUES (139.90);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(4, 3, 1, 69.90),
(4, 5, 2, 35.00);

-- Venda 5
INSERT INTO vendas (total) VALUES (60.00);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(5, 6, 5, 12.00);

-- Validação das vendas realizadas
SELECT * FROM vendas;

-- 4. Consultas de Agregação e Estoque (DQL)

-- Total de produtos cadastrados no sistema
SELECT COUNT(*) FROM produtos;

-- Total de produtos que estão com estoque zerado
SELECT COUNT(*) FROM produtos
WHERE quantidade = 0;

```

---

**Desmontando o Código**

* `dataVenda DATETIME DEFAULT CURRENT_TIMESTAMP`: Define o campo como tipo data/hora e atribui o valor padrão do instante da inserção.
* `FOREIGN KEY (idVenda) REFERENCES vendas(idVenda) ON DELETE CASCADE`: Vincula o item ao cabeçalho da venda e habilita a remoção automática dos itens caso a venda seja excluída.
* `precoUnitario DECIMAL(10,2) NOT NULL`: Registra o preço do item no instante exato da compra.
* `SELECT COUNT(*) FROM produtos;`: Conta todas as linhas existentes na tabela de produtos.
* `SELECT COUNT(*) FROM produtos WHERE quantidade = 0;`: Filtra com `WHERE` antes de contar, retornando apenas quantos produtos estão sem estoque.

---

# Tabelas Comparativas

**Comportamentos de Exclusão na Chave Estrangeira (`ON DELETE`)**

| Opção | Comportamento ao Excluir o Registro Pai | Recomendado Para |
| --- | --- | --- |
| **`RESTRICT` / `NO ACTION**` *(Padrão)* | Bloqueia a exclusão do pai se houver filhos vinculados. | Produtos, Clientes, Fornecedores. |
| **`ON DELETE CASCADE`** | Apaga automaticamente todos os registros filhos correspondentes. | Itens de Venda, Histórico temporário. |
| **`ON DELETE SET NULL`** | Mantém o registro filho, mas define o campo da FK como `NULL`. | Responsáveis secundários, categorias opcionais. |

---

**Funções de Contagem e Agregação no SQL**

| Comando | O que faz? |
| --- | --- |
| **`COUNT(*)`** | Conta o número total de **linhas** retornadas pela consulta. |
| **`COUNT(coluna)`** | Conta apenas os valores **não-nulos (`NOT NULL`)** daquela coluna. |
| **`COUNT(DISTINCT coluna)`** | Conta a quantidade de valores **únicos e diferentes** em uma coluna. |

---

## Erros Comuns e Cuidados

**Não Congelar o Preço na Tabela de Itens**

```sql
-- INCORRETO: Não salvar precoUnitario em itens_venda e buscar sempre do cadastro de produtos.

```

* **Motivo:** Se o produto subir de preço no mês seguinte, o relatório de vendas passadas mudará de valor, adulterando a contabilidade da loja. **O preço da venda deve ser congelado no `itens_venda**`.

**Usar `ON DELETE CASCADE` na Tabela de Produtos**

Se você colocar `ON DELETE CASCADE` na FK `idProduto` da tabela `itens_venda`, ao apagar um produto do cadastro, todas as vendas passadas daquele produto serão apagas. Em produtos e fornecedores, deve-se usar o padrão (**`RESTRICT`**) ou desativar o produto (`ativo = false`).

---

## Aprofundamento e Boas Práticas

> **Observação importante (Conhecimento Complementar):**
> **Consultando a Venda Completa com `SUM()` e `JOIN`:**
> Podemos verificar se o total calculado bate com os itens inseridos somando a quantidade multiplicada pelo preço unitário:

```sql
> SELECT 
>     v.idVenda, 
>     v.dataVenda, 
>     p.descricao AS produto, 
>     iv.quantidade, 
>     iv.precoUnitario,
>     (iv.quantidade * iv.precoUnitario) AS subtotal
> FROM vendas v
> JOIN itens_venda iv ON v.idVenda = iv.idVenda
> JOIN produtos p ON p.idProduto = iv.idProduto
> WHERE v.idVenda = 1;
> 

```

---

**Guia Rápido de Memorização**

* **Data e Hora Automáticas:** `DATETIME DEFAULT CURRENT_TIMESTAMP`
* **Exclusão Filha Automática:** `FOREIGN KEY (...) REFERENCES ... ON DELETE CASCADE`
* **Contar Total de Registros:** `SELECT COUNT(*) FROM tabela;`
* **Contar com Filtro:** `SELECT COUNT(*) FROM tabela WHERE condicao;`

---

**Resumo Relâmpago**

1. A modelagem Mestre/Detalhe divide a transação em duas tabelas: `vendas` (cabeçalho) e `itens_venda` (itens).
2. O parâmetro `DEFAULT CURRENT_TIMESTAMP` registra a data e hora do servidor automaticamente.
3. A regra `ON DELETE CASCADE` elimina os itens da venda automaticamente se o cabeçalho da venda for apagado.
4. A tabela `itens_venda` conecta `vendas` e `produtos` em um relacionamento $N:N$.
5. O campo `precoUnitario` em `itens_venda` congela o valor do produto no momento da compra.
6. Foram cadastradas 5 vendas completas no banco `japdv` com seus respectivos produtos e quantidades.
7. A função `COUNT(*)` é uma função de agregação usada para contar linhas no banco de dados.
8. `SELECT COUNT(*) FROM produtos;` retorna o total geral de itens cadastrados no estoque.
9. A cláusula `WHERE quantidade = 0` combinada com o `COUNT(*)` identifica produtos esgotados.
10. O tipo `DECIMAL(10,2)` garante precisão financeira tanto no total da venda quanto nos preços unitários.

---

# Consultas Agregadas em Vendas (JAPDV) e Banco Pizzaria

---

**Visão Geral**

Nesta sessão de estudos, abordamos dois tópicos essenciais do ecossistema de bancos de dados relacionais:

1. **Consultas de Relatórios de Vendas (`japdv`):** Exploração da função de agregação **`SUM()`** combinada com **`INNER JOIN`**, filtros temporais de data (**`LIKE`**) e a cláusula de agrupamento **`GROUP BY`** para analisar os produtos vendidos em um dia específico sob diferentes perspectivas.
2. **Novo Banco de Dados (`pizzaria`):** Criação do esquema completo de um sistema de controle de clientes e pedidos para uma pizzaria, aplicando o relacionamento **1:N (Um-para-Muitos)** com **Chave Estrangeira (FK)** e cadastrando o primeiro lote de clientes.

---

**Entendendo o Conceito**

**Consultas com Agregação (`SUM`) e Agrupamento (`GROUP BY`**

Quando realizamos vendas em um PDV, muitas vezes precisamos responder a perguntas de negócio como:

* *“Quantas unidades no total foram vendidas hoje?”* $\rightarrow$ Exige a soma geral de todos os itens em uma data.
* *“Quantas unidades de CADA produto foram vendidas hoje?”* $\rightarrow$ Exige somar a quantidade e **agrupar os resultados por produto e data**.

O comando **`GROUP BY`** junta todas as linhas que possuem o mesmo valor nas colunas especificadas (ex: mesmo `idProduto` e `dataVenda`) e aplica a função de agregação (**`SUM`**) para cada grupo individualmente.

**Filtro de Data em Campos `DATETIME` com `LIKE`**

O campo `dataVenda` armazena data e hora juntas (ex: `2026-09-16 14:30:00`). Ao usar a cláusula `WHERE dataVenda LIKE '2026-09-16%'`, o MySQL filtra todos os registros que iniciem com o ano, mês e dia desejados, ignorando as variações de horário.

Modelagem do Banco `pizzaria` ($1:N$)

No domínio de uma pizzaria:

* **Um Cliente** pode realizar **vários Pedidos** ao longo do tempo.
* **Cada Pedido** pertence obrigatoriamente a **apenas um Cliente**.

Para implementar essa regra no banco físico, colocamos a Chave Primária de `clientes` (`idCliente`) dentro da tabela `pedidos` como **Chave Estrangeira (`FOREIGN KEY`)**.

---

## Conceitos Fundamentais

* **`SUM(coluna)`**: Função de agregação que calcula a soma total dos valores numéricos de uma coluna.
* **`GROUP BY coluna1, coluna2`**: Cláusula que divide o conjunto de resultados em grupos de linhas correspondentes para aplicar funções agregadas.
* **`LIKE 'AAAA-MM-DD%'`**: Padrão de busca para filtrar registros por uma data específica em colunas `DATETIME`.
* **Relacionamento $1:N$**: Padrão onde a Chave Primária da tabela "1" (`clientes`) é inserida como Chave Estrangeira na tabela "N" (`pedidos`).
* **`FOREIGN KEY (idCliente) REFERENCES clientes(idCliente)`**: Garante a integridade referencial, impedindo que um pedido seja associado a um cliente inexistente.

---

### Código / Exemplos Práticos

**Parte 1: Consultas de Vendas Diárias no Banco `japdv`**

```sql
USE japdv;

-- ============================================================================
-- JEITO 1: Agregação Global sem Agrupamento (Totalizador Simples)
-- ============================================================================
-- Retorna a soma de todas as quantidades de itens vendidas em todo o histórico.
SELECT 
    vendas.dataVenda, 
    itens_venda.quantidade, 
    SUM(quantidade)
FROM itens_venda
INNER JOIN vendas ON vendas.idVenda = itens_venda.idVenda;


-- ============================================================================
-- JEITO 2: Total Geral de Itens Vendidos em uma Data Específica
-- ============================================================================
-- Soma a quantidade total de unidades vendidas em um único dia (2026-09-16).
SELECT 
    SUM(itens_venda.quantidade) AS total_geral_itens_vendidos
FROM itens_venda
INNER JOIN vendas ON vendas.idVenda = itens_venda.idVenda
WHERE vendas.dataVenda LIKE '2026-09-16%';


-- ============================================================================
-- JEITO 3: Total Vendido Agrupado por Produto e Data (Relatório Detalhado)
-- ============================================================================
-- Exibe a quantidade exata vendida de CADA produto em um dia específico.
SELECT 
    vendas.dataVenda, 
    itens_venda.idProduto, 
    SUM(itens_venda.quantidade) AS total_vendido
FROM itens_venda
INNER JOIN vendas ON vendas.idVenda = itens_venda.idVenda
WHERE vendas.dataVenda LIKE '2026-09-16%'
GROUP BY vendas.dataVenda, itens_venda.idProduto;

```

---

**Parte 2: Criação e Povoamento do Banco `pizzaria`**

```sql
-- 1. Criação e seleção do Banco de Dados
CREATE DATABASE pizzaria
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE pizzaria;

-- 2. Criação da Tabela CLIENTES (Lado 1 do relacionamento)
CREATE TABLE clientes (
    idCliente INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20) NOT NULL,
    email VARCHAR(100),
    cidade VARCHAR(50) NOT NULL,
    idade INT,
    PRIMARY KEY(idCliente)
) DEFAULT CHARSET = utf8;

DESCRIBE clientes;

-- 3. Povoamento da Tabela CLIENTES (10 registros)
INSERT INTO clientes
(idCliente, nome, telefone, email, cidade, idade)
VALUES
(DEFAULT, 'Carlos Eduardo Silva', '(11) 98765-1111', 'carlos.silva@email.com', 'São Paulo', 28),
(DEFAULT, 'Mariana Oliveira', '(11) 98765-2222', 'mariana.o@email.com', 'São Paulo', 34),
(DEFAULT, 'Lucas Rodrigues', '(11) 98765-3333', 'lucas.rod@email.com', 'Santo André', 22),
(DEFAULT, 'Fernanda Costa', '(11) 98765-4444', 'fe.costa@email.com', 'São Bernardo do Campo', 45),
(DEFAULT, 'Rafael Santos', '(11) 98765-5555', 'rafael.santos@email.com', 'São Caetano do Sul', 19),
(DEFAULT, 'Beatriz Lima', '(11) 98765-6666', 'beatriz.lima@email.com', 'São Paulo', 31),
(DEFAULT, 'Thiago Almeida', '(11) 98765-7777', 'thiago.a@email.com', 'Osasco', 27),
(DEFAULT, 'Juliana Pereira', '(11) 98765-8888', 'juliana.p@email.com', 'Guarulhos', 39),
(DEFAULT, 'Gabriel Souza', '(11) 98765-9999', 'gabriel.souza@email.com', 'São Paulo', 25),
(DEFAULT, 'Amanda Carvalho', '(11) 98765-0000', 'amanda.c@email.com', 'Campinas', 52);

-- 4. Criação da Tabela PEDIDOS (Lado N do relacionamento, com FK)
CREATE TABLE pedidos (
    id_pedido INT NOT NULL AUTO_INCREMENT,
    pizza VARCHAR(100) NOT NULL,
    tamanho VARCHAR(20) NOT NULL,
    categoria VARCHAR(50),
    quantidade INT NOT NULL,
    preco DECIMAL(10,2) NOT NULL,
    data_pedido DATE,
    statusp VARCHAR(20),
    idCliente INT NOT NULL,
    FOREIGN KEY (idCliente) REFERENCES clientes(idCliente),
    PRIMARY KEY(id_pedido)
) DEFAULT CHARSET = utf8;

DESCRIBE pedidos;

```

---

**Desmontando o Código**

* **Análise das 3 Abordagens de Consulta no `japdv`:**
* **Jeito 1:** Tenta listar data e quantidade individual junto com `SUM(quantidade)`. Sem `GROUP BY`, em instâncias estritas do MySQL (`ONLY_FULL_GROUP_BY`), essa consulta pode gerar erro de sintaxe por misturar campos detalhados com agregação global.
* **Jeito 2:** Aplica o filtro `WHERE vendas.dataVenda LIKE '2026-09-16%'` e retorna **um único valor**: o volume total de peças/itens vendidos naquele dia.
* **Jeito 3:** Adiciona `GROUP BY vendas.dataVenda, itens_venda.idProduto`. O banco separa os registros por produto e calcula a soma vendida de cada um individualmente no dia especificado.


* **Análise da Tabela `pedidos` no Banco `pizzaria`:**
* `idCliente INT NOT NULL`: Cria a coluna local para armazenar o código do cliente comprador.
* `FOREIGN KEY (idCliente) REFERENCES clientes(idCliente)`: Impõe a restrição de Chave Estrangeira. Todo pedido inserido em `pedidos` precisará ter um `idCliente` que já exista na tabela `clientes`.



---

## Tabelas Comparativas

**Comparativo dos 3 Jeitos de Consultar Vendas com Agregação**

| Abordagem | Usa `WHERE` (Filtro de Data)? | Usa `GROUP BY`? | O que o Resultado Representa? |
| --- | --- | --- | --- |
| **Jeito 1** | Não | Não | Soma global sem agrupamento (pode falhar no modo `ONLY_FULL_GROUP_BY`). |
| **Jeito 2** | **Sim** (`LIKE '2026-09-16%'`) | Não | **Total geral em unidades** vendidas por toda a loja naquela data. |
| **Jeito 3** | **Sim** (`LIKE '2026-09-16%'`) | **Sim** (`GROUP BY dataVenda, idProduto`) | **Relatório item a item** de quanto cada produto vendeu naquela data. |

---

**Estrutura do Relacionamento no Banco `pizzaria`**

| Tabela | Papel no Banco | Chave Primária (PK) | Chave Estrangeira (FK) |
| --- | --- | --- | --- |
| **`clientes`** | Tabela Pai (Lado 1) | `idCliente` | *Não possui* |
| **`pedidos`** | Tabela Filho (Lado N) | `id_pedido` | `idCliente` (aponta para `clientes.idCliente`) |

---

## Erros Comuns e Cuidados

**Omitir Colunas do `GROUP BY` ao Usar Funções de Agregação**

```sql
-- INCORRETO (Em MySQL estrito gera erro 1055: ONLY_FULL_GROUP_BY)
SELECT vendas.dataVenda, itens_venda.idProduto, SUM(itens_venda.quantidade)
FROM itens_venda
JOIN vendas ON vendas.idVenda = itens_venda.idVenda
GROUP BY itens_venda.idProduto; -- Faltou incluir vendas.dataVenda no GROUP BY

```

* **Regra de Ouro:** Todas as colunas presentes no `SELECT` que **não estejam** dentro de uma função agregada (como `SUM`, `COUNT`, `AVG`) devem obrigatoriamente figurar na cláusula `GROUP BY`.

**Quebras de Linha Inadvertidas em Inserção de Strings (`INSERT`)**

Ao cadastrar os e-mails da tabela `clientes`, certifique-se de que a string não possua quebras de linha acidentais dentro das aspas, pois isso gravará caracteres de nova linha (`\n`) no banco de dados.

---

**Guia Rápido de Memorização**

* **Somar campo numérico:** `SUM(nome_coluna)`
* **Agrupar relatórios por categoria/item:** `GROUP BY coluna1, coluna2`
* **Filtrar data em `DATETIME`:** `WHERE data_campo LIKE 'YYYY-MM-DD%'`
* **Criar Chave Estrangeira na Tabela:** `FOREIGN KEY (coluna_local) REFERENCES tabela_pai(coluna_pk)`

---

**Resumo Relâmpago**

1. O comando `SUM()` soma todos os valores numéricos das linhas selecionadas.
2. Usar `SUM()` com colunas normais no `SELECT` exige a inclusão da cláusula `GROUP BY`.
3. O filtro `WHERE vendas.dataVenda LIKE '2026-09-16%'` isola todas as vendas efetuadas em uma data específica.
4. O agrupamento por `idProduto` gera um relatório detalhado com a quantidade vendida de cada item por dia.
5. O novo banco `pizzaria` gerencia a relação entre clientes e seus respectivos pedidos.
6. A tabela `clientes` armazena os dados cadastrais (nome, telefone, e-mail, cidade e idade).
7. Foram cadastrados 10 clientes iniciais localizados em São Paulo e cidades da região metropolitana.
8. A tabela `pedidos` guarda a pizza solicitada, tamanho, quantidade, preço, data, status e a FK do cliente.
9. O relacionamento 1:N garante que um único cliente possa realizar múltiplos pedidos.
10. A `FOREIGN KEY (idCliente)` em `pedidos` garante a integridade referencial com a tabela.

---

# Povoamento, Consultas DQL, UPDATE e Agregações no Banco Pizzaria

---

**Visão Geral**

Nesta sessão de estudos, demos continuidade ao banco de dados **`pizzaria`**, realizando o povoamento completo da tabela filho **`pedidos`** e executando um conjunto diversificado de consultas operacionais e gerenciais.

Aprofundamos o uso da cláusula **`WHERE`** para filtragens específicas (por cidade, status do pedido e categoria da pizza), aplicamos atualizações de dados com **`UPDATE`**, cruzamos informações de clientes e pedidos usando **`INNER JOIN`** e geramos relatórios consolidados combinando **`GROUP BY`**, **`COUNT()`** e **`SUM()`**.

---

**Entendendo o Conceito**

## Inserção de Dados na Tabela Relacionada (Lado $N$)

Ao inserir registros na tabela `pedidos`, o campo **`idCliente`** obrigatoriamente deve conter o ID de um cliente que já foi previamente cadastrado na tabela `clientes` (IDs de 1 a 10). Isso garante a **Integridade Referencial**.

## Filtros Operacionais (`WHERE` + `ORDER BY`)

Em um sistema de pizzaria, a cozinha e os entregadores precisam de visões específicas dos dados:

* *Filtro por Status:* Listar apenas os pedidos com status `'Entregue'`, ordenados do mais antigo para o mais recente (`ORDER BY data_pedido`).
* *Filtro por Categoria:* Isolar pizzas de categorias específicas (ex: `'Especial'`) exibindo apenas as colunas relevantes para a produção (`pizza`, `tamanho`, `categoria`, `quantidade`, `preco`).

## Atualização Segura de Dados (`UPDATE`)

Conforme um pedido avança no fluxo do restaurante, seu estado muda. O comando **`UPDATE`** altera o atributo `statusp`, sendo indispensável o uso do **`WHERE id_pedido = X`** para limitar a alteração exclusivamente àquele registro.

## Relatórios com Agrupamento e Métricas Globais

Diferenciamos três indicadores fundamentais do negócio:

* **`COUNT(*)` em `clientes**`: Retorna a quantidade total de **clientes cadastrados** no sistema.
* **`COUNT(*)` em `pedidos**`: Retorna o total de **transações/vendas efetuadas**.
* **`SUM(quantidade)` em `pedidos**`: Soma o número total de **unidades físicas de pizzas vendidas** (pois um único pedido pode conter 2 ou mais pizzas).
* **`INNER JOIN` + `GROUP BY` + `COUNT()**`: Agrupa as vendas por cliente para descobrir quantos pedidos cada pessoa realizou individualmente.

---

# Conceitos Fundamentais

* **`INSERT INTO pedidos`**: Inserção de registros na tabela filho associando cada compra a um `idCliente`.
* **`WHERE`**: Cláusula de filtragem condicional para selecionar linhas que atendem a critérios específicos (cidade, categoria, status).
* **`UPDATE ... SET ... WHERE`**: Comando DML para modificar valores em colunas de registros existentes.
* **`INNER JOIN`**: Junção que combina dados cadastrais da tabela `clientes` com os dados transacionais da tabela `pedidos`.
* **`COUNT(*)`**: Função agregada para contagem total de linhas/registros.
* **`SUM(coluna)`**: Função agregada para somatória do volume numérico acumulado de uma coluna.
* **`GROUP BY clientes.nome`**: Cláusula que agrupa as vendas por cliente para permitir a contagem individual de pedidos por pessoa.

---

### Código / Exemplos Práticos

**Script Completo: Povoamento, Consultas, Alterações e Agregações**

```sql
USE pizzaria;

-- ============================================================================
-- 1. POVOAMENTO DA TABELA PEDIDOS (15 Registros vinculados aos clientes 1 a 10)
-- ============================================================================
INSERT INTO pedidos
(id_pedido, pizza, tamanho, categoria, quantidade, preco, data_pedido, statusp, idCliente)
VALUES
(DEFAULT, 'Calabresa', 'Grande', 'Salgada', 1, 45.00, '2026-09-15', 'Entregue', 1),
(DEFAULT, 'Mussarela', 'Média', 'Salgada', 2, 38.00, '2026-09-15', 'Entregue', 2),
(DEFAULT, 'Frango com Catupiry', 'Grande', 'Especial', 1, 52.00, '2026-09-16', 'Entregue', 3),
(DEFAULT, 'Chocolate com Morango', 'Broto', 'Doce', 1, 32.00, '2026-09-16', 'Entregue', 1),
(DEFAULT, 'Quatro Queijos', 'Grande', 'Salgada', 1, 48.00, '2026-09-17', 'Entregue', 4),
(DEFAULT, 'Portuguesa', 'Grande', 'Salgada', 1, 46.00, '2026-09-17', 'Entregue', 5),
(DEFAULT, 'Marguerita', 'Média', 'Vegetariana', 1, 40.00, '2026-09-18', 'Entregue', 6),
(DEFAULT, 'Calabresa', 'Grande', 'Salgada', 2, 45.00, '2026-09-18', 'Entregue', 2),
(DEFAULT, 'Romeu e Julieta', 'Broto', 'Doce', 1, 30.00, '2026-09-19', 'Entregue', 7),
(DEFAULT, 'Pepperoni', 'Grande', 'Especial', 1, 55.00, '2026-09-19', 'Entregue', 8),
(DEFAULT, 'Atum com Cebola', 'Grande', 'Salgada', 1, 44.00, '2026-09-20', 'Entregue', 3),
(DEFAULT, 'Frango com Catupiry', 'Média', 'Especial', 1, 48.00, '2026-09-20', 'Entregue', 6),
(DEFAULT, 'Mussarela', 'Grande', 'Salgada', 1, 42.00, '2026-09-21', 'A caminho', 9),
(DEFAULT, 'Calabresa', 'Família', 'Salgada', 1, 58.00, '2026-09-21', 'Em preparo', 10),
(DEFAULT, 'Banana com Canela', 'Média', 'Doce', 1, 35.00, '2026-09-21', 'Em preparo', 1);

-- Listar todos os pedidos
SELECT * FROM pedidos;

-- Listar todos os clientes em ordem alfabética
SELECT * FROM clientes
ORDER BY nome;


-- ============================================================================
-- 2. CONSULTAS COM FILTROS ESPECÍFICOS (DQL)
-- ============================================================================

-- Clientes que moram em São Paulo
SELECT * FROM clientes
WHERE cidade = 'São Paulo';

-- Pedidos com status 'Entregue' ordenados por data crescente
SELECT * FROM pedidos
WHERE statusp = 'Entregue'
ORDER BY data_pedido;

-- Seleção de colunas específicas de pedidos da categoria 'Especial'
SELECT pizza, tamanho, categoria, quantidade, preco
FROM pedidos
WHERE categoria = 'Especial';


-- ============================================================================
-- 3. ATUALIZAÇÃO DE REGISTRO (DML)
-- ============================================================================

-- Alterar o status do pedido 1 para 'Pendente'
UPDATE pedidos
SET statusp = 'Pendente'
WHERE id_pedido = 1;


-- ============================================================================
-- 4. CONSULTAS RELACIONADAS COM INNER JOIN E AGRUPAMENTOS
-- ============================================================================

-- Relatório detalhado: Dados do cliente + dados do seu pedido
SELECT 
    clientes.nome, 
    clientes.telefone, 
    pedidos.pizza, 
    pedidos.tamanho, 
    pedidos.quantidade, 
    pedidos.preco, 
    pedidos.statusp
FROM clientes
INNER JOIN pedidos ON pedidos.idCliente = clientes.idCliente;

-- Quantidade de pedidos realizados por cada cliente
SELECT 
    clientes.nome, 
    COUNT(pedidos.id_pedido) AS quantidade_pedidos
FROM clientes
INNER JOIN pedidos ON clientes.idCliente = pedidos.idCliente
GROUP BY clientes.nome
ORDER BY quantidade_pedidos DESC;


-- ============================================================================
-- 5. MÉTRICAS E TOTALIZADORES GLOBAIS
-- ============================================================================

-- Total de clientes cadastrados
SELECT COUNT(*) AS total_clientes 
FROM clientes;

-- Total de pedidos (transações) realizados
SELECT COUNT(*) AS total_pedidos 
FROM pedidos;

-- Total geral de pizzas vendidas (soma das quantidades individuais)
SELECT SUM(quantidade) AS total_pizzas_vendidas 
FROM pedidos;

```

---

**Desmontando o Código**

* `WHERE statusp = 'Entregue' ORDER BY data_pedido`: Isola apenas as entregas concluídas e organiza os resultados cronologicamente.
* `UPDATE pedidos SET statusp = 'Pendente' WHERE id_pedido = 1`: Altera a coluna `statusp` de forma cirúrgica, afetando exclusivamente a linha cujo `id_pedido` é igual a 1.
* `FROM clientes INNER JOIN pedidos ON pedidos.idCliente = clientes.idCliente`: Realiza o cruzamento das tabelas utilizando a chave primária `clientes.idCliente` e a chave estrangeira `pedidos.idCliente`.
* `COUNT(pedidos.id_pedido) ... GROUP BY clientes.nome`: Agrupa todas as compras feitas por uma mesma pessoa e conta quantas ocorrências de `id_pedido` existem para cada nome.
* `COUNT(*)` vs `SUM(quantidade)`:
* `COUNT(*)` em `pedidos` resulta em **15** (houve 15 pedidos/transações).
* `SUM(quantidade)` em `pedidos` resulta em **18** (foram vendidas 18 pizzas no total, pois alguns pedidos continham 2 unidades).



---

## Tabelas Comparativas

**Indicadores Globais no Banco `pizzaria`**

| Consulta / Função | O que mede? | Resultado no Exemplo |
| --- | --- | --- |
| **`COUNT(*)` em `clientes**` | Total de clientes cadastrados no banco. | **10** clientes |
| **`COUNT(*)` em `pedidos**` | Total de notas/compras efetuadas no sistema. | **15** pedidos |
| **`SUM(quantidade)` em `pedidos**` | Volume total de unidades de pizzas vendidas. | **18** pizzas |

---

**Consulta Simples vs. Consulta com `INNER JOIN`**

| Abordagem | Tabela(s) Consultada(s) | O que exibe? |
| --- | --- | --- |
| **`SELECT * FROM pedidos`** | Apenas `pedidos` | Exibe os dados do pedido, mas mostra apenas o número do `idCliente` (código numérico). |
| **`SELECT ... FROM clientes INNER JOIN pedidos ...`** | `clientes` + `pedidos` | Exibe os dados do pedido junto com o **nome e telefone reais** do cliente. |

---

## Erros Comuns e Cuidados

**Executar `UPDATE` sem a cláusula `WHERE`**

```sql
-- PERIGO EXTREMO (Alteraria O STATUS DE TODOS OS PEDIDOS do banco para 'Pendente')
UPDATE pedidos SET statusp = 'Pendente';

```

* **Regra de Ouro:** Sempre inclua a cláusula `WHERE` referenciando a chave primária (`WHERE id_pedido = 1`) ao executar comandos `UPDATE` ou `DELETE`.

**Confundir `COUNT()` com `SUM()` em Relatórios de Estoque/Vendas**

* **Incorreto para total de itens:** Usar `COUNT(quantidade)` apenas conta quantas linhas possuem valor preenchido na coluna `quantidade` (retornaria 15).
* **Correto para total de itens:** Usar `SUM(quantidade)` soma os valores contidos dentro da coluna (retorna 18).

---

## Guia Rápido de Memorização

* **Filtrar por texto:** `WHERE coluna = 'Valor'`
* **Ordenar por data:** `ORDER BY data_pedido`
* **Atualizar um campo:** `UPDATE tabela SET coluna = 'Novo' WHERE id = X;`
* **Juntar tabelas:** `FROM tabA INNER JOIN tabB ON tabA.pk = tabB.fk`
* **Contar compras por cliente:** `SELECT nome, COUNT(id_pedido) ... GROUP BY nome`
* **Somar total vendido:** `SELECT SUM(quantidade) FROM pedidos;`

---

**Resumo Relâmpago**

1. Foram inseridos 15 pedidos na tabela `pedidos`, todos associados aos clientes de ID 1 a 10.
2. A ordenação alfabética dos clientes é realizada com `SELECT * FROM clientes ORDER BY nome`.
3. O filtro `WHERE cidade = 'São Paulo'` isola apenas os clientes residentes na capital.
4. É possível filtrar pedidos por status e ordená-los por data com `WHERE statusp = 'Entregue' ORDER BY data_pedido`.
5. A seleção de colunas específicas (`pizza`, `tamanho`, `preco`) reduz o consumo de memória nas consultas.
6. O comando `UPDATE pedidos SET statusp = 'Pendente' WHERE id_pedido = 1` altera o status de um pedido específico.
7. O `INNER JOIN` cruza a tabela `clientes` com `pedidos` através da relação `clientes.idCliente = pedidos.idCliente`.
8. A combinação `COUNT(id_pedido)` com `GROUP BY clientes.nome` mostra a quantidade de pedidos feitos por cada cliente.
9. `COUNT(*)` é usado para obter o total de registros (10 clientes e 15 pedidos no histórico).
10. `SUM(quantidade)` calcula a soma real de unidades de pizzas vendidas (totalizando 18 pizzas).