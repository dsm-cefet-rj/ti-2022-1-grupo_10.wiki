# Grupo 10 - Estoqueasy

## Nome do Produto e seu propósito

Estoqueasy - Disponibilizar um aplicativo no qual o usuário poderá realizar o controle sobre as vendas e a manutenção de estoque com facilidade, além de oferecer outras funcionalidades que auxiliam na administração das vendas.

## Business Case 

O Estoqueasy ajuda microempreendedores e produtores artesanais a gerenciar seu negócio com foco no seu estoque. Ele tem o objetivo também de reduzir a necessidade de aprender ferramentas mais convencionais que tem uma forte barreira de entrada como o Excel. Ele faz isso através da praticidade, agilidade e da possibilidade de um entendimento mais amplo do custo de cada produto e lucro associado, o usuário através deste serviço poderá cadastrar seus produtos e a matéria prima associada, saber quando ele deve comprar mais material, de quais fornecedores ele comprou da última vez, emitir relatórios relacionados as suas vendas, matérias primas mais utilizadas ou produtos que mais foram produzidos. 

## Processo de Negócio Principal 

O usuário cadastra seus produtos, no processo vinculando seu custo, tipo de produto, seus preços e as matérias primas associadas, após isso ele irá dizer ao sistema quanto de matéria prima ele tem. Ao produzir um item, o usuário irá interagir com o Estoqueasy, que além de salvar a informação para futuros relatórios, irá automaticamente reduzir o estoque de matéria prima (caso o estoque esteja abaixo de um limite configurável o app irá enviar uma notificação ao produtor para informar sobre a necessidade de compra de mais matéria prima). Além disto, quando o usuário realizar uma venda ele também poderá registrar e cadastrar essa venda, reduzindo o estoque do produto associado e salvando a informação para o relatório que fundamentalmente ajudará o usuário a gerir seu pequeno negócio. 

## Entidades 

Produto, Matéria-prima, Venda, Relatório, Fornecedor.

## Casos de Uso 

Manter cadastro de Produtos, manter cadastro de matérias-primas, manter cadastro de vendas, manter cadastro fornecedor, registrar produção de produtos, emitir relatório de vendas, emitir relatório de materiais mais utilizados, emitir relatório de produtos realizados, emitir relatório de tipos de produtos realizados. 

21 casos de uso. 

## Telas a projetar 

 

Tela principal de boas-vindas, tela de cadastro de produto, tela de produção e tela de relatório.

## Matriz Crud




|   | Produto  |  Matéria prima | Venda  |  Relatório |  Fornecedor |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| Criar produto| C  | R  |   |   |   |
| Editar produto  | U |  R |   |  U |   |
| Ver produto  | R |   |   |   |   |
| Deletar produto |  D |   |   | U  |   |
|  Criar matéria prima |   |  C |   |   |  R |
| Editar matéria prima |  U |  U |   |   | R  |
|  Ver matéria prima|   |  R |   |   |   |
|  Deletar matéria prima| U  | D  |   |   |   |
|  Criar Venda|  RU |   |  C |  CU |   |
| Editar  Venda| RU  |   |  U | U  |   |
|  Ver Venda|   |   | R  |   |   |
| Deletar  Venda|  RU |   | D  |  RU |   |
| Criar  Fornecedor|   |   |   |   | C  |
| Editar  Fornecedor|   | RU  |   |   | U  |
| Ver  Fornecedor|   |   |   |   |  R |
| Deletar  Fornecedor|   | RU  |   |   |  D |
| Registrar produção| RU  |  RU |   |  CU |   |
| Emitir relatório mais vendidos  |   |   |R   | R  |   |
| Emitir relatório de materiais mais utilizados  |   | R  |   | R  |   |
|  Emitir relatório de produtos realizados |  R |   |   | R  |   |
|  Emitir relatório de tipos de produtos realizados |  R |   |   | R  |   |
## Matriz Perfil x Funcionalidade

Devido ao Estoqueasy ter apenas um perfil de acesso (pelo fato de ter como público alvo microempreendedores) e todos os casos de uso fazem parte das funcionalidades acessíveis pelo usuário, a matriz Perfil x Funcionalidade ficaria desta forma:

|   | Usuário  | 
| ------------ | ------------ | 
| Criar produto| X  | 
| Editar produto  | x | 
| Ver produto  |x  | 
| Deletar produto |   x| 
|  Criar matéria prima |  x | 
| Editar matéria prima |  x | 
|  Ver matéria prima| x  |  
|  Deletar matéria prima| x  | 
|  Criar Venda|  x |  
| Editar  Venda|  x |  
|  Ver Venda|  x |   
| Deletar  Venda| x |  
| Criar  Fornecedor| x  |  
| Editar  Fornecedor| x  | 
| Ver  Fornecedor| x   | 
| Deletar  Fornecedor| x  | 
| Registrar produção| x   | 
| Emitir relatório mais vendidos  |  x | 
| Emitir relatório de materiais mais utilizados  |x   | 
|  Emitir relatório de produtos realizados | x  |  
|  Emitir relatório de tipos de produtos realizados | x  | 

## Priorização dos requisitos

1. Registrar produção
2. Emitir Relatórios (todos)

Esses são as principais funcionalidades onde o valor para o cliente é obtido.

3. Manter cadastro de Produtos
4. Manter cadastro Matéria-prima
5. Manter cadastro Vendas

Essas funcionalidades possibilitam as mais importantes ou fazem parte do fluxo principal (como no caso de cadastro do produto)

6.Manter cadastro do fornecedor

Neste caso a entidade de fornecedor serve para adicionar uma funcionalidade, sendo esta a de fornecer mais informações de onde comprar uma matéria prima quando esta estiver acabando.

## Definição dos responsáveis por Entidade

### Gabriel Moraes Fornecedor
### Lucca Borges  Produto
### Marcos Paulo  Venda
### Matheus Maia Matéria - prima
### Matheus Melo Relatório

## Responsividade Mobile First






