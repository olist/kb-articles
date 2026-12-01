# Envios por marketplace: Mercado Envios

A forma de envio **Mercado Envios** identifica a modalidade logística desse canal no ERP da Olist. Pedidos e notas passam a usar essa forma na expedição.

Em **Formas de envio** você abre a modalidade já habilitada, define o que imprimir ao finalizar a embalagem e a expedição e consulta ou inclui formas de frete do canal.

## Pré-requisitos
- Para configurar **Mercado Envios**, a conta precisa ter Mercado Livre ou Mercado Envios.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.
- Para escolher **Mercado Envios** na expedição, a forma precisa estar entre as formas de envio habilitadas.

## Importante
- Esta forma não exibe **Gateway logístico**.
- Nenhum campo do formulário aparece como obrigatório.
- Em **Transportador**, use um transportador já cadastrado. Um nome que não está no cadastro exibe **Cadastro não encontrado no sistema**.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas (Expedição e Logística) > Formas de envio**.
2. Na lista de formas habilitadas, abra **Mercado Envios**.
3. Confira **Tipo logística** em **Mercado Envios** e a **Descrição da forma de envio**.
4. Em **Imprimir automaticamente ao finalizar embalagem**, selecione **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
5. Em **Imprimir automaticamente ao finalizar expedição**, selecione **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
6. Na seção de formas de frete, confira as modalidades já vinculadas:
 - **Outros (ME1)** me1:11, tipo **Normal**
 - **PAC (ME1)** me1:21, tipo **Não definida**
 - **Sedex (ME1)** me1:22, tipo **Não definida**
 - **eSedex (ME1)** me1:23, tipo **Não definida**
 - **PAC** 21, tipo **Normal**
 - **Sedex** 22, tipo **Não definida**
 - **eSedex** 23, tipo **Não definida**
 - **Correios PAC Agência** 1031, tipo **Não definida**
 - **Correios Sedex Agência** 1041, tipo **Não definida**

   ![Formulário do Mercado Envios com a tabela de formas de frete](screenshots/40.png)

7. Clique em **Adicionar forma de frete**.
8. No modal **Configuração da forma de frete**, preencha **Descrição**, **Código do serviço**, **Tipo de entrega** e **Transportador**.
9. Em **Tipo de entrega**, selecione **Não definida**, **Normal**, **Expressa**, **Agendada**, **Econômica**, **Super Expressa** ou **Retirada em mãos**.

   ![Modal Configuração da forma de frete do Mercado Envios](screenshots/41.png)

10. Clique em **Cancelar** para fechar o modal sem acrescentar a linha. O botão **Buscar formas de frete do Mercado Envios** permanece na seção.
11. Em **Formas de envio**, clique em **Preferências**.
12. Em **Forma de envio padrão**, a lista reúne as formas já configuradas, inclusive **Mercado Envios** e **Não definida**. A ajuda do campo informa que a preferência é válida para pedidos de venda e notas fiscais.
13. Confira **Devoluções padrão**, **Forma de Frete padrão (Devoluções)** e **Transportadora padrão**. Clique em **Cancelar** para fechar sem gravar a preferência.

   ![Painel Preferências com a forma de envio padrão e as opções de devolução](screenshots/37.png)

14. Acesse **Vendas > Expedição**.
15. Em **Incluir expedição**, selecione **Mercado Envios** em **Forma de envio**.
16. Deixe **Incluir pedidos e notas sem forma de envio** desmarcada, ou marque a caixa se quiser incluir esses pedidos e notas.
17. Clique em **Pedidos disponíveis** para consultar os pedidos dessa forma.

   ![Inclusão de expedição com Mercado Envios e Pedidos disponíveis](screenshots/16.png)

18. Clique em **Pedidos específicos** para pesquisar pelo número do pedido ou pela chave de acesso. Clique em **Cancelar** para sair sem confirmar a expedição.

   ![Inclusão de expedição em Pedidos específicos](screenshots/17.png)

## Resultado
A lista habilitada mostra **Mercado Envios**. O formulário abre com **Tipo logística** em **Mercado Envios** e com as formas de frete já vinculadas. Na inclusão de expedição, **Forma de envio** oferece **Mercado Envios**.

## Informações adicionais
- O menu da linha de **Mercado Envios** mostra somente **Desabilitar**.
- **Cancelar** no modal de frete mantém a tabela como estava. **Cancelar** no formulário da forma de envio volta à lista de formas habilitadas.
