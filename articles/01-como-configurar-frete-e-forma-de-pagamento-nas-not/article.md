# Como configurar frete e forma de pagamento nas notas fiscais do Mercado Livre

Na integração do Mercado Livre conectada, você define como o ERP da Olist trata o frete e a forma de recebimento dos pedidos importados. Você importa e destaca o valor do frete no pedido de venda, associa a forma de frete e a forma de recebimento e escolhe como processar a diferença entre o valor da nota fiscal e o pagamento integrado.

As opções ficam na própria integração, nas abas **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- A integração com o Mercado Livre precisa estar conectada.
- A forma de envio, a forma de frete e a forma de recebimento que você vai escolher nos seletores já precisam existir no ERP.
- A categoria financeira padrão é escolhida entre as categorias já cadastradas no ERP.
- Para obter o código a partir de um pedido, tenha o **Order ID** e o **Shipment ID**.

## Importante
- **Pedidos** e **Mapeamentos** desta integração não importam o mapeamento por planilha.
- Não há campo de desconto de frete na nota em **Fluxo de Pedidos**, **Dados Fiscais**, **Formas de Frete** ou **Formas de Recebimento**.

## Instruções
### Destacar o valor do frete no pedido

1. Acesse **Início > Integrações**.
2. Na integração Mercado Livre conectada, clique em **gerenciar**.

   ![Lista de integrações para gerenciar a integração Mercado Livre conectada](screenshots/1.png)

3. Abra **Pedidos > Fluxo de Pedidos**.
4. Marque **Importar valor do frete nos pedidos**. Com essa opção, o ERP identifica e destaca no pedido de venda o valor correspondente ao frete.

   ![Importar valor do frete nos pedidos em Fluxo de Pedidos](screenshots/17.png)

5. Clique em **Salvar**. A opção fica marcada para o ERP identificar e destacar no pedido de venda o valor do frete.

### Mapear a forma de frete

1. Na integração Mercado Livre conectada, abra **Mapeamentos > Formas de Frete**. O mapeamento faz o ERP identificar e preencher automaticamente a forma de frete dos pedidos de venda importados.

   ![Submenu de Mapeamentos com Formas de Frete e Formas de Recebimento](screenshots/4.png)

2. Clique em **Adicionar**.

   ![Formas de Frete antes de adicionar uma linha](screenshots/5.png)

   ![Nova linha de frete com Forma de envio, Forma de frete e Código na integração](screenshots/6.png)

3. Em **Forma de envio**, abra a busca, selecione a forma de envio e confirme.

   ![Busca de Forma de envio](screenshots/7.png)

4. Em **Forma de frete**, selecione a forma de frete do ERP.
5. Abra o relacionamento de **Código na integração**. Escolha **Informar código manualmente**, digite o código e clique em **Selecionar**. No mesmo modal, você também pode obter o código a partir de um pedido.

   ![Modal Relacionar forma de frete](screenshots/8.png)

   ![Código informado manualmente antes de Selecionar](screenshots/9.png)

   ![Linha de frete com forma de envio, forma de frete e código na integração](screenshots/20.png)

6. Clique em **Salvar**. A linha mostra a forma de envio, a forma de frete e o código na integração.

### Mapear a forma de recebimento

1. Na integração Mercado Livre conectada, abra **Mapeamentos > Formas de Recebimento**.
2. Se a importação estiver desligada, clique em **habilitar importação** para marcar **Importar forma de recebimento nos pedidos**.

   ![Formas de Recebimento com a importação desligada](screenshots/11.png)

   ![Importação habilitada, com os padrões ainda sem escolha](screenshots/12.png)

3. Selecione **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**. A forma padrão vale para esta integração quando nenhuma outra forma já mapeada for identificada.

   ![Forma de recebimento padrão e categoria financeira padrão selecionadas](screenshots/13.png)

   ![Ajuda da forma de recebimento padrão](screenshots/19.png)

4. Clique em **Adicionar forma de recebimento** e selecione a forma de recebimento e o meio de recebimento.
5. Abra **Relacionar forma de recebimento**. Informe o código em **Informar código manualmente**, ou preencha **Order ID** e **Shipment ID**, e clique em **Selecionar**.

   ![Modal Relacionar forma de recebimento](screenshots/14.png)

   ![Linha com forma de recebimento, meio e código na integração](screenshots/15.png)

6. Clique em **Salvar**. A importação fica habilitada, os padrões ficam selecionados e a linha exibe a forma de recebimento, o meio e o código na integração.

### Definir a divergência entre nota fiscal e pagamento integrado

1. Na integração Mercado Livre conectada, abra **Pedidos > Fluxo de Pedidos**.
2. Localize **Defina como processar valores diferentes entre nota fiscal e pagamento integrado**.

   ![Regra de valores diferentes entre nota fiscal e pagamento integrado](screenshots/16.png)

3. Escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**. Na opção recomendada, se o ERP identificar divergência nos valores, o pagamento será considerado como não integrado.
4. Em **Intermediador**, mantenha **Sem intermediador** ou selecione um intermediador adicionado. Se couber ao caso, marque também **Importar parcelas dos pedidos**.

   ![Lista do Intermediador](screenshots/18.png)

5. Clique em **Salvar**. A regra escolhida permanece selecionada na tela, ao lado do intermediador.

## Resultado
Em **Fluxo de Pedidos**, **Importar valor do frete nos pedidos** permanece marcado e a regra de divergência entre nota fiscal e pagamento integrado permanece selecionada. Em **Formas de Frete** e **Formas de Recebimento**, as linhas exibem os dados mapeados.

## Informações adicionais
- A **Forma de recebimento padrão** é usada nesta integração quando não for identificada outra forma já mapeada.
- Ao habilitar a importação em **Formas de Recebimento**, a tela mostra **Forma de recebimento padrão**, **Categoria financeira padrão dos pedidos** e **Adicionar forma de recebimento**.
