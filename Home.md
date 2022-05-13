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

* 2 Desenvolvedores Back-End (Estagiário): **R$1.500,00**.

* 1 Desenvolvedor Full-Stack (Estagiário): **R$1.500,00**  

		Total Mensal: R$7.500,00 

**Gerente de Projetos:** 

* 4 Gerentes de Projetos (Júnior): **R$1.800,00** 

		Total Mensal: R$7.200,00 

Com isso o total necessário mensalmente (por 2 meses) será de **R$14.700,00**

**Pós-Desenvolvimento**: Apenas o desenvolvedor full-stack será mantido para eventuais manutenções do software, assim como haverá a necessidade de apenas um Gerente de Projetos responsável. Reduzindo o custo mensal para **R$3.300,00**, com possibilidade de aumento anual. 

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
| 0 | R$0,00| R$0,00| R$14.700,00| R$14.700,00| 0.00| R$14.700,00| R$0,00| 
| 1 | R$0,00| R$0,00| R$14.700,00| R$14.100,72| 0.00| R$14.700,00| R$0,00| 
| 2 | R$0,00| R$0,00| R$14.700,00| R$13.525,87| 0.00| R$14.700,00| R$0,00| 
| 3 | R$700,00| R$617,83| R$4.158,00| R$3.669,92| 0.01| R$3.300,00| R$858,00| 
| 4 | R$1.400,00| R$1.185,29| R$4.158,00| R$3.520,30| 0.04| R$3.300,00| R$858,00| 
| 5 | R$2.100,00| R$1.705,45| R$4.158,00| R$3.376,79| 0.07| R$3.300,00| R$858,00| 
| 6 | R$2.800,00| R$2.181,23| R$4.158,00| R$3.239,13| 0.12| R$3.300,00| R$858,00| 
| 7 | R$3.500,00| R$2.615,38| R$4.158,00| R$3.107,08| 0.16| R$3.300,00| R$858,00| 
| 8 | R$4.200,00| R$3.010,51| R$4.158,00| R$2.980,41| 0.21| R$3.300,00| R$858,00| 
| 9 | R$5.600,00| R$3.850,38| R$5.016,00| R$3.448,84| 0.27| R$3.300,00| R$1.716,00| 
| 10 | R$7.000,00| R$4.616,76| R$5.016,00| R$3.308,24| 0.35| R$3.300,00| R$1.716,00| 
| 11 | R$8.400,00| R$5.314,26| R$5.016,00| R$3.173,37| 0.42| R$3.300,00| R$1.716,00| 
| 12 | R$9.800,00| R$5.947,21| R$5.016,00| R$3.044,00| 0.51| R$3.300,00| R$1.716,00| 
| 13 | R$11.200,00| R$6.519,72| R$5.016,00| R$2.919,90| 0.60| R$3.300,00| R$1.716,00|
| 14 | R$12.600,00| R$7.035,67| R$5.016,00| R$2.800,87| 0.70| R$3.300,00| R$1.716,00|
| 15 | R$14.700,00| R$7.873,65| R$5.874,00| R$3.146,25| 0.80| R$3.300,00| R$2.574,00|
| 16 | R$16.800,00| R$8.631,62| R$5.874,00| R$3.017,98| 0.91| R$3.300,00| R$2.574,00| 
| 17 | R$18.900,00| R$9.314,70| R$5.874,00| R$2.894,95| 1.03| R$3.300,00| R$2.574,00|
| 18 | R$21.000,00| R$9.927,73| R$5.874,00| R$2.776,93| 1.15| R$3.300,00| R$2.574,00|
| 19 | R$23.100,00| R$10.475,31| R$5.874,00| R$2.663,72| 1.27| R$3.300,00| R$2.574,00|
| 20 | R$25.200,00| R$10.961,73| R$5.874,00| R$2.555,13| 1.41| R$3.300,00| R$2.574,00|
| 21 | R$28.000,00| R$11.683,17| R$6.732,00| R$2.808,97| 1.54| R$3.300,00| R$3.432,00|
| 22 | R$30.800,00| R$12.327,57| R$6.732,00| R$2.694,45| 1.68| R$3.300,00| R$3.432,00|
| 23 | R$33.600,00| R$12.900,00| R$6.732,00| R$2.584,61| 1.82| R$3.300,00| R$3.432,00|
| 24 | R$36.400,00| R$13.405,28| R$6.732,00| R$2.479,24| 1.97| R$3.300,00| R$3.432,00|

