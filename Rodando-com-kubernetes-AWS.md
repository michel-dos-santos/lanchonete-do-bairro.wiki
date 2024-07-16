# Rodando a aplicação com Kubernetes AWS
_A partir da raiz do projeto de infra seguir o passos abaixo:_

## Pré-requisito
- Ter o kubernetes, docker e o terraform instalado na maquina

## Criando a stack com o Terraform
- Rodar o comando para criar a infra ```terraform apply``` a partir da pasta do terraform no projeto de infra

## Setando o kube config
- Rodar o comando abaixo para adicionar o novo contexto: ```aws eks --region us-east-1 update-kubeconfig --name lanchonete-do-bairro-eks-cluster```

## Verificando os contextos que estão configurados na sua maquina
```kubectl config get-contexts```

## Criando o config map
- Crie um yaml com o nome ```aws-auth-cm.yaml``` e com o seguinte conteúdo:
  ```
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: aws-auth
      namespace: kube-system
    data:
      mapRoles: |
        - rolearn: arn:aws:iam::651545159288:role/eks-cluster-role-lanchonete-do-bairro
          username: arn:aws:sts::651545159288:assumed-role/eks-cluster-role-lanchonete-do-bairro
          groups:
            - system:bootstrappers
            - system:nodes
      mapUsers: |
        - userarn: arn:aws:iam::651545159288:root
          groups:
          - system:masters
        - userarn: arn:aws:iam::651545159288:user/user-app-lanchonete-do-bairro
          username: user-app-lanchonete-do-bairro
          groups:
          - system:masters
    ```
- Execute o seguinte comando para criar: ```kubectl apply -f aws-auth-cm.yaml```

## Configurando as credenciais sensíveis
1 - Na raiz de cada projeto criar o arquivo de variáveis .env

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

## Criando Secret, Deployment, HPA, SVC
- A partir da pasta raiz do projeto rodar o seguinte comando para a criação da infra e serviços necessários para rodar o projeto
  - Catalogo: ```kubectl delete secret dynamic-secrets-catalogo --ignore-not-found && kubectl create secret generic dynamic-secrets-catalogo --from-env-file=.env && kubectl apply -f data/k8s```
  - Clientes: ```kubectl delete secret dynamic-secrets-clientes --ignore-not-found && kubectl create secret generic dynamic-secrets-clientes --from-env-file=.env && kubectl apply -f data/k8s```
  - Pedidos: ```kubectl delete secret dynamic-secrets-pedidos --ignore-not-found && kubectl create secret generic dynamic-secrets-pedidos --from-env-file=.env && kubectl apply -f data/k8s```
  - Pagamentos: ```kubectl delete secret dynamic-secrets-pagamentos --ignore-not-found && kubectl create secret generic dynamic-secrets-pagamentos --from-env-file=.env && kubectl apply -f data/k8s```

## Verificando Secret, PV, PVC, Deployment, POD, SVC se foram criados e inicializados corretamente
- Rodar o seguinte comando ```kubectl get secret,pv,pvc,deployment,pod,svc,hpa``` ou rodar simplesmente ```kubectl get all```

## Recursos criados
![img_2.png](assets/images/manager-stack-aws-3.png)
![img_3.png](assets/images/manager-stack-aws-4.png)
![img_4.png](assets/images/manager-stack-aws-5.png)

## Deletando Secret, Deployment, HPA, SVC
- A partir da pasta raiz do projeto rodar o seguinte comando para a exclusão dos serviços
  - Catalogo: ```kubectl delete secret dynamic-secrets-catalogo --ignore-not-found && kubectl delete -f data/k8s```
  - Clientes: ```kubectl delete secret dynamic-secrets-clientes --ignore-not-found && kubectl delete -f data/k8s```
  - Pedidos: ```kubectl delete secret dynamic-secrets-pedidos --ignore-not-found && kubectl delete -f data/k8s```
  - Pagamentos: ```kubectl delete secret dynamic-secrets-pagamentos --ignore-not-found && kubectl delete -f data/k8s```