# Fundamentos da Web, História da Internet e Serviços Web

---

**Visão Geral**

Nesta aula, entendi como a infraestrutura da Internet surgiu e evoluiu até se transformar no ecossistema atual de desenvolvimento web. Compreendi a diferença crucial entre a **Internet** (a rede física global de computadores interconectados) e a **World Wide Web (WWW)** (o sistema de documentos e sistemas interligados que rodam sobre essa rede).

Esse conhecimento é a base necessária para o meu desenvolvimento em **HTML, CSS e JavaScript**, pois me ajuda a entender onde essas tecnologias são executadas, como os navegadores interpretam os dados e como as aplicações web modernas se comunicam com servidores através de APIs e serviços web.

---

**Entendendo o Conceito**

## A Grande Diferença: Internet vs. Web

* **Internet**: É a infraestrutura física e de rede global.


* *Analogia*: Pense na Internet como uma grande rede de estradas e rodovias espalhadas pelo mundo.




* **Web (WWW)**: É um serviço que utiliza essa infraestrutura para transportar e visualizar dados em forma de páginas e hipertextos.


* *Analogia*: A Web são os caminhões e carros de entrega que trafegam por essas estradas levando encomendas (documentos, vídeos, sites) de um ponto a outro.





**O HTML NÃO é uma Linguagem de Programação**

Um ponto fundamental que fixa a base do desenvolvimento front-end:

* **HTML (Hypertext Markup Language)** é uma **linguagem de marcação**. Ela serve para estruturar e dar significado ao conteúdo de uma página (títulos, parágrafos, imagens, formulários).


* Ela não possui lógica de programação, como estruturas condicionais (`if/else`), laços de repetição (`loops`) ou cálculos complexos. A lógica de programação na Web fica a cargo do **JavaScript**.

---

## Conceitos Fundamentais

**História da Internet e da Web**

* **Guerra Fria e ARPANET**: A Internet nasceu em meio ao contexto de rivalidade da Guerra Fria entre EUA e URSS. Após o lançamento do satélite soviético *Sputnik-1* (1957), o governo americano criou a **ARPA/DARPA**. Em 29 de outubro de 1969, nasceu a **ARPANET**, a primeira rede de computadores em pacotes, interligando inicialmente 4 nós (UCLA, Stanford, UCSB e Utah).


* **Do NCP ao TCP/IP**:
* O primeiro protocolo usado foi o **NCP** (*Network Control Protocol*), mas ele travava a comunicação quando uma transferência estava em andamento, permitindo pouca simultaneidade.


* Em 1972, **Robert (Bob) Kahn** desenvolveu o protocolo **TCP** (fatiamento e controle de pacotes).


* **Vinton (Vint) Cerf** desenvolveu o protocolo **IP** (endereçamento dos pontos na rede). A união **TCP/IP** tornou-se o padrão universal de comunicação até hoje.




* **A Criação da WWW e das Tecnologias Web**:
* Em 1989/1990, no CERN, **Tim Berners-Lee** (com ajuda de Robert Cailliau) criou a **World Wide Web (WWW)**.


* Tim Berners-Lee é responsável por uma tríade fundamental para a Web:


1. **HTTP**: Protocolo de transferência de hipertexto.


2. **HTML**: Linguagem de marcação de páginas.


3. **Navegador/Editor (WorldWideWeb)**: O primeiro software para visualizar páginas web.




* Ele também fundou o **W3C** (*World Wide Web Consortium*), órgão que padroniza as normas da Web.




* **Chegada da Internet no Brasil**:
* As primeiras conexões acadêmicas ocorreram em **1989** entre o LNCC (Laboratório Nacional de Computação Científica) e a Universidade de Maryland (EUA). O registro de domínios `.br` foi estruturado sob responsabilidade da FAPESP.





---

**As Eras da Web (1.0, 2.0 e 3.0)**

A evolução da Web não é apenas tecnológica, mas principalmente comportamental de como os usuários interagem com a informação:

1. **Web 1.0 (Web da Informação / Estática)**:


* *Período*: ~1990 a 2000.


* *Características*: Páginas estáticas em HTML simples, comunicação unidirecional (apenas leitura). O usuário consumia o conteúdo sem produzir interações complexas.




2. **Web 2.0 (Web Colaborativa / Social)**:


* *Período*: ~2000 a 2010.


* *Características*: Foco na interatividade, leitura e escrita, redes sociais, blogs, fóruns e conteúdo gerado pelo próprio usuário (UGC). Termo popularizado por Tom O'Reilly.




3. **Web 3.0 (Web Semântica e Inteligente)**:


* *Período*: ~2010 até o presente.


* *Características*: Dados conectados e interpretáveis por máquinas (Web Semântica), uso de Inteligência Artificial, Machine Learning, personalização de experiências, aplicações descentralizadas (Blockchain) e IoT.





---

## Serviços Web e Arquitetura de Comunicação

Os **Web Services** são soluções que permitem a interoperabilidade: a comunicação entre sistemas diferentes construídos em linguagens distintas.

* **API (Application Programming Interface)**: Interface que funciona como intermediária, permitindo que dois softwares troquem dados de forma segura e padronizada.


* **HTTP (Hypertext Transfer Protocol)**: Protocolo da camada de aplicação do modelo cliente-servidor usado para transferência de dados na Web.


* **URI vs. URL**:
* **URI (Uniform Resource Identifier)**: Identificador genérico que nomeia ou localiza um recurso na rede.


* **URL (Uniform Resource Locator)**: Um tipo específico de URI que informa o endereço exato e o protocolo de acesso a um recurso (ex: `[https://site.com/pagina.html](https://site.com/pagina.html)`).




* **Formatos de Troca de Dados**:
* **XML (Extensible Markup Language)**: Linguagem de marcação baseada em tags personalizadas, estruturada e autocontida.


* **JSON (JavaScript Object Notation)**: Formato leve de representação de dados em pares `chave: valor`, nativo da estrutura de objetos do JavaScript e amplamente usado em APIs modernas.




* **Estilos e Protocolos de Integração**:
* **RPC (Remote Procedure Call)**: Permite que um programa execute um procedimento/função em um computador remoto.


* **SOAP (Simple Object Access Protocol)**: Protocolo rígido de mensagens baseado em XML e HTTP.


* **REST (Representational State Transfer)**: Estilo arquitetural flexível que utiliza os métodos nativos do HTTP (GET, POST, PUT, DELETE) para manipulação de recursos, sendo muito utilizado junto com JSON.





---

## Classificação dos Websites

Os sites são categorizados de acordo com seu objetivo e estrutura principal:

* **Portais Web**: Agrupam conteúdos heterogêneos de diversas fontes em um só lugar (ex: G1, UOL).


* **Buscadores**: Ferramentas focadas na indexação e pesquisa de conteúdo por palavras-chave (ex: Google, Bing).


* **Sites Corporativos**: Paginas institucionais que mostram a história, serviços e contatos de uma empresa.


* **Sites Educativos**: Plataformas focadas no ensino e EAD (ex: portais escolares, plataformas de cursos).


* **Redes Sociais**: Focados na conexão interpessoal e compartilhamento de mídia.


* **Blogs**: Publicações cronológicas de artigos e opiniões.


* **Sites da Imprensa**: Versões digitais de jornais e revistas com atualizações em tempo real.


* **Sites Bancários**: Plataformas de serviços financeiros com camadas reforçadas de segurança.


* **E-commerce**: Lojas virtuais voltadas para a compra e venda de produtos/serviços.


* **Aplicativos Web (Web Apps / SaaS)**: Softwares executados diretamente no navegador sem necessidade de instalação local (ex: Google Docs, Canva).


* **Sites Multimídia**: Focados no consumo de áudio e vídeo em fluxo contínuo ou sob demanda (ex: YouTube, Spotify).



---

### Código / Exemplos Práticos

**Comparativo de Estruturas: XML vs. JSON**

Para entender como dados são transmitidos entre cliente e servidor, vejamos como a mesma informação de um aluno é representada nos dois formatos principais:

**Exemplo em XML**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<aluno>
    <id>101</id>
    <nome>Bruss Loza</nome>
    <curso>Técnico em Informática</curso>
    <ativo>true</ativo>
</aluno>

```

**Exemplo em JSON**

```json
{
  "id": 101,
  "nome": "Bruss Loza",
  "curso": "Técnico em Informática",
  "ativo": true
}

