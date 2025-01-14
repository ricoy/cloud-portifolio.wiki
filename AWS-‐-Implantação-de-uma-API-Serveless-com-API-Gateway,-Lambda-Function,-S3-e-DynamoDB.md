## Descrição do projeto

Neste projeto realizei a criação de uma API totalmente serveless utilizando os serviços gerenciados pela AWS: API Gateway, Lambda Function, S3 e DynamoDB. Essa API permitia a realização de upload e exclusão de fotos através de operações autenticadas integradas em um bucket S3 e uma base de dados DynamoDB para armazenamento dos metadados. Através de uma operação pública os metadados podiam ser consultadas pela API acessando diretamente a base de dados do DynamoDB por meio de uma integração com o API Gateway.

![image](https://github.com/user-attachments/assets/8680322c-f432-4293-8fd8-d8a336a2f4c1)

## Overview da solução

- Lambda Function criada
![image](https://github.com/user-attachments/assets/156e577b-8ff3-4737-a0f4-c1986ce8cd3d)

- Metadados armazenados no DynamoDB
![image](https://github.com/user-attachments/assets/7d6711c6-2362-4770-b8bf-1b725f5eafb4)

- Bucket criado no S3
![image](https://github.com/user-attachments/assets/17ed146c-d7a6-40a2-903c-eabfdd905202)

- API configurada no API Gateway
![image](https://github.com/user-attachments/assets/30bf1435-e9d3-4d5b-9ae7-3d7b986ab4ad)

- Configuração de API Key para proteção das rotas de upload e exclusão de imagens
![image](https://github.com/user-attachments/assets/2d88a1c5-5753-473d-940c-11fa1c7f7061)

- Configuração das Roles para autorização da comunicação entre os serviços integrados
![image](https://github.com/user-attachments/assets/88d140f2-6d24-4684-bf0f-09b676040afa)

## Pricipais aprendizados
Criação de uma API de alta disponibilidade, alta escalabilidade e totalmente serveless em poucos minutos utilizando os serviços da AWS.