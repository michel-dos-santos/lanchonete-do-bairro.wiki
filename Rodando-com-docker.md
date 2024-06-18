# Rodando a aplicação com Docker
_A partir da raiz de cada projeto seguir o passos abaixo:_

## Pré-requisito
- Ter o maven (caso queira rodar pela IDE) e o docker instalado na maquina
- Ter o arquivo de variaveis (.env) na raiz de cada projeto e configurar cada variavel existente conforme o docker compose

## Executando as aplicações
1 - A aplicação esta usando docker com isso para rodar a aplicação basta ir na pasta raiz de cada projeto e executar o comando ```sudo docker compose up -d``` o mesmo irá executar as seguintes etapas:
- Buildar a aplicação
- Configurar a rede interna
- Vincular as dependências entre os serviços de banco de dados e API
- Baixar todas as imagens necessárias incluindo o Java 11, banco de dados Postgres e Banco de dados MongoDB
- Iniciar as aplicações em suas respectivas portas

2 - Rodar o comando ```sudo docker compose ps``` para verificar se o "State" está UP ou simplesmente chamar o health check que foi disponibilizado na [Collection Insomnia](assets%2FCollection_Insomnia.json)

3 - Executar as APIs

## Parando a aplicação
1 - Entrar na raiz do projeto

2 - Executar o comando para listar todos os containers  ```sudo docker ps```

3 - Executar o comando  ```sudo docker stop <container>```