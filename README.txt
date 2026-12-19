OctoGram: сборка через GitHub (проще, чем на своём ПК)

Файлы в архиве:
  octogram.patch                  переименование + исправление перемешивания музыки
  .github/workflows/build-windows.yml  сборка на серверах GitHub
  OctoGram-Glass.tdesktop-theme   стеклянная тема (ставится отдельно, перетащить в чат)

Шаги (в вашем форке OctoGram на github.com):
 1. Settings -> Secrets and variables -> Actions -> New repository secret:
    API_ID и API_HASH (ваши, с my.telegram.org).
 2. Add file -> Upload files: загрузите в КОРЕНЬ форка octogram.patch и папку .github
    (из архива). Нажмите Commit changes. Патч применяется автоматически при сборке.
 3. Actions -> Build OctoGram (Windows x64) -> Run workflow.
 4. Через 2-4 часа в конце запуска, внизу страницы, раздел Artifacts: скачайте OctoGram-win64.

Не проверялось: файл сборки написан по инструкции AyuGram, ни разу не запускался.
