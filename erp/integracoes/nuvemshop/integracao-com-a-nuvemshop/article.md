# Integração com a Nuvemshop

## Pré-requisitos
- Ter as naturezas de operação já cadastradas no ERP, para escolhê-las em **Dados Fiscais**.

## Importante
- Se aparecer **Você não está logado na Nuvemshop**, a conexão não segue só pelo nome. Abra o app **Sistema ERP da Olist** na loja de aplicativos da Nuvemshop e clique em **Instalar aplicativo**.
- Em **Regras de Estoque**, a empresa conectada não recebe dados. Os saldos dos depósitos dela ficam de fora.
- Com reserva de estoque habilitada, o lançamento automático ao salvar não é recomendado.

## Instruções
### Conectar pela tela

1. Acesse **Início > Integrações**.

   ![Lista de integrações com cards Nuvemshop](screenshots/61.png)

2. Clique em **Adicionar integração**.
3. No card **Nuvemshop**, categoria **Plataforma de e-commerce**, clique em **instalar**.

   ![Card Nuvemshop no catálogo](screenshots/62.png)

4. Em **Nome da integração no ERP**, mantenha **Nuvemshop** ou informe outro nome. O campo é opcional.

   ![Conectar Integração com o nome padrão](screenshots/63.png)

   ![Nome da integração preenchido](screenshots/64.png)

5. Na seção **Autenticação**, clique em **conectar com Nuvemshop**. A tela **Conectar Integração** segue para a autenticação da loja.

### Instalar o aplicativo na loja da Nuvemshop

1. Na tela **Conectar Integração**, leia o aviso **Você não está logado na Nuvemshop**.
2. Acesse o link **Sistema ERP da Olist** na loja de aplicativos da Nuvemshop.
3. Clique em **Instalar aplicativo**. Esse é o caminho indicado na tela para autenticar a loja quando você não está logado na Nuvemshop.

### Configurar pela tela de gerenciamento

1. Acesse **Início > Integrações**.
2. Clique em **gerenciar** no card da integração **Nuvemshop**.
3. Na aba **Conexão**, confira o nome da integração e o status **conectada**. Clique em **salvar** se alterar o nome.

   ![Aba Conexão com status conectada](screenshots/45.png)

#### Ajustar regras de estoque

Os campos desta tela são opcionais.

1. Em **Produtos > Regras de Estoque**, em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.

   ![Opções de atualização de estoque](screenshots/46.png)

2. Selecione os depósitos. A empresa conectada não recebe dados, e os saldos desses depósitos ficam de fora.

   ![Aviso sobre depósitos da empresa conectada](screenshots/47.png)

3. Em **Lançamento de estoque**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, **Automático ao salvar NF**, **Automático ao salvar pedido** ou **Automático ao marcar enviado**.
4. Se quiser, preencha **Identificador do depósito na Nuvemshop** e **Estoque de segurança**.

   ![Lançamento de estoque e estoque de segurança](screenshots/48.png)

#### Definir preços

Os campos são opcionais.

1. Em **Produtos > Preços**, em **Regra de utilização de preços para o e-commerce**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
2. Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**. Use uma lista já cadastrada no ERP.
3. Em **Conforme regras de preço**, informe **Percentual de acréscimo ou desconto** com vírgula decimal e **Forma para aplicar os valores adicionais**. **Base simples** aplica o percentual sobre o preço do produto mais o frete. **Base por dentro** inclui o percentual na base, e os adicionais ficam maiores.

   ![Preços com regras e base por dentro](screenshots/51.png)

4. Clique em **adicionar regra de preço e pesos**.
5. Em **Valor fixo**, informe **Para anúncios com preço até** e **Valor adicional**, em reais com vírgula decimal. A tela mostra um teto calculado de adicional. Com preço até 150,00 e adicional 12,50, o teto exibido é R$ 134,99.

   ![Modal de regra de preço em valor fixo](screenshots/58.png)

   ![Valor fixo com teto calculado](screenshots/59.png)

