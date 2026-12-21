<div align="center">

<!-- Language Switcher -->
<p align="right">
  <a href="README.md">English</a> | <strong>Русский</strong>
</p>

# PACS Orbyte System

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://en.wikipedia.org/wiki/C++"><img src="https://img.shields.io/badge/C%20%2F%20C++-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C/C++"></a>
  <a href="https://en.wikipedia.org/wiki/Bare-metal_programming"><img src="https://img.shields.io/badge/Bare_Metal-991B1B?style=for-the-badge&logo=cpu&logoColor=white" alt="Bare Metal"></a>
  <a href="https://en.wikipedia.org/wiki/Printed_circuit_board"><img src="https://img.shields.io/badge/PCB_Design-166534?style=for-the-badge&logo=probot&logoColor=white" alt="PCB Design"></a>
  <a href="https://en.wikipedia.org/wiki/RS-485"><img src="https://img.shields.io/badge/RS--485-475569?style=for-the-badge" alt="RS-485"></a>
  <a href="https://en.wikipedia.org/wiki/Ethernet"><img src="https://img.shields.io/badge/Ethernet-0284C7?style=for-the-badge" alt="Ethernet"></a>
  <a href="https://en.wikipedia.org/wiki/Computer_vision"><img src="https://img.shields.io/badge/Computer_Vision-7C3AED?style=for-the-badge&logo=opencv&logoColor=white" alt="Computer Vision"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-334155?style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="#части-проекта">Части проекта</a> •
  <a href="#описание">Описание</a> •
  <a href="#архитектура-проекта">Архитектура</a> •
  <a href="#сценарий-работы-системы">Сценарий работы</a> •
  <a href="#ветка-20-в-разработке">Ветка 2.0</a> •
  <a href="#лицензия">Лицензия</a>
</p>

</div>

**PACS Orbyte System** — open-source pet-проект программно-аппаратного комплекса СКУД (Система контроля и управления доступом) с мультимодальной верификацией (распознавание лиц, QR-коды, RFID).

> **Статус проекта:** в открытом доступе представлена ветка **MVP**. Production-ветка (**2.0**) существенно отличается по архитектуре и стеку, находится в разработке и на данный момент закрыта.

Проект разделён на независимые репозитории по зонам ответственности. Данный репозиторий является обзорным — детальная документация, протоколы, исходный код и инструкции по сборке находятся внутри репозиториев соответствующих компонентов.

---

## Части проекта

