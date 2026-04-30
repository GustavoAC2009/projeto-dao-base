# projeto-dao-base

## 1. Tema e problema de pesquisa

### Tema
Este trabalho tem como foco entender como funciona a organização de uma aplicação Java quando ela usa o padrão DAO (Data Access Object) junto com JDBC para conversar com um banco MySQL, usando o Laragon como servidor local. A ideia principal é estudar uma forma de estruturar o projeto que fique mais limpa, fácil de manter e mais simples de adaptar/melhorar depois para outras ocasiões.

### Problema de pesquisa
A pergunta principal desta pesquisa é: **como montar, em Java, um acesso ao banco usando DAO + JDBC de um jeito organizado, seguro, fácil de manter e simples de melhorar?**

Com isso, o estudo busca entender coisas como:
- como separar melhor a parte de banco da parte da aplicação;
- como evitar código misturado e difícil de mexer;
- como reduzir riscos de SQL Injection;
- como deixar a estrutura pronta para crescer sem bagunçar o projeto;
- como montar uma base que funcione bem tanto na teoria quanto na práticaa.

---

## 5. Conteúdo mínimo a pesquisar

### 5.1 DAO e arquitetura em camadas
O DAO é um padrão usado para separar a parte que conversa com o banco de dados do resto da aplicação. Isso ajuda porque o código não fica todo misturado em um lugar só, e cada parte do projeto passa a ter uma função mais clara.

No projeto, cada pasta/pacote tem um papel diferente:

- **model**: guarda as classes que representam os dados;
- **dao**: guarda as interfaces, ou seja, os contratos do que um DAO deve fazer;
- **dao.impl**: guarda a implementação real, com SQL e JDBC;
- **db**: guarda a conexão com o banco e as exceções relacionadas;
- **app**: guarda a parte principal da execução, como menu e chamada dos métodos.

Essa divisão deixa o sistema mais fácil  de entender, testar e mudar depois.

### 5.2 JDBC básico
O JDBC é a tecnologia que permite ao Java se comunicar com o banco de dados. Ele é o caminho entre a aplicação e o MySQL.

Os pontos principais dessa parte são:
- `DriverManager.getConnection(...)`, que abre a conexão com o banco;
- `PreparedStatement`, que serve para montar comandos SQL com mais segurança;
- `executeUpdate()`, usado em comandos que alteram dados, como `INSERT`, `UPDATE` e `DELETE`;
- `executeQuery()`, usado quando a consulta devolve resultados;
- `ResultSet`, que traz os dados retornados pelo banco para depois serem transformados em objetos Java.

Essa etapa é importante porque mostra como os dados saem do banco e viram objetos dentro da aplicação. 

### 5.3 Segurança e qualidade
Uma parte muito importante da pesquisa é entender por que não é uma boa ideia montar SQL “na mão” juntando texto com dados do usuário. Isso deixa o sistema mais vulnerável a ataques de SQL Injection.

O `PreparedStatement` resolve isso poorque separa o comando SQL dos valores que vão ser enviados. Assim, o banco entende os valores apenas como dados, e não como parte do código SQL.

Também entra aqui a importância de:
- usar `try-with-resources`;
- fechar `Connection`, `Statement` e `ResultSet` corretamente ;
- evitar vazamento de conexão, que pode travar a aplicação com o tempo.

Essas práticas deixam o sistema mais seguro e mais confiável.

### 5.4 Exceções e padronização
Nesta parte, o objetivo é entender o que é uma `SQLException` e por que muitos projetos criam exceções próprias, como `DbException` ou `DaoException` .

Isso é útil porque deixa o tratamento de erros mais organizado e evita que o projeto fique cheio de mensagens técnicas espalhadas em vários lugares.

A ideia é que os erros sejam tratados de forma padronizada,, com mensagens mais claras, facilitando a manutenção e a identificar caso tenha problemas.

### 5.5 Modelagem de banco MySQL
Aqui a pesquisa deve tratar dos conceitos básicos de modelagem de banco de dados, que são necessários em qualquer sistema real..

Os tópicos principais são:
- **PK (Primary Key)**: identifica  cada registro de forma única;
- **FK (Foreign Key)**: cria relação entre tabelas;
- **NOT NULL**: impede que um campo fique vazio;
- **UNIQUE**: impede valores repetidos quando necessário;
- tipos de dados básicos como `INT`, `VARCHAR`, `DECIMAL` e `DATETIME`;
- noção de índices e por que eles podem melhorar consultas em alguns casos.

Esse conteudo ajuda a montar tabelas mais certas e organizadas.

### 5.6 Transações
Transação é quando várias operações precisam acontecer juntas, como se fossem uma única ação. Se alguma delas falhar, o banco pode desfazer tudo para não deixar os dados incompletos.

