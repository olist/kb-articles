# Como integrar e usar Riachuelo

A integração com a Riachuelo, no ERP da Olist, instala o canal e define como estoque, preços, produtos e pedidos circulam entre a Riachuelo e o ERP. Você instala o canal em **Adicionar integração** e, depois, ajusta o uso no card, em **gerenciar**, nas abas que o conector exibir.

## Pré-requisitos
- Se a tela **Conectar Integração** pedir credenciais, tenha o **Seller Id**, o CNPJ e o email da loja na Riachuelo.
- Naturezas de operação, formas de recebimento e categorias financeiras que você for usar na configuração precisam já existir no ERP. Os campos só listam o que está cadastrado.

## Importante
- Em **Lançamento de estoque para saídas**, a reserva fica habilitada. O lançamento automático ao salvar não é recomendado.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração** e localize **Riachuelo**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira **Nome da integração no ERP**. O **Integrator Id** é exibido e não é editável.
5. Preencha **Seller Id**, **CNPJ** e **E-mail**. Informe o CNPJ no formato 00.000.000/0001-91. Se precisar, acesse o link **Acesse a ajuda sobre a integração**.
6. Clique em conectar para confirmar a conexão. A Riachuelo passa a aparecer em **Minhas Integrações**, com o link **gerenciar**.
7. Em **Minhas Integrações**, busque a Riachuelo em **Pesquise pelo nome da integração** e clique em **gerenciar**.
8. Na aba **Produtos**, em **Regras de Estoque**, escolha em **Atualizar estoque**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. Quando houver tabela de depósitos, defina a regra em cada linha.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, ao salvar NF, ao salvar pedido ou ao marcar enviado.
10. Marque ou deixe desmarcado **Utilizar estoque de segurança**.
11. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. Informe **Percentual** com vírgula decimal e **Adicional de frete** em reais. Escolha **Base simples** ou **Base por dentro**.
12. Se for usar regras, clique em **adicionar regra de preço e pesos**. Informe valor fixo (limite, adicional e valor máximo) ou faixa de peso (de, até e frete).
13. Em **Fluxo de Produtos**, marque ou deixe desmarcado **Enviar dias para preparação ao sincronizar**.
14. Na aba **Pedidos**, em **Fluxo de Pedidos**, defina o **Intermediador**.
15. Escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**. Na opção recomendada, divergência fica como pagamento não integrado.
16. Se o conector exibir **Dados Fiscais**, escolha **Natureza de operação para venda**. Para outra regra de contribuinte, marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** e escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza selecionada.
17. Se o conector exibir a aba **Mapeamentos**, em **Situações de Pedidos** clique em **adicionar situações padrão** ou em **adicionar mapeamento de situação**. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**. Use **Permite retroceder situação dos pedidos na sincronização de situações** para definir se a situação pode voltar na sincronização.
18. Em **Formas de Recebimento**, clique em **habilitar importação** se a importação ainda não estiver ativa. Com **Importar forma de recebimento nos pedidos** ligado, escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**.
19. Se o conector exibir a aba **Notificações**, em **Urls de notificações** preencha só as URLs que o canal deve receber: **URL para envio de produtos**, **URL de notificações do estoque**, **URL para envio dos preços**, **URL para envio de alteração na situação de pedidos**, **URL para envio do rastreio** e **URL para envio da nota fiscal**.
20. Em **Notificações de Email**, marque ou deixe desmarcados **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**.
21. Clique em **salvar**.

## Resultado
A Riachuelo instalada fica em **Minhas Integrações**, com o link **gerenciar**. Em **gerenciar**, as abas do conector ficam disponíveis quando a integração já está em uso.
