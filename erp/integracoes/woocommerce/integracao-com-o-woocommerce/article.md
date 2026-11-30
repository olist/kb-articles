# Integração com o WooCommerce

A integração com o WooCommerce liga a loja virtual ao ERP da Olist para importar pedidos e produtos da loja. Na conexão, você informa o nome da integração, a URL da loja, a Consumer Key, o Consumer secret e a versão do WooCommerce.

O formulário mostra como gerar as chaves na loja e deixar os links Restful. A versão escolhida define se o mapeamento de categorias e o webhook de pedidos ficam disponíveis. A integração fica em **Início > Integrações**, no card **WooCommerce**.

## Pré-requisitos
- Ter uma loja WooCommerce compatível com a versão 2.2 ou superior.
- Ter permissão na loja para gerar a API key no perfil.

## Importante
- Para a API REST funcionar, os links da loja precisam ser Restful. Em **Settings > Permalink**, troque para **Day and name**.
- A opção **2.2+** vem selecionada. Com ela, o mapeamento de categorias não é suportado e o webhook de pedidos não é permitido.
- A opção **3.0+** libera o mapeamento de categorias e o webhook de pedidos.
- Nenhum campo da conexão é obrigatório.

## Instruções
1. Na loja, acesse **Users > Your Profile**.
2. Marque **Generate API Key** e clique em **Update Profile**.
3. Copie a Consumer Key e o Consumer secret.
4. Em **Settings > Permalink**, troque para **Day and name**.
5. No ERP, acesse **Início > Integrações**.
6. Em **Adicionar integração**, na categoria **Plataformas de e-commerce**, localize o card **WooCommerce** e clique em **instalar**.
7. Na tela **Integração com WooCommerce**, preencha **Nome da integração no ERP**.
8. Preencha **URL da loja** com a URL de acesso à loja, com protocolo, no formato https://www.minhalojavirtual.com.br.
9. Preencha **Consumer Key** com o valor copiado da loja depois de **Generate API Key**.
10. Preencha **Consumer secret** com o valor copiado junto com a Consumer Key.
11. Em **Versão do WooCommerce**, mantenha **2.2+** ou selecione **3.0+**.

   ![Formulário de conexão preenchido com a versão 2.2+ selecionada](screenshots/9.png)

12. Se precisar, abra **Tutorial para geração de chaves WooCommerce** ou acesse o link **Acesse a ajuda sobre a integração**.
13. Clique em **conectar com WooCommerce** para concluir a autenticação da loja.

## Informações adicionais
### A versão 2.2+ não libera categorias nem webhook de pedidos

- Em **Categorias**, em **Mapeamentos**, a tela mostra o aviso **Versão não suportada** e o texto **A versão selecionada do WooCommerce não suporta o mapeamento de categorias**.
- O webhook de pedidos não é permitido.

### A versão 3.0+ libera categorias e webhook de pedidos

- O mapeamento de categorias fica disponível.
- O webhook de pedidos fica permitido.
