# Desafio DIO - Gerenciamento de Instâncias EC2 na AWS

## 📌 Sobre o Projeto

Este repositório foi criado como parte do desafio prático da plataforma DIO com foco no gerenciamento de instâncias EC2 na AWS.

O objetivo principal deste laboratório foi aplicar os conhecimentos adquiridos durante as aulas em um ambiente real, explorando conceitos importantes da computação em nuvem utilizando os serviços da Amazon Web Services (AWS).

---

# ☁️ O que é Amazon EC2?

O Amazon Elastic Compute Cloud (EC2) é um serviço da AWS que permite criar e gerenciar máquinas virtuais na nuvem de forma escalável e sob demanda.

Com ele é possível:

* Criar servidores virtuais rapidamente;
* Escolher diferentes sistemas operacionais;
* Configurar CPU, memória e armazenamento;
* Controlar acesso via SSH e grupos de segurança;
* Escalar aplicações conforme a necessidade.

---

# 🎯 Objetivos do Desafio

Durante a realização deste laboratório, os seguintes objetivos foram trabalhados:

* Aplicação prática dos conceitos de computação em nuvem;
* Criação e gerenciamento de instâncias EC2;
* Configuração de segurança e acesso remoto;
* Organização de documentação técnica utilizando GitHub;
* Desenvolvimento de boas práticas de versionamento.

---

# 🛠️ Etapas Realizadas

## 1️⃣ Criação da Conta AWS

* Acesso ao console da AWS;
* Configuração inicial da conta;
* Conhecimento da interface da plataforma.

---

## 2️⃣ Criação de uma Instância EC2

Durante esta etapa foi realizada:

* Escolha da AMI (Amazon Machine Image);
* Seleção do tipo de instância;
* Configuração da chave SSH;
* Configuração de rede e grupos de segurança;
* Inicialização da instância.

---

## 3️⃣ Configuração de Segurança

Foram configuradas regras de entrada permitindo:

* SSH (porta 22);
* HTTP (porta 80);
* HTTPS (porta 443).

Também foi possível compreender melhor o funcionamento dos Security Groups da AWS.

---

## 4️⃣ Conexão com a Instância

A conexão foi realizada utilizando SSH.

Exemplo de comando:

```bash
ssh -i chave.pem ubuntu@IP-DA-INSTANCIA
```

---

## 5️⃣ Gerenciamento da Instância

Durante os testes foram realizados:

* Start da instância;
* Stop da instância;
* Reinicialização;
* Monitoramento básico;
* Encerramento da instância.

---

# 📚 Conceitos Aprendidos

Ao longo do desafio, alguns conceitos importantes foram reforçados:

| Conceito        | Descrição                                            |
| --------------- | ---------------------------------------------------- |
| Cloud Computing | Computação sob demanda utilizando servidores remotos |
| EC2             | Serviço de máquinas virtuais da AWS                  |
| AMI             | Imagem utilizada para criar instâncias               |
| Security Groups | Firewall virtual da AWS                              |
| SSH             | Protocolo para acesso remoto seguro                  |
| Elasticidade    | Capacidade de escalar recursos conforme necessidade  |

---

# 🚀 Tecnologias Utilizadas

* AWS EC2
* Linux
* SSH
* Git
* GitHub
* Markdown

---

# 📷 Capturas de Tela

As capturas de tela utilizadas durante o laboratório podem ser encontradas na pasta:

```bash
/images
```

---

# 💡 Insights e Aprendizados

Este laboratório ajudou a entender na prática como funciona o gerenciamento de servidores em nuvem utilizando a AWS.

Além disso, foi possível desenvolver habilidades importantes como:

* Administração básica de servidores Linux;
* Organização de documentação técnica;
* Utilização do GitHub para projetos técnicos;
* Compreensão da infraestrutura cloud.

---

# 🔗 Links Úteis

* AWS EC2 Documentation
* GitHub Documentation
* Markdown Guide
* DIO

---

# ✅ Conclusão

A realização deste desafio foi fundamental para consolidar conhecimentos sobre computação em nuvem e gerenciamento de instâncias EC2.

A experiência prática permitiu compreender melhor como serviços cloud funcionam no ambiente profissional e reforçou a importância da documentação técnica em projetos de tecnologia.

---

# 👨‍💻 Autor

Desenvolvido por Henrique Barros durante os estudos na plataforma DIO.
