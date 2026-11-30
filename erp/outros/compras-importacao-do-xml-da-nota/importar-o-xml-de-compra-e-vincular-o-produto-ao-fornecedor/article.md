# Importar o XML de compra e vincular o produto ao fornecedor

Em **Notas Fiscais de Entrada**, você importa o XML da nota fiscal eletrônica de compra (NF-e). No ERP da Olist, a importação relaciona os produtos da nota aos produtos já cadastrados e vincula o produto ao fornecedor da nota.

Na importação, você pode informar marcadores e consultar as regras desse relacionamento.

## Importante
- O arquivo XML não deve ultrapassar 2Mb.

## Instruções
1. Acesse **Suprimentos > Notas de Entrada**.
2. Clique em **Ações** e selecione **Importar XML**.
3. Clique em **Procurar arquivo** e selecione o XML da NF-e de compra.
4. Se quiser, preencha **Marcadores**. O campo é opcional. Separe os valores por vírgula ou tab.
5. Clique em **Importar**. O ERP cria ou atualiza o vínculo entre o produto e o fornecedor da nota. Um vínculo que já existe não é duplicado.

## Resultado
O produto aparece na aba de fornecedores do produto e no relatório de necessidade de compra.

## Informações adicionais
### Ordem de relacionamento dos produtos

Na importação do XML, **Regras de relacionamento** mostra como os produtos da nota fiscal de compra são relacionados aos produtos já cadastrados. A ordem é:

1. GTIN/EAN do produto
2. Fornecedor + código no fabricante + descrição do produto
3. Fornecedor + código no fabricante
4. Código no fabricante + descrição do produto

Se essas regras não encontrarem o produto, você pode selecionar **Se não encontrar pelas regras acima, relacionar apenas pela descrição** em **Regras de relacionamento**, antes de clicar em **Importar**.
