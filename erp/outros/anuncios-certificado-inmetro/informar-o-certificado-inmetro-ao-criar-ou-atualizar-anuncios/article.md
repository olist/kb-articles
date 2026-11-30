# Informar o certificado INMETRO ao criar ou atualizar anúncios

Ao criar ou atualizar um anúncio, você informa o número do certificado INMETRO. Esse número é validado: precisa existir na base do INMETRO, estar ativo e corresponder ao produto e à categoria.

Se a categoria não exige o certificado, a validação é ignorada.

## Pré-requisitos
- O ecommerce informado precisa oferecer anúncios. Sem isso, a tela não abre.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Informações adicionais
- Interface/Tela: criar sim, atualizar sim
- Lote (Planilha): criar sim, atualizar sim
- API V3: criar não, atualizar não
- Lis: criar não, atualizar não

### A validação mostra estas mensagens de erro

- A categoria exige as informações do certificado INMETRO. A mensagem é **This category requires INMETRO certification information.**
- O número do certificado não é válido. A mensagem é **Please provide a valid Inmetro Certification number.**
- O certificado INMETRO não está ativo. A mensagem é **This INMETRO certification is not active. Please provide a valid certification.**
- A categoria não corresponde ao certificado informado. A mensagem é **The category does not match the INMETRO certification provided. Please verify.**
