# framefrog-infra-messaging

Terraform da mensageria do FrameFrog: tópicos **SNS**, filas **SQS** com **DLQ** e a regra do
**EventBridge** que transforma a conclusão do upload no S3 em mensagem. É o que garante que
nenhuma requisição se perca em picos (RF-02) e que vários vídeos sejam processados ao mesmo
tempo (RF-01). O mesmo código roda na AWS e no LocalStack.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Nomes de tópicos, filas e eventos são *proposta*; os contratos finais saem na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Topologia (proposta)

```mermaid
flowchart LR
  S3[(S3 vídeos)] -->|ObjectCreated| EB[EventBridge] --> QU[[upload-completed<br/>+ DLQ]] --> VS[video-service]
  VS -->|VideoReceived| T1{{SNS video-received}}
  T1 --> QP[[processor + DLQ]] --> PS[processor-service]
  PS -->|Started / Completed / Failed| T2{{SNS video-processing}}
  T2 --> QV[[video-status + DLQ]] --> VS
  T2 -->|filtro: Completed, Failed| QN[[notification + DLQ]] --> NS[notification-service]
```

## Garantias

| Garantia | Como |
|---|---|
| Durabilidade | SNS + SQS gerenciados; mensagem só sai da fila após o processamento |
| Retry | Visibility timeout + backoff; `maxReceiveCount` por fila |
| DLQ | Uma por fila, com alarme quando recebe mensagem; reprocessamento pela área admin |
| Fan-out | Um evento do processor chega ao `video-service` e ao `notification-service` |
| Filtro | Subscription filter policy por tipo de evento |
| Idempotência | Responsabilidade dos consumidores (chave determinística, `eventId`) |

## Segurança

- Criptografia com KMS em tópicos e filas.
- Políticas de acesso por recurso: só o serviço dono publica ou consome em cada fila/tópico.
- TLS obrigatório (`aws:SecureTransport`).

## Camada

*Proposta:* camada **base**, porque SNS, SQS e EventBridge não têm custo por hora, e manter as
filas evita perder mensagens entre um teste e outro. Confirmar na Inception.

## Estrutura (proposta)

```text
terraform/
├── topics.tf  queues.tf  eventbridge.tf  policies.tf
├── variables.tf   # endpoint opcional para LocalStack
└── outputs.tf
```

## CI/CD

- **PR**: `fmt`, `validate`, Checkov/tfsec, `plan`; `apply` contra LocalStack para validar.
- **`master`**: `apply`.
