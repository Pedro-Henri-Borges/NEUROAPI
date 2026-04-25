# Sistema de Gestão de Competências - Parceria Neurotech

Este repositório contém um sistema de gerenciamento de usuários, projetos, competências e habilidades. O projeto foi desenvolvido para fins acadêmicos em parceria com a equipe da Neurotech.

O sistema permite a criação e o gerenciamento eficiente de perfis, cruzando informações sobre certificações e alocando membros estrategicamente em diferentes projetos.

## 💻 Minha Atuação: Frontend e Integração
Embora a API deste repositório seja construída em Java, minha atuação principal neste projeto foi no **Desenvolvimento da Interface (Frontend)** e na experiência do usuário (UX/UI). 

Fui responsável por:
* Desenvolver e estruturar o painel administrativo para consumo da API;
* Criar os fluxos de tela para o cadastro de competências, usuários e projetos;
* Garantir a correta integração e exibição dos dados persistidos no banco (Supabase) através do consumo dos endpoints REST;
* Traduzir as regras de negócio de alocação de equipes em uma interface de fácil usabilidade.

## ⚙️ Tecnologias Utilizadas (Backend e Infraestrutura)
A infraestrutura de dados consumida pela interface foi desenvolvida com:
* **Backend (API Rest):** Java 21, Spring Boot
* **Persistência de Dados:** JPA
* **Banco de Dados:** Supabase

## 🚀 Como rodar o servidor local (API)

1. Clone este repositório:
`git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git`

2. Execute o comando na raiz do projeto:
`./mvnw spring-boot:run`

3. Acesse a API através da porta:
`http://localhost:8081/`

---
*Projeto desenvolvido durante o programa Embarque Digital / Residência Tecnológica.*