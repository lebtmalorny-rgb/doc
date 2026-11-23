# Отчет ИФТ Platform V Stack

## Содержание

- [1. Общие сведения](#general)
- [2. Участники испытаний](#participants)
- [3. Описание тестовой среды](#environment)
- [4. Установка BI.Zone](#installation)
- [5. Результаты тестирования](#results)
- [6. Заключение](#conclusion)

<a id="general"></a>

## 1. Общие сведения

<table>
  <tbody>
    <tr><td><strong>Solution / Команда</strong></td><td>OST</td></tr>
    <tr><td><strong>Релиз</strong></td><td><a href="https://project.sbertech.ru/sbt/erp/productVersion/OSt.8/main">1.0.2 — карточка релиза</a></td></tr>
    <tr><td><strong>Состав релиза</strong></td><td><strong>Репозитории:</strong><br><code>sberlinux-9-for-x86_64-classic-rpms</code><br><code>sberlinux-9-for-x86_64-pvs-rpms</code><br><br><strong>Артефакт:</strong><br><code>HYRV-1.0-20261028.1710-kvm-cloud.qcow2</code></td></tr>
    <tr><td><strong>Стенд тестирования</strong></td><td>SBT_UN</td></tr>
    <tr><td><strong>Планируемые сроки тестирования</strong></td><td>20.11.2026–20.11.2026</td></tr>
    <tr><td><strong>Фактические сроки тестирования</strong></td><td>20.11.2026–20.11.2026</td></tr>
  </tbody>
</table>

<a id="participants"></a>

## 2. Участники испытаний

| Сотрудник | Роль |
| --- | --- |
| Сергей Манюкевич | Владелец продукта |
| Юхатсков Сергей | DevOps |
| Трихунков Михаил | Разработчик |
| Абдыев Араз | Инженер по тестированию |

<a id="environment"></a>

## 3. Описание тестовой среды

### 3.1. Версии дистрибутивов, включая зависимости

| № | Наименование | Версия | Ссылка на дистрибутив | Релиз | hashcommit_sha256 | hashcommit_md5 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Platform V Stack | 1.0.2 | — | 1.0.2 | — | — |

### 3.2. Структура стенда

| Параметр | Значение |
| --- | --- |
| Вычислительные ресурсы | 2 vCPU |
| Оперативная память | 4 GB RAM |
| Накопитель | 32 GB SSD |

### 3.3. Программное обеспечение стенда

Platform V Stack, сборка `HYRV-1.0-20261028.1710`.

### 3.4. Общие сведения по КТС

| Наименование компоненты | ИФТ | ОС | Версия СПО | Конфигурация | Fix packs | Патчи | ПСИ | ПРОМ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Platform V Stack | HYRV | HYRV | Platform V Stack 1.0.2 | 2 vCPU; 4 GB RAM; 32 GB SSD | — | — | — | — |
| bzsenagent | — | — | — | — | — | — | — | — |

<a id="installation"></a>

## 4. Установка BI.Zone

### 4.1. Параметры установки

| Переменная окружения | Значение |
| --- | --- |
| `BZAUTHORITYSERVICE` | `edr.cs.sbt:9992` |
| `BZSENSORSSERVICE` | `edr.cs.sbt:9991` |
| `BZPOLLINGPERIOD` | `300s` |
| `BZDIALTIMEOUT` | `10s` |
| `BZLOGLEVEL` | `debug` |

### 4.2. Команда установки

```bash
export BZAUTHORITYSERVICE=edr.cs.sbt:9992\
BZSENSORSSERVICE=edr.cs.sbt:9991 \
BZPOLLINGPERIOD=300s\
BZDIALTIMEOUT=10s \
BZLOGLEVEL=debug && \
dnf install -y https://repo.infra.sbt/trusted_repo/EDR/Linux/bz_sensors_agent-x64-bz_soc.rpm
```

<a id="results"></a>

## 5. Результаты тестирования

### 5.1. Зафиксированные результаты

| Проверка | Результат |
| --- | --- |
| Инсталляция компонента BI.Zone | Выполнена успешно |
| Работа EDR-агента | Работает стабильно, ошибок не наблюдается |

### 5.2. Состояние службы BI.Zone Sensors Agent

```text
systemctl status bzsenagent.service
● bzsenagent.service - BI.Zone Sensors Agent
Loaded: loaded (/usr/lib/systemd/system/bzsenagent.service; enabled; preset: disabled)
Drop-In: /etc/systemd/system/bzsenagent.service.d
└─sp_override.conf
Active: active (running) since Fri 2026-11-20 09:42:59 UTC; 7min ago
Main PID: 911 (bzsenagent)
Tasks: 10 (limit: 22715)
Memory: 596.6M (peak: 819.8M)
CPU: 11.536s
CGroup: /system.slice/bzsenagent.service
└─911 /opt/BI.Zone/Sensors/Agent/bzsenagent
```

<a id="conclusion"></a>

## 6. Заключение

Инсталляция компонента BI.Zone выполнена успешно. EDR-агент работает стабильно, ошибок не наблюдается.
