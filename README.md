## 📚 Biblioteca Horizonte



### Sistema de Gerenciamento de Biblioteca – Biblioteca Horizonte

### 🏛️ Descrição da empresa:

A Biblioteca Horizonte é uma biblioteca comunitária que disponibiliza livros de diferentes gêneros literários para estudantes, professores e demais membros da comunidade. A instituição oferece serviços de empréstimo e devolução de livros mediante o cadastro de seus leitores.
Atualmente, a biblioteca realiza o controle de seu acervo, dos leitores e dos empréstimos por meio de planilhas eletrônicas e registros manuais.
Com o crescimento da quantidade de leitores e livros disponíveis, tornou-se necessário desenvolver um sistema informatizado para centralizar essas informações e facilitar o gerenciamento das atividades da biblioteca.

### 🎯 Problema e necessidade:

O método de gerenciamento atual apresenta dificuldades como duplicidade de informações, perda de registros, dificuldade na identificação de livros disponíveis e falta de controle sobre os prazos de devolução.

Diante desses problemas, a biblioteca necessita de um banco de dados que permita:

-   Cadastrar leitores e suas informações de contato.
-   Emitir carteirinhas de identificação.    
-   Cadastrar livros e seus respectivos autores.    
-   Controlar os exemplares disponíveis no acervo.   
-   Registrar empréstimos e devoluções.    
-   Identificar empréstimos atrasados.   
-   Gerar relatórios para auxiliar na administração da biblioteca.

#### 🧩 Identificação das entidades: 

**Leitor:**  Armazenar os dados dos leitores cadastrados.

**Carteirinha:**  Identificar os leitores da biblioteca.

**Livro:**     Armazenar as informações das obras literárias.

**Autor:**  Armazenar os dados dos autores das obras.


**Exemplar:**  Representar cada unidade física de um livro.


**Empréstimo:**  Registrar os empréstimos e devoluções.


### 📝 Identificação dos atributos:
 **Entidade: Leitor**
**id_leitor:** Chave primária
**nome:** Simples
**cpf:** Simples
**data_nasc:** Simples
**idade:** Derivado
**email:** Simples
**telefone:** Multivalorado
**endereço:** Composto
**data_cadastro:** Simples
O atributo composto endereço será formado por rua, número, bairro, cidade, estado e CEP.
O atributo idade será calculado a partir da data de nascimento.

**Entidade: Carteirinha**
**id_carteirinha:** Chave primária
**numero_carteirinha:** Simples
**data_emissao:** Simples
**data_validade:** Simples

**Entidade: Livro**
**id_livro:** Chave primária
**titulo:** Simples
**isbn:** Simples
**genero:** Simples
**ano_publicacao:** Simples
**editora:** Simples

**Entidade: Exemplar**
**Atributo:** Tipo de atributo
**id_exemplar:** Chave primária
**codigo_tombo:** Simples
**data_aquisicao:** Simples
**estado_conservacao:** Simples

**Entidade: Empréstimo**
**Atributo:** Tipo de atributo
**id_emprestimo:** Chave primária
**data_emprestimo:** Simples
**data_prevista_devolucao:** Simples
**data_devolucao:** Simples
**dias_atraso:** Derivado

 ### Identificação dos relacionamentos: 
Entidades,	Relacionamento ,	Cardinalidade:

 - 1 Leitor **Possui** 1 Carteirinha;  Cardinalidade 1:1
 - 1 Leitor **Realiza** N empréstimos;  Cardinalidade 1:N
 - N livros **são escritos** por N autores;  Cardinalidade N:N
 - 1 Livro **Possui** N exemplares;  Cardinalidade 1:N
 - 1 Exemplar é **registrado** em N empréstimos;  Cardinalidade	1:N

