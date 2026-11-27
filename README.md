# VPN Server Setup

Короткая инструкция для заказчика.

## Простые команды

### Первый запуск на управляющей Ubuntu

Эта команда готовит Ubuntu, создаёт SSH-ключ, скачивает репозиторий, ставит
локальный Ansible, затем спросит роль и IP сервера и запустит deploy:

```bash
wget -qO- https://raw.githubusercontent.com/kaktusus44/VPN/main/scripts/bootstrap-ubuntu-control | bash
```

### Если репозиторий уже скачан

```bash
cd ~/VPN
git pull
```

### Поменять IP на работающем сервере

Одной командой с уже подготовленной управляющей Ubuntu (обновит репозиторий):

```bash
wget -qO- https://raw.githubusercontent.com/kaktusus44/VPN/main/scripts/bootstrap-ubuntu-control | bash -s -- --rotate
```

Если окружение уже готово и репозиторий обновлён:

```bash
scripts/rotate-endpoint
```

Скрипт спросит роль и IP сервера, пользователя SSH. Порт и ранее созданный ключ
подставляются автоматически. Затем предложит выбрать, что меняем: адрес подключения к VPN, адрес
выхода в интернет или оба. Не выбранный адрес сохраняется.
Обновит конфигурации и клиентские файлы, сохранив ключи и UUID. Если изменился входной IP,
импортируйте обновлённые профили на клиентах. [Подробности](docs/change-ip.md).

### Развернуть VPN

```bash
cd ~/VPN
scripts/deploy-server
```

Скрипт спрашивает роль (`main`/`reserve`), IP, число Amnezia-ключей и дополнительные proxy.
Перед установкой можно добавить IPv4 от хостера, выбрать разные входной/выходной IP
и отключить IPv6-выход VPN (по умолчанию включена блокировка).

Сначала устанавливается только VPN и выдаются клиентские ссылки. Копии конфигураций
сохраняются в `exports/<IP>/`. Затем скрипт предлагает установить мониторинг:
отказ успешно завершает первую фазу. В конце предлагается безопасно отключить
SSH-пароль после проверки отдельного входа по ключу.

```bash
scripts/deploy-server --phase core main 1.2.3.4
scripts/deploy-server --phase monitoring main 1.2.3.4
scripts/deploy-server --phase exporter main 1.2.3.4
```

Подробности, параметры автоматизации и ограничения клиентского IPv6:
[Две фазы установки](docs/two-phase-install.md).

Мониторинг main включает Prometheus, Alertmanager, Grafana и отдельный Xray-exporter.
Grafana доступна через nginx HTTPS + Basic Auth; Alertmanager — на порту `9443`,
Prometheus — на `9445`. У Xray-exporter отдельный дашборд с TCP-соединениями,
клиентскими IP, ASN и организациями провайдеров. UUID может быть общим.

Если proxy выбраны, итоговый вывод содержит ссылку MTProto вида
`https://t.me/proxy?...` и/или URL HTTP CONNECT proxy. Они также сохраняются на
VPS в `/var/lib/vpn/proxy-access.txt`. MTProto по умолчанию использует
`9444/tcp` (порт `9443` уже занят Alertmanager), Tinyproxy — `8888/tcp` и
пользователя `proxyuser`. Секреты генерируются на VPS и сохраняются при обычном
повторном deploy. При обновлении старой установки пароль Dante/SOCKS5 переносится
в Tinyproxy автоматически, после чего Dante, старое правило `1080/tcp` и старый
файл экспорта удаляются.

Запуск с заранее заданным числом клиентов:

```bash
VPN_CLIENT_COUNT=100 scripts/deploy-server main 1.2.3.4
```

Запуск с MTProto и HTTP CONNECT proxy:

```bash
VPN_CLIENT_COUNT=100 \
VPN_INSTALL_MTPROTO=yes \
VPN_INSTALL_HTTP_PROXY=yes \
scripts/deploy-server main 1.2.3.4
```

Для полностью безвопросного `main` deploy с алертами:

```bash
VPN_NONINTERACTIVE=1 VPN_INSTALL_MONITORING=yes \
VPN_CLIENT_COUNT=100 \
VPN_TELEGRAM_ALERTS=true \
VPN_TELEGRAM_BOT_TOKEN='<bot-token>' \
VPN_TELEGRAM_CHAT_ID='-1001234567890' \
VPN_GRAFANA_ADMIN_PASSWORD='<strong-password>' \
VPN_GRAFANA_BASIC_AUTH_PASSWORD='<strong-password>' \
VPN_ALERTMANAGER_BASIC_AUTH_PASSWORD='<strong-password>' \
VPN_RESERVE_IP='5.6.7.8' \
scripts/deploy-server main 1.2.3.4
```

Если VPS не может читать `https://apt.grafana.com` напрямую, скачайте Grafana
`.deb` на управляющей машине и передайте путь через `VPN_GRAFANA_DEB_PATH`:

```bash
curl -fsSL -o /tmp/grafana.deb \
  https://dl.grafana.com/grafana/release/13.2.1/grafana_13.2.1_33191028959_linux_amd64.deb
VPN_GRAFANA_DEB_PATH=/tmp/grafana.deb scripts/deploy-server main 1.2.3.4
```

### Удалить то, что развернули

```bash
cd ~/VPN
scripts/destroy-server
```

Скрипт сам спросит роль и IP сервера, затем попросит ввести `DESTROY`.

Запуск с заранее заданным числом клиентов:

