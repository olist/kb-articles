# Como integrar e usar iFood Mercado

A integração do iFood Mercado no ERP da Olist conecta o canal para você definir como estoque, preços, produtos e pedidos circulam entre o iFood Mercado e o ERP. A instalação começa em **Adicionar integração**. Com o canal em uso, o trabalho fica em **gerenciar**, nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O iFood Mercado precisa aparecer em **Adicionar integração** ou já estar em **Minhas Integrações**.
- Formas de recebimento e categorias financeiras usadas no mapeamento precisam já existir no ERP. Os campos só listam o que está cadastrado.

## Instruções
1. No menu lateral, clique em **Início > Integrações**.

   ![Lista Minhas Integrações, com Adicionar integração e gerenciar](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **iFood Mercado**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira **Nome da integração no ERP** e preencha os dados de conexão pedidos na tela.
5. Clique em **conectar**. O canal passa a aparecer em **Minhas Integrações**, com o link **gerenciar**.
6. Em **Minhas Integrações**, use **Pesquise pelo nome da integração** se precisar localizar o card e clique em **gerenciar**.
7. Abra a aba **Conexão** e confira o nome da integração no ERP e a indicação de conectada.

   ![Aba Conexão do iFood Mercado indicada como conectada](screenshots/13.png)

8. Abra a aba **Mapeamentos**.
9. Em **Situações de Pedidos**, clique em **adicionar situações padrão** ou em **adicionar mapeamento de situação**.
10. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**. O campo não é obrigatório. As situações são: Em aberto, Faturado, Cancelado, Aprovado, Preparando envio, Enviado, Entregue, Pronto para envio, Dados incompletos, Não entregue ou Em devolução.

   ![Mapeamento de situações de pedidos](screenshots/14.png)

11. Marque ou não **Permite retroceder situação dos pedidos na sincronização de situações**. Marcado, a situação pode voltar na sincronização.
12. Em **Formas de Recebimento**, clique em **habilitar importação** se a importação ainda não estiver ativa.
13. Com **Importar forma de recebimento nos pedidos** ligado, escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**. Os dois campos não são obrigatórios. A forma pode ficar como **Não definida** ou ser uma já cadastrada, como Dinheiro, Cartão de crédito, Cartão de débito, Boleto, Depósito, Crediário, Vale-troca ou Pix. A categoria sai da lista de categorias financeiras da conta.

   ![Formas de recebimento depois de habilitar a importação](screenshots/15.png)

14. Clique em **salvar**.

## Resultado
O iFood Mercado fica em **Minhas Integrações**, com o link **gerenciar**. Na aba **Conexão**, a integração aparece como conectada. As abas **Produtos**, **Pedidos** e **Mapeamentos** ficam disponíveis para o uso do canal.

## Informações adicionais
### Ações no card da integração

No botão de ações do card, você inicia **Inativar integração**, **Excluir todos os anúncios no ERP** ou **Excluir integração**.

O aviso no card e a exclusão de anúncios do Hub da Olist só aparecem quando a função está liberada na conta e para quem administra a conta. Se a opção não aparecer, peça acesso a quem administra a conta.
