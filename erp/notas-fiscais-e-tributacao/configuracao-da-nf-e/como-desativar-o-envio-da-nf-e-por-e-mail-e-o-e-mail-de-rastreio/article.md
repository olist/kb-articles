# Como desativar o envio da NF-e por e-mail e o e-mail de rastreio

No ERP da Olist, você desliga dois envios que não ficam na mesma tela. O email com o código de rastreio é controlado em **Configurações da expedição**, pela opção **Enviar código de rastreio por e-mail ao concluir a expedição**. O envio da DANFE por email, com PDF em anexo e DANFE no corpo da mensagem, é ajustado em **Configurações do envio de documentos**.

A **Configuração da nota fiscal eletrônica** não desativa esses envios. O único campo de email nessa tela é **E-mail padrão como cópia para o envio das notas fiscais**.

## Importante
- Em **Compartilhamento por e-mail**, as opções são **Enviar apenas link do documento** e **Enviar link e PDF em anexo**. Não há opção de não enviar email.
- A seção **Envio de e-mail de entrega** não tem controle para desligar esse email. Ela mostra apenas **Assunto padrão** e **Mensagem padrão**.
- **Enviar automaticamente o XML para transportadora quando concluir a expedição** é independente do email de rastreio. O XML vai para o email configurado para envio de NFe no cadastro do contato da transportadora.

## Instruções
### Desativar o email de rastreio

1. No rodapé do ERP, clique em **Configurações** e abra **Configurações ERP**.
2. Abra a aba **Vendas**.
3. Em **Expedição e Logística**, clique em **Configurações da expedição**.

   ![Lista da aba Vendas com Configurações da expedição](screenshots/11.png)

4. Localize **Enviar código de rastreio por e-mail ao concluir a expedição** e deixe a opção desmarcada. Na seção **Envio de e-mail do código de rastreio**, **Assunto padrão** e **Mensagem padrão** podem permanecer. O link **Exibir variáveis disponíveis** só mostra as variáveis do texto. Não é preciso apagar o assunto nem a mensagem para desligar o envio.

   ![Opção de enviar código de rastreio por email desmarcada](screenshots/14.png)

5. Clique em **Salvar** no fim da tela. A opção de enviar o código de rastreio por email ao concluir a expedição fica desmarcada.

### Desativar o envio da DANFE por email

1. No rodapé do ERP, clique em **Configurações** e abra **Configurações ERP**.
2. Abra a aba **Vendas**.
3. Clique em **Configurações do envio de documentos**.
4. Na seção da DANFE, desmarque **Enviar PDF em anexo no envio de e-mails**, se estiver marcado.
5. Desmarque **Enviar DANFE no corpo dos e-mails**, se estiver marcado.

   ![Envio do PDF e da DANFE no corpo dos emails desmarcados](screenshots/13.png)

6. Clique em **Salvar** no fim da tela. **Enviar PDF em anexo no envio de e-mails** e **Enviar DANFE no corpo dos e-mails** ficam desmarcados. O **Compartilhamento por e-mail** continua com **Enviar apenas link do documento** ou **Enviar link e PDF em anexo**.

## Resultado
Em **Configurações da expedição**, **Enviar código de rastreio por e-mail ao concluir a expedição** aparece desmarcada. Em **Configurações do envio de documentos**, **Enviar PDF em anexo no envio de e-mails** e **Enviar DANFE no corpo dos e-mails** aparecem desmarcados.
