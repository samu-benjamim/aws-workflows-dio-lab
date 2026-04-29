# ⚙️ Workflows Automatizados com AWS Step Functions

> Repositório criado como entregável do desafio de laboratório da [DIO](https://www.dio.me/), com foco em consolidar conhecimentos sobre orquestração de workflows utilizando **AWS Step Functions**.

---

## 📌 Sobre o Desafio

Este laboratório tem como objetivo consolidar conhecimentos práticos sobre o **AWS Step Functions**, serviço da AWS para orquestração de fluxos de trabalho serverless. O foco está em entender como compor, visualizar e automatizar sequências de tarefas distribuídas de forma confiável e escalável.

---

## 🎯 Objetivos de Aprendizagem

- [x] Aplicar conceitos de orquestração de workflows em ambiente prático
- [x] Documentar processos técnicos de forma clara e estruturada
- [x] Utilizar o GitHub como ferramenta de compartilhamento de documentação técnica
- [x] Compreender o funcionamento das State Machines e suas integrações com outros serviços AWS

---

## 📚 O que é o AWS Step Functions?

O **AWS Step Functions** é um serviço de orquestração serverless que permite coordenar múltiplos serviços AWS em fluxos de trabalho visuais chamados de **State Machines** (Máquinas de Estado).

Pense nele como um **maestro de orquestra**: cada músico (serviço AWS) sabe tocar sua parte, mas é o maestro quem define a ordem, o tempo e o que fazer se alguém errar.

### Por que usar Step Functions?

| Problema sem Step Functions | Solução com Step Functions |
|---|---|
| Encadear Lambdas manualmente via código | Orquestração visual e declarativa |
| Tratamento de erros em cada serviço | Retry e Catch centralizados |
| Difícil rastrear o estado de um processo | Console visual com histórico de execuções |
| Timeouts e esperas complexas de implementar | Estados de espera nativos (Wait) |

---

## 🧩 Conceitos Fundamentais

### State Machine (Máquina de Estado)

É o fluxo de trabalho completo, definido em formato **JSON/ASL (Amazon States Language)**. Representa o "mapa" de tudo que acontece do início ao fim do processo.

```json
{
  "Comment": "Exemplo simples de State Machine",
  "StartAt": "VerificarStatus",
  "States": {
    "VerificarStatus": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:verificar-status",
      "Next": "Aprovado"
    },
    "Aprovado": {
      "Type": "Succeed"
    }
  }
}
```

---

### Tipos de Estados (States)

| Tipo | Função | Exemplo de uso |
|---|---|---|
| **Task** | Executa uma unidade de trabalho (Lambda, ECS, API...) | Processar pagamento |
| **Choice** | Bifurca o fluxo com base em condições (como um `if`) | Rota por tipo de cliente |
| **Wait** | Pausa o fluxo por tempo determinado ou até uma data | Aguardar 24h para reenvio |
| **Parallel** | Executa múltiplos ramos simultaneamente | Notificar email + SMS ao mesmo tempo |
| **Map** | Itera sobre uma lista de itens | Processar N pedidos de uma vez |
| **Pass** | Passa dados adiante sem executar nada (útil para testes) | Injetar dados mockados |
| **Succeed** | Encerra o fluxo com sucesso | Final feliz ✅ |
| **Fail** | Encerra o fluxo com erro | Final com falha ❌ |

---

## 🔄 Tipos de Workflows

### Standard Workflow
- Duração máxima: **1 ano**
- Execuções rastreáveis individualmente
- Ideal para processos de negócio de longa duração
- Cobrança por **transição de estado**

### Express Workflow
- Duração máxima: **5 minutos**
- Alta taxa de eventos (até 100.000 por segundo)
- Ideal para pipelines de dados e IoT
- Cobrança por **número de execuções + duração**

---

## 🏗️ Caso de Uso Prático — Pipeline de Processamento de Pedido

```
[Início]
    │
    ▼
[Validar Pedido] ──── ERRO ────► [Notificar Cliente: Pedido Inválido] ──► [Fail]
    │
  SUCESSO
    │
    ▼
[Processar Pagamento] ──── RECUSADO ───► [Notificar: Pagamento Recusado] ──► [Fail]
    │
  APROVADO
    │
    ▼
[Parallel: Preparar Envio + Emitir Nota Fiscal]
    │
    ▼
[Aguardar Confirmação de Entrega] ← Wait State (ex: 48h)
    │
    ▼
[Notificar Cliente: Pedido Entregue]
    │
    ▼
[Succeed]
```

Esse tipo de fluxo seria extremamente complexo de implementar manualmente. Com Step Functions, cada caixa é um estado configurável com retry automático em caso de falha.

---

## 🔌 Integrações Nativas

O Step Functions se integra nativamente com dezenas de serviços AWS:

| Serviço | Uso típico |
|---|---|
| **AWS Lambda** | Executar funções de processamento |
| **Amazon SQS** | Enviar mensagens para filas |
| **Amazon SNS** | Disparar notificações |
| **Amazon DynamoDB** | Ler/gravar dados diretamente |
| **Amazon ECS/Fargate** | Rodar containers |
| **Amazon Bedrock** | Orquestrar agentes de IA |
| **Amazon S3** | Operações em arquivos |
| **API Gateway** | Integração com APIs externas |

> 💡 Com as **SDK Integrations**, o Step Functions pode chamar qualquer ação de mais de 200 serviços AWS diretamente, sem precisar de uma Lambda intermediária.

---

## 🛡️ Tratamento de Erros

Um dos maiores diferenciais do Step Functions é o tratamento de erros declarativo:

```json
"ProcessarPagamento": {
  "Type": "Task",
  "Resource": "arn:aws:lambda:...",
  "Retry": [
    {
      "ErrorEquals": ["Lambda.ServiceException"],
      "IntervalSeconds": 2,
      "MaxAttempts": 3,
      "BackoffRate": 2
    }
  ],
  "Catch": [
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "NotificarFalha"
    }
  ],
  "Next": "ProximoPasso"
}
```

- **Retry**: tenta novamente automaticamente com backoff exponencial
- **Catch**: captura o erro e redireciona para um estado de tratamento
- **States.ALL**: captura qualquer tipo de erro

---

## 🔍 Monitoramento e Observabilidade

### Console Visual
O Step Functions oferece um **gráfico de fluxo interativo** no console AWS onde é possível:
- Acompanhar execuções em tempo real
- Ver o estado atual de cada step
- Inspecionar input/output de cada estado
- Visualizar erros com contexto completo

### Integração com CloudWatch
- Métricas automáticas: execuções iniciadas, com sucesso, com falha
- Logs detalhados de cada transição de estado
- Alarmes configuráveis para falhas

### AWS X-Ray
- Rastreamento distribuído end-to-end
- Mapa de serviços com latência de cada componente
- Ideal para debug de fluxos complexos

---

## 💡 Boas Práticas

### ✅ O que fazer
- Usar **Express Workflows** para fluxos de alta frequência e curta duração
- Centralizar o tratamento de erros com **Retry e Catch**
- Usar **Parallel** para executar tarefas independentes simultaneamente
- Versionar as definições de State Machine no Git
- Nomear os estados de forma descritiva e orientada ao negócio
- Usar o **Workflow Studio** (interface drag-and-drop) para prototipagem rápida

### ❌ O que evitar
- Colocar lógica de negócio complexa dentro do ASL — use Lambda para isso
- Passar payloads muito grandes entre estados (limite de 256 KB)
- Usar Standard Workflow para fluxos de altíssima frequência (custo elevado)
- Ignorar logs do CloudWatch em ambiente de produção

---

## 🆚 Step Functions vs Alternativas

| | AWS Step Functions | Orquestração manual (código) | Amazon EventBridge |
|---|---|---|---|
| Visibilidade | ✅ Visual e auditável | ❌ Difícil de rastrear | ⚠️ Limitada |
| Tratamento de erros | ✅ Declarativo e centralizado | ❌ Implementação manual | ⚠️ Básico |
| Escalabilidade | ✅ Serverless e automático | ⚠️ Depende da implementação | ✅ Alta |
| Curva de aprendizado | ⚠️ Média (ASL/JSON) | ✅ Familiar para devs | ✅ Baixa |
| Caso de uso ideal | Processos de negócio complexos | Fluxos simples e lineares | Eventos e integrações |

---

## 🗂️ Estrutura do Repositório

```
📁 repo-stepfunctions-dio/
├── 📄 README.md                    ← Este arquivo (documentação principal)
├── 📁 state-machines/              ← Definições ASL dos workflows
│   └── pedido-workflow.json
└── 📁 images/                      ← Capturas de tela do laboratório
    ├── 01-criacao-state-machine.png
    ├── 02-workflow-studio.png
    └── 03-execucao-sucesso.png
```

---

## 🔗 Recursos Utilizados

- [AWS Step Functions — Documentação Oficial](https://aws.amazon.com/pt/step-functions/)
- [Amazon States Language (ASL)](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html)
- [Workflow Studio — Editor Visual](https://docs.aws.amazon.com/step-functions/latest/dg/workflow-studio.html)
- [GitHub Quick Start — DIO](https://github.com/digitalinnovationone/github-quickstart)
- [GitBook: Formação GitHub Certification](https://aline-antunes.gitbook.io/formacao-fundamentos-github)

---

## 👨‍💻 Autor

Feito com 💙 durante os estudos na [DIO](https://www.dio.me/) — Plataforma de Educação em Tecnologia.

---

> *"Automatize o previsível para ter energia para o imprevisível."*