```

---

**Desmontando o Código e Estruturas**

**Desmontando a Estrutura de uma URL**

Uma URL completa pode ser fatiada nas seguintes partes:

`[https://www.exemplo.com.br:443/cursos/aula?id=15#conceito](https://www.exemplo.com.br:443/cursos/aula?id=15#conceito)`

1. `https://` → **Protocolo**: Especifica a regra de comunicação segura (*HTTP + SSL/TLS*).
2. `[www.exemplo.com](https://www.exemplo.com).br` → **Domínio / Host**: O nome amigável mapeado para o endereço IP do servidor.
3. `:443` → **Porta**: A porta de comunicação do servidor (443 é a padrão do HTTPS; 80 é a do HTTP).
4. `/cursos/aula` → **Caminho (Path)**: Indica o recurso ou pasta dentro do servidor.
5. `?id=15` → **Query String**: Parâmetros de busca passados no formato `chave=valor`.
6. `#conceito` → **Âncora (Fragment)**: Aponta para uma seção específica dentro da própria página.

**Análise Comparativa XML vs. JSON**

* No **XML**, cada dado precisa de uma tag de abertura (`<nome>`) e uma de fechamento (`</nome>`), gerando um arquivo mais pesado e verboso.


* No **JSON**, a estrutura utiliza chaves `{}` e o padrão `"chave": valor`, resultando em uma sintaxe mais limpa, mais rápida para transmitir na rede e fácil de ler via JavaScript.



---

**Passo a Passo: O Ciclo de uma Requisição Web (Cliente-Servidor)**

Quando um usuário digita uma URL no navegador e pressiona `Enter`, ocorre a seguinte sequência de eventos:

1. **Resolução de Nome (DNS)**: O navegador solicita ao servidor DNS que converta o endereço de texto (ex: `google.com`) no endereço IP numérico do servidor de hospedagem.
2. **Estabelecimento de Conexão (TCP/IP)**: É aberta uma conexão de rede segura entre o computador do cliente e o servidor de destino através do protocolo TCP/IP.


3. **Requisição HTTP (Request)**: O navegador envia uma mensagem HTTP (método `GET`) solicitando o arquivo da página.


4. **Processamento no Servidor**: O servidor processa a solicitação, busca os arquivos no banco de dados ou no disco local e prepara a resposta.
5. **Resposta HTTP (Response)**: O servidor envia uma resposta com um código de status (ex: `200 OK`) acompanhada dos dados em HTML, CSS, JavaScript ou JSON.


6. **Renderização no Navegador**: O navegador lê os arquivos recebidos, interpreta a marcação HTML, aplica os estilos CSS, executa os scripts JavaScript e desenha a interface na tela para o usuário.



---

## Tabelas Comparativas

**Tabela 1: Evolução da Web**

| Era | Nome Principal | Foco da Interação | Tecnologias Chave |
| --- | --- | --- | --- |
| **Web 1.0**<br> | Web da Informação | Leitura (Estática) | HTML Simples, Portais estáticos |
| **Web 2.0**<br> | Web Colaborativa | Leitura e Escrita (Interativa) | AJAX, Redes Sociais, Blogs, SaaS |
| **Web 3.0**<br> | Web Semântica / Inteligente | Dados interligados e IA | Machine Learning, Ontologias, Blockchain, IoT |

**Tabela 2: Formatos de Troca de Dados (XML vs. JSON)**

| Característica | XML| JSON |
| --- | --- | --- |
| **Sintaxe** | Baseada em tags (`<tag>`) | Baseada em pares `chave: valor`<br> |
| **Peso / Tamanho** | Mais pesado / verboso | Mais leve e compacto |
| **Leitura por JS** | Requer parse de documento DOM | Nativo do JavaScript (`JSON.parse()`) |
| **Uso Principal** | Sistemas legados, SOAP, NFe | APIs RESTful modernas, aplicações Web/Mobile |

**Tabela 3: SOAP vs. REST**

| Padrão | Tipo | Formato de Dados | Complexidade |
| --- | --- | --- | --- |
| **SOAP**<br> | Protocolo rígido | Apenas XML | Alta (Contratos estritos) |
| **REST**<br> | Estilo Arquitetural | JSON (preferencial), XML, HTML, Texto | Baixa / Flexível |

---

## Erros Comuns e Cuidados

1. **Classificar HTML como linguagem de programação**:
* ❌ *Incorreto*: "Criei uma lógica de decisão usando a linguagem de programação HTML."
* ✔️ *Correto*: "Estruturei os elementos do meu formulário utilizando a linguagem de marcação HTML."


2. **Confundir a criação da Internet com a criação da Web**:
* ❌ *Incorreto*: "Tim Berners-Lee criou a Internet durante a Guerra Fria em 1969."
* ✔️ *Correto*: "A Internet (infraestrutura física) nasceu com a ARPANET no contexto da Guerra Fria (1969). Tim Berners-Lee criou a World Wide Web (WWW) em 1989 no CERN."




3. **Tratar URI e URL como conceitos opostos**:
* Entendi que toda URL é uma URI, pois a URL é apenas uma das formas existentes de identificar um recurso através de sua localização na rede.

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**O Papel dos Servidores Web e Portas Padrão**

Quando desenvolvemos páginas web, elas são armazenadas em **Servidores Web** (como Apache, Nginx ou IIS). Esses servidores rodam processos escutando portas de rede específicas:

* **Porta 80**: Utilizada para tráfego web não criptografado via **HTTP**.
* **Porta 443**: Utilizada para tráfego seguro criptografado via **HTTPS** (*HTTP + TLS/SSL*).

**O Padrão W3C**

Seguir as diretrizes do **W3C** garante que o código HTML/CSS funcione de forma consistente em diferentes navegadores (Chrome, Firefox, Safari, Edge) e atenda a critérios universais de **Acessibilidade Web (WCAG)**.

---

## Guia Rápido de Memorização

* **TCP/IP**: Base de conexões de toda a Internet (TCP fatiou, IP endereçou).


* **Tríade do Tim Berners-Lee**: HTTP (transporte), HTML (estrutura), WWW (o ecossistema).


* **Web 1.0**: Leitura (Estática).


* **Web 2.0**: Leitura + Escrita (Social/Interativa).


* **Web 3.0**: Semântica + Dados Conectados + IA.


* **API**: A ponte de comunicação entre sistemas.


* **JSON**: Formato leve de dados em pares `chave: valor`.


* **URL**: O endereço completo de localização de um recurso na Web.



---

**Resumo Relâmpago**

1. A Internet é a infraestrutura física de rede global; a Web (WWW) é o sistema de hipertextos que trafega sobre ela.

2. A ARPANET surgiu em 1969 na Guerra Fria e originou a Internet com o protocolo TCP/IP criado por Bob Kahn e Vint Cerf.

3. Tim Berners-Lee criou a World Wide Web (WWW), o protocolo HTTP, a linguagem HTML e o primeiro navegador em 1989-1990.

4. HTML é uma linguagem de marcação estrutural de texto e conteúdo, não uma linguagem de programação.

5. A Web 1.0 era focada apenas em leitura com páginas estáticas em HTML.

6. A Web 2.0 trouxe dinamismo, redes sociais e produção colaborativa de conteúdo pelos próprios usuários.

7. A Web 3.0 integra Web Semântica, inteligência artificial, dados estruturados e descentralização.

8. APIs permitem a comunicação entre aplicações diferentes, utilizando formatos de troca de dados como XML e JSON.

9. Uma URL é o localizador exato de um recurso na web, composto por protocolo, domínio, porta, caminho e parâmetros.

10. REST é o estilo arquitetural moderno mais usado em web services, preferindo conexões HTTP e payloads leves em JSON.

---

# Introdução ao HTML: Estrutura Básica, Elementos Semânticos, Listas, Imagens e Navegação

---

**Visão Geral**

Nesta aula, dei meus primeiros passos práticos na criação de páginas web e entendi a estrutura fundamental do **HTML** (*HyperText Markup Language*). Compreendi que o HTML é uma **linguagem de marcação** responsável pela estrutura e organização dos conteúdos na Web, servindo como o esqueleto de qualquer site.

Para fixar a estrutura, entendi duas analogias muito úteis:

1. **Analogia do Corpo Humano**:
* `<html>`: O corpo inteiro (o organismo da página).
* `<head>`: A **cabeça**. Contém as configurações, metadados, título da guia e instruções que o navegador lê, mas que não aparecem diretamente na área visível do site.
* `<body>`: O **corpo** visível. Onde ficam todos os textos, imagens, títulos, listas, botões e elementos com os quais o usuário interage.


* `<footer>`: O **pé** (rodapé). Fica na parte inferior do corpo e guarda informações de direitos autorais, contatos ou créditos.


2. **Analogia da Casa** (conforme vimos na introdução):


* **HTML** é a **estrutura bruta** da casa (paredes, portas, janelas e teto).


* **CSS** é a **decoração** (cores de tinta, pisos, móveis e acabamento).


* **JavaScript** é a **funcionalidade** (fiação elétrica, lâmpadas, portão automático e sensores).





As **tags** (etiquetas) são os comandos envolvidos por sinais de menor `<` e maior `>`. Elas dizem ao navegador como apresentar e interpretar cada pedaço do documento.

---

**Entendendo o Conceito**

**O que são Tags e Atributos?**

* **Conceito simples**: As tags funcionam como etiquetas demarcadoras. Elas avisam o navegador onde um elemento começa e onde ele termina.
* **Definição técnica**: Um elemento HTML é composto por uma **tag de abertura** (`<tag>`), o conteúdo interno, e uma **tag de fechamento** (`</tag>`). Alguns elementos possuem **atributos**, que são parâmetros adicionais colocados na tag de abertura no formato `nome="valor"`, fornecendo instruções extras ao navegador.
* **Analogia**: Pense em etiquetar caixas em uma mudança. Quando coloco uma etiqueta dizendo `"Livros de TI"`, a pessoa que está carregando sabe exatamente o tipo de conteúdo dentro daquela caixa e como deve manuseá-la.

```html
<p class="introducao">Este é o conteúdo do parágrafo.</p>
│       │                 │                          │
│       │                 └─ Conteúdo visível        └─ Tag de fechamento
│       └─ Atributo e valor
└─ Tag de abertura

```

---

**Conceitos Fundamentais**

## Declaração e Estrutura Principal

* `<!DOCTYPE html>`: Avisa ao navegador que o documento utiliza o padrão **HTML5** moderno.
* `<html>`: Tag raiz que envolve todo o documento HTML.
* `<head>`: Agrupa informações técnicas (metadados, título da guia e links para arquivos de estilo).
* `<title>`: Define o título que aparece na aba/guia do navegador.
* `<body>`: Contém todo o conteúdo visível para o usuário.



## Hierarquia de Títulos (`<h1>` a `<h6>`)

Os cabeçalhos (*headings*) organizam a importância da informação na página:

* `<h1>`: Título principal (o mais importante). Deve existir idealmente apenas um `<h1>` por página para boa prática de SEO.
* `<h2>` a `<h6>`: Subtítulos e seções secundárias em ordem decrescente de importância.

## Elementos Semânticos de Bloco

A semântica ajuda os navegadores e motores de busca (como o Google) a entenderem o significado das partes da página:

* `<main>`: Delimita o conteúdo principal e único da página.
* `<section>`: Agrupa conteúdos relacionados em blocos temáticos.
* `<aside>`: Conteúdo de suporte ou lateral (menus laterais, avisos, links adicionais).
* `<nav>`: Agrupa links de navegação do site.
* `<footer>`: Rodapé da página ou de uma seção.

## Formatação de Texto, Listas e Mídia

* `<p>`: Define um parágrafo de texto.
* `<b>` e `<i>`: Aplicam negrito (*bold*) e itálico (*italic*) visualmente.
* `<img>`: Insere uma imagem na página (tag auto-fechável).
* Atributo `src`: Indica o caminho do arquivo de imagem.
* Atributo `alt`: Texto alternativo lido por leitores de tela para acessibilidade e exibido caso a imagem falhe.


* `<ul>` e `<ol>`: Criam listas **não ordenadas** (com marcadores) e **ordenadas** (numeradas), respectivamente. Cada item é inserido com a tag `<li>` (*list item*).
* `<a>`: Tag de âncora usada para criar **links** (para outras páginas ou para seções da própria página usando o atributo `href`).

---

### Código / Exemplos Práticos

Abaixo estão os quatro arquivos desenvolvidos na aula, com a sintaxe corrigida e padronizada.

**Arquivo 1: `primeiroarquivo.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Minha Primeira Página</title>
</head>
<body>
    <h1>Meu Site de Exemplo</h1>
    <p>Este é um parágrafo de introdução, explicando o propósito da página.</p>

    <h2>Seção 1: Sobre mim</h2>
    <p>Aqui você pode escrever informações pessoais, como hobbies e interesses.</p>

    <h3>Detalhes adicionais</h3>
    <p>Este parágrafo traz informações mais específicas, como experiências ou projetos.</p>

    <h2>Seção 2: Contato</h2>
    <p>Você pode incluir um e-mail ou telefone para contato.</p>

    <h2>Seção 3: Conclusão</h2>
    <p>Um resumo final ou mensagem de despedida para os visitantes.</p>

    <footer>
        <p>Conteúdo criado por mim!</p>
    </footer>
</body>
</html>

```

---

**Arquivo 2: `segundoarquivo.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Atividade 2 - História da Tecnologia</title>
</head>
<body>
    <main>
        <section>
            <h1>Introdução</h1>
            <p>A tecnologia é o uso do conhecimento para inventar novos <i>dispositivos</i> ou <i>ferramentas</i>. Ao longo da história, a tecnologia vem facilitando a nossa vida.</p>
        </section>

        <section>
            <h1>Tecnologia na Antiguidade</h1>
            <p>Ao aprender a dominar o fogo, os seres <b>humanos primitivos</b> se diferenciaram dos outros animais. Há cerca de 2 milhões de anos, começaram a usar pedras como armas e ferramentas, dando início ao período conhecido como Idade da Pedra. Nessa época, também aprenderam a fazer cerâmica usando barro.</p>
        </section>

        <section>
            <h1>A tecnologia na Idade Média</h1>
            <p>O período da história conhecido como <b>Idade Média</b> começou pouco antes do século VI d.C. e durou até perto do século XVI. Ao longo dessa época, as inovações surgiram em diferentes regiões - como a China, o Império Bizantino, a Pérsia, a Índia e os países muçulmanos.</p>
        </section>

        <section>
            <h1>Revolução Industrial</h1>
            <h2>Ferro, carvão e vapor</h2>
            <p>No início do <b>século XVIII</b>, dois inventores ingleses criaram as condições para o nascimento da Revolução Industrial, um período em que a produção das manufaturas teve um grande crescimento. Abraham Darby descobriu o coque, um tipo de carvão que produzia um ferro de melhor qualidade. Thomas Newcomen inventou uma bomba para drenar água das minas de carvão que era acionada por um motor a vapor.</p>
        </section>
    </main>
</body>
</html>

```

---

**Arquivo 3: `terceiroarquivo.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Receita de Bolo de Fubá</title>
</head>
<body>
    <h1>Receita</h1>
    <h2>Bolo de Fubá</h2>

    <p>
        <img src="bolinFUBA.jpg" alt="Fatia de bolo de fubá fofinho" width="100" height="100">
    </p>

    <h3 id="ingredientes">Ingredientes</h3>
    <ul>
        <li>3 ovos inteiros</li>
        <li>2 xícaras (chá) de açúcar</li>
        <li>2 xícaras (chá) de fubá</li>
        <li>3 colheres (sopa) de farinha de trigo</li>
        <li>1/2 copo (americano) de óleo</li>
        <li>1 copo (americano) de leite</li>
        <li>1 colher (sopa) de fermento em pó</li>
    </ul>

    <h3 id="mododepreparo">Modo de preparo</h3>
    <ol>
        <li>Bata todos os ingredientes no liquidificador até a massa ficar homogênea.</li>
        <li>Despeje em uma forma untada e polvilhada.</li>
        <li>Leve ao forno médio (180°C) por 40 minutos.</li>
    </ol>

    <footer>
        <p>Contato: (11) 99999-8888</p>
    </footer>
</body>
</html>

```

---

**Arquivo 4: `quartoarquivo.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Navegação e História da Tecnologia</title>
</head>
<body>
    <aside>
        <nav>
            <ul>
                <li><a href="#introducao">Introdução</a></li>
                <li><a href="#antiguidade">Tecnologia na Antiguidade</a></li>
                <li><a href="#industrial">Revolução Industrial</a></li>
                <li>
                    <a href="terceiroarquivo.html">Receita de Bolo de Fubá</a>
                    <ul>
                        <li><a href="terceiroarquivo.html#ingredientes">Ingredientes</a></li>
                        <li><a href="terceiroarquivo.html#mododepreparo">Modo de Preparo</a></li>
                    </ul>
                </li>
            </ul>
        </nav>
    </aside>

    <main>
        <section>
            <h1 id="introducao">Introdução</h1>
            <p>A tecnologia é o uso do conhecimento para inventar novos <i>dispositivos</i> ou <i>ferramentas</i>. Ao longo da história, a tecnologia vem facilitando a nossa vida.</p>
        </section>

        <section>
            <h1 id="antiguidade">Tecnologia na Antiguidade</h1>
            <p>Ao aprender a dominar o fogo, os seres <b>humanos primitivos</b> se diferenciaram dos outros animais. Há cerca de 2 milhões de anos, começaram a usar pedras como armas e ferramentas, dando início ao período conhecido como Idade da Pedra. Nessa época, também aprenderam a fazer cerâmica usando barro.</p>
        </section>

        <section>
            <h1 id="industrial">Revolução Industrial</h1>
            <h2>Ferro, carvão e vapor</h2>
            <p>No início do <b>século XVIII</b>, dois inventores ingleses criaram as condições para o nascimento da Revolução Industrial, um período em que a produção das manufaturas teve um grande crescimento. Abraham Darby descobriu o coque, um tipo de carvão que produzia um ferro de melhor qualidade. Thomas Newcomen inventou uma bomba para drenar água das minas de carvão que era acionada por um motor a vapor.</p>
        </section>
    </main>
</body>
</html>

```

---

**Desmontando o Código**

**Análise do `primeiroarquivo.html`**

* `<!DOCTYPE html>`: Define a versão moderna do HTML5.
* `<title>`: Fica dentro do `<head>`. Não é exibido no corpo da página, mas nomeia a aba da janela do navegador.
* `<h1>` até `<h3>`: Demonstram a hierarquia lógica dos títulos. O `<h1>` é o título geral da página, `<h2>` são os tópicos principais e `<h3>` são os subtopicos do `<h2>`.
* `<footer>`: Fica obrigatoriamente dentro da tag `<body>` para fechar a estrutura visível da página.

**Análise do `terceiroarquivo.html`**

* `<img src="bolinFUBA.jpg" alt="..." width="100" height="100">`:
* `src`: Aponta o nome do arquivo da imagem local na mesma pasta.
* `alt`: Descreve a imagem para leitores de tela e acessibilidade.
* `width` e `height`: Definem a largura e altura da imagem em pixels.


* `<ul>` vs `<ol>`: A lista de ingredientes usa `<ul>` porque a ordem não altera o resultado. A lista de modo de preparo usa `<ol>` porque os passos precisam seguir uma sequência cronológica exata.

**Análise do `quartoarquivo.html`**

* `<aside>` + `<nav>`: Estrutura o menu lateral de navegação semântica.
* `<a href="#introducao">`: Link **interno**. O `#` indica que o link deve rolar a tela até o elemento que possui `id="introducao"`.
* `<a href="terceiroarquivo.html#ingredientes">`: Link **misto**. Abre o arquivo `terceiroarquivo.html` e pula direto para o ponto com `id="ingredientes"`.

---

**Passo a Passo: Configuração do Ambiente no VS Code**

Para organizar os projetos no computador, segui as etapas abaixo:

1. **Criar a pasta do projeto**:
* Criei uma pasta chamada `projetos-html` em um local fácil de encontrar (como a Área de Trabalho ou Documentos).


2. **Abrir a pasta no Visual Studio Code**:
* Abri o VS Code, fui no menu superior em **File > Open Folder** (Arquivo > Abrir Pasta) e selecionei a pasta `projetos-html`.


3. **Criar os arquivos HTML**:
* No painel esquerdo (*Explorer*), cliquei no ícone de **New File** (Novo Arquivo) e criei sequencialmente: `primeiroarquivo.html`, `segundoarquivo.html`, `terceiroarquivo.html` e `quartoarquivo.html`.


4. **Adicionar a imagem da receita**:
* Baixei uma imagem de bolo de fubá, nomeei para `bolinFUBA.jpg` e salvei dentro da mesma pasta `projetos-html`.


5. **Executar no Navegador**:
* Dê dois cliques no arquivo `.html` dentro da pasta do computador ou utilize a extensão *Live Server* do VS Code para visualizar a página rodando no navegador.



---

## Tabelas Comparativas

**Tabela 1: Tags de Organização Semântica**

| Tag | Significado | Quando Usar? |
| --- | --- | --- |
| `<main>` | Conteúdo Principal | Apenas uma vez por página, envolvendo o assunto central. |
| `<section>` | Seção Temática | Para agrupar capítulos, blocos de assuntos ou módulos relacionados. |
| `<aside>` | Conteúdo Lateral / Suporte | Para menus laterais, painéis de links, avisos ou biografias do autor. |
| `<nav>` | Navegação | Para blocos de links principais de navegação do site. |
| `<footer>` | Rodapé | Na parte inferior do site para contatos, cópias e direitos autorais. |

**Tabela 2: Listas em HTML (`<ul>` vs `<ol>`)**

| Tipo de Lista | Tag Principal | Item da Lista | Marcador Padrão | Caso de Uso Típico |
| --- | --- | --- | --- | --- |
| **Não Ordenada** | `<ul>` | `<li>` | Bolinhas (*bullets*) | Ingredientes, categorias, características. |
| **Ordenada** | `<ol>` | `<li>` | Números (`1, 2, 3...`) | Passo a passo, receitas, tutorias, rankings. |

**Tabela 3: Formatação Estética vs. Semântica**

| Tag Estética (Antiga) | Tag Semântica (Moderna) | Resultado Visual | Diferença Técnica |
| --- | --- | --- | --- |
| `<b>` | `<strong>` | **Texto em negrito** | `<strong>` indica importância/urgência para leitores de tela. |
| `<i>` | `<em>` | *Texto em itálico* | `<em>` indica ênfase no significado da palavra. |

---

## Erros Comuns e Cuidados

1. **Escrever tags e atributos grudados**:
* ❌ *Incorreto*: `<imgsrc="bolo.jpg">` ou `<ahref="#menu">`
* ✔️ *Correto*: `<img src="bolo.jpg">` e `<a href="#menu">` (deve haver espaço entre a tag e o atributo).


2. **Colocar o `<footer>` fora do `<body>**`**:
* ❌ *Incorreto*: Posicionar a tag `<footer>` depois do fechamento de `</body>`.
* ✔️ *Correto*: Todo elemento visível ao usuário deve ficar dentro de `<body>...</body>`.


3. **Erros de digitação nas tags de fechamento**:
* ❌ *Incorreto*: `<./p>` ou `<p\>`
* ✔️ *Correto*: `</p>` (a barra é sempre para frente `/`).


4. **Não especificar o atributo `alt` em imagens**:
* Sem o atributo `alt`, leitores de tela para pessoas com deficiência visual não conseguirão descrever o que a imagem representa.


---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Caminhos Relativos vs. Caminhos Absolutos**

Ao inserir mídias ou criar links, compreendi como funcionam os caminhos:

* **Caminho Relativo**: Aponta para um arquivo dentro da própria estrutura do projeto.
* `src="bolinFUBA.jpg"` → Arquivo na mesma pasta.
* `src="imagens/bolinFUBA.jpg"` → Arquivo dentro da subpasta `imagens`.


* **Caminho Absoluto**: Aponta para um endereço completo na web.
* `src="[https://site.com/imagens/bolo.png](https://site.com/imagens/bolo.png)"`



**Acessibilidade (WCAG)**

Escrever HTML semântico com tags adequadas (`<main>`, `<nav>`, `<footer>`) e preencher o atributo `alt` em imagens não serve apenas para organização, mas permite que softwares leitores de tela naveguem pela página com facilidade.

---

## Guia Rápido de Memorização

* **Estrutura Base**: `<!DOCTYPE html>` → `<html>` → `<head>` (configurações) + `<body>` (conteúdo).


* **Título da Guia**: `<title>Título</title>` (fica dentro de `<head>`).
* **Títulos de Conteúdo**: `<h1>` (principal) até `<h6>` (menor).
* **Parágrafo**: `<p>Texto</p>`.
* **Imagem**: `<img src="caminho.jpg" alt="Descrição">`.
* **Lista sem Ordem**: `<ul>` com itens `<li>`.
* **Lista com Ordem**: `<ol>` com itens `<li>`.
* **Link Externo / Interno**: `<a href="destino">Texto</a>`.

---

**Resumo Relâmpago**

1. O HTML é a linguagem de marcação que define a estrutura bruta e o conteúdo de uma página web.
2. A analogia do corpo humano divide a página em `<html>` (corpo), `<head>` (cabeça), `<body>` (tronco visível) e `<footer>` (pé).
3. O comando `<!DOCTYPE html>` indica ao navegador que a página utiliza o padrão moderno HTML5.
4. As tags funcionam como etiquetas demarcadoras que envolvem o conteúdo com abertura `<tag>` e fechamento `</tag>`.
5. A hierarquia de títulos vai de `<h1>` (mais importante) até `<h6>` (subtítulo de menor peso).
6. Tags semânticas como `<main>`, `<section>`, `<aside>` e `<nav>` dão significado estrutural ao documento.
7. A tag `<img>` insere imagens usando o atributo `src` para o caminho e `alt` para a descrição acessível.
8. Listas não ordenadas usam `<ul>` (marcadores), enquanto listas ordenadas usam `<ol>` (números sequenciais).
9. A tag de âncora `<a>` utiliza o atributo `href` para criar links entre páginas ou seções com `id`.
10. O atributo `id` substituiu o uso obsoleto de `name` para mapear âncoras internas em HTML5.

---

# Mídias na Web: Áudio, Vídeo, Imagens Responsivas e Elementos Semânticos

---

**Visão Geral**

Nesta aula, aprendi como incorporar recursos de multimídia (áudio, vídeo e imagens avançadas) diretamente em páginas HTML5 de forma nativa.

Antes do HTML5, exibir áudio ou vídeo na Web exigia o uso de plugins externos e pesados (como o antigo Adobe Flash Player). Hoje, os navegadores modernos possuem players nativos e otimizados, acionados por tags simples como `<audio>` e `<video>`. Além disso, entendi como entregar imagens otimizadas para diferentes tamanhos de tela usando imagens responsivas (`srcset`) e como agrupar mídias com suas respectivas legendas usando as tags semânticas `<figure>` e `<figcaption>`.

---

**Entendendo o Conceito**

**O que são Mídias Nativas e Imagens Responsivas?**

* **Conceito simples**: São elementos que permitem rodar áudios e vídeos diretamente no site sem instalar nada, e exibir imagens leves em celulares e imagens de alta resolução em monitores grandes.
* **Definição técnica**: O HTML5 fornece elementos de mídia nativos (`<audio>` e `<video>`) que negociam com os codecs do navegador a reprodução de arquivos em formatos como MP3 e MP4. Para imagens, o atributo `srcset` permite ao navegador avaliar a densidade de pixels e a largura do dispositivo (*viewport*) para baixar automaticamente a versão de imagem mais adequada.

> **Analogia**:

Pense no atributo `srcset` como um cardápio de roupas por tamanho. Em vez de entregar uma camisa tamanho GG para todo mundo (o que deixaria alguém pequeno "sobrecarregado" de pano extra), o navegador olha o tamanho da pessoa (a tela) e escolhe exatamente a camisa P, M ou G que veste com perfeição, economizando pano (dados de internet).

---

# Conceitos Fundamentais

## Tag de Áudio (`<audio>`)

Cria um player de áudio na página.

* **Atributo `controls**`: Atributo booleano que exibe a interface com os botões de play, pause, controle de volume e barra de progresso.
* **Tag `<source>**`: Fica dentro da tag de mídia e define o caminho do arquivo (`src`) e seu tipo MIME (`type="audio/mpeg"` para MP3).
* **Conteúdo de Fallback (Reserva)**: Qualquer texto escrito dentro de `<audio>` que não seja uma tag `<source>` só será exibido se o navegador do usuário for antigo e não suportar HTML5.

## Tag de Vídeo (`<video>`)

Cria um player de vídeo embutido.

* **Atributos `width` e `height**`: Definem a largura e a altura do player na tela (em pixels).
* **Atributo `type**`: Especifica o formato (ex: `type="video/mp4"`).

## Imagens Semânticas (`<figure>` e `<figcaption>`)

* `<figure>`: Tag semântica usada para encapsular um conteúdo autônomo, como uma imagem, um gráfico ou uma ilustração.
* `<figcaption>`: Insere uma legenda explicativa diretamente associada à mídia contida dentro da `<figure>`.

## Imagens Responsivas com `srcset`

O atributo `srcset` permite listar várias versões de uma mesma imagem seguidas por um descritor de largura (medido em `w`, de *width*).

* `680w`: Avisa ao navegador que aquela imagem possui 680 pixels de largura real.
* O navegador lê a resolução da tela do usuário e decide sozinho qual arquivo baixar, economizando banda em conexões móveis.

---

### Código / Exemplos Práticos

Abaixo estão os três arquivos de mídia desenvolvidos na aula, devidamente estruturados e com erros de sintaxe corrigidos.

**Arquivo 1: `audio.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Tocador de Áudio Nativom HTML5</title>
</head>
<body>
    <h1>Exemplo de Reprodução de Áudio</h1>

    <audio controls>
        <source src="recursos/horse.mp3" type="audio/mpeg">
        Seu navegador não suporta o elemento de áudio.
    </audio>
</body>
</html>

```

---

**Arquivo 2: `imagens.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Imagens Semânticas e Responsivas</title>
</head>
<body>
    <h1>Galeria Responsiva</h1>

    <figure>
        <img src="recursos/pizza_sm.jpg" 
             alt="Pizza de tomates frescos com manjericão"
             srcset="recursos/pizza_sm.jpg 680w,
                     recursos/pizza_md.jpg 1280w,
                     recursos/pizza_lg.jpg 1920w"
             width="700" 
             height="500">
        <figcaption>Deliciosa pizza de tomates com manjericão.</figcaption>
    </figure>
</body>
</html>

```

---

**Arquivo 3: `video.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Tocador de Vídeo Native HTML5</title>
</head>
<body>
    <h1>Exemplo de Reprodução de Vídeo</h1>

    <video width="320" height="240" controls>
        <source src="recursos/movie.mp4" type="video/mp4">
        Seu navegador não suporta o elemento de vídeo.
    </video>
</body>
</html>

```

---

**Desmontando o Código**

**Análise do `audio.html`**

* `<audio controls>`: O atributo `controls` é essencial. Se for omitido, o áudio até poderá existir na página, mas ficará completamente invisível para o usuário, pois os botões de controle não serão desenhados.
* `<source src="recursos/horse.mp3" type="audio/mpeg">`: Usar a tag `<source>` é uma boa prática superior a colocar o `src` direto no `<audio>`, pois permite declarar múltiplos formatos (como MP3 e OGG) para garantir compatibilidade com qualquer navegador.

(*Análise do `imagens.html`**

* `<figure>` e `<figcaption>`: Agrupam a imagem e seu texto descritivo. Isso ajuda robôs de busca e leitores de tela a entenderem que aquele texto pertence especificamente àquela imagem.
* `srcset="recursos/pizza_sm.jpg 680w, ..."`: A letra `w` indica a largura física da imagem em pixels. Não confunda com a largura de exibição em tela (`width="700"`). O valor `680w` diz: *"Esta imagem possui 680 pixels de largura interna"*.

**Análise do `video.html`**

* `<video width="320" height="240" controls>`: Além dos controles visuais, definir `width` e `height` evita o problema de "salto de layout" (*Layout Shift*), reservando o espaço do vídeo na tela antes mesmo dele carregar.

---

**Passo a Passo: Organizando as Mídias no Projeto**

1. **Criar a estrutura de pastas**:
* Na raiz do projeto, crie a pasta de arquivos e crie uma subpasta chamada `recursos/` para armazenar todas as mídias.


2. **Adicionar os arquivos de mídia**:
* Salve o áudio `horse.mp3` em `recursos/`.
* Salve as três versões da imagem (`pizza_sm.jpg`, `pizza_md.jpg`, `pizza_lg.jpg`) na pasta `recursos/`.
* Salve o vídeo `movie.mp4` na pasta `recursos/`.


3. **Criar os documentos HTML**:
* Crie os arquivos `audio.html`, `imagens.html` e `video.html` na raiz da pasta principal (fora da pasta `recursos`).


4. **Validar os caminhos**:
* Certifique-se de referenciar os caminhos como `recursos/nome-do-arquivo.extensao` nos atributos `src` e `srcset`.

---

## Tabelas Comparativas

**Tabela 1: Tags de Mídia em HTML5**

| Tag | Função | Requer Fechamento? | Conteúdo Principal |
| --- | --- | --- | --- |
| `<audio>` | Player de áudio | Sim (`</audio>`) | Tags `<source>` e texto de reserva. |
| `<video>` | Player de vídeo | Sim (`</video>`) | Tags `<source>` e texto de reserva. |
| `<source>` | Especifica a fonte da mídia | Não (Auto-fechável) | Atributos `src` e `type`. |
| `<figure>` | Container semântico de mídia | Sim (`</figure>`) | Imagens (`<img>`), gráficos e `<figcaption>`. |
| `<figcaption>` | Legenda da mídia | Sim (`</figcaption>`) | Texto descritivo da imagem ou figura. |

**Tabela 2: Atributos de Player de Mídia (`<audio>` e `<video>`)**

| Atributo | Tipo | O que faz? |
| --- | --- | --- |
| `controls` | Booleano | Exibe a barra com botões de controle de mídia. |
| `autoplay` | Booleano | Inicia a reprodução automaticamente (bloqueado por padrão em navegadores modernos se houver áudio). |
| `loop` | Booleano | Reinicia a mídia em ciclo contínuo após terminar. |
| `muted` | Booleano | Inicia a mídia sem som (mudo). |
| `poster` | Texto | *(Exclusivo para vídeo)* Define uma imagem de capa antes do play. |

**Tabela 3: Formatos e MIME Types Comuns**

| Mídia | Extensão | Valor do atributo `type` |
| --- | --- | --- |
| **Áudio** | `.mp3` | `audio/mpeg` |
| **Áudio** | `.ogg` | `audio/ogg` |
| **Áudio** | `.wav` | `audio/wav` |
| **Vídeo** | `.mp4` | `video/mp4` |
| **Vídeo** | `.webm` | `video/webm` |

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Política de Reprodução Automática (*Autoplay Policy*)**

Navegadores modernos (como Chrome, Edge e Safari) **bloqueiam** a reprodução automática de áudios e vídeos que contêm som para não assustar o usuário.

* Se você precisar que um vídeo inicie automaticamente em segundo plano (como um banner), é obrigatório utilizar o atributo `muted` junto com `autoplay`:

```html
<video autoplay muted loop>
    <source src="recursos/banner.mp4" type="video/mp4">
</video>

```

**O Atributo `poster` para Vídeos**

É uma boa prática adicionar uma imagem de capa aos vídeos utilizando o atributo `poster`. Essa imagem é exibida enquanto o vídeo carrega ou antes do usuário clicar no play:

```html
<video controls poster="recursos/capa-video.jpg">
    <source src="recursos/movie.mp4" type="video/mp4">
</video>

```

---

## Guia Rápido de Memorização

* **Áudio com Controles**: `<audio controls><source src="som.mp3" type="audio/mpeg"></audio>`
* **Vídeo com Controles**: `<video width="320" height="240" controls><source src="video.mp4" type="video/mp4"></video>`
* **Imagem com Legenda**: `<figure><img src="foto.jpg" alt="..."><figcaption>Legenda</figcaption></figure>`
* **Imagem Responsiva**: `<img src="p.jpg" srcset="p.jpg 680w, g.jpg 1920w" alt="...">`

---

**Resumo Relâmpago**

1. O HTML5 trouxe suporte nativo para áudio e vídeo sem a necessidade de plugins ou extensões externas.
2. A tag `<audio>` cria um tocador de áudio e exige o atributo `controls` para exibir os botões na tela.
3. A tag `<video>` cria um player de vídeo, permitindo definir dimensões com `width` e `height`.
4. A tag `<source>` especifica o caminho do arquivo (`src`) e seu formato MIME (`type`).
5. Textos dentro de `<audio>` e `<video>` servem como fallback para navegadores antigos que não suportam HTML5.
6. A tag semântica `<figure>` agrupa imagens ou mídias com um propósito comum na página.
7. A tag `<figcaption>` define a legenda descritiva da mídia dentro de uma `<figure>`.
8. O atributo `srcset` permite disponibilizar múltiplos tamanhos de uma imagem usando descritores de largura (`w`).
9. O navegador escolhe automaticamente a melhor imagem do `srcset` com base na tela do usuário para economizar dados.
10. Vídeos com o atributo `autoplay` só rodam automaticamente nos navegadores se acompanhados do atributo `muted`.

---

# Tabelas em HTML e Introdução ao CSS (Estilos Internos e Externos)

---

**Visão Geral**

Nesta aula, avancei em dois pilares fundamentais do desenvolvimento web: a construção de **tabelas estruturadas** em HTML e os primeiros passos na estilização visual utilizando **CSS (Cascading Style Sheets)**.

Aprendi a criar tabelas completas organizadas semanticamente em cabeçalho (`<thead>`) e corpo (`<tbody>`), compreendendo o uso do atributo `rowspan` para mesclar linhas. Em seguida, entrei no universo do CSS, entendendo como separar a **estrutura** (HTML) do **design** (CSS). Explorei tanto a aplicação de estilos internos na tag `<style>` quanto a criação de arquivos de estilo externos (`index.css`), utilizando seletores avançados e pseudo-classes para criar uma lista de tarefas interativa sem precisar de JavaScript.

---

**Entendendo o Conceito**

## Tabelas e CSS

* **Tabela HTML**: É uma grade bidimensional usada para exibir dados estruturados em linhas e colunas.
* *Analogia*: Funciona como uma planilha do Excel incorporada na página.


* **CSS (Cascading Style Sheets)**: É a linguagem de estilos que define as cores, fontes, espaçamentos e layouts de uma página HTML.
* *Analogia*: Se o HTML é a maquete de gesso de uma casa, o CSS é a pintura, a iluminação e a decoração dos cômodos.



### Interação do CSS com o HTML

O CSS funciona com um sistema de **Regra e Seletor**:

1. **Seletor**: Aponta para qual elemento do HTML você quer aplicar a regra (ex: `h1`, `.destaque`, `input[type="checkbox"]`).
2. **Bloco de Declaração**: Define as propriedades e valores entre chaves `{}`.

```css
seletor {
    propriedade: valor;
}

```

---

**Conceitos Fundamentais**

## Estrutura de Tabelas em HTML

* `<table>`: Container principal da tabela.
* `<thead>`: Agrupa os títulos e o cabeçalho das colunas.
* `<tbody>`: Agrupa o conteúdo principal dos dados da tabela.
* `<tr>` (*Table Row*): Cria uma linha na tabela.
* `<th>` (*Table Header*): Célula de cabeçalho (texto centralizado e em negrito por padrão).
* `<td>` (*Table Data*): Célula comum de dados.
* `rowspan`: Atributo aplicado a uma célula (`<td>` ou `<th>`) para fazer com que ela se expanda e ocupe verticalmente múltiplas linhas.
* `colspan`: Atributo usado para expandir uma célula horizontalmente por múltiplas colunas.

## Formas de Incluir CSS na Página

1. **CSS Interno**: Escrito dentro da tag `<style>` dentro do `<head>` da própria página HTML. Ideal para testes rápidos ou páginas únicas.
2. **CSS Externo**: Escrito em um arquivo separado `.css` (ex: `index.css`) e vinculado ao HTML através da tag `<link rel="stylesheet" href="index.css">` no `<head>`. É o padrão profissional da indústria.

## Seletores e Pseudo-classes Utilizados

* **Seletor Universal (`*`)**: Seleciona absolutamente todos os elementos da página.
* **Seletor de Classe (`.nome-da-classe`)**: Aplica estilos a qualquer elemento que possua o atributo `class="nome-da-classe"`.
* **Pseudo-elemento `::marker**`: Estiliza diretamente os marcadores visuais (números ou bolinhas) de listas `<li>`.
* **Pseudo-classe `:checked**`: Aplica estilos a elementos de formulário (como checkboxes) quando eles estão marcados pelo usuário.
* **Combinador de Símbolo Mais (`+`)**: Seleciona o elemento irmão diretamente adjacente ao elemento da esquerda (`input:checked + p`).
* **Combinador de Sinal de Maior (`>`)**: Seleciona apenas os filhos diretos do elemento pai (`li > p`).
* **Regra `!important**`: Força uma propriedade CSS a ter prioridade máxima, ignorando regras de especificidade anteriores.

---

### Código / Exemplos Práticos

**Arquivo 1: `quintoarquivo.html` (Tabela com Mesclagem)**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Atividade 5 - Tabela de Músicas</title>
</head>
<body>
    <h1>Tabela de Músicas e Artistas</h1>

    <table border="1">
        <thead>
            <tr>
                <th>Artista</th>
                <th>Imagem</th>
                <th>Título</th>
                <th>Vídeo</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Red Hot Chili Peppers</td>
                <td><img src="recursos/rock_a.jpeg" alt="Red Hot Chili Peppers"></td>
                <td>Dark Necessities</td>
                <td><a href="https://www.youtube.com/watch?v=Q0oIoR9mLwc" target="_blank">Ouça agora</a></td>
            </tr>
            <tr>
                <td rowspan="3">Alanis Morissette</td>
                <td rowspan="3"><img src="recursos/rock_b.jpeg" alt="Alanis Morissette"></td>
                <td>You Oughta Know</td>
                <td><a href="https://www.youtube.com/watch?v=NPcyTyilmYY" target="_blank">Ouça agora</a></td>
            </tr>
            <tr>
                <td>Ironic (Clipe Oficial)</td>
                <td><a href="https://www.youtube.com/watch?v=Jne9t8sHpUc" target="_blank">Ouça agora</a></td>
            </tr>
            <tr>
                <td>Ironic (Ao Vivo)</td>
                <td><a href="https://www.youtube.com/watch?v=5w6lAUzZoh0" target="_blank">Ouça agora</a></td>
            </tr>
            <tr>
                <td>Supercombo</td>
                <td><img src="recursos/rock_c.jpeg" alt="Banda Supercombo"></td>
                <td>Piloto Automático</td>
                <td><a href="https://www.youtube.com/watch?v=YW4-V0xQkTg" target="_blank">Ouça agora</a></td>
            </tr>
        </tbody>
    </table>
</body>
</html>

```

---

**Arquivo 2: `basico.html` (Primeiros Passos com CSS Interno)**

*(Nota: Ajustado o nome do arquivo para sem acento `basico.html` para seguir as melhores práticas do ecossistema web)*.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Atividade HTML e CSS - Estilo Interno</title>
    <style>
        /* Bloco de CSS Interno */

        /* Definindo a classe CSS 'destaque' */
        .destaque {
            color: #b73011;
            font-family: Arial, Helvetica, sans-serif;
        }
    </style>
</head>
<body>
    <p>Parágrafo sem estilo.</p>
    <p class="destaque">Parágrafo com estilo personalizado aplicado via classe CSS.</p>
</body>
</html>

```

---

**Arquivo 3: `receitadebolo.html` (Integração com CSS Externo)**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Receita de Bolo de Fubá Interativa</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    <h1>Receita</h1>
    <h2>Bolo de Fubá</h2>

    <h3>Ingredientes</h3>
    <ul style="list-style: none;">
        <li>
            <input type="checkbox">
            <p>3 ovos inteiros</p>
        </li>
        <li>
            <input type="checkbox">
            <p>2 xícaras (chá) de açúcar</p>
        </li>
        <li>
            <input type="checkbox">
            <p>3 colheres (sopa) de farinha de trigo</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1/2 copo (americano) de óleo</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1 copo (americano) de leite</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1 colher (sopa) de fermento em pó</p>
        </li>
    </ul>

    <h3>Modo de Preparo</h3>
    <ol>
        <li>
            <input type="checkbox">
            <p>Em um liquidificador, adicione os ovos, o açúcar, o fubá, a farinha de trigo, o óleo, o leite e o fermento em pó, depois bata até a massa ficar lisa e homogênea.</p>
        </li>
        <li>
            <input type="checkbox">
            <p>Despeje a massa em uma forma untada e polvilhada.</p>
        </li>
        <li style="color: red;">
            <input type="checkbox">
            <p>Leve para assar em forno médio (180ºC) preaquecido por 40 minutos.</p>
        </li>
    </ol>
</body>
</html>

```

---

**Arquivo 4: `index.css` (Estilos Externos)**

```css
/* Aplicar a mesma família de fontes para todos os elementos da página */
* {
    font-family: sans-serif;
}

/* Estiliza os títulos principais e secundários */
h1 {
    color: #12787c;
}

h3 {
    color: #1a6868;
}

/* Customiza os marcadores de lista numerada */
li::marker {
    color: #1a6868;
    font-weight: bold;
    font-style: italic;
}

/* Define o espaçamento entre linhas da lista */
li {
    line-height: 30px;
}

/* Força os elementos input e p a ficarem lado a lado na mesma linha */
li > input[type="checkbox"], 
li > p {
    display: inline;
}

/* Força a cor do texto dos parágrafos dentro de li a ser preta */
li > p {
    color: black !important;
}

/* EFEITO INTERATIVO: 
   Quando o checkbox estiver marcado (:checked), 
   o parágrafo <p> que vem logo em seguida (+) recebe um risco de 'concluído' */
input[type="checkbox"]:checked + p {
    text-decoration: line-through;
}

```

---

**Desmontando o Código**

**Análise de `quintoarquivo.html` (Mesclagem com `rowspan`)**

* `<td rowspan="3">Alanis Morissette</td>`: O atributo `rowspan="3"` manda essa célula se estender verticalmente por **3 linhas**. Por causa disso, nas duas linhas seguintes (`<tr>`), **não** criamos as células da artista nem da imagem, pois o espaço delas já está sendo ocupado por este `rowspan`.

**Análise de `basico.html` (Sintaxe CSS Interna)**

* `.destaque`: O ponto `.` antes do nome indica que se trata de uma **Classe CSS**. Qualquer elemento do HTML com `class="destaque"` herdará o texto na cor `#b73011` e a fonte Arial.

**Análise do Conjunto `receitadebolo.html` + `index.css`**

* `<link rel="stylesheet" href="index.css">`: Faz a ponte de ligação entre o arquivo de marcação HTML e o arquivo de estilos CSS.
* `display: inline;`: Por padrão, a tag `<p>` é um elemento de bloco (*block element*), ocupando 100% da largura e empurrando o próximo elemento para a linha de baixo. Ao alterar para `display: inline`, o texto do parágrafo fica na mesma linha do botão checkbox.
* `input[type="checkbox"]:checked + p`:
* `input[type="checkbox"]`: Seleciona apenas os inputs do tipo caixa de seleção.
* `:checked`: Aplica a regra somente quando o usuário clica e marca a caixa.
* `+ p`: O símbolo `+` (seletor irmão adjacente) pega o parágrafo `<p>` que vem exatamente após a caixa marcada e aplica `text-decoration: line-through;` (efeito tachado/riscado).

---

**Passo a Passo**

**Como Construir uma Tabela com Células Mescladas (`rowspan`)**

1. **Definir a estrutura padrão**: Abra a tag `<table>`, insira o `<thead>` para os títulos das colunas e o `<tbody>` para as informações.
2. **Identificar a repetição**: Perceba se haverá dados repetidos nas linhas consecutivas (ex: o mesmo nome do artista para 3 músicas).
3. **Adicionar o atributo `rowspan` na primeira ocorrência**: Na primeira linha (`<tr>`) onde o dado aparece, adicione `rowspan="X"` na célula `<td>`, substituindo `X` pela quantidade de linhas atingidas.
4. **Remover as células excedentes nas linhas abaixo**: Nas linhas seguintes que foram cobertas pelo `rowspan`, simplesmente **omita** as tags `<td>` daquela posição para evitar que a tabela fique desalinhada.

---

## Tabelas Comparativas

**Tabela 1: Tags de Estruturação de Tabelas HTML**

| Tag | Nome | Função | Estilo Padrão no Navegador |
| --- | --- | --- | --- |
| `<table>` | Tabela | Container da grade | Bloco com margens padrão. |
| `<thead>` | Cabeçalho | Envolve as linhas de cabeçalho | Nenhum visual imediato (semântica). |
| `<tbody>` | Corpo | Envolve o conteúdo dos dados | Nenhum visual imediato (semântica). |
| `<tr>` | Linha (*Row*) | Define uma linha de células | Organiza elementos em fila horizontal. |
| `<th>` | Célula Cabeçalho | Identifica a coluna | Texto **negrito** e **centralizado**. |
| `<td>` | Célula de Dado | Insere a informação | Texto normal alinhado à esquerda. |

**Tabela 2: Formas de Aplicação de CSS**

| Método | Como é feito? | Vantagens | Desvantagens |
| --- | --- | --- | --- |
| **Inline** | Atributo `style="..."` na tag HTML | Prático para testes rápidos e pontuais. | Polui o HTML e é difícil de manter. |
| **Interno** | Tag `<style>` no `<head>` | Não precisa de arquivo extra. | Vale apenas para aquela página específica. |
| **Externo** | Arquivo `.css` separado via `<link>` | **Padrão de mercado**. Reutilizável em todo o site. | Requer o carregamento de um arquivo a mais. |

**Tabela 3: Combinadores e Seletores CSS Utilizados**

| Seletor / Combinador | Exemplo | O que ele seleciona? |
| --- | --- | --- |
| **Seletor Universal** | `*` | Seleciona **todos** os elementos do documento. |
| **Seletor de Atributo** | `input[type="checkbox"]` | Seleciona os inputs especificamente do tipo checkbox. |
| **Filho Direto (`>`)** | `li > p` | Seleciona apenas o `<p>` que é filho imediato de `<li>`. |
| **Irmão Adjacente (`+`)** | `input:checked + p` | Seleciona o `<p>` posicionado **logo após** um checkbox marcado. |

---

## Erros Comuns e Cuidados

1. **Esquecer de abrir o `<body>` ao criar tabelas**:
* ❌ *Incorreto*: Inserir a tag `<table>` diretamente após o fechamento do `</head>`.
* ✔️ *Correto*: Toda tabela visível deve estar envolta na tag `<body>...</body>`.


2. **Escrever tags e atributos colados**:
* ❌ *Incorreto*: `<tdrowspan="3">`, `<inputtype="checkbox"/>`, `<ulstyle="...">`
* ✔️ *Correto*: `<td rowspan="3">`, `<input type="checkbox">`, `<ul style="...">`


3. **Não compensar o `rowspan` nas linhas seguintes**:
* Se colocar `rowspan="3"` em uma célula e não remover os `<td>` correspondentes das duas linhas de baixo, a tabela "quebrará" e ficará desalinhada com colunas sobrando.


4. **Uso de acentos e caracteres especiais em nomes de arquivos**:
* ❌ *Incorreto*: Salvar como `básico.html`.
* ✔️ *Correto*: Salvar como `basico.html` (evita falhas de links e incompatibilidade em servidores Linux).

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**O Perigo do `!important`**

No arquivo `index.css`, utilizamos `color: black !important;`. O `!important` força a regra a se sobressair sobre todas as outras. Em projetos profissionais, **evite abusar do `!important**`, pois ele quebra a cascata natural do CSS e torna a manutenção e sobrescrita de estilos extremamente difícil conforme o projeto cresce.

**Bordas em Tabelas via CSS**

No arquivo HTML utilizamos `border="1"`. Esse atributo visual é considerado **antigo/obsoleto no HTML5**. A forma moderna recomendada para adicionar bordas em tabelas é via CSS:

```css
table, th, td {
    border: 1px solid #ccc;
    border-collapse: collapse; /* Remove os espaços duplos entre as bordas das células */
}

```

---

## Guia Rápido de Memorização

* **Tabela Básica**: `<table>` → `<thead>` (`<tr>` + `<th>`) → `<tbody>` (`<tr>` + `<td>`).
* **Mesclar Linhas Verticalmente**: `<td rowspan="3">`.
* **Vincular Arquivo CSS Externo**: `<link rel="stylesheet" href="index.css">` (no `<head>`).
* **Seletor de Classe**: `.nome-classe { ... }`.
* **Efeito Riscado**: `text-decoration: line-through;`.
* **Colocar Elementos Lado a Lado**: `display: inline;`.

---

**Resumo Relâmpago**

1. Tabelas HTML organizam dados em linhas (`<tr>`) e colunas com cabeçalhos (`<th>`) e células (`<td>`).
2. As tags `<thead>` e `<tbody>` agrupam respectivamente o cabeçalho e os dados principais de uma tabela.
3. O atributo `rowspan` funde células na vertical, fazendo uma única célula ocupar múltiplas linhas.
4. CSS é a linguagem responsável por aplicar estilos visuais, layouts e cores às páginas HTML.
5. O CSS Interno é inserido na tag `<style>` dentro do `<head>`, enquanto o CSS Externo usa um arquivo `.css` separado.
6. A tag `<link rel="stylesheet" href="index.css">` conecta o arquivo HTML ao seu código CSS externo.
7. O seletor universal `*` aplica regras globais de estilo para todos os elementos da página.
8. A propriedade `display: inline` faz com que elementos de bloco (como `<p>`) fiquem na mesma linha de outros elementos.
9. A pseudo-classe `:checked` permite aplicar estilos CSS dinâmicos a checkboxes e radios marcados.
10. O combinador `+` permite estilizar um elemento irmão que vem imediatamente após outro selecionado.

---

# Layouts Responsivos com Flexbox, Containers e Galeria de Imagens

---

**Visão Geral**

Nesta aula, evolui a estrutura da página de receita de bolo adicionando elementos de **galeria visual** e aprendi a utilizar o modelo de layout **Flexbox** no CSS.

Entendi que, até então, o HTML organizava todos os elementos um abaixo do outro (comportamento padrão de elementos em bloco). Com a introdução da estrutura de **Container (Pai)** e **Box (Filhos)** combinada ao `display: flex`, consegui posicionar imagens e cartões lado a lado de forma totalmente alinhada, proporcional e elegante, sem a necessidade de usar técnicas antigas e gambiarras visuais.

---

**Entendendo o Conceito**

## CSS Flexbox

* **Conceito simples**: O Flexbox funciona como uma "caixa organizadora elástica". Quando colocamos itens dentro dela, ela calcula e ajusta o espaço entre eles automaticamente, permitindo alinhar coisas lado a lado com facilidade.
* **Definição técnica**: O **Flexbox (Flexible Box Layout Module)** é um modelo de layout unidimensional do CSS3 projetado para distribuir o espaço entre itens em uma interface e alinhar elementos em linhas ou colunas, lidando dinamicamente com o tamanho dos contêineres.
* **Analogia**: Pense em uma prateleira modular. Quando você coloca 3 quadros nessa prateleira e ativa o modo "flexível", a própria prateleira empurra os quadros para que eles fiquem com o mesmo espaço entre si e não fiquem amontoados no canto.

```
┌───────────────────────── CONTAINER (.container) ─────────────────────────┐
│                                                                           │
│  ┌──────────────┐          ┌──────────────┐          ┌──────────────┐     │
│  │  BOX (.box)  │   gap    │  BOX (.box)  │   gap    │  BOX (.box)  │     │
│  │   [Imagem 1] │  (10px)  │   [Imagem 2] │  (10px)  │   [Imagem 3] │     │
│  └──────────────┘          └──────────────┘          └──────────────┘     │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘

```

---

**Conceitos Fundamentais**

## A Relação Pai e Filho (Container e Item)

Para o Flexbox funcionar, é obrigatório entender essa hierarquia:

* **Elemento Pai (`.container`)**: É a div que envolve os itens. É nela que aplicamos o `display: flex`. Ela dita as regras do jogo (como os filhos vão se comportar, se vão ficar em linha, qual o espaçamento entre eles).
* **Elementos Filhos (`.box`)**: São os elementos diretamente dentro do pai. Eles obedecem às regras ditadas pelo pai e podem ter propriedades individuais (como ocupar o mesmo tamanho na tela).

**Novas Propriedades CSS Aprendidas**

* `background-color`: Define a cor de fundo de um elemento (ex: `bisque` no título e `lightblue` nas caixas).
* `display: flex`: Liga o "modo flexível" no elemento pai. Por padrão, organiza todos os filhos diretos em uma única linha horizontal.
* `gap`: Define o espaço/espaçamento entre os elementos filhos sem precisar usar margens individuais (`margin-right`).
* `justify-content`: Controla o alinhamento horizontal dos itens ao longo do eixo principal (ex: `flex-start` alinha todos no início à esquerda).
* `flex: 1`: Aplicado nos elementos filhos, faz com que todas as caixas cresçam de forma igualitária para preencher todo o espaço disponível no container.
* `padding`: Define o espaçamento interno entre a borda do container e o seu conteúdo.
* `text-align: center`: Centraliza o alinhamento de textos e elementos inline dentro da caixa.

---

### Código / Exemplos Práticos

Abaixo estão os arquivos do projeto completamente corrigidos e prontos para execução na pasta `nova`.

**Arquivo 1: `receitabolo.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Receita de Bolo de Fubá</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    <h1>Receita</h1>
    <h2>Bolo de Fubá</h2>

    <!-- Galeria de Imagens com Flexbox -->
    <!-- Classe Pai (Container) -->
    <div class="container">
        <!-- Classes Filhas (Box) -->
        <div class="box">
            <img src="bolo1.jpg" alt="Bolo de Cenoura" width="200">
        </div>
        <div class="box">
            <img src="bolo2.jpg" alt="Bolo com Morango" width="150">
        </div>
        <div class="box">
            <img src="bolo3.jpg" alt="Bolo de Brigadeiro" width="150">
        </div>
    </div>

    <h3>Ingredientes</h3>
    <ul style="list-style: none;">
        <li>
            <input type="checkbox">
            <p>3 ovos inteiros</p>
        </li>
        <li>
            <input type="checkbox">
            <p>2 xícaras (chá) de açúcar</p>
        </li>
        <li>
            <input type="checkbox">
            <p>3 colheres (sopa) de farinha de trigo</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1/2 copo (americano) de óleo</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1 copo (americano) de leite</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1 colher (sopa) de fermento em pó</p>
        </li>
    </ul>

    <h3>Modo de Preparo</h3>
    <ol>
        <li>
            <input type="checkbox">
            <p>Em um liquidificador, adicione os ovos, o açúcar, o fubá, a farinha de trigo, o óleo, o leite e o fermento em pó, depois bata até a massa ficar lisa e homogênea.</p>
        </li>
        <li>
            <input type="checkbox">
            <p>Despeje a massa em uma forma untada e polvilhada.</p>
        </li>
        <li style="color: red;">
            <input type="checkbox">
            <p>Leve para assar em forno médio (180ºC) preaquecido por 40 minutos.</p>
        </li>
    </ol>
</body>
</html>

```

---

**Arquivo 2: `index.css`**

```css
/* Aplicar a mesma fonte para todos os elementos da página */
* {
    font-family: sans-serif;
}

h1 {
    color: #12787c;
    background-color: bisque; /* Fundo suave para o título principal */
}

h3 {
    color: #1a6868;
}

/* Customização dos marcadores de lista numerada */
li::marker {
    color: #1a6868;
    font-weight: bold;
    font-style: italic;
}

li {
    line-height: 30px;
}

/* Efeito de tarefa concluída ao marcar o checkbox */
input[type="checkbox"]:checked + p {
    text-decoration: line-through;
}

/* Garante que o checkbox e o texto fiquem na mesma linha */
li > input[type="checkbox"],
li > p {
    display: inline;
}

/* Força os parágrafos da lista a manterem a cor preta */
li > p {
    color: black !important;
}

/* =================================================== */
/* CONFIGURAÇÕES DO FLEXBOX (GALERIA)                 */
/* =================================================== */

/* Elemento Pai */
.container {
    display: flex;             /* Ativa o modelo Flexbox no container */
    gap: 10px;                 /* Espaço fixo de 10px entre cada div filha */
    justify-content: flex-start; /* Alinha os itens no início (à esquerda) */
}

/* Divs Filhas */
.box {
    flex: 1;                   /* Distribui o espaço igualmente entre as caixas */
    background-color: lightblue;
    padding: 10px;             /* Espaçamento interno da caixa */
    text-align: center;        /* Centraliza o conteúdo (imagens/textos) */
    border: 1px solid #333;    /* Borda fina e escura ao redor */
    width: 100px;
    height: 150px;
}

/* Boa Prática Complementar: Ajusta imagens para não vazarem do box */
.box img {
    max-width: 100%;
    height: auto;
}

```

---

**Desmontando o Código**

**Análise da Estrutura HTML (`.container` e `.box`)**

* `<div class="container">`: Funciona como o envelope geral da galeria. Sem ele, não teríamos onde aplicar o `display: flex`.
* `<div class="box">`: São as 3 subdivisões individuais. Cada uma guarda uma imagem diferente (`bolo1.jpg`, `bolo2.jpg`, `bolo3.jpg`).

**Análise das Regras CSS de Flexbox**

* `display: flex;`:
* *O que faz*: Altera o contexto de renderização da `.container` de Bloco para Flex.
* *Por que está ali*: É a chave que ativa todos os recursos de alinhamento do Flexbox.
* *Se for removido*: As três caixas `.box` voltarão a se empilhar verticalmente, ocupando a tela toda de cima para baixo.


* `gap: 10px;`:
* *O que faz*: Aplica uma distância de 10px estritamente **entre** as caixas filhas.
* *Por que está ali*: Evita que as bordas das caixas colem umas nas outras.


* `flex: 1;`:
* *O que faz*: É um atalho para `flex-grow: 1`. Diz para o navegador que todas as caixas `.box` têm a mesma importância e devem expandir proporcionalmente para ocupar a largura da tela.


* `background-color: bisque;` no `h1`:
* *O que faz*: Preenche todo o retângulo de fundo do título `<h1>` com uma cor bege/creme clara.



---

**Passo a Passo: Montando a Galeria Flexbox no VS Code**

1. **Criar a pasta do projeto**:
* Crie uma pasta chamada `nova` no seu computador e abra-a dentro do Visual Studio Code (**File > Open Folder**).


2. **Adicionar as imagens**:
* Baixe ou insira 3 imagens de bolo na pasta `nova` e renomeie-as para `bolo1.jpg`, `bolo2.jpg` e `bolo3.jpg`.


3. **Criar os arquivos de código**:
* No VS Code, crie o arquivo `receitabolo.html` e o arquivo de estilos `index.css`.


4. **Vincular o CSS no HTML**:
* Certifique-se de incluir a tag `<link rel="stylesheet" href="index.css">` no `<head>` do arquivo `receitabolo.html`.


5. **Criar a estrutura do Flexbox**:
* No HTML, envolva as caixas de imagens dentro de `<div class="container">`.


6. **Escrever as regras Flexbox no CSS**:
* No `index.css`, aplique `display: flex` na `.container` e as propriedades de dimensionamento (`flex: 1`, `padding`, `border`) na `.box`.



---

## Tabelas Comparativas

**Tabela 1: Propriedades do Flex Container (Pai) vs. Flex Items (Filhos)**

| Onde se aplica? | Propriedade | Para que serve? | Exemplo no Código |
| --- | --- | --- | --- |
| **No Pai (`.container`)** | `display: flex` | Liga o modo flexível e coloca os filhos em linha. | `display: flex;` |
| **No Pai (`.container`)** | `gap` | Define o espaçamento entre as caixas filhas. | `gap: 10px;` |
| **No Pai (`.container`)** | `justify-content` | Alinha os filhos no eixo horizontal (início, centro, fim). | `justify-content: flex-start;` |
| **No Filho (`.box`)** | `flex` | Define a capacidade do item crescer e ocupar espaço. | `flex: 1;` |

**Tabela 2: Opções da Propriedade `justify-content`**

| Valor | Comportamento Visável |
| --- | --- |
| `flex-start` | Empurra todas as caixas para o **início** (esquerda). |
| `center` | Centraliza o grupo de caixas no **meio** da tela. |
| `flex-end` | Empurra todas as caixas para o **final** (direita). |
| `space-between` | Cola a primeira caixa na esquerda, a última na direita e divide o resto igualmente. |
| `space-around` | Distribui espaços iguais ao redor de cada caixa. |

---

## Erros Comuns e Cuidados

1. **Confundir o nome do arquivo CSS nas anotações**:
* ❌ *Incorreto*: Criar o código CSS dentro de um arquivo chamado `index.html`.
* ✔️ *Correto*: O código CSS deve ser salvo no arquivo `index.css` e chamado via tag `<link>` no HTML.


2. **Escrever tags e propriedades CSS grudadas**:
* ❌ *Incorreto*: `<divclass="container">`, `display:flex;`, `gap:10px;`
* ✔️ *Correto*: `<div class="container">`, `display: flex;`, `gap: 10px;` (sempre inclua espaços para manter o código legível).


3. **Aplicar `display: flex` no elemento errado**:
* Se colocar `display: flex` na `.box` (filha) em vez da `.container` (pai), o layout em colunas não funcionará como esperado.


4. **Imagens maiores que a caixa `.box**`:
* Se as imagens tiverem alta resolução, elas podem ultrapassar os limites da `.box`. A solução é adicionar `.box img { max-width: 100%; }` no CSS.

---

## Aprofundamento e Boas Práticas

**Responsividade com `flex-wrap`**

Por padrão, o Flexbox tenta espremer todos os itens em uma única linha (`flex-wrap: nowrap`). Em telas de celular muito pequenas, 3 caixas de `100px` podem ficar esmagadas.

Para resolver isso de forma profissional, adicionamos a propriedade `flex-wrap: wrap;` no container. Assim, se a tela for muito estreita, as caixas que não couberem pulam automaticamente para a linha de baixo:

```css
.container {
    display: flex;
    flex-wrap: wrap; /* Permite que os itens pulem de linha em telas pequenas */
    gap: 10px;
}

```

---

## Guia Rápido de Memorização

* **Ativar Flexbox no Pai**: `.container { display: flex; }`
* **Espaço entre Caixas**: `.container { gap: 10px; }`
* **Tamanho Igual para os Filhos**: `.box { flex: 1; }`
* **Cor de Fundo**: `background-color: bisque;`
* **Centralizar Texto na Caixa**: `text-align: center;`
* **Espaçamento Interno**: `padding: 10px;`

---

**Resumo Relâmpago**

1. O Flexbox é um modelo de layout unidimensional do CSS que facilita o alinhamento de elementos lado a lado.
2. O elemento pai (`.container`) recebe a regra `display: flex` para ativar o comportamento flexível nos seus filhos.
3. Elementos filhos (`.box`) posicionados dentro de um flex container ficam organizados em linha por padrão.
4. A propriedade `gap: 10px` define o espaçamento exclusivo entre os elementos filhos do container flex.
5. A propriedade `justify-content` alinha horizontalmente os itens dentro do container (ex: `flex-start`, `center`).
6. A regra `flex: 1` aplicada nos itens filhos faz com que todos dividam o espaço disponível igualmente.
7. O atributo `background-color` permite alterar a cor de fundo de cabeçalhos, divs e caixas da página.
8. A propriedade `padding` garante um espaçamento respirável entre as bordas da caixa e seu conteúdo interno.
9. Imagens dentro de caixas flexíveis devem ser limitadas para não estourarem as dimensões da div pai.
10. A vinculação correta do arquivo `index.css` via `<link>` permite estilizar a página sem poluir o código HTML.

---

# Formulários em HTML5: Campos de Entrada, Seleção, Validação e Estilização com Flexbox

**Visão Geral**

Nesta aula, aprendi a construir e estilizar **formulários interativos em HTML5**, compreendendo a estrutura necessária para coletar dados do usuário de maneira acessível e organizada.

Entendi que os formulários são a principal porta de entrada para a interação do usuário com o sistema (cadastros, logins, pesquisas e envios de informações). Além disso, explorei o funcionamento da **meta tag viewport** para garantir que a página seja responsiva em dispositivos móveis, e utilizei o **CSS Flexbox** para alinhar rótulos (`<label>`) e campos de entrada (`<input>`, `<select>`, `<textarea>`) de forma limpa e padronizada.

---

**Entendendo o Conceito**

## Formulário HTML e a Meta Viewport

* **Formulário HTML (`<form>`)**: É um contêiner que agrupa diferentes tipos de controles visuais (caixas de texto, botões de opção, listas suspensas) com o objetivo de capturar dados digitados pelo usuário e prepará-los para envio.
* **Meta Tag Viewport**: É uma instrução inserida no cabeçalho `<head>` da página que ajusta a área de exibição visível do site (*viewport*) ao tamanho real da tela do dispositivo utilizado (smartphone, tablet ou desktop).
* **Analogia**: Pense no formulário como uma **ficha de cadastro impressa em papel**. Cada `<label>` é a pergunta impressa, o `<input>` é a linha em branco para preenchimento, e a **meta viewport** garante que essa folha de papel seja ajustada perfeitamente ao tamanho da prancheta (a tela do celular) sem precisar dobrá-la para conseguir ler.

```
┌─────────────────────────────────────────────────────────┐
│              DOAÇÃO / ADOÇÃO DE PETS                    │
├─────────────────────────────────────────────────────────┤
│  Nome do doador:   [ Preencha com o nome completo     ] │  <- <input type="text">
│  Senha de acesso:  [ ••••••                           ] │  <- <input type="password">
│  E-mail:           [ Digite um e-mail válido          ] │  <- <input type="email">
│  Idade do Pet:     [ 12 ] meses                         │  <- <input type="number">
│  Vacinas:          [x] V8  [x] V10  [ ] Antirrábica     │  <- <input type="checkbox">
│  Castrado:         (•) Sim  ( ) Não                     │  <- <input type="radio">
│  Espécie:          [ Gato                           ▼ ] │  <- <select>
│                                                         │
│        [ ENVIAR FORMULÁRIO ]   [ LIMPAR FORMULÁRIO ]    │  <- <input type="submit/reset">
└─────────────────────────────────────────────────────────┘

```

---

**Conceitos Fundamentais**

## A Meta Tag Viewport

* `<meta name="viewport" content="width=device-width, initial-scale=1.0">`:
* `name="viewport"`: Avisa ao navegador que a regra se aplica à janela de visualização.
* `width=device-width`: Define que a largura do site deve se adaptar exatamente à largura física da tela do aparelho.
* `initial-scale=1.0`: Define o nível de zoom inicial como 100%, evitando renderizações encolhidas.



## Estrutura do Formulário e Rótulos Acessíveis

* `<form>`: Tag pai que envolve todos os campos.
* `<label for="ID_DO_CAMPO">`: Rotula um campo de entrada. O atributo `for` deve corresponder exatamente ao `id` do campo correspondente. Isso melhora a acessibilidade (leitores de tela) e permite que o usuário clique no texto do rótulo para ativar o campo.

## Tipos de Campos de Entrada (`<input>`)

* `type="text"`: Campo simples para texto de linha única.
* `type="password"`: Mascara os caracteres digitados por questões de privacidade.
* `type="email"`: Exige formato de e-mail válido (`usuario@dominio.com`) no momento do envio.
* `type="number"`: Aceita apenas números. Permite os atributos `min` (valor mínimo), `max` (valor máximo), `step` (intervalo de incremento) e `value` (valor padrão).
* `type="checkbox"`: Caixa de seleção de **múltipla escolha** (o usuário pode marcar zero, um ou vários itens).
* `type="radio"`: Botão de escolha **única** (exclusiva). Todos os botões de rádio do mesmo grupo devem possuir o mesmo atributo `name`.
* `type="submit"`: Botão que envia os dados do formulário.
* `type="reset"`: Botão que limpa todos os campos, retornando-os aos valores iniciais.

## Elementos Seletores e Caixas de Texto

* `<select>` e `<option>`: Cria uma caixa de seleção suspensa (*dropdown*).
* Atributo `multiple`: Permite selecionar mais de uma opção pressionando `Ctrl` ou `Shift`.
* Atributo `size`: Define quantas opções ficam visíveis na tela sem precisar abrir o menu.


* `<optgroup>`: Agrupa opções relacionadas sob um título descritivo dentro da lista.
* `<textarea>`: Caixa de texto de múltiplas linhas para mensagens longas ou observações.

---

### Código / Exemplos Práticos

Abaixo estão os arquivos do projeto com a sintaxe corrigida, validados e prontos para execução na pasta `formulario`.

**Arquivo 1: `formulario.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulário de Doação e Adoção de Pets</title>
    <link rel="stylesheet" href="form.css">
</head>
<body>

    <form>
        <h1>Doação/Adoção de Pets</h1>

        <div>
            <label for="nome">Nome do doador/tutor</label>
            <input type="text" id="nome" name="nome" placeholder="Preencha com o nome completo" required>
        </div>

        <div>
            <label for="pwd">Senha de acesso</label>
            <input type="password" id="pwd" name="pwd" placeholder="Senha com 6 dígitos" required>
        </div>

        <div>
            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" placeholder="Digite um e-mail válido" required>
        </div>

        <div>
            <label for="idade">Idade do Pet (Em meses)</label>
            <input type="number" id="idade" name="idade" min="0" max="54" step="6" value="0">
        </div>

        <div>
            <label>Vacinas:</label>
            <label><input type="checkbox" name="vacina" value="v8" checked> V8</label>
            <label><input type="checkbox" name="vacina" value="v10" checked> V10</label>
            <label><input type="checkbox" name="vacina" value="giardia" checked> Giárdia</label>
            <label><input type="checkbox" name="vacina" value="gripe" checked> Gripe</label>
            <label><input type="checkbox" name="vacina" value="anti-rabica" checked> Antirrábica</label>
        </div>

        <div>
            <label>Castrado:</label>
            <label><input type="radio" name="castracao" value="sim" checked> Sim</label>
            <label><input type="radio" name="castracao" value="nao"> Não</label>
        </div>

        <div>
            <label for="tipo">Tipo de solicitação</label>
            <select id="tipo" name="tipo">
                <option value="doacao">Doação</option>
                <option value="adocao">Adoção</option>
            </select>
        </div>

        <div>
            <label for="especie">Espécie</label>
            <select id="especie" name="especie" multiple size="4">
                <option value="" disabled selected>-- Selecione um ou mais --</option>
                <optgroup label="Mamíferos">
                    <option value="cao">Cão</option>
                    <option value="gato">Gato</option>
                    <option value="hamster" disabled>Hamster (Indisponível)</option>
                </optgroup>
            </select>
        </div>

        <div>
            <label for="observacoes">Observações</label>
            <textarea id="observacoes" name="observacoes" rows="4" placeholder="Escreva aqui detalhes sobre o pet..."></textarea>
        </div>

        <div class="botoes">
            <input type="submit" value="Enviar Formulário">
            <input type="reset" value="Limpar Formulário">
        </div>
    </form>

</body>
</html>

```

---

**Arquivo 2: `form.css`**

```css
/* Seletor Universal - aplica a família de fontes para todos os elementos */
* {
    font-family: Arial, Helvetica, sans-serif;
    box-sizing: border-box;
}

/* Configuração de largura e centralização do formulário */
form {
    width: 90%;          /* O formulário ocupa 90% da largura em telas pequenas */
    max-width: 500px;    /* Define a largura máxima em telas grandes */
    margin: 20px auto;   /* Centraliza o formulário horizontalmente na tela */
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 8px;
}

/* Estrutura das linhas do formulário usando Flexbox */
div {
    margin-bottom: 20px;            /* Espaço abaixo de cada grupo de campo */
    display: flex;                   /* Ativa o Flexbox para alinhar label e input lado a lado */
    justify-content: space-between;  /* Distribui os elementos nas extremidades */
    align-items: center;             /* Alinha verticalmente pelo centro */
    gap: 10px;                       /* Espaçamento interno entre rótulo e campo */
}

/* Padronização do tamanho de fonte de todos os controles */
label, input, select, textarea, button {
    font-size: 14px;
    line-height: 1.5;
}

/* Estilização dos Rótulos (Labels) */
label {
    text-align: right;   /* Alinha o texto do rótulo à direita */
    width: 30%;          /* O rótulo ocupa 30% da largura da linha */
    margin-right: 2%;    /* Espaço de margem entre o rótulo e o campo */
}

/* Os campos de entrada crescem para ocupar o restante da linha */
input[type="text"],
input[type="password"],
input[type="email"],
input[type="number"],
select, 
textarea {
    flex: 1;             /* Ocupa todo o espaço restante disponível no flex container */
    padding: 6px;
}

/* Ajuste específico para a linha de botões no final do formulário */
div.botoes {
    justify-content: center;
    gap: 15px;
}

input[type="submit"],
input[type="reset"] {
    cursor: pointer;
    padding: 8px 16px;
}

```

---

**Desmontando o Código**

**Análise do `formulario.html`**

* `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Corrige a renderização em telas de celular.
* `<input type="number" min="0" max="54" step="6" value="0">`:
* `min="0"`: Não permite números negativos.
* `max="54"`: Limita a idade máxima a 54 meses (4 anos e meio).
* `step="6"`: Ao clicar nas setinhas do campo, o valor aumenta ou diminui de 6 em 6 meses.


* `<input type="radio" name="castracao" value="sim">`: Ter o mesmo atributo `name="castracao"` garante que apenas uma das opções seja marcada por vez.
* `<optgroup label="Mamíferos">`: Organiza as opções em categorias dentro do menu suspenso `<select>`.
* `disabled` na `<option value="hamster">`: Desabilita visualmente a opção, impedindo que o usuário a selecione.

**Análise do `form.css`**

* `form { width: 90%; max-width: 500px; margin: 20px auto; }`: Técnica clássica de **layout responsivo**. Em telas menores que `500px`, o formulário se ajusta dinamicamente a 90% da tela; em monitores grandes, ele para de crescer ao atingir `500px` e fica perfeitamente centralizado.
* `div { display: flex; justify-content: space-between; align-items: center; }`: Transforma cada grupo de campos em um container flexível horizontal, onde o rótulo fica de um lado e o campo do outro.
* `input, select, textarea { flex: 1; }`: A regra `flex: 1` instrui o navegador a fazer os campos de texto expandirem até preencher todo o espaço não ocupado pelo rótulo.

---

**Passo a Passo: Criando o Formulário no VS Code**

1. **Criar a pasta e abrir no editor**:
* Crie uma pasta chamada `formulario` no computador e abra-a no Visual Studio Code (**File > Open Folder**).


2. **Criar os arquivos**:
* No painel esquerdo do VS Code, crie os arquivos `formulario.html` e `form.css`.


3. **Estruturar a tag `<head>**`:
* Adicione a declaração `<!DOCTYPE html>`, especifique a linguagem `<html lang="pt-BR">` e insira a **meta viewport** e a tag `<link rel="stylesheet" href="form.css">`.


4. **Adicionar os grupos de campos**:
* Para cada campo de entrada, crie uma `<div>` contendo a tag `<label>` e a tag de entrada correspondente (`<input>`, `<select>` ou `<textarea>`).


5. **Estilizar e testar**:
* Abra o arquivo `formulario.html` no navegador e teste as validações nativas (como tentar enviar um e-mail sem o `@` ou tentar enviar o formulário sem preencher os campos `required`).

---

## Tabelas Comparativas

**Tabela 1: Tipos de Inputs e suas Aplicações**

| Tipo (`type`) | Descrição e Comportamento | Validação Nativa do Navegador |
| --- | --- | --- |
| `text` | Entrada de texto simples de linha única. | Nenhuma (aceita qualquer caractere). |
| `password` | Mascara os caracteres com pontos/asteriscos. | Oculta a digitação visualmente. |
| `email` | Entrada voltada para endereços de e-mail. | Valida se existe `@` e um domínio válido. |
| `number` | Aceita apenas valores numéricos. | Impede digitação de letras (exceto 'e' científico). |
| `checkbox` | Caixa de seleção individual ou múltipla. | Pode usar `checked` para vir marcada por padrão. |
| `radio` | Botão de seleção exclusiva em um grupo. | Apenas 1 botão do mesmo `name` pode ser marcado. |
| `submit` | Botão de submissão dos dados do formulário. | Dispara o evento de envio do `<form>`. |
| `reset` | Botão de restauração do formulário. | Reseta todos os campos para seus valores padrão. |

**Tabela 2: Checkbox vs. Radio Button**

| Característica | Checkbox (`type="checkbox"`) | Radio Button (`type="radio"`) |
| --- | --- | --- |
| **Tipo de Escolha** | Múltipla escolha (pode selecionar vários). | Escolha única (exclusiva). |
| **Agrupamento** | Opcional (usado para arrays no backend). | **Obrigatório** ter o mesmo `name` em todos os itens. |
| **Desmarcação** | O usuário pode clicar novamente para desmarcar. | Só desmarca se o usuário clicar em *outro* radio do grupo. |

---

## Erros Comuns e Cuidados

1. **Sintaxe incorreta na Meta Tag Viewport**:
* ❌ *Incorreto*: `content="=width=device=width, initial-scale=1.0"` (sinais de igual duplicados e errados).
* ✔️ *Correto*: `content="width=device-width, initial-scale=1.0"`.


2. **Marcar múltiplos botões Radio do mesmo grupo com `checked**`:
* ❌ *Incorreto*: Colocar o atributo `checked` tanto no rádio "Sim" quanto no rádio "Não".
* ✔️ *Correto*: Apenas UM botão de rádio do mesmo grupo deve possuir o atributo `checked`.


3. **Incompatibilidade de `id` no Rótulo (`<label for="...">`)**:
* ❌ *Incorreto*: `<label for="text">` com `<input id="nome">`.
* ✔️ *Correto*: O valor do atributo `for` do `<label>` precisa ser **exatamente igual** ao valor do `id` do `<input>`.


4. **Redundância de declaração no CSS**:
* ❌ *Incorreto*: Escrever `button { margin: 50%; margin: 0 auto; }`. O segundo valor sobrescreve o primeiro completamente.

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Os Atributos `action` e `method` do `<form>`**

Embora não tenham sido detalhados nesta aula visual, a tag `<form>` aceita dois atributos vitais para a integração com servidores e back-end:

* `action="processa_dados.php"`: Define para qual URL ou arquivo os dados do formulário serão enviados quando o usuário clicar no botão Submit.
* `method="POST"`: Define o método HTTP de envio:
* `GET`: Anexa os dados do formulário diretamente na URL (não recomendado para senhas ou dados sensíveis).
* `POST`: Envia os dados ocultos no corpo da requisição HTTP (padrão seguro para formulários de cadastro e login).

---

## Guia Rápido de Memorização

* **Meta Viewport**: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
* **Campo Obrigatório**: Adicionar o atributo `required` na tag do `<input>`.
* **Texto de Ajuda Interno**: `placeholder="Texto instrucional..."`.
* **Grupo de Radio Buttons**: Garantir que todos tenham o **mesmo `name**`.
* **Flexbox para Linha de Formulário**: `div { display: flex; justify-content: space-between; align-items: center; }`
* **Centralizar Formulário na Tela**: `form { max-width: 500px; margin: 0 auto; }`

---

**Resumo Relâmpago**

1. O elemento `<form>` é o contêiner HTML usado para agrupar e enviar dados do usuário para um servidor.
2. A meta tag viewport configura a escala inicial e garante a adaptação da tela em navegadores de celulares.
3. A tag `<label for="id">` associa um rótulo de texto a um campo específico, garantindo acessibilidade.
4. O atributo `required` exige que o campo seja preenchido antes que o formulário possa ser enviado.
5. `<input type="number">` aceita apenas valores numéricos e pode ser controlado com `min`, `max` e `step`.
6. Checkboxes (`type="checkbox"`) permitem múltipla escolha, enquanto Radio buttons (`type="radio"`) são de escolha única.
7. Botões de rádio do mesmo grupo precisam ter o mesmo atributo `name` para funcionarem com exclusividade mútua.
8. A tag `<select>` cria menus suspensos e aceita o atributo `multiple` para seleção de múltiplos itens.
9. A tag `<textarea>` cria um campo de entrada de texto com suporte a múltiplas linhas.
10. No CSS, o uso do Flexbox nas `divs` permite alinhar rótulos e campos lado a lado de forma limpa e responsiva.

---

# Menus Off-Canvas Interativos e Tabelas Avançadas em HTML5 e CSS3

**Visão Geral**

Nesta aula, avancei para técnicas mais complexas de UI (Interface do Usuário) e estruturação de dados. Explorei a criação de **menus suspensos e gavetas laterais (Off-Canvas)** utilizando exclusivamente HTML5 e CSS3 puro, sem a necessidade de JavaScript para controlar animações ou visibilidade.

Além disso, aprofundei o trabalho com **tabelas complexas**, aprendendo a combinar mesclagens horizontais (`colspan`) e verticais (`rowspan`) com mídias, hiperlinks externos, favicons e metadados de SEO On-Page.

Compreendi dois conceitos práticos fundamentais:

1. **Menu Off-Canvas**: Uma barra de navegação que fica escondida fora da área visível da tela (`left: -60vw`) e desliza suavemente para dentro quando o usuário passa o mouse (`:hover`) sobre o item correspondente, utilizando a propriedade `transition`.
2. **SEO e Identidade Visual em Tabelas**: Como preparar uma página estruturada em tabela para motores de busca usando meta tags (`description`, `keywords`), associando um favicon (`<link rel="icon">`) e aplicando estilos customizados via CSS externo.

---

**Entendendo o Conceito**

## Menus Off-Canvas e Unidades Viewport

* **Conceito simples**: Um menu Off-Canvas é como uma gaveta secreta na lateral do site. Ela fica recolhida para fora da tela e só aparece quando você precisa dela.
* **Definição técnica**: É um padrão de navegação onde o contêiner de menu é posicionado de forma fixa (`position: fixed`) fora da janela de exibição (*viewport*) com coordenadas negativas (`left: -60vw`). Ao disparar o estado `:hover` no elemento pai, a coordenada é alterada para `left: 0`, e o CSS interpola o movimento ao longo do tempo especificado na propriedade `transition`.

> **Analogia**:
> Pense na porta de correr de um guarda-roupa planejado. A porta fica guardada no canto; quando você puxa o puxador (passa o mouse), ela desliza suavemente sobre o trilho até cobrir o espaço desejado.

```
┌─────────────────────────────────────────────────────────────┐
│ FORA DA TELA (left: -60vw)  │  TELA VISÍVEL DO NAVEGADOR     │
│ ┌─────────────────────────┐ │ ┌───────────────────────────┐ │
│ │  sidebar (Menu)         │ │ │ .main (100vw x 100vh)     │ │
│ │  - Item a.1             │ │ │ [Item A] [Item B] [Item C]│ │
│ │  - Item a.2             │ │ │                           │ │
│ └─────────────────────────┘ │ └───────────────────────────┘ │
└─────────────────────────────┴───────────────────────────────┘
            │                               │
            └──────── Passar o Mouse ───────┘
                      (left: 0) -> Desliza para a direita

```

---

**Conceitos Fundamentais**

## Unidades de Medida Relativas ao Viewport (`vw` e `vh`)

* `1vw` (Viewport Width): Equivale a 1% da largura total da janela visível do navegador. `100vw` ocupa 100% da largura da tela.
* `1vh` (Viewport Height): Equivale a 1% da altura total da janela visível do navegador. `100vh` faz com que o elemento ocupe exatamente toda a altura da tela.

## Transições em CSS (`transition`)

A propriedade `transition` permite definir a animação suave de transição entre dois estados de um elemento (por exemplo, do estado normal para o estado `:hover`).

* **Sintaxe**: `transition: [propriedade] [duração] [função-de-tempo];`
* Exemplo: `transition: left 1s;` faz a coordenada `left` demorar 1 segundo para deslizar da posição original até a nova posição.

## Posicionamento Fixo (`position: fixed`)

Aplica o posicionamento do elemento em relação à janela do navegador (*viewport*), desvinculando-o do fluxo comum da página. O elemento permanece parado no mesmo lugar mesmo quando a página é rolada.

## Combinador de Filhos Diretos (`>`) e Pseudoclasse `:hover`

* `>`: Garante que o CSS aplique a regra **apenas** nos elementos que são filhos imediatos do pai, sem afetar subníveis aninhados.
* `:hover`: Pseudoclasse acionada no momento exato em que o cursor do mouse é posicionado sobre o elemento.

## Meta Tags de SEO e Favicon

* `<meta name="description" content="...">`: Resumo da página lido pelos motores de busca (como o Google) para exibir nos resultados de pesquisa.
* `<meta name="keywords" content="...">`: Palavras-chave relacionadas ao tema do site.
* `<link rel="icon" href="favicon.ico">`: Define o ícone em miniatura exibido na aba/guia do navegador.

---

### Código / Exemplos Práticos

Abaixo estão os códigos desenvolvidos em aula, divididos por pasta e com todas as inconsistências de sintaxe corrigidas.

**Projeto 1: Menu Off-Canvas (Pasta `documento/`)**

**Arquivo: `menu.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menus Interativos e Off-Canvas</title>
    <link rel="stylesheet" href="menus.css">
</head>
<body>
    <div class="main">
        <ul>
            <li>Item A
                <ul class="sidebar">
                    <li>Item a.1</li>
                    <li>Item a.2</li>
                    <li>Item a.3</li>
                    <li>Item a.4</li>
                </ul>
            </li>
            <li>Item B
                <ul>
                    <li>Item b.1</li>
                    <li>Item b.2</li>
                    <li>Item b.3</li>
                    <li>Item b.4</li>
                </ul>
            </li>
            <li>Item C</li>
            <li>Item D</li>
        </ul>
    </div>
</body>
</html>

```

**Arquivo: `menus.css`**

```css
/* Resete básico e definição da família de fontes */
* {
    font-family: Arial, Helvetica, sans-serif;
    box-sizing: border-box;
}

/* Remove marcadores das listas (bolinhas/números) */
ul {
    list-style: none;
    margin: 0;
    padding: 0;
}

/* Configuração da área principal ocupando 100% da tela visível */
.main {
    width: 100vw;
    height: 100vh;
}

/* Organiza os itens do menu principal em linha horizontal com Flexbox */
.main > ul {
    display: flex;
    background-color: #f0f0f0;
}

/* Define que cada item do menu principal ocupe 20% do container pai */
.main > ul > li {
    width: 20%;
    padding: 10px;
    text-align: center;
    cursor: pointer;
}

/* Esconde por padrão as sublistas genéricas */
ul > li > ul {
    display: none;
}

/* Efeito visual de destaque ao passar o mouse no item do menu */
ul > li:hover {
    background-color: #d9caf7;
}

/* Exibe a sublista comum como bloco ao passar o mouse */
ul > li:hover > ul {
    display: block;
    padding-left: 0;
}

/* Configuração dos itens dentro da sublista */
ul > li:hover > ul > li {
    min-height: 1.5rem;
    background-color: #b897f9;
    padding: 5px;
    margin-top: 2px;
}

/* =================================================== */
/* CONFIGURAÇÃO DO MENU LATERAL OFF-CANVAS (SIDEBAR)   */
/* =================================================== */

/* Estado inicial do Sidebar: escondido fora da tela à esquerda */
.main > ul > li > ul.sidebar {
    display: block;
    position: fixed;
    top: 40px;
    left: -60vw;              /* Posiciona o menu 60% da largura da tela para fora */
    width: 60vw;              /* O menu terá 60% de largura quando aberto */
    height: 100vh;
    background-color: #bfa5ed;
    padding: 12px;
    transition: left 1s;      /* Transição suave da propriedade left durante 1 segundo */
}

/* Estado ativo do Sidebar: desliza para a tela ao passar o mouse */
.main > ul > li:hover > ul.sidebar {
    left: 0;                  /* Traz a barra de volta para o canto esquerdo visível */
}

```

---

**Projeto 2: Tabela Linux Estilizada (Pasta `tabelalinux/`)**

**Arquivo: `tabelalinux.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="description" content="Aqui você encontra conteúdos e comparações referentes ao sistema operacional Linux e suas distribuições.">
    <meta name="keywords" content="linux, ubuntu, opensuse, red hat, debian, sistema operacional">
    
    <link rel="icon" href="favicon.ico">
    <link rel="stylesheet" type="text/css" href="estilo.css">

    <title>Tabela Comparativa Linux</title>
</head>
<body>
    <table id="tabela">
        <!-- Cabeçalho Principal com Título e Logo -->
        <tr>
            <td colspan="3">
                <h1>A história do Linux</h1>
            </td>
            <td>
                <a target="_blank" href="https://www.ubuntu.com/">
                    <img src="tux4.png" alt="Mascote Tux do Linux" width="50">
                </a>
            </td>
        </tr>

        <!-- Barra Amarela de Navegação de Distribuições -->
        <tr class="yellow">
            <td><a target="_blank" href="https://ubuntu.com/">UBUNTU</a></td>
            <td><a target="_blank" href="https://www.opensuse.org/">OpenSUSE</a></td>
            <td><a target="_blank" href="https://www.redhat.com/">RED HAT</a></td>
            <td><a target="_blank" href="https://www.debian.org/">DEBIAN</a></td>
        </tr>

        <!-- Linha de Espaçamento -->
        <tr>
            <td colspan="4"><br></td>
        </tr>

        <!-- Seção Central com Imagem Principal e Lista de Distribuições -->
        <tr>
            <td colspan="3" rowspan="4">
                <img src="ubuntu.png" alt="Banner Ubuntu Linux" width="300">
            </td>
            <td><h3>UBUNTU</h3></td>
        </tr>
        <tr>
            <td><h3>RED HAT</h3></td>
        </tr>
        <tr>
            <td><h3>OpenSUSE</h3></td>
        </tr>
        <tr>
            <td><h3>DEBIAN</h3></td>
        </tr>

        <!-- Linhas de Separação e Rodapé -->
        <tr>
            <td class="ouro" colspan="4"><br></td>
        </tr>
        <tr class="yellow">
            <td colspan="4">RODAPÉ INFORMATIVO</td>
        </tr>
        <tr>
            <td class="ouro" colspan="4">
                Desenvolvido por: Bruss Loza
            </td>
        </tr>
    </table>  
</body>
</html>

```

**Arquivo: `estilo.css`**

```css
@charset "UTF-8";

/* Estilização do Fundo do Documento */
body {
    background: url("fundo2.png");
    margin: 0;
    padding: 20px;
}

/* Configuração Principal da Tabela */
table#tabela {
    width: 100%;
    height: 100%;
    border: 2px solid gold;
    border-spacing: 0px;       /* Remove a lacuna entre as bordas das células */
    font-family: 'Comic Sans MS', sans-serif;
    text-align: center;
}

/* Estilo Padrão das Células */
td {
    border: 2px solid gold;
    padding: 5px;              /* Adiciona espaçamento interno nas células */
    vertical-align: middle;
}

/* Estilo das Linhas Amarelas */
tr.yellow {
    background-color: yellow;
    font-family: 'Comic Sans MS', sans-serif;
    font-weight: bold;
}

/* Estilo das Células Douradas / Laranjas */
td.ouro {
    background-color: #ffa500;
    font-family: 'Comic Sans MS', sans-serif;
    font-weight: bold;
    font-size: 12pt;
}

/* Estilização do Título Principal */
h1 {
    text-align: center;
    font-family: 'Comic Sans MS', sans-serif;
    color: #ffffff;
}

/* Efeito Hover nos Links da Barra Amarela */
tr.yellow a {
    color: black;
    text-decoration: none;
}

tr.yellow a:hover {
    color: red;
    text-decoration: underline;
}

```

---

**Desmontando o Código**

**Análise do Menu Off-Canvas (`menus.css`)**

* `.main > ul > li > ul.sidebar`:
* `position: fixed`: Retira o menu do fluxo comum e prende-o na janela do navegador.
* `left: -60vw`: Desloca o elemento para a esquerda uma distância equivalente a **60% da largura da tela**. Como a largura do menu também é `60vw`, ele fica totalmente oculto do lado fora da tela.
* `transition: left 1s`: Diz ao navegador: *"Quando o valor de `left` mudar, não mude instantaneamente; faça uma animação suave que dure exatamente 1 segundo"*.


* `.main > ul > li:hover > ul.sidebar`:
* `left: 0`: Quando o usuário posiciona o cursor sobre o item da lista pai, a coordenada `left` muda para 0. O CSS ativa a transição e desliza o menu lateral para dentro da tela.



**Análise da Tabela Linux (`tabelalinux.html`)**

* `<td colspan="3" rowspan="4">`: Esta única célula mescla **3 colunas no sentido horizontal** e **4 linhas no sentido vertical**. Isso permite que a imagem do Ubuntu ocupe um grande bloco à esquerda enquanto quatro linhas com os nomes das distribuições são organizadas perfeitamente ao seu lado.
* `border-spacing: 0px;`: Elimina o espaço duplo padrão que os navegadores colocam entre as bordas de tabelas normais.

---

**Passo a Passo: Construindo a Animação Off-Canvas**

1. **Estruturar o HTML com aninhamento**:
* Crie uma lista principal `<ul>` e adicione uma sublista `<ul class="sidebar">` dentro de um dos itens `<li>`.


2. **Definir a largura relativa do Viewport**:
* Defina a largura do menu lateral como `60vw` no CSS.


3. **Esconder o elemento fora da tela**:
* Aplique `position: fixed` e defina `left: -60vw` para empurrar o menu inteiramente para a esquerda.


4. **Adicionar o gatilho de interação (`:hover`)**:
* Crie a regra `.pai:hover > .sidebar` e defina `left: 0`.


5. **Adicionar a transição suave**:
* No bloco principal da `.sidebar`, insira `transition: left 1s;`. Ao passar o mouse sobre o elemento pai, o menu deslizará suavemente.

---

## Tabelas Comparativas

**Tabela 1: Unidades de Medida CSS (`vw`/`vh` vs. `%` vs. `px`)**

| Unidade | Tipo | Referência de Cálculo | Caso de Uso Ideal |
| --- | --- | --- | --- |
| **`px`** | Absoluta | Pixels físicos da tela. | Bordas, sombras, ícones pequenos. |
| **`%`** | Relativa | Tamanho do **elemento pai direto**. | Colunas de grid e layouts fluidos internos. |
| **`vw` / `vh**` | Relativa | Tamanho total da **janela do navegador (Viewport)**. | Menus Off-Canvas, modais, seções Hero de tela cheia. |

**Tabela 2: Posicionamentos CSS (`position`)**

| Valor | Em relação a quê? | Permite `top`, `left`, `right`, `bottom`? | Sai do fluxo da página? |
| --- | --- | --- | --- |
| `static` (padrão) | Fluxo normal do documento | Não | Não |
| `relative` | À sua própria posição original | Sim | Não (deixa espaço vago) |
| `absolute` | Ao ancestral mais próximo com `position` diferente de `static` | Sim | **Sim** |
| `fixed` | À janela do navegador (*viewport*) | Sim | **Sim** (fica fixo na tela) |

---

## Erros Comuns e Cuidados

1. **Cálculo incorreto nas anotações sobre porcentagem**:
* ❌ *Incorreto*: "Se o contêiner pai tiver uma largura de 1000px, o elemento filho com `20%` terá uma largura de `200%`."
* ✔️ *Correto*: Se o contêiner pai tem `1000px`, `20%` corresponde a **`200px`** (pixels), e não 200%.


2. **Sintaxe quebrada no atributo `content` do Viewport**:
* ❌ *Incorreto*: `content="width=device=width, initial-scale=1.0"`
* ✔️ *Correto*: `content="width=device-width, initial-scale=1.0"`


3. **Aplicar a propriedade `width` na tag `<tr>` no CSS**:
* ❌ *Incorreto*: `tr.yellow { width: 292px; }` (a propriedade `width` não é suportada por padrão em linhas de tabela `<tr>` no CSS W3C).
* ✔️ *Correto*: Aplique a largura nas células `<td>` ou na `<table>` principal.


4. **Valor inválido na propriedade `vertical-align**`:
* ❌ *Incorreto*: `vertical-align: center;` (o valor `center` não existe para esta propriedade).
* ✔️ *Correto*: `vertical-align: middle;`.

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Acessibilidade em Menus Apenas com CSS (`:hover`)**

Menus acionados exclusivamente por `:hover` possuem uma limitação séria: **não funcionam em dispositivos móveis touch screen** (como celulares e tablets), pois não existe ponteiro de mouse para flutuar sobre o item.

Em projetos profissionais, utilizamos JavaScript para alternar uma classe `.ativo` via clique ou toque, associando atributos de acessibilidade como `aria-expanded="true/false"`.

### Tabelas para Layout vs. Tabelas para Dados

No passado (anos 1990 e início dos anos 2000), tabelas HTML eram usadas incorretamente para estruturar o layout inteiro de um site. Hoje, essa prática é considerada **obsoleta e prejudicial ao SEO**.

* **Regra moderna**: Use Flexbox e CSS Grid para criar o layout da página. Use a tag `<table>` **apenas** para apresentar dados tabulares e relatórios (como a comparação de distribuições Linux).

---

## Guia Rápido de Memorização

* **Largura da Tela**: `100vw` (100% do viewport width).
* **Altura da Tela**: `100vh` (100% do viewport height).
* **Fixar Elemento na Tela**: `position: fixed;`.
* **Esconder Sidebar**: `left: -60vw;` (com `position: fixed`).
* **Animação Suave**: `transition: left 1s;`.
* **Mesclar Colunas na Tabela**: `<td colspan="3">`.
* **Mesclar Linhas na Tabela**: `<td rowspan="4">`.
* **Remover Espaço entre Bordas da Tabela**: `border-spacing: 0;` (ou `border-collapse: collapse;`).

---

**Resumo Relâmpago**

1. As unidades `vw` e `vh` medem porcentagens diretas da largura e altura da janela visível do navegador.
2. O posicionamento `position: fixed` fixa um elemento em relação à tela, retirando-o do fluxo normal da página.
3. Menus Off-Canvas são posicionados com coordenadas negativas (ex: `left: -60vw`) para ficarem ocultos fora da tela.
4. A propriedade `transition` cria animações suaves ao interpolar mudanças de propriedades CSS ao longo do tempo.
5. O seletor `>` atinge exclusivamente os filhos diretos do elemento pai no HTML.
6. Meta tags de descrição e palavras-chave ajudam na indexação e no SEO On-Page do site nos motores de busca.
7. O favicon é associado no `<head>` com `<link rel="icon" href="favicon.ico">` para exibir o ícone na aba do navegador.
8. Nativos das tabelas, `colspan` mescla células na horizontal e `rowspan` mescla células na vertical.
9. A propriedade `border-spacing: 0px` elimina as lacunas padrão entre as bordas de células em tabelas.
10. Tabelas devem ser usadas exclusivamente para exibir dados tabulares, enquanto Flexbox/Grid devem ser usados para layouts.

---

# Projeto Biblioteca Senac: Interface Web Integrada, CSS Grid para Calendários e Estrutura de Modais

**Visão Geral**

Nesta aula, desenvolvi a estrutura completa de front-end para a landing page da **Biblioteca Senac Tatuapé**. O objetivo foi construir um portal moderno que agrupa recursos disponíveis, agenda de atividades interativa, sistema de recomendação de livros e agendamento de espaços.

Aprendi a utilizar o **CSS Grid** para criar layouts bidimensionais complexos (como a grade de um calendário com 7 colunas para os dias da semana) e a estruturar um **Modal (janela flutuante/sobreposta)** em HTML e CSS, deixando a página 100% preparada para receber a lógica dinâmica em JavaScript que será implementada na próxima etapa.

---

**Entendendo o Conceito**

## Modal e funcionamento do CSS Grid em Calendários

* **Conceito simples**:
* O **Modal** é como uma "janela pop-up" interna que aparece por cima do site sem recarregar a página, escurecendo o fundo para chamar a atenção do usuário para um detalhe específico.
* O **CSS Grid** funciona como uma tabela matemática invisível onde conseguimos definir exatamente quantas colunas queremos na tela (por exemplo, 7 colunas para os 7 dias da semana em um calendário).


* **Definição técnica**:
* O Modal utiliza posicionamento fixo (`position: fixed`) com coordenadas cobrindo toda a janela (`top: 0`, `left: 0`, `width: 100%`, `height: 100%`) e um `z-index` elevado para se sobrepor à camada do documento.
* O CSS Grid habilita o modelo de layout bidimensional através de `display: grid`, organizando os elementos filhos através de regras de linhas e colunas com a função `repeat(7, 1fr)`.


* **Analogia**: Pense no Modal como colocar um **cartão impresso de aviso** sobre a página de um livro. O livro continua lá embaixo, mas a sua atenção fica totalmente presa ao cartão sobreposto até que você o feche.

```
┌─────────────────────────────────────────────────────────────────┐
│ HEADER: Logo + Título + Menu de Navegação Flexbox                │
├─────────────────────────────────────────────────────────────────┤
│ SECTION: Recursos (Lista de Livros, Jogos, Computadores)        │
├─────────────────────────────────────────────────────────────────┤
│ SECTION: Agenda (Grade CSS Grid de 7 Colunas para o Calendário)  │
│ ┌────┬────┬────┬────┬────┬────┬────┐                            │
│ │Dom │Seg │Ter │Qua │Qui │Sex │Sáb │                            │
│ ├────┼────┼────┼────┼────┼────┼────┤                            │
│ │ 01 │ 02 │ 03 │ 04 │ 05 │ 06 │ 07 │                            │
│ └────┴────┴────┴────┴────┴────┴────┘                            │
├─────────────────────────────────────────────────────────────────┤
│ MODAL SOBREPOSTO (position: fixed + z-index: 1000)               │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ [X] Título do Evento                                        │ │
│ │ Data: 15/03/2027                                            │ │
│ │ Descrição do evento detalhado aqui...                       │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

```

---

**Conceitos Fundamentais**

## Estrutura do Modal em HTML5

Para criar uma caixa de diálogo sobreposta, dividimos a estrutura em duas partes principais:

1. **Container de Fundo (`.modal`)**: Responsável por cobrir toda a tela com um fundo semitransparente escuro (`background: rgba(0, 0, 0, 0.5)`).
2. **Conteúdo do Modal (`.modal-content`)**: A caixa branca centralizada contendo os dados, o botão de fechar (`<span class="close">&times;</span>`) e os textos dinâmicos.

## Configuração de Calendário com CSS Grid

* `display: grid`: Ativa o modelo de grade de duas dimensões.
* `grid-template-columns: repeat(7, 1fr)`: Cria automaticamente 7 colunas de largura rigorosamente igual (`1fr` = 1 fração do espaço disponível).
* `gap: 5px`: Define o espaçamento uniforme entre os dias do calendário.

## Preparação para Injeção Dinâmica via JavaScript (IDs de Gancho)

Para permitir que o JavaScript insira eventos e manipule dados futuramente, inseri identificadores únicos (`id`):

* `id="calendar"`: Onde a grade de dias do mês será renderizada.
* `id="modal-titulo"`, `id="modal-data"`, `id="modal-descricao"`: Onde os dados do evento clicado serão preenchidos pelo JS.
* `id="form-indicacao"` e `id="lista-indicacoes"`: Para capturar e listar livros indicados pelos usuários.

---

### Código / Exemplos Práticos

Abaixo estão os arquivos corrigidos e validados do projeto na pasta `bibliotecasenac`.

**Arquivo 1: `bibliotecasenac.html`**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biblioteca Senac Tatuapé</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Cabeçalho Principal -->
    <header>
        <div class="logo-container">
            <img src="logo_senac.png" alt="Logo do Senac">
            <h1>Biblioteca Senac Tatuapé</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#recursos">Recursos</a></li>
                <li><a href="#agenda">Agenda</a></li>
                <li><a href="#indicacoes">Indicações</a></li>
                <li><a href="#agendamento">Agendamento</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <!-- Seção de Recursos -->
        <section id="recursos">
            <h2>Recursos Disponíveis</h2>
            <ul>
                <li>Livros</li>
                <li>Jogos e videogame</li>
                <li>Jogos de tabuleiro</li>
                <li>Computadores para uso dos alunos</li>
            </ul>
        </section>

        <!-- Seção de Agenda de Atividades -->
        <section id="agenda">
            <h2>Agenda de Atividades - 2027</h2>
            <div id="calendar"></div>
        </section>

        <!-- Estrutura do Modal (Janela Flutuante) -->
        <div id="modal" class="modal">
            <div class="modal-content">
                <span class="close" onclick="fecharModal()">&times;</span>
                <h2 id="modal-titulo"></h2>
                <p><strong>Data: </strong><span id="modal-data"></span></p>
                <p id="modal-descricao"></p>
            </div>
        </div>

        <!-- Seção de Indicações de Livros -->
        <section id="indicacoes">
            <h2>Indique um livro</h2>
            <form id="form-indicacao">
                <label for="nome">Seu Nome:</label>
                <input type="text" id="nome" required>

                <label for="livro">Título do livro:</label>
                <input type="text" id="livro" required>

                <button type="submit">Enviar</button>
            </form>

            <h3>Indicações recebidas</h3>
            <ul id="lista-indicacoes"></ul>
        </section>

        <!-- Seção de Agendamento -->
        <section id="agendamento">
            <h2>Agendamento de Espaço</h2>
            <p>O espaço pode ser reservado para atividades das turmas da unidade Tatuapé.</p>
            <button onclick="alert('Entre em contato com a biblioteca!')">Agendar</button>
        </section>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2027 Biblioteca Senac Tatuapé</p>
    </footer>

    <!-- Arquivo de Lógica JavaScript -->
    <script src="script.js"></script>
</body>
</html>

```

---

**Arquivo 2: `style.css`**

```css
/* Configuração Global */
body {
    font-family: Arial, Helvetica, sans-serif;
    margin: 0;
    background-color: #f5f5f5;
    color: #333;
}

/* Cabeçalho da Página */
header {
    background-color: #ffffff;
    color: #004080;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.logo-container {
    display: flex;
    align-items: center;
    gap: 15px;
}

header img {
    width: 60px;
    height: auto;
}

/* Navegação */
nav ul {
    list-style: none;
    display: flex;
    gap: 15px;
    margin: 0;
    padding: 0;
}

nav a {
    color: #004080;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    text-decoration: underline;
}

/* Seções Principais */
section {
    padding: 20px;
    background-color: #ffffff;
    margin: 15px;
    border-radius: 8px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

button {
    background-color: #004080;
    color: #ffffff;
    border: none;
    padding: 10px 16px;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background-color: #002b55;
}

/* Estilização da Área do Calendário */
#calendar {
    padding: 15px;
    background-color: #eeeefd;
    border-radius: 8px;
}

.cal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
}

/* Grade de 7 Colunas para os Dias da Semana */
.cal-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
}

.cal-dia {
    padding: 10px;
    background-color: #ffffff;
    border: 1px solid #ccc;
    text-align: center;
    border-radius: 4px;
}

.cal-dia.semana {
    font-weight: bold;
    background-color: #004080;
    color: #ffffff;
}

.cal-dia.evento {
    background-color: #ffeb3b;
    font-weight: bold;
    cursor: pointer;
}

.cal-dia.vazio {
    background-color: transparent;
    border: none;
}

/* ESTILIZAÇÃO DO MODAL (SOBREPOSIÇÃO) */
.modal {
    display: none;             /* Oculto por padrão até ser ativado pelo JS */
    position: fixed;           /* Fixo em relação à janela do navegador */
    z-index: 1000;            /* Garante que fique por cima de todos os elementos */
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5); /* Fundo escuro transparente */
}

.modal-content {
    background-color: #ffffff;
    margin: 10% auto;
    padding: 20px;
    border-radius: 8px;
    width: 90%;
    max-width: 500px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.close {
    float: right;
    font-size: 24px;
    font-weight: bold;
    cursor: pointer;
}

.close:hover {
    color: #red;
}

/* Rodapé */
footer {
    text-align: center;
    padding: 15px;
    background-color: #004080;
    color: #ffffff;
    margin-top: 20px;
}

```

---

**Desmontando o Código**

**Análise da Estrutura do Modal (`.modal` e `.modal-content`)**

* `display: none;`:
* *O que faz*: Oculta a janela completamente do fluxo de tela no carregamento inicial da página.
* *Por que está ali*: O modal só deve se tornar visível (`display: block`) quando o usuário clicar em uma data com evento na agenda via script JavaScript.


* `position: fixed; top: 0; left: 0; width: 100%; height: 100%;`:
* *O que faz*: Trava a div de fundo na tela inteira do navegador, independentemente da rolagem da página.


* `z-index: 1000;`:
* *O que faz*: Define a profundidade do elemento na pilha de camadas. O valor 1000 garante que ele sobreponha cabeçalhos, botões e imagens.


* `background-color: rgba(0, 0, 0, 0.5);`:
* *O que faz*: O valor `rgba` define as cores Vermelho (0), Verde (0), Azul (0) e a opacidade Alpha em `0.5` (50% de transparência). Cria a cortina de sombra ao redor da caixa branca.



**Análise do Calendário em CSS Grid (`.cal-grid`)**

* `display: grid;`:
* *O que faz*: Habilita o contexto de grid no container da agenda.


* `grid-template-columns: repeat(7, 1fr);`:
* *O que faz*: Divide a largura total disponível do calendário em **7 colunas idênticas**. É o padrão perfeito para mapear os dias da semana (Domingo a Sábado).

---

**Passo a Passo: Configuração do Projeto no VS Code**

1. **Criar a pasta do projeto**:
* Crie a pasta `bibliotecasenac` e abra-a no Visual Studio Code.


2. **Adicionar os ativos visuais**:
* Baixe a imagem da logo do Senac, renomeie o arquivo para `logo_senac.png` e salve-o diretamente na pasta do projeto.


3. **Criar os arquivos de código**:
* Crie o arquivo de marcação `bibliotecasenac.html`.
* Crie a folha de estilos `style.css`.
* Crie um arquivo em branco chamado `script.js` (que receberá o código das funções de evento e preenchimento dinâmico posteriormente).


4. **Validar as conexões**:
* No `<head>` de `bibliotecasenac.html`, confirme o vínculo do CSS via `<link rel="stylesheet" href="style.css">`.
* Antes do fechamento de `</body>`, confirme o vínculo do script via `<script src="script.js"></script>`.

---

## Tabelas Comparativas

**Tabela 1: Modelos de Layout no CSS (Grid vs. Flexbox)**

| Critério | CSS Grid (`display: grid`) | CSS Flexbox (`display: flex`) |
| --- | --- | --- |
| **Dimensão de Layout** | **2D (Bidimensional)**: Controla linhas e colunas ao mesmo tempo. | **1D (Unidimensional)**: Controla o alinhamento em linha OU em coluna. |
| **Direcionamento do Design** | *Grid-first* (Ideal para criar a estrutura antes do conteúdo). | *Content-first* (Ideal para alinhar elementos dinâmicos). |
| **Melhor Aplicação no Projeto** | Montar a grade de 7 colunas do calendário (`.cal-grid`). | Alinhar os links da barra de navegação (`nav ul`) e cabeçalho (`header`). |

**Tabela 2: Camadas de Exibição no Front-End**

| Estrutura | Propriedade CSS Chave | Posição no Documento | Função Principal |
| --- | --- | --- | --- |
| **Fluxo Normal** | `position: static` | Segue a ordem natural das tags HTML. | Exibir blocos de texto, seções e rodapés. |
| **Camada Sobreposta (Modal)** | `position: fixed` + `z-index: 1000` | Flutua fixo acima de todos os elementos da tela. | Exibir avisos e detalhes de eventos sem trocar de página. |

---

## Erros Comuns e Cuidados

1. **Confundir a propriedade de exibição CSS `display` com o valor de alinhamento Flexbox**:
* ❌ *Incorreto*: `header { display: space-between; }` (`space-between` não é um tipo válido de `display`).
* ✔️ *Correto*: `header { display: flex; justify-content: space-between; align-items: center; }`.


2. **Utilizar o atributo incorreto em rótulos de formulário (`<label>`)**:
* ❌ *Incorreto*: `<label form="nome">Seu Nome:</label>`
* ✔️ *Correto*: `<label for="nome">Seu Nome:</label>` (O atributo correto para associar o rótulo ao `id` do input é `for`).


3. **Esquecer o `z-index` na declaração de Modais**:
* Se o `.modal` não tiver um `z-index` maior do que os outros elementos da página com `position: relative` ou `fixed`, o conteúdo da página poderá vazar e cobrir o modal.

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Preparando o DOM para o JavaScript**

Nesta aula, construímos a base de marcação HTML e os estilos CSS. Para que o JavaScript funcione na próxima etapa, garantimos que os elementos possuam **IDs exclusivos** onde a manipulação de DOM acontecerá:

* `document.getElementById('calendar')`: Onde o JS irá criar as divs dos dias via laço de repetição (`loop`).
* `document.getElementById('modal')`: Onde o JS vai alterar a propriedade estilo de `display: none` para `display: block`.
* `fecharModal()`: Função que será declarada no arquivo `script.js` para reverter o modal para `display: none`.

---

## Guia Rápido de Memorização

* **Criar Calendário de 7 Colunas**: `.grade { display: grid; grid-template-columns: repeat(7, 1fr); gap: 5px; }`
* **Criar Fundo de Modal**: `.modal { display: none; position: fixed; z-index: 1000; width: 100%; height: 100%; background: rgba(0,0,0,0.5); }`
* **Vincular Label ao Input**: `<label for="campo-id">` com `<input id="campo-id">`
* **Botão de Fechar Modal (Símbolo X)**: `<span class="close">&times;</span>`
* **Limpar Margens Globais**: `body { margin: 0; font-family: Arial, sans-serif; }`

---

**Resumo Relâmpago**

1. O projeto da Biblioteca Senac integra recursos semânticos do HTML5 com layouts modernos em CSS.
2. O CSS Grid é ativado com `display: grid` e é o modelo ideal para organizar a estrutura bidimensional do calendário.
3. A regra `grid-template-columns: repeat(7, 1fr)` divide o contêiner em 7 colunas iguais para os dias da semana.
4. Um Modal é uma estrutura sobreposta usada para exibir avisos e detalhes sem redirecionar o usuário.
5. O Modal permanece oculto com `display: none` até ser disparado por uma ação ou clique do usuário.
6. A propriedade `position: fixed` com `z-index: 1000` fixa o modal por cima de todos os elementos visíveis do site.
7. A cortina escura do modal é criada usando a função de cor com transparência `rgba(0, 0, 0, 0.5)`.
8. O atributo `for` do elemento `<label>` deve ser idêntico ao `id` do `<input>` correspondente para fins de acessibilidade.
9. A propriedade `justify-content: space-between` no Flexbox alinha a marca/logo de um lado e o menu do outro.
10. O HTML e o CSS fornecem a estrutura e os identificadores (`id`) que serão manipulados dynamicamente pelo JavaScript.

---

# JavaScript Dinâmico: Manipulação do DOM, Eventos, Calendário Interativo e Modais no Projeto Biblioteca Senac

**Visão Geral**

Nesta aula, dei vida à interface da **Biblioteca Senac Tatuapé** que estruturamos em HTML e CSS nas aulas anteriores. Utilizando o **JavaScript (JS)**, transformei elementos estáticos em uma aplicação web interativa e funcional.

Aprendi a capturar o envio de formulários sem recarregar a página, a manipular o **DOM (Document Object Model)** para adicionar itens dinamicamente a uma lista, a construir um **calendário mensal navegável completo** com cálculo automático de dias e a integrar **caixas de diálogo flutuantes (modais)** ativadas por cliques em eventos cadastrados.

---

**Entendendo o Conceito**

## Manipulação do DOM e Manipulação de Eventos

* **Conceito simples**: Se o HTML é a estrutura da página e o CSS é a pintura, o JavaScript é o motor de controle. Ele escuta as ações do usuário (como cliques e envios de formulário) e altera o texto, as cores ou insere novos elementos na tela em tempo real.
* **Definição técnica**: O **DOM (Document Object Model)** é uma interface de programação que representa o documento HTML como uma árvore de objetos. O JavaScript utiliza essa estrutura para escutar eventos (`addEventListener`), ler valores de campos (`value`), criar novos nós (`createElement`) e alterar propriedades visuais sem a necessidade de recarregar o navegador.
* **Analogia**: Pense no HTML e CSS como uma **maquete de papelão de uma casa**. Sem JavaScript, a maquete é estática. Com o JavaScript, colocamos fios e um controle remoto: quando apertamos um botão no controle (evento), uma lâmpada da maquete acende ou uma porta abre (manipulação do DOM).

```
[ Usuário digita no formulário e clica "Enviar" ]
                       │
                       ▼
         e.preventDefault() (Evita o recarregamento)
                       │
                       ▼
       document.createElement("li") (Cria item no JS)
                       │
                       ▼
       lista.appendChild(item) (Insere no HTML visível)

```

---

**Conceitos Fundamentais**

## Captura e Manipulação do DOM

* `document.getElementById("id")`: Busca e seleciona um elemento do HTML pelo seu atributo de identificação único.
* `.addEventListener("submit", function(e) { ... })`: Registra um "ouvinte" que dispara uma função quando o evento especificado (no caso, o envio de um formulário) acontece.
* `e.preventDefault()`: Interrompe o comportamento padrão do navegador (que seria enviar os dados via requisição HTTP e recarregar a página), permitindo processar tudo via script na mesma tela.
* `document.createElement("tag")`: Cria um novo elemento HTML na memória do navegador.
* `container.appendChild(novoElemento)`: Insere o elemento criado na memória como filho final do container selecionado no HTML.

## Manipulação de Datas em JavaScript (`Date`)

O objeto nativo `Date` gerencia operações com datas e horários:

* `new Date(ano, mes)`: Cria um objeto de data apontando para o primeiro dia daquele mês. Em JS, os meses são contados de **0 (Janeiro)** a **11 (Dezembro)**.
* `new Date(ano, mes, 1).getDay()`: Retorna em qual dia da semana o mês começa (0 = Domingo, 1 = Segunda, ..., 6 = Sábado).
* `new Date(ano, mes + 1, 0).getDate()`: **Truque do último dia**: ao passar o dia `0` do mês seguinte, o JS calcula automaticamente o último dia do mês atual (ex: 28, 30 ou 31).
* `String(valor).padStart(2, "0")`: Preenche uma string à esquerda com o caractere especificado até atingir o tamanho desejado (ex: transforma o número `5` na string `"05"`).

## Iteração e Seleção de Dados em Arrays

* Array de Objetos: Guarda coleções estruturadas contendo chave e valor (ex: `{ data: "2027-02-15", titulo: "...", descricao: "..." }`).
* `.find(condicao)`: Percorre a lista e retorna o primeiro elemento que atende à condição de busca (usado para verificar se o dia da grade possui um evento correspondente).

---

### Código / Exemplos Práticos

Abaixo está o arquivo `script.js` completo, corrigido, formatado e com todos os recursos de interatividade devidamente integrados.

**Arquivo: `script.js`**

```javascript
/* =================================================== */
/* 1. CADASTRO DE INDICAÇÕES DE LIVROS                 */
/* =================================================== */

// Escuta o envio do formulário de indicação
document.getElementById("form-indicacao").addEventListener("submit", function(e) {
    // Evita o recarregamento padrão da página ao enviar
    e.preventDefault();

    // Captura os valores digitados nos campos de texto
    const nome = document.getElementById("nome").value;
    const livro = document.getElementById("livro").value;

    // Seleciona a lista ul onde as indicações serão exibidas
    const lista = document.getElementById("lista-indicacoes");

    // Cria um novo item de lista <li> dinamicamente
    const item = document.createElement("li");
    item.textContent = `${nome} indicou: ${livro}`;

    // Adiciona o novo <li> dentro da <ul> no HTML
    lista.appendChild(item);

    // Limpa os campos do formulário para a próxima indicação
    document.getElementById("form-indicacao").reset();
});


/* =================================================== */
/* 2. BASE DE DADOS DE EVENTOS DA BIBLIOTECA (2027)    */
/* =================================================== */

const eventos2027 = [
    { 
        data: "2027-02-15", 
        titulo: "Semana de Jogos de Tabuleiro",
        descricao: "Venha participar de partidas abertas de Catan, Carcassonne e xadrez na sala principal da biblioteca."
    },
    { 
        data: "2027-03-10", 
        titulo: "Oficina de Pesquisa Acadêmica",
        descricao: "Aprenda a utilizar bases de dados científicas e as normas ABNT para trabalhos de conclusão de curso."
    },
    { 
        data: "2027-05-20", 
        titulo: "Clube de Leitura - Machado de Assis",
        descricao: "Debate focado na obra 'Dom Casmurro' e no contexto do Realismo no Brasil."
    },
    { 
        data: "2027-08-05", 
        titulo: "Campeonato de Videogame",
        descricao: "Torneio de jogos esportivos e de luta no espaço multimídia com premiação para o top 3."
    },
    { 
        data: "2027-10-12", 
        titulo: "Dia das Crianças - Atividades Especiais",
        descricao: "Contação de histórias, oficinas de pintura e troca de livros infantis durante todo o dia."
    },
    { 
        data: "2027-11-25", 
        titulo: "Feira Literária Senac Tatuapé",
        descricao: "Exposição de projetos de alunos, presença de autores convidados e sessões de autógrafos."
    }
];


/* =================================================== */
/* 3. LÓGICA DE CONSTRUÇÃO DO CALENDÁRIO               */
/* =================================================== */

let mesAtual = 0;  // Janeiro = 0, Fevereiro = 1...
let anoAtual = 2027;

function gerarCalendario(mes, ano) {
    const calendario = document.getElementById("calendar");
    
    // Limpa o conteúdo anterior do calendário antes de desenhar o novo mês
    calendario.innerHTML = "";

    const data = new Date(ano, mes);
    const primeiroDia = new Date(ano, mes, 1).getDay();           // Dia da semana do dia 1 (0-6)
    const diasNoMes = new Date(ano, mes + 1, 0).getDate();         // Total de dias no mês selecionado

    // 3.1. Criação do Cabeçalho de Navegação (Mês/Ano e Botões de Troca)
    const header = document.createElement("div");
    header.className = "cal-header";
    header.innerHTML = `
        <button onclick="mudarMes(-1)">⇦</button>
        <span>${data.toLocaleString("pt-BR", { month: "long" }).toUpperCase()} ${ano}</span>
        <button onclick="mudarMes(1)">⇨</button>
    `;
    calendario.appendChild(header);

    // 3.2. Criação da Grade do Calendário
    const grid = document.createElement("div");
    grid.className = "cal-grid";

    // 3.3. Inserção dos Dias da Semana no Cabeçalho da Grade
    const diasSemana = ["Dom", "Seg", "Ter", "Qua", "Qui", "Sex", "Sáb"];
    diasSemana.forEach(d => {
        const dia = document.createElement("div");
        dia.className = "cal-dia semana";
        dia.textContent = d;
        grid.appendChild(dia);
    });

    // 3.4. Preenchimento de Células Vazias antes do 1º dia do Mês
    for (let i = 0; i < primeiroDia; i++) {
        const vazio = document.createElement("div");
        vazio.className = "cal-dia vazio";
        grid.appendChild(vazio);
    }

    // 3.5. Renderização dos Dias do Mês e Mapeamento de Eventos
    for (let dia = 1; dia <= diasNoMes; dia++) {
        const cell = document.createElement("div");
        cell.className = "cal-dia";
        cell.textContent = dia;

        // Formata a data atual da célula no formato YYYY-MM-DD
        const dataStr = `${ano}-${String(mes + 1).padStart(2, "0")}-${String(dia).padStart(2, "0")}`;

        // Verifica se existe um evento cadastrado para esta data exata
        const evento = eventos2027.find(e => e.data === dataStr);

        if (evento) {
            cell.classList.add("evento");
            cell.title = evento.titulo;
            
            // Atribui o evento de clique na célula para abrir a janela Modal
            cell.addEventListener("click", () => abrirModal(evento));
        }

        grid.appendChild(cell);
    }

    // Adiciona a grade completa ao container do calendário
    calendario.appendChild(grid);
}

// Função para avançar ou voltar os meses no calendário
function mudarMes(delta) {
    mesAtual += delta;

    if (mesAtual < 0) {
        mesAtual = 11;
        anoAtual--;
    } else if (mesAtual > 11) {
        mesAtual = 0;
        anoAtual++;
    }

    gerarCalendario(mesAtual, anoAtual);
}


/* =================================================== */
/* 4. CONTROLE DA JANELA MODAL (FLUTUANTE)             */
/* =================================================== */

// Abre a janela modal e preenche com as informações do evento clicado
function abrirModal(evento) {
    const modal = document.getElementById("modal");

    // Converte a data do formato YYYY-MM-DD para o formato brasileiro DD/MM/YYYY
    const partesData = evento.data.split("-");
    const dataFormatada = `${partesData[2]}/${partesData[1]}/${partesData[0]}`;

    document.getElementById("modal-titulo").textContent = evento.titulo;
    document.getElementById("modal-data").textContent = dataFormatada;
    document.getElementById("modal-descricao").textContent = evento.descricao;

    modal.style.display = "block";
}

// Esconde a janela modal
function fecharModal() {
    document.getElementById("modal").style.display = "none";
}


/* =================================================== */
/* 5. INICIALIZAÇÃO DA APLICAÇÃO                       */
/* =================================================== */

// Renderiza o calendário inicial ao carregar o arquivo JS
gerarCalendario(mesAtual, anoAtual);

```

---

**Desmontando o Código**

**Análise do Cadastro de Indicações (`form-indicacao`)**

* `e.preventDefault()`:
* *O que faz*: Bloqueia a ação padrão do evento `submit`.
* *Por que está ali*: Sem essa linha, ao clicar no botão "Enviar", o navegador atualizaria a tela e os dados digitados sumiriam antes de irem para a lista.


* `document.createElement("li")` e `lista.appendChild(item)`:
* *O que faz*: Fabrica uma nova tag `<li>` no motor do JS, adiciona o texto descritivo e a anexa como um elemento visível dentro da `<ul>` do HTML.

**Análise do Gerador do Calendário (`gerarCalendario`)**

* `const primeiroDia = new Date(ano, mes, 1).getDay()`:
* *O que faz*: Descobre o dia da semana em que o dia 1 cai (ex: se o dia 1 for uma quarta-feira, `getDay()` retorna `3`).
* *Resultado*: O laço de repetição seguinte cria 3 células transparentes com a classe `cal-dia vazio` para empurrar o dia 1 exatamente para a coluna de quarta-feira na grade CSS Grid.


* `const diasNoMes = new Date(ano, mes + 1, 0).getDate()`:
* *O que faz*: Descobre quantos dias aquele mês possui. O valor `0` indica o último dia do mês anterior ao especificado (`mes + 1`).


* `String(mes + 1).padStart(2, "0")`:
* *O que faz*: Adiciona o número `1` ao mês (pois o mês no JS começa em 0) e garante que ele tenha 2 dígitos. O mês `2` vira a string `"02"`, combinando perfeitamente com o padrão de data `"2027-02-15"`.


* `cell.addEventListener("click", () => abrirModal(evento))`:
* *O que faz*: Conecta a célula do dia no calendário à função `abrirModal`, repassando o objeto do evento correspondente quando o usuário clica sobre ela.

---

**Passo a Passo: Funcionamento da Renderização do Calendário**

1. **Reset do Container**: A função inicia executando `calendario.innerHTML = ""` para limpar qualquer mês que estivesse desenhado anteriormente.
2. **Cálculo da Data**: Obtém o dia da semana inicial (`primeiroDia`) e o total de dias do mês (`diasNoMes`).
3. **Desenho do Cabeçalho**: Cria a barra com os botões `⇦` e `⇨` e exibe o nome do mês por extenso usando `toLocaleString("pt-BR")`.
4. **Alinhamento da Grade**: Insere as caixas vazias necessárias no início para alinhar os dias com os nomes da semana.
5. **Varredura e Mapeamento**:
* O laço `for` roda de `1` até `diasNoMes`.
* A cada dia, monta a string da data e busca no array `eventos2027` via `.find()`.
* Se um evento for encontrado, aplica a classe `.evento` (que deixa a caixa amarela) e registra a função de clique para abrir o Modal.

6. **Inserção no DOM**: Conecta a grade gerada dentro da `<div id="calendar">` na tela.

---

## Tabelas Comparativas

**Tabela 1: Métodos de Manipulação do DOM**

| Método | Para que serve? | Retorno / Resultado |
| --- | --- | --- |
| `document.getElementById("id")` | Seleciona um elemento único pelo atributo ID. | O objeto do elemento HTML. |
| `document.createElement("tag")` | Instancia um novo nó de elemento na memória. | Um elemento HTML "órfão" não visível ainda. |
| `pai.appendChild(filho)` | Insere um nó como último filho dentro de outro. | Exibe o elemento filho na página visível. |
| `elemento.textContent` | Altera ou lê apenas o texto interno do elemento. | Texto puro sem interpretar tags HTML. |
| `elemento.innerHTML` | Altera ou lê todo a marcação HTML interna. | Interpreta e desenha tags HTML passadas em string. |

**Tabela 2: Métodos do Objeto `Date` em JavaScript**

| Método | O que retorna? | Exemplo de Retorno |
| --- | --- | --- |
| `getDate()` | O **dia do mês** (1 a 31). | `15` |
| `getDay()` | O **dia da semana** (0 = Domingo, 6 = Sábado). | `1` (Segunda-feira) |
| `getMonth()` | O **mês do ano** (0 = Janeiro, 11 = Dezembro). | `1` (Fevereiro) |
| `getFullYear()` | O **ano** com quatro dígitos. | `2027` |
| `toLocaleString()` | A data/mês formatada segundo um local (idioma). | `"fevereiro"` |

---

## Erros Comuns e Cuidados

1. **Não utilizar `e.preventDefault()` em formulários**:
* ❌ *Incorreto*: Processar o formulário diretamente no `submit` sem o parâmetro e a instrução de cancelamento. A página recarrega e a indicação inserida é perdida imediatamente.
* ✔️ *Correto*: Incluir `e.preventDefault()` na primeira linha da função de evento.


2. **Confusão com o índice base zero dos meses em JS**:
* ❌ *Incorreto*: Tratar Janeiro como mês `1` e Dezembro como mês `12` na criação da data `new Date(2027, 1, 1)`.
* ✔️ *Correto*: Lembrar que Janeiro é `0` e Fevereiro é `1`. Ao converter para string ISO, deve-se somar `1`: `mes + 1`.


3. **Tentar ler propriedades inexistentes em objetos**:
* ❌ *Incorreto*: Chamar `evento.descricao` quando o objeto no array possui apenas `{ data: "...", titulo: "..." }`. A tela exibirá a palavra `undefined`.
* ✔️ *Correto*: Garantir que todos os objetos do array possuam todas as propriedades acessadas pela função.


4. **Não limpar o container ao redesenhar o calendário**:
* Se a instrução `calendario.innerHTML = ""` for omitida na função `gerarCalendario()`, o novo mês renderizado será colado abaixo do mês antigo em vez de substituí-lo.

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Fechando o Modal ao Clicar Fora da Caixa**

Uma boa prática universal de UX (Experiência do Usuário) em Modais é permitir que o usuário feche a janela não apenas clicando no botão `[X]`, mas também clicando em qualquer lugar do fundo escuro transparente. Podemos adicionar essa funcionalidade com o seguinte trecho:

```javascript
// Fecha a modal se o usuário clicar no fundo escuro fora do conteúdo
window.addEventListener("click", function(e) {
    const modal = document.getElementById("modal");
    if (e.target === modal) {
        fecharModal();
    }
});

```

**Template Literals (Interpolação de Strings)**

O uso de crases (```) em vez de aspas permite interpolar variáveis diretamente no texto usando a sintaxe `${variavel}`, além de permitir a escrita de código HTML em múltiplas linhas, mantendo a leitura limpa e moderna.

---

## Guia Rápido de Memorização

* **Cancelar Recarregamento de Formulário**: `e.preventDefault()`.
* **Criar Elemento em Memória**: `document.createElement("tag")`.
* **Inserir Filho no DOM**: `pai.appendChild(filho)`.
* **Pegar Último Dia do Mês**: `new Date(ano, mes + 1, 0).getDate()`.
* **Formatar Número com Zero à Esquerda**: `String(num).padStart(2, '0')`.
* **Buscar Item em Array**: `array.find(item => item.propriedade === valor)`.
* **Exibir Modal**: `modal.style.display = "block"`.
* **Ocultar Modal**: `modal.style.display = "none"`.

---

**Resumo Relâmpago**

1. O JavaScript é a linguagem responsável por adicionar interatividade e lógica dinâmica ao HTML e CSS.
2. O método `addEventListener` registra escutadores de eventos como envios de formulários e cliques de mouse.
3. O comando `e.preventDefault()` impede o recarregamento da página durante a submissão de formulários.
4. Os métodos `createElement` e `appendChild` criam e inserem novos elementos no DOM dinamicamente.
5. No objeto `Date` do JS, os meses são indexados de 0 (Janeiro) a 11 (Dezembro).
6. O truque `new Date(ano, mes + 1, 0).getDate()` retorna o número exato de dias do mês atual.
7. O método `padStart(2, "0")` padroniza números de um dígito para o formato de dois caracteres (ex: "05").
8. O método de array `.find()` localiza um objeto específico correspondente à data atual da célula.
9. Janelas Modais têm sua visibilidade alternada manipulando a propriedade `style.display` para `block` ou `none`.
10. O projeto conecta a marcação HTML aos eventos JS para criar um portal funcional e interativo.

---

# E-Commerce Multi-páginas: Estrutura HTML5, Componentes Globais, Vitrines Temáticas e Painéis de Gestão

**Visão Geral**

Nesta aula, avancei para o desenvolvimento de uma aplicação web completa de e-commerce multi-páginas: a **StyleStore**. Desenvolvi a arquitetura front-end de uma loja virtual moderna, dividida em páginas públicas de navegação (Home, Feminina, Masculina e Infantil) e áreas restritas com controle de sessão (Área do Cliente e Painel do Vendedor).

Compreendi como estruturar componentes reaproveitáveis (como o cabeçalho global, a vitrine de produtos, o carrinho de compras flutuante e o modal de finalização de pedidos) mantendo a consistência da interface entre diferentes telas. Além disso, preparei o HTML para interações avançadas em JavaScript, como carrossel automatizado de banners, renderização dinâmica de produtos por categoria, manipulação de estado do carrinho e exportação de relatórios em CSV, Excel e PDF.

---

**Entendendo o Conceito**

## Arquitetura de E-Commerce Multi-páginas (MPA)

* **Conceito simples**: É a estrutura tradicional de uma loja online em que cada seção principal (capa, roupas femininas, roupas masculinas, área de login) possui seu próprio arquivo HTML. No entanto, o visual e as funcionalidades essenciais (como o carrinho de compras) continuam funcionando da mesma forma em todas as telas.
* **Definição técnica**: Em uma aplicação multi-páginas (*Multi-Page Application - MPA*), o navegador realiza uma requisição HTTP para carregar um novo documento HTML a cada mudança de rota no menu de navegação. Para garantir a continuidade da experiência, os scripts globais (`main.js`) e as folhas de estilo universais (`style.css`) são compartilhados por todos os arquivos HTML, mantendo dados persistentes (como itens do carrinho ou estado da sessão) via armazenamento local do navegador (*LocalStorage*).
* **Analogia**: Pense em um **shopping center físico**. Cada página HTML (`feminina.html`, `masculina.html`) é uma ala ou andar diferente do shopping. O cabeçalho é a fachada do prédio (igual em todas as entradas), e o carrinho flutuante é o seu **carrinho de compras de rodinhas**, que você leva junto ao caminhar por qualquer andar do estabelecimento.

```
┌────────────────────────────────────────────────────────────────────────┐
│  HEADER GLOBAL (Style Store + Links de Navegação com Classe Active)    │
├────────────────────────────────────────────────────────────────────────┤
│  PÁGINAS DO SISTEMA:                                                   │
│  ├─ index.html     -> Carrossel Banners + Destaques da Loja           │
│  ├─ feminina.html  -> Vitrine Específica da Coleção Feminina           │
│  ├─ masculina.html -> Vitrine Específica da Coleção Masculina           │
│  ├─ infantil.html  -> Vitrine Específica da Coleção Infantil           │
│  ├─ cliente.html   -> Login + Histórico de Pedidos Pessoais            │
│  └─ vendedor.html  -> Login + Dashboard + Exportação de Relatórios    │
├────────────────────────────────────────────────────────────────────────┤
│  COMPONENTES FIXOS EM TODAS AS PÁGINAS:                                │
│  ├─ Carrinho Flutuante com Contador (#carrinho-qtd)                    │
│  └─ Modal de Checkout (#modal-carrinho)                                │
└────────────────────────────────────────────────────────────────────────┘

```

---

**Conceitos Fundamentais**

## Organização de Arquivos e Pastas do Projeto

Para garantir a manutenibilidade do código em projetos de médio e grande porte, dividi os ativos em diretórios bem definidos dentro da pasta raiz `loja/`:

* `css/`: Guarda as folhas de estilo globais (`style.css`).
* `js/`: Armazena a lógica de negócios, manipuladores de eventos e funções auxiliares (`main.js`).
* `img/`: Armazena os banners publicitários e imagens de produtos da loja.

## Indicador de Página Ativa (`class="active"`)

Nos links de navegação dentro do `<header>`, utilizou-se a classe `active` para indicar ao cliente exatamente em qual seção da loja ele se encontra. Isso melhora a usabilidade e a experiência do usuário (UX).

## Componente de Carrossel de Banners (`onmouseenter` e `onmouseleave`)

Na página principal (`index.html`), o banner promocional possui manipuladores de eventos inline para controle da temporização do carrossel:

* `onmouseenter="pausarCarrossel()"`: Pausa a rotação automática de slides quando o usuário passa o ponteiro do mouse sobre o banner para ler uma promoção.
* `onmouseleave="iniciarCarrosselAuto()"`: Retoma a transição automática assim que o mouse sai da área do banner.

## Controle de Exibição de Painéis por Autenticação

Nas telas `cliente.html` e `vendedor.html`, os formulários de login (`#box-login`) e os painéis administrativos (`#painel-cliente` e `#painel-vendedor`) coexistem no mesmo arquivo HTML. Inicialmente, o painel recebe a classe CSS `painel-escondido` (`display: none`). Após a validação das credenciais pelo JavaScript, o formulário é ocultado e o painel torna-se visível.

## Ciclo de Vida da Página (`DOMContentLoaded`)

Todos os scripts inline utilizam o evento `DOMContentLoaded`. Isso garante que o JavaScript só tente buscar elementos no DOM (como contêineres de produtos ou botões) após todo o HTML da página ter sido completamente lido e construído pela árvore do navegador.

---

### Código / Exemplos Práticos

Abaixo estão os 6 arquivos HTML que compõem a estrutura completa da **StyleStore**, com todas as correções técnicas de caminhos, links ativos, nomes de arquivos e chamadas de scripts devidamente padronizados.

**Arquivo 1: `index.html` (Página Principal)**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Home</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html" class="active">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="container">
        <!-- Banner Carrossel com Imagens Promocionais -->
        <section class="carrossel-container" onmouseenter="pausarCarrossel()" onmouseleave="iniciarCarrosselAuto()">
            <div class="carrossel-wrapper" id="carrossel-slides">
                <!-- Slides gerados automaticamente pelo JS -->
            </div>
            <!-- Botões de Navegação Anterior/Próximo -->
            <button class="carrossel-btn btn-prev" onclick="mudarSlide(-1)" aria-label="Slide Anterior">&#10094;</button>
            <button class="carrossel-btn btn-next" onclick="mudarSlide(1)" aria-label="Próximo Slide">&#10095;</button>

            <!-- Indicadores (Bullets) -->
            <div class="carrossel-indicadores" id="carrossel-indicadores">
                <!-- Bullets gerados dinamicamente -->
            </div>
        </section>

        <!-- Vitrine de Produtos em Destaque -->
        <section>
            <h2 class="titulo-secao">Destaques da Loja</h2>
            <div id="grid-destaque" class="grid-produtos"></div>
        </section>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Projeto Aula Front-End (HTML, CSS, JS)</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            iniciarCarrosselBanners();
            renderizarDestaques();
        });
    </script>

</body>
</html>

```

---

**Arquivo 2: `feminina.html` (Coleção Feminina)**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Feminina</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html" class="active">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Feminina</h2>
        <div id="grid-feminina" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Feminina</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('feminina');
        });
    </script>

</body>
</html>

```

---

**Arquivo 3: `masculina.html` (Coleção Masculina)**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Masculina</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html" class="active">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Masculina</h2>
        <div id="grid-masculina" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Masculina</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('masculina');
        });
    </script>

