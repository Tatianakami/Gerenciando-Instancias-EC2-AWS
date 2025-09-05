# Gerenciando Instâncias EC2 na AWS ☁️

Este repositório contém anotações, diagramas e insights adquiridos durante o laboratório **Gerenciando Instâncias EC2** da [DIO](https://dio.me). O objetivo é consolidar os conhecimentos em criação, configuração e gerenciamento de instâncias EC2 na AWS.



### 🔹 Arquitetura 1
![Diagrama EC2](./images/diagramaAWS.png)


---

## 📌 Objetivos de Aprendizagem
Ao concluir este desafio, fui capaz de:
- Aplicar conceitos de instâncias EC2 em ambiente prático.
- Documentar processos técnicos de forma clara e estruturada.
- Utilizar o GitHub como ferramenta de compartilhamento de documentação técnica.
- Criar diagramas para representar arquiteturas e práticas com EC2.

---

## 📊 Diagramas Criados
Os diagramas foram elaborados no **draw.io** e estão disponíveis na pasta `/diagramas`.  
Também exportei para imagens na pasta `/images`.


### 🔹 Arquitetura 2
![Diagrama EC2 2](./images/DiagramaAWS2.drawio.png)

---

## 📖 Documentação e Insights

### 1. Criação de uma Instância EC2
- Acesse o painel da AWS → **EC2** → **Launch Instance**.
- Configure:
  - **Nome** da instância.
  - **AMI (Amazon Machine Image)**: ex. Ubuntu Server.
  - **Tipo de instância**: t2.micro (free tier).
  - **Chave SSH** para acesso remoto.
  - **Security Groups**: liberar porta 22 (SSH), 80 (HTTP) ou conforme necessidade.
  - **Volume EBS**: armazenamento persistente.

---

### 2. Acesso à Instância
- Usando terminal:
  ```bash
  ssh -i "sua-chave.pem" ubuntu@ip-da-instancia

  3. Boas Práticas

Sempre criar tags para identificar recursos.

Configurar Security Groups de acordo com o princípio do menor privilégio.

Fazer snapshots regulares dos volumes EBS.

Encerrar instâncias não utilizadas para evitar custos.

📂 Estrutura do Repositório
├── README.md
├── /images
│   ├── diagramaAWS.png
│   ├── DiagramaAWS2.png
├── /diagramas
│   ├── diagramaAWS.drawio
│   ├── DiagramaAWS2.drawio

📚 Recursos Úteis

Documentação AWS - EC2

GitHub Markdown Guide

GitHub Docs

🚀 Autor

Projeto desenvolvido por Tatiana Kamioka durante o laboratório da DIO
.
