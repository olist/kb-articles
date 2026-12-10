# Como integrar e usar Hotmart

A integração liga a loja Hotmart ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o Hotmart no grupo de plataformas de e-commerce.
4. Clique em **instalar** e avance até a etapa **Conexão**.
5. Preencha o acesso da loja.

### Configurar o canal

1. Em **Início > Integrações**, no card do canal, clique em **gerenciar**.
2. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão. O aviso **Verificando autenticação** pode aparecer nessa aba.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

3. Abra a aba **Produtos** e ajuste **Regras de Estoque**, **Preços** e **Fluxo de Produtos**.

#### Regras de estoque

Nenhum campo abaixo é obrigatório.

- Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
- Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
- Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

![Regras de estoque do conector](screenshots/2.png)

#### Preços

- Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
- Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
- Em **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas, como 10,00, e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
- Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**, com limite de preço, peso **De**/**Até** e valor do frete em R$.

![Regras de utilização de preços](screenshots/3.png)

![Regra de preço e peso por faixa](screenshots/4.png)

#### Fluxo de produtos

- Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
- Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
- Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
- Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.

![Fluxo de produtos](screenshots/5.png)

4. Abra a aba **Pedidos** e ajuste **Fluxo de Pedidos**, **Dados Fiscais** e **Custos**.

#### Fluxo de pedidos

Ligue ou desligue:

- **Formatar nome dos contatos**
- **Importar valor do frete**
- **Sincronização automática de pedidos**
- **Enviar e-mail ao alterar situação**
- **Importar cashback como desconto**
- **Enviar rastreamento ao marcar enviado**
- **Marcar pedido como entregue**

Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

![Fluxo de pedidos](screenshots/6.png)

#### Dados fiscais

- Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
- Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
- Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza.

![Dados fiscais da integração](screenshots/7.png)

#### Custos

- Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
- Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

![Custos da integração](screenshots/8.png)

5. Abra a aba **Mapeamentos** e relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**.

Em situações, informe **Código da situação no E-commerce** com um código ainda não gravado e escolha **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Use **Permite retroceder situação** se a situação puder voltar.

![Mapeamento de situações de pedidos](screenshots/9.png)

Em recebimento, ligue **Importar forma de recebimento nos pedidos**, defina **Forma padrão**, escolha **Meio** como **Banco** ou **Gateway**, selecione **Meio de recebimento** e **Categoria financeira padrão**.

![Mapeamento de formas de recebimento](screenshots/10.png)

Em frete, informe **Forma de envio**, selecione **Forma de frete** já cadastrada no ERP e preencha **Código na integração**.

![Mapeamento de formas de frete](screenshots/11.png)

6. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
7. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.
8. Clique em **Atribuir categoria**.
9. Clique em **Salvar** para gravar a configuração do conector.

   ![Painel de categorias da loja](screenshots/15.png)

## Resultado
O card do canal em **Integrações** oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
