# Rodando a aplicação com Kubernetes

## Pré-requisito
- Ter o kubernetes e o docker instalado na maquina
- Ter o minikube instalado na maquina

## Iniciando o minikube
- Rodar o comando ```minikube start``` e aguardar a sua inicialização

## Criando Secret, PV, PVC, Deployment, POD, SVC
- A partir da pasta raiz do projeto rodar o seguinte comando para a criação da infra e serviços necessários para rodar o projeto ```kubectl apply -f data/k8s```

### Criando os serviços separadamente caso seja necessário
A partir da pasta raiz do projeto rodar os seguintes comandos:
- #### Secret 
  ```kubectl apply -f data/k8s/1.1-secrets.yml```
- #### Persistent Volumes
  ```kubectl apply -f data/k8s/1.2-services-pv.yml```
- #### Persistent Volumes Clain
  ```kubectl apply -f data/k8s/1.3-services-pvc.yml```
- #### Metrics
  ```kubectl apply -f data/k8s/1.4-metrics.yml```
- #### Deployment - DB e N8N
  ```kubectl apply -f data/k8s/2.1-services-deployment.yml```
- #### Service - DB e N8N
  ```kubectl apply -f data/k8s/2.2-services-svc.yml```
- #### Deployment - Adapter Consumer Billing
  ```kubectl apply -f data/k8s/3.1-adapter-consumer-billing-deployment.yml```
- #### Horizontal Pod Autoscaler (HPA) - Adapter Consumer Billing
  ```kubectl apply -f data/k8s/3.2-adapter-consumer-billing-hpa.yml```
- #### Service - Adapter Consumer Billing
  ```kubectl apply -f data/k8s/3.3-adapter-consumer-billing-svc.yml```
- #### Deployment - Adapter Rest API
  ```kubectl apply -f data/k8s/4.1-adapter-rest-deployment.yml```
- #### Horizontal Pod Autoscaler (HPA) - Adapter Rest API
  ```kubectl apply -f data/k8s/3.2-adapter-adapter-rest-hpa.yml```
- #### Service - Adapter Rest API
  ```kubectl apply -f data/k8s/4.3-adapter-rest-svc.yml```

## Verificando Secret, PV, PVC, Deployment, POD, SVC se foram criados e inicializados corretamente
- Rodar o seguinte comando ```kubectl get secret,pv,pvc,deployment,pod,svc,hpa``` ou rodar simplesmente ```kubectl get all```

## Criando o Mock flow payment order com o serviço N8N
- 1 - Verificar o ip onde o kubernetes control plane esta rodando, rodar o comando ``` kubectl cluster-info```
- 2 - Acessar o browser e digitar a seguinte URL ```http://192.168.49.2:31678``` e apertar o enter
- 3 - Preencher com o seu Email, First name, Last name e o um password e clicar no botão Next
  ![n8n_1.png](assets/images/n8n_1.png)
- 4 - Selecionar conforme a seguinte imagem e clicar em Get started
  ![n8n_2.png](assets/images/n8n_2.png)
- 5 - No canto superior direito clicar nos 3 pontinhos (...) e em Import from URL..., usar a seguinte URL para fazer o import ```https://github.com/michel-dos-santos/lanchonete-do-bairro/wiki/assets%2FMock_Flow_Payment.json```
- 6 - Após o importe, no canto superior direito clicar no toggle switch para Ativar o fluxo
- 7 - Caso queira ver as execuções do fluxo poderá clicar no botão superior Executions e todos os detalhes recebidos, tanto em caso de sucesso e falha
  ![n8n_3.png](assets/images/n8n_3.png)

# Obtendo a documentação da api
_Existe duas forma de acessar a documentação das APIs e obter todos os detalhes de schemas, methods, requestBody, responseBody e status:_
- Via request: [http://server:port/context-path/documentation](http://server:port/context-path/documentation)
  - ```server:``` The server name or IP
  - ```port:``` The server port (default 8081)
  - ```context-path:``` The context path of the application (default /api)
  - ![img.png](assets/images/documentation-from-endpoint.png)
- Via UI: [http://server:port/context-path/swagger-ui/index.html](http://server:port/context-path/swagger-ui/index.html)
  - ```server:``` The server name or IP
  - ```port:``` The server port (default 8081)
  - ```context-path:``` The context path of the application (default /api)
  - ![img.png](assets/images/documentation-from-ui.png)

# Rodando a aplicação com Docker

## Pré-requisito
- Ter o maven (caso queira rodar pela IDE) e o docker instalado na maquina

## Executando a aplicação
1 - A aplicação esta usando docker com isso para rodar a aplicação basta ir na pasta raiz e executar o comando ```sudo docker compose up -d``` o mesmo irá executar as seguintes etapas:
- Buildar a aplicação
- Configurar a rede interna
- Vincular as dependências entre os serviços de banco de dados e API
- Baixar todas as imagens necessárias incluindo o Java 11, banco de dados Postgres
- Iniciar a aplicação na porta 8081

2 - Rodar o comando ```sudo docker compose ps``` para verificar se o "State" está UP ou simplesmente chamar o health check que foi disponibilizado na [Collection Insomnia](assets%2FCollection_Insomnia.json)

3 - Executar as APIs

## Parando a aplicação
1 - Entrar na raiz do projeto

2 - Executar o comando para listar todos os containers  ```sudo docker ps```

3 - Executar o comando  ```sudo docker stop <container>```

# Monitorando a aplicação
_Todas as APIs para consultar a saúde/métricas das aplicações/APIs estão disponíveis dentro da collection que pode ser encontrada na seção dos artefatos_

![metrics_1.png](assets/images/metrics_1.png)

## Health Check
- Adapter Rest API: ![metrics_2.png](assets/images/metrics_2.png) 
- Adapter Consumer Billing: ![metrics_3.png](assets/images/metrics_3.png)

## Métricas
_As métricas são baseadas na duração média e quantidade de execução para cada endpoint executado._
_Segue alguns exemplos_
- Duração em segundos para o endpoint que Cria Clientes: ![metrics_4.png](assets/images/metrics_4.png)
- Quantidade de execuções para o endpoint que Cria Clientes: ![metrics_5.png](assets/images/metrics_5.png)
- Quantidade de execuções para o endpoint que Lista Categorias: ![metrics_6.png](assets/images/metrics_6.png)

## Stress Test
_Utilizado o K6 para rodar os testes._

_Parametros utilizados: 2000 VUs (Usuários) com uma duração de 60 segundos_

_Cenários: Health check dos adapters, Lista de Categorias e Monitor de Pedidos_

Para rodar o teste basta entrar na pasta ````/data/stress_test```` a partir do pasta raiz do projeto e rodar os seguintes comandos: ```npm run test```

Após a execução do teste será gerado um html com o consolidado do teste para visualizar basta abrir o arquivo ```summary.html``` localizado na pasta ````/data/stress_test````

![stress_test_summary.html_1.png](assets%2Fimages%2Fstress_test_summary.html_1.png)
![stress_test_summary.html_2.png](assets%2Fimages%2Fstress_test_summary.html_2.png)

## Analisando o log da aplicação via docker
- 1 - Será dicionado futuramente

## Acessando o prometheus
- 1 - Será dicionado futuramente

## Acessando o grafana
- 1 - Será dicionado futuramente

# Cobertura de Teste Unitário
- 1 - Será dicionado futuramente
