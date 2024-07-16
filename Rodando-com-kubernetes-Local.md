# Rodando a aplicação com Kubernetes Local
_A partir da raiz de cada projeto seguir o passos abaixo:_

## Pré-requisito
- Ter o kubernetes e o docker instalado na maquina
- Ter o minikube instalado na maquina
- Ter o arquivo de variaveis (.env) na raiz de cada projeto e configurar cada variável existente conforme o docker compose

## Iniciando o minikube
- Rodar o comando ```minikube start``` e aguardar a sua inicialização

## Se precisar mudar o contexto use o seguinte comando
```kubectl config use-context <NAME>```
```
  Exemplo:
  kubectl config use-context minikube
```
## Verificando os contextos que estão configurados na sua maquina
```kubectl config get-contexts```

## Criando Secret, Deployment, HPA, SVC
- A partir da pasta raiz do projeto rodar o seguinte comando para a criação da infra e serviços necessários para rodar o projeto
  - Catalogo: ```kubectl delete secret dynamic-secrets-catalogo --ignore-not-found && kubectl create secret generic dynamic-secrets-catalogo --from-env-file=.env && kubectl apply -f data/k8s && kubectl apply -f data/k8s/local```
  - Clientes: ```kubectl delete secret dynamic-secrets-clientes --ignore-not-found && kubectl create secret generic dynamic-secrets-clientes --from-env-file=.env && kubectl apply -f data/k8s && kubectl apply -f data/k8s/local```
  - Pedidos: ```kubectl delete secret dynamic-secrets-pedidos --ignore-not-found && kubectl create secret generic dynamic-secrets-pedidos --from-env-file=.env && kubectl apply -f data/k8s && kubectl apply -f data/k8s/local```
  - Pagamentos: ```kubectl delete secret dynamic-secrets-pagamentos --ignore-not-found && kubectl create secret generic dynamic-secrets-pagamentos --from-env-file=.env && kubectl apply -f data/k8s && kubectl apply -f data/k8s/local```

## Verificando Secret, PV, PVC, Deployment, POD, SVC se foram criados e inicializados corretamente
- Rodar o seguinte comando ```kubectl get secret,pv,pvc,deployment,pod,svc,hpa``` ou rodar simplesmente ```kubectl get all```

## Deletando Secret, Deployment, HPA, SVC
- A partir da pasta raiz do projeto rodar o seguinte comando para a exclusão dos serviços
  - Catalogo: ```kubectl delete secret dynamic-secrets-catalogo --ignore-not-found && kubectl delete -f data/k8s && kubectl delete -f data/k8s/local```
  - Clientes: ```kubectl delete secret dynamic-secrets-clientes --ignore-not-found && kubectl delete -f data/k8s && kubectl delete -f data/k8s/local```
  - Pedidos: ```kubectl delete secret dynamic-secrets-pedidos --ignore-not-found && kubectl delete -f data/k8s && kubectl delete -f data/k8s/local```
  - Pagamentos: ```kubectl delete secret dynamic-secrets-pagamentos --ignore-not-found && kubectl delete -f data/k8s && kubectl delete -f data/k8s/local```