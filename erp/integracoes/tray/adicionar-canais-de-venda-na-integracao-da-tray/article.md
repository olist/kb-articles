# Adicionar canais de venda na integração da Tray

Os canais de venda distinguem a origem dos pedidos quando a integração com a Tray sincroniza mais de um canal no ERP da Olist.

Na integração já instalada, você vincula o canal e informa código, categoria financeira, intermediador e comissão.

## Pré-requisitos
- Integração com a Tray já instalada.

## Instruções
1. Acesse **Início > Integrações**.
2. No card da integração Tray, clique em **gerenciar**.
3. Abra a aba **Canais de Venda**.

   ![Início da tela Adicionar canais de venda, com cards e a ação adicionar](screenshots/38.png)

4. Clique em **adicionar** no card do canal. A lista inclui **Sem canal de venda** e **Outro**.

   ![Final de Canais de Venda, com Sem canal de venda e Outro](screenshots/39.png)

5. No painel **Adicionar canal de venda**, preencha o que precisar. Nenhum campo é obrigatório.

#### Identificação do canal

- **Código do canal de venda no e-commerce**
- **Categoria financeira padrão dos pedidos**: uma categoria financeira já cadastrada na conta
- **Intermediador**

#### Comissão

- **Integrador cobra taxa para este canal de venda**
- **Taxa (%)**: valor com vírgula decimal
- **Valor mínimo comissão (R$)**: valor com vírgula decimal
- **Valor unitário mínimo (R$)**: valor com vírgula decimal
- **Valor adicional mínimo (R$)**: valor com vírgula decimal
- **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**

![Painel Adicionar canal de venda preenchido, ainda sem salvar](screenshots/41.png)

6. Clique em **salvar**.
