# Como integrar e usar Grupo Pão de Açúcar

No ERP da Olist, a integração com o **GPA** conecta o canal ao ERP para estoque, preços, produtos e pedidos circularem entre o marketplace e o ERP.

A instalação começa em **Adicionar integração**. Depois, o uso fica no card do canal, em **gerenciar**, nas abas que o conector oferecer.

## Pré-requisitos
- Se a tela de conexão pedir credenciais, tenha o Seller Id, o CNPJ e o email da loja no canal. Se a tela encaminhar para a autenticação do marketplace, tenha acesso para autorizar no **GPA**.
- Naturezas de operação, formas de recebimento e categorias financeiras que você for usar na configuração precisam já existir no ERP.

## Importante
- Os campos de natureza de operação, forma de recebimento e categoria financeira só listam o que já está cadastrado na conta.
- As abas de **gerenciar** variam conforme o conector. **Mapeamentos**, **Notificações** e **Dados Fiscais** podem não aparecer.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração** e localize **GPA**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira **Nome da integração no ERP**. Se **Integrator Id** aparecer, ele é exibido e não é editável.
5. Preencha o que a tela pedir. Se os campos estiverem na tela, informe **Seller Id**, **CNPJ** no formato 00.000.000/0001-91 e **E-mail**. Se o texto indicar redirecionamento para a autenticação do marketplace, use o botão de conectar exibido para autorizar no canal. Esses campos não são obrigatórios. O canal passa a aparecer em **Minhas Integrações** com o link **gerenciar**.
6. Em **Minhas Integrações**, localize o card em **Pesquise pelo nome da integração** e clique em **gerenciar**.
7. Abra a aba **Conexão** para revisar os dados da conexão. **Identificador do integrador** e **Token**, quando aparecerem, servem só para consulta e cópia.
8. Abra a aba **Produtos** e entre em **Regras de Estoque**.
9. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. Se houver tabela de depósitos, defina a regra em cada linha.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, **ao salvar NF**, **ao salvar pedido** ou **ao marcar enviado**. A reserva de estoque está habilitada. O lançamento automático ao salvar não é recomendado.
11. Marque ou desmarque **Utilizar estoque de segurança**.
12. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. Informe **Percentual** com vírgula decimal e **Adicional de frete** em reais. Escolha **Base simples** ou **Base por dentro**. Nenhum desses campos é obrigatório.
13. Se for usar regras, clique em **adicionar regra de preço e pesos**. Informe valor fixo, com limite, adicional e valor máximo, ou faixa de peso, com de, até e frete.
14. Em **Fluxo de Produtos**, marque ou desmarque **Enviar dias para preparação ao sincronizar**.
15. Abra a aba **Pedidos** e entre em **Fluxo de Pedidos**.
16. Defina o **Intermediador**.
17. Escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**. Na opção recomendada, a divergência fica como pagamento não integrado.
18. Se houver **Dados Fiscais**, escolha **Natureza de operação para venda**. Para usar outra natureza em contribuinte, marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** e escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza selecionada.
19. Se a aba **Mapeamentos** existir, abra **Situações de Pedidos**. Clique em **adicionar situações padrão** ou em **adicionar mapeamento de situação**. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
20. Defina **Permite retroceder situação dos pedidos na sincronização de situações** se a situação pode voltar na sincronização.
21. Em **Formas de Recebimento**, clique em **habilitar importação** se a importação ainda não estiver ativa. Com **Importar forma de recebimento nos pedidos** ligado, escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**. A forma pode ficar **Não definida** ou ser uma já cadastrada, como **Dinheiro**, **Cartão de crédito**, **Cartão de débito**, **Boleto**, **Depósito**, **Crediário**, **Vale-troca** ou **Pix**.
22. Se a aba **Notificações** existir, em **Urls de notificações** preencha só as URLs completas que o canal deve receber. Os campos não são obrigatórios: **URL para envio de produtos**, **URL de notificações do estoque**, **URL para envio dos preços**, **URL para envio de alteração na situação de pedidos**, **URL para envio do rastreio** e **URL para envio da nota fiscal**.
23. Em **Notificações de Email**, marque ou desmarque **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**.
24. Clique em **salvar**. Estoque, preços, pedidos e os demais dados preenchidos nas abas ficam gravados na integração.

## Resultado
O **GPA** fica em **Minhas Integrações**, com o link **gerenciar**. O card pode indicar a integração conectada ou **NÃO CONECTADA**. Em **gerenciar**, ficam as abas do conector quando a integração já está em uso.

## Informações adicionais
- A instalação e a conexão não têm importação por planilha.
- No botão de ações do card há **Inativar integração**, **Excluir todos os anúncios no ERP** e **Excluir integração**.
- O aviso no card e a exclusão de anúncios só aparecem quando essa função está liberada na conta e para quem administra a conta. Se a opção não aparecer para você, peça acesso ao administrador da conta.
