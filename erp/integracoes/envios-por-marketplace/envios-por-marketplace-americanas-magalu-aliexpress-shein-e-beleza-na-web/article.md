# Envios por marketplace: Americanas, Magalu, AliExpress, Shein e Beleza na Web

## Pré-requisitos
- Se **Formas de envio** não aparecer para você, peça acesso ao administrador da conta.
- A configuração de **Americanas Entrega** exige o módulo do canal Americanas. A de **Magalu Entregas**, o módulo do canal Magalu. A de **AliExpress Envios**, o módulo do canal AliExpress.

## Importante
- **Americanas Entrega** e **Shein Envios** exibem **Gateway logístico** e não têm formas de frete.
- **Magalu Entregas** não exibe **Gateway logístico** e tem seção de formas de frete.
- **AliExpress Envios** não exibe **Gateway logístico** nem formas de frete.
- Em **Transportador**, informe um transportador já cadastrado. Um nome fora do cadastro exibe o aviso **Cadastro não encontrado no sistema**.
- **Beleza Envios** pode ser escolhido em **Tipo logística** na inclusão, mas não há forma habilitada nem desabilitada com esse nome. Ele também não aparece em **Forma de envio** na expedição.

## Instruções
### Americanas Entrega

1. Acesse **Configurações > Configurações ERP > Vendas (Expedição e Logística) > Formas de envio**.
2. Na lista de formas habilitadas, abra **Americanas Entrega**.
3. Confira **Tipo logística** em **Americanas Entrega**. Em **Imprimir automaticamente ao finalizar embalagem** e **Imprimir automaticamente ao finalizar expedição**, selecione **DANFE** ou **Etiqueta de envio**. Nenhum desses campos é obrigatório.

   ![Formulário Americanas Entrega com gateway em Não possui](screenshots/45.png)

4. Em **Gateway logístico**, mantenha **Não possui** ou selecione um gateway já configurado na conta. O campo não é obrigatório.
5. Clique em **Cancelar** para voltar à lista e descartar alteração não salva.

### Magalu Entregas

1. Na lista de formas habilitadas, abra **Magalu Entregas**.
2. Confira **Tipo logística** em **Magalu Entregas**. Ajuste **Imprimir automaticamente ao finalizar embalagem** e **Imprimir automaticamente ao finalizar expedição** para **DANFE** ou **Etiqueta de envio**, se quiser imprimir ao concluir. Os campos não são obrigatórios.
3. Na seção de formas de frete, use **Adicionar forma de frete**. O botão **Buscar formas de frete da Magalu Entregas** também fica nessa seção.

   ![Magalu Entregas com a seção de fretes vazia](screenshots/46.png)

4. No modal **Configuração da forma de frete**, preencha **Descrição**, **Código do serviço**, **Tipo de entrega** e **Transportador**. Nenhum é obrigatório. Em **Tipo de entrega**, as opções são **Não definida**, **Normal**, **Expressa**, **Agendada**, **Econômica**, **Super Expressa** e **Retirada em mãos**.

   ![Modal de forma de frete da Magalu Entregas preenchido](screenshots/47.png)

5. Clique em **Cancelar** no modal para fechá-lo sem criar a linha de frete. Clique em **Cancelar** no formulário para voltar à lista.

### AliExpress Envios

1. Na lista de formas habilitadas, abra **AliExpress Envios**.
2. Confira **Tipo logística** em **AliExpress Envios** e a **Descrição da forma de envio**. Em **Imprimir automaticamente ao finalizar embalagem** e **Imprimir automaticamente ao finalizar expedição**, selecione **DANFE** ou **Etiqueta de envio**. Os campos não são obrigatórios.

   ![Formulário AliExpress Envios sem gateway e sem formas de frete](screenshots/48.png)

3. Clique em **Cancelar** para voltar à lista sem gravar. O rodapé também tem **Salvar**.

### Shein Envios

1. Na lista de formas habilitadas, abra **Shein Envios**.
2. Confira **Tipo logística** e a **Descrição da forma de envio**. Ajuste a impressão automática ao finalizar a embalagem e ao finalizar a expedição para **DANFE** ou **Etiqueta de envio**, se precisar. Os campos não são obrigatórios.
3. Em **Configurações do Gateway Logístico**, no campo **Gateway logístico**, mantenha **Não possui** ou escolha um gateway já configurado na conta. A lista começa por **Não possui**.

   ![Formulário Shein Envios com Gateway logístico em Não possui](screenshots/49.png)

4. Clique em **Cancelar** para descartar a abertura e voltar à lista.

### Beleza Envios

1. Em **Formas de envio**, pesquise Beleza nas formas habilitadas e nas desabilitadas. A pesquisa exibe **Sua pesquisa não retornou resultados**.

   ![Pesquisa de Beleza nas formas habilitadas sem resultados](screenshots/30.png)

2. Clique em **Incluir forma de envio**.
3. Em **Tipo logística**, selecione **Beleza Envios**.
4. Preencha **Descrição da forma de envio**. O campo não é obrigatório. Em **Imprimir automaticamente ao finalizar embalagem** e **Imprimir automaticamente ao finalizar expedição**, as opções são **DANFE** e **Etiqueta de envio**.

   ![Inclusão com Tipo logística Beleza Envios](screenshots/33.png)

5. Clique em **Cancelar** para descartar o formulário. A forma não passa a existir na lista.

## Resultado
Cada formulário aberto mostra o **Tipo logística** do canal. Cancelar o modal de frete da **Magalu Entregas** não acrescenta a linha. Na inclusão de expedição, **Forma de envio** oferece as formas habilitadas, entre elas **Americanas Entrega**, **Magalu Entregas**, **AliExpress Envios** e **Shein Envios**, e não oferece **Beleza Envios**.

## Informações adicionais
- Na expedição, em **Vendas > Expedição**, **Incluir expedição** lista essas formas habilitadas em **Forma de envio**. Há a caixa **Incluir pedidos e notas sem forma de envio** e as opções **Pedidos disponíveis** e **Pedidos específicos**. Em **Pedidos específicos**, a pesquisa pede o número do pedido ou a chave de acesso.
- A tela de formas de envio não oferece importar nem exportar planilha.
