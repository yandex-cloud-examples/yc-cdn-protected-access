# Организация защищенного доступа к контенту в Yandex Cloud CDN

Создайте веб-сайт, который будет генерировать подписанные ссылки с [защищенным токеном](https://yandex.cloud/ru/docs/cdn/concepts/secure-tokens) на контент, распространяемый через [Cloud CDN](https://yandex.cloud/ru/docs/cdn/). Доступ к контенту по такой ссылке будет разрешен только в течение пяти минут с момента получения ссылки и только тому пользователю, для которого ссылка была сгенерирована.

Веб-сайт будет развернут на [виртуальной машине](https://yandex.cloud/ru/docs/compute/concepts/vm), созданной из публичного образа [LAMP](https://yandex.cloud/ru/marketplace/products/yc/lamp) с предустановленным веб-сервером [Apache HTTP Server](https://httpd.apache.org/). Сайт будет доступен по доменному имени, делегированному в [Yandex Cloud DNS](https://yandex.cloud/ru/docs/dns/), для которого в [Yandex Certificate Manager](https://yandex.cloud/ru/docs/certificate-manager/) будет выпущен TLS-сертификат.

Настройка описана в [практическом руководстве](https://yandex.cloud/ru/docs/cdn/tutorials/protected-access-to-content/). В репозитории хранятся конфигурационные файлы для развертывания инфраструктуры с помощью Terraform:
* `yc-cdn-secure-token.tf` — манифест Terraform для создания облачной инфраструктуры.
* `yc-cdn-secure-token.auto.tfvars` — файл с пользовательскими данными.

При создании CDN-ресурса Terraform включает [экранирование источников](https://yandex.cloud/ru/docs/cdn/concepts/origins-shielding). За это отвечает параметр `shielding = "1"`. В день включения экранирования [взимается плата за полный месяц](https://yandex.cloud/ru/docs/cdn/pricing).

> [!WARNING]
> Cloud CDN [проверяет конфигурацию CDN-ресурса](https://yandex.cloud/ru/docs/cdn/concepts/resource#configuration-validation) перед применением. Если команда `terraform apply` завершилась с ошибкой `FailedPrecondition` и сообщением `resource version has not passed config validation`, проверьте состояние ресурса перед повторным запуском.
>
> 1. В [консоли управления](https://console.yandex.cloud/link/cdn) откройте CDN-ресурс. Дождитесь окончания проверки и убедитесь, что конфигурация применена без ошибок, а на вкладке **Экранирование источников** указан статус `Active`.
> 1. Выполните `terraform plan`, чтобы узнать, какие ресурсы осталось создать или изменить.
> 1. Если CDN-ресурс настроен верно и Terraform предлагает заменить его только из-за метки `tainted`, снимите метку командой `terraform untaint yandex_cdn_resource.my-resource`. Команда изменит только состояние Terraform. Снова выполните `terraform plan` и убедитесь, что Terraform больше не предлагает заменить CDN-ресурс.
>
> Если Terraform успел сохранить выходное значение `cdn_validation_notice`, команда `terraform output cdn_validation_notice` выведет эту инструкцию на английском языке.

## Доступ к бакету

Используйте отдельный бакет. Для файлов из репозитория укажите `index_file_path = "index.html"` и `content_file_path = "image.png"`. В генераторе подписанных ссылок присвойте переменной `$path` значение `/image.png`.

Для хостинга Terraform открывает доступ на чтение объектов и их списка в пустом бакете. Перед загрузкой файлов Terraform применяет [политику доступа](https://yandex.cloud/ru/docs/storage/operations/buckets/policy). С экранирующих серверов Cloud CDN можно читать объекты и их список. Для работы через консоль управления и Terraform предусмотрены отдельные правила.

Для управления бакетом, его политикой и файлами Terraform использует один статический ключ. Сервисный аккаунт получает `storage.editor` на каталог и `storage.configurer` только на бакет примера. В правиле `allow-terraform` поле `CanonicalUser` содержит идентификатор этого аккаунта. Правило разрешает `s3:*` в пределах прав IAM этого аккаунта только для бакета и двух объектов. При повторном `terraform plan` провайдер читает настройки бакета и метки объектов, а при удалении запрашивает список версий. Учетной записи, от имени которой вы запускаете Terraform, нужны права на [настройку публичного доступа](https://yandex.cloud/ru/docs/storage/operations/buckets/bucket-availability) и [назначение ролей на бакет](https://yandex.cloud/ru/docs/storage/operations/buckets/iam-access).

> [!WARNING]
> **Ошибка при первом чтении политики бакета**
>
> При первом чтении политики бакета провайдер может вернуть пустую строку, даже если политика уже применена. В этом случае команда `terraform apply` завершится с ошибкой `Provider produced inconsistent result after apply` для ресурса `yandex_storage_bucket_policy.cdn-access-policy`. В сообщении об ошибке для поля `.policy` указано `cty.StringVal("")`.
>
> 1. В консоли управления [просмотрите политику доступа](https://yandex.cloud/ru/docs/storage/operations/buckets/policy#view-policy) и сравните ее с правилами в файле `yc-cdn-secure-token.tf`. Проверьте, есть ли в бакете объекты.
>
> 1. Если в бакете есть объекты, а политика отсутствует или отличается от заданной, [закройте публичный доступ](https://yandex.cloud/ru/docs/storage/operations/buckets/bucket-availability) к объектам и их списку. Затем [восстановите правила](https://yandex.cloud/ru/docs/storage/operations/buckets/policy#apply-policy).
>
> 1. Выполните `terraform plan`. Если политика совпадает с заданной и Terraform предлагает заменить ее только из-за метки `tainted`, снимите метку командой `terraform untaint yandex_storage_bucket_policy.cdn-access-policy`. Снова выполните `terraform plan`.
>
> 1. Если остались ресурсы, которые нужно создать или изменить, повторите `terraform apply` и проверьте план перед подтверждением. Подтверждайте замену политики только для пустого бакета. При замене Terraform сначала удаляет политику, и файлы могут стать общедоступными.

[Проверьте доступ](https://yandex.cloud/ru/docs/cdn/tutorials/protected-access-to-content/terraform#check) к одному и тому же файлу. Он должен открываться по действующей подписанной ссылке CDN. Прямые запросы без авторизации к сайту бакета и к S3 API должны возвращать `403 Forbidden`.

## Обновление и удаление

* При обновлении выполните `terraform plan`. Убедитесь, что Terraform сохраняет загрузочный SSD `yandex_compute_disk.boot-disk` объемом 20 ГБ и ВМ `yandex_compute_instance.mywebserver`. Если на бакет уже назначена роль `storage.configurer`, сохраните в `members` всех ее получателей. Если план предлагает удалить диск, ВМ или политику непустого бакета, не применяйте изменения.
* Если прежняя политика блокирует `terraform plan` с ошибкой `AccessDenied`, [измените действующую политику](https://yandex.cloud/ru/docs/storage/operations/buckets/policy#apply-policy) в консоли управления. Добавьте правило `allow-terraform` из манифеста с [идентификатором сервисного аккаунта](https://yandex.cloud/ru/docs/iam/operations/sa/get-id) и фактическими именами бакета и объектов. Сохраните остальные правила. Повторите `terraform plan`.
* Перед удалением убедитесь, что в бакете нет посторонних объектов. Проверьте план командой `terraform plan -destroy` и выполните `terraform destroy` в директории с исходными файлами конфигурации. Terraform удалит файлы до удаления политики. Если снять политику вручную раньше, файлы станут общедоступными.
