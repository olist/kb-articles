# Como integrar e usar Assinestore

A integração do Assinestore com o ERP da Olist liga a loja ao ERP para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal e, em seguida, ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, evite o lançamento automático de estoque ao salvar a nota.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione **Assinestore** no grupo de plataformas de e-commerce.
4. Clique em **instalar** e preencha o acesso da loja na etapa **Conexão**. A conexão fica pronta para a confirmação final do assistente.

### Configurar a integração

1. Acesse **Início > Integrações**.
2. No card do Assinestore, clique em **gerenciar**.
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

4. Na aba **Produtos**, abra **Regras de Estoque** e ajuste o envio de saldo. Nenhum campo é obrigatório.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque do conector](screenshots/2.png)

5. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
 - Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

6. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Na faixa, você pode definir limite de preço máximo, valor até, peso de/até e valor do frete.

   ![Regra de preço e peso por faixa](screenshots/4.png)

7. Em **Fluxo de Produtos**, defina imagens, preparação e SKU.
 - Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
 - Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
 - Marque **Na importação, atualizar Código (SKU)** para atualizar o código na importação.

   ![Fluxo de produtos: imagens, preparação e SKU](screenshots/5.png)

8. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste os interruptores e a regra de pagamento.
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
 - Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

9. Em **Dados Fiscais**, defina o envio da nota e a natureza.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
 - Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
 - Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza.

   ![Dados fiscais: NFe e natureza de operação](screenshots/7.png)

10. Em **Custos**, informe a comissão da integração.
 - **Valor fixo (R$)**: valor em reais com vírgula decimal.
 - **Taxa (%)**: percentual com vírgula decimal.
 - **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração](screenshots/8.png)

11. Na aba **Mapeamentos**, abra **Situações de Pedidos** e relacione o código da loja à situação do ERP. Não reutilize códigos já gravados.
 - **Código da situação no E-commerce**
 - **Situação no Sistema ERP**: **Selecione**, **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**
 - **Permite retroceder situação**

   ![Mapeamento de situações de pedidos](screenshots/9.png)

12. Em **Formas de Recebimento**, defina a importação e o meio já cadastrado.
 - **Importar forma de recebimento nos pedidos**
 - **Forma padrão**
 - **Meio**: **Banco** ou **Gateway**
 - **Meio de recebimento**
 - **Categoria financeira padrão**

   ![Mapeamento de formas de recebimento](screenshots/10.png)

13. Em **Formas de Frete**, relacione a forma da loja à forma do ERP.
 - **Forma de envio**
 - **Forma de frete**
 - **Código na integração**

   ![Mapeamento de formas de frete](screenshots/11.png)

14. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
15. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

16. Clique em **atribuir categoria**.
17. Clique em **Salvar**. A configuração do conector é gravada e a aba **Conexão** mostra a integração conectada.

## Informações adicionais
- Na aba **Conexão**, pode aparecer o aviso **Verificando autenticação**.
- **Conforme lista de preços** revela o seletor de lista. **Conforme regras de preço** revela percentual, forma de aplicação e **Adicionar regra de preço e pesos**.
- Ligar **Natureza diferente para contribuintes do ICMS** revela um segundo seletor de natureza.
