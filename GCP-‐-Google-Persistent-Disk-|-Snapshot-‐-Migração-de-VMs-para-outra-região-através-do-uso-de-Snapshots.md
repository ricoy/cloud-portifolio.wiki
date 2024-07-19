## Descrição do projeto  

Neste projeto, realizei um exercício prático em que foram criadas duas VMs na região us-west1-b, uma com uma aplicação Web e outra com um servidor de banco de dados. Após isso, criei o snapshot delas e na sequência criei novos Persistent Disks a partir desses snapshots na região australia-southeast1-a. Por fim, criei as VMs nessa região e reestabeleci a aplicação no novo ambiente.

![image](https://github.com/user-attachments/assets/618b5a7f-f1ac-4ae3-8a82-26d3e8b1dbc7)

## Overview da solução  

- Desenho da Solução  
![image](https://github.com/user-attachments/assets/18813c13-a73d-47a8-9e34-d5fdbc8fcfcb)

- Criação das VMs da aplicação e database na região us-west1-b  
![image](https://github.com/user-attachments/assets/47d2a52f-4446-4c11-a3c1-c22f0f318830)

- Configuração do Mysql na VM de database  
![image](https://github.com/user-attachments/assets/f38d8b0e-8139-43f1-bcc7-609e8fd30ce6)

- Criação do banco de dados e tabela  
![image](https://github.com/user-attachments/assets/e99c8eec-50c4-453e-9a6c-25602f379402)

- Setup do NPM na VM da aplicação  
![image](https://github.com/user-attachments/assets/44613eb6-f271-4c78-86dc-32eb002b534a)

- Aplicação em execução  
![image](https://github.com/user-attachments/assets/8a94c4e6-c8cb-4078-bc51-023e5a7feaa8)

- Snapshot dos discos das VMs da aplicação e do database  
![image](https://github.com/user-attachments/assets/a34335de-b5c1-4ad5-b9b1-937dd0986afb)
![image](https://github.com/user-attachments/assets/48cd535c-9ba3-421d-b130-0791951913d2)

- Criação dos discos na região australia-southeast1-a utilizando o snapshot criado no passo anterior
![image](https://github.com/user-attachments/assets/e5ca71fb-be05-4fa9-a317-ae77c62b0635)

- Criação das VMs na região australia-southeast1-a  
![image](https://github.com/user-attachments/assets/5a0cbb52-8a68-445a-8c5a-a7b28452acc2)
![image](https://github.com/user-attachments/assets/609a067b-1683-4289-adf0-64986e8ad1af)

- Aplicação em execução na VM da região australia-southeast1-a
![image](https://github.com/user-attachments/assets/714d6abb-bc5f-48bc-911c-7009807323f7)

## Principais aprendizados
- Criação de Snapshots de VMs
- Criação de Persistent Disks a partir de um Snapshot
- Criação de VMs através de linha de comando

## Código utilizado na prática
- [gc-mod-05](https://github.com/ricoy/cloud-portifolio/tree/main/gc-mod-05)