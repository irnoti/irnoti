<div align="center">

<a href="https://irnoti.com"><img src="assets/hero-ru.png" alt="IRNoti: один API для SMS, OTP, звонков, почты, push, ботов и ИИ" width="100%"></a>

<a href="README.md">English</a> · <a href="README.fa.md">پارسی</a> · <a href="README.ar.md">العربية</a> · <a href="README.tr.md">Türkçe</a> · <b>Русский</b>

</div>

<div align="center">

<a href="https://irnoti.com">Сайт</a>&nbsp; | &nbsp;<a href="https://irnoti.com/docs">Документация</a>&nbsp; | &nbsp;<a href="https://irnoti.com/panel/api-keys">Получить ключ API</a>&nbsp; | &nbsp;<a href="https://irnoti.com/mcp-server">MCP-сервер</a>&nbsp; | &nbsp;<a href="mailto:support@irnoti.com">Поддержка</a>

</div>

<div align="center">

<b><a href="docs/ru/README.md">📚 Полная документация в этом репозитории по категориям</a></b> &nbsp;|&nbsp; <b><a href="docs/ru/trust.md">🔒 Доверие и безопасность данных</a></b>

</div>

**IRNoti** (Iran Notification) — коммуникационная платформа для бизнеса и разработчиков в Иране. Отправляйте коды подтверждения, запускайте колл-центр, размещайте корпоративную почту, уведомляйте пользователей приложений и используйте модели ИИ через один API и одну панель.

## Что можно создать

| Сервис | Возможности |
|---|---|
| **SMS** | Одиночная, массовая и отложенная отправка, одобренные шаблоны, отчёты о доставке, отслеживаемые короткие ссылки и телефонная книга |
| **Подтверждение по OTP** | Готовые сессии проверки с повторной отправкой, статусом и статистикой, а также коды, продиктованные голосовым звонком |
| **Звонки и VoIP** | Звонок в один клик, меню IVR, группы вызова, управление активными звонками, запись и расшифровка, кампании обзвона, SIP-аккаунты и визуальный конструктор сценариев |
| **Почта** | Транзакционные письма, корпоративные ящики на вашем домене, шаблоны, проверка на спам перед отправкой и события доставки |
| **Push-уведомления** | Push для Android, iOS и веба с темами, тегами, автоматизацией и статистикой кликов |
| **Боты** | Боты-магазины в Telegram и Bale: товары, заказы, рассылки и коды подтверждения |
| **ИИ** | Чат, изображения, видео, распознавание и синтез речи, эмбеддинги, реранжирование и модерация |

## Быстрый старт

