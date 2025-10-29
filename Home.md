# Inteligentny System Kontroli Dostępu IoT

## Spis treści

1. [Przegląd projektu](#przegląd-projektu)
2. [Architektura systemu](#architektura-systemu)
3. [Funkcjonalności](#funkcjonalności)
4. [Komponenty systemu](#komponenty-systemu)
   - [Frontend](#frontend)
   - [Backend API](#backend-api)
   - [Baza danych PostgreSQL](#baza-danych-postgresql)
   - [Moduły Raspberry Pi](#moduły-raspberry-pi)
5. [Technologie](#technologie)
6. [Instalacja i konfiguracja](#instalacja-i-konfiguracja)
7. [Schemat bazy danych](#schemat-bazy-danych)
8. [Bezpieczeństwo](#bezpieczeństwo)
9. [Autorzy](#autorzy)

---

## Przegląd projektu

Projekt realizowany w ramach przedmiotu **Internet Rzeczy** na studiach. System stanowi kompleksowe rozwiązanie do zarządzania dostępem w inteligentnych budynkach biurowych, łączące trzy metody uwierzytelniania:

- **RFID** - karty dostępowe
- **Biometria** - czytniki linii papilarnych
- **Kody QR** - tymczasowe dostępy i rezerwacje

System umożliwia również rezerwację biurek i pomieszczeń oraz zapewnia pełną rejestrację zdarzeń dostępowych.

### Cele projektu

- Budowa bezpiecznego systemu kontroli dostępu
- Integracja wielu metod uwierzytelniania
- Zarządzanie rezerwacjami przestrzeni biurowej
- Monitorowanie i logowanie wszystkich zdarzeń
- Elastyczny system zarządzania politykami dostępu

---

## Architektura systemu

System składa się z pięciu głównych warstw z wykorzystaniem protokołu MQTT:

```
┌─────────────────────────────────────────────────────────┐
│                   WARSTWA PREZENTACJI                   │
│               (React Frontend - Panel Admin)            │
│                   http://localhost:5173                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ HTTP/REST API
                     │
┌────────────────────┴────────────────────────────────────┐
│              WARSTWA APLIKACJI (Backend #2)             │
│          (Node.js + Express API Server)                  │
│                   http://localhost:4000                 │
│                                                          │
│  REST Endpoints:                                         │
│  • POST /access-check      - Weryfikacja dostępu        │
│  • POST /qrcode_generation - Generowanie QR codes       │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ PostgreSQL (pg client)
                     │
┌────────────────────┴────────────────────────────────────┐
│                  WARSTWA BAZY DANYCH                     │
│                     PostgreSQL                           │
│              Schemat: access_mgmt                        │
└──────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────┐
│           WARSTWA KOMUNIKACJI (Backend #1)              │
│              Mosquitto MQTT Broker                       │
│                   mqtt://localhost:1883                 │
│                                                          │
│  Topics:                                                 │
│  • iot/fingerprint/scan   - Odciski palców              │
│  • iot/rfid/scan          - Karty RFID                  │
│  • iot/camera/qr          - Kody QR                     │
│  • iot/door/control       - Sterowanie drzwiami         │
│  • iot/access/response    - Odpowiedzi dostępu          │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ MQTT Publish/Subscribe
                     │
┌────────────────────┴────────────────────────────────────┐
│                   WARSTWA URZĄDZEŃ IoT                   │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│   │ Raspberry Pi │  │ Raspberry Pi │  │ Raspberry Pi │ │
│   │   Zero W     │  │   Zero W     │  │   Zero W     │ │
│   │              │  │              │  │              │ │
│   │  Fingerprint │  │  RFID Reader │  │   Camera     │ │
│   │   Module     │  │              │  │  (QR Codes)  │ │
│   │  MQTT Client │  │  MQTT Client │  │  MQTT Client │ │
│   └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## Funkcjonalności

### Zarządzanie użytkownikami
- Dodawanie i edycja profili użytkowników (pracownicy, goście, serwis, administratorzy)
- Przypisywanie użytkowników do grup dostępowych
- Aktywacja/dezaktywacja kont
- Zarządzanie danymi kontaktowymi i działami

### Uwierzytelnianie wielopoziomowe
- **RFID** - karty dostępowe z numerami seryjnymi i historią wydań
- **Biometria** - skanowanie i weryfikacja odcisków palców (szablon zapisywany jako eigenvalue)
- **QR Codes** - tymczasowe kody dostępowe z czasem ważności

### Kontrola dostępu
- Definiowanie polityk dostępu (pomieszczenia, dni tygodnia, przedziały czasowe)
- Grupy dostępowe z elastycznymi uprawnieniami
- Hierarchiczna struktura budynków, pomieszczeń i drzwi
- Obsługa sytuacji awaryjnych (np. otwieranie wszystkich drzwi)

### Rezerwacje
- Rezerwacja biurek i stanowisk pracy
- Zarządzanie rezerwacjami pomieszczeń konferencyjnych
- Kontrola dostępności i konfliktów czasowych
- Historia rezerwacji

### Monitoring i logowanie
- Pełna rejestracja zdarzeń dostępowych (`grant`, `deny`, `challenge`)
- Logi alarmowe i bezpieczeństwa
- Dziennik działań administratorów (audit log)
- Monitorowanie stanu urządzeń IoT

### Dashboard i raporty
- Podgląd aktywności w czasie rzeczywistym
- Statystyki dostępu
- Wizualizacja danych za pomocą wykresów
- Zarządzanie urządzeniami IoT

---

## Komponenty systemu

### Frontend

Nowoczesna aplikacja webowa zbudowana w **React** z wykorzystaniem **Vite** jako narzędzia budującego.

#### Struktura aplikacji

```
frontend/
├── src/
│   ├── components/      # Komponenty wielokrotnego użytku
│   │   ├── Layout.jsx
│   │   ├── Navbar.jsx
│   │   ├── Sidebar.jsx
│   │   └── ProtectedRoute.jsx
│   ├── pages/           # Widoki aplikacji
│   │   ├── Dashboard.jsx    # Panel główny
│   │   ├── Users.jsx        # Zarządzanie użytkownikami
│   │   ├── AddUser.jsx      # Dodawanie użytkowników
│   │   ├── Rooms.jsx        # Zarządzanie pomieszczeniami
│   │   ├── QRCodes.jsx      # Kody QR
│   │   ├── Logs.jsx         # Historia zdarzeń
│   │   ├── Settings.jsx     # Ustawienia systemu
│   │   └── Login.jsx        # Logowanie
│   ├── App.jsx          # Główny komponent
│   └── main.jsx         # Punkt wejścia
├── public/
│   └── logov2.svg
└── package.json
```

#### Technologie frontend

- **React 19** - framework UI
- **React Router 7** - routing
- **Tailwind CSS 4** - stylowanie
- **Lucide React** - ikony
- **Recharts** - wykresy i wizualizacje
- **Vite 7** - narzędzie budujące

#### Uruchomienie frontend

```bash
cd frontend
npm install
npm run dev
```

Aplikacja dostępna pod adresem: `http://localhost:5173`

---

### Backend API

Serwer API zbudowany w **Node.js** z frameworkiem **Express**, odpowiedzialny za obsługę logiki biznesowej, komunikację z bazą danych oraz generowanie kodów QR.

#### Struktura backendu

```
backend/
├── server.js        # Główny plik serwera
├── package.json     # Zależności i konfiguracja
└── .gitignore       # Pliki ignorowane przez Git
```

#### Technologie backend

- **Node.js** - środowisko uruchomieniowe JavaScript
- **Express 5** - framework webowy dla REST API
- **PostgreSQL (pg)** - klient bazy danych PostgreSQL
- **MQTT.js** - klient MQTT do komunikacji z urządzeniami IoT
- **QRCode** - generowanie kodów QR w formacie Base64
- **Nodemailer** - wysyłka powiadomień email
- **Axios** - klient HTTP
- **Crypto** - generowanie losowych tokenów bezpieczeństwa

#### Endpointy REST API

##### 1. POST `/access-check`

Weryfikacja uprawnień dostępu użytkownika na podstawie danych z urządzenia IoT.

**Request Body:**
```json
{
  "type": "rfid|qrcode|biometry",
  "data": "...",
  "door_id": "uuid"
}
```

**Response:**
```json
{
  "status": "allow|deny",
  "door_id": "uuid"
}
```

**Opis:**
- Przyjmuje dane uwierzytelniające z urządzeń IoT (RFID, QR, odcisk palca)
- Weryfikuje uprawnienia w bazie danych
- Sprawdza polityki dostępu (czas, dzień tygodnia, lokalizacja)
- Loguje zdarzenie w tabeli `access_logs`
- Zwraca decyzję: `allow` lub `deny`

**Przykład użycia (axios):**
```javascript
const axios = require('axios');

axios.post('http://localhost:4000/access-check', {
  type: 'rfid',
  data: 'A1B2C3D4',
  door_id: '550e8400-e29b-41d4-a716-446655440000'
})
.then(res => console.log(res.data))
.catch(err => console.error(err));
```

---

##### 2. POST `/qrcode_generation`

Generowanie tymczasowych kodów QR dla użytkowników (goście, rezerwacje).

**Request Body:**
```json
{
  "RFID": "hex",
  "First_name": "string",
  "Last_name": "string"
}
```

**Response:**
```json
{
  "token": "32-znakowy hexadecymalny token",
  "qrCode": "data:image/png;base64,iVBORw0KG..."
}
```

**Opis:**
- Generuje losowy 32-znakowy token bezpieczeństwa
- Łączy dane użytkownika z tokenem
- Tworzy kod QR w formacie Data URL (Base64)
- Wyświetla kod QR w terminalu (dla testów)
- Zapisuje token w bazie danych z czasem ważności

**Przykład użycia (axios):**
```javascript
axios.post('http://localhost:4000/qrcode_generation', {
  RFID: 'A1B2C3D4',
  First_name: 'Jan',
  Last_name: 'Kowalski'
})
.then(res => {
  console.log('Token:', res.data.token);
  // Wyświetl kod QR w aplikacji
  document.getElementById('qr-img').src = res.data.qrCode;
})
.catch(err => console.error(err));
```

**Format danych w QR Code:**
```json
{
  "RFID": "A1B2C3D4",
  "First_name": "Jan",
  "Last_name": "Kowalski",
  "token": "a1b2c3d4e5f6789012345678901234567890abcd"
}
```

---

#### Uruchomienie backendu

```bash
cd backend
npm install
npm start
```

Serwer dostępny pod adresem: `http://localhost:4000`

#### Połączenie z bazą danych

Backend łączy się z PostgreSQL za pomocą biblioteki `pg`:

```javascript
import psql from 'pg';
const { Client } = psql;

const client = new Client({
  host: 'localhost',
  port: 5432,
  database: 'access_mgmt',
  user: 'postgres',
  password: 'password'
});

await client.connect();
```

#### Integracja MQTT

Backend #2 działa jako **MQTT Subscriber/Publisher**, łącząc się z brokerem Mosquitto:

**Subskrybowane topici (odbieranie danych z IoT):**
```javascript
const mqtt = require('mqtt');
const client = mqtt.connect('mqtt://localhost:1883');

client.subscribe('iot/fingerprint/scan');
client.subscribe('iot/rfid/scan');
client.subscribe('iot/camera/qr');

client.on('message', async (topic, message) => {
  const data = JSON.parse(message.toString());
  // Weryfikacja dostępu w bazie danych
  const result = await verifyAccess(data);
  // Publikacja odpowiedzi
  client.publish('iot/access/response', JSON.stringify(result));
});
```

**Publikowane topici (wysyłanie poleceń do IoT):**
- `iot/access/response` - decyzja allow/deny
- `iot/door/control` - sterowanie elektrozaczepem

#### Planowane rozszerzenia backendu

- [ ] Middleware autoryzacji JWT
- [ ] WebSocket dla powiadomień real-time
- [ ] Rate limiting i throttling
- [ ] Walidacja danych (Joi/Zod)
- [ ] Logging (Winston/Morgan)
- [ ] Obsługa sesji użytkowników
- [ ] API dla rezerwacji biurek
- [ ] Health check endpoints

---

### Mosquitto MQTT Broker (Backend #1)

Broker MQTT służący jako warstwa komunikacji między urządzeniami IoT a backendem aplikacyjnym.

#### Instalacja Mosquitto

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

**macOS:**
```bash
brew install mosquitto
brew services start mosquitto
```

**Windows:**
Pobierz instalator z [mosquitto.org](https://mosquitto.org/download/)

#### Konfiguracja

Domyślna lokalizacja: `/etc/mosquitto/mosquitto.conf`

```conf
# Port MQTT
listener 1883

# Zezwolenie na anonimowe połączenia (tylko development!)
allow_anonymous true

# Logi
log_dest file /var/log/mosquitto/mosquitto.log
log_type all

# Persistence
persistence true
persistence_location /var/lib/mosquitto/
```

#### Topici MQTT w systemie

| Topic | Kierunek | Publisher | Subscriber | Payload |
|-------|----------|-----------|------------|---------|
| `iot/fingerprint/scan` | IoT → Backend | Raspberry Pi | Backend #2 | `{type: "fingerprint", data: "base64...", device_id: "uuid"}` |
| `iot/rfid/scan` | IoT → Backend | Raspberry Pi | Backend #2 | `{type: "rfid", data: "A1B2C3D4", device_id: "uuid"}` |
| `iot/camera/qr` | IoT → Backend | Raspberry Pi | Backend #2 | `{type: "qr", data: "token123...", device_id: "uuid"}` |
| `iot/access/response` | Backend → IoT | Backend #2 | Raspberry Pi | `{status: "allow\|deny", door_id: "uuid", timestamp: "..."}` |
| `iot/door/control` | Backend → IoT | Backend #2 | Raspberry Pi | `{action: "open\|close\|lock", door_id: "uuid"}` |

#### Testowanie MQTT

**Subskrypcja (odbieranie wiadomości):**
```bash
mosquitto_sub -h localhost -t 'iot/#' -v
```

**Publikacja (wysyłanie wiadomości):**
```bash
mosquitto_pub -h localhost -t 'iot/rfid/scan' \
  -m '{"type":"rfid","data":"A1B2C3D4","device_id":"test-001"}'
```

#### Monitorowanie brokera

```bash
# Status usługi
sudo systemctl status mosquitto

# Logi w czasie rzeczywistym
tail -f /var/log/mosquitto/mosquitto.log

# Statystyki brokera
mosquitto_sub -h localhost -t '$SYS/#' -v
```

---

### Baza danych PostgreSQL

Rozbudowana baza danych zaprojektowana z myślą o bezpieczeństwie i skalowalności.

#### Schemat: `access_mgmt`

**Rozszerzenia:**
- `citext` - tekst bez rozróżniania wielkości liter
- `pgcrypto` - generowanie UUID i szyfrowanie

#### Główne tabele

##### Użytkownicy i grupy
- `users` - dane użytkowników (pracownicy, goście, serwis, administratorzy)
- `access_groups` - grupy dostępowe
- `user_access_groups` - powiązania N-M między użytkownikami a grupami

##### Infrastruktura
- `buildings` - budynki
- `rooms` - pomieszczenia
- `doors` - drzwi z kontrolerami
- `desks` - stanowiska pracy
- `devices` - urządzenia IoT (czytniki RFID, fingerprint, kamery)

##### Uwierzytelnianie
- `credentials` - poświadczenia użytkowników
- `rfid_cards` - karty RFID z historią wydań
- `biometric_templates` - zaszyfrowane szablony odcisków palców
- `qr_codes` - tymczasowe kody QR z czasem ważności

##### Polityki dostępu
Hierarchiczna struktura polityk:
```
access_policies
   └── policy_rooms
         └── policy_doors
               └── policy_days
                     └── policy_time_ranges
```

- `access_policies` - główne polityki dostępu
- `policy_rooms` - przypisanie polityk do pomieszczeń
- `policy_doors` - konkretne drzwi
- `policy_days` - dni tygodnia (0=niedziela, 6=sobota)
- `policy_time_ranges` - przedziały czasowe (start_time, end_time)
- `group_policies` - powiązanie grup z politykami

##### Rezerwacje
- `reservations` - rezerwacje biurek i pomieszczeń

##### Logi i audyt
- `access_logs` - wszystkie próby dostępu (wynik: grant/deny/challenge)
- `events` - zdarzenia alarmowe i bezpieczeństwa
- `emergencies` - procedury awaryjne
- `admin_audit` - dziennik działań administratorów

#### Typy enumeracyjne

| Typ | Wartości | Zastosowanie |
|-----|----------|--------------|
| `credential_type` | `rfid_card`, `fingerprint`, `qr_code` | Rodzaj uwierzytelniania |
| `device_type` | `rfid_reader`, `fingerprint_reader`, `camera`, `door_controller`, `gateway` | Typ urządzenia IoT |
| `user_type` | `employee`, `guest`, `service`, `admin` | Typ użytkownika |
| `access_action` | `grant`, `deny`, `challenge` | Wynik kontroli dostępu |

#### Funkcje i wyzwalacze

**Wyzwalacze (Triggers):**
- `set_updated_at` - automatyczna aktualizacja pola `updated_at` przy modyfikacji
- `validate_user_data` - walidacja danych użytkownika (email, telefon, imię/nazwisko)

**Funkcje:**
- `set_devices_active()` - automatyczna dezaktywacja urządzeń nieaktywnych >24h
- `set_user_active(uuid, boolean)` - zarządzanie stanem aktywności użytkownika

#### Instalacja bazy danych

```bash
cd postgresql
psql -U postgres -f access_mgmt.sql
```

---

### Moduły Raspberry Pi

System wykorzystuje **Raspberry Pi Zero W** jako kontrolery urządzeń IoT.

#### 1. Moduł czytnika linii papilarnych (UART)

**Plik:** `rpi-zero/fingerprint_module.py`

##### Połączenia elektryczne

| Pin modułu | Pin Raspberry Pi | Funkcja |
|------------|------------------|---------|
| VCC | 5V | Zasilanie |
| GND | GND | Uziemienie |
| TXD | GPIO15 (RXD) | Moduł TX → Pi RX |
| RXD | GPIO14 (TXD) | Moduł RX ← Pi TX |

##### Konfiguracja UART

```bash
sudo raspi-config
# Interface Options → Serial Port
# Login shell: No
# Serial hardware: Yes
sudo reboot
```

##### Instalacja zależności

```bash
sudo apt update
sudo apt install python3-pip
pip3 install pyserial
```

##### Komendy CLI

**Przechwytywanie obrazu odcisku:**
```bash
python3 fingerprint_module.py upload_image
```

**Zapisanie szablonu odcisku (eigenvalue):**
```bash
python3 fingerprint_module.py save_eigen palec
# Tworzy: palec.bin i palec.json
```

**Porównanie odcisku z szablonem:**
```bash
python3 fingerprint_module.py compare_eigen palec.json
```

##### Format danych JSON

```json
{
  "format": "fingerprint",
  "data": "AAQeCyDz83ovF0...=="
}
```

Dane są zakodowane w Base64 i zawierają 193-bajtowy szablon biometryczny.

---

#### 2. Moduł kamery (QR Codes)

**Plik:** `rpi-zero/camera_module.py`

##### Wymagania sprzętowe

- Raspberry Pi Zero W / Zero 2 W
- Raspberry Pi Camera Module V2
- Taśma FFC dedykowana dla Pi Zero (mniejszy konektor CSI)

##### Instalacja zależności

```bash
sudo apt update
sudo apt install python3-pip python3-opencv python3-pyzbar \
                 python3-libcamera libzbar0 python3-picamera2 \
                 python3-numpy -y
```

##### Sprawdzenie kamery

```bash
sudo apt install libcamera-apps
rpicam-hello --list-cameras
```

##### Komendy CLI

**Skanowanie na żywo:**
```bash
python3 camera_module.py
# W interaktywnym CLI:
Enter command: live
```

**Skanowanie z podglądem:**
```bash
Enter command: live --preview
```

**Skanowanie z limitem czasu:**
```bash
Enter command: live --timeout 30
```

##### Format danych JSON

```json
{
  "format": "qr",
  "data": "https://example.com/access?token=abc123"
}
```

Każdy wykryty kod QR jest zapisywany jako:
- Obraz (`.jpg`) - wycięty fragment z kodem
- JSON (`.json`) - zdekodowane dane

---

## Technologie

### Frontend
- React 19.1
- React Router 7.9
- Tailwind CSS 4.1
- Vite 7.1
- Recharts 3.2
- Lucide React (ikony)

### Backend #2 (Aplikacyjny)
- Node.js 18+
- Express 5.1
- PostgreSQL Client (pg) 8.16
- MQTT.js 5.14
- QRCode 1.5.4
- Nodemailer 7.0
- Axios 1.13

### Backend #1 (Komunikacja IoT)
- Mosquitto MQTT Broker 2.0+
- Port: 1883 (MQTT)
- Port: 9001 (WebSocket, opcjonalnie)

### Baza danych
- PostgreSQL 14+
- Rozszerzenia: `citext`, `pgcrypto`
- Funkcje wyzwalające (triggers)
- Indeksy GIN dla JSON

### IoT / Hardware
- Raspberry Pi Zero W
- Python 3.9+
- pyserial (komunikacja UART)
- OpenCV (przetwarzanie obrazu)
- pyzbar (dekodowanie QR)
- picamera2 (obsługa kamery Pi)

### Protokoły komunikacji
- **MQTT** - komunikacja IoT devices ↔ Backend (QoS 0/1/2)
- **UART** - komunikacja Raspberry Pi ↔ czujniki (9600-19200 baud)
- **CSI** - komunikacja Raspberry Pi ↔ kamera (Camera Serial Interface)
- **HTTP/REST API** - komunikacja Frontend ↔ Backend
- **WebSocket** - powiadomienia real-time (planowane)

---

## Instalacja i konfiguracja

### Wymagania systemowe

**Serwer:**
- PostgreSQL 14 lub nowszy
- Node.js 18 lub nowszy
- npm 9+

**Urządzenia IoT:**
- Raspberry Pi Zero W / 3 / 4 / 5
- Raspbian OS (Bullseye lub nowszy)
- Python 3.9+

### Krok po kroku

#### 1. Klonowanie repozytorium

```bash
git clone <URL_REPOZYTORIUM>
cd iot
```

#### 2. Instalacja bazy danych

```bash
cd postgresql
psql -U postgres
CREATE DATABASE access_mgmt;
\c access_mgmt
\i access_mgmt.sql
\q
```

#### 3. Instalacja Mosquitto MQTT Broker (Backend #1)

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

**Weryfikacja:**
```bash
sudo systemctl status mosquitto
mosquitto_sub -h localhost -t 'test' &
mosquitto_pub -h localhost -t 'test' -m 'Hello MQTT'
```

#### 4. Instalacja backendu Node.js (Backend #2)

```bash
cd backend
npm install
npm start
```

Backend dostępny pod: `http://localhost:4000`

**Sprawdzenie połączenia MQTT:**
Backend automatycznie połączy się z brokerem Mosquitto na `mqtt://localhost:1883`

#### 5. Instalacja frontendu

```bash
cd frontend
npm install
npm run dev
```

Frontend dostępny pod: `http://localhost:5173`

#### 6. Konfiguracja Raspberry Pi - Moduł fingerprint

```bash
cd rpi-zero
sudo raspi-config  # Włącz UART
pip3 install pyserial paho-mqtt
python3 fingerprint_module.py  # Test
```

#### 7. Konfiguracja Raspberry Pi - Moduł kamery

```bash
cd rpi-zero
sudo apt install python3-opencv python3-pyzbar python3-picamera2 libzbar0
pip3 install paho-mqtt
python3 camera_module.py  # Test
```

#### 8. Konfiguracja klientów MQTT na Raspberry Pi

Każde urządzenie Raspberry Pi musi mieć zainstalowaną bibliotekę MQTT:

```bash
pip3 install paho-mqtt
```

**Przykład konfiguracji klienta MQTT w Python:**
```python
import paho.mqtt.client as mqtt
import json

# Połączenie z brokerem
client = mqtt.Client()
client.connect("ADRES_IP_BROKERA", 1883, 60)

# Publikacja danych z czytnika RFID
def publish_rfid_scan(card_id, device_id):
    payload = {
        "type": "rfid",
        "data": card_id,
        "device_id": device_id
    }
    client.publish("iot/rfid/scan", json.dumps(payload))

# Subskrypcja odpowiedzi z backendu
def on_message(client, userdata, msg):
    response = json.loads(msg.payload)
    if response['status'] == 'allow':
        # Otwórz drzwi
        open_door()
    else:
        # Zablokuj
        deny_access()

client.subscribe("iot/access/response")
client.on_message = on_message
client.loop_forever()
```

---

### Przepływ danych w systemie

#### Scenariusz 1: Generowanie kodu QR (Frontend → Backend → DB)

```
┌─────────────────┐
│   Użytkownik    │
│   (Frontend)    │
└────────┬────────┘
         │
         │ 1. POST /qrcode_generation
         │    {First_name, Last_name, RFID}
         ▼
┌────────────────────┐
│   Backend #2       │
│   (Node.js API)    │ 2. Generuje token (32 hex)
│                    │ 3. Tworzy QR Code (Base64)
└────────┬───────────┘
         │
         │ 4. INSERT INTO qr_codes
         ▼
┌────────────────────┐
│   PostgreSQL       │
│   (access_mgmt)    │
└────────────────────┘
         │
         │ 5. Zwraca {token, qrCode}
         ▼
┌─────────────────┐
│   Frontend      │ 6. Wyświetla kod QR
└─────────────────┘
```

#### Scenariusz 2: Weryfikacja dostępu (IoT → MQTT → Backend → DB)

```
┌─────────────────┐
│  Raspberry Pi   │
│ (Fingerprint/   │ 1. Skanuje dane uwierzytelniające
│  RFID/Camera)   │    (odcisk/karta/QR code)
└────────┬────────┘
         │
         │ 2. PUBLISH mqtt://localhost:1883
         │    Topic: iot/fingerprint/scan
         │    Payload: {type, data, device_id}
         ▼
┌────────────────────────────────────┐
│      Mosquitto MQTT Broker         │
│         (Backend #1)               │
└────────┬───────────────────────────┘
         │
         │ 3. SUBSCRIBE & Forward
         ▼
┌────────────────────┐
│   Backend #2       │
│   (Node.js API)    │ 4. Odbiera wiadomość MQTT
│                    │ 5. Weryfikuje w bazie:
│ POST /access-check │    - credentials
│                    │    - access_policies
│                    │    - time/day restrictions
└────────┬───────────┘
         │
         │ 6. SELECT FROM users, policies
         ▼
┌────────────────────┐
│   PostgreSQL       │
│   (access_mgmt)    │
└────────┬───────────┘
         │
         │ 7. Wynik weryfikacji
         ▼
┌────────────────────┐
│   Backend #2       │ 8. INSERT INTO access_logs
│   (Node.js API)    │    {user_id, action, timestamp}
└────────┬───────────┘
         │
         │ 9. PUBLISH mqtt://localhost:1883
         │    Topic: iot/access/response
         │    Payload: {status: "allow|deny", door_id}
         ▼
┌────────────────────────────────────┐
│      Mosquitto MQTT Broker         │
└────────┬───────────────────────────┘
         │
         │ 10. SUBSCRIBE & Receive
         ▼
┌─────────────────┐
│  Raspberry Pi   │
│ (Door Control)  │ 11. Otwiera/Blokuje drzwi
└─────────────────┘      Aktywuje elektrozaczep
```

#### Schemat komunikacji MQTT

```
                    ┌─────────────────────────┐
                    │  Mosquitto MQTT Broker  │
                    │   mqtt://localhost:1883 │
                    └───────────┬─────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐     ┌─────────────────┐     ┌───────────────┐
│  Publisher:   │     │  Subscriber:    │     │  Subscriber:  │
│  Raspberry Pi │     │  Backend #2     │     │  Raspberry Pi │
│               │     │  (Node.js)      │     │  (Door)       │
│  PUBLISH:     │     │                 │     │               │
│  - fingerprint│     │  SUBSCRIBE:     │     │  SUBSCRIBE:   │
│  - rfid       │     │  - iot/+/scan   │     │  - iot/access │
│  - camera/qr  │     │                 │     │    /response  │
│               │     │  PUBLISH:       │     │               │
│               │     │  - iot/access   │     │               │
│               │     │    /response    │     │               │
└───────────────┘     └─────────────────┘     └───────────────┘
```

---

## Schemat bazy danych

### Diagram ERD (uproszczony)

```
┌──────────────┐         ┌──────────────────┐         ┌─────────────┐
│    users     │────N:M──│ user_access_     │────N:M──│   access_   │
│              │         │    groups        │         │   groups    │
│ - user_id    │         └──────────────────┘         │ - group_id  │
│ - email      │                                       │ - name      │
│ - user_type  │                                       └─────────────┘
└──────┬───────┘                                              │
       │                                                      │
       │ 1:N                                              N:M │
       │                                                      │
┌──────▼───────┐         ┌──────────────────┐         ┌─────▼────────┐
│ credentials  │         │  reservations    │         │   group_     │
│              │         │                  │         │  policies    │
│ - credential │         │ - desk_id        │         │              │
│   _type      │         │ - user_id        │         └──────────────┘
└──────┬───────┘         │ - start_at       │
       │                 │ - end_at         │
       │ 1:1             └──────────────────┘
       │
┌──────▼───────┐
│ rfid_cards / │
│ biometric_   │
│ templates /  │
│ qr_codes     │
└──────────────┘

┌──────────────┐         ┌──────────────────┐         ┌─────────────┐
│  buildings   │────1:N──│     rooms        │────1:N──│    doors    │
│              │         │                  │         │             │
│ - building_id│         │ - room_id        │         │ - door_id   │
│ - address    │         │ - name           │         │ - device_id │
└──────────────┘         │ - capacity       │         └─────────────┘
                         └────────┬─────────┘
                                  │ 1:N
                         ┌────────▼─────────┐
                         │     desks        │
                         │                  │
                         │ - desk_id        │
                         │ - room_id        │
                         └──────────────────┘

┌──────────────┐         ┌──────────────────┐
│  devices     │         │  access_logs     │
│              │         │                  │
│ - device_id  │         │ - user_id        │
│ - device_type│◄────────│ - device_id      │
│ - location   │         │ - action         │
│ - is_active  │         │ - timestamp      │
└──────────────┘         └──────────────────┘
```

### Klucze obce (Foreign Keys)

- `devices.room_id` → `rooms.room_id`
- `doors.room_id` → `rooms.room_id`
- `doors.device_id` → `devices.device_id`
- `desks.room_id` → `rooms.room_id`
- `reservations.desk_id` → `desks.desk_id`
- `reservations.user_id` → `users.user_id`
- `credentials.user_id` → `users.user_id`
- `access_logs.user_id` → `users.user_id`
- `access_logs.device_id` → `devices.device_id`

---

## Bezpieczeństwo

### Szyfrowanie danych
- Szablony biometryczne przechowywane w zaszyfrowanej formie
- Wykorzystanie rozszerzenia `pgcrypto` dla wrażliwych danych
- Hashowanie haseł administratorów

### Kontrola dostępu
- Role użytkowników: `employee`, `guest`, `service`, `admin`
- Wielopoziomowe polityki dostępu
- Grupy dostępowe z elastycznymi uprawnieniami
- Automatyczna dezaktywacja nieaktywnych kont

### Audyt i monitoring
- Pełne logowanie wszystkich operacji dostępowych
- Dziennik działań administratorów (`admin_audit`)
- Monitoring stanu urządzeń IoT
- Alerty i zdarzenia bezpieczeństwa (`events`)

### Obsługa sytuacji awaryjnych
- Tabela `emergencies` z predefiniowanymi akcjami
- Możliwość masowego otwierania drzwi w przypadku ewakuacji
- Procedury lockdown

---

## Rozszerzenia i rozwój projektu

### Planowane funkcjonalności
- [ ] Integracja z systemami HR
- [ ] Powiadomienia push i email
- [ ] Rozpoznawanie twarzy (Computer Vision)
- [ ] Aplikacja mobilna (React Native)
- [ ] Analityka predykcyjna wykorzystania przestrzeni
- [ ] Integracja z systemami HVAC (klimatyzacja)
- [ ] API REST dla zewnętrznych systemów
- [ ] Wsparcie dla NFC

### Możliwe usprawnienia
- Optymalizacja wydajności bazy danych (partycjonowanie tabel)
- Replikacja PostgreSQL dla wysokiej dostępności
- Containeryzacja (Docker/Kubernetes)
- Load balancing dla większych instalacji
- Machine learning dla detekcji anomalii

---

## Struktura projektu

```
iot/
├── frontend/                    # Aplikacja React
│   ├── src/
│   │   ├── components/         # Komponenty UI
│   │   │   ├── Layout.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── pages/              # Widoki aplikacji
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Users.jsx
│   │   │   ├── AddUser.jsx
│   │   │   ├── Rooms.jsx
│   │   │   ├── QRCodes.jsx
│   │   │   ├── Logs.jsx
│   │   │   ├── Settings.jsx
│   │   │   └── Login.jsx
│   │   ├── assets/             # Zasoby statyczne
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   │   └── logov2.svg
│   ├── package.json
│   ├── vite.config.js
│   └── README.md
│
├── backend/                     # Serwer API Node.js
│   ├── server.js               # Główny plik serwera Express
│   ├── package.json            # Zależności backendu
│   └── .gitignore
│
├── postgresql/                  # Schemat bazy danych
│   ├── access_mgmt.sql         # Definicje tabel, funkcji, triggerów
│   └── README.md
│
├── rpi-zero/                    # Moduły Raspberry Pi
│   ├── fingerprint_module.py   # Sterownik czytnika biometrycznego
│   ├── camera_module.py        # Sterownik kamery (QR codes)
│   └── README.md
│
├── iot-karta-projektu-grupa2D.pdf  # Dokumentacja projektowa
└── README.md
```

---

## Autorzy

Projekt realizowany przez **Grupę 2D** w ramach przedmiotu Internet Rzeczy.

---

## Licencja

Projekt edukacyjny - wszelkie prawa zastrzeżone.

---

## Kontakt i wsparcie

W przypadku pytań lub problemów z instalacją prosimy o kontakt z zespołem projektowym.