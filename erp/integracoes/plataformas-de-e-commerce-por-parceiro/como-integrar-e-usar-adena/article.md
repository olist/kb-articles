# Como integrar e usar Adena

A integração liga a loja Adena ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias. Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Se a reserva de estoque estiver habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Situações, formas de recebimento, formas de frete e categorias do mapeamento usam cadastros já existentes no ERP e os códigos da loja.
- Os campos da configuração não são obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione **Adena** no grupo de plataformas de e-commerce.
3. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

4. Na etapa de preços, em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Etapa de preços da instalação](screenshots/14.png)

5. Clique em **Salvar** para concluir a instalação.

Para ajustar um canal já instalado:

6. Em **Início > Integrações**, no card da Adena, clique em **gerenciar**.
7. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. Pode aparecer o aviso **Verificando autenticação**.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

8. Na aba **Produtos**, abra **Regras de Estoque**. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**. Marque **Utilizar estoque de segurança** se quiser usá-lo.

   ![Regras de estoque do conector](screenshots/2.png)

9. Em **Preços**, escolha a **Regra de utilização de preços**. Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**. Em **Conforme regras de preço**, informe o **Percentual** e a **Forma para aplicar os valores adicionais**.

   ![Regras de utilização de preços](screenshots/3.png)

10. Clique em **Adicionar regra de preço e pesos**. Em **Regra de preço e peso**, escolha **Valor fixo** ou **Por faixa de peso**. Se usar faixa, informe o limite de preço máximo, o valor até, o peso **De** e **Até** e o valor do frete, com valores em R$ e vírgula decimal.

   ![Regra de preço e peso por faixa](screenshots/4.png)

11. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** (**Sim** ou **Apenas para novos produtos**) e **Ao importar produtos** (**Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**). Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos](screenshots/5.png)

12. Na aba **Pedidos**, abra **Fluxo de Pedidos**. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

13. Em **Dados Fiscais**, em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**. Selecione a **Natureza de operação para venda**. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a segunda natureza.

   ![Dados fiscais do conector](screenshots/7.png)

14. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos e comissão da integração](screenshots/8.png)

15. Na aba **Mapeamentos**, abra **Situações de Pedidos**. Informe o **Código da situação no E-commerce** enviado pela loja, sem reutilizar código já gravado, e a **Situação no Sistema ERP**. Ligue **Permite retroceder situação** só se quiser permitir o retorno.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

16. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma do pedido. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

17. Em **Formas de Frete**, informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

18. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

19. Clique em **Atribuir categoria**.
20. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card da Adena em **Início > Integrações** oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
