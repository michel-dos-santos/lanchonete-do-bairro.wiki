# Rodando a aplicação com Docker
_A partir da raiz do projeto da aplicação seguir o passos abaixo:_

## Pré-requisito
- Ter o maven (caso queira rodar pela IDE) e o docker instalado na maquina
- Ter uma credencial AWS com permissão para o cognito
- Ter um userpool e um app client para usar como provider de autenticação

## Criando a infra VPC - Cognito - ApiGateway
1 - A partir do projeto de infra executar o seguinte comando:
Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 3 - Criar VPC. Aguarde até que o script reconheça que sua stack foi criada com sucesso na AWS.

2 - A partir do projeto de infra executar o seguinte comando:
Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 7 - Criar Cognito. Aguarde até que o script reconheça que sua stack foi criada com sucesso na AWS.

3 - A partir do projeto de infra executar o seguinte comando:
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

## Executando a aplicação
1 - A aplicação esta usando docker com isso para rodar a aplicação basta ir na pasta raiz e executar o comando ```sudo docker compose up -d``` o mesmo irá executar as seguintes etapas:
- Buildar a aplicação
- Configurar a rede interna
- Vincular as dependências entre os serviços de banco de dados e API
- Baixar todas as imagens necessárias incluindo o Java 11, banco de dados Postgres
- Iniciar a aplicação na porta 8081 e 8082

2 - Rodar o comando ```sudo docker compose ps``` para verificar se o "State" está UP ou simplesmente chamar o health check que foi disponibilizado na [Collection Insomnia](assets%2FCollection_Insomnia.json)

3 - Executar as APIs

## Parando a aplicação
1 - Entrar na raiz do projeto

2 - Executar o comando para listar todos os containers  ```sudo docker ps```

3 - Executar o comando  ```sudo docker stop <container>```