</body>
</html>

```

---

**Arquivo 4: `infantil.html` (Coleção Infantil)**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Infantil</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html" class="active">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Infantil</h2>
        <div id="grid-infantil" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Infantil</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('infantil');
        });
    </script>

</body>
</html>

```

---

**Arquivo 5: `cliente.html` (Portal do Consumidor)**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Área do Cliente</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html" class="active">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <!-- Formulário de Autenticação -->
        <div id="box-login" class="card-form">
            <h2>Login do Cliente</h2>
            <form onsubmit="realizarLoginCliente(event)">
                <div class="form-group">
                    <label for="cliente-email">E-mail:</label>
                    <input type="email" id="cliente-email" required placeholder="seuemail@exemplo.com">
                </div>
                <div class="form-group">
                    <label for="cliente-senha">Senha:</label>
                    <input type="password" id="cliente-senha" required placeholder="Digite sua senha">
                </div>
                <button type="submit" class="btn-primary btn-block">Entrar</button>
            </form>
        </div>

        <!-- Painel de Acompanhamento (Exibido após Login) -->
        <div id="painel-cliente" class="painel-escondido">
            <div class="topo-painel">
                <h2>Bem-vindo(a), <span id="nome-usuario-logado">Cliente</span>!</h2>
                <button class="btn-secundario" onclick="realizarLogoutCliente()">Sair</button>
            </div>

            <h3 class="subtitulo-painel">Meus Pedidos Realizados</h3>
            <div class="tabela-container">
                <table>
                    <thead>
                        <tr>
                            <th>Nº Pedido</th>
                            <th>Data</th>
                            <th>Item(s)</th>
                            <th>Total</th>
                            <th>Status de Acompanhamento</th>
                        </tr>
                    </thead>
                    <tbody id="tabela-pedidos-cliente"></tbody>
                </table>
            </div>
        </div>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Área do Cliente</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            verificarSessaoCliente();
        });
    </script>

