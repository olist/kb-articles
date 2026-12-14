# Entender as saídas previstas no relatório de necessidade de compra

No relatório de Necessidades de Compra do ERP da Olist, a coluna **Saídas previstas** mostra, por produto, as saídas que ainda não foram integradas ao estoque. Entram notas fiscais pendentes e autorizadas e pedidos de venda nas situações que você marca, inclusive **Cancelado**. O relatório fica em **Suprimentos > Necessidades de Compra**.

Esse valor entra no estoque virtual. Com **Considerar saídas previstas para cálculo de compra** marcada, ele também entra na sugestão de compra.

## Importante
- Não há filtro de situação da nota neste relatório.
- Notas com estoque estornado não entram nas saídas previstas.

## Instruções
### Pela tela

1. Acesse **Suprimentos > Necessidades de Compra**.
2. Marque, em **Situações de venda para saídas previstas**, as situações dos pedidos que devem entrar na coluna. O campo não é obrigatório e aceita mais de uma situação. Para incluir ou deixar de fora os pedidos cancelados, marque ou desmarque **Cancelado**. As opções são:
 - **Selecionar todas**
 - **Em aberto**
 - **Aprovado**
 - **Preparando envio**
 - **Faturado**
 - **Pronto para envio**
 - **Enviado**
 - **Entregue**
 - **Não entregue**
 - **Dados incompletos**
 - **Em devolução**
 - **Cancelado**

   ![Lista de situações de venda para saídas previstas](screenshots/1.png)

3. Informe o número de meses em **Considerar saídas previstas dos últimos** para limitar o horizonte. O campo não é obrigatório.
4. Marque **Considerar saídas previstas para cálculo de compra** para incluir essas saídas na sugestão de compra. Desmarque para deixar essas saídas fora do cálculo. O campo não é obrigatório.
5. Clique em **Gerar**.

   ![Relatório gerado com a coluna Saídas previstas](screenshots/3.png)

6. Leia a coluna **Saídas previstas** na tabela e o ícone de informação ao lado do título. O ícone mostra Notas fiscais pendentes e autorizadas e pedidos de venda nas situações selecionadas não integrados ao estoque. O relatório mostra o valor de saídas previstas por produto, formado pelas notas e pedidos descritos no ícone e pelas situações de venda marcadas.

   ![Texto do ícone da coluna Saídas previstas](screenshots/2.png)

### Imprimir ou baixar

1. Gere o relatório em **Suprimentos > Necessidades de Compra**.
2. Clique em **Imprimir** ou **Download**, ao lado de **Gerar**, para imprimir ou baixar o relatório já gerado.

## Resultado
A tabela do relatório exibe a coluna **Saídas previstas** com um valor por produto.

## Informações adicionais
### O estoque virtual desconta as saídas previstas

O ícone de **Estoque virtual** mostra a conta Estoque físico + Entradas previstas - Saídas previstas.

### A sugestão de compra pode incluir as saídas previstas

O ícone de **Comprar** mostra a conta Média mensal * Necessidade de compra - Estoque físico - Entradas previstas + Saídas previstas. As saídas previstas entram nesse cálculo quando **Considerar saídas previstas para cálculo de compra** está marcada.

### Saídas do período não é a mesma informação

**Saídas do período** é outra coluna. O ícone informa lançamentos de saída de estoque. O rodapé informa que a coluna contabiliza todos os lançamentos de saída de estoque.

### Naturezas sem controle de estoque ficam de fora

No filtro **Natureza de operação**, naturezas marcadas para não controlar estoque não são consideradas. Em multiempresa, quando a conta tem mais de uma empresa, o nome da natureza deve ser igual em todas as empresas.
