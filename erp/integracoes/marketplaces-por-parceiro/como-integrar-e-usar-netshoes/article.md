# Como integrar e usar Netshoes

No ERP da Olist, a integração com a Netshoes liga o canal ao ERP para você definir como estoque, preços, produtos e pedidos circulam entre os dois.

A instalação começa em **Adicionar integração**. O uso fica no card da Netshoes, em **gerenciar**, nas abas que o conector oferecer.

## Pré-requisitos
- A Netshoes precisa aparecer em **Adicionar integração** ou já estar em **Minhas Integrações**.
- Se a tela pedir credenciais, tenha **Seller Id**, **CNPJ** e email da loja na Netshoes. Se a conexão for pela autenticação da Netshoes, tenha acesso para autorizar no canal.
- Naturezas de operação, formas de recebimento e categorias financeiras usadas na configuração precisam já existir no ERP. Os campos apenas listam o que está cadastrado.

## Importante
- Configure só as abas que a Netshoes exibir em **gerenciar**. Cada conector pode trazer abas diferentes.

## Instruções
1. Acesse **Início > Integrações**.

   ![Lista Minhas Integrações com Adicionar integração e cards](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **Netshoes**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira **Nome da integração no ERP** e os demais dados já exibidos. O **Integrator Id**, quando aparecer, não é editável.
5. Preencha o que a tela pedir. Na conexão por credenciais, informe **Seller Id**, **CNPJ** no formato 00.000.000/0001-91 e **E-mail**.
6. Clique em **conectar**.
7. Em **Minhas Integrações**, busque o card em **Pesquise pelo nome da integração**, se precisar, e clique em **gerenciar**.
8. Nas abas exibidas, defina o que o conector permitir:
 - se e como o estoque é enviado ao canal, inclusive por depósito e com estoque de segurança
 - preço fixo, por lista de preços ou por regras de preço, e o adicional de frete por valor ou por faixa de peso
 - se os dias de preparação são enviados na sincronização de produtos
 - o intermediador e se o pagamento do pedido usa o valor integrado enviado pelo canal
 - a natureza de operação da venda e, se a opção existir, uma natureza diferente para contribuinte de ICMS
 - situações de pedido e formas de recebimento, se houver a aba **Mapeamentos**
 - URLs de notificação e os emails de rastreamento e de entrega, se houver a aba **Notificações**
9. Clique em **salvar** para gravar a configuração.

## Resultado
A Netshoes instalada aparece em **Minhas Integrações** com o link **gerenciar**. O card pode indicar a integração como conectada ou como **NÃO CONECTADA**. Com a integração em uso, **gerenciar** abre as abas do conector.

## Informações adicionais
- No botão de ações do card há **Inativar integração**, **Excluir todos os anúncios no ERP** e **Excluir integração**.
- **Excluir todos os anúncios no ERP** só aparece quando essa função está liberada para a empresa e para o administrador da conta.
