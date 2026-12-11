# NeuroPlan

**Organização dos estudos com planejamento assistido por IA e apoio a pausas.**

O NeuroPlan é uma plataforma web que reúne tarefas, agenda e sessões de estudo. O estudante pode organizar os próximos sete dias, revisar sugestões de um assistente e acompanhar seu tempo de estudo. A visão computacional é um recurso opcional que observa sinais visuais de possível fadiga para apoiar recomendações de pausa.

O projeto foi desenvolvido por uma equipe universitária e conquistou o prêmio de **melhor startup na competição da faculdade**, após sua apresentação no Startup SE.

**[Acessar o NeuroPlan](https://neuro-plan.onrender.com)**

A primeira abertura pode levar algum tempo devido à suspensão por inatividade da hospedagem gratuita. Consulte as [limitações do Render](https://render.com/docs/free).

## Experimente a plataforma

1. Crie uma conta no site e abra **Planejamento**.
2. Cadastre uma tarefa e informe seus horários disponíveis e compromissos.
3. Monte a agenda manualmente ou use o **Assistente** para elaborar uma proposta. Revise antes de salvar.
4. Em **Estudar**, inicie uma sessão e, se desejar, ative a câmera e as notificações de pausa.
5. Aceite ou adie as recomendações e consulte o resumo e o **Histórico** ao encerrar.

Para os recursos de câmera e notificações, o alvo inicial é Chrome ou Edge em computador. O temporizador e o autorrelato de cansaço permitem estudar sem câmera.

## Funcionalidades

- **Planejamento:** tarefas com prioridade, prazo e duração estimada, agenda para sete dias, disponibilidade, compromissos e fuso horário.
- **Assistente NeuroPlan:** conversa em português para organizar a semana, dividir tarefas e priorizar atividades. As propostas são editáveis e só entram na agenda após confirmação.
- **Sessões de estudo:** acompanhamento do tempo, pausas manuais e autorrelato de cansaço.
- **Visão computacional opcional:** análise de fechamento sustentado dos olhos e abertura sustentada da boca, interpretada como possível bocejo.
- **Recomendações de pausa:** regras experimentais combinam eventos detectados, tempo de estudo e cansaço informado. O estudante pode aceitar ou adiar a sugestão.
- **Histórico individual:** resumo do estudo, tempo de pausa, eventos e decisões sobre recomendações.
- **Interface:** modos claro e escuro, com preferência salva no navegador.

## Arquitetura e tecnologias

| Componente | Tecnologia e responsabilidade |
| --- | --- |
| Interface | React, Vite e TypeScript para planejamento, assistente e sessões de estudo |
| API | Node.js, Express e TypeScript para autenticação, regras de negócio e acesso aos dados |
| Visão computacional | MediaPipe Face Landmarker em Web Worker no navegador; métricas EAR e MAR e regras temporais implementadas no projeto |
| Assistente | Modelo de linguagem acessado pela Groq no servidor, com validação das respostas por Zod e das propostas pelas regras de planejamento |
| Banco publicado | PostgreSQL hospedado no Neon |
| Demonstração local | PGlite, uma versão embarcada do PostgreSQL |
| Hospedagem | Render entrega a interface e a API na mesma origem HTTPS |

A equipe desenvolveu a experiência de uso, as regras de pausa, o organizador e as integrações. O MediaPipe e o modelo de linguagem são pré-treinados. O código Python da primeira versão permanece como referência de desenvolvimento; não é necessário executá-lo para usar a aplicação web.

## Banco de dados

**No site publicado**, os registros ficam no PostgreSQL do Neon. O servidor no Render acessa o banco pela variável privada `DATABASE_URL`. Cadastros, tarefas, conversas, sessões e pausas persistem independentemente dos arquivos temporários da hospedagem.

**Na demonstração local**, `npm run demo` utiliza PGlite e salva os dados na pasta `.local-db`. Não é necessário instalar ou iniciar um servidor PostgreSQL para esse modo. Os bancos local e publicado são separados e não sincronizam os dados automaticamente.

Também é possível desenvolver com uma instância PostgreSQL própria ou com Neon, conforme o [guia de instalação](docs/INSTALACAO.md). A estrutura atual do banco evolui por **migrações versionadas** em `database/migrations`.

## Executar localmente

Requisitos: **Node.js 22.16 ou superior**, npm e conexão com a internet para instalar as dependências.

```bash
git clone https://github.com/p3dro2012H/Neuro-Plan.git
cd Neuro-Plan
npm ci --include=dev
npm run demo
```

Abra **http://localhost:3000**. O comando prepara os arquivos do MediaPipe, compila a interface e a API, aplica as migrações e inicia a demonstração com banco local. Use `Ctrl+C` para encerrar e execute novamente após alterações no código.

### Habilitar o assistente na execução local

O organizador manual funciona sem chave de IA. Para utilizar o assistente, crie `backend/.env` a partir de `backend/.env.example`, caso ainda não exista, e configure:

```dotenv
GROQ_API_KEY=sua_chave_privada
GROQ_MODEL=openai/gpt-oss-20b
```

Reinicie a demonstração após salvar. O assistente exige internet e está sujeito às cotas do fornecedor e aos limites por usuário definidos pelo aplicativo. A configuração é feita uma vez pelo responsável pela instalação; estudantes não precisam fornecer chaves individuais.

Mantenha `.env`, credenciais e `.local-db` fora do Git. Veja os detalhes em [Planejamento e assistente](docs/PLANEJAMENTO.md).

## Verificação

```bash
npm run check
```

O comando compila o projeto e executa os testes de backend e frontend. A suíte cobre autenticação e isolamento entre contas, regras temporais da detecção, planejamento, conflitos de horários, deduplicação, falhas do assistente e notificações. Os testes de banco usam instâncias em memória, sem alterar o banco publicado.

## Privacidade e limites

As imagens da câmera são processadas no navegador e não são enviadas nem armazenadas como vídeo no servidor. A API recebe os eventos e as métricas necessários ao registro da sessão. No assistente, as mensagens e o contexto de planejamento selecionado são enviados à Groq; imagens, eventos faciais e autorrelatos de cansaço não são incluídos automaticamente nesse contexto.

O servidor protege as senhas com hash bcrypt, utiliza cookies de autenticação HttpOnly e Secure em produção e verifica a titularidade dos registros nas operações por usuário.

As recomendações usam parâmetros experimentais. Iluminação, posição do rosto e limitações do navegador podem afetar a detecção. Notificações dependem de permissão, da aba aberta e do computador acordado. O NeuroPlan **não realiza diagnóstico nem comprova prevenção de burnout**.

## Organização do repositório

```text
Neuro-Plan/
├── frontend/             Interface React e análise facial no navegador
├── backend/              API, autenticação e regras de negócio
├── database/migrations/  Evolução versionada do banco
├── visao-computacional/  Protótipo Python e modelo facial
├── scripts/              Preparação de recursos e verificações
├── docs/                 Guias de instalação, API e avaliação
└── render.yaml           Configuração de publicação
```

## Documentação

- [Instalação e execução](docs/INSTALACAO.md)
- [Publicação no Render e Neon](docs/PUBLICACAO.md)
- [Planejamento e configuração do assistente](docs/PLANEJAMENTO.md)
- [API e regras do sistema](docs/API.md)
- [Critérios de avaliação](docs/VALIDACAO.md)
- [Registro das verificações realizadas](docs/RESULTADOS.md)

## Equipe

- Pedro Emanuel
- Antonio Vitor
- Gabriel Medina
- Enrico Colombo
- André Garros
- Saullo Batista
