# Desafio Criativo — Amazon GuardDuty

Projeto desenvolvido como parte da atividade da DIO, com o objetivo de criar um prompt para auxiliar na investigação de achados de segurança do Amazon GuardDuty.

## Objetivo

Construir um prompt capaz de orientar uma investigação de segurança em nuvem, organizando:

- Identificação e interpretação do alerta.
- Levantamento de hipóteses.
- Identificação de evidências.
- Recomendações de contenção.
- Informações pendentes para concluir a investigação.

## Cenário utilizado

Investigação hipotética de tentativas de força bruta via SSH em uma instância Amazon EC2.

**Tipo de achado:** `UnauthorizedAccess:EC2/SSHBruteForce`

## Arquivo principal

- `prompt_guardduty_investigacao.md` — Prompt final desenvolvido durante a atividade.

## Tecnologias e serviços estudados

- Amazon GuardDuty
- Amazon EC2
- AWS CloudTrail
- Amazon VPC
- AWS Security Groups
- VPC Flow Logs

## Observação

Atividade desenvolvida para fins educacionais. Os dados utilizados no cenário são fictícios e não representam uma investigação em uma conta AWS real.
