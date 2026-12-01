# Envios por marketplace: Shopee Envios

## Pré-requisitos
- Para escolher **Shopee Envios** ao incluir uma expedição, a forma precisa aparecer entre as formas de envio habilitadas.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Podem existir dois registros habilitados com o nome **Shopee Envios**, com a mesma estrutura de formulário.
- O formulário não traz seção de formas de frete nem botão para buscar ou adicionar frete.
- Nenhum campo do formulário é obrigatório.
- Em **Gateway logístico**, a primeira opção é **Não possui**. As demais são gateways já configurados na conta.

## Instruções
### Na tela de formas de envio

1. Acesse **Configurações > Configurações ERP > Vendas (Expedição e Logística) > Formas de envio**.
2. Na lista de formas habilitadas, localize **Shopee Envios** e abra o registro. Se houver dois, abra cada um.
3. Confira **Tipo logística** em **Shopee Envios**.
4. Em **Descrição da forma de envio**, informe ou revise a descrição.
5. Em **Imprimir automaticamente ao finalizar embalagem**, selecione **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
6. Em **Imprimir automaticamente ao finalizar expedição**, selecione **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
7. Em **Configurações do Gateway Logístico**, no campo **Gateway logístico**, mantenha **Não possui** ou selecione um gateway já configurado na conta, entre eles **Datafrete**, **Melhor Envio**, **Frenet**, **Flixlog**, **Super Frete** e **Intelipost**.

   ![Primeiro registro Shopee Envios, com gateway Não possui e sem formas de frete](screenshots/42.png)

   ![Segundo registro Shopee Envios, com tipo Shopee Envios, impressão Não imprimir e gateway Não possui](screenshots/43.png)

8. Clique em **Salvar** para manter a alteração. Para descartar a abertura, clique em **Cancelar**, que volta à lista sem gravar.

### Na expedição

1. Acesse **Vendas > Expedição**.
2. Clique em **Incluir expedição**.
3. Em **Forma de envio**, selecione o registro **Shopee Envios**. Os dois registros habilitados aparecem na lista.
4. Marque **Incluir pedidos e notas sem forma de envio** somente se quiser incluir pedidos e notas sem forma de envio.
5. Selecione **Pedidos disponíveis** ou **Pedidos específicos**.
6. Em **Pedidos específicos**, pesquise pelo número do pedido ou pela chave de acesso. Clique em **Cancelar** para sair sem confirmar a expedição.

## Resultado
Cada registro **Shopee Envios** permanece uma forma de envio do canal, com gateway e sem modalidades de frete na própria tela. Na inclusão de expedição, o seletor **Forma de envio** oferece os registros habilitados.

## Informações adicionais
### A forma pode ser a padrão de vendas e notas

Em **Formas de envio**, clique em **Preferências**. A lista da forma de envio padrão inclui **Shopee Envios**. A preferência vale para pedidos de venda e notas fiscais. O painel também traz a forma padrão de devoluções, a forma de frete padrão de devoluções e a transportadora padrão. Clique em **Cancelar** para fechar sem gravar.
