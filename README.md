# Projetos SoulCode - Bootcamp Martech e IA 
 
Repositório de projetos Desenvolvido por Ligia Dantas de Brito durante bootcamp Martech e IA

### Projeto Agente Gestor de Estoque

Desenvolvi um agente de IA utilizando n8n e Supabase, capaz de gerenciar produtos e estoque por meio de comandos em Texto

#### Funcionalidades

- Cadastro, consulta, atualização e exclusão de produtos (CRUD).
- Listagem de estoque.
- Validação de dados.
- Prevenção de duplicidades pelo EAN.
- Confirmação antes de exclusões.

#### Tecnologias

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

Link:https://soulcodemartech.app.n8n.cloud/webhook/4b5ac1ed-c3f0-45bb-a0a1-cf60b02c084f/chat

### Projeto Atendimento Multiagentes — Empresa Alpha 

Sistema de atendimento automatizado desenvolvido com n8n e Google Gemini, que interpreta mensagens, mantém o contexto das conversas e direciona solicitações aos agentes especializados. 

#### Funcionalidades

Classificação contextual e roteamento automático de solicitações. Atendimento técnico, comercial e financeiro por agentes especializados. Recepção de saudações, esclarecimento de dúvidas ambíguas e restrição de assuntos fora do escopo. Memória individual por agente e sessão de chat. Consulta de planos e preços no Google Sheets pelo agente comercial. Revisão das respostas dos especialistas, validação de categorias e contingência para classificações inválidas. Controle de sessões, encerramento, reabertura e armazenamento da última resposta.

#### Como funciona

Chat → Consulta da sessão → Orquestrador → Validação JavaScript → Atualização da sessão → Roteador → Atendimento → Salvamento → Resposta final. O Google Sheets mantém o identificador do chat, a categoria, o status (NOVO, ATIVO ou ENCERRADO), a última alteração e a última resposta.

<img width="1446" height="1600" alt="3aa8fc29-40b1-4217-baf8-7949fd3bab97" src="https://github.com/user-attachments/assets/bed14994-3d04-455c-b40a-9927fc0807f8" />


#### Tecnologias 

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Multi-Agent AI](https://img.shields.io/badge/Multi_Agent_AI-7C3AED?style=for-the-badge)
![Automation](https://img.shields.io/badge/Automation-0078D4?style=for-the-badge)


#### Link

Link chat: [multiagente empresa alfa](https://vefori2581.app.n8n.cloud/webhook/33431baf-1ff3-4b81-b639-689ab67f3ebc/chat)

Link do JSON: [Arquivo.JSON](https://github.com/dantasdebritoligia-afk/SoulCodeBootCampMKT/blob/main/fluxo_multi_agentes_gemini%20(1).json)


  
