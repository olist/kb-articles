# Como integrar e usar Simplo7

A integração do Simplo7 liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Com a reserva de estoque habilitada, evite **Automático ao salvar a nota fiscal** em **Lançamento de estoque para saídas**.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o Simplo7 no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. Na etapa de preços, escolha a regra de utilização de preços. O assistente deixa a conexão e a regra de preço prontas para a confirmação final.

### Gerenciar o canal

1. Em **Início > Integrações**, no card do Simplo7, clique em **gerenciar**.
2. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão. O campo não é obrigatório. Pode aparecer o aviso **Verificando autenticação**.
3. Na aba **Produtos**, abra **Regras de Estoque**, **Preços** e **Fluxo de Produtos**. Nenhum campo abaixo é obrigatório.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser usá-lo.
 - Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
 - Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
 - Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**, com limite de preço máximo, valor até, peso de/até e valor do frete.
 - Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
 - Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.
4. Na aba **Pedidos**, abra **Fluxo de Pedidos**, **Dados Fiscais** e **Custos**. Nenhum campo abaixo é obrigatório.
 - Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
 - Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
 - Selecione **Natureza de operação para venda** entre as naturezas já cadastradas.
 - Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza.
 - Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal e escolha **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.
5. Na aba **Mapeamentos**, relacione os cadastros. Nenhum campo abaixo é obrigatório.
 - Em **Situações de Pedidos**, informe **Código da situação no E-commerce** com o código da loja, sem reutilizar códigos já gravados, e selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Use **Permite retroceder situação** se a situação puder voltar.
 - Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos**, escolha **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
 - Em **Formas de Frete**, informe **Forma de envio**, selecione **Forma de frete** já cadastrada no ERP e informe **Código na integração**.
 - Em **Categorias**, informe **Código da categoria no E-commerce** ou clique no ícone de corrente ao lado do código. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e clique em **Atribuir categoria**.
6. Clique em **Salvar**. A configuração do conector é gravada.

## Resultado
O card do canal em **Integrações** oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.