Создайте ключ в [панели](https://irnoti.com/panel/api-keys). Начните с тестового ключа (`irn_test_…`): он бесплатный и не отправляет реальных сообщений.

<details open>
<summary><b>cURL</b></summary>

```bash
curl -X POST https://api.irnoti.com/v1/sms/send \
  -H "Authorization: Bearer $IRNOTI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-42" \
  -d '{"lineId":"sandbox","to":"09121234567","text":"Hello from IRNoti"}'
```

</details>

<details>
<summary><b>Node.js / TypeScript</b></summary>

```ts
// npm install irnoti
import { Irnoti } from 'irnoti';

const irnoti = new Irnoti({ apiKey: process.env.IRNOTI_API_KEY! });

await irnoti.sms.send({
  lineId: 'sandbox',
  to: '09121234567',
  text: 'Hello from IRNoti',
  idempotencyKey: 'order-42',
});
```

</details>

<details>
<summary><b>Python</b></summary>

```python
# pip install irnoti-sdk
import os
from irnoti import Irnoti

irnoti = Irnoti(api_key=os.environ["IRNOTI_API_KEY"])

irnoti.sms.send(
    line_id="sandbox",
    to="09121234567",
    text="Hello from IRNoti",
    idempotency_key="order-42",
)
```

</details>

<details>
<summary><b>PHP</b></summary>

```php
// composer require irnoti/sdk
$irnoti = new Irnoti\Client(getenv('IRNOTI_API_KEY'));

$irnoti->sms()->send([
    'lineId' => 'sandbox',
    'to' => '09121234567',
    'text' => 'Hello from IRNoti',
    'idempotencyKey' => 'order-42',
]);
```

</details>

<details>
<summary><b>Go</b></summary>

```go
// go get github.com/irnoti/go-sdk
c := irnoti.New(os.Getenv("IRNOTI_API_KEY"))

res, err := c.SMS.Send(ctx, &irnoti.SMSSendParams{
	LineID:         "sandbox",
	To:             "09121234567",
	Text:           "Hello from IRNoti",
	IdempotencyKey: "order-42",
})
```

</details>

Для реальной отправки возьмите ключ `irn_live_…`, уберите линию `sandbox` и пополните кошелёк. Полный справочник: [irnoti.com/docs](https://irnoti.com/docs).

## Как всё связано

<img src="assets/flow-ru.png" alt="Ваш продукт подключается через SDK, REST, MCP или WordPress к одному ключу API IRNoti и получает доступ к SMS, звонкам, почте, push, ботам и ИИ. Подписанные вебхуки возвращают результат." width="100%">

## SDK

Каждый полный SDK охватывает весь API: **318 операций в 25 ресурсах**. Все они открыты под лицензией MIT.

| Платформа | Установка | Пакет |
|---|---|---|
| [Node.js / TypeScript](https://github.com/irnoti/node-sdk) | `npm install irnoti` | <a href="https://www.npmjs.com/package/irnoti"><img src="https://img.shields.io/npm/v/irnoti?style=flat-square&color=FF3300&label=npm" alt="npm"></a> |
| [Python](https://github.com/irnoti/python-sdk) | `pip install irnoti-sdk` | <a href="https://pypi.org/project/irnoti-sdk/"><img src="https://img.shields.io/pypi/v/irnoti-sdk?style=flat-square&color=FF3300&label=PyPI" alt="PyPI"></a> |
| [PHP](https://github.com/irnoti/php-sdk) | `composer require irnoti/sdk` | <a href="https://packagist.org/packages/irnoti/sdk"><img src="https://img.shields.io/packagist/v/irnoti/sdk?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Laravel](https://github.com/irnoti/laravel-sdk) | `composer require irnoti/laravel` | <a href="https://packagist.org/packages/irnoti/laravel"><img src="https://img.shields.io/packagist/v/irnoti/laravel?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Go](https://github.com/irnoti/go-sdk) | `go get github.com/irnoti/go-sdk` | <a href="https://pkg.go.dev/github.com/irnoti/go-sdk"><img src="https://img.shields.io/github/v/tag/irnoti/go-sdk?style=flat-square&color=FF3300&label=Go" alt="Go"></a> |
| [.NET](https://github.com/irnoti/dotnet-sdk) | `dotnet add package Irnoti.Sdk` | <a href="https://www.nuget.org/packages/Irnoti.Sdk"><img src="https://img.shields.io/nuget/v/Irnoti.Sdk?style=flat-square&color=FF3300&label=NuGet" alt="NuGet"></a> |
| [Rust](https://github.com/irnoti/rust-sdk) | `cargo add irnoti` | <a href="https://crates.io/crates/irnoti"><img src="https://img.shields.io/crates/v/irnoti?style=flat-square&color=FF3300&label=crates.io" alt="crates.io"></a> |

**SDK для мобильных push-уведомлений:** [Android](https://github.com/irnoti/andriod-sdk) (Kotlin и Java, Android 6.0+) и [iOS](https://github.com/irnoti/ios-sdk) (Swift Package Manager, iOS 15+).

Нужны только SMS? Для SMS-панели есть пакеты поменьше: [Node.js](https://github.com/irnoti/node-sms-panel-api) · [Python](https://github.com/irnoti/python-sms-panel-api) · [PHP](https://github.com/irnoti/php-sms-panel-api) · [Laravel](https://github.com/irnoti/laravel-sms-panel-api) · [Go](https://github.com/irnoti/go-sms-panel-api) · [.NET](https://github.com/irnoti/dotnet-sms-panel-api) · [Rust](https://github.com/irnoti/rust-sms-panel-api)

## IRNoti в вашем ИИ-ассистенте

Через наш облачный [MCP-сервер](https://github.com/irnoti/mcp) Claude, Cursor, VS Code и другие MCP-клиенты могут проверить баланс, рассчитать цену сообщения, отправить SMS и найти нужное в документации. Устанавливать ничего не нужно. Пример для Claude Code:

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Реальные отправки оплачиваются по вашему обычному тарифу. Чтобы просматривать только документацию без входа, используйте `https://irnoti.com/mcp/public`.

## Плагины и инструменты для своего сервера

| Проект | Назначение |
|---|---|
| [**WordPress и WooCommerce**](https://github.com/irnoti/wordpress-irnoti-service) | SMS о заказах, вход по SMS, синхронизация бота-магазина, почта, чат-виджет, SEO-инструменты с ИИ и телефон в браузере |
| [**Агент Asterisk**](https://github.com/irnoti/asterisk-agent) | Подключает ваш сервер Asterisk, FreePBX или Issabel к IRNoti без открытия входящих портов |
| [**Почтовый сервер**](https://github.com/irnoti/mail-server) | Установка Postfix, Dovecot и Rspamd на Ubuntu одной командой с подключением к панели IRNoti |

## Готово к продакшену

- **Цена известна заранее:** `quote` возвращает точную стоимость до отправки.
- **Безопасные повторы:** Повторный запрос с тем же ключом идемпотентности не отправит сообщение дважды.
- **Надёжные вебхуки:** Каждое событие подписано HMAC-SHA256, а SDK проверяют подпись за вас.
- **Ограниченные ключи:** Давайте каждому ключу только нужные права и разрешайте доступ лишь с заданных IP.
- **Много клиентов:** Создавайте независимый клиент для ключа каждого заказчика из одного экземпляра SDK.

## Помощь и безопасность

- Вопросы и поддержка: [support@irnoti.com](mailto:support@irnoti.com)
- Сообщить об уязвимости конфиденциально: [security@irnoti.com](mailto:security@irnoti.com)
- Ошибки в SDK: создайте issue в репозитории этого SDK

<div align="center">
<br>
<a href="https://irnoti.com"><img src="assets/logo.png" alt="IRNoti" width="40"></a>
<br>
<sub>Для разработчиков в Иране. <a href="https://irnoti.com">irnoti.com</a></sub>
</div>
