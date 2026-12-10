# Como integrar e usar Yampi

A integração do Yampi com o ERP da Olist liga a loja ao ERP para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Em **Início > Integrações**, você instala o canal e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O Yampi precisa aparecer em **adicionar integração**, no grupo de plataformas de ecommerce, ou já estar instalado.
- Para mapear, use situações, formas de recebimento, formas de frete e categorias já cadastradas no ERP, além dos códigos da loja.

## Importante
- Empresa conectada sem envio de dados fica de fora dos saldos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático ao salvar a nota fiscal.
- Não reutilize um código de situação que já esteja gravado no mapeamento.

## Instruções
1. Acesse **Início > Integrações**.
2. Se o Yampi ainda não estiver instalado, clique em **adicionar integração**, selecione **Yampi** e clique em **instalar**.
3. Na etapa **Conexão**, preencha o acesso da loja e conclua a instalação até o card do Yampi aparecer.
4. No card do **Yampi**, clique em **gerenciar**.
5. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão. O campo não é obrigatório. A tela pode exibir o aviso **Verificando autenticação**.

   ![Aba Conexão do Yampi com nome da integração e situação](screenshots/1.png)

6. Abra **Produtos** e depois **Regras de Estoque**. Os campos não são obrigatórios.
7. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha uma opção:
 - **Não atualizar**
 - **Enviar saldo físico**
 - **Enviar saldo disponível**
8. Em **Lançamento de estoque para saídas**, escolha uma opção:
 - **Usar configuração padrão da conta**
 - **Manual**
 - **Automático ao autorizar a nota fiscal**
 - **Automático ao salvar a nota fiscal**
 - **Automático ao salvar o pedido**
 - **Automático ao marcar pedido como enviado**
9. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque do Yampi](screenshots/2.png)

10. Em **Preços**, escolha **Regra de utilização de preços**. O campo não é obrigatório:
 - **Preço fixo**
 - **Conforme lista de preços**
 - **Conforme regras de preço**
11. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
12. Se escolher **Conforme regras de preço**, preencha **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

13. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Informe, se quiser, o limite de preço máximo, o valor até, o peso de e até e o valor do frete. Use vírgula nos valores em R$.

   ![Regra de preço e peso por faixa](screenshots/4.png)

14. Em **Fluxo de Produtos**, ajuste o envio e a importação de produtos. Os campos não são obrigatórios.
15. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos: imagens, preparação e SKU](screenshots/5.png)

18. Abra **Pedidos** e depois **Fluxo de Pedidos**. Ligue ou desligue cada interruptor. Nenhum é obrigatório:
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos do Yampi](screenshots/6.png)

20. Em **Dados Fiscais**, escolha **Envio de dados da NFe**: **Automático ao autorizar nota fiscal** ou **Manual**.
21. Selecione **Natureza de operação para venda**.
22. Ligue **Natureza diferente para contribuintes do ICMS** se a venda ao contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais: NFe e natureza de operação](screenshots/7.png)

23. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Os campos não são obrigatórios.
24. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração: valor fixo, taxa e comissão](screenshots/8.png)

25. Abra **Mapeamentos** e depois **Situações de Pedidos**.
26. Clique em **adicionar mapeamento**. Informe **Código da situação no E-commerce** e selecione **Situação no Sistema ERP**:
 - **Em aberto**
 - **Faturado**
 - **Cancelado**
 - **Aprovado**
 - **Preparando envio**
 - **Enviado**
 - **Entregue**
 - **Pronto para envio**
 - **Dados incompletos**
 - **Não entregue**
 - **Em devolução**
27. Ligue **Permite retroceder situação** só se a situação puder voltar.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

28. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma usada no pedido.
29. Selecione **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

30. Em **Formas de Frete**, informe **Forma de envio**, selecione **Forma de frete** e preencha **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

31. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
32. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.

   ![Painel de categorias com a categoria selecionada](screenshots/15.png)

33. Clique em **Atribuir categoria**.
34. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do Yampi permanece em **Início > Integrações**, com **gerenciar**. Na aba **Conexão**, a situação mostra a integração conectada.

## Informações adicionais
No conector Yampi, as abas são **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.
