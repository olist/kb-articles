# Como integrar e usar Wish

A integração do Wish no ERP da Olist liga o canal ao ERP para estoque, preços, produtos e pedidos circularem entre os dois. Você instala o Wish em **Adicionar integração** e, no card, usa **gerenciar** para definir esse fluxo nas abas que o conector oferecer.

## Pré-requisitos
- Tenha o **Seller Id**, o **CNPJ** e o email da conta no Wish.
- Naturezas de operação, formas de recebimento e categorias financeiras que você for usar na configuração precisam já existir no ERP. Os campos só listam o que está cadastrado.

## Importante
- O **Integrator Id** aparece na instalação e não é editável.
- Em **gerenciar**, configure só as abas que o conector exibir.
- O aviso no card e a exclusão de anúncios só aparecem para empresas em que essa função foi liberada. Se a opção não aparecer, peça acesso ao administrador da conta.

## Instruções
1. Acesse **Início > Integrações**.

   ![Lista Minhas Integrações com Adicionar integração e cards](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **Wish**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira **Nome da integração no ERP** e o **Integrator Id**.
5. Preencha **Seller Id**, **CNPJ** no formato 00.000.000/0001-91 e **E-mail**. Se precisar, acesse o link **Acesse a ajuda sobre a integração**.
6. Clique em **conectar**. A integração do Wish fica confirmada e o card passa a aparecer em **Minhas Integrações**.
7. Em **Minhas Integrações**, use **Pesquise pelo nome da integração** para achar o Wish, se precisar, e clique em **gerenciar**.
8. Nas abas exibidas, defina como estoque, preços, produtos e pedidos circulam entre o Wish e o ERP. Clique em **salvar**.

## Resultado
O Wish instalado fica em **Minhas Integrações**, com o link **gerenciar**. O card indica a situação da conexão. Com a integração em uso, **gerenciar** abre as abas do conector.

## Informações adicionais
- No **gerenciar**, dá para definir se e como o estoque vai ao canal, inclusive por depósito e com estoque de segurança, o preço (fixo, por lista ou por regras) e o adicional de frete por valor ou por faixa de peso.
- Também dá para escolher se os dias de preparação entram na sincronização de produtos, definir o intermediador e se o pagamento do pedido usa o valor integrado enviado pelo canal.
- Quando a opção existir, escolha a natureza de operação da venda e, se marcar, uma natureza diferente para contribuinte de ICMS.
- Se o conector tiver a aba **Mapeamentos**, mapeie situações de pedido e formas de recebimento. Se tiver a aba **Notificações**, informe as URLs de notificação e escolha os emails de rastreamento e de entrega.
- No botão de ações do card há **Inativar integração**, **Excluir todos os anúncios no ERP** e **Excluir integração**.
- Nesta tela não há importação por planilha.
