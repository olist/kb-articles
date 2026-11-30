# Cadastrar taxas de cartão em mais parcelas e a bandeira Banricompras

No ERP da Olist, o gateway é o intermediário entre a operadora de cartões e a empresa. No cadastro do gateway, você define as bandeiras aceitas e a taxa de cada parcela, ao vincular ou editar um gateway na forma **Cartão de crédito** ou ao incluir um gateway em **Cadastro de gateways**.

A tela gera e aceita parcelas somente até 12x e oferece oito bandeiras fixas. Não há parcela de 13x a 24x nem a bandeira Banricompras.

## Importante
- Não há campo para digitar o nome de uma bandeira. **Outro** é uma opção fixa, não um nome livre.
- Em **Adicionar condição comercial**, **Nº de parcelas** oferece somente de 2x a 12x, e **Bandeira** lista somente as bandeiras já marcadas em **Bandeiras atendidas**. A linha de 1x já vem na tabela.
- **Repassar taxas a partir da** oferece somente da 1ª à 12ª parcela. O repasse de taxas, neste momento, é exclusivo para o PDV da Olist.

## Instruções
### Pela forma Cartão de crédito

1. Acesse **Configurações > Configurações ERP > Finanças > Formas de recebimento**.

   ![Lista de formas de recebimento](screenshots/23.png)

2. Abra **Cartão de crédito**.

   ![Tela Cartão de crédito com gateways habilitados](screenshots/24.png)

3. Clique em **Adicionar gateway** ou em **Editar** no gateway já vinculado.
4. Selecione o **Gateway** e informe a **Descrição**.
5. Marque as bandeiras desejadas. As opções são **Visa**, **Mastercard**, **American Express**, **Dinners Club**, **Elo**, **Hipercard**, **BNDES** e **Outro**.
6. Confira as linhas de **Cartão de crédito** de 1x a 12x.
7. Clique em **Adicionar condição comercial**.
8. Confira **Nº de parcelas** e **Bandeira**. As parcelas vão de 2x a 12x, e **Bandeira** lista somente as bandeiras já marcadas. Não há como cadastrar 13x a 24x nem a bandeira Banricompras.

### Pelo cadastro de gateways

1. Acesse **Configurações > Configurações ERP > Finanças > Cadastro de gateways**.

   ![Menu da linha em Cadastro de gateways com apenas Inativar gateway e Excluir gate](screenshots/22.png)
2. Clique em **Incluir gateway**.
3. Selecione o **Gateway** e informe a **Descrição do gateway**.

   ![Formulário Incluir gateway com operadora e descrição](screenshots/18.png)

4. Abra **Bandeiras atendidas**.

   ![Bandeiras atendidas com as opções fixas da tela](screenshots/19.png)

5. Confira as opções: **Selecionar todas**, **Visa**, **Mastercard**, **American Express**, **Dinners Club**, **Elo**, **Hipercard**, **BNDES** e **Outro**.
6. Marque as bandeiras desejadas. A tabela gera **Cartão de crédito** dessa bandeira de 1x a 12x, sem linhas de 13x a 24x.

   ![Tabela de condições de cartão de crédito até 12x](screenshots/20.png)

7. Clique em **Adicionar condição comercial**.
8. Confira **Nº de parcelas** e **Bandeira**. As parcelas vão de 2x a 12x, e **Bandeira** lista somente as bandeiras já marcadas. Não há como cadastrar 13x a 24x nem a bandeira Banricompras.

   ![Adicionar condição comercial com parcelas até 12x](screenshots/21.png)

## Resultado
Na tabela de condições do gateway, **Cartão de crédito** da bandeira marcada aparece de 1x a 12x. A bandeira Banricompras não aparece em **Bandeiras atendidas**.

## Informações adicionais
### Bandeira padrão lista a bandeira marcada

Ao marcar uma bandeira em **Bandeiras atendidas**, **Bandeira padrão** passa a oferecer essa bandeira.