### 🗺️ Modelo conceitual 
![modelo conceitual ](https://i.imgur.com/7ADowGL.jpeg)
### 🧱 Modelo lógico 
![modelo logico](https://i.imgur.com/4TfwtGL.jpeg)

### 🛠️ Modelagem física
![Tabela modelagem física](https://i.imgur.com/IhTIOh9.png)     
#### 💻 Código de criação das tabelas da modelagem física: 
	CREATE SCHEMA biblioteca_horizonte;

	CREATE  TABLE biblioteca_horizonte.leitor(
		id_leitor INT PRIMARY KEY NOT  NULL,
		nome VARCHAR(150)  NOT  NULL,
		cpf VARCHAR(11)  NOT  NULL,
		data_nasc DATE NOT  NULL,
		email VARCHAR(150)  NOT  NULL,
		rua VARCHAR(150)  NOT  NULL,
		numero VARCHAR(10)  NOT  NULL,
		bairro VARCHAR(100)  NOT  NULL,
		cidade VARCHAR(100)  NOT  NULL,
		estado CHAR(2)  NOT  NULL,
		cep VARCHAR(8)  NOT  NULL,
		data_cadastro DATE
	);

	  

	CREATE  TABLE biblioteca_horizonte.telefone_leitor(
		id_telefone INT PRIMARY KEY NOT  NULL,
		id_leitor INT NOT  NULL  UNIQUE  REFERENCES biblioteca_horizonte.leitor(id_leitor),
		telefone VARCHAR(20)  NOT  NULL
	);

	  

	CREATE  TABLE biblioteca_horizonte.carteirinha(
		id_carteirinha INT PRIMARY KEY NOT  NULL,
		id_leitor INT NOT  NULL  REFERENCES biblioteca_horizonte.leitor(id_leitor),
		numero_carteirinha VARCHAR(20)  UNIQUE,
		data_emissao DATE NOT  NULL,
		data_validade DATE NOT  NULL
	);

	  

	CREATE  TABLE biblioteca_horizonte.livro(
		id_livro INT PRIMARY KEY NOT  NULL,
		titulo VARCHAR(200)  NOT  NULL,
		isbn VARCHAR(13)  UNIQUE,
		genero VARCHAR(80)  NOT  NULL,
		ano_publicacao INT NOT  NULL,
		editora VARCHAR(100)  NOT  NULL
	);

	  

	CREATE  TABLE biblioteca_horizonte.autor(
		id_autor INT PRIMARY KEY NOT  NULL,
		nome VARCHAR(150)  NOT  NULL,
		nacionalidade VARCHAR(80)  NOT  NULL,
		data_nascimento DATE NOT  NULL
	);

	  

	CREATE  TABLE biblioteca_horizonte.livro_autor(
		id_livro INT NOT  NULL  REFERENCES biblioteca_horizonte.livro(id_livro),
		id_autor INT NOT  NULL  REFERENCES biblioteca_horizonte.autor(id_autor)
	);

	  

	CREATE  TABLE biblioteca_horizonte.exemplar(
		id_exemplar INT PRIMARY KEY NOT  NULL,
		id_livro INT NOT  NULL  REFERENCES biblioteca_horizonte.Livro(id_livro),
		codigo_tombo VARCHAR(20)  UNIQUE,
		data_aquisicao DATE NOT  NULL,
		estado_conservacao VARCHAR(30)  NOT  NULL
	);

	  

	CREATE  TABLE biblioteca_horizonte.emprestimo(
		id_emprestimo INT PRIMARY KEY NOT  NULL,
		id_leitor INT NOT  NULL  REFERENCES biblioteca_horizonte.Leitor(id_leitor),
		id_exemplar INT NOT  NULL  REFERENCES biblioteca_horizonte.Exemplar(id_exemplar),
		data_emprestimo DATE NOT  NULL,
		data_prevista_devolucao DATE NOT  NULL,
		data_devolucao DATE NULL
	);

##### Código no Supabase:
![codigo table](https://i.imgur.com/f3rkNVe.png)
![codigo table](https://i.imgur.com/iE8SKQg.png)
![codigo table](https://i.imgur.com/ajNv1t6.png)
![codigo table ](https://i.imgur.com/FWy9VNw.png)



### 📦 Dados

##### Quantidade planejada para popular o banco de dados:  5.750 registros.
| Dados | Quantidade | 
| ------------- | ------------- |
|Leitor | 500 |
|Carteirinha | 500 |
|Telefone_Leitor | 750 |
|Livro | 500 |
|Autor | 500 |
|Livro_Autor |750 |
|Exemplar| 1.000 |
|Empréstimo| 1.250 |

##### 📦 Dados populados no Supabase: 
![enter image description here](https://i.imgur.com/QmrAR41.png)
![enter image description here](https://i.imgur.com/s4U7raM.png)
![enter image description here](https://i.imgur.com/PJOv8eB.png)
![enter image description here](https://i.imgur.com/d2zudSs.png)
![enter image description here](https://i.imgur.com/CP4vZn0.png)
![enter image description here](https://i.imgur.com/sHHDZ7G.png)
![enter image description here](https://i.imgur.com/JwJAe6J.png)
![enter image description here](https://i.imgur.com/93UAD7y.png)

        
### 🔄 CRUD
##### ➕ Inserção de dados (INSERT).

![enter image description here](https://i.imgur.com/1mJ5Gzi.png)
##### 🔍 Consulta de dados (SELECT).

![enter image description here](https://i.imgur.com/aT2JXQV.png)
##### ✏️ Atualização de dados (UPDATE).

![enter image description here](https://i.imgur.com/FbreE4m.png)
##### 🗑️ Exclusão de dados (DELETE).

![enter image description here](https://i.imgur.com/GhxOtLW.png)


## 📊 Relatórios: 
Foram desenvolvidas dez consultas SQL com o objetivo de demonstrar o funcionamento dos relacionamentos entre as tabelas e disponibilizar informações relevantes para o gerenciamento da Biblioteca Horizonte.

 1.  Consulta de leitores com empréstimos ativos.
    
2.  Consulta de empréstimos atrasados.
    
3.  Consulta de livros e seus respectivos autores.
    
4.  Consulta de exemplares disponíveis.
    
5.  Consulta de leitores com carteirinhas vencidas.
    
6.  Consulta de empréstimos realizados em determinado período.
    
7.  Consulta dos dez livros mais emprestados.
    
8.  Consulta dos dez leitores que mais realizaram empréstimos.
    
9.  Consulta de leitores maiores de idade e seus contatos.
    
10.  Consulta de exemplares que necessitam de manutenção.

As consultas utilizam os comandos SELECT, WHERE, ORDER BY e JOIN, permitindo a seleção, filtragem, ordenação e integração dos dados armazenados nas diferentes tabelas do banco de dados.

#### 1 – Consultar leitores com empréstimos ativos
**Objetivo:** identificar os leitores que possuem livros emprestados e que ainda não realizaram a devolução.

![enter image description here](https://i.imgur.com/KbHleAe.png)

    SELECT
        l.id_leitor,
        l.nome,
        li.titulo,
        e.data_emprestimo,
        e.data_prevista_devolucao
    FROM biblioteca_horizonte.emprestimo AS e
    JOIN biblioteca_horizonte.leitor AS l
        ON e.id_leitor = l.id_leitor
    JOIN biblioteca_horizonte.exemplar AS ex
        ON e.id_exemplar = ex.id_exemplar
    JOIN biblioteca_horizonte.livro AS li
        ON ex.id_livro = li.id_livro
    WHERE e.data_devolucao IS NULL
    ORDER BY e.data_prevista_devolucao ASC;

#### 2 – Consultar empréstimos atrasados
**Objetivo:** identificar os leitores que não devolveram os livros dentro do prazo estabelecido, apresentando também a quantidade de dias de atraso.

![enter image description here](https://i.imgur.com/VJypbSd.png)


    SELECT
        l.nome,
        l.email,
        li.titulo,
        e.data_emprestimo,
        e.data_prevista_devolucao,
        CURRENT_DATE - e.data_prevista_devolucao AS dias_atraso
    FROM biblioteca_horizonte.emprestimo AS e
    JOIN biblioteca_horizonte.leitor AS l
        ON e.id_leitor = l.id_leitor
    JOIN biblioteca_horizonte.exemplar AS ex
        ON e.id_exemplar = ex.id_exemplar
    JOIN biblioteca_horizonte.livro AS li
        ON ex.id_livro = li.id_livro
    WHERE e.data_devolucao IS NULL
        AND e.data_prevista_devolucao < CURRENT_DATE
    ORDER BY dias_atraso DESC;

#### 3 – Consultar livros e seus respectivos autores
**Objetivo:** apresentar os livros publicados a partir de 2000, juntamente com seus respectivos autores, gêneros literários e editoras.

![enter image description here](https://i.imgur.com/vg0nMb2.png)


    SELECT
        l.id_livro,
        l.titulo,
        a.nome AS nome_autor,
        l.genero,
        l.editora,
        l.ano_publicacao
    FROM biblioteca_horizonte.livro AS l
    JOIN biblioteca_horizonte.livro_autor AS la
        ON l.id_livro = la.id_livro
    JOIN biblioteca_horizonte.autor AS a
        ON la.id_autor = a.id_autor
    WHERE l.ano_publicacao >= 2000
    ORDER BY l.titulo ASC, a.nome ASC;

#### 4 – Consultar exemplares disponíveis
**Objetivo:** identificar os exemplares que não possuem empréstimos ativos e que, do ponto de vista do controle de empréstimos, estão disponíveis no acervo.
![enter image description here](https://i.imgur.com/ozGFOpH.png)

    SELECT
        ex.id_exemplar,
        ex.codigo_tombo,
        l.titulo,
        l.genero,
        ex.estado_conservacao
    FROM biblioteca_horizonte.exemplar AS ex
    JOIN biblioteca_horizonte.livro AS l
        ON ex.id_livro = l.id_livro
    LEFT JOIN biblioteca_horizonte.emprestimo AS e
        ON ex.id_exemplar = e.id_exemplar
        AND e.data_devolucao IS NULL
    WHERE e.id_emprestimo IS NULL
    ORDER BY l.titulo ASC;

#### 5 – Consultar leitores com carteirinhas vencidas
**Objetivo:** identificar os leitores que precisam renovar suas carteirinhas, apresentando suas informações de contato.
![enter image description here](https://i.imgur.com/dn0iWLF.png)

    SELECT
        l.id_leitor,
        l.nome,
        l.email,
        t.telefone,
        c.numero_carteirinha,
        c.data_validade
    FROM biblioteca_horizonte.leitor AS l
    JOIN biblioteca_horizonte.carteirinha AS c
        ON l.id_leitor = c.id_leitor
    LEFT JOIN biblioteca_horizonte.telefone_leitor AS t
        ON l.id_leitor = t.id_leitor
    WHERE c.data_validade < CURRENT_DATE
    ORDER BY c.data_validade ASC;


#### 6 – Consultar empréstimos realizados em determinado período
**Objetivo:** apresentar os empréstimos realizados durante o ano de 2026, permitindo acompanhar a movimentação do acervo da biblioteca.
![enter image description here](https://i.imgur.com/F3xk0GR.png)


    SELECT
        e.id_emprestimo,
        l.nome,
        li.titulo,
        ex.codigo_tombo,
        e.data_emprestimo,
        e.data_prevista_devolucao,
        e.data_devolucao
    FROM biblioteca_horizonte.emprestimo AS e
    JOIN biblioteca_horizonte.leitor AS l
        ON e.id_leitor = l.id_leitor
    JOIN biblioteca_horizonte.exemplar AS ex
        ON e.id_exemplar = ex.id_exemplar
    JOIN biblioteca_horizonte.livro AS li
        ON ex.id_livro = li.id_livro
    WHERE e.data_emprestimo BETWEEN '2026-01-01' AND '2026-12-31'
    ORDER BY e.data_emprestimo DESC;

#### 7 – Consultar os 10 livros mais emprestados
**Objetivo:** identificar os livros mais procurados pelos leitores, auxiliando a biblioteca na tomada de decisões sobre a aquisição de novos exemplares.

![enter image description here](https://i.imgur.com/dc2hf0y.png)

    SELECT
        l.id_livro,
        l.titulo,
        l.genero,
        COUNT(e.id_emprestimo) AS total_emprestimos
    FROM biblioteca_horizonte.livro AS l
    JOIN biblioteca_horizonte.exemplar AS ex
        ON l.id_livro = ex.id_livro
    JOIN biblioteca_horizonte.emprestimo AS e
        ON ex.id_exemplar = e.id_exemplar
    WHERE e.data_emprestimo <= CURRENT_DATE
    GROUP BY
        l.id_livro,
        l.titulo,
        l.genero
    ORDER BY total_emprestimos DESC, l.id_livro ASC
    LIMIT 10;

#### 8 – Consultar os 10 leitores que mais realizaram empréstimos
**Objetivo:** identificar os leitores mais ativos da biblioteca com base na quantidade de empréstimos realizados.

![enter image description here](https://i.imgur.com/H3XZY7H.png)

    SELECT
        l.id_leitor,
        l.nome,
        l.email,
        COUNT(e.id_emprestimo) AS total_emprestimos
    FROM biblioteca_horizonte.leitor AS l
    JOIN biblioteca_horizonte.emprestimo AS e
        ON l.id_leitor = e.id_leitor
    WHERE e.data_emprestimo <= CURRENT_DATE
    GROUP BY
        l.id_leitor,
        l.nome,
        l.email
    ORDER BY total_emprestimos DESC, l.id_leitor ASC
    LIMIT 10;

#### 9 – Consultar leitores maiores de idade e seus contatos
**Objetivo:** identificar os leitores com 18 anos ou mais, apresentando suas informações de contato e idade.

![enter image description here](https://i.imgur.com/fZ95ZgU.png)

    SELECT
        l.id_leitor,
        l.nome,
        l.data_nasc,
        EXTRACT(YEAR FROM AGE(CURRENT_DATE, l.data_nasc)) AS idade,
        l.email,
        t.telefone
    FROM biblioteca_horizonte.leitor AS l
    JOIN biblioteca_horizonte.telefone_leitor AS t
        ON l.id_leitor = t.id_leitor
    WHERE EXTRACT(YEAR FROM AGE(CURRENT_DATE, l.data_nasc)) >= 18
    ORDER BY l.nome ASC;

####  10-Consultar exemplares que necessitam de manutenção
**Objetivo:** identificar exemplares em estado de conservação regular ou ruim, auxiliando no planejamento da manutenção e substituição de livros do acervo.

![enter image description here](https://i.imgur.com/bm2r3Ob.png)

    SELECT
        ex.id_exemplar,
        ex.codigo_tombo,
        l.titulo,
        l.editora,
        ex.data_aquisicao,
        ex.estado_conservacao
    FROM biblioteca_horizonte.exemplar AS ex
    JOIN biblioteca_horizonte.livro AS l
        ON ex.id_livro = l.id_livro
    WHERE LOWER(ex.estado_conservacao) IN ('regular', 'ruim')
    ORDER BY ex.data_aquisicao ASC;
    
Além dos comandos obrigatórios, foram utilizados recursos complementares, como funções de agregação, agrupamento de registros, cálculos de datas e atributos derivados.

Os relatórios auxiliam no controle dos empréstimos, na identificação de atrasos, no gerenciamento do acervo e na tomada de decisões administrativas da biblioteca.

### 🛠️ Ferramenta de apoio:
 CHATGPT para criação dos dados ficticios do banco de dados e criação do cenário. 