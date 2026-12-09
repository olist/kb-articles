# Mapear as transportadoras da Intelipost

Em **Configurações da Intelipost**, no ERP da Olist, você mapeia as transportadoras do contrato da Intelipost. O mapeamento fica na aba **Transportadoras** e só segue com uma **Chave da API** válida.

## Pré-requisitos
- A empresa precisa ter o módulo Intelipost.
- Tenha a chave da API do contrato. A tela indica obtê-la em **Configurações > Informações da loja** no painel da Intelipost.
- Se **Configurações da Intelipost** não aparecer, peça acesso ao administrador da conta.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Configurações da Intelipost**.

   ![Lista de Vendas em Configurações ERP, seção Expedição e Logística, com Configurações da Intelipost](screenshots/6.png)

2. Em **Dados Gerais**, informe a **Chave da API**.
3. Abra a aba **Transportadoras**. Com uma chave válida, a aba segue para o mapeamento das transportadoras do contrato. Sem a chave preenchida, a tela pede para preencher a **Chave da API** e mostra **Erro ao obter mapeamento das transportadoras**. Com uma chave que não é válida, a tela mostra: Por favor, informe uma chave de API válida para mapear as transportadoras do seu contrato.

   ![Aba Transportadoras com o aviso de chave de API válida](screenshots/8.png)

## Informações adicionais
### O tipo InteliPost em Gateways logísticos é outra tela

Incluir um gateway com o tipo **InteliPost** em **Gateways logísticos** não é a mesma tela de **Configurações da Intelipost**. O mapeamento das transportadoras do contrato fica na aba **Transportadoras** de **Configurações da Intelipost**.
