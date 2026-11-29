# smarthome-gitops-infra

Манифесты промышленного контура сервиса `alerts` (namespace `gitops27-prod`). За каталогом `prod/` следит Argo CD.

Ветка `main` изменяется слиянием pull request, который открывает конвейер репозитория [smarthome-gitops](https://github.com/batveta/smarthome-gitops).
Перед слиянием манифесты проверяются правилами conftest из того же репозитория.

Выпуск выполняет Argo Rollouts: 10 % подов новой версии, пауза 180 с, затем 100 %.
