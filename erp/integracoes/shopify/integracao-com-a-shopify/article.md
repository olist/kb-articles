# Integração com a Shopify

## Pré-requisitos
- Tenha na conta os registros que serão escolhidos na integração: natureza de operação, forma de recebimento, categoria financeira, frete, depósito e lista de preços.

## Importante
- Nenhum campo destas abas é obrigatório.
- Para a loja trocar dados com o ERP, a aba **Conexão** precisa estar conectada à Shopify. Na instalação, a tela avisa quando ainda não há conexão.
- Em **Custos**, **Valor fixo (R$)** e **Taxa (%)** são alternativas, separadas por ou.
- A comissão é a cobrada pelos pedidos criados diretamente na plataforma. Ela entra no módulo de custos do ecommerce, junto dos custos da integração e dos custos de cada canal.
- A base de cálculo da comissão só oferece **Total da venda** e **Total da venda sem frete**.
- Se o ERP identificar divergência entre nota fiscal e pagamento integrado na opção recomendada, o pagamento será considerado como não integrado.

## Instruções
### Instalar a integração

1. Acesse **Início > Integrações**.
2. Adicione uma integração, escolha **Shopify** e instale.
3. Na aba **Conexão**, confira **Nome da integração no ERP**. O campo é opcional e pode vir preenchido como Shopify.
4. Se a loja ainda não estiver vinculada, leia o aviso **Você não está conectado na Shopify** e acesse o link **Acesse a ajuda sobre a integração**. A integração fica instalada, com a aba **Conexão** pronta para vincular a loja.

### Ajustar as regras no gerenciamento

1. Acesse **Início > Integrações**.
2. Localize o card **Shopify** e clique em **gerenciar**.
3. Na aba **Conexão**, confira **Nome da integração no ERP**. Com a loja vinculada, a tela indica **conectada** e oferece **gerenciar**.

#### Produtos

4. Abra **Regras de Estoque**, **Preços** e **Fluxo de Produtos** e ajuste os campos:
   - **Atualizar estoque**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
   - **Lançamento de estoque para saídas**: **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
   - **Utilizar estoque de segurança**.
   - **Forma para aplicar valores adicionais**.
   - **Ao importar produtos**: imagens como anexos ou apenas como URL externa.
   - **Enviar imagens ao sincronizar**: **Apenas para novos produtos** ou **Sim**.
   - **Na importação, ao atualizar produto, atualizar Código (SKU)**.
   - **Enviar descrição complementar na sincronização**.

#### Pedidos

5. Abra **Fluxo de Pedidos** e defina:
   - **Sincronização automática de pedidos**.
   - **Importar valor do frete nos pedidos**.
   - **Formatar nome dos contatos no recebimento dos pedidos**.
   - **Utiliza Interpretador de endereços não estruturados para tratar os endereços**.
   - **Completar endereço do cliente a partir do CEP na importação de pedidos**: **Não**, **Apenas se bairro não está informado** ou **Sempre**.
   - **Configuração para obter endereço**: o endereço é montado de quatro formas a partir de Address 1 e Address 2. Uma delas é Address 1 (Rua + Número + Bairro) e Address 2 (Complemento).
   - **Separar pedido por location**.
   - **Enviar rastreamento ao alterar a situação no ERP para enviado**.
   - **Marcar pedido como entregue ao alterar a situação no ERP**.
   - **Defina como processar valores diferentes entre nota fiscal e pagamento integrado**: **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
6. Abra **Dados Fiscais** e escolha **Natureza de operação para venda** entre as naturezas já cadastradas. Ela define a natureza padrão dos pedidos importados.
7. Marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** se esses destinatários devem usar outra natureza. Escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica se o cliente é contribuinte e aplica a natureza selecionada.

   ![Dados fiscais da integração Shopify, com natureza de venda e opção para contribuintes do ICMS](screenshots/145.png)

8. Abra **Custos** e informe a comissão da loja virtual em **Valor fixo (R$)** ou em **Taxa (%)**. Use reais ou percentual com vírgula decimal. Selecione **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração Shopify, com valor fixo, taxa e base de cálculo da comissão](screenshots/146.png)

#### Mapeamentos

9. Abra **Situações de Pedidos**, **Formas de Recebimento** e **Formas de Frete**.
10. Relacione os códigos da Shopify aos cadastros do ERP. Adicione situações padrão, um novo mapeamento de situação ou linhas de **Código na integração**. O código é o da situação, do recebimento ou do frete na Shopify.
11. Em situações, escolha entre **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** e **Em devolução**.
12. Defina também **Permite retroceder situação dos pedidos na sincronização de situações**, **Importar forma de recebimento nos pedidos**, **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**. A categoria é uma categoria já cadastrada.

#### Outros

13. Abra **Configurações Adicionais**.
14. Em **Campo para obter CPF/CNPJ**, informe o nome do campo na Shopify de onde o ERP lê o documento. Não informe o número do documento. Ajuste também as opções de atributos do pedido.
15. Clique em **Salvar** no rodapé para gravar as regras da integração.

## Resultado
Sem vínculo, a aba **Conexão** exibe **Você não está conectado na Shopify** e o link **Acesse a ajuda sobre a integração**. Com a loja vinculada, a aba indica **conectada** e oferece **gerenciar**. Cada aba troca as regras sem sair da integração Shopify.

## Informações adicionais
- Os códigos de situação do ecommerce são relacionados às situações do ERP.
- O mapeamento de **Formas de Recebimento** define o preenchimento da forma de recebimento nos pedidos importados. A ajuda dessa seção inclui um vídeo explicativo.
