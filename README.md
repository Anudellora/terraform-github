# Управление GitHub с Terraform

Учебный проект описывает публичный репозиторий, защиту main, доступ проверяющего и webhook. Для выполнения этапов практической работы ресурсы необходимо добавлять последовательно, проверяя каждый план; текущая конфигурация содержит все четыре ресурса.

Скопируйте `terraform.tfvars.example` в `terraform.tfvars` и замените заглушки. Создайте краткосрочный classic PAT с правом public_repo, затем введите его без отображения в терминале:

```bash
umask 077
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
terraform apply lab.tfplan
unset GITHUB_TOKEN
```

Применяйте план только после проверки. Имя нового репозитория должно быть свободно. Для существующей инфраструктуры необходим исходный state или импорт ресурсов: клонирование кода не восстанавливает состояние. State, планы, токен и URL канала нельзя публиковать.
