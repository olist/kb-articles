# Corrigir erros na publicação de anúncios: guia geral

No ERP da Olist, a aba **Anúncios** mostra o retorno que o canal devolveu quando a publicação do anúncio falhou. Você abre o histórico do mapeamento rejeitado e lê as mensagens do canal, como descrição complementar, imagem ou canal de envio, para saber o que ajustar no cadastro antes de enviar de novo.

O envio começa em **Enviar para o e-commerce** e para antes da confirmação. O texto do erro fica no histórico, não nesse primeiro passo.

## Pré-requisitos
- O produto precisa já ter um mapeamento com o canal, ou uma loja conectada para iniciar o envio.
- Para ler o retorno da publicação, o histórico desse mapeamento precisa ter uma atualização do tipo **Envio** com situação de erro.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- A confirmação do envio publica ou atualiza anúncios reais. Leia o retorno no histórico e não confirme o envio só para ver a mensagem.
- Ao continuar o envio, configurações adicionais feitas na administração da loja são sobrescritas pelas configurações atuais do produto no ERP.
- A mensagem de permissão do Mercado Livre pede a verificação da conta no próprio Mercado Livre. Não há correção dessa permissão na aba **Anúncios**.

## Instruções
### Pela aba Anúncios

1. Acesse **Cadastros > Produtos** e abra o produto cujo anúncio falhou. O ícone de erro do mapeamento na lista também abre a ficha, na aba **Dados Gerais**.
2. Abra a aba **Anúncios**. O texto da aba explica que o envio ao ecommerce cria um anúncio automaticamente e que anúncios também podem ser vinculados manualmente a produtos já publicados.
3. No mapeamento rejeitado, a coluna **Identificador** mostra **Rejeitado**. Abra o histórico de atualizações desse mapeamento.
4. No painel **Histórico de atualizações**, use **Situação** e **Tipo** se quiser ver só falhas. Os dois filtros não são obrigatórios. Em **Situação**, você pode escolher **Todas**, **Com sucesso** ou **Com erro**. Em **Tipo**, você pode escolher **Envio**, **Estoque**, **Preço** e outros. A linha do envio traz a data, o tipo **Envio** e a situação **Erro**.
5. Clique na situação **Erro**. O painel **Erro** lista as mensagens devolvidas pelo canal. Em um envio à Shopee, as mensagens foram: A descrição complementar do produto é obrigatória e deve conter 10 caracteres ou mais. A imagem do produto é obrigatória. Não foi selecionado nenhum canal de envio no produto.

   ![Painel Erro do envio à Shopee com as três mensagens do canal](screenshots/83.png)

6. Leia também as outras linhas do mesmo histórico. Em mapeamentos do Mercado Livre, uma linha do tipo **Estoque** trouxe a mensagem: Sem permissão para realizar esta operação. Entre em contato com o Mercado Livre para verificar sua conta. Você vê o texto exato devolvido pelo canal e sabe o que o anúncio precisa para ser publicado, sem reenviar o produto.

   ![Mensagem de estoque do Mercado Livre no histórico do mapeamento](screenshots/76.png)

   ![Mesma mensagem de permissão do Mercado Livre em outro mapeamento do produto](screenshots/78.png)

### Pelo envio para o ecommerce

1. No produto, clique em **Enviar para o e-commerce**. Na lista, abra o menu de ações **(•••)** da linha do produto e clique em **Enviar para o e-commerce**. O menu de ações da lista de produtos não contém essa ação.
2. No painel, selecione a **Plataforma** entre as lojas já conectadas. O campo não é obrigatório.

   ![Painel Enviar para o e-commerce com Plataforma em Selecione e Atualizar estoque no e-commerce marcada](screenshots/81.png)

3. Deixe a caixa **Atualizar estoque no e-commerce** marcada, se quiser. Ela não é obrigatória.
4. Ao escolher a plataforma, confira as cotas de anúncios dessa loja: novos anúncios, consumo e restantes.

   ![Painel com a plataforma selecionada e as cotas de anúncios da loja](screenshots/82.png)

5. Leia o aviso antes de continuar: As configurações adicionais dos produtos que estão sendo enviados e que foram realizadas através da interface de administração da sua loja, serão sobrescritas pelas configurações atuais destes produtos em sua conta no Sistema ERP da Olist. Não confirme o envio. As mensagens devolvidas pelo canal não aparecem neste passo e ficam no histórico do anúncio, como na consulta pela aba **Anúncios**.

## Resultado
O painel **Histórico de atualizações** lista a data, o tipo e a situação da atualização do canal. Na aba **Anúncios**, o mapeamento rejeitado mostra **Rejeitado** no lugar do identificador do anúncio.

## Informações adicionais
- Mapeamentos aceitos mostram o identificador do canal e, em alguns, o link **ver anúncio**. O rejeitado mostra **Rejeitado**.
- O mesmo histórico também devolve erro de outras operações, como **Estoque** e **Preço**.
