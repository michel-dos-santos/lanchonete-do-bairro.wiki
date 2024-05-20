# Tecnologias e Frameworks utilizados
- Linguagem JAVA versão 11
- Banco de dados Postgres
- Spring boot e cloud
- OpenAPI para documentação das APIs
- OpenFeign para integração com APIs externas
- Docker
- Minikube
- Kubernetes
- Spring Actuator para extração e geração de métricas da aplicação e ambiente
- k6 (stress test)
- Prometheus para consolidar e indexar as métricas usado para monitoramento e alertar eventos
- Grafana para montar os dashboards das métricas da aplicação

# Modelo de Arquitetura
- SOLID (Single Responsibility Principle, Open Closed Principle, Liskov Substitution Principle, Interface Segregation Principle e Dependency Inversion Principle)
- OOP (Programação Orientada a Objetos)
- DTO (Data Transfer Object)
- Microserviço
- Ports and Adapters Architecture (Arquitetura usada no início do projeto)
  - Conhecida como Arquitetura Hexagonal ou arquitetura de portas e adaptadores, tem como objetivo tornar todos os componentes do software fracamente acoplados, tornando de fácil substituição e facilitando na automação de teste. Com essa abordagem, podemos trocar facilmente as diferentes camadas do aplicativo. A ideia da Arquitetura Hexagonal é colocar entradas e saídas nas bordas de nosso design. A lógica de negócios não deve depender de expormos uma API REST e não deve depender de onde obtemos os dados.

![arquitetura-hexagonal.drawio.svg](assets/arquitetura-hexagonal.drawio.svg)

- Clean Architecture (Arquitetura usada atualmente)
  - Conhecida como Arquitetura Limpa, ela tenta fornecer uma metodologia a ser usada na codificação, a fim de facilitar o desenvolvimento códigos, permitir uma melhor manutenção, atualização e menos dependências. Um objetivo importante da Clean Architecture é fornecer aos desenvolvedores uma maneira de organizar o código de forma que encapsule a lógica de negócios, mas mantenha-o separado do mecanismo de entrega
  - Premissas deste padrão de arquitetura:
    - Independência de framework
    - Independência de Interface de usuário
    - Independência de banco de dados
    - Independência de agentes externos
    - Testabilidade
![clean-architecture.png](assets/images/clean-architecture.png)

# DDD
## Dicionário de linguagem Ubíqua

|Termo|Significado|
|---|---|
|Cliente|A pessoa que faz o pedido na lanchonete|
|Atendente|A pessoa que anota e direciona o pedido do cliente par a cozinha|
|Produto|Item comercializado pela lanchonete, podendo ser classificado pelas categorias|
|Categoria|Categoria de produto, que pode ser: lanche, acompanhamento, bebida ou sobremesa|
|Pedido|Contém os produtos que o cliente deseja comprar|
|Cozinha|Local em que os itens do pedido serão preparados|
|Combo|Combinado que o cliente pode comprar composto por Lanche, Acompanhemento, Bebida e Sobremesa|
|Lanche|Produto normalmente composto por pão, queijo, proteína, vegetais, molhos ou outros ingredientes|
|Acompanhamento|Produto que geralmente acompanha o lanche e que pode ser consumido anteriormente ou junto com o mesmo, como batata frita, anéis de cebola, nuggets, etc|
|Bebida|Produto para beber como suco, água, cerveja, refrigerante|
|Sobremesa|Produto doce, geralmente consumido após o lanche, como tortas, brownies, sundae, etc|
|Opcional|Itens que podem ser adicionados ou removidos nos produtos adicionados ao pedido, faz parte da personalização. Por exemplo: Bacon extra no lanche, batata com cheddar, bebida sem gelo, lanche sem molho. Podem ter custo ou não|
|Status|Indica qual estágio da preparação o pedido se encontra, como, "Recebido", "Em preparação", "Pronto" e "Finalizado".|
|Notifica|Envio de atualização da preparação a cada mudança de status, para o cliente.|
|Fila de preparação|A ordem em que os pedidos são processados na cozinha, normalmente seguindo uma ordem de chegada.|

## Mapeamento de domínios
* **Domínio** - Venda de lanches, bebidas, acompanhamentos e sobremesas

|Subdomínio|Descrição|
|---|---|
|Principal|Lanches artesanais com tempero especial|
|Genérico|Sistema de Pagamento|
|Suporte|Acompanhamento do pedido; Gerenciamento dos clientes; Gerenciamento dos produtos; Gerenciamento das categorias|

## Diagramas
[![Alternative Text](assets/ddd/context-map.drawio.svg)](assets/ddd/context-map.drawio.svg)
[![Alternative Text](assets/ddd/bounded-context.drawio.svg)](assets/ddd/bounded-context.drawio.svg)
[![Alternative Text](assets/ddd/domain-storytelling.drawio.svg)](assets/ddd/domain-storytelling.drawio.svg)
[![Alternative Text](assets/ddd/event-storming.drawio.svg)](assets/ddd/event-storming.drawio.svg)
[![Alternative Text](assets/microservices.drawio.svg)](assets/microservices.drawio.svg)
[![Alternative Text](assets/arquitetura-kubernetes.drawio.svg)](assets/arquitetura-kubernetes.drawio.svg)
[![Alternative Text](assets/diagram-database.drawio.svg)](assets/diagram-database.drawio.svg)
[![Alternative Text](assets/pipeline.drawio.svg)](assets/pipeline.drawio.svg)