</body>
</html>

```

---

**Arquivo 6: `vendedor.html` (Módulo Administrativo)**

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Área do Vendedor</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store - Painel Gerencial</h1>
            <nav>
                <a href="index.html">Sair do Painel</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <!-- Tela de Login do Vendedor -->
        <div id="box-login-vendedor" class="card-form">
            <h2>Login do Vendedor</h2>
            <form onsubmit="realizarLoginVendedor(event)">
                <div class="form-group">
                    <label for="vendedor-user">Usuário / E-mail:</label>
                    <input type="text" id="vendedor-user" required placeholder="vendedor@loja.com">
                </div>
                <div class="form-group">
                    <label for="vendedor-pass">Senha:</label>
                    <input type="password" id="vendedor-pass" required placeholder="123456">
                </div>
                <button type="submit" class="btn-primary btn-block">Acessar Painel</button>
            </form>
        </div>

        <!-- Dashboard Administrativo (Exibido após o Login) -->
        <div id="painel-vendedor" class="painel-escondido">
            <div class="topo-painel">
                <h2>Painel de Controle de Vendas</h2>
                <button class="btn-secundario" onclick="realizarLogoutVendedor()">Sair</button>
            </div>

            <!-- Botões de Exportação de Relatórios -->
            <section class="card-relatorio">
                <h3>Gerar Relatórios de Vendas</h3>
                <p>Selecione o formato desejado para exportação instantânea:</p>
                <div class="acoes-relatorio">
                    <button class="btn-relatorio btn-csv" onclick="exportarCSV()">Exportar CSV</button>
                    <button class="btn-relatorio btn-excel" onclick="exportarExcel()">Exportar Excel</button>
                    <button class="btn-relatorio btn-pdf" onclick="exportarPDF()">Exportar PDF</button>
                </div>
            </section>

            <!-- Tabela Geral de Vendas para Impressão e Visualização -->
            <section id="area-relatorio-impressao">
                <div class="cabecalhos-relatorio-pdf">
                    <h2>Style Store - Relatório Oficial de Vendas</h2>
                    <p>Emissão: <span id="data-relatorio"></span></p>
                </div>

                <h3>Histórico de Pedidos Registrados</h3>
                <div class="tabela-container">
                    <table>
                        <thead>
                            <tr>
                                <th>ID Pedido</th>
                                <th>Cliente</th>
                                <th>E-mail</th>
                                <th>Data</th>
                                <th>Total (R$)</th>
                                <th>Status</th>
                            </tr>
                        </thead>
                        <tbody id="tabela-vendas-vendedor"></tbody>
                    </table>
                </div>
            </section>
        </div>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Módulo Administrativo</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            verificarSessaoVendedor();
        });
    </script>

</body>
</html>

```

---

**Desmontando o Código**

**Análise dos Carrosséis e Eventos Inline (`index.html`)**

* `onmouseenter="pausarCarrossel()"` e `onmouseleave="iniciarCarrosselAuto()"`:
* *O que faz*: O `onmouseenter` detecta quando o ponteiro do mouse entra na área da `<section>`, disparando uma função JS que pausa o temporizador (`clearInterval`). O `onmouseleave` faz o oposto, reativando o `setInterval`.
* *Por que está ali*: Garante acessibilidade e usabilidade para que o cliente consiga ler o conteúdo dos banners sem que o slide mude involuntariamente.

**Análise da Chamada de Scripts e Funções Específicas por Página**

* Em `index.html`: Chamo `renderizarDestaques()`, preenchendo a div `#grid-destaque`.
* Em `feminina.html`, `masculina.html` e `infantil.html`: Substituí a chamada genérica de destaques por `renderizarCategoria('nome_da_categoria')`. Isso orienta a função JS a filtrar a base de dados de produtos e injetar o HTML apenas dos itens pertencentes àquela categoria no contêiner correspondente (`#grid-feminina`, `#grid-masculina`, `#grid-infantil`).

**Análise da Estrutura da Área Administrativa (`vendedor.html`)**

* `<section id="area-relatorio-impressao">`: Agrupa a tabela e o cabeçalho oficial de relatórios. Essa estrutura com ID dedicado é fundamental para que, ao disparar a função `exportarPDF()`, a biblioteca de geração selecione apenas esse bloco da tela, ignorando os botões de navegação e menus do site.

