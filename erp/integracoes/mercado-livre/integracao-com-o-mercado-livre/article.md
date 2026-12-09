# Integração com o Mercado Livre

A integração com o Mercado Livre liga a loja do marketplace ao ERP da Olist. Com ela, você importa pedidos e preenche pagamento, frete, situação e dados fiscais, e define o que é enviado e recebido em produtos, estoque, preços e tipo de anúncio.

A configuração fica no card da integração, nas abas **Conexão**, **Canais de Venda**, **Produtos**, **Pedidos** e **Mapeamentos**. O caminho no menu é **Início > Integrações**.

## Pré-requisitos
- Tenha uma conta de vendedor no Mercado Livre. O botão **conectar com Mercado Livre** direciona você para a autenticação do marketplace.
- Cadastre antes no ERP as categorias financeiras, as formas de recebimento e as contas de banco ou gateway que pretende usar nos mapeamentos. As listas mostram os cadastros da conta.

## Importante
- Nenhum campo destas telas tem marcador de obrigatório.
- Não há aba **Outros**. As abas são **Conexão**, **Canais de Venda**, **Produtos**, **Pedidos** e **Mapeamentos**.
- **Formas de Frete**, **Categorias**, **Variações** e **Meus horários de envio** exibem **Erro ao carregar a configuração** (versão antiga) e não mostram campos.
- Estas telas não têm botão para importar planilha.
- A ajuda da reserva de estoque não recomenda lançamento automático ao salvar o pedido.

## Instruções
### Como conectar a integração

1. Acesse **Início > Integrações**.
2. Em **Adicionar integração**, escolha **Mercado Livre (Marketplace, via HUB)** e clique em **instalar**.
3. Em **Conectar Integração**, preencha **Nome da integração no ERP** se quiser identificar a loja.
4. Leia o aviso **Você será direcionado para autenticação padrão do marketplace**.
5. Clique em **conectar com Mercado Livre**. Depois da autenticação no marketplace, a aba **Conexão** mostra o status **conectada**.

Em uma integração já conectada, **gerenciar** no card reabre **Conectar Integração**.

### Como adicionar o canal Mercado Shops

1. No card da integração, clique em **gerenciar**.
2. Abra a aba **Canais de Venda**.
3. No card **Mercado Shops (mshops)**, clique em **adicionar**.
4. Confira **Código do canal de venda no e-commerce**. No Mercado Shops o código já vem preenchido com **mshops**.
5. Se quiser, escolha **Categoria financeira padrão dos pedidos**. A lista traz as categorias já cadastradas. A opção inicial é **Selecione**.
6. Em **Intermediador**, mantenha **Sem intermediador**, escolha um intermediador já cadastrado ou abra **Adicionar intermediador**.
7. Marque **Importar valor do frete nos pedidos destes canal** somente se o frete desse canal deve entrar nos pedidos.
8. Clique em **salvar**. O canal Mercado Shops fica disponível com a categoria, o intermediador e a regra de frete definidos.

### Como configurar produtos, preços e tipo de anúncio

1. No card da integração, clique em **gerenciar**.
2. Abra a aba **Produtos**.
3. Em **Enviar**, defina:
 - **Imagens no envio**: **Sim** ou **Apenas para novos**
 - se envia a **Descrição complementar**
 - **Garantia**: **Garantia do vendedor** ou **fábrica**
 - se marca **Enviar dias para preparação ao sincronizar**
 - **Identificador da loja oficial**, que pode ficar vazio
4. Em **Receber**, defina:
 - **Imagens no recebimento**: imagens como anexos ou URL externa
 - se marca **Atualizar SKU**
 - se trata **Variação única como simples**
 - se traz **Apenas ativos no Mercado Livre**
5. Em **Regras de Estoque**, escolha a **Atualização de estoque**: **Não atualizar**, saldo físico ou saldo disponível.
6. Escolha o **Lançamento de estoque**: **Usar configuração padrão da conta**, **Manual**, ao autorizar NF, ao salvar NF, ao salvar pedido ou ao marcar enviado. A ajuda da reserva não recomenda lançamento automático ao salvar o pedido.
7. Marque **Estoque de segurança** somente se quiser usar essa opção.
8. Em **Preços**, escolha a **Regra de preço**: **Calculadora de preços**, **Preço fixo**, **Conforme lista** ou **Conforme regras**. Na calculadora, a opção é **Calculadora Completa**. Marque **Sugestão de preços (beta)** se quiser usá-la.
9. Em **Tipo do Anúncio**, escolha **Grátis**, **Clássico** ou **Premium**. Mudanças individuais ficam no módulo de anúncios.
10. Clique em **salvar**. A integração passa a usar as regras de envio, recebimento, estoque, preço e tipo de anúncio da aba **Produtos**.

### Como configurar pedidos e dados fiscais