```bash
VPN_RESET_CONFIRM=DESTROY scripts/destroy-server main 1.2.3.4
```

Destroy удаляет управляемые VPN services/configs/packages и `/var/lib/vpn`.
Он не удаляет SSH server, `/root/.ssh/authorized_keys` и локальный приватный
ключ Ansible.

### Удалить и сразу развернуть заново

```bash
cd ~/VPN
VPN_RESET_CONFIRM=DESTROY VPN_CLIENT_COUNT=100 scripts/redeploy-server 1.2.3.4 main
```

В итоговом выводе `redeploy-server` тоже показывает общее время выполнения
после ввода всех параметров и подтверждения `DESTROY`.

### Развернуть reserve отдельно

Если `main` уже поднят, новый reserve VPS можно развернуть отдельной командой.
Сначала добавьте тот же публичный Ansible SSH-ключ `~/.ssh/vpn_ansible.pub` в
`/root/.ssh/authorized_keys` на reserve VPS.

Затем на управляющей Ubuntu:

```bash
cd ~/VPN
git pull
VPN_CLIENT_COUNT=100 scripts/deploy-server reserve 5.6.7.8
```

Скрипт спросит IP `main` для monitoring. Можно передать его без вопроса:

```bash
VPN_MAIN_IP=1.2.3.4 VPN_CLIENT_COUNT=100 scripts/deploy-server reserve 5.6.7.8
```

Замените `1.2.3.4` на IP main, а `5.6.7.8` на IP reserve. Этот запуск поставит
VPN services и exporters на reserve, откроет exporter-порты `9100` и `9187`
только для IP main, затем перерендерит Prometheus на `main`, чтобы он начал
скрейпить обе ноды. VPN core и клиентские ключи на `main` не изменяются.

После обновления `main` метрики второго сервера появятся в Prometheus targets:
`node` для `:9100` и `vpn-custom-exporter` для `:9187`, с labels `role="reserve"`
и `server="vpn-reserve"`.

Проверить, что Prometheus подтянул reserve:

```bash
ssh -i ~/.ssh/vpn_ansible root@1.2.3.4
curl -s http://127.0.0.1:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, server: .labels.server, role: .labels.role, health: .health}'
```

## Что сделать при создании VPS

1. Откройте свою Ubuntu-машину.
2. Выполните bootstrap-команду из раздела "Первый запуск".
3. Скопируйте публичный SSH-ключ, который появится в выводе.
4. При создании VPS у провайдера добавьте этот SSH-ключ для `root` на каждом
   целевом сервере: main и, если уже есть, reserve.
5. Если VPS уже создан без ключа, bootstrap покажет готовую команду. Скопируйте
   её целиком и выполните в консоли VPS под `root`.
6. Вернитесь в Ubuntu, нажмите Enter, укажите роль и IP сервера.

Обычному пользователю не нужно вручную запускать `ansible-playbook`,
указывать `inventories/test/hosts.yml` или отдельно запускать `check-server`.

## Технические заметки

Повторяемое развёртывание VPN-серверов `main` и `reserve`.

Основной VPN: AmneziaWG.
Резервный канал: Xray / VLESS / Reality.
DNS: Unbound только внутри VPN.
Мониторинг: отдельный слой.

Подробная инструкция для Ubuntu:
[docs/ubuntu-control-machine.md](docs/ubuntu-control-machine.md).

## Первый тестовый сервер

`108.165.33.37` — первый чистый тестовый сервер.

Preflight от 2026-08-30:

- Ubuntu 24.04.4 LTS
- kernel `6.8.0-111-generic`;
- снаружи найден только SSH на `22/tcp`;
- UFW установлен, но выключен;
- AmneziaWG, Xray, Unbound, fail2ban, nginx и monitoring stack не найдены.

Не храните SSH-пароли в репозитории. Лучше добавить сгенерированный ключ
`~/.ssh/vpn_ansible.pub` у VPS-провайдера при создании сервера и дальше
подключаться через SSH-ключ.

## Структура репозитория

```text
inventories/
  test/hosts.yml
  prod/hosts.yml
group_vars/
  all.yml
  vpn_servers.yml
host_vars/
  vpn-test-1.yml
playbooks/
  preflight.yml
  vpn-core.yml
  connect-reserve-monitoring.yml
  monitoring-agents.yml
  monitoring.yml
  validate.yml
  roles/
  base/
  firewall/
  fail2ban/
  amneziawg/
  unbound_dns/
  xray_reality/
  vpn_clients/
  monitoring_agent/
  monitoring_stack/
  alerting/
  validation/
scripts/
  bootstrap-ubuntu-control
  check-server
  export-client-links
  compare-server-configs
  rotate-endpoint
  deploy-server
  destroy-server
  redeploy-server
docs/
  ubuntu-control-machine.md
  runbook.md
  export-file-contract.md
```

## Формат экспорта

Основной экспорт — простой текстовый файл. Одна строка — один готовый артефакт
для клиента:

```text
client-001 main amneziawg <ready-client-link>
client-001 main vless_xhttp vless://...
client-001 main vless_tcp vless://...
```

Порядок полей:

```text
client_id server_role protocol ready_link
```

## Monitoring

Мониторинг — отдельный слой. VPN-сервер должен отдавать host metrics,
AWG metrics и проектные VPN health metrics. Алерты лучше отправлять через
Prometheus alert rules и Alertmanager, а не прямой Telegram-логикой внутри
exporter.