6. Em **Por faixa de peso**, use **Definir um limite de preço máximo** se quiser limitar o preço. Preencha **De** e **Até** em kg, com vírgula decimal, e **Valor do frete** em reais com vírgula decimal. Clique em **adicionar nova regra** para incluir outra faixa. Fechar o modal volta para **Preços** sem gravar.

   ![Regra por faixa de peso](screenshots/60.png)

#### Ajustar o fluxo de produtos

1. Em **Produtos > Fluxo de Produtos**, defina a importação de imagens, a atualização de SKU, o envio de imagens, o uso de variações como produto simples e o envio de categorias ao atualizar. A importação de imagens aceita **como anexos** ou **URL externa**. O envio de imagens aceita **Apenas para novos** ou **Sim**.

   ![Fluxo de produtos](screenshots/52.png)

#### Ajustar o fluxo de pedidos

1. Em **Pedidos > Fluxo de Pedidos**, ajuste sincronização, importação de frete, formatação de nomes, rastreamento, marcação de entregue, pagamento e intermediador. No pagamento, escolha **Utilizar valor integrado (Recomendado)** ou **Não integrado**. No intermediador, a opção **Sem intermediador** está disponível.

   ![Fluxo de pedidos](screenshots/54.png)

#### Definir dados fiscais

1. Em **Pedidos > Dados Fiscais**, escolha a emissão da NFe: **Automático ao autorizar** ou **Manual**.
2. Selecione **Natureza de operação de venda** entre as naturezas já cadastradas no ERP.
3. Se marcar **ICMS**, escolha a natureza para contribuintes.

   ![Dados fiscais com ICMS](screenshots/55.png)

#### Informar custos

1. Em **Pedidos > Custos**, informe **Valor fixo (R$)** e **Taxa (%)**, com vírgula decimal. Os campos são opcionais.
2. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos do canal](screenshots/56.png)

#### Escolher o modelo de etiqueta

1. Em **Pedidos > Logística do canal**, em **Modelo de etiquetas para impressão**, escolha **PDF** ou **ZPL**, conforme o método de impressão da sua operação.

   ![Logística do canal com etiqueta em PDF](screenshots/57.png)

Em **Mapeamentos**, relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**.

### Importar categorias do ecommerce

1. Em **gerenciar**, abra **Mapeamentos > Categorias**. A tabela tem **Categoria no Sistema ERP** e **Código no E-commerce**. O código é opcional.

   ![Mapeamento de categorias](screenshots/34.png)

2. Clique em **importar categorias do e-commerce** para trazer as categorias do canal.
3. Para relacionar uma categoria na hora, busque no seletor e clique em **Atribuir Categoria**. Clique em **Cancelar** para sair sem atribuir.

### Relacionar forma de recebimento por código

1. Em **Mapeamentos > Formas de Recebimento**, se a lista estiver vazia, a tela informa que não há formas relacionadas. Use a opção de habilitar a importação, se quiser trazer as formas do canal.
2. Abra o relacionamento da forma de recebimento.
3. Escolha **Informar código manualmente** e digite o código em **Código no E-commerce**.

   ![Código manual da forma de recebimento](screenshots/44.png)

4. Clique em **Selecionar** ou em **salvar** para gravar o relacionamento.

## Resultado
Uma integração já conectada abre em **gerenciar** com o status **conectada** na aba **Conexão**. Na lista de **Integrações**, cards **Nuvemshop** ainda não conectados exibem **NÃO CONECTADA**.

## Informações adicionais
- As abas do gerenciar são **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**. Em **Produtos**: **Regras de Estoque**, **Preços** e **Fluxo de Produtos**. Em **Pedidos**: **Fluxo de Pedidos**, **Dados Fiscais**, **Custos** e **Logística do canal**.
- Situações do ecommerce já listadas no mapeamento: pending, authorized, voided, refunded, abandoned, cancelled, unpacked e shipped, além da situação de pronto para envio.
- Situações do ERP na lista: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** e **Em devolução**. Em **Situação no ERP**, use uma situação já existente no ERP para o código do ecommerce.