---

**Passo a Passo: Estruturação Inicial do Projeto no VS Code**

1. **Criar a estrutura de diretórios pelo terminal ou interface**:
* Crie uma pasta principal chamada `loja`.
* Dentro de `loja`, crie três subpastas: `css`, `img` e `js`.


2. **Adicionar os arquivos de mídia**:
* Baixe 6 banners promocionais em formato retangular (ex: `banner1.jpg` a `banner6.jpg`) e coloque-os dentro da pasta `img/`.


3. **Criar os arquivos de código no VS Code**:
* Na raiz da pasta `loja`, crie os arquivos HTML: `index.html`, `feminina.html`, `masculina.html`, `infantil.html`, `cliente.html` e `vendedor.html`.
* Na pasta `css/`, crie o arquivo `style.css`.
* Na pasta `js/`, crie o arquivo `main.js`.


4. **Vincular os arquivos globais nos HTMLs**:
* No `<head>` de cada arquivo HTML, insira o link do CSS: `<link rel="stylesheet" href="css/style.css">`.
* Antes do fechamento da tag `</body>`, insira o script principal: `<script src="js/main.js"></script>`.

---

## Tabelas Comparativas

**Tabela 1: Estrutura das Páginas do E-Commerce StyleStore**

| Arquivo HTML | Função Principal | Elementos Chave | Chamadas no `DOMContentLoaded` |
| --- | --- | --- | --- |
| `index.html` | Portal de entrada e ofertas gerais | Carrossel de Banners + Grid de Destaques | `iniciarCarrosselBanners()`, `renderizarDestaques()` |
| `feminina.html` | Vitrine da Coleção Feminina | Grid de produtos `#grid-feminina` | `renderizarCategoria('feminina')` |
| `masculina.html` | Vitrine da Coleção Masculina | Grid de produtos `#grid-masculina` | `renderizarCategoria('masculina')` |
| `infantil.html` | Vitrine da Coleção Infantil | Grid de produtos `#grid-infantil` | `renderizarCategoria('infantil')` |
| `cliente.html` | Autenticação e acompanhamento de compras | Formulário de Login + Tabela de Pedidos | `verificarSessaoCliente()` |
| `vendedor.html` | Dashboard gerencial e emissão de dados | Login + Tabela Geral + Botões CSV/Excel/PDF | `verificarSessaoVendedor()` |

