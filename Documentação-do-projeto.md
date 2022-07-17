# Front End

A documentação do front end foi feita a partir do JSDOC para criar esta documentação e visualiza-la, utilize:

### `jsdoc -c jsdoc.conf.json`

e abra o index.html gerado na pasta out.

# Back End

Nesta parte será feita a documentação dos diferentes arquivos do backend do projeto

## bin

### www

Neste arquivo é colocado o port e url que será utilizado pelo back end para colocar as informações a serem mantidas pelo front end

## models

### fornecedoresSchema

esquema contendo as tipagens a serem esperadas e guardadas na entidade de fornecedores

### materiaprimaSchema

esquema contendo as tipagens a serem esperadas e guardadas na entidade de materia prima

### produtoSchema

esquema contendo as tipagens a serem esperadas e guardadas na entidade de produtos

### users

Esquema de usuário, como é feito a encriptação do usuário, aqui apenas contêm a informação caso o usuário seja administrador ou não

### vendaSchema

esquema contendo as tipagens a serem esperadas e guardadas na entidade de vendas

## routes

### cors

este arquivo tem a funcionalidade de impedir que o cors do navegador bloqueie o acesso de outra url, isto acontece porque uma url é utilizada para o front end e outra para o back end gerando conflito, este arquivo por fim faz com que o navegador permita este acesso

### fornecedores

este arquivo contêm as rotas de fornecedores afim de fornecer as funções que serão utilizadas para guardar, exibir, atualizar e deletar as informações da entidade fornecedores no back end

### materiasprimas

este arquivo contêm as rotas de materias primas afim de fornecer as funções que serão utilizadas para guardar, exibir, atualizar e deletar as informações da entidade materias primas no back end

### produtos

este arquivo contêm as rotas de produtos afim de fornecer as funções que serão utilizadas para guardar, exibir, atualizar e deletar as informações da entidade produtos no back end

### users

este arquivo contêm as rotas de usuário, contendo as funções que serão utilizadas para cadastrar uma conta, realizar o login e realizar o logout. Neste projeto é utilizado a autenticação através de token JWT

### venda

este arquivo contêm as rotas de vendas afim de fornecer as funções que serão utilizadas para guardar, exibir, atualizar e deletar as informações da entidade vendas no back end

## app

Neste arquivo é feito a conexão com o mongoDB (utilizado como banco de dados do backend) através do mongoose, além de ser definido quais rotas serão utilizadas para cada entidade.

## authenticate

Neste arquivo é definido a estratégia de autenticação do usuário utilizando passport e token JWT, além de ser criado o token na hora de acesso do usuário às entidades do front end

## config
Neste arquivo é configurado a url de acesso ao mongoDB, caso sua url seja diferente da padrão, é recomendado alterá-lo aqui