Um exemplo simples seria cadastrar  um pedido e também cadastrar os itens dele. Se o pedido for salvo e os itens derem erro, o banco não deve ficar com um pedido pela metade.

No JDBC, isso é feito com:
- `setAutoCommit(false)` para desligar o salvamento automático;
- `commit()` para confirmar tudo quando der certo;
- `rollback()` para desfazer quando algo der errado.

Mesmo que isso não seja obrigatório no primeiro teste pratico, entender o conceito já ajuda bastante a crescer o projeto.

---

## 6. Checklist de qualidade

### Segurança
- [ ] Nenhum SQL é montado com `String` (texto) usando dados informados pelo usuário
- [ ] Todo valor dinâmico usa `?` no `PreparedStatement`
- [ ] As mensagens de erro são claras e ajudam a identificar  o problema

### Organização
- [ ] O SQL fica somente em `dao.impl`

- [ ] As palavras-chave do SQL seguem padrão em maiusculas
- [ ] O código continua funcionando corretamente após alterações

### Modelagem
- [ ] Toda tabela tem chave primária
- [ ] Campos obrigatórios usam `NOT NULL`
- [ ] Relações entre tabelas usam `FOREIGN KEY` quando necessário

---

## 7. Mapa conceitual

O DAO funciona como a parte responsável por acessar e alterar os dados do banco. Ele usa a `ConnectionFactory` para criar a conexão com o MySQL por meio do JDBC. Depois disso, os comandos SQL são executados pelos métodos do DAO, que podem inserir, buscar, atualizar ou deletar informações.

Quando o sistema usa `PreparedStatement`, o SQL fica separado dos dados que vêm do usuário, o que ajuda a proteger contra SQL Injection. Quando a consulta retorna dados, eles aparecemm no `ResultSet` e depois são convertidos em objetos Java.

Se ocorrer algum problema durante o processo, a aplicação pode lançar uma `DbException` ou outra exceção parecida para informar o erro de forma mais organizada.

As transações entram  quando mais de uma operação depende da outra. Nesse caso, o banco só confirma tudo com `commit()` ou desfaz tudo com `rollback()`.

Se a conexão não for fechada corretamente, pode acontecer um `connection leak`, que é quando recursos vão ficando presos até o banco começar a dar erros.

```text
JDBC
  |
  |- ConnectionFactory -> cria a Connection 
        |- DAO -> usa a Connection para inserir, buscar, atualizar e deletar
              |- PreparedStatement -> separa código SQL dos dados
                    |- Sucesso -> ResultSet (retorna os dados)
                    |- Erro    -> DbException (mostra o que deu errado)

Transações -> setAutoCommit(false) -> commit() ou rollback()
Conexão não fechada -> connection leak -> banco pode travar
```

---

## 8. Fichamento das fontes

### Fonte 1 — Oracle: JDBC Basics
**Link:** https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html

Essa fonte ajudou a entender a base do JDBC e o funcionamento geral da conexão entre Java e banco de dados. Também reforça a importância de abrir e fechar recursos corretamente.

**Como aplicar:** Os conceitos dessa fonte servem diretamente para a `ConnectionFactory` e para os métodos dos DAOs que precisam usar JDBC.

### Fonte 2 — Oracle: Processing SQL Statements with JDBC
**Link:** https://docs.oracle.com/javase/tutorial/jdbc/basics/processingsqlstatements.html

Nessa fonte dá para entender melhor como o JDBC processa comandos SQL e como o uso de `try-with-resources` ajuda a fechar os recursos automaticamente. 
 
**Como aplicar:** Isso se encaixa em todos os métodos DAO, principalmente para evitar vazamento de conexão e garantir um fechamento correto dos recursos.

### Fonte 3 — Oracle: Using Prepared Statements
**Link:** https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html

Essa fonte mostra como o `PreparedStatement` funciona e por que ele é mais seguro do que montar SQL com concatenação de texto.

**Como aplicar:** Em qualquer método que receba dados do usuário, o ideal é usar `PreparedStatement` com `?` no lugar dos valores.

### Fonte 4 — MySQL: Overview of MySQL Connector/J
**Link:** https://dev.mysql.com/doc/connector-j/en/connector-j-overview.html

Essa fonte mostra que o MySQL Connector/J é o driver oficial usado para fazer a ponte entre Java e MySQL.

**Como aplicar:** O driver é necessário para que o projeto Java consiga se comunicar com o banco MySQL no serividor do Laragon.

### Fonte 5 — MySQL: Connector/J Configuration Properties
**Link:** https://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html

Essa fonte explica várias propriedades de configuração da conexão, como `useSSL=false` e `serverTimezone=UTC`, que podem ser colocadas no arquivo `db.properties`.

**Como aplicar:** Essas configurações ajudam a deixar a conexão mais organizada e separada do código principal da aplicação.


