# Configurar o frete adicional por faixa de peso na integração da Nuvemshop

Na integração da Nuvemshop com o ERP da Olist, você define o frete adicional do canal por faixa de peso. Assim, o valor de frete pode mudar conforme o peso do anúncio.

## Pré-requisitos
- A integração da Nuvemshop já precisa estar em **Início > Integrações**, para abrir **gerenciar**.

## Importante
- O modal **Regra de preço e peso** abre em **Valor fixo**. Selecione **Por faixa de peso** para configurar o frete por peso.
- Em **Forma para aplicar os valores adicionais**, **Base simples** aplica o percentual sobre o preço do produto mais o frete. **Base por dentro** inclui o percentual na base, e os adicionais ficam maiores.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **gerenciar** no card da integração Nuvemshop.
3. Acesse **Produtos > Preços**.
4. Em **Regra de utilização de preços para o e-commerce**, selecione **Conforme regras de preço**.

   ![Preços com a opção Conforme regras de preço](screenshots/51.png)

5. Se quiser, informe **Percentual de acréscimo ou desconto** com vírgula decimal. O campo não é obrigatório.
6. Selecione **Forma para aplicar os valores adicionais**. O campo não é obrigatório.
7. Clique em **Adicionar regra de preço e pesos**.
8. Selecione **Por faixa de peso**.
9. Se quiser limitar o preço do anúncio, marque **Definir um limite de preço máximo** e informe **Para anúncios com preço até** em reais, com vírgula decimal. O campo não é obrigatório.
10. Clique em **adicionar nova regra**.
11. Informe **De** e **Até** em kg, com vírgula decimal, e **Valor do frete** em reais, com vírgula decimal. Os campos não são obrigatórios.

   ![Faixa de peso e valor do frete no modal](screenshots/60.png)

12. Clique em **salvar** para gravar a regra de frete por faixa de peso na integração.

## Informações adicionais
- O teto de adicional ou frete exibido na tela é recalculado conforme os valores informados.
- No mesmo modal, **Valor fixo** define um valor adicional para anúncios até um preço informado.
