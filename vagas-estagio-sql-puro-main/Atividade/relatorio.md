Relatório do projeto CRUD de vagas

1. Como o projeto funciona

Objetivo da aplicação e o que é CRUD

O projeto tem como objetivo cadastrar e gerenciar vagas de estágio utilizando o banco de dados SQLite.

CRUD representa quatro operações:
- Create: cadastrar vagas.
- Read: consultar vagas.
- Update: atualizar informações.
- Delete: excluir registros.

Caminho dos dados

Quando o usuário cadastra uma vaga pelo terminal, o arquivo `app.py` recebe as informações e chama uma função do `crud.py`. Essa função executa um comando SQL e envia os dados para o banco SQLite, que os armazena no arquivo `vagas.db`.

Função de cada arquivo

- app.py: apresenta o menu e recebe as informações do usuário.
- crud.py: realiza as operações de cadastro, consulta, atualização e exclusão.
- **sql/: contém os scripts que criam a tabela e definem as regras do banco.




2. Exemplo de execução

O sistema possui um menu no terminal com opções para realizar as operações do CRUD.

Cadastro

O usuário escolhe a opção 1 e informa os dados de duas vagas:

```text
Título: Desenvolvedor Python
Empresa: Tech Solutions
Telefone: 19987654321

Título: Analista de Sistemas
Empresa: Nova Tecnologia
Telefone: 19912345678
```

O sistema salva as vagas e gera um ID para cada uma.

Listagem

Na opção 2, o sistema mostra todas as vagas cadastradas.

Exemplo ilustrativo:

```text
[1] DESENVOLVEDOR PYTHON | Tech Solutions | 19987654321
[2] ANALISTA DE SISTEMAS | Nova Tecnologia | 19912345678
```

Atualização

Na opção 4, o usuário escolhe o ID da primeira vaga e altera seu título para Desenvolvedor Web. O sistema salva a mudança e mostra a mensagem:

```text
Vaga atualizada.
```

Remoção

Na opção 5, o usuário escolhe o ID da segunda vaga. O sistema exclui o registro e apresenta:

```text
Vaga removida.
```

Assim, a primeira vaga permanece cadastrada e a segunda é removida.




3. Explicação de uma função

Função escolhida: criar_vaga

Essa função é responsável por inserir novas vagas no banco de dados. Seu comando SQL é:

```sql
INSERT INTO vaga (titulo, empresa, telefone)
VALUES (?, ?, ?)
```

- `INSERT INTO vaga`: insere um registro na tabela.
- `titulo, empresa, telefone`: indicam os campos preenchidos.
- `VALUES`: define os valores inseridos.
- `?`: são marcadores que recebem os dados separadamente.

Os marcadores ajudam a evitar SQL Injection, aumentando a segurança do sistema.

Depois, a função utiliza `commit()` para salvar os dados e `cursor.lastrowid` para retornar o ID da vaga cadastrada. O `app.py` utiliza esse ID para informar ao usuário que o cadastro foi realizado.




4. Easter egg – Regras escondidas

As regras escondidas estão no arquivo `sql/schema.sql`, que possui restrições para os campos da vaga.

- Empresa: é obrigatória e precisa ter pelo menos três caracteres.
- Telefone: é obrigatório e precisa começar com 19.

Essas condições são definidas pelos comandos `NOT NULL` e `CHECK`.

Quando alguma regra é desrespeitada, o SQLite gera um erro chamado `IntegrityError`. O arquivo `app.py` captura esse erro e mostra a mensagem:

```text
O banco recusou os dados:
```

Essas regras são importantes porque garantem que os dados sigam um padrão, mesmo quando são inseridos por outros programas. Assim, a segurança e a organização das informações são mantidas.