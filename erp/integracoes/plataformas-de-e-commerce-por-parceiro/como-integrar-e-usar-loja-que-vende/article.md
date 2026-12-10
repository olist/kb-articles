# Como integrar e usar Loja Que Vende

A integração liga a Loja Que Vende ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração** e selecione Loja Que Vende no grupo de plataformas de e-commerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

4. Na etapa de preços, escolha a regra de utilização de preços. A conexão e a regra ficam prontas para você concluir a instalação no assistente.

   ![Etapa de preços da instalação](screenshots/14.png)

### Ajustar o conector

Os campos abaixo não são obrigatórios.

1. Em **Início > Integrações**, no card de Loja Que Vende, escolha **gerenciar**.
2. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome e situação](screenshots/1.png)

3. Na aba **Produtos**, abra **Regras de Estoque** e defina:
 - **Atualizar estoque na loja virtual a partir do ERP**: Não atualizar, Enviar saldo físico ou Enviar saldo disponível
 - **Lançamento de estoque para saídas**: Usar configuração padrão da conta, Manual, Automático ao autorizar a nota fiscal, Automático ao salvar a nota fiscal, Automático ao salvar o pedido ou Automático ao marcar pedido como enviado
 - **Utilizar estoque de segurança**: marque se quiser usar o estoque de segurança

   ![Regras de estoque do conector](screenshots/2.png)

4. Em **Preços**, escolha **Regra de utilização de preços**: Preço fixo, Conforme lista de preços ou Conforme regras de preço. Em Conforme lista de preços, selecione **Lista de preços utilizada nos produtos**. Em Conforme regras de preço, informe **Percentual** com vírgula e duas casas decimais e **Forma para aplicar os valores adicionais**: Base simples ou Base por dentro.

   ![Regras de utilização de preços](screenshots/3.png)

5. Clique em **Adicionar regra de preço e pesos** e preencha **Regra de preço e peso**: Valor fixo ou Por faixa de peso. Na faixa, informe o limite de preço, o valor até, o peso De/Até e o valor do frete, com valores em R$ e vírgula decimal.

   ![Regra de preço e peso por faixa](screenshots/4.png)

6. Em **Fluxo de Produtos**, ajuste:
 - **Enviar imagens dos produtos ao sincronizar**: Sim ou Apenas para novos produtos
 - **Ao importar produtos**: Importar imagens como anexos ou Apenas importar a URL externa das imagens
 - **Enviar dias para preparação ao sincronizar**
 - **Na importação, atualizar Código (SKU)**

   ![Fluxo de produtos](screenshots/5.png)

7. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**. Em **Valores diferentes entre nota e pagamento**, escolha Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado) ou Considerar pagamento como Não integrado.

   ![Fluxo de pedidos](screenshots/6.png)

8. Em **Dados Fiscais**, defina **Envio de dados da NFe**: Automático ao autorizar nota fiscal ou Manual. Selecione **Natureza de operação para venda**. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a segunda natureza.

   ![Dados fiscais do conector](screenshots/7.png)

9. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Em **Base de cálculo da comissão**, escolha Total da venda ou Total da venda sem frete.

   ![Custos e comissão](screenshots/8.png)

10. Na aba **Mapeamentos**, abra **Situações de Pedidos**. Informe **Código da situação no E-commerce**, sem repetir um código já gravado, e escolha **Situação no Sistema ERP**: Em aberto, Faturado, Cancelado, Aprovado, Preparando envio, Enviado, Entregue, Pronto para envio, Dados incompletos, Não entregue ou Em devolução. Ajuste **Permite retroceder situação**.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

11. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser importar a forma no pedido. Informe **Forma padrão**, **Meio** (Banco ou Gateway), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

12. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** e **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

13. Clique em **Salvar**. A configuração do conector fica gravada.

### Mapear categoria da loja

1. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
2. No painel **Categorias**, use **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja. O campo **Código da categoria no E-commerce** não é obrigatório e pode ser preenchido pelo seletor.

   ![Painel de categorias da loja](screenshots/15.png)

3. Clique em **Atribuir categoria**. A categoria escolhida entra no mapeamento.

## Resultado
O card de Loja Que Vende em **Início > Integrações** oferece **gerenciar**. Na aba **Conexão**, a situação mostra a integração conectada.
