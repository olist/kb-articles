# Rotina com integrações: pedidos e fila de processamento

Em **Vendas > Pedidos no e-commerce**, você acompanha os pedidos que chegam dos canais. Dá para trocar a integração, ver o período pesquisado, incluir o recebimento na lista de tarefas e abrir o processamento da fila de pedidos e da fila de situação.

## Importante
- Use o menu **Vendas**. Não use a trilha do topo da página como caminho.
- **Iniciar recebimento de pedidos** inclui a sincronização na lista de tarefas. Esse clique não processa os pedidos.
- **Processar fila de pedidos** pede a confirmação **Confirma o processamento da fila de pedidos?**. **Cancelar** fecha o diálogo e não processa a fila.
- **Processar fila de situação** não tem campos para preencher. O aviso informa que a situação dos pedidos existentes no ERP da Olist será sincronizada com base na fila de situações da plataforma. Fechar o aviso dispensa o processamento.
- No filtro de pedidos, **cancelar** fecha sem aplicar.

## Instruções
### Consultar os pedidos

1. Acesse **Vendas > Pedidos no e-commerce**.
2. Veja os pedidos da integração ativa e o período da pesquisa. Se não houver pedidos, a tela mostra **Sua pesquisa não retornou resultados**.
3. Troque o canal pelas abas de integração. Em **mais**, há outros canais, entre eles Mercado Livre, Shopee, Wix, TikTok Shop, Bagy, Shopify, Ecommerce da Olist e Temu.

### Filtrar por situação e período

1. Acesse **Vendas > Pedidos no e-commerce**.
2. Abra o filtro de **Situação**. O campo não é obrigatório. As opções são:
 - **todos**
 - **enviado**
 - **cancelada**
 - **entregue**
 - **pago**
 - **pronto para envio**
 - **pendente**
 - **faturada**
 - **devolvida**
 - **não entregue**
3. Abra **Período**. O campo não é obrigatório. As opções são **Do dia**, **Da semana**, **Últimos 10 dias**, **Do mês** e **Intervalo**.
4. Em **Intervalo**, informe **De** e **Até**. Os dois não são obrigatórios.
5. Para fechar sem aplicar, clique em **cancelar**.

### Iniciar o recebimento de pedidos

1. Acesse **Vendas > Pedidos no e-commerce**.
2. Clique em **Ações**.
3. Clique em **Iniciar recebimento de pedidos**.
4. Feche o aviso. A sincronização entra na lista de tarefas e nenhum pedido é processado nesse clique.

### Processar a fila de pedidos

1. Acesse **Vendas > Pedidos no e-commerce**.
2. Clique em **Ações**.
3. Clique em **Processar fila de pedidos**.
4. Leia a confirmação **Confirma o processamento da fila de pedidos?**. Para não processar, clique em **Cancelar**. O diálogo fecha e a fila não é processada.

   ![Confirmação do processamento da fila de pedidos](screenshots/10.png)

### Processar a fila de situação

1. Acesse **Vendas > Pedidos no e-commerce**.
2. Clique em **Ações**.
3. Clique em **Processar fila de situação**.
4. Leia o aviso: a situação dos pedidos existentes no ERP da Olist será sincronizada com base na fila de situações da plataforma. Feche o aviso sem processar.

   ![Aviso da fila de situação, sem campos](screenshots/9.png)

## Resultado
Na consulta, você vê os pedidos do canal no período pesquisado ou a mensagem **Sua pesquisa não retornou resultados**. No recebimento, a sincronização fica na lista de tarefas. Nas filas, a tela mostra a confirmação dos pedidos ou o aviso de sincronização da situação.

## Informações adicionais
### O recebimento e as filas ficam em Ações

Para receber ou processar pedidos, use **Ações** em **Pedidos no e-commerce**.
