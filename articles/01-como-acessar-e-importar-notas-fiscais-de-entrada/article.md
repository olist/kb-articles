# Como acessar e importar notas fiscais de entrada

## Pré-requisitos
- Se **Notas de Entrada** não aparecer, peça acesso ao administrador da conta.
- **Importação de XMLs em lote** e **Buscador de notas** só aparecem com certificado digital armazenado no servidor.

## Instruções
### Acessar e filtrar as notas

1. Acesse **Suprimentos > Notas de Entrada**.
2. Na página **Notas Fiscais de Entrada**, use as abas **Todas**, **Pendentes**, **Registradas**, **Emitidas** e **Canceladas**, a busca por cliente ou número e o período.

   ![Lista de notas fiscais de entrada](screenshots/11.png)

3. Abra o período e escolha **Últimos 30 dias**, **Sem filtro**, **Do dia**, **Do mês** ou **Do intervalo**. Em **Do dia**, informe a data. Em **Do mês**, informe o mês. Em **Do intervalo**, informe **De** e **Até**.
4. Abra os filtros. Em **Ambiente**, escolha **Produção** ou **Homologação**. Em **Marcador**, escolha **Sem filtro por marcador**, **Sem marcadores** ou um marcador da conta. Use também **Produto**, **Série**, **Naturezas** e **Finalidade**.
5. Para notas de devolução, em **Naturezas** escolha a natureza de devolução cadastrada na conta. Em **Finalidade**, escolha **Devolução**, **Devolução (cupom fiscal)** ou **NFe com chave de acesso referenciada**. A finalidade também oferece **Sem filtro**, **NF-e normal**, **NF-e complementar**, **NF-e de ajuste** e **Nota de crédito**. O filtro fica nesta mesma tela.
6. Para ordenar, abra **data de emissão** e escolha data de emissão ou número, em ordem **decrescente** ou **crescente**.
7. Clique em **Aplicar**.

### Importar XML pela tela

1. Acesse **Suprimentos > Notas de Entrada**.
2. Clique em **Importar XML**.
3. Escolha a aba **NF-e**, **CT-e** ou **Ambos**.
4. Selecione os arquivos XML. O limite é de 50 XMLs de NF-e e/ou CT-e.
5. Preencha a aba escolhida. **Marcadores** e **CFOP do CTe** não são obrigatórios.
 - Na aba **NF-e**, informe **Marcadores** separados por vírgula ou tabulação.
 - Na aba **CT-e**, em **CFOP do CTe**, mantenha utilizar o CFOP do XML ou substitua conforme a tabela de regras de CFOP.
 - Na aba **Ambos**, preencha **Marcadores da NF-e**, **CFOP do CTe** e **Marcadores do CT-e**.

### Importar XMLs em lote

1. Acesse **Suprimentos > Notas de Entrada**.
2. Abra **Mais ações** e clique em **Importação de XMLs em lote**.
3. Confira o histórico, com as colunas **Tipo**, **Nome do arquivo**, **Data**, **Data prevista**, **Marcadores**, **Notas importadas** e **Situação**. A importação fica agendada.
4. Clique em **Incluir arquivo**.
5. Escolha **NFe emissão própria**, **NFe emitidas por fornecedores** ou **CT-e**. **NFe emissão própria** já vem marcada. Para compra de fornecedor, marque **NFe emitidas por fornecedores**. Nesse tipo não há campos extras.
6. Selecione um arquivo ZIP de no máximo 5 Mb.

### Importar pelo Buscador de notas

O **Buscador de notas** localiza NF-e de terceiros na Sefaz. Por ele, você chega à importação pela chave de acesso.

1. Acesse **Suprimentos > Notas de Entrada**.
2. Clique em **Buscador de notas**. O mesmo atalho está em **Mais ações**.
3. Busque por número, emitente ou CNPJ. O período pode ser **Últimos 30 dias**.
4. Alterne o tipo entre **NF-e** e **CT-e**.
5. Use as abas **Todas**, **Sem manifestação**, **Confirmada**, **Ciência registrada**, **Desconhecida**, **Não realizada** e **Cancelada**.
6. Abra **Filtros**. Em **Por importação**, escolha **Notas na Sefaz**, **Notas importadas** ou **Todas**. Em **Notas ignoradas**, escolha **Não exibir**, **Exibir notas ignoradas** ou **Exibir apenas notas ignoradas**.
7. Clique em **Aplicar**.
8. Em **Ações**, clique em **Buscar nota pela chave de acesso**.
9. Em **Chave de Acesso**, digite a chave com 44 dígitos.
10. Clique em **Continuar**.

No **Buscador de notas**, **Ações** também reúne **Importar XML** e **Importação de XMLs em lote**.

### Configurar a importação automática

1. Acesse **Suprimentos > Notas de Entrada** e abra o **Buscador de notas**.
2. Abra **Configurações de importação automática**. A tela se chama **Configurar importação automática de NF-e**.
3. Escolha o tipo **NF-e** ou **CT-e**.
4. Escolha **Todos os fornecedores** ou **Escolher individualmente**.
5. Em **Todos os fornecedores**, use **Adicionar CNPJ** para informar exceções. A manifestação padrão, **Ciente da operação** ou **Operação confirmada**, só aparece quando o escopo é todos os fornecedores e o tipo não é CT-e.
6. Em **Escolher individualmente**, informe só os CNPJs que devem ser importados. NCM e CFOP são ajustados ao editar cada fornecedor.

## Resultado
No histórico de **Importação de XMLs em lote**, um lote já processado aparece como **Finalizado com sucesso** ou **Finalizado com erros, mais detalhes**.

## Informações adicionais
### A importação não lança o estoque

A tela de importação não tem campo de estoque. Na nota já listada, **Lançar estoque** e **Estornar estoque** são ações do menu da nota, separadas da importação.
