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
- **Axios 1.13** - klient HTTP do komunikacji z backend API
- **Tailwind CSS 4** - stylowanie
- **Lucide React** - ikony
- **Recharts** - wykresy i wizualizacje
- **Vite 7** - narzędzie budujące
- **vite-plugin-svgr** - import SVG jako React komponenty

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
├── server.js        # Główny plik serwera Express
├── database.js      # REST API routes + PostgreSQL connection pool
├── package.json     # Zależności i konfiguracja
├── .env             # Zmienne środowiskowe (DATABASE_URL, Mailgun)
└── .gitignore       # Pliki ignorowane przez Git
```

#### Technologie backend

- **Node.js** - środowisko uruchomieniowe JavaScript
- **Express 5** - framework webowy dla REST API
- **PostgreSQL (pg Pool)** - pool połączeń z bazą danych
- **MQTT.js** - klient MQTT do komunikacji z urządzeniami IoT
- **QRCode** - generowanie kodów QR (Data URL, Buffer, Terminal)
- **Nodemailer** - wysyłka powiadomień email przez SMTP
- **Mailgun** - serwis SMTP do wysyłki emaili
- **Crypto (scrypt)** - hashowanie haseł, generowanie tokenów
- **CORS** - Cross-Origin Resource Sharing
- **Express Rate Limit** - ograniczanie liczby żądań (100/15min)
- **Dotenv** - zarządzanie zmiennymi środowiskowymi

#### Endpointy REST API

##### Autentykacja

###### POST `/login`
Uwierzytelnianie użytkownika przy użyciu email i hasła.

**Request:**
```json
{
  "email": "admin@example.com",
  "password": "haslo123"
}
```

**Response (200):**
```json
{
  "user": {
    "user_id": "uuid",
    "email": "admin@example.com",
    "first_name": "Jan",
    "last_name": "Kowalski",
    "user_type": "admin"
  }
}
```

**Funkcje:**
- Weryfikacja hasła z użyciem crypto.scrypt
- Logowanie próby logowania w tabeli `admin_audit`
- Rate limiting: 100 żądań / 15 minut

---

###### POST `/logout`
Wylogowanie użytkownika i zapis w audycie.

**Request:**
```json
{
  "user_id": "uuid"
}
```

**Response:**
```json
{
  "ok": true
}
```

---

##### Kody QR

###### POST `/qrcode_generation`
Generowanie tymczasowych kodów QR z wysyłką na email.

**Request:**
```json
{
  "credential_id": "uuid",
  "valid_from": "2025-11-05T10:00:00Z",
  "valid_until": "2025-11-05T18:00:00Z",
  "usage_limit": 1,
  "email": "guest@example.com",
  "recipient_info": "Jan Kowalski - Gość",
  "metadata": {},
  "issued_by": "uuid"
}
```

**Response (201):**
```json
{
  "token": "a1b2c3d4e5f6...",
  "qrCode": "data:image/png;base64,iVBORw0KG...",
  "qr_record": {
    "qr_code_id": "uuid",
    "code": "data:image...",
    "valid_until": "2025-11-05T18:00:00Z"
  }
}
```

**Funkcje:**
- Generuje 32-znakowy hexadecymalny token
- Tworzy kod QR (Data URL + Buffer + Terminal)
- **Zapisuje w bazie**: tabela `qr_codes`
- **Wysyła email** z kodem QR jako inline image (Mailgun SMTP)
- Wyświetla QR w terminalu serwera

---

##### Zarządzanie użytkownikami (`/api/v1/users/*`)

###### GET `/api/v1/users/list`
Lista wszystkich użytkowników.

**Response:**
```json
{
  "users": [
    {
      "user_id": "uuid",
      "first_name": "Jan",
      "last_name": "Kowalski",
      "email": "jan@example.com",
      "user_type": "employee"
    }
  ]
}
```

---

###### POST `/api/v1/users/create`
Tworzenie nowego użytkownika z hashowaniem hasła.

**Request:**
```json
{
  "first_name": "Jan",
  "last_name": "Kowalski",
  "email": "jan@example.com",
  "phone": "+48123456789",
  "password": "haslo123",
  "user_type": "employee",
  "department": "IT",
  "employee_number": "EMP001"
}
```

**Response (201):**
```json
{
  "user": {
    "user_id": "uuid",
    "first_name": "Jan",
    "created_at": "2025-11-05T12:00:00Z"
  }
}
```

**Funkcje:**
- Hashowanie hasła: `crypto.scrypt(password, salt, 64)`
- Format: `salt:hash`

---

###### PATCH `/api/v1/users/update`
Aktualizacja danych użytkownika.

**Request:**
```json
{
  "user_id": "uuid",
  "email": "newemail@example.com",
  "password": "nowehaslo",
  "is_active": false
}
```

---

###### POST `/api/v1/users/remove`
Usuwanie użytkownika.

**Request:**
```json
{
  "user_id": "uuid"
}
```

---

###### GET `/api/v1/users/get?user_id=uuid`
Pobieranie szczegółów użytkownika.

---

##### Zarządzanie urządzeniami (`/api/v1/devices/*`)

Analogicznie do users:
- `GET /api/v1/devices/list`
- `POST /api/v1/devices/create`
- `PATCH /api/v1/devices/update`
- `POST /api/v1/devices/remove`
- `GET /api/v1/devices/get?device_id=uuid`

##### Inne endpointy w `/api/v1/`:

- **Buildings**: `/buildings/*` (list, create, update, remove, get)
- **Rooms**: `/rooms/*`
- **Doors**: `/doors/*`
- **Desks**: `/desks/*`
- **Credentials**: `/credentials/*`
- **RFID Cards**: `/rfid_cards/*`
- **Biometric Templates**: `/biometric_templates/*`
- **QR Codes**: `/qr_codes/*` (list, get, update, remove)
- **Reservations**: `/reservations/*`
- **Access Logs**: `/access_logs/*`
- **Access Groups**: `/access_groups/*`
- **Access Policies**: `/access_policies/*`
- **Policy Rooms**: `/policy_rooms/*`
- **Policy Doors**: `/policy_doors/*`
- **Policy Days**: `/policy_days/*`
- **Policy Time Ranges**: `/policy_time_ranges/*`
- **Group Policies**: `/group_policies/*`
- **User Access Groups**: `/user_access_groups/*`
- **Credential Policies**: `/credential_policies/*`
- **Events**: `/events/*`
- **Admin Audit**: `/admin_audit/*`

**Wszystkie endpointy w `/api/v1/` są chronione:**
- Rate limiting: 100 żądań / 15 minut
- Middleware `ensureJson`: wymaga Content-Type: application/json

---

#### Uruchomienie backendu

```bash
cd backend
npm install
npm start
```

Serwer dostępny pod adresem: `http://localhost:4000`

#### Połączenie z bazą danych

Backend wykorzystuje **Connection Pool** z biblioteki `pg` dla lepszej wydajności:

```javascript
// database.js
import pkg from 'pg';
const { Pool } = pkg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10, // maksymalnie 10 połączeń w pool
  ssl: { rejectUnauthorized: false }
});

// Przykładowe zapytanie
const result = await pool.query('SELECT * FROM access_mgmt.users');
```

#### Konfiguracja środowiskowa (.env)

```bash
# Plik: backend/.env

# PostgreSQL Connection
DATABASE_URL=postgresql://user:password@localhost:5432/access_mgmt

# Mailgun SMTP (wysyłka emaili z QR codes)
MAILGUN_HOST=smtp.mailgun.org
MAILGUN_PORT=587
MAILGUN_USER=postmaster@sandbox...mailgun.org
MAILGUN_PASS=your-smtp-password
```

**Ważne:** Plik `.env` jest dodany do `.gitignore` i nie powinien być commitowany!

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

#### Bezpieczeństwo backendu

**Hashowanie haseł (crypto.scrypt):**
```javascript
// Hashowanie przy rejestracji
const hashPassword = (password) => {
  const salt = crypto.randomBytes(16).toString('hex');
  return new Promise((resolve, reject) => {
    crypto.scrypt(password, salt, 64, (err, derivedKey) => {
      if (err) reject(err);
      resolve(salt + ':' + derivedKey.toString('hex'));
    });
  });
};

// Weryfikacja przy logowaniu
const verifyPassword = (password, hash) => {
  const [salt, key] = hash.split(':');
  return new Promise((resolve, reject) => {
    crypto.scrypt(password, salt, 64, (err, derivedKey) => {
      if (err) reject(err);
      resolve(key === derivedKey.toString('hex'));
    });
  });
};
```

**Rate Limiting:**
- 100 żądań na IP w ciągu 15 minut
- Dotyczy endpointów: `/login`, `/logout`, `/api/v1/*`
- Błąd 429: "Too many requests from this IP, please try again later."

**CORS:**
- Włączony dla wszystkich źródeł (development)
- W produkcji należy ograniczyć do konkretnych domen

**Content-Type Validation:**
- Middleware `ensureJson` wymaga `Content-Type: application/json`
- Błąd 415: "Content-Type must be application/json"

**Audit Logging:**
- Wszystkie operacje logowania/wylogowania zapisywane w `admin_audit`
- Zawiera: IP, timestamp, user_id, action, details

#### Integracja Email (Nodemailer + Mailgun)

**Wysyłka QR Code przez email:**
```javascript
async function sendEmailWithQR(toEmail, qrBuffer) {
  const transporter = nodemailer.createTransport({
    host: process.env.MAILGUN_HOST,
    port: process.env.MAILGUN_PORT,
    auth: {
      user: process.env.MAILGUN_USER,
      pass: process.env.MAILGUN_PASS
    }
  });

  await transporter.sendMail({
    from: '"QR Bot" <no-reply@sandbox...mailgun.org>',
    to: toEmail,
    subject: 'Your generated QR code',
    html: '<h2>Hello!</h2><img src="cid:qrcode_cid" />',
    attachments: [{
      filename: 'qrcode.png',
      content: qrBuffer,
      cid: 'qrcode_cid' // inline image
    }]
  });
}
```

#### Planowane rozszerzenia backendu

- [x] Rate limiting i throttling ✅
- [x] Hashowanie haseł (crypto.scrypt) ✅
- [x] CORS middleware ✅
- [x] Email notifications (Mailgun) ✅
- [x] Kompletne REST API CRUD ✅
- [ ] Middleware autoryzacji JWT
- [ ] WebSocket dla powiadomień real-time
- [ ] Walidacja danych (Joi/Zod)
- [ ] Logging (Winston/Morgan)
- [ ] Obsługa sesji użytkowników (session store)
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
  - **Nowe pole**: `password_hash` (TEXT) - hash hasła w formacie `salt:hash`
- `access_groups` - grupy dostępowe (user_groups w bazie)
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
  - **Uwaga**: Może być powiązany z `credential_id` lub działać jako standalone (dla gości)
  - `usage_count` - licznik użyć (aktualizowany po każdym użyciu)
  - `recipient_info` - informacje o odbiorcy (dla osób zewnętrznych bez konta)
  - Trigger `set_credential_inactive_on_qr_invalid` automatycznie dezaktywuje credential gdy:
    - `is_active = false`
    - `valid_until <= now()`
    - `usage_count >= usage_limit`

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
- `credential_policies` - przypisanie polityk bezpośrednio do credentiali
  - Przeznaczone dla credentiali **zewnętrznych** (bez `user_id`)
  - Trigger `validate_credential_policy_external` blokuje przypisania dla credentiali z `user_id`
  - Kolumny: `credential_id`, `policy_id`, `assigned_by`, `valid_from`, `valid_until`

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
- Axios 1.13.2 (HTTP client)
- Tailwind CSS 4.1
- Vite 7.1
- Recharts 3.2
- Lucide React (ikony)
- vite-plugin-svgr 4.5

### Backend #2 (Aplikacyjny)
- Node.js 18+
- Express 5.1
- PostgreSQL Client (pg Pool) 8.16
- MQTT.js 5.14
- QRCode 1.5.4
- Nodemailer 7.0
- Mailgun (SMTP service)
- Crypto (scrypt hashing)
- CORS 2.8
- Express Rate Limit 8.2
- Dotenv 17.2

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

**Krok 1: Utwórz plik `.env`**
```bash
cd backend
touch .env
```

**Krok 2: Edytuj `.env` i dodaj konfigurację:**
```bash
# PostgreSQL
DATABASE_URL=postgresql://user:password@localhost:5432/access_mgmt

# Mailgun SMTP (opcjonalne - do wysyłki QR codes)
MAILGUN_HOST=smtp.mailgun.org
MAILGUN_PORT=587
MAILGUN_USER=postmaster@sandbox...mailgun.org
MAILGUN_PASS=twoje-haslo-smtp
```

**Krok 3: Zainstaluj zależności i uruchom:**
```bash
npm install
npm start
```

Backend dostępny pod: `http://localhost:4000`

**Sprawdzenie połączenia:**
- PostgreSQL: Backend automatycznie połączy się z bazą przez CONNECTION_STRING
- MQTT: Połączenie z brokerem Mosquitto na `mqtt://localhost:1883`

**Testowanie API:**
```bash
# Test połączenia
curl http://localhost:4000

# Test endpointu users
curl http://localhost:4000/api/v1/users/list
```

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
         │    Payload: {type, data, device_id}.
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

