# Cadastrar taxas de cartão em mais parcelas e a bandeira Banricompras

No gateway do tipo **Outro**, você marca as bandeiras de cartão atendidas no ERP da Olist, inclusive **Banricompras**, e informa a taxa de cada parcela. Ao marcar a bandeira, o ERP cria as condições de cartão de crédito de 1x a 12x. Parcelas acima de 12x, até 24x, você inclui em **Adicionar condição comercial**, com a taxa percentual, antes de confirmar o cadastro.

Você também define a partir de qual parcela, da 1ª à 24ª, as taxas são repassadas ao cliente. O cadastro fica em **Configurações > Configurações ERP > Finanças**, pela forma **Cartão de crédito** ou em **Cadastro de gateways**.

## Importante
- Bandeiras, repasse e condições comerciais só aparecem com **Gateway** em **Outro**.
- Marque a bandeira em **Bandeiras atendidas** antes de incluir a condição. **Bandeira** lista só as bandeiras já marcadas, e **Adicionar condição comercial** aparece depois dessa marcação.
- As linhas criadas ao marcar a bandeira vão de 1x a 12x. Em **Adicionar condição comercial**, **Nº de parcelas** vai de 2x a 24x. Use essa inclusão para parcelas de 13x a 24x.
- Nenhum campo deste cadastro é obrigatório.
- Neste momento, o repasse de taxas é exclusivo para o PDV da Olist.

## Instruções
### Pela forma Cartão de crédito

#### Marcar Banricompras

1. Acesse **Configurações > Configurações ERP > Finanças > Formas de recebimento**.
2. Abra a forma **Cartão de crédito**.
3. Clique em **Adicionar gateway**.
4. Em **Gateway**, selecione **Outro**.
5. Em **Bandeiras atendidas**, marque **Banricompras**.

   ![Lista de bandeiras atendidas com Banricompras marcada](screenshots/3.png)

6. Confira, na tabela **Condições comerciais**, as linhas de **Cartão de crédito** Banricompras de 1x a 12x, com o prazo em dias.

   ![Condições comerciais de Banricompras de 1x a 12x](screenshots/2.png)

#### Incluir a taxa da parcela

7. Clique em **Adicionar condição comercial**.
8. Em **Forma de pagamento**, selecione **Cartão de crédito**.
9. Em **Bandeira**, selecione **Banricompras**.
10. Em **Nº de parcelas**, selecione uma opção de 2x a 24x. A lista abre em 13x.
11. Em **Taxa**, informe o percentual com vírgula, por exemplo 2,49.

   ![Condição comercial com Banricompras, 24x e taxa 2,49](screenshots/1.png)

12. Clique em **adicionar**.
13. Clique em **Salvar** para concluir o cadastro.

### Pelo cadastro de gateways

#### Marcar Banricompras

1. Acesse **Configurações > Configurações ERP > Finanças > Cadastro de gateways**.
2. Clique em **Incluir gateway**.
3. Em **Gateway**, selecione **Outro**.
4. Preencha **Descrição do gateway** se quiser identificar o registro.
5. Confira a **Situação**, que já vem em **Habilitado**.
6. Em **Bandeiras atendidas**, marque **Banricompras** e feche a lista.
7. Confira **Bandeira padrão**, que passa a oferecer **Selecione** e a bandeira marcada.
8. Confira as linhas de **Cartão de crédito** Banricompras de 1x a 12x, com o prazo em dias.

#### Incluir a taxa da parcela

9. Clique em **Adicionar condição comercial**.
10. Em **Forma de pagamento**, mantenha **Cartão de crédito**.
11. Em **Bandeira**, selecione **Banricompras**.
12. Em **Nº de parcelas**, selecione uma opção de 2x a 24x. A lista abre em 13x.
13. Em **Taxa**, informe o percentual com vírgula, por exemplo 2,49.
14. Clique em **adicionar**.
15. Clique em **Salvar** para concluir o cadastro.

## Informações adicionais
### Bandeiras atendidas

Em **Bandeiras atendidas**, as opções são Visa, Mastercard, American Express, Dinners Club, Elo, Hipercard, BNDES, Banricompras e Outro.

### Repasse das taxas

Em **Repassar taxas para o cliente**, você define se as taxas são repassadas ao cliente. Em **Repassar taxas a partir da**, escolha a partir de qual parcela, da 1ª à 24ª. O campo vem em **2ª parcela**.

### Bandeira padrão

Depois de marcar a bandeira, **Bandeira padrão** oferece **Selecione** e a bandeira marcada.
