# 🛡️ Monitoramento e Resposta a Incidentes: Auditoria Ativa e Alertas de Segurança na AWS

Olá! Este projeto é a evolução dos meus estudos práticos em Cloud Security e Governança na AWS, aplicando conceitos avançados que desenvolvi em conjunto com o meu aprendizados.

Dando continuidade ao laboratório de controle de acessos (IAM), decidi estruturar um perímetro de monitoramento em tempo real para garantir que nenhuma ação suspeita ou violação de privilégio passe despercebida.

## 🧭 O que este projeto demonstra:

Neste laboratório, implementei uma arquitetura de **SecOps (Security Operations)** integrada e automatizada 100% via **Infraestrutura como Código (IaC)** com CloudFormation.

- **Auditoria Global Distribuída (CloudTrail):** Ativação de um rastro de auditoria imutável para registrar todas as chamadas de API da conta, armazenando os logs brutos de forma segura em um bucket S3 com bloqueio de acesso público.
- **Ingestão em Tempo Real (CloudWatch Logs):** Integração do fluxo de logs de eventos para análise e retenção temporária automatizada.
- **Filtros de Métricas Avançados (Metric Filters):** Criação de regras de varredura lógica que identificam instantaneamente erros críticos como `AccessDenied` ou `UnauthorizedOperation`.
- **Alertas e Resposta Automática (CloudWatch Alarms + SNS):** Sistema de gatilho que altera o estado do alarme e dispara notificações por e-mail em tempo real para o time de resposta a incidentes assim que uma violação é detectada.

## 🛠️ Tecnologias Utilizadas:

- **AWS CloudFormation** (Provisionamento seguro)
- **AWS CloudTrail** (Rastreabilidade e governança)
- **AWS CloudWatch Logs & Alarms** (Monitoramento e telemetria de segurança)
- **AWS SNS - Simple Notification Service** (Mensageria e alertas)
- **AWS S3** (Armazenamento de logs com políticas de privilégio mínimo)
