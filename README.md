GuardDuty Root Credential Usage — Investigation Prompt

Prompt estruturado para investigar achados Policy:IAMUser/RootCredentialUsage do Amazon GuardDuty, seguindo a metodologia do Desafio Criativo DIO (Bootcamp Itaú - Java com IA / Trilha Cybersecurity).

🎯 Objetivo

Transformar um alerta do GuardDuty em uma investigação organizada com:

Hipóteses rankeadas por probabilidade
Evidências mapeadas para fontes concretas (CloudTrail, GitHub Actions, threat intel)
Contenção separada em reversível vs. irreversível
Regras anti-alucinação para IA

📂 Arquivo principal

guardduty-rootcred-investigation-prompt.md [blocked] — prompt final pronto para uso.

🧪 Testes validados

Cenário original — achado em conta de homolog, pipeline Terraform/GitHub Actions
Pergunta sem dado — IA admite não ter IP/Access Key ID e orienta onde buscar
Caso ambíguo — migração planejada usando root; IA exige evidências (CloudTrail + change request) antes de concluir

🛡️ Contexto de segurança demonstrado

IAM hygiene (root cred rotation, MFA, SCPs, cross-account roles)
CloudTrail multi-region + Athena queries
GitHub Actions secrets management
IR containment strategy (reversible first)
LGPD/PCI/SOX alignment (root usage = finding crítico em auditoria bancária)
