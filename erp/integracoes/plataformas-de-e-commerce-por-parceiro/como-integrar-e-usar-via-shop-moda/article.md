# Como integrar e usar Via Shop Moda

A integração liga a loja Via Shop Moda ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração**.
3. Selecione o canal no grupo de plataformas de ecommerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. Na etapa de preços, escolha a regra, como percentual em regras de preço, e confirme a instalação.

### Configurar o conector

1. Acesse **Início > Integrações**.
2. No card do canal, escolha **gerenciar**.
3. Na aba **Conexão**, confira o nome da integração e a situação.

#### Regras de estoque

4. Na aba **Produtos**, abra **Regras de Estoque**.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

#### Preços

8. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
9. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
10. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
11. Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**, com limite de preço máximo, valor até, peso de/até e valor do frete.

#### Fluxo de produtos

12. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
13. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
14. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

#### Pedidos

15. Na aba **Pedidos**, abra **Fluxo de Pedidos**.
16. Ajuste **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
17. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
18. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
19. Selecione a **Natureza de operação para venda**.
20. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a outra natureza.
21. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
22. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

23. Na aba **Mapeamentos**, relacione **Situações de Pedidos**: informe o **Código da situação no E-commerce**, a **Situação no Sistema ERP** e se **Permite retroceder situação**.
24. Em **Formas de Recebimento**, defina **Importar forma de recebimento nos pedidos**, a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
25. Em **Formas de Frete**, informe a **Forma de envio**, a **Forma de frete** e o **Código na integração**.
26. Em **Categorias**, informe o **Código da categoria no E-commerce**.
27. Clique em **Salvar** para gravar a configuração.

### Mapear categoria pelo seletor

1. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
2. No painel **Categorias**, pesquise ou selecione a categoria da loja em **Pesquise a categoria ou selecione abaixo**.
3. Clique em **Atribuir categoria** para confirmar a escolha.

## Resultado
O card do canal instalado oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