**Tabela 2: Tipos de Formatos de Exportação do Painel do Vendedor**

| Formato | Botão / Evento | Tipo de Dado Gerado | Vantagem de Uso |
| --- | --- | --- | --- |
| **CSV** | `exportarCSV()` | Arquivo de texto separado por vírgulas (`.csv`) | Leve, compatível com qualquer banco de dados ou planilha. |
| **Excel** | `exportarExcel()` | Planilha formatada em XML/XLSX (`.xls`) | Ideal para contabilidade e análise de vendas em empresas. |
| **PDF** | `exportarPDF()` | Documento impresso / visual (`.pdf`) | Layout fixo para apresentação oficial de relatórios gerenciais. |

---

## Erros Comuns e Cuidados

1. **Erro de digitação no evento de carregamento do DOM**:
* ❌ *Incorreto*: `document.addEventListener('DOMAContentLoader', ...)` (Palavra chave totalmente inválida).
* ✔️ *Correto*: `document.addEventListener('DOMContentLoaded', ...)`.


2. **Navegação com a classe `active` copiada sem alteração**:
* ❌ *Incorreto*: Deixar `<a href="index.html" class="active">Home</a>` em todas as páginas do site.
* ✔️ *Correto*: Mover a classe `active` para o link correspondente à página atual em cada arquivo (ex: em `feminina.html`, a classe `active` deve ficar no link `feminina.html`).


3. **Erros de digitação nos nomes de funções JavaScript**:
* ❌ *Incorreto*: `renderizarDestaqes()` ou `VerificarSessaoCliente()` (com letras faltando ou maiúsculas inconsistentes).
* ✔️ *Correto*: `renderizarDestaques()` e `verificarSessaoCliente()` (respeitando a regra de *camelCase* do JavaScript).


4. **Links para arquivos de páginas inexistentes**:
* ❌ *Incorreto*: Criar o arquivo físico como `femenina.html` e referenciar `<a href="feminina.html">`.
* ✔️ *Correto*: Garantir que os nomes dos arquivos no sistema operacional coincidam 100% com os links definidos na tag `href`.

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Persistência de Dados com `localStorage`**

Em aplicações MPA (Multi-Page Applications), quando mudamos de página (ex: de `index.html` para `feminina.html`), o navegador zera as variáveis da memória RAM. Para evitar que o carrinho de compras se esvazie ao trocar de página, a biblioteca em `main.js` deve utilizar o `localStorage`:

```javascript
// Salvando o carrinho no navegador antes de mudar de página
localStorage.setItem('carrinhoStyleStore', JSON.stringify(carrinho));

// Lendo o carrinho salvo ao carregar qualquer página HTML
const carrinhoSalvo = JSON.parse(localStorage.getItem('carrinhoStyleStore')) || [];

```

**Acessibilidade em Botões de Controle (`aria-label`)**

No componente do carrossel (`index.html`), o uso do atributo `aria-label="Slide Anterior"` nos botões que possuem apenas caracteres especiais (como `&#10094;`) é fundamental para que softwares leitores de tela consigam explicar a função do botão para usuários com deficiência visual.

---

## Guia Rápido de Memorização

