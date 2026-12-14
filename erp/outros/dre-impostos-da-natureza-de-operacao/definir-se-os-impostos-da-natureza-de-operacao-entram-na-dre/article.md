# Definir se os impostos da natureza de operação entram na DRE

No cadastro da natureza de operação de saída, você define se os impostos das notas e dos pedidos entram nas deduções do DRE. Com **Considerar impostos no DRE** em **Sim**, esses impostos entram nas deduções mesmo quando a operação não é tratada como receita, como em bonificação, doação ou brinde.

O campo fica em **Configurações avançadas** e não depende de **Considerar como receita no DRE**. Ao escolher a **Finalidade**, **Considerar impostos no DRE** recebe um padrão, que você pode ajustar no cadastro.

## Importante
- Os meses já salvos do DRE só mudam depois de recalcular os valores.
- Doação e brinde não são opções de **Finalidade**.

## Instruções
1. Acesse a lista de **Naturezas de operação**.
2. Clique em **Incluir** para cadastrar uma natureza de saída.
3. Selecione a **Finalidade** entre **Normal**, **Devolução**, **Bonificação** e **Remessa**. Ao trocar a **Finalidade**, **Considerar impostos no DRE** passa ao padrão dessa finalidade.
4. Clique em **exibir**, ao lado do título de **Configurações avançadas**, se a seção estiver recolhida.

   ![Configurações avançadas com Finalidade Normal e Considerar impostos no DRE em Sim](screenshots/4.png)

5. Selecione **Sim** ou **Não** em **Considerar impostos no DRE**. O campo não é obrigatório. Essa escolha define se os impostos das notas e dos pedidos da natureza entram nas deduções do DRE.

## Informações adicionais
### Padrão conforme a finalidade

- Com **Normal**, **Considerar impostos no DRE** fica em **Sim**.
- Com **Bonificação**, **Considerar como receita no DRE** fica em **Não** e **Considerar impostos no DRE** fica em **Sim**.
- Com **Remessa** e com **Devolução**, **Considerar impostos no DRE** fica em **Não**.

### O que o campo controla

Os impostos da nota fiscal, do pedido de venda e o estorno das devoluções entram nas deduções do DRE conforme **Considerar impostos no DRE**. **Considerar como receita no DRE** controla só a receita bruta.

### Exemplo com nota de bonificação

Em uma nota de bonificação de R$ 1.000,00, com ICMS de R$ 180,00 e custo de R$ 600,00, com **Considerar impostos no DRE** em **Sim**, as deduções ficam em R$ 180,00, o CMV em R$ 600,00 e o resultado em -R$ 780,00.
