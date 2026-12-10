# Como integrar e usar Cartbuy

A integração do Cartbuy liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- O Cartbuy precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado como card com **gerenciar**.
- Depósito de empresa conectada sem envio de dados não entra no saldo enviado à loja.
- Com a reserva de estoque habilitada, o lançamento de estoque não recomenda a opção automática ao salvar a nota.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Os campos do conector não são obrigatórios.

## Instruções
### Instalar o Cartbuy

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o Cartbuy no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. Na etapa de preços, escolha a regra de preço e confirme a etapa final do assistente. A conexão e a regra de preço ficam prontas com essa confirmação.

### Configurar o Cartbuy

1. Em **Início > Integrações**, no card do Cartbuy, clique em **gerenciar**.
2. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com o nome da integração e a situação](screenshots/1.png)

3. Na aba **Produtos**, abra **Regras de Estoque**. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.

   ![Regras de estoque do conector](screenshots/2.png)

4. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
5. Em **Preços**, escolha **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.

   ![Regras de utilização de preços](screenshots/3.png)

6. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
7. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas, como 10,00. Em **Forma para aplicar os valores adicionais**, escolha **Base simples** ou **Base por dentro**.
8. Clique em **Adicionar regra de preço e pesos** se quiser uma regra extra. Escolha **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete, com vírgula nos valores em R$.

   ![Regra de preço e peso por faixa](screenshots/4.png)

9. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** como **Sim** ou **Apenas para novos produtos**. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses comportamentos.

   ![Fluxo de produtos, imagens e SKU](screenshots/5.png)

10. Na aba **Pedidos**, abra **Fluxo de Pedidos**. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.

   ![Fluxo de pedidos do conector](screenshots/6.png)

11. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
12. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**. Selecione **Natureza de operação para venda**. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a segunda natureza.

   ![Dados fiscais, NFe e natureza de operação](screenshots/7.png)

13. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos, valor fixo, taxa e base da comissão](screenshots/8.png)

14. Na aba **Mapeamentos**, abra **Situações de Pedidos**. Informe **Código da situação no E-commerce** com um código da loja que ainda não esteja gravado. Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Ajuste **Permite retroceder situação** se precisar.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

15. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

16. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** e **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

17. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
18. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

19. Clique em **atribuir categoria**.
20. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
No card do canal instalado, **gerenciar** abre as abas do conector. Na aba **Conexão**, você confere a situação da integração.

## Informações adicionais
- Na aba **Conexão** pode aparecer o aviso **Verificando autenticação**.
- **Conforme lista de preços** exibe o seletor de lista. **Conforme regras de preço** exibe percentual, forma de aplicação e **Adicionar regra de preço e pesos**.
- Ligar **Natureza diferente para contribuintes do ICMS** exibe um segundo seletor de natureza.
