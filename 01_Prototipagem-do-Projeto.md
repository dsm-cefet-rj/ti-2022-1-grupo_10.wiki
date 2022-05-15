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




|   | Produto  |  Matéria prima | Venda  |   Fornecedor |
| ------------ | ------------ | ------------ | ------------ |  ------------ |
| Criar produto| C  | R  |   |   |
| Editar produto  | U |  R |   |    |
| Ver produto  | R |   |   |   |
| Deletar produto |  D |   |   |   |
|  Criar matéria prima |   |  C |   |   R |
| Editar matéria prima |  U |  U |   |  R  |
|  Ver matéria prima|   |  R |   |    |
|  Deletar matéria prima| U  | D  |   |   |
|  Criar Venda|  RU |   |  C |     |
| Editar  Venda| RU  |   |  U |    |
|  Ver Venda|   |   | R  |    |
| Deletar  Venda|  RU |   | D  |     |
| Criar  Fornecedor|   |   |   |  C  |
| Editar  Fornecedor|   | RU  |   |  U  |
| Ver  Fornecedor|   |   |   |   R |
| Deletar  Fornecedor|   | RU  |   |   D |
| Registrar produção| RU  |  RU |   |    |
| Emitir relatório mais vendidos  |   |   |R   |    |
| Emitir relatório de materiais mais utilizados  |   | R  |   |    |
|  Emitir relatório de produtos realizados |  R |   |   |    |
|  Emitir relatório de tipos de produtos realizados |  R |   |   |    |
## Matriz Perfil x Funcionalidade

Como será uma plataforma com pagamentos por assinatura, o usuario não terá permissão para criação de seu perfil de acesso.

|   | Usuário  |  Admin  | 
| ------------ | ------------ | ------------ |
| Criar Usuario|   | X |
| Editar Usuario|   | X |
| Ver Usuario| X  | X |
| Deletar usuario|   | X |
| Criar produto| X  |  X|
| Editar produto  | x | X |
| Ver produto  |x  | X |
| Deletar produto |   x| X |
|  Criar matéria prima |  x | X |
| Editar matéria prima |  x | X |
|  Ver matéria prima| x  | X  |
|  Deletar matéria prima| x  |  X|
|  Criar Venda|  x | X  |
| Editar  Venda|  x | X  |
|  Ver Venda|  x |  X  |
| Deletar  Venda| x |  X |
| Criar  Fornecedor| x  |  X |
| Editar  Fornecedor| x  | X |
| Ver  Fornecedor| x   | X |
| Deletar  Fornecedor| x  |X  |
| Registrar produção| x   | X |
| Emitir relatório mais vendidos  |  x |  X|
| Emitir relatório de materiais mais utilizados  |x   |  X|
|  Emitir relatório de produtos realizados | x  | X  |
|  Emitir relatório de tipos de produtos realizados | x  | X |
## Priorização dos requisitos

1. Registrar produção
2. Emitir relatório de produtos realizados
3. Emitir relatório de materiais mais utilizados
4. Emitir relatório mais vendidos
5. Criar Produto
6. Criar matéria prima
7. Ler Produto
8. Ler matéria prima
9. Criar venda
10. Ler venda
11. Editar Produto
12. Editar Matéria Prima
13. Editar Venda
14. Criar Fornecedor
15. Ler Fornecedor
16. Editar Fornecedor
17. Deletar Produto
18. Deletar Matéria-prima
19. Deletar Venda
20. Deletar fornecedor
21. Emitir relatório de tipos de produtos realizados 

Neste caso a entidade de fornecedor serve para adicionar uma funcionalidade, sendo esta a de fornecer mais informações de onde comprar uma matéria prima quando esta estiver acabando, por isso sua menor importância

## Definição dos responsáveis por Entidade

### Gabriel Moraes Fornecedor
### Lucca Borges  Produto
### Marcos Paulo  Venda
### Matheus Maia Matéria - prima
### Matheus Melo Relatório

## Responsividade Mobile First