* **Evento de Carregamento Seguro do DOM**: `document.addEventListener('DOMContentLoaded', () => { ... });`
* **Vincular CSS na Subpasta**: `<link rel="stylesheet" href="css/style.css">`
* **Vincular JS na Subpasta**: `<script src="js/main.js"></script>`
* **Link Ativo no Menu**: `<a href="pagina.html" class="active">Texto</a>`
* **Mudar Slide no Carrossel**: `<button onclick="mudarSlide(-1)">` ou `<button onclick="mudarSlide(1)">`
* **Submissão de Formulário sem Reload**: `<form onsubmit="funcao(event)">` com `event.preventDefault()` no JS.
* **Ocultar Painel Privado via CSS**: `.painel-escondido { display: none; }`

---

**Resumo Relâmpago**

1. A StyleStore foi estruturada como uma aplicação web de e-commerce multi-páginas (*MPA*) organizada na pasta `loja`.
2. A separação dos arquivos em pastas (`css/`, `img/`, `js/`) garante a organização modular dos recursos do projeto.
3. O cabeçalho e os links de navegação são compartilhados por todas as páginas para manter a consistência visual.
4. A classe `active` no menu indica visualmente a seção exata em que o cliente está navegando.
5. O carrossel de banners da Home utiliza os eventos `onmouseenter` e `onmouseleave` para pausar e retomar a rotação automática.
6. As páginas de categorias (`feminina`, `masculina`, `infantil`) acionam a renderização dinâmica de produtos por filtro.
7. O botão flutuante e o modal do carrinho de compras permanecem acessíveis em todas as páginas públicas do e-commerce.
8. As telas de cliente e vendedor utilizam formulários de autenticação que alternam a exibição dos painéis privados.
9. O painel do vendedor disponibiliza botões para exportação instantânea do histórico de vendas em CSV, Excel e PDF.
10. O evento `DOMContentLoaded` garante a execução segura das funções JavaScript somente após a montagem do DOM.

---

# Arquitetura CSS Avançada: Variáveis, Carrossel Animado, Glassmorphism, Grid Responsivo e Regras de Impressão

**Visão Geral**

Nesta aula, construí toda a folha de estilos global (`style.css`) do projeto **StyleStore**. Essa etapa eleva o visual das seis páginas HTML que estruturamos anteriormente para um nível profissional de interface moderna.

Aprendi a centralizar a identidade visual do sistema utilizando **Variáveis CSS (`:root`)**, a criar um componente de **carrossel de banners** com efeito de vidro fosco (**Glassmorphism**), a montar uma vitrine de produtos adaptável a qualquer resolução usando **CSS Grid responsivo (`auto-fill` e `minmax`)**, a estruturar o modal do carrinho de compras e a configurar uma folha de estilos específica para **impressão e exportação de relatórios em PDF (`@media print`)**.

---

**Entendendo o Conceito**

## Variáveis CSS (`:root`), Glassmorphism e Media Queries de Impressão

* **Variáveis CSS (`:root`)**:
* *Conceito simples*: Funcionam como uma paleta de tintas nomeadas. Em vez de decorar códigos hexadecimais de cores e repeti-los centenas de vezes, damos um nome amigável a cada cor no topo do arquivo. Se precisarmos mudar a cor da loja inteira depois, alteramos em um único lugar.
* *Definição técnica*: São propriedades customizadas (*Custom Properties*) declaradas no escopo global da pseudo-classe `:root` (que referencia o elemento raiz `<html>`) com o prefixo `--` e acessadas em qualquer seletor através da função `var()`.


* **Glassmorphism (Efeito Vidro Fosco)**:
* *Definição técnica*: Estilo visual criado pela combinação de um fundo semitransparente (`rgba`), uma borda fina translúcida e a propriedade `backdrop-filter: blur()`, que desfoca o que está posicionado atrás do elemento.


* **Media Query de Impressão (`@media print`)**:
* *Definição técnica*: Um bloco condicional de CSS que só entra em ação quando o navegador aciona a janela de impressão ou geração de PDF (`window.print()`). Ele permite ocultar menus, botões e rodapés, imprimindo apenas os relatórios desejados.



```
┌─────────────────────────────────────────────────────────────────┐
│ :root { --primary-color: #1a1a2e; --accent-color: #e63946; }    │
│    │                                                            │
│    ├──► header { background: var(--primary-color); }            │
│    ├──► .btn-banner { background: var(--accent-color); }        │
│    └──► .preco { color: var(--accent-color); }                  │
└─────────────────────────────────────────────────────────────────┘

```

---

**Conceitos Fundamentais**

## Reset Global e `box-sizing: border-box`

Por padrão, os navegadores adicionam margens e espaçamentos internos diferentes em cada tag, além de somarem o `padding` e a `border` à largura declarada do elemento (fazendo uma caixa de `200px` ficar maior do que deveria).

* O seletor universal `*` zera `margin` e `padding`.
* `box-sizing: border-box` força o navegador a incluir bordas e preenchimentos internos dentro da medida total de largura e altura, mantendo o cálculo de layout previsível.

## Sticky Footer com Flexbox no `<body>`

Para evitar que o rodapé (`<footer>`) suba e fique flutuando no meio da tela em páginas com pouco conteúdo (como a tela de login), aplicamos três regras combinadas:

1. No `body`: `display: flex; flex-direction: column; min-height: 100vh;` (ocupa no mínimo 100% da altura da tela).
2. No `.container` (`<main>`): `flex: 1;` (cresce dinamicamente para ocupar todo o espaço livre).
3. Resultado: O rodapé é empurrado automaticamente para o final da janela.

## O Segredo do Carrossel Horizontal

Para fazer slides passarem lado a lado dentro de uma janela fixa:

* `.carrossel-container`: Define `overflow: hidden` (esconde os slides que estão fora da área visível) e `position: relative`.
* `.carrossel-wrapper`: Usa `display: flex` para colocar todos os slides em uma fila horizontal contínua e utiliza `transition: transform 0.6s` para deslizar suavemente quando o JavaScript alterar o eixo `translateX`.
* `.carrossel-slide`: Recebe `min-width: 100%` para que cada slide ocupe exatamente a largura inteira do banner por vez.

## Grid de Produtos Totalmente Responsivo

* `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr))`:
* `minmax(250px, 1fr)`: Cada cartão de produto terá **no mínimo** `250px` de largura e crescerá proporcionalmente (`1fr`) até preencher o espaço.
* `auto-fill`: O navegador calcula automaticamente quantas colunas de `250px` cabem na tela atual. Se a tela diminuir (celular), as colunas quebram para a linha de baixo sem precisar de Media Queries extras.

---

### Código / Exemplos Práticos

Abaixo está o arquivo `style.css` completo da pasta `css/`, com todas as classes sincronizadas com os arquivos HTML do projeto, e com os erros de sintaxe, transformações e seletores corrigidos.

**Arquivo: `css/style.css`**

```css
/* =================================================== */
/* CONFIGURAÇÕES GERAIS E VARIÁVEIS                    */
/* =================================================== */
:root {
    --primary-color: #1a1a2e;
    --accent-color: #e63946;
    --bg-color: #f8f9fa;
    --card-bg: #ffffff;
    --text-color: #2b2d42;
    --border-color: #e0e0e0;
    --success-color: #2a9d8f;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: var(--bg-color);
    color: var(--text-color);
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.container {
    width: 100%;
    max-width: 1200px;
    margin: 2rem auto;
    padding: 0 1rem;
    flex: 1;
}

/* =================================================== */
/* CABEÇALHO E NAVEGAÇÃO                               */
/* =================================================== */
header {
    background-color: var(--primary-color);
    color: white;
    padding: 1rem 0;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.header-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

header h1 {
    font-size: 1.8rem;
    letter-spacing: 1px;
}

nav a {
    color: #edf2f4;
    text-decoration: none;
    margin-left: 1.2rem;
    font-weight: 500;
    transition: color 0.3s;
}

nav a:hover,
nav a.active {
    color: var(--accent-color);
}

/* =================================================== */
/* BANNER CARROSSEL                                    */
/* =================================================== */
.carrossel-container {
    position: relative;
    width: 100%;
    max-width: 1200px;
    height: 380px;
    margin-bottom: 2.5rem;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
    background-color: var(--primary-color);
}

.carrossel-wrapper {
    display: flex;
    width: 100%;
    height: 100%;
    transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);
}

.carrossel-slide {
    min-width: 100%;
    height: 100%;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
}

.carrossel-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: absolute;
    top: 0;
    left: 0;
    z-index: 1;
}

/* Efeito Glassmorphism sobre o Banner */
.carrossel-overlay {
    position: relative;
    z-index: 2;
    background: rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(4px);
    padding: 2.2rem 3rem;
    border-radius: 16px;
    text-align: center;
    color: white;
    max-width: 720px;
    margin: 0 1.5rem;
    border: 1px solid rgba(255, 255, 255, 0.25);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.35);
}

.carrossel-overlay h2 {
    font-size: 2.3rem;
    margin-bottom: 0.8rem;
    color: white;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.4);
}

.carrossel-overlay p {
    font-size: 1.15rem;
    margin-bottom: 1.4rem;
    opacity: 0.95;
    line-height: 1.4;
}

.carrossel-overlay .btn-banner {
    display: inline-block;
    background-color: var(--accent-color);
    color: white;
    padding: 0.75rem 1.8rem;
    border-radius: 30px;
    text-decoration: none;
    font-weight: 700;
    font-size: 1rem;
    transition: transform 0.3s, background-color 0.3s, box-shadow 0.3s;
    box-shadow: 0 4px 12px rgba(230, 57, 70, 0.4);
}

.carrossel-overlay .btn-banner:hover {
    background-color: #ff4d5a;
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(230, 57, 70, 0.6);
}

/* Botões Laterais de Navegação do Carrossel */
.carrossel-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(0, 0, 0, 0.45);
    color: white;
    border: 1px solid rgba(255, 255, 255, 0.3);
    font-size: 1.4rem;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    cursor: pointer;
    z-index: 10;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.3s, transform 0.2s;
}

.carrossel-btn:hover {
    background: var(--accent-color);
    transform: translateY(-50%) scale(1.1);
}

.btn-prev { left: 15px; }
.btn-next { right: 15px; }

/* Indicadores (Bullets/Dots) */
.carrossel-indicadores {
    position: absolute;
    bottom: 15px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 10px;
    z-index: 10;
}

.dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background-color: rgba(255, 255, 255, 0.5);
    cursor: pointer;
    transition: all 0.3s ease;
}

.dot.active,
.dot:hover {
    background-color: var(--accent-color);
    transform: scale(1.2);
    width: 26px;
    border-radius: 12px;
}

/* =================================================== */
/* VITRINE DE PRODUTOS                                 */
/* =================================================== */
.titulo-secao {
    font-size: 1.8rem;
    margin-bottom: 1.5rem;
    border-left: 5px solid var(--accent-color);
    padding-left: 0.8rem;
}

.grid-produtos {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 1.8rem;
}

.card-produto {
    background-color: var(--card-bg);
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid var(--border-color);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
    transition: transform 0.3s, box-shadow 0.3s;
    display: flex;
    flex-direction: column;
}

.card-produto:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 20px rgba(0, 0, 0, 0.15);
}

.card-produto img {
    width: 100%;
    height: 260px;
    object-fit: cover;
    background-color: #f0f0f0;
}

.card-info {
    padding: 1.2rem;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.card-info h3 {
    font-size: 1.1rem;
    margin-bottom: 0.5rem;
}

.card-info .preco {
    font-size: 1.3rem;
    font-weight: bold;
    color: var(--accent-color);
    margin: 0.8rem 0;
}

/* =================================================== */
/* BOTÕES GLOBAIS                                      */
/* =================================================== */
.btn-primary {
    background-color: var(--primary-color);
    color: white;
    border: none;
    padding: 0.75rem 1.2rem;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 600;
    transition: background 0.3s;
}

.btn-primary:hover {
    background-color: var(--accent-color);
}

.btn-secundario {
    background-color: #6c757d;
    color: white;
    border: none;
    padding: 0.6rem 1rem;
    border-radius: 6px;
    cursor: pointer;
}

.btn-block {
    width: 100%;
}

/* =================================================== */
/* CARRINHO FLUTUANTE E MODAL DE CHECKOUT              */
/* =================================================== */
.carrinho-flutuante {
    position: fixed;
    bottom: 25px;
    right: 25px;
    background-color: var(--accent-color);
    color: white;
    padding: 1rem 1.6rem;
    border-radius: 50px;
    cursor: pointer;
    font-weight: bold;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.25);
    z-index: 1000;
    transition: transform 0.2s;
}

.carrinho-flutuante:hover {
    transform: scale(1.05);
}

/* Fundo Escuro da Janela Modal */
.modal {
    display: none;
    position: fixed;
    z-index: 2000;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.6);
    align-items: center;
    justify-content: center;
}

.modal-content {
    background: white;
    padding: 2rem;
    border-radius: 12px;
    max-width: 550px;
    width: 90%;
    max-height: 85vh;
    margin: 5% auto;
    display: flex;
    flex-direction: column;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
}

.fechar {
    font-size: 1.8rem;
    cursor: pointer;
    line-height: 1;
}

.carrinho-corpo {
    flex: 1;
    overflow-y: auto;
    margin: 1rem 0;
}

.carrinho-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.8rem 0;
    border-bottom: 1px solid #f0f0f0;
}

.carrinho-rodape {
    border-top: 1px solid var(--border-color);
    padding-top: 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

/* =================================================== */
/* FORMULÁRIOS E PAINÉIS DE GESTÃO                     */
/* =================================================== */
.card-form {
    max-width: 420px;
    margin: 3rem auto;
    background: white;
    padding: 2.5rem;
    border-radius: 12px;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.1);
}

.card-form h2 {
    margin-bottom: 1.5rem;
    text-align: center;
}

.form-group {
    display: block;
    margin-bottom: 1.2rem;
    font-weight: 500;
}

.form-group label {
    display: block;
    margin-bottom: 0.4rem;
}

.form-group input {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid var(--border-color);
    border-radius: 6px;
}

.painel-escondido {
    display: none;
}

.topo-painel {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
}

.subtitulo-painel {
    margin-bottom: 1rem;
}

/* =================================================== */
/* TABELAS E RELATÓRIOS                                */
/* =================================================== */
.tabela-container {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

th, td {
    padding: 1rem;
    text-align: left;
    border-bottom: 1px solid var(--border-color);
}

th {
    background-color: var(--primary-color);
    color: white;
}

.card-relatorio {
    background: white;
    padding: 1.5rem;
    border-radius: 8px;
    margin-bottom: 2rem;
    border: 1px solid var(--border-color);
}

.acoes-relatorio {
    display: flex;
    gap: 1rem;
    margin-top: 1rem;
    flex-wrap: wrap;
}

.btn-relatorio {
    padding: 0.8rem 1.4rem;
    border-radius: 6px;
    border: none;
    color: white;
    font-weight: bold;
    cursor: pointer;
}

.btn-csv { background-color: #2196F3; }
.btn-excel { background-color: #4CAF50; }
.btn-pdf { background-color: #E91E63; }

.cabecalhos-relatorio-pdf {
    display: none;
}

footer {
    background-color: var(--primary-color);
    color: white;
    text-align: center;
    padding: 1.5rem;
    margin-top: 3rem;
}

/* =================================================== */
/* ESTILO EXCLUSIVO PARA IMPRESSÃO / EXPORTAÇÃO PDF    */
/* =================================================== */
@media print {
    body * {
        visibility: hidden;
    }

    #area-relatorio-impressao,
    #area-relatorio-impressao * {
        visibility: visible;
    }

    #area-relatorio-impressao {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
    }

    .cabecalhos-relatorio-pdf {
        display: block;
        margin-bottom: 20px;
        text-align: center;
    }
}

```

---

**Desmontando o Código**

**Análise do Centralizador Matemático (`transform`)**

Nos botões do carrossel e nos indicadores (dots), utilizamos posicionamento absoluto combinado com deslocamento de eixo para centralização exata:

* **Centralização Vertical (`.carrossel-btn`)**:
* `top: 50%`: Empurra a borda superior do botão para a metade exata da altura do banner.
* `transform: translateY(-50%)`: Puxa o botão para cima na metade de sua própria altura, alinhando-o milimetricamente no centro vertical.


* **Centralização Horizontal (`.carrossel-indicadores`)**:
* `left: 50%` + `transform: translateX(-50%)`: Empurra a barra de bolinhas até o meio da tela e puxa metade da sua largura para a esquerda, centralizando-a perfeitamente.

**Análise da Regra de Impressão (`@media print`)**

* `body * { visibility: hidden; }`: Torna invisível absolutamente tudo na tela durante o modo de impressão, mas mantém os espaços reservados na estrutura.
* `#area-relatorio-impressao, #area-relatorio-impressao * { visibility: visible; }`: Reativa a visibilidade apenas para a seção da tabela de vendas e seus elementos filhos.
* `#area-relatorio-impressao { position: absolute; left: 0; top: 0; }`: Move a tabela para o topo esquerdo da folha de papel A4, eliminando espaços em branco deixados pelo cabeçalho oculto.

---

**Passo a Passo: Vinculando e Validando os Estilos**

1. **Criar o arquivo de estilos**:
* Na subpasta `css/` do projeto `loja`, crie o arquivo `style.css`.

2. **Definir o design system no topo**:
* Adicione o bloco `:root` com as variáveis de cores para padronizar todos os botões, cabeçalhos e alertas.

3. **Configurar os layouts de grade**:
* Aplique o modelo Flexbox para alinhamentos lineares (cabeçalho, itens do carrinho, botões) e o modelo CSS Grid para a vitrine responsiva (`.grid-produtos`).

4. **Conferir a integração com o HTML**:
* Abra as páginas HTML (`index.html`, `cliente.html`, `vendedor.html`) no navegador usando a extensão *Live Server* e verifique se o cabeçalho azul-marinho e as regras de alinhamento foram carregados corretamente.

---

## Tabelas Comparativas

**Tabela 1: Funções de Transformação CSS (`translate`, `translateX`, `translateY`)**

| Função CSS | Eixo de Movimento | Comportamento | Caso de Uso no Projeto |
| --- | --- | --- | --- |
| `translate(x, y)` | Horizontal e Vertical | Move o elemento nos dois eixos simultaneamente. | Deslocamentos compostos. |
| `translateX(valor)` | Apenas Horizontal (X) | Valor positivo vai para a direita; negativo para a esquerda. | Centralizar os indicadores de bolinha (`translateX(-50%)`). |
| `translateY(valor)` | Apenas Vertical (Y) | Valor positivo desce; valor negativo sobe o elemento. | Efeito de elevação ao passar o mouse no card (`translateY(-6px)`). |

**Tabela 2: Unidades de Medida Utilizadas no Projeto**

| Unidade | Tipo | Base de Cálculo | Onde foi usada? |
| --- | --- | --- | --- |
| **`rem`** | Relativa | Tamanho da fonte do elemento raiz `<html>` (Padrão = `16px`). | Margens, paddings e fontes (`2rem` = `32px`). |
| **`vh`** | Relativa | Porcentagem da altura total visível da tela (*Viewport Height*). | Altura mínima do site (`100vh`) e limite do modal (`85vh`). |
| **`%`** | Relativa | Porcentagem das dimensões do elemento pai direto. | Largura de imagens (`100%`) e posicionamento (`top: 50%`). |
| **`px`** | Absoluta | Pixels físicos da tela. | Bordas (`1px`), sombras e largura mínima de colunas (`250px`). |

---

## Erros Comuns e Cuidados

1. **Confundir `translate(-6px)` com `translateY(-6px)**`:
* ❌ *Incorreto*: Escrever `transform: translate(-6px)` esperando que o botão ou card suba. Quando passamos apenas 1 parâmetro para `translate()`, o CSS entende que é o **eixo X (horizontal)**, empurrando o elemento para a esquerda!
* ✔️ *Correto*: Usar explicitamente `transform: translateY(-6px)` para movimentar no eixo vertical (subir/descer) e `translateX(-50%)` para o eixo horizontal.

2. **Incompatibilidade de nomes de classes entre o HTML e o CSS**:
* Se no arquivo HTML a classe foi escrita no plural (`class="grid-produtos"`, `class="card-relatorio"`, `class="cabecalhos-relatorio-pdf"`) e no CSS foi escrita no singular (`.grid-produto`, `.card-relatorios`, `.cabecalho-relatorio-pdf`), o navegador ignorará totalmente o estilo daquela seção.

3. **Esquecer de estilizar a classe base `.modal**`:
* No arquivo HTML, o carrinho de compras utiliza `<div id="modal-carrinho" class="modal">`. Se a classe `.modal` não for declarada no `style.css` com `display: none; position: fixed;`, o carrinho aparecerá aberto e quebrado no final da página logo ao abrir o site.

---

* **Adição da Classe `.modal` Ausente**: No rascunho da aula, o estilo do `.modal-content` estava presente, mas a regra principal da janela `.modal` (responsável pelo fundo escuro transparente e por manter o carrinho fechado inicialmente com `display: none`) havia sido omitida. Adicionei a regra completa ao código.
* **Suavização de Sombras**: Ajustei a opacidade exagerada de `rgba(0,0,0, 0.8)` e `0.5` nos formulários e cards de produtos para sombras mais suaves e modernas (`0.1` e `0.08`).

---

## Aprofundamento e Boas Práticas (Conteúdo Complementar)

**Nomenclatura de Variáveis CSS**

No arquivo original da aula, a variável principal foi nomeada com um erro de grafia em inglês: `--prymary-color`. Embora o navegador aceite qualquer nome definido pelo desenvolvedor desde que seja chamado da mesma forma no `var()`, a boa prática profissional é manter a ortografia correta em inglês (`--primary-color`) para facilitar a leitura em equipes de desenvolvimento e evitar erros de digitação.

**Acessibilidade e Foco no Teclado (`:focus`)**

Além do efeito `:hover` (usado com o mouse), é uma boa prática adicionar o estado `:focus-visible` em botões e links de navegação para que usuários que navegam utilizando a tecla `Tab` do teclado consigam visualizar em qual elemento da loja estão posicionados.

---

## Guia Rápido de Memorização

* **Declarar Variável CSS**: `:root { --nome-cor: #1a1a2e; }`
* **Usar Variável CSS**: `color: var(--nome-cor);`
* **Grid Responsivo Automático**: `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));`
* **Efeito Vidro Fosco**: `background: rgba(0, 0, 0, 0.45); backdrop-filter: blur(4px);`
* **Centralizar Verticalmente Absoluto**: `top: 50%; transform: translateY(-50%);`
* **Centralizar Horizontalmente Absoluto**: `left: 50%; transform: translateX(-50%);`
* **Ajustar Imagem sem Distorcer**: `object-fit: cover;`
* **Regras de Impressão PDF**: `@media print { ... }`

---

**Resumo Relâmpago**

1. A pseudo-classe `:root` centraliza variáveis CSS globais de cores para facilitar a manutenção do tema visual.
2. O reset universal com `box-sizing: border-box` padroniza o cálculo de larguras e bordas em todos os navegadores.
3. Combinar `display: flex`, `flex-direction: column` e `min-height: 100vh` no `body` mantém o rodapé fixado no final da tela.
4. O carrossel horizontal utiliza `overflow: hidden` no contêiner e `display: flex` no wrapper para alinhar os slides lado a lado.
5. O efeito Glassmorphism combina fundos translúcidos `rgba` com o desfoque da propriedade `backdrop-filter: blur()`.
6. As funções `translateX` e `translateY` controlam respectivamente deslocamentos nos eixos horizontal e vertical.
7. A regra `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr))` cria vitrines de produtos responsivas sem Media Queries.
8. A propriedade `object-fit: cover` redimensiona imagens de banners e produtos preenchendo o espaço sem distorções.
9. O bloco `@media print` oculta elementos de navegação da tela e formata exclusivamente a tabela de relatórios para impressão em PDF.
10. A precisão na nomenclatura das classes entre HTML e CSS é essencial para que as regras de estilo sejam aplicadas corretamente.
