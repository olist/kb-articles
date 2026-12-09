# Como integrar e usar Correios

No ERP da Olist, você cadastra os Correios como forma de envio para informar as credenciais do portal Meu Correios, as regras de impressão, cotação e rastreio e, quando houver contrato, os dados de postagem. Com a forma configurada, você define se a DANFE ou a etiqueta de envio é impressa ao finalizar a embalagem ou a expedição e se os rastreios são atualizados de forma automática.

O cadastro fica em **Configurações > Configurações ERP > Vendas > Formas de envio**, no grupo **Expedição e Logística**.

## Pré-requisitos
- Tenha o usuário e a senha do portal Meu Correios.
- Se a forma usa contrato, tenha o cartão de postagem, a unidade de postagem, a diretoria regional, o código administrativo, o número e o ano do contrato.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- A tela não marca campos como obrigatórios.
- O **Prazo de postagem (Envio convencional)** segue o máximo definido pelos Correios: até 90 dias.
- Com **Utiliza Declaração de Conteúdo Eletrônica (DC-e)** em **Sim**, expedições sem nota fiscal exigem emissão de DC-e via Correios.
- **Utilizar as dimensões mínimas** vale apenas para cotações feitas pelas APIs de frete.
- **Buscar formas de frete** consulta a API dos Correios. Sem autenticação, a tela mostra Problema ao obter formas de frete. Não autenticado para acessar API dos Correios.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Formas de envio**, no grupo **Expedição e Logística**.
2. Clique em **Incluir forma de envio**.

   ![Lista Formas de envio com Incluir forma de envio](screenshots/1.png)

3. Em **Tipo logística**, selecione **Correios**.
4. Preencha **Descrição da forma de envio**. Se quiser, informe também **URL rastreamento**.
5. Em **Imprimir automaticamente ao finalizar embalagem** e em **Imprimir automaticamente ao finalizar expedição**, escolha **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
6. Em **Configurações de autenticação**, informe **Usuário do portal Meu Correios** e **Senha de acesso a API**.
7. Clique em **Testar credenciais**.
8. Em **Possui contrato**, selecione **Sim** ou **Não**. Com **Sim**, preencha **Número do cartão de postagem**, **Unidade de postagem**, **Diretoria regional (DR)**, **Código administrativo**, **Número do contrato**, **Ano do contrato** e **Nome do cliente**. **Nome do cliente** é usado apenas na impressão da chancela.

   ![Formulário dos Correios com autenticação, postagem e contrato](screenshots/2.png)

9. Ajuste **Habilitar atualização automática de rastreios** para **Não** ou **Sim**.
10. Defina **Utiliza Declaração de Conteúdo Eletrônica (DC-e)**, **Transportador** e **Utilizar outro CNPJ**. Com **Utilizar outro CNPJ** habilitado, outro CNPJ é usado na autenticação.
11. Em **Utilizar as dimensões mínimas**, escolha **Não** ou **Sim**.
12. Em **Para pedidos com valor declarado inferior ao mínimo dos Correios (R$ 25,63)**, escolha **Não utilizar valor declarado** ou marque o valor declarado como o mínimo de R$ 25,63.
13. Em **Para pedidos Mini Envios com valor declarado inferior a R$ 12,82**, escolha **Não utilizar valor declarado para forma de frete Mini Envios** ou marque o mínimo dessa forma de frete.
14. Informe **Prazo de postagem (Envio convencional)**, de até 90 dias.
15. Em **Gateway logístico**, selecione um gateway já configurado na conta ou deixe **Não possui**.
16. Clique em **Buscar formas de frete** para consultar as formas de frete na API dos Correios.
17. Clique em **Salvar**. A forma de envio Correios fica gravada com as credenciais, os dados de contrato e as regras de postagem, cotação e rastreio.

## Resultado
A lista **Formas de envio** passa a mostrar a forma cadastrada, com a descrição, o tipo de logística e o gateway.

## Informações adicionais
### A lista permite pesquisar e filtrar

Você pode pesquisar as formas de envio e filtrar as habilitadas.

### O menu da forma cadastrada oferece outras ações

Na linha da forma já cadastrada, o menu oferece **Desabilitar**, **Habilitar** e **Mapear formas de frete com plataformas de e-commerce**.

### Preferências não substituem as credenciais

Em **Preferências**, você define a forma de envio padrão, a transportadora padrão e os padrões de devolução. Isso não substitui as credenciais dos Correios.
