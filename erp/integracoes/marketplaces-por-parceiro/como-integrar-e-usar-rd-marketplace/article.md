# Como integrar e usar RD Marketplace

Em **Integrações**, você instala o RD Marketplace e define como estoque, preços, produtos e pedidos circulam entre o canal e o ERP da Olist. A instalação começa em **Adicionar integração**. O uso fica no card do canal, em **gerenciar**, nas abas que o conector oferecer.

## Pré-requisitos
- Tenha os dados que a conexão pedir: **Seller Id**, **CNPJ** e email do cliente no canal, ou acesso para autorizar no marketplace.
- Naturezas de operação, formas de recebimento e categorias financeiras usadas na configuração precisam já existir no ERP. Os campos apenas listam o que está cadastrado.

## Importante
- No lançamento de estoque para saídas, a reserva está habilitada. O lançamento automático ao salvar não é recomendado.
- Em **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)**, a divergência fica como pagamento não integrado.

## Instruções
### Instalar o RD Marketplace

1. Acesse **Início > Integrações**.

   ![Lista Minhas Integrações](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **RD Marketplace**.
3. Clique em **instalar**.
4. Confira **Nome da integração no ERP**. Se a tela exibir **Integrator Id**, o valor aparece e não é editável.
5. Preencha o que a tela pedir. Na conexão por credenciais, informe **Seller Id**, **CNPJ** e **E-mail**. Na autenticação do marketplace, siga o redirecionamento indicado na tela.
6. Clique em **conectar**. A conexão fica confirmada e o canal passa a aparecer em **Minhas Integrações**.

### Abrir a integração

1. Em **Minhas Integrações**, use **Pesquise pelo nome da integração** para localizar o card do RD Marketplace.
2. Clique em **gerenciar**.
3. Abra a aba que você vai ajustar. As abas dependem do conector.

### Configurar a conexão

1. Abra a aba **Conexão**.
2. Revise o nome da integração no ERP e, se a aba exibir, o identificador do integrador e o token. Esses dados são só para consulta e cópia.
3. Clique em **salvar**.

### Configurar produtos

1. Em **gerenciar**, abra a aba **Produtos** e entre em **Regras de Estoque**.
2. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
3. Se houver tabela de depósitos, defina a regra em cada linha.
4. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, ao salvar NF, ao salvar pedido ou ao marcar enviado.
5. Marque ou desmarque **Utilizar estoque de segurança**.
6. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
7. Informe **Percentual** com vírgula decimal e **Adicional de frete** em reais. Escolha **Base simples** ou **Base por dentro**.
8. Se for usar regras, clique em **adicionar regra de preço e pesos**. Informe valor fixo (limite, adicional e valor máximo) ou faixa de peso (de, até e frete).
9. Em **Fluxo de Produtos**, marque ou desmarque **Enviar dias para preparação ao sincronizar**.
10. Clique em **salvar**.

### Configurar pedidos

1. Em **gerenciar**, abra a aba **Pedidos** e entre em **Fluxo de Pedidos**.
2. Defina o **Intermediador**.
3. Escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**.
4. Se existir **Dados Fiscais**, escolha **Natureza de operação para venda**.
5. Para outra regra de contribuinte, marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** e escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza selecionada.
6. Clique em **salvar**.

### Configurar mapeamentos

Faça estes passos só se o conector tiver a aba **Mapeamentos**.

1. Abra a aba **Mapeamentos**.
2. Em **Situações de Pedidos**, clique em **adicionar situações padrão** ou em **adicionar mapeamento de situação**.
3. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**.
4. Use **Permite retroceder situação dos pedidos na sincronização de situações** para definir se a situação pode voltar na sincronização.
5. Em **Formas de Recebimento**, clique em **habilitar importação** se a importação ainda não estiver ativa.
6. Com **Importar forma de recebimento nos pedidos** ligado, escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**.
7. Clique em **salvar**.

### Configurar notificações

Faça estes passos só se o conector tiver a aba **Notificações**.

1. Abra a aba **Notificações**.
2. Em **Urls de notificações**, preencha só as URLs que o canal deve receber. Os campos não são obrigatórios: **URL para envio de produtos**, **URL de notificações do estoque**, **URL para envio dos preços**, **URL para envio de alteração na situação de pedidos**, **URL para envio do rastreio** e **URL para envio da nota fiscal**. Use a URL completa.
3. Em **Notificações de Email**, marque ou desmarque **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**.
4. Clique em **salvar**.

### Inativar a integração ou excluir anúncios

1. No card do RD Marketplace, abra o botão de ações.
2. Clique em **Inativar integração**, **Excluir todos os anúncios no ERP** ou **Excluir integração**.

Se **Excluir todos os anúncios no ERP** não aparecer, a função pode não estar liberada na empresa. Só o administrador da conta vê essa opção.

## Resultado
O RD Marketplace instalado aparece em **Minhas Integrações**, com o link **gerenciar**. O card pode indicar a integração conectada ou **NÃO CONECTADA**. Com a integração em uso, **gerenciar** abre as abas do conector.

## Informações adicionais
- A instalação e a configuração são feitas pela tela. Não há importação por planilha.
- **gerenciar** de um canal ainda não conectado pela autenticação do marketplace abre a tela de conectar, em vez das abas de gestão.
