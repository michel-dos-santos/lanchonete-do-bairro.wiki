# Rodando a aplicação com Kubernetes Local
_A partir da raiz do projeto de infra seguir o passos abaixo:_

## Pré-requisito
- Ter o kubernetes e o docker instalado na maquina
- Ter o minikube instalado na maquina
- Ter uma credencial AWS com permissão para o cognito
- Ter um userpool e um app client para usar como provider de autenticação

## Iniciando o minikube
- Rodar o comando ```minikube start``` e aguardar a sua inicialização

## Criando a infra VPC - Cognito - ApiGateway
1 - Executar o seguinte comando:
Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 3 - Criar VPC. Aguarde até que o script reconheça que sua stack foi criada com sucesso na AWS.

2 - Executar:
Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 7 - Criar Cognito. Aguarde até que o script reconheça que sua stack foi criada com sucesso na AWS.

3 - Executar:
Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 9 - Criar API Gateway. Aguarde até que o script reconheça que sua stack foi criada com sucesso na AWS.

4 - A partir do UserPool e APP Client criado atualizar/criar as variaveis de ambiente no .env na raiz do projeto ```AWS_ACCESS_KEY, AWS_ACCESS_SECRET, AWS_REGION, AWS_COGNITO_CLIENT_ID e AWS_COGNITO_USER_POOL_ID```

## Configurando as credenciais sensíveis
1 - Entrar na pasta src/k8s do projeto de infra e criar o arquivo de variáveis .env

2 - Acrescentar as variáveis abaixo, porém com os seus dados de conexão
  ```
  AWS_ACCESS_KEY=AAAABBBBCCCCDDDDEEEE
  AWS_ACCESS_SECRET=AS56DF44lkjdkj54kKLJAJ54DKSDJLDJ12SFasdhJ3541
  AWS_REGION=us-east-1
  AWS_COGNITO_CLIENT_ID=4adfaDSFfsd564aeas5d4f6a55sad
  AWS_COGNITO_USER_POOL_ID=us-east-1_a32s1d6f541
  DB_URL=jdbc:postgresql://host.minikube.internal:5432/postgres?currentSchema=public
  DB_USER=postgres
  DB_PASSWORD=postgres
  ```

## Criando Secret, PV, PVC, Deployment, POD, SVC
- A partir da pasta raiz do projeto de infra rodar o seguinte comando para a criação da infra e serviços necessários para rodar o projeto ```kubectl create secret generic dynamic-secrets --from-env-file=src/k8s/.env && kubectl apply -f src/k8s```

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