# Como configurar a natureza de operação

## Pré-requisitos
- A empresa precisa ter NF-e, notas fiscais, nota de entrada ou NFC-e para abrir a tela.
- Para natureza de saída, a empresa precisa ter NF-e, notas fiscais ou nota de entrada.
- Tenha em mãos os dados fiscais da operação: finalidade, regime tributário, CFOP, CSOSN ou CST e alíquotas.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Nenhum campo do formulário indica obrigatoriedade.
- Para gravar uma exceção, informe uma regra válida. Sem isso, a tela informa **Não foi possível salvar o cadastro** e **Uma regra de exceção válida deve ser informada**.
- A aba **DIFAL (ICMS-ST)** só aparece em natureza de saída e quando o DIFAL de ICMS-ST está habilitado para a empresa.
- A seção de retenções só aparece quando a exibição dos campos de retenção da nota fiscal está habilitada.

## Instruções
### Incluir a natureza de operação

1. Acesse **Configurações > Configurações ERP > Configurações do Sistema ERP > Notas Fiscais > Naturezas de operação de saída (tributação)**.
Na lista, pesquise pela descrição e use o filtro **Sem filtro**, **Ativas** ou **Inativas**. Para voltar à lista completa, use **limpar filtros**.

![Lista de naturezas de operação](screenshots/1.png)

2. Clique em **incluir natureza de operação**.

3. Preencha os dados da natureza.

#### Dados da natureza

- **Descrição**
- **Finalidade**: **Normal**, **Devolução**, **Bonificação** ou **Remessa**
- **Código de regime tributário**: **Simples nacional**, **Simples nacional - excesso de sublimite**, **Regime normal** ou **Microempreendedor Individual (MEI)**
- **Série**
- **Consumidor final**: **Sim** ou **Não**
- **Observações padrões para notas desta operação**: para exibir valores, use as variáveis disponíveis

![Cabeçalho do formulário da natureza de operação](screenshots/11.png)

4. Abra a aba **Simples** e informe a tributação do Simples.

#### Aba Simples

- **Código de situação da operação no Simples nacional (CSOSN)**: **101**, **102**, **103**, **201**, **202**, **203**, **300**, **400**, **500** ou **900**. O código **400** aparece como **Não tributada**.
- **CFOP**: código fiscal da operação. Use **Pesquisar** para localizar o código.
- **ICMS DIFAL para não contribuinte**: **Sim** ou **Não**. O texto ao lado é **ICMS para a UF de Destino**.
- **Código de benefício fiscal**
- **Observações do Simples** e **Informações ao Fisco**: para exibir valores, use as variáveis disponíveis

![Aba Simples da natureza de operação](screenshots/2.png)

5. Abra as abas **IPI**, **ISSQN**, **PIS** e **COFINS** e informe a situação tributária, a alíquota, a base quando existir, as observações e as informações ao Fisco de cada imposto.

#### IPI

- **CST do IPI**: **50 - Saída tributada**, **51** alíquota zero, **52** isenta, **53** não tributada, **54** imune, **55** suspensão, **99 Outras saídas** ou **Não destacar IPI**
- **Alíquota**
- **Código de enquadramento**

![Aba IPI](screenshots/3.png)

#### ISSQN

- **CST do ISSQN**: situação tributária, como tributado ou isento
- **Alíquota**
- **Base**
- **Descontar ISS**: **Sim** ou **Não**
- **Observações do ISSQN**
- **Informações ao Fisco**

![Aba ISSQN](screenshots/4.png)

#### PIS e COFINS

O **CST do PIS e do COFINS** usa a mesma lista nas duas abas:

- **01** a **09**: tributável normal, diferenciada, por unidade, monofásica alíquota zero, ST, alíquota zero, isenta, sem incidência ou suspensão
- **49 Outras Operações de Saída**
- **50** a **56**: direito a crédito
- **60** a **67**: crédito presumido
- **70 Aquisição sem Direito a Crédito**
- **71 Isenção**
- **72 Suspensão**
- **73 Alíquota Zero**

Informe também **Alíquota**, **Base**, as observações do imposto e **Informações ao Fisco**.

![Aba PIS](screenshots/5.png)

![Aba COFINS](screenshots/6.png)

6. Se a regra geral não bastar, clique em **Adicionar exceção**.
Escolha os estados em **Quando o destinatário for um destes estados** ou clique em **Qualquer estado**.
Escolha as origens em **Para as seguintes origens** ou clique em **Qualquer origem**. As origens são:

- **0** Nacional, exceto 3 a 5
- **1** Estrangeira, importação direta, exceto 6
- **2** Estrangeira, mercado interno, exceto 7
- **3** Nacional, com conteúdo de importação acima de 40% e até 70%
- **4** Nacional, com processos produtivos básicos
- **5** Nacional, com conteúdo de importação até 40%
- **6** Estrangeira, importação direta, sem similar
- **7** Estrangeira, mercado interno, sem similar
- **8** Nacional, com conteúdo de importação acima de 70%

Inclua **Produto** com **Código (SKU)** ou **NCM** e salve a linha. Avance com **próximo** somente depois de informar uma regra válida.