| Компонент | Стек | Назначение | Репозиторий |
| :--- | :--- | :--- | :--- |
| **Orbyte System** *(текущий)* | — | Главный обзорный репозиторий и общая документация | [`orbyte-system`](https://github.com/BOD1KK/orbyte-server-app) |
| **Orbyte Server** | Python, FastAPI, Flask, Socket.IO, SQLite, ONNX, OpenCV | Центральный сервер, CV-сервис, API, веб-портал, аналитика и оркестрация устройств | [`orbyte-server`](https://github.com/BOD1KK/orbyte-server) |
| **Orbyte Gateway** | Bare-metal STM32, C, UDP/IP, RS-485 | Протокольный шлюз связи `Binary UDP/IP ↔ Binary RS-485` с телеметрией | [`orbyte-gateway`](https://github.com/BOD1KK/AcuLiteV1_firmware) |
| **Orbyte Turnstile** | RTOS ESP32-C6, C/C++, RS-485 | Прошивка демо-стенда турникета (со встроенным RFID-считывателем) | [`orbyte-turnstile`](https://github.com/BOD1KK/pacs_orbyte_turnslite_firmware) |
| **Orbyte Client** | Python, PyQt6, REST, WebSocket (Socket.IO) | Кроссплатформенное АРМ* поста охраны | [`orbyte-client`](https://github.com/BOD1KK/orbyte-client) |

*\* АРМ — автоматизированное рабочее место.*

---

## Описание

Комплекс объединяет серверную логику, веб-интерфейс, десктопное приложение охраны и собственную аппаратную периферию:

* **Мультимодальная верификация:** поддержка прохода по лицу (с антиспуфингом), динамическому QR-коду и RFID-метке.
* **Веб-портал:** 3 уровня доступа (администратор, преподаватель, студент), управление группами и расписанием, аналитика посещаемости, генерация PDF-отчётов и мобильный пропуск с QR-кодом.
* **Пост охраны (АРМ):** контроль точки прохода в реальном времени, вывод живого RTSP-потока, телеметрия канала и ручное управление турникетом.
* **Аппаратный уровень:** собственный шлюз на STM32 (`UDP/IP ↔ RS-485`) и демо-стенд турникета на ESP32-C6 с RFID-считывателем, соленоидным замком, датчиком Холла, датчиком присутствия и LED-индикацией.

---

## Архитектура проекта

```mermaid
flowchart LR
    subgraph Hardware ["Hardware"]
        CAM["RTSP IP-cameras"]
        HUB["Gateway (STM32)"]
        TURN["Turnstiles (ESP32-C6)"]
    end

    subgraph Core ["Main Server"]
        API["Main server app"]
        MC["CV-service"]
    end

    subgraph Clients ["Clients"]
        US["Users (Web)"]
        USS["Security (Desktop App)"]
    end

    API <--> |"HTTP(S)"| MC
    US <--> |"HTTP(S)"| API
    USS <--> |"REST / WebSocket (Socket.IO)"| API
    API <--> |"binary UDP/IP"| HUB
    HUB <--> |"binary RS-485"| TURN
    CAM --> |"RTSP"| USS
    CAM --> |"RTSP"| API
```

### Сценарий работы системы

1. **Триггер:** на турникете фиксируется событие — поднесена RFID-метка либо сработал датчик присутствия для проверки кадра с камеры (распознавание лица или QR-пропуска).
2. **Транспорт:** контроллер турникета передаёт событие по шине RS-485 на шлюз STM32, который пересылает его на сервер по UDP.
3. **Верификация:** сервер проверяет права доступа (по RFID, QR-токену или через запрос к CV-сервису по кадру с RTSP-камеры) и принимает решение.
4. **Исполнение и аудит:** при успешной проверке на турникет уходит команда открытия, а после подтверждения прохода (или таймаута) событие логируется в БД; результат проверки (разрешение или отказ) и телеметрия в реальном времени отображаются в АРМ охраны.

---

## Ветка 2.0 (в разработке)

Текущая ветка (MVP) создавалась как практический проект для отработки базовых узлов комплекса. В её основе лежит централизованная модель, где сервер одновременно отвечает за логику, управление железом и биометрию — это создаёт единую точку отказа (SPOF) и усложняет масштабирование.

Поскольку перестроить такую архитектуру точечным рефакторингом нецелесообразно, параллельно разрабатывается **ветка 2.0 (production)** с пересмотренными принципами:

* **Децентрализация:** принятие решений о доступе переносится на уровень контроллеров. Сервер отвечает за настройку, синхронизацию данных и аудит, но его недоступность больше не останавливает работу проходных.
* **Отраслевые протоколы:** переход с кастомного обмена на **OSDP** (поверх RS-485) и, опционально, поддержку **Wiegand** для совместимости со сторонним оборудованием.
* **Edge-верификация (NPU):** вынос распознавания лиц с центрального сервера на локальные аппаратные узлы со встроенным NPU (например, на базе SoC **Rockchip**).
* **Воспроизводимый Open Hardware:** переработка считывателей и исполнительных устройств так, чтобы любой желающий мог собрать их самостоятельно, отправив готовые производственные файлы (Gerber, BOM) и документацию на фабрику. Планируется модульная линейка устройств (RFID-считыватель, модуль верификации по лицу, контроллеры и исполнительные механизмы) для гибкой сборки точки прохода под конкретные задачи.

---

## Лицензия

Исходный код проекта распространяется под лицензией **MIT** (см. файл [`LICENSE`](LICENSE)).

> **Примечание по сторонним зависимостям:** лицензия MIT применяется к исходному коду Orbyte. Предобученные веса нейросетей и отдельные сторонние библиотеки (в частности, **PyQt6**, распространяемый под GPL v3) регулируются лицензиями их правообладателей — подробности указаны в соответствующих репозиториях компонентов.
