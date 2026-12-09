# Como integrar e usar Pit Stop

No ERP da Olist, a integração com o Pit Stop instala o canal e define como estoque, preços, produtos e pedidos circulam entre o Pit Stop e o ERP. Você instala o canal em **Adicionar integração** e, depois de conectado, ajusta o uso no card, em **gerenciar**, nas abas que o conector oferecer.

## Pré-requisitos
- O Pit Stop precisa aparecer em **Adicionar integração** ou já estar em **Minhas Integrações**.
- Se a tela de conexão pedir credenciais, tenha **Seller Id**, **CNPJ** e o email do cadastro no canal. Se ela encaminhar para a autenticação do marketplace, tenha acesso para autorizar no Pit Stop.
- Naturezas de operação, formas de recebimento e categorias financeiras que você for usar precisam já existir no ERP.

## Importante
- Os campos de natureza de operação, forma de recebimento e categoria financeira apenas listam o que já está cadastrado.
- Em **gerenciar**, configure só as abas que o Pit Stop exibir.
- Se aparecer **Lançamento de estoque para saídas**, a reserva de estoque está habilitada. O lançamento automático ao salvar não é recomendado.
- Em **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)**, divergência fica como pagamento não integrado.

## Instruções
1. Acesse **Início > Integrações**.

   ![Lista Minhas Integrações, com Adicionar integração, busca e cards com gerenciar](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **Pit Stop**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira o que já vier preenchido e complete o que a tela pedir.
 - Se aparecer **Nome da integração no ERP**, confira o nome.
 - Se aparecer **Integrator Id**, o valor é exibido e não é editável.
 - Se a tela pedir credenciais, preencha **Seller Id**, **CNPJ** no formato 00.000.000/0001-91 e **E-mail**.
 - Se aparecer o link **Acesse a ajuda sobre a integração**, acesse-o para consultar a ajuda da integração.
 - Se o texto indicar redirecionamento para a autenticação do marketplace, use o botão de conectar exibido para autorizar.
5. Clique no botão de conectar da tela **Conectar Integração**.
6. Em **Minhas Integrações**, busque o Pit Stop em **Pesquise pelo nome da integração**.
7. Clique em **gerenciar**.
8. Se a aba **Conexão** aparecer, revise os dados. Identificador do integrador e token, quando exibidos, servem para consulta e cópia.
9. Se a aba **Produtos** aparecer, abra **Regras de Estoque** e defina **Atualizar estoque**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. Se houver tabela de depósitos, defina a regra em cada linha.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, ao salvar NF, ao salvar pedido ou ao marcar enviado.
11. Marque ou desmarque **Utilizar estoque de segurança**.
12. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. Informe **Percentual** com vírgula decimal e **Adicional de frete** em reais. Em **Base de cálculo do adicional**, escolha **Base simples** ou **Base por dentro**.
13. Para usar regras, clique em **adicionar regra de preço e pesos**. Informe valor fixo (limite, adicional e valor máximo) ou faixa de peso (de, até e frete).
14. Em **Fluxo de Produtos**, marque ou desmarque **Enviar dias para preparação ao sincronizar**.
15. Se a aba **Pedidos** aparecer, abra **Fluxo de Pedidos**, defina o **Intermediador** e escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**.
16. Se existir **Dados Fiscais**, escolha **Natureza de operação para venda**. Para outra regra de contribuinte, marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** e selecione **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza selecionada.
17. Se a aba **Mapeamentos** aparecer, em **Situações de Pedidos** clique em **adicionar situações padrão** ou em **adicionar mapeamento de situação**. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
18. No interruptor **Permite retroceder situação dos pedidos na sincronização de situações**, defina se a situação pode voltar na sincronização.
19. Em **Formas de Recebimento**, clique em **habilitar importação** se a importação ainda não estiver ativa. Com **Importar forma de recebimento nos pedidos** ligado, escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**.
20. Se a aba **Notificações** aparecer, em **Urls de notificações** preencha só as URLs completas que o canal deve receber: **URL para envio de produtos**, **URL de notificações do estoque**, **URL para envio dos preços**, **URL para envio de alteração na situação de pedidos**, **URL para envio do rastreio** e **URL para envio da nota fiscal**.
21. Em **Notificações de Email**, marque ou desmarque **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**.
22. Clique em **salvar** para gravar a configuração.

## Resultado
O Pit Stop instalado aparece em **Minhas Integrações**, com o link **gerenciar**. Com a integração em uso, **gerenciar** abre as abas do conector.

## Informações adicionais
- A instalação e a configuração são feitas pela tela de **Integrações**. Não há importação por planilha na lista, no menu de ações do card nem nas telas de instalar e conexão.
- No card, o botão de ações pode abrir **Inativar integração**, **Excluir todos os anúncios no ERP** e **Excluir integração**. O aviso no card e a exclusão de anúncios só aparecem quando a função foi liberada para a empresa e para quem administra a conta. Se a opção não aparecer para você, peça acesso ao administrador da conta.
