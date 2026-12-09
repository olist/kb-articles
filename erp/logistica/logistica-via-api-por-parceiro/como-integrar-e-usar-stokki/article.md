# Como integrar e usar Stokki

A Stokki WMS, no ERP da Olist, permite que a equipe da integração opere nesta conta pelas APIs. Você copia as credenciais da conta, envia esses dados à equipe e define como o estoque do ERP entra na integração.

Em **Início > Integrações**, você instala a Stokki WMS, confere o nome da integração e escolhe a atualização de estoque da loja virtual, os depósitos considerados e o lançamento de estoque para saídas.

## Importante
- O **Identificador do integrador** e o **Token** identificam a conta. Copie e envie esses dados só à equipe da integração. Não publique esses valores.
- Depósitos com situação **não habilitado** ficam de fora da integração. O saldo de depósitos de uma empresa conectada que não recebe dados desta empresa também fica de fora, até o envio de dados dessa empresa ser habilitado.
- Com a reserva de estoque habilitada na conta, a tela não recomenda **Automático ao salvar o pedido**, porque essa opção invalida a utilização da reserva.

## Instruções
1. Acesse **Início > Integrações**.
2. No cartão **Stokki WMS** de **Minhas Integrações**, com situação **NÃO INSTALADA**, clique em **gerenciar**. O mesmo assistente abre em **Adicionar integração**, no cartão **Stokki WMS** da categoria **Outra Integração**, pelo link **instalar**.

   ![Cartão Stokki WMS em Minhas Integrações, situação NÃO INSTALADA, com gerenciar](screenshots/1.png)

3. Na aba **Conexão**, confira **Nome da integração no ERP**. O campo não é obrigatório e já vem preenchido com **Stokki WMS**.
4. Em **Credenciais de acesso**, copie **Identificador do integrador** e **Token** pelos botões de copiar. Envie esses dados à equipe da Stokki. Não digite o token. O token é o identificador único da conta no ERP e permite operações nesta conta pelas APIs. A palavra **APIs** é um link.

   ![Aba Conexão com nome da integração, identificador do integrador e token](screenshots/2.png)

5. Se precisar de orientação, clique em **Ficou com alguma dúvida?** e em **Acesse a ajuda sobre a integração**.
6. Abra a aba **Produtos**.
7. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. O campo não é obrigatório. **Enviar saldo disponível** equivale ao saldo físico menos as reservas de estoque.

   ![Aba Produtos com as opções de atualização de estoque e o início da tabela de depósitos](screenshots/3.png)

8. Em **Depósitos considerados nesta integração**, confira os depósitos da conta. A opção **Todos Próprios** corresponde a depósitos de todas as empresas do grupo. Depósitos **não habilitado** não entram na integração.
9. Se a tela avisar que uma empresa conectada não recebe dados desta empresa, habilite o envio de dados dessa empresa para o saldo dos depósitos dela ser considerado.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**. O campo não é obrigatório.
11. Marque **Utilizar estoque de segurança** somente se quiser usar essa regra. A opção não é obrigatória.
12. Clique em **Salvar e avançar**. Esse botão grava a configuração e avança.

## Informações adicionais
### O cartão permanece não instalado até salvar

Enquanto a configuração não é salva, o cartão **Stokki WMS** em **Minhas Integrações** continua **NÃO INSTALADA**.
