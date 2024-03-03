# Atualizando a collection com o host do loadbalancer da aplicação
## Para ambiente DEV - AWS
  - Rodar o seguinte comando ```kubectl get svc``` para descobrir o host do loadbalancer dos serviços para atualizar as variáveis de ambiente:
    - rest-api
    - consumer-api
## Para ambiente Local - k8s
  - Rodar o seguinte comando ```kubectl cluster-info``` para descobrir o host do kubernetes control plane
    - rest-api
    - consumer-api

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
