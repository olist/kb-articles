# Como integrar e usar Moovin

A integração liga a loja Moovin ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O canal precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado como card com **gerenciar**.

## Importante
- Os campos da configuração não são obrigatórios.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione **Moovin** no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

5. Na etapa de preços, escolha a regra de utilização, como **Conforme regras de preço**, e informe o **Percentual** com vírgula e duas casas decimais.

   ![Etapa de preços da instalação](screenshots/14.png)

6. Clique em **Salvar**. A conexão e a regra de preço ficam gravadas.

### Ajustar o conector

1. Acesse **Início > Integrações**.
2. No card do canal, clique em **gerenciar**.
3. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

4. Abra a aba **Produtos** e, em **Regras de Estoque**, escolha **Atualizar estoque na loja virtual a partir do ERP**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.

   ![Regras de estoque do conector](screenshots/2.png)

5. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
6. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
7. Em **Preços**, escolha **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.

   ![Regras de utilização de preços](screenshots/3.png)

8. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
9. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
10. Clique em **Adicionar regra de preço e pesos**. Escolha **Valor fixo** ou **Por faixa de peso**. Na faixa, informe o limite de preço máximo, o valor até, o peso de e até e o valor do frete, em reais com vírgula.

   ![Regra de preço e peso por faixa](screenshots/4.png)

11. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
12. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
13. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses comportamentos.

   ![Fluxo de produtos](screenshots/5.png)

14. Abra a aba **Pedidos** e, em **Fluxo de Pedidos**, ajuste **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
15. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

16. Em **Dados Fiscais**, escolha **Envio de dados da NFe**: **Automático ao autorizar nota fiscal** ou **Manual**.
17. Selecione **Natureza de operação para venda**. Para usar outra natureza, ligue **Natureza diferente para contribuintes do ICMS** e selecione a natureza no segundo seletor.

   ![Dados fiscais da NFe e natureza de operação](screenshots/7.png)

18. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Escolha **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.

   ![Custos da comissão](screenshots/8.png)

19. Abra **Mapeamentos** e, em **Situações de Pedidos**, informe **Código da situação no E-commerce** com o código da loja. Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Ajuste **Permite retroceder situação**.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

20. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

21. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** e **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

22. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
23. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja. Você também pode informar **Código da categoria no E-commerce**.
24. Clique em **Atribuir categoria**.

   ![Painel de categorias com a categoria selecionada](screenshots/15.png)

25. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
No card do canal em **Integrações**, a opção **gerenciar** abre a aba **Conexão** com a integração conectada.