Para o cálculo do VPL, deve-se utilizar o VP Receita total e subtrair o VP Custos totais do período de 24 meses, deste modo, obtêm-se os seguintes valores:

		VPL = VP Receita - VP Despesas
		VPL = R$152.100,47 - R$108.537,67
		VPL = R$43.562,80

### Tabela de Novos Usuários

| Período| Novos Usuários| Churn Mensal (15%)| Usuários ativos| Cliques| 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| 0| 0| 0| 0| 0|   
| 1| 0| 0| 0| 0|   
| 2| 0| 0| 0| 0|   
| 3| 6| 1| 5| 585|   
| 4| 6| 1| 10| 585|   
| 5| 6| 1| 15| 585|   
| 6| 6| 1| 20| 585|   
| 7| 6| 1| 25| 585|   
| 8| 6| 1| 30| 585|   
| 9| 12| 2| 40| 1170|   
| 10| 12| 2| 50| 1170|   
| 11| 12| 2| 60| 1170|   
| 12| 12| 2| 70| 1170|   
| 13| 12| 2| 80| 1170|   
| 14| 12| 2| 90| 1170|  
| 15| 18| 3| 105| 1755|   
| 16| 18| 3| 120| 1755|   
| 17| 18| 3| 135| 1755|   
| 18| 18| 3| 150| 1755|   
| 19| 18| 3| 165| 1755|   
| 20| 18| 3| 180| 1755|
| 21| 23| 3| 200| 2340| 
| 22| 23| 3| 220| 2340| 
| 23| 23| 3| 240| 2340|
| 24| 23| 3| 260| 2340|

### Índice Benefício Custo (IBC)

O cálculo do IBC é simples, dado que:

		IBC = VPL Fluxo de Benefícios / VPL Investimento Inicial (Período 0)
		IBC = R$43.562,80 / R$14.700,00
		IBC ≅ 2,96

O IBC total estimado, após o período de 24 meses é de aproximadamente **2,96**.

### CAC

Custo de aquisição médio de clientes neste período, ficaria em:

		R$157,30.

### Lifetime Value (LTV) 

A partir de um contrato mínimo de 6 meses, o LTV se estabelece em **R$840,00** por usuário, uma vez que o valor mensal é de **R$140,00**.

### Período de Retorno (Payback)

O período de retorno é de 17 meses, onde os custos já foram superados pelos ganhos.

### Benefícios

Os Benefícios do projeto são, principalmente:

* Acesso rápido e facilitado aos documentos do cliente (ajuda na rastreabilidade)
* Diminuição dos custos do cliente(menos impressão e/ou redução de espaço para armazenamento)
* Segurança da informação através do controle de usuários
* Aumento na produtividade (livre de preocupação)

### Riscos

Os Riscos do projeto são, principalmente:

* Não atender as expectativas do cliente
* Má gestão financeira ao longo do crescimento do projeto
* Vazamento de informações dos clientes(falha de segurança)
* Concorrência mais estabelecida no mercado pode dificultar, ERP's como: Bling, ERP Suíte, Actana, entre outras.

### Slides Estoqueasy

https://cutt.ly/EHqjNyZ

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
Esses são as principais funcionalidades onde o valor para o cliente é obtido.

5. Criar Produto
6. Criar matéria prima
7. Ler Produto
8. Ler matéria prima
9. Criar venda
10. Ler venda
11. Editar Produto
12. Editar Matéria Prima
13. Editar Venda

Essas funcionalidades possibilitam as mais importantes ou fazem parte do fluxo principal (como no caso de cadastro do produto)

14. Criar Fornecedor
15. Ler Fornecedor
16. Editar Fornecedor
17. Deletar Produto
18. Deletar Materia-prima
19. Deletar Venda
20. Deletar fornecedor
21.Emitir relatório de tipos de produtos realizados 

Neste caso a entidade de fornecedor serve para adicionar uma funcionalidade, sendo esta a de fornecer mais informações de onde comprar uma matéria prima quando esta estiver acabando.

## Definição dos responsáveis por Entidade

### Gabriel Moraes Fornecedor
### Lucca Borges  Produto
### Marcos Paulo  Venda
### Matheus Maia Matéria - prima
### Matheus Melo Relatório

## Responsividade Mobile First