![Painel Adicionar exceção](screenshots/7.png)

![Linha de produto na exceção](screenshots/8.png)

![Linha de NCM na exceção](screenshots/9.png)

7. Clique em **exibir** em **Configurações avançadas**. Com a seção aberta, o link passa a ser **ocultar**.
Defina os campos abaixo.

#### Configurações avançadas

- **Preço considerado**: **Preço de custo** ou **Preço de venda ou promocional**. O preço de custo não é acatado em pedidos de venda.
- **Enviar para expedição**: **Sim** ou **Não**
- **Considerar como receita no DRE**: **Sim** ou **Não**
- **Considerar CMV no DRE**: **Sim** ou **Não**
- **Considerar impostos no DRE**: **Sim** ou **Não**. Com **Sim**, os impostos das notas e dos pedidos desta natureza entram nas deduções do DRE, mesmo sem considerar a operação como receita. Use **Sim** quando a empresa paga os impostos da operação, como em bonificação, doação ou brinde. Os meses já salvos do DRE só mudam depois de recalcular os valores.
- **Compra de produtor rural**: **Sim** ou **Não**
- **Permite lançamento e reserva de estoque**: **Sim** ou **Não**
- **Alíquota funrural**: percentual
- **Descontar funrural do total faturado**: **Sim** ou **Não**
- **Venda para Zona Franca de Manaus**: **Não**, **Sim, com desoneração para todos os produtos** ou **Sim, com desoneração apenas origem nacional**
- **Redução da Base de Cálculo do ICMS-ST**: **Padrão** ou **Antes de somar o IPI**
- **Descontar desoneração do total da nota fiscal**: **Sim** ou **Não**
- **Itens compõem valor total da NF-e**: **Compõem total da nota fiscal**; **Compõem total da nota fiscal, mas sem gerar faturas no XML da NFe** (o valor dos itens também não é considerado nas parcelas da nota fiscal); ou **Não** (todos os totalizadores e valores da nota são zerados)

![Configurações avançadas da natureza](screenshots/10.png)

![Ajuda de Considerar impostos no DRE](screenshots/12.png)

![Ajuda de Preço considerado](screenshots/17.png)

8. Clique em **salvar**. O formulário grava a tributação e o tratamento da natureza de saída, inclusive o efeito no DRE.

### Inativar a natureza de operação

1. Na lista, deixe o filtro em **Ativas**.
2. Abra o menu de ações da natureza.
3. Clique em **Inativar operação**. A natureza ativa é inativada pelo menu da linha. As naturezas inativas ficam no filtro **Inativas**.

   ![Menu da natureza ativa](screenshots/13.png)

### Reativar a natureza de operação

1. Na lista, abra o filtro de situação e escolha **Inativas**.
A lista mostra as colunas **Descrição**, **CFOP**, **Padrão**, **Série** e **Consumidor final**.
2. Abra o menu de ações da linha.
3. Clique em **Ativar operação**. No menu da natureza inativa, **Ativar operação** aparece no lugar de **Inativar operação**.

   ![Menu da natureza inativa](screenshots/14.png)

### Ajustar as configurações adicionais de tributação

1. Na lista, clique em **Configurações**, ao lado de **incluir natureza de operação**.
2. Ajuste as regras gerais de impostos, frete e bases de cálculo. Essas opções valem para a empresa e ficam separadas do cadastro de cada natureza.

   - **Impostos e frete na primeira parcela**: cobra impostos e frete na primeira parcela das notas fiscais de saída, pedidos de venda e propostas comerciais
   - **Considerar valor do frete na base de cálculo do IPI**
   - **Remover ICMS na base de cálculo do PIS/COFINS**
   - **Remover também o FCP**
   - **Remover ICMS DIFAL na base de cálculo do PIS/COFINS**
   - **Remover também o FCP do DIFAL**
   - **Considerar desconto do item na base de cálculo do ICMS ST**
   - **Considerar desconto do item na base de cálculo do IPI**
   - **Calcular automaticamente o valor aproximado dos impostos**: **Sim - Em todas as notas fiscais**, **Sim - Apenas em notas fiscais para consumidor final** ou **Não**
   - **Subtrair e recalcular valor do IPI em vendas originadas do e-commerce**: **Não**, **Apenas para pedidos importados do e-commerce** ou **Para pedidos importados do e-commerce e recebidos por API**
   - **Natureza de operação Tributação**

   ![Configurações adicionais de tributação](screenshots/15.png)

3. Clique em **salvar**.

### Usar ações da linha e em lote

1. Abra o menu da linha para **Clonar operação**, **Tornar padrão para venda**, **Tornar padrão para NFC-e**, **Tornar operação de entrada** ou **Enviar natureza para empresas**.
**Tornar padrão para venda** aparece no menu da natureza inativa. Para tornar a natureza uma operação de entrada, a empresa precisa ter nota de entrada.
2. Marque a caixa da linha para exibir **Enviar naturezas para empresas** e **Excluir naturezas de operação**.

   ![Ações em lote da lista](screenshots/16.png)
