# Como integrar e usar Jadlog

Em **Formas de envio**, no ERP da Olist, você cadastra a Jadlog com o token e os dados de contrato e coleta. Com a forma salva, você pode cotar, imprimir etiqueta e rastrear, além de definir o remetente das etiquetas e os dados de rastreamento.

O cadastro fica em **Configurações > Configurações ERP > Vendas > Expedição e Logística > Formas de envio**.

## Pré-requisitos
- Tenha a chave de acesso à API da Jadlog (token). Quando a operação usar, tenha também o número do contrato, o número da conta corrente e o código da unidade de origem.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Nenhum campo do cadastro da Jadlog, do endereço do remetente ou do rastreamento é obrigatório.
- Preencha **Código da unidade de origem** só quando as postagens saem sempre da mesma unidade.
- Preencha o endereço do remetente só quando ele for diferente do endereço da empresa.

## Instruções
### Cadastrar a Jadlog

1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Formas de envio**.
2. Clique em **Incluir forma de envio**.
3. Em **Tipo logística**, selecione **Jadlog**.
4. Preencha **Descrição**.
5. Preencha **Token** com a chave de acesso à API da Jadlog.
6. Informe o **Transportador**.
7. Em **Tipo do seguro**, escolha **Normal** ou **Apólice**.
8. Em **Tipo da solicitação**, escolha **Solicitação eletrônica (aguardando remessa física)** ou **Solicitação de coleta no remetente**.
9. Se a coleta tiver valor fixo, preencha **Valor fixo de coleta**.
10. Preencha **Número do contrato** e **Número da conta corrente** quando esses dados fizerem parte do contrato.
11. Preencha **Código da unidade de origem** só se as postagens saem sempre da mesma unidade.
12. Ajuste **Modelo Etiqueta** e **Agrupar**.
13. No rastreio automático, escolha **Não** ou **Sim**. A opção de habilitar a atualização automática de rastreios só fica disponível se a empresa tiver a atualização de status de envio da venda.
14. Clique em **testar credenciais** para conferir os dados, ou em **buscar formas de frete** para buscar as formas de frete, se precisar dessas ações antes de gravar.
15. Clique em **salvar**. A forma fica pronta para cotar, imprimir etiqueta e rastrear.

### Definir o endereço do remetente

1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Formas de envio**.
2. Clique em **Editar endereço do remetente**.
3. Preencha **CEP**, **Município**, **UF**, **Endereço**, **Bairro**, **Número** e **Complemento** somente se o endereço for diferente do endereço da empresa.
4. Em **UF**, selecione a sigla.
5. Clique em **salvar**.

### Informar os dados de rastreamento

1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Formas de envio**.
2. Clique em **Editar usuário de rastreamento**.
3. Preencha **Usuário** e **Senha**.
4. Clique em **salvar**. O endereço para informar no painel do parceiro logístico e habilitar as atualizações automáticas de rastreio fica disponível depois de salvar.

### Definir a Jadlog como forma padrão

1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Formas de envio**.
2. Clique em **Preferências**.
3. Em **Forma de envio padrão**, selecione **Jadlog**.
4. Ajuste, se precisar, **Transportadora padrão**, **Forma de envio padrão (Devoluções)** e **Forma de Frete padrão (Devoluções)**. **Forma de Frete padrão (Devoluções)** pode ficar em **Não definida**.

## Informações adicionais
### A Jadlog pode já estar ligada a um gateway ou à Frenet

- Formas do tipo **Gateway logístico**, como Jadlog associado a Melhor Envio e Jadlog by SmartEnvios, não pedem token neste formulário.
- A Jadlog também pode aparecer com tipo **Customizado** e indicação Frenet, sem os campos de credencial direta da transportadora.
