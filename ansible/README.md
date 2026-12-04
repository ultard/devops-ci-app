# Ansible: конфигурация и деплой devops-vm

Управляющий узел — хост (macOS/Linux/WSL), управляемый — Ubuntu Server 24.04 или новее на VM (x86_64 или aarch64).
На Apple Silicon VirtualBox гостевая ОС только arm64, поэтому роль `base` принимает `aarch64`
и выбирает архитектуру Docker-репозитория автоматически.
Все команды выполняются из каталога `ansible/`.

## Структура

```
ansible/
├── ansible.cfg              # force_handlers, pipelining, inventory по умолчанию
├── requirements.yml         # зафиксированные коллекции
├── inventory/
│   ├── bootstrap.ini        # первичный запуск: student + пароль
│   └── prod.ini             # последующие запуски: devops + ключ
├── group_vars/all.yml       # образ GHCR, полный SHA (app_tag), порты
├── site.yml                 # основной плейбук: base → ssh → nginx → app
├── verify.yml               # read-only аудит, ничего не меняет
└── roles/
    ├── base/                # Ubuntu 24.04+ (amd64/arm64), пакеты, официальный репозиторий Docker
    ├── ssh/                 # пользователь devops, ключ, sudo, hardening SSH, UFW
    ├── nginx/               # reverse proxy на 127.0.0.1:5000, проверка nginx -t
    └── app/                 # docker_image, docker_container, /health
```

## Первоначальная подготовка

```bash
brew install ansible            # или: sudo apt install -y ansible
ansible --version               # ansible-core >= 2.16
ansible-galaxy collection install -r requirements.yml
```

Ключ `~/.ssh/devops_vm` (с пустой парольной фразой или загруженный в ssh-agent) должен существовать.
Проверка:

```bash
ssh-keygen -y -P "" -f ~/.ssh/devops_vm >/dev/null && echo "no passphrase" || echo "passphrase set"
```

Для первичного запуска по паролю нужен `sshpass` (`brew install hudochenkov/sshpass/sshpass` на macOS).
Если его нет, скопируйте ключ заранее и уберите `--ask-pass`:

```bash
ssh-copy-id -i ~/.ssh/devops_vm.pub student@192.168.64.5
```

Перед запуском поправьте IP в обоих inventory-файлах, на фактический Host-only адрес VM.

## Порядок запуска

1. Проверка без обращения к VM:

   ```bash
   ansible-inventory -i inventory/bootstrap.ini --graph
   ansible-playbook -i inventory/bootstrap.ini site.yml --syntax-check
   ansible-playbook site.yml --syntax-check
   ```

2. Первичный запуск (bootstrap, от `student`, интерактивный ввод пароля один раз):

   ```bash
   ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
   ```

3. Повторный запуск (prod, по ключу, без ввода):

   ```bash
   ansible-playbook site.yml
   ```

   Ожидается `changed=0, failed=0`.

4. Аудит результата (read-only, можно запускать из CI):

   ```bash
   ansible-playbook verify.yml
   ```

Если первичный запуск упал, определите, каким inventory повторять:

```bash
ssh -i ~/.ssh/devops_vm -o BatchMode=yes devops@192.168.64.5 "sudo -n true" \
  && echo "use prod" || echo "use bootstrap"
```

## Смена версии приложения

В конвейере задание `deploy` передаёт SHA коммита через `-e "app_tag=$GITHUB_SHA"`:
переменная из `-e` имеет наивысший приоритет, поэтому `group_vars/all.yml` при деплое не меняется.
Значение ниже используется только при ручном запуске плейбука.

Версия задаётся только переменной `app_tag` в `group_vars/all.yml` — полный SHA коммита,
для которого CI опубликовал образ в GHCR (тег `latest` не используется). Проверить наличие тега:

```bash
TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:ultard/devops-ci-app:pull" | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  https://ghcr.io/v2/ultard/devops-ci-app/manifests/<SHA>
```

Ожидается `200`. Если тег не опубликован, плейбук упадёт на задаче `Pull reviewed application image`
до изменения контейнера, и текущая версия продолжит работать.

## Текущие значения

| Параметр | Значение |
|---|---|
| Образ | `ghcr.io/ultard/devops-ci-app` |
| Тег (`app_tag`) | `4aed25b50e62983fbab5488873c37348d86452b0` (последний зелёный push в `main`) |
| Порт контейнера | `127.0.0.1:5000` |
| Health endpoint | `/health` → `{"status": "ok"}` |
| Внешний вход | Nginx, порт 80; SSH — порт 22 (UFW) |

## Идемпотентность и восстановление

- `docker_image` не перекачивает уже загруженный SHA; `docker_container` пересоздаёт контейнер только при расхождении.
- Конфиги Nginx и SSH пишутся из шаблонов; handlers выполняются только при изменении.
- `force_handlers = True` гарантирует выполнение уже уведомлённых handlers, даже если поздняя задача упала.
- Любое ручное изменение на VM откатывается повторным запуском `site.yml`.
