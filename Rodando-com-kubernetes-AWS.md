# Rodando a aplicação com Kubernetes AWS
_A partir da raiz do projeto de infra seguir o passos abaixo:_

## Pré-requisito
- Ter o kubernetes e o docker instalado na maquina

## Criando a stack com o CloudFormation
- Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 1 - Criar Stack. Aguarde até que o script reconheça que sua stack foi criada com sucesso na AWS.
- Editar o config map do cluster para que seja exibido no console da AWS, rodar o seguinte comando ```kubectl edit configmap aws-auth -n kube-system```
  - Adicionar abaixo do data o seguinte conteúdo, apenas antes mude ```651545159288``` para o seu account number da AWS:
    ```
    mapUsers: |
        - userarn: arn:aws:iam::651545159288:root
          groups:
          - system:masters
        - userarn: arn:aws:iam::651545159288:user/user-app-lanchonete-do-bairro
          username: user-app-lanchonete-do-bairro
          groups:
          - system:masters
    ```
- Verificando os recursos criados:
![img_2.png](assets/images/manager-stack-aws-3.png)
![img_3.png](assets/images/manager-stack-aws-4.png)
![img_4.png](assets/images/manager-stack-aws-5.png)
- A partir do UserPool e APP Client criado atualizar/criar as variaveis de ambiente no .env na raiz do projeto ```AWS_ACCESS_KEY, AWS_ACCESS_SECRET, AWS_REGION, AWS_COGNITO_CLIENT_ID e AWS_COGNITO_USER_POOL_ID```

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

## Verificando os contextos que estão configurados na sua maquina
  ```kubectl config get-contexts```

## Se precisar mudar o contexto use o seguinte comando
```kubectl config use-context <NAME>```
```
  Exemplo:
  kubectl config use-context minikube
```

## Excluindo a stack com o CloudFormation
_A partir da raiz do projeto de infra seguir o passos abaixo para que toda a infra da aplicação seja exluída:_
- Rodar o comando ```/bin/bash src/cloudformation/manager-stack.sh``` e escolher a opção 2 - Excluir Stack. Aguarde até que o script reconheça que sua stack foi excluída com sucesso na AWS.

_Observação: Em caso de erro ao deletar o VPC delete o loadbalance manualmente via console primeiro._