# terraform-github

Управление ресурсами GitHub средствами Terraform (IaC).

## Что создаётся

- публичный репозиторий `devops-terraform-lab`;
- правило защиты ветки `main` (1 одобрение, сброс stale-одобрений, enforce admins);
- webhook на события `issues` и `pull_request`.

## Требования

- Terraform >= 1.6.0
- Провайдер `integrations/github` 6.7.5
- Токен GitHub (classic) с правами `public_repo`, `read:org`, `read:discussion`

## Настройка

1. Скопируйте пример переменных:

```bash
cp terraform.tfvars.example terraform.tfvars