1. No card da integração, clique em **gerenciar**.
2. Abra a aba **Pedidos** e a seção **Fluxo de Pedidos**.
3. Ajuste a importação:
 - **Importar valor do frete nos pedidos**
 - **Formatar nome dos contatos no recebimento dos pedidos**
 - **Sincronização automática de pedidos**
 - **Importar pedidos sem dados de entrega disponíveis no e-commerce**
 - **Completar endereço do cliente a partir do CEP na importação de pedidos**: **Não**, **Apenas se bairro não está informado** ou **Sempre**
 - **Adicionar o endereço do cliente nas observações da venda**
 - **Importar parcelas dos pedidos**
4. Marque **Utiliza Mercado Envios** e, se for o caso, **Utiliza Mercado Envios Coletas**.
5. Em **Método de impressão de etiquetas**, escolha **Etiqueta fornecida pelo Mercado Livre** ou **Etiqueta com DANFE unificada (beta)**.
6. Defina se marca **Enviar rastreamento ao alterar a situação no ERP para enviado**.
7. Defina se marca **Marcar pedido como entregue ao alterar a situação no ERP**.
8. Em **Defina como processar valores diferentes entre nota fiscal e pagamento integrado**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**. Na opção recomendada, se houver divergência, o pagamento é considerado não integrado.
9. Em **Dados Fiscais**, escolha o **Envio da NFe**: **Manual** ou **Automático ao autorizar**.
10. Escolha os **Dados da NFe**: **Dados da NFe por mensagem e XML**, **Apenas XML** ou **Apenas mensagem**.
11. Escolha a **Natureza de transferência**, usada no envio das regras tributárias, e a **Natureza de venda**, padrão dos pedidos importados.
12. Ajuste também o controle **Sem intermediador** desta aba, se for o caso.
13. Clique em **salvar**. Os pedidos importados seguem o fluxo, a etiqueta, o Mercado Envios e as regras fiscais configuradas.

### Como mapear situações e formas de recebimento

1. No card da integração, clique em **gerenciar**.
2. Abra a aba **Mapeamentos**.
3. Em **Situações de Pedidos**, relacione o **Código da situação no E-commerce** à **Situação no Sistema ERP**.
4. Use **adicionar situações padrão** ou **adicionar mapeamento de situação** para incluir linhas.
5. Deixe desmarcada **Permite retroceder situação dos pedidos na sincronização de situações** se não quiser retroceder a situação na sincronização.
6. Em **Formas de Recebimento**, mantenha ou desmarque **Importar forma de recebimento nos pedidos**.
7. Defina a **Forma de recebimento padrão** e a categoria financeira padrão. A forma padrão vale quando nenhuma forma já mapeada é identificada.
8. Em cada linha, escolha a **Forma de recebimento**, o **Meio de recebimento** (**Banco** ou **Gateway**), a conta em **Banco Gateway** quando o meio for **Banco**, e o **Código na integração**.
9. Clique em **Adicionar forma de recebimento** para incluir outra linha.
10. Clique em **salvar**. Os pedidos importados recebem a situação e a forma de recebimento mapeadas.

## Resultado
Na aba **Conexão**, o status da integração autenticada é **conectada**. Com as abas salvas, os pedidos importados seguem o fluxo, a etiqueta, o Mercado Envios, as regras fiscais e os mapeamentos de situação e forma de recebimento.

## Informações adicionais
### O que a comparação de tipo de anúncio mostra

- A duração é de 60 dias no **Grátis** e ilimitada no **Clássico** e no **Premium**.
- A exibição na tela aparece como Baixa, Alta ou Máxima.
- Frete grátis aparece só no **Clássico** e no **Premium**.
- Parcelamento sem acréscimo aparece só no **Premium**.

### Situações já relacionadas na tela

- **pending** em **Em aberto**
- **handling** em **Preparando envio**
- **paid** em **Aprovado**
- **ready_to_ship** em **Pronto para envio**
- **shipped** em **Enviado**
- **delivered** em **Entregue**
- **not_delivered** em **Enviado**
- **cancelled** em **Cancelado**

As situações do ERP na lista são **Selecione**, **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** e **Em devolução**.

### Formas de recebimento da lista

A **Forma de recebimento padrão** e a **Forma de recebimento** de cada linha incluem **Não definida**, **Dinheiro**, **Cartão de crédito**, **Cartão de débito**, **Boleto**, **Depósito**, **Crediário**, **Vale-troca**, **Pix**, **Meli**, **Crypto - Bitcoin**, **Mercado pago**, **Cashback** e **Vale-presente**, além das formas já cadastradas na conta.

O ícone de informação ao lado de **Forma de recebimento padrão** informa: forma de recebimento padrão para esta integração, quando não identificada outra forma já mapeada. O vídeo explicativo de formas de recebimento abre em uma nova aba. O link **Acesse a ajuda sobre a integração** abre a central de ajuda em uma nova aba.
