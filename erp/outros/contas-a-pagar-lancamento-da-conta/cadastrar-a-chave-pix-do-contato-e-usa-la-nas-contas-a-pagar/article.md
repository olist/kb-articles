# Cadastrar a chave Pix do contato e usá-la nas contas a pagar

No ERP da Olist, a chave Pix do pagamento ao fornecedor é informada na própria conta a pagar. O cadastro rápido do contato, aberto pelo fornecedor da conta, não tem campo de chave Pix.

Você digita CNPJ, CPF, celular, email, chave aleatória ou código copia e cola quando a forma de pagamento é Pix, ou inclui a chave na planilha de lançamentos. Ao selecionar o fornecedor, o campo não vem preenchido. O caminho fica em **Finanças > Contas a Pagar**.

## Importante
- A chave Pix só aparece com **Forma Pagamento** em **Pix** e a opção **Chave ou código copia e cola**. A opção **Conta bancária** substitui a chave pelos campos **Banco**, **Tipo da conta**, **Agência**, **Conta e dígito** e **CPF/CNPJ**.
- Uma chave já digitada não é substituída ao selecionar o fornecedor.

## Instruções
### Pela tela

1. Acesse **Finanças > Contas a Pagar**.
2. Clique em **Incluir conta a pagar**.
3. Selecione o **Fornecedor** na aba **Dados da conta**. Esse campo não é obrigatório.
4. Escolha **Pix** em **Forma Pagamento**. Esse campo não é obrigatório.
5. Selecione **Chave ou código copia e cola**.
6. Preencha **Chave PIX** com CNPJ, CPF, celular, email, chave aleatória ou código copia e cola. Esse campo não é obrigatório.

   ![Aba Dados da conta com a forma de pagamento Pix](screenshots/41.png)

7. Clique em **Salvar**. A conta é gravada com a chave Pix informada na própria conta.

### Por planilha

1. Acesse **Finanças > Contas a Pagar**.
2. Clique em **Mais ações**.

   ![Menu Mais ações com Importar lançamentos de uma planilha](screenshots/42.png)

3. Clique em **Importar lançamentos de uma planilha**.
4. Confira a planilha de exemplo no **Importador de contas a pagar**. As colunas são:

   - **ID**
   - **Fornecedor**
   - **Data Emissão**
   - **Data Vencimento**
   - **Data Liquidação**
   - **Valor documento**
   - **Saldo**
   - **Situação**
   - **Número documento**
   - **Categoria**
   - **Histórico**
   - **Pago**
   - **Competencia**
   - **Forma Pagamento**
   - **Chave PIX/Código boleto**

   ![Planilha de exemplo no importador de contas a pagar](screenshots/43.png)

   ![Colunas da planilha de exemplo com Chave PIX/Código boleto](screenshots/44.png)

5. Clique em **Prosseguir com a importação**.
6. Carregue um arquivo Excel (.xls ou.xlsx) ou texto (.csv) na tela **Carregar arquivo**, compatível com o layout do ERP e de até 2Mb. Acesse o link **layout** para conferir o layout. A forma de pagamento e a chave Pix entram pelas colunas **Forma Pagamento** e **Chave PIX/Código boleto**.

   ![Tela Carregar arquivo com avisos de formato, layout e limite de 2Mb](screenshots/45.png)

## Informações adicionais
### O cadastro rápido do contato não guarda a chave Pix

O lápis ao lado do **Fornecedor** abre o **Cadastro rápido**. Não há campo de chave Pix nesse cadastro.

![Cadastro rápido do contato sem campo de chave Pix](screenshots/39.png)
