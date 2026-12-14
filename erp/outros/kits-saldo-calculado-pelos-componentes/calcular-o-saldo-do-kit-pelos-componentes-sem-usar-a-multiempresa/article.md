# Calcular o saldo do kit pelos componentes sem usar a multiempresa

O saldo do kit é calculado pelo menor saldo dos componentes, sem ativar a multiempresa. Ao vender um componente, o saldo disponível do kit baixa automaticamente.

No ERP da Olist, o formulário do kit e **Configurações do cadastro de produtos** não têm parâmetro de multiempresa para o saldo do kit. A composição fica na aba **Kits**, em **Cadastros > Produtos**, no produto com **Tipo do Produto** **Kit**.

## Importante
- A tela do kit não oferece uma escolha para o saldo ser o menor saldo dos componentes. O cálculo já é o padrão.
- Em **Configurações > Configurações ERP > Configurações do cadastro de produtos**, **Considerar para o cálculo do custo de kits e produtos fabricados** define só a base de custo: **Custo da compra** ou **Custo médio**.

## Informações adicionais
### O estoque continua movimentado nos componentes

Quando **Não desmembrar componentes na nota fiscal** está marcada, o kit vai como um único item nos pedidos e nas notas fiscais. O estoque continua movimentado nos componentes.

### A planilha não traz coluna de saldo

Na planilha de produtos, o kit é identificado com a letra K na coluna **Tipo de Produto**. A composição vai em uma segunda planilha, com identificação do kit, identificação do componente e **Quantidade**, sem coluna de saldo, estoque ou menor saldo dos componentes.
