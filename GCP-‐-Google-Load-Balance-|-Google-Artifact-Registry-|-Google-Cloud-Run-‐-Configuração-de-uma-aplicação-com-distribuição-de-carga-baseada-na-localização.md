## Descrição do projeto
Neste projeto realizei a implantação de uma aplicação serveless baseada em container utilizando o Google Cloud Run e o Artifact Registry nas regiões us-central1 e europe-north1. Após isso, utilizei o Cloud Shell para configurar um Load Balance para configurar a aplicação em alta disponibilidade distribuindo a carga entre duas regiões diferentes baseado na proximidade do usuário. Para testar o funcionamento do Load Balance, foi utilizado uma extensão de VPN no navegador para permitir alterar a origem de acesso e confirmar a região a distribuição de carga do Load Balance por região mais próxima.

![image](https://github.com/user-attachments/assets/6181c7bb-be9d-4e65-9d17-3b07b41c9a55)

## Overview da solução

- Desenho da solução  
![image](https://github.com/user-attachments/assets/3630f434-d052-4cd1-b863-5c68697c6faf)

- Criação do repositório finland-repo no Artifact Registry  
![image](https://github.com/user-attachments/assets/b5541d7d-ea4a-43e3-ab06-70738db508dc)

- Build e publicação da imagem Docker no Artifact Registry do finland-repo
![image](https://github.com/user-attachments/assets/70b463b1-5b5b-485f-9326-9f900c869067)

- Criação da aplicação no Cloud Run da imagem armazenada no finland-repo
![image](https://github.com/user-attachments/assets/eacd5097-96b4-4976-9c8e-7c8216bc15f8)

- Execução da aplicação - finland-repo
![image](https://github.com/user-attachments/assets/4884b4fb-4f9d-45e4-98da-f2db438bc400)

- Criação do repositório usa-repo no Artifact Registry
![image](https://github.com/user-attachments/assets/eee8c327-e8e8-4be7-a3e4-5493e020f14c)

- Build e publicação da imagem Docker no Artifact Registry do usa-repo
![image](https://github.com/user-attachments/assets/6f411eb3-35c0-4309-a38a-0204ee21b38e)

- Criação da aplicação no Cloud Run  da imagem armazenada no usa-repo
![image](https://github.com/user-attachments/assets/8030621b-9369-4030-81eb-a30536839276)

- Execução da aplicação - usa-repo
![image](https://github.com/user-attachments/assets/0d21a707-3ed7-4575-840a-304ab1bb91f8)

- Aplicações criadas no Cloud Run
![image](https://github.com/user-attachments/assets/5ed9a60c-4596-4298-aa50-9ef315e67608)

- Repositórios criados no Artifact Registry
![image](https://github.com/user-attachments/assets/fdc33699-3c8e-48d2-9b3c-a918643676c0)

- Criação de endpoint groups
![image](https://github.com/user-attachments/assets/ee9318b2-f6ab-4bcf-91ff-bce759c2525e)
![image](https://github.com/user-attachments/assets/6d9a3652-bef2-4bb8-93ac-fcd03d7c66a7)

- Criação do backend global
![image](https://github.com/user-attachments/assets/014eee5d-d9f9-4114-924a-30425c8a828a)

- Configuração dos endpoints no backend
![image](https://github.com/user-attachments/assets/566c1233-a06f-4d6a-9d32-2603c452cd57)
![image](https://github.com/user-attachments/assets/12c95077-66f1-474e-984f-ad1a766c2557)
![image](https://github.com/user-attachments/assets/dbbbce33-3b9d-4c82-99ae-e458b72c6d07)

- Criação do url-map (load balancer)
![image](https://github.com/user-attachments/assets/b43ea88d-cf7e-4855-a0ff-910abbd4f22b)
![image](https://github.com/user-attachments/assets/401ef6ce-bd8f-44f9-ad12-f8e66b82abbb)

- Criação do http-proxy
![image](https://github.com/user-attachments/assets/ef5729ef-7845-4315-91e0-0b873c8e3d95)

- Reserva de ip
![image](https://github.com/user-attachments/assets/fafc29d8-70f3-4b2f-a970-bfedfb9a1794)

- Criação da regra de redirecionamento
![image](https://github.com/user-attachments/assets/3eb497a6-03f3-496c-a343-7a672556c484)

- Acesso da aplicação utilizando a VPN da França
![image](https://github.com/user-attachments/assets/701de1e7-ae55-42de-b3e2-b14d86dc4346)

- Acesso da aplicação da VPN dos EUA
![image](https://github.com/user-attachments/assets/ea61d52c-22b2-4db5-a525-995cbdda1cd8)

## Principais aprendizados
- Utilização do Cloud Run e Artifact Registry para deploy de aplicação serveless baseada em container;
- Configuração do Google Load Balance.