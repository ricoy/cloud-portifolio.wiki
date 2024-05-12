## Descrição do projeto

Neste projeto, realizei a configuração do File Share para compartilhamento de arquivos entre duas VMs. Após isso, foi realizado o backup dos arquivos armazenados no File Share e na sequência simulado a exclusão e a restauração do backup desses arquivos acompanhando a execução dos jobs pelo Recovery Service vaults.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/21ceffa0-eae9-4554-8443-ab39762a6e87)

## Overview da solução
- Desenho da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/33178771-c1b7-4034-9f89-cf9a2a2750a6)

- Criação das VMs para teste de compartilhamento de dados do File Share  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e7beeefe-e53f-4e35-bf21-a4deea58b82e)

- Criação do File Share  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8e388f1a-bd0d-4681-849c-b48a2dcf3c06)

- Montagem do File Share nas VMs  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/5e38f7b5-698b-4bdc-b6e7-04b272e30cf4)  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/75917dc7-e860-4b61-af59-209f2b4a4d36)  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/050b8a0a-8107-49b5-ba6f-925d5d370509)  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/c78f3cb1-85e4-433c-abdb-c3bbe37da16d)  

- Teste compartilhamento de arquivo entre VMs  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/19b89e5b-7c89-441c-a360-4ce6d5dc1129)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/72262d05-adb5-4ac6-8a7c-ba7c0e4c2f13)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8abf4142-c73d-4753-8511-85057e32f819)

- Configuração do Backup do File Share  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6c7d0703-d48a-447c-bd47-a43b0311857b)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3a82cc0f-9e33-4815-9f3b-fd89b24d0a10)

- Consulta de informações sobre o backup no Recovery Services vaults  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/35945759-d90c-44c4-950c-7021503a2730)

- Simulação exclusão arquivos  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/32af94fe-240c-4de5-8927-4ac87598d401)

- Restauração do backup  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/5d3c36a7-4093-4ac9-bbb6-bf2af7e22468)

- Acompanhamento do job de restauração no Recovery Service vaults
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/5c2b49bd-4ac2-41c2-9a3e-717c5d2e2b1c)

- Teste da restauração do backup  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ca13a57a-9173-4866-b0a9-4efd4664f174)

## Principais aprendizados
- Criação do File Share para compartilhamento de arquivos, configuração e restauração de Backups
- Utilização do Recovery Services vault para acompanhamento dos jobs de criação e restauração de Backups do File Share
- Configuração de compartilhamento de arquivos do File Share nas VMs