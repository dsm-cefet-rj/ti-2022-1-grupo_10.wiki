# Grupo 10 - Estoqueasy

## Nome do Produto e seu propósito

Estoqueasy - Disponibilizar um aplicativo no qual o usuário poderá realizar o controle sobre as vendas e a manutenção de estoque com facilidade, além de oferecer outras funcionalidades que auxiliam na administração das vendas.

## Business Case 

O Estoqueasy ajuda microempreendedores e produtores artesanais a gerenciar seu negócio com foco no seu estoque. Ele tem o objetivo também de reduzir a necessidade de aprender ferramentas mais convencionais que tem uma forte barreira de entrada como o Excel. Ele faz isso através da praticidade, agilidade e da possibilidade de um entendimento mais amplo do custo de cada produto e lucro associado, o usuário através deste serviço poderá cadastrar seus produtos e a matéria prima associada, saber quando ele deve comprar mais material, de quais fornecedores ele comprou da última vez, emitir relatórios relacionados as suas vendas, matérias primas mais utilizadas ou produtos que mais foram produzidos. 

Em primeiro plano, deve-se analisar em que contexto o software estará, houve uma consulta sobre o mercado em que o software está inserido e foi simulado com base nesses dados as tabelas a serem apresentadas. Sobre o valor do produto foram consultados 3 concorrentes:

1. **Concorrente X**: Entre R$129,90 e R$169,90.
2. **Concorrente Y**: Entre R$49,90 e R$159,90.
3. **Concorrente Z**: Entre R$25,00 e R$300,00.

Todos estes, sendo planos mensais. Dessa forma foi estipulado um ticket médio de:

		R$140,00 por pessoa. 

*Churn Rate e CAC não foram encontradas informações suficientes, portanto, serão valores estimados.*

**Despesas Fixas (Primeiros 2 meses, tempo hábil para o Desenvolvimento do Projeto):** 

**Devs:**

* 2 Desenvolvedores Front-End (Estagiário): **R$1.500,00**.  

* 1 Desenvolvedores Back-End (Estagiário): **R$1.500,00**.  

		Total Mensal: R$4.500,00 

**Gerente de Projetos:** 

* 2 Gerentes de Projetos: **R$3.250,00** 

		Total Mensal: R$6.500,00 

Com isso o total necessário mensalmente (por 2 meses) será de **R$11.000,00**

**Pós-Desenvolvimento**: Apenas um desenvolvedor front-end será mantido para eventuais manutenções do software, assim como o back-end, mas não haverá mais a necessidade da presença de um gerente de projetos. Reduzindo o custo mensal para **R$3.000,00**, com possibilidade de aumento anual. 

Em segundo plano, para a divulgação e marketing, serão utilizadas as plataformas Google Ads e Instagram Ads. Não haverá divulgação e marketing nos 2 primeiros meses de desenvolvimento do projeto. Numa simulação de orçamento na plataforma Google Ads, foi possível observar que com um investimento mensal de R$258,00, a média de cliques no anúncio seria de 360 cliques mensais, para facilitar o cálculo, utilizaremos 1% de taxa de conversão em assinaturas pelo Google Ads. Já no Instagram Ads é visto que com um investimento mensal de R$600,00, o alcance varia entre 50 mil a 70 mil impressões, tendo em média 225 cliques mensais, utilizaremos a mesma taxa de conversão de 1% por parte do Instagram Ads. Totalizando um gasto mensal de R$858,00 com marketing. A estratégia inicial de marketing seria a cada período de 6 meses, aumentar em 2x, 3x, 4x, o investimento inicial em marketing - para viabilizar a aquisição maior de clientes. O período escolhido foi de 6 meses, que é o contrato mínimo para a assinatura. 

 
A estratégia de marketing durante os 24 meses será: 

* Custo mensal de Marketing nos primeiros 2 meses (1º e 2º): **R$0,00**. 
* Custo mensal de Marketing nos próximos 6 meses (3º a 8º): **R$858,00**. 
* Custo mensal de Marketing nos próximos 6 meses (9º a 14º): **R$1.716,00**. 
* Custo mensal de Marketing nos próximos 6 meses (15º a 20º): **R$2.574,00**. 
* Custo mensal de Marketing nos próximos 4 meses (21º a 24º): **R$3.432,00**. 

