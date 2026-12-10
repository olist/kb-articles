# Como integrar e usar iSET

A integração com a iSET liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Em **Início > Integrações**, você instala o canal e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- A iSET precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalada como card com **gerenciar**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático ao salvar a nota fiscal.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar a iSET

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione a iSET no grupo de plataformas de e-commerce.
4. Clique em **instalar**.
5. Na etapa **Conexão**, preencha o acesso da loja.
6. Na etapa de preços, escolha a regra de utilização, como percentual em regras de preço, e conclua a confirmação final do assistente. A conexão e a regra de preço ficam prontas nessa confirmação.

### Gerenciar a integração

1. Em **Início > Integrações**, no card da iSET, clique em **gerenciar**.
2. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório. Pode aparecer o aviso **Verificando autenticação**.

#### Produtos

3. Na aba **Produtos**, ajuste **Regras de Estoque**, **Preços** e **Fluxo de Produtos**. Nenhum campo abaixo é obrigatório.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
 - Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
 - Com **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
 - Com **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas, como 10,00, e **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
4. Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso **De** e **Até** e o valor do frete, com valores em R$ e vírgula decimal.
5. Em **Fluxo de Produtos**, defina o envio e a importação de imagens, os dias de preparação e o SKU:
 - **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
 - **Ao importar produtos**: **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
 - Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o código na importação.

#### Pedidos

6. Na aba **Pedidos**, ajuste **Fluxo de Pedidos**, **Dados Fiscais** e **Custos**. Nenhum campo abaixo é obrigatório.
 - Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
 - Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
 - Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
 - Ligue **Natureza diferente para contribuintes do ICMS** para revelar o segundo seletor de natureza e escolha a natureza.
 - Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

7. Na aba **Mapeamentos**, relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**. Nenhum campo abaixo é obrigatório.
 - Em situações, informe **Código da situação no E-commerce** com o código da loja, sem reutilizar códigos já gravados. Em **Situação no Sistema ERP**, escolha **Selecione**, **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Use **Permite retroceder situação** se a situação puder voltar.
 - Ligue **Importar forma de recebimento nos pedidos** para trazer a forma da loja. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
 - No frete, informe **Forma de envio**, **Forma de frete** já cadastrada no ERP e **Código na integração**.
8. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
9. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja. O código pode ir em **Código da categoria no E-commerce**.
10. Clique em **Atribuir categoria**.
11. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card da iSET em **Integrações** oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.

## Informações adicionais
- O estoque enviado à loja pode ser o saldo físico, o saldo disponível ou não ser atualizado.
- O preço pode ser fixo, vir de uma lista ou seguir regras com percentual, base de cálculo e faixas de peso.
- A sincronização de pedidos pode trazer frete e rastreio, enviar email de situação e tratar cashback como desconto.
- O envio da NFe pode ser automático ao autorizar a nota ou manual, com natureza de operação própria e outra natureza para contribuinte do ICMS.
