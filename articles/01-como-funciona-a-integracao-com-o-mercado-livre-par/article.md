# Como funciona a integração com o Mercado Livre para CNPJs diferentes, titularidades e venda de serviços

A integração com o Mercado Livre, em **Início > Integrações**, liga uma conta do marketplace ao ERP da Olist para sincronizar anúncios, pedidos e notas de mercadorias. Na conexão e nas abas da integração não há campo para o CNPJ do lojista, para a titularidade da conta nem para venda de serviços.

Cada conexão aparece como um card separado em **Minhas Integrações**. Uma nova conexão pede só o nome no ERP e a autenticação padrão do marketplace. O único CNPJ orientado no guia é o da plataforma, no intermediador (Mercado Livre e Mercado Pago), e não o CNPJ do lojista.

## Pré-requisitos
- Ter uma conta no Mercado Livre. A autenticação segue o padrão do marketplace.
- Para a NF-e da integração, ter Naturezas de Operação de Saída já cadastradas no ERP.

## Instruções
### Conectar pela tela

1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração**.
3. No card **Mercado Livre**, identificado como Marketplace e via HUB, clique em **instalar**.

   ![Catálogo Adicionar integração com o card Mercado Livre, tipo Marketplace, via HUB, e o botão instalar](screenshots/8.png)

4. Na tela **Conectar Integração**, preencha **Nome da integração no ERP**. Esse é o único campo da tela.
5. Clique em **conectar com Mercado Livre**. A autenticação é a padrão do marketplace, sem pedido de CNPJ do lojista, titularidade ou tipo de venda.

### Gerenciar uma integração já conectada

1. Acesse **Início > Integrações**.
2. Em **Minhas Integrações**, clique em **gerenciar** no card da integração Mercado Livre.
3. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação conectada. A aba não traz CNPJ, titularidade nem venda de serviços.

   ![Aba Conexão com o campo Nome da integração no ERP, situação conectada e gerenciar](screenshots/9.png)

4. Em **Canais de Venda**, adicione o canal **Mercado Shops** se quiser distinguir esses pedidos. O código do canal no formulário é mshops. Não há campo de CNPJ ou titularidade.
5. Em **Produtos > Enviar Produtos**, ajuste a sincronização de imagens, o **Identificador da loja oficial**, **Garantia fornecida por** e o envio de dias de preparação. O **Identificador da loja oficial** é texto livre e não é CNPJ nem titularidade. Em **Garantia fornecida por**, as opções são **Garantia do vendedor** e **Garantia de fábrica**.
6. Em **Pedidos**, defina frete, sincronização, Mercado Envios, etiqueta e intermediador. Em **Dados Fiscais**, escolha o envio da NF-e e as naturezas de mercadorias dos pedidos importados.
7. Em **Mapeamentos > Situações de Pedidos**, relacione o **Código da situação no E-commerce** à **Situação no Sistema ERP**. A configuração revisa anúncios, pedidos, NF-e de mercadorias e situações, sem definir CNPJ do lojista, titularidade ou venda de serviços.

### Consultar o guia de configuração

1. Na tela **Conectar Integração**, clique em **Acesse o guia de configuração**. O link abre o artigo Mercado Livre - Como integrar via Hub da Olist.
2. Na seção Intermediador, preencha **Nome** com Mercado Livre, **CNPJ do intermediador da transação** com 03.361.252/0001-34 e **CNPJ da Instituição de Pagamento** com 10.573.521/0001-91. O preenchimento do intermediador é obrigatório. Esses CNPJs são da plataforma e do Mercado Pago, não do lojista.
3. Em Dados Fiscais, use uma Natureza de Operação de Saída já cadastrada e uma natureza padrão de venda. O guia orienta a NF-e de mercadorias e não documenta CNPJs diferentes, titularidades nem venda de serviços.

## Resultado
Com a integração conectada, a aba **Conexão** mostra o nome no ERP e **gerenciar**. **Minhas Integrações** lista cada card **Mercado Livre** como Marketplace, também com **gerenciar**.

## Informações adicionais
- As naturezas em **Dados Fiscais** são de mercadorias ou transferência. Não há natureza de venda de serviços.
- A opção **Definir natureza de operação diferente para destinatários contribuintes do ICMS** não é regra de CNPJ do lojista nem de titularidade.
- Se **Categoria financeira padrão dos pedidos** mostrar Serviços gerais, isso é uma categoria financeira já cadastrada, não venda de serviço no Mercado Livre.
- Não há importação por planilha nas abas da integração nem no guia.