### VPL
| Período| Receita| VP Receita (4,25%a.a)| Custos Mensais|  VP Custos Totais (4,25%a.a)|  Índice Benefício-Custo (IBC)|  Custos Fixos|  Marketing|
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----|
| 0 | R$0,00| R$0,00| R$11.000,00| R$11.000,00| 0.00| R$11.000,00| R$0,00| 
| 1 | R$0,00| R$0,00| R$11.000,00| R$10.551,56| 0.00| R$11.000,00| R$0,00| 
| 2 | R$0,00| R$0,00| R$11.000,00| R$10.121,40| 0.00| R$11.000,00| R$0,00| 
| 3 | R$700,00| R$617,83| R$3.858,00| R$3.405,13| 0.02| R$3.000,00| R$858,00| 
| 4 | R$1.400,00| R$1.185,29| R$3.858,00| R$3.266,31| 0.05| R$3.000,00| R$858,00| 
| 5 | R$2.100,00| R$1.705,45| R$3.858,00| R$3.133,16| 0.09| R$3.000,00| R$858,00| 
| 6 | R$2.800,00| R$2.181,23| R$3.858,00| R$3.005,42| 0.14| R$3.000,00| R$858,00| 
| 7 | R$3.500,00| R$2.615,38| R$3.858,00| R$2.882,90| 0.20| R$3.000,00| R$858,00| 
| 8 | R$4.200,00| R$3.010,51| R$3.858,00| R$2.765,37| 0.26| R$3.000,00| R$858,00| 
| 9 | R$5.600,00| R$3.850,38| R$4.716,00| R$3.242,57| 0.33| R$3.000,00| R$1.716,00| 
| 10 | R$7.000,00| R$4.616,76| R$4.716,00| R$3.110,38| 0.42| R$3.000,00| R$1.716,00| 
| 11 | R$8.400,00| R$5.314,26| R$4.716,00| R$2.989,58| 0.51| R$3.000,00| R$1.716,00| 
| 12 | R$9.800,00| R$5.947,21| R$4.716,00| R$2.861,94| 0.61| R$3.000,00| R$1.716,00| 
| 13 | R$11.200,00| R$6.519,72| R$4.716,00| R$2.745,27| 0.71| R$3.000,00| R$1.716,00|
| 14 | R$12.600,00| R$7.035,67| R$4.716,00| R$2.633,35| 0.82| R$3.000,00| R$1.716,00|
| 15 | R$14.700,00| R$7.873,65| R$5.574,00| R$2.985,56| 0.93| R$3.000,00| R$2.574,00|
| 16 | R$16.800,00| R$8.631,62| R$5.574,00| R$2.863,85| 1.05| R$3.000,00| R$2.574,00| 
| 17 | R$18.900,00| R$9.314,70| R$5.574,00| R$2.747,10| 1.18| R$3.000,00| R$2.574,00|
| 18 | R$21.000,00| R$9.927,73| R$5.574,00| R$2.635,10| 1.32| R$3.000,00| R$2.574,00|
| 19 | R$23.100,00| R$10.475,31| R$5.574,00| R$2.527,68| 1.46| R$3.000,00| R$2.574,00|
| 20 | R$25.200,00| R$10.961,73| R$5.574,00| R$2.424,63| 1.60| R$3.000,00| R$2.574,00|
| 21 | R$28.000,00| R$11.683,17| R$6.432,00| R$2.683,79| 1.75| R$3.000,00| R$3.432,00|
| 22 | R$30.800,00| R$12.327,57| R$6.432,00| R$2.574,38| 1.90| R$3.000,00| R$3.432,00|
| 23 | R$33.600,00| R$12.900,00| R$6.432,00| R$2.469,43| 2.05| R$3.000,00| R$3.432,00|
| 24 | R$36.400,00| R$13.405,28| R$6.432,00| R$2.368,76| 2.21| R$3.000,00| R$3.432,00|

Para o cálculo do VPL, deve-se utilizar o VP Receita total e subtrair o VP Custos totais do período de 24 meses, deste modo, obtêm-se os seguintes valores:

		VPL = VP Receita - VP Despesas
		VPL = R$152.100,47 - R$93.988,62
		VPL = R$58.111,85.

### Tabela de Novos Usuários

| Período| Novos Usuários| Cancelamentos| Usuários ativos| Cliques| 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| Criar produto| C  | R  |   |   |   
| Editar produto  | U |  R |   |  U |   
| Ver produto  | R |   |   |   |   
| Deletar produto |  D |   |   | U  |   
|  Criar matéria prima |   |  C |   |   |  R 
| Editar matéria prima |  U |  U |   |   | R  
|  Ver matéria prima|   |  R |   |   |   
|  Deletar matéria prima| U  | D  |   |   |   
|  Criar Venda|  RU |   |  C |  CU |   
| Editar  Venda| RU  |   |  U | U  |   
|  Ver Venda|   |   | R  |   |   
| Deletar  Venda|  RU |   | D  |  RU |   
| Criar  Fornecedor|   |   |   |   | C  
| Editar  Fornecedor|   | RU  |   |   | U  
| Ver  Fornecedor|   |   |   |   |  R 
| Deletar  Fornecedor|   | RU  |   |   |  D 
| Registrar produção| RU  |  RU |   |  CU |   
| Emitir relatório mais vendidos  |   |   |R   | R  |   
| Emitir relatório de materiais mais utilizados  |   | R  |   | R  |   
|  Emitir relatório de produtos realizados |  R |   |   | R  |   
|  Emitir relatório de tipos de produtos realizados |  R |   |   | R  |   

### CAC

Custo de aquisição médio de clientes neste período, ficaria em:

		R$157,30.

### Lifetime Value (LTV) 

A partir de um contrato mínimo de 6 meses, o LTV se estabelece em **R$840,00** por usuário, uma vez que o valor mensal é de **R$140,00**.

### Período de Retorno (Payback)

O período de retorno é de 16 meses, onde os custos já foram superados pelos ganhos.

### Benefícios

.

### Riscos

.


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



