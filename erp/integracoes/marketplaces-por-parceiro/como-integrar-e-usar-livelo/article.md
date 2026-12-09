# Como integrar e usar Livelo

Em **Integrações**, você instala a Livelo e define como estoque, preços, produtos e pedidos circulam entre o canal e o ERP da Olist. Depois da instalação, o uso fica no card da Livelo, em **gerenciar**, nas abas que o conector oferecer.

## Pré-requisitos
- Naturezas de operação, formas de recebimento e categorias financeiras usadas na configuração precisam já existir no ERP. Os campos apenas listam o que está cadastrado.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração** e localize **Livelo**.
3. Clique em **instalar**.
4. Na tela **Conectar Integração**, confira **Nome da integração no ERP** e preencha os dados que a tela pedir para conectar a Livelo.
5. Clique no botão de conectar da tela para confirmar a conexão. A Livelo passa a aparecer em **Minhas Integrações**.
6. Em **Minhas Integrações**, localize o card da Livelo. Se precisar, use **Pesquise pelo nome da integração**. Clique em **gerenciar**.
7. Abra só as abas que a Livelo mostrar e ajuste o que for usar.

#### Estoque, preços e produtos

8. Se houver a aba **Produtos**, abra **Regras de Estoque**.
9. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. Se houver tabela de depósitos, defina a regra em cada linha.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, ao salvar NF, ao salvar pedido ou ao marcar enviado. O texto de ajuda informa que a reserva está habilitada e que o lançamento automático ao salvar não é recomendado.
11. Marque ou deixe desmarcado **Utilizar estoque de segurança**.
12. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. Informe **Percentual** com vírgula decimal e **Adicional de frete** em reais. Escolha **Base simples** ou **Base por dentro**.
13. Se for usar regras, clique em **adicionar regra de preço e pesos**. Informe valor fixo (limite, adicional e valor máximo) ou faixa de peso (de, até e frete).
14. Em **Fluxo de Produtos**, marque ou deixe desmarcado **Enviar dias para preparação ao sincronizar**.

#### Pedidos

15. Se houver a aba **Pedidos**, abra **Fluxo de Pedidos**.
16. Defina o **Intermediador**.
17. Escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**. Na opção recomendada, divergência fica como pagamento não integrado.
18. Se houver **Dados Fiscais**, escolha **Natureza de operação para venda**.
19. Para usar outra natureza em contribuinte, marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** e escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza selecionada.

#### Mapeamentos

20. Se houver a aba **Mapeamentos**, em **Situações de Pedidos** use **adicionar situações padrão** ou **adicionar mapeamento de situação**.
21. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**.
22. Use **Permite retroceder situação dos pedidos na sincronização de situações** se a situação puder voltar na sincronização.
23. Em **Formas de Recebimento**, clique em **habilitar importação** se a importação ainda não estiver ativa.
24. Com **Importar forma de recebimento nos pedidos** ligado, escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**.

#### Notificações

25. Se houver a aba **Notificações**, em **Urls de notificações** preencha só as URLs completas que o canal deve receber: **URL para envio de produtos**, **URL de notificações do estoque**, **URL para envio dos preços**, **URL para envio de alteração na situação de pedidos**, **URL para envio do rastreio** e **URL para envio da nota fiscal**.
26. Em **Notificações de Email**, marque ou deixe desmarcado **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**.
27. Clique em **salvar** para gravar a configuração.

## Resultado
A Livelo instalada fica em **Minhas Integrações**, com o link **gerenciar**. Com a integração em uso, **gerenciar** abre as abas do conector.

## Informações adicionais
- No botão de ações do card, você inicia **Inativar integração**, **Excluir todos os anúncios no ERP** ou **Excluir integração**.
- **Excluir todos os anúncios no ERP** só aparece quando essa função foi liberada para a empresa. Se a opção não aparecer para você, peça acesso ao administrador da conta.
