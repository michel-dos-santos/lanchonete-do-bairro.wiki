*Todas as APIs estão disponibilizadas na sessão de [artefatos](https://github.com/michel-dos-santos/lanchonete-do-bairro/wiki/Artefatos)*
# Criando as categorias de produtos

*Para que seja possível o cadastro de produtos e consequentemente o cliente conseguir escolher o produto deve ser cadastrado todas as categorias que a lanchonete irá trabalhar. Neste momento será Lanche, Acompanhamento, Bebida e Sobremesa.*

1 - Localize a API Criar Categoria

2 - Como requisito esta API necessita que sejá informada o nome e a descrição da categoria que deseja cadastrar

![img_1.png](assets/images/img_1.png)

3 - Após preenchimento envie a requisição e se estiver tudo certo conforme as validações/regras de negócio a categoria será criada, caso contrario a API retornará o que aconteceu de errado.

4 - Após a criação das categorias execute a API Listar Categorias, caso você criou as 4 categorias o resultado será algo parecido com:

![img.png](assets/images/img.png)

# Criando os produtos que serão vendidos

1 - Localize a API Criar Produto

2 - Como requisito esta API necessita que sejá informada o nome, descrição, imagem, preço unitário e a categoria que o produto pertence

![img_2.png](assets/images/img_2.png)

3 - Após preenchimento envie a requisição e se estiver tudo certo conforme as validações/regras de negócio o produto será criada e vinculado a categoria informada, caso contrario a API retornará o que aconteceu de errado.

4 - Após a criação dos produtos execute a API Listar Produtos pelo identificador da categoria para ver os produtos cadastrados e vinculados a esta categoria, o resultado será algo parecido com:

![img_3.png](assets/images/img_3.png)

# Cadastrando o Cliente

1 - Localize a API Criar Cliente

2 - Como requisito esta API necessita que sejá informada as informações de nome, cpf e email

![img_6.png](assets/images/img_6.png)

3 - Após preenchimento envie a requisição e se estiver tudo certo conforme as validações/regras de negócio o cliente será criado, caso contrario a API retornará o que aconteceu de errado.

4 - Após a criação do pedido execute a API Identificar Cliente conforme a etapa 4

# Identificando o Cliente

1 - Localize a API Identificar Cliente

2 - Como requisito esta API necessita que sejá informada cpf

![img_7.png](assets/images/img_7.png)

3 - Após preenchimento envie a requisição e se estiver tudo certo conforme as validações/regras de negócio o cliente será identificado, caso contrario a API retornará o que aconteceu de errado.

4 - Após a identificação do cliente com sucesso o resultado será algo parecido com:

![img_8.png](assets/images/img_8.png)

# Realizando o pedido

1 - Localize a API Checkout Pedido

2 - Como requisito esta API necessita que sejá informada as informações de cobrança e os itens do pedido, caso o cliente queira se identificar poderá ser preenchido o seu ID

![img_4.png](assets/images/img_4.png)

3 - Após preenchimento envie a requisição e se estiver tudo certo conforme as validações/regras de negócio o pedido será criado com status inicial de Recebido, caso contrario a API retornará o que aconteceu de errado.

4 - Após a realização do pedido execute a API Listar Pedidos com status de Recebido para ver os pedidos realizados e com status Recebido, o resultado será algo parecido com:

![img_5.png](assets/images/img_5.png)