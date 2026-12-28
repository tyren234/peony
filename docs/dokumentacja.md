# 🏰 Waterdeep Watchtower – Dokumentacja Projektu (ZAI 26Z)

**Przedmiot:** Zaawansowane Aplikacje Internetowe (ZAI 26Z) – projekt końcowy (etap E2)
**Temat:** Punkt dowodzenia Straży Miejskiej Waterdeep – system IoT zbierania i wizualizacji telemetrii miejskiej
**Stos technologiczny:** Python (FastAPI, Pydantic v2, SQLAlchemy 2.0, Argon2id) + SQLite, React 19 (TypeScript, Vite), WebSocket

---

## 1. Adres Wdrożonej Aplikacji i Repozytorium

| Element zgłoszenia | Adres URL / Wartość |
| --- | --- |
| **Aplikacja webowa (SPA + API, HTTPS)** | `https://waterdeep-watchtower-dvhshwbba8dvg4en.swedencentral-01.azurewebsites.net` |
| **Interaktywna dokumentacja Swagger UI** | `https://waterdeep-watchtower-dvhshwbba8dvg4en.swedencentral-01.azurewebsites.net/docs` |
| **Adres bazowy interfejsu API** | `https://waterdeep-watchtower-dvhshwbba8dvg4en.swedencentral-01.azurewebsites.net/api` |
| **Repozytorium kodu źródłowego (GitHub)** | `https://github.com/tyren234/peony` |
| **Status ciągłej integracji (GitHub Actions)** | `https://github.com/tyren234/peony/actions` |

Aplikacja działa całodobowo na platformie **Azure App Service** (region *Sweden Central*) pod publicznym adresem HTTPS. **Wdrożenie leży na studenckim koncie Azure (darmowy plan).** W praktyce nie zaobserwowano usypiania instancji po bezczynności, jednak na darmowym planie po dłuższej przerwie pierwsze żądanie może być przetwarzane dłużej (kilkadziesiąt sekund) – wystarczy w takim razie odświeżyć stronę.

---

## 2. Dane Logowania Konta Administratora

| Pole | Wartość |
| --- | --- |
| **Nazwa użytkownika (login)** | `admin` |
| **Hasło dostępu** | `HasloAdministratora123!` |

* Konto jest automatycznie tworzone przy pierwszym starcie serwera z konfiguracji (plik `.env` / `.env.example`).
* **Uprawnienia:** zarządzanie seriami pomiarowymi (F8: tworzenie, zmiana nazwy/przedziału/wyglądu, usuwanie kaskadowe), rejestracja czujników z jednorazowym kluczem API i wyrejestrowywanie ich (F12), zmiana własnego hasła (F8).
* **Sesja:** logowanie zwraca Bearer token o ważności 24 h zapisywany w bazie; wylogowanie (`POST /api/auth/logout`) trwale usuwa token z bazy (unieważnienie sesji).
* **Ochrona ról (F3):** użytkownik niezalogowany (czytelnik) ma wyłącznie dostęp do odczytu telemetrii. Wyników pomiarów nie może dodać, zmodyfikować ani usunąć żaden użytkownik – nie ma do tego żadnych operacji API ani elementów interfejsu.

---

## 3. Instrukcja Lokalnego Uruchomienia i Generatora Danych

### 3.1. Wymagania środowiskowe

* **System operacyjny:** Linux, macOS lub Windows (WSL2)
* **Python:** 3.11 lub nowszy (CI weryfikuje na macierzy 3.11, 3.12, 3.14)
* **Node.js:** 20+ z `npm` (CI: Node.js 20)

### 3.2. Szybkie uruchomienie ([`./run.sh`](../run.sh))

```bash
git clone https://github.com/tyren234/peony.git
cd peony
uv venv .venv --python 3.14 && source .venv/bin/activate   # Windows: .venv\Scripts\activate
uv pip install -r requirements.txt
cp .env.example .env        # domyślnie: admin / HasloAdministratora123!
./run.sh                    # kompletna aplikacja (SPA + API) pod http://localhost:8000
```

> Alternatywnie (bez `uv`): `python3 -m venv .venv` + `pip install -r requirements.txt`.
> Jeśli systemowy Python zgłasza brak `ensurepip` skorzystaj z `uv`, którego użyto w tym projekcie.

Dostępne tryby:

| Polecenie | Opis |
| --- | --- |
| `./run.sh` | Buduje frontend (jeśli potrzeba) i startuje aplikację pod `http://localhost:8000` |
| `./run.sh --live` | Dodatkowo w tle emulator czujnika przesyłający nowe pomiary co 30 s |
| `./run.sh --dev` | Tryb deweloperski: backend FastAPI `:8000` + Vite dev server `:5173` (hot-reload) |
| `./run.sh --https` | Lokalny SSL na porcie `8443` (pod testy bezpieczeństwa E2) |
| `./run.sh --seed` / `--seed-only` | (Ponowne) zasilenie bazy danymi przykładowymi / tylko zasilenie i koniec |
| `./run.sh --generator` | Emulator czujnika na żywo w osobnym terminalu |

Skrypt sam sprawdza stan bazy: jeśli jest mniej niż 3 serie lub 45 pomiarów, przed startem serwera zasila ją **6 kanonicznymi seriami Waterdeep i 120 pomiarami przykładowymi (20 na serię) wyłącznie przez API** (wymóg F11). Ponowne uruchomienie seedera nie duplikuje serii (szuka ich po nazwie), ale rejestruje dla nich nowe czujniki i dołącza kolejnych 20 pomiarów na serię – w normalnej pracy ponowne zasilenie następuje tylko, gdy baza jest pusta.

### 3.3. Generator danych (emulator czujnika, F13 / T11)

Narzędzie w [generator/cli.py](../generator/cli.py) komunikuje się z serwerem **wyłącznie** przez HTTP `POST /api/measurements` z nagłówkiem `X-API-Key` (bezpośredni zapis do bazy jest niedopuszczalny, T11). Klucz API czujnika podaje się parametrem `--key` albo zmienną środowiskową `SENSOR_API_KEY` – **nie jest zapisany na stałe w kodzie**.

```bash
# Pomiary na żywo (sinusoida, jeden pomiar co 2 sekundy):
python3 generator/cli.py --api http://localhost:8000 --key TWÓJ_KLUCZ_API --mode sine --interval 2

# Wczytanie historii z przeszłości (20 pomiarów w krokach 15 minut):
python3 generator/cli.py --api http://localhost:8000 --key TWÓJ_KLUCZ_API --count 20 --history --step-minutes 15
```

**Parametry narzędzia:**

| Parametr | Opis | Domyślnie |
| --- | --- | --- |
| `--api` | adres bazowy interfejsu API | `http://127.0.0.1:8000` (zmienna `API_URL`) |
| `--key` | klucz API czujnika (nagłówek `X-API-Key`) | – (zmienna `SENSOR_API_KEY`) |
| `--mode` | profil generowania wartości: `sine`, `random`, `linear`, `linear_down`, `constant`, `out-of-range` (celowe przekroczenie zakresu – demo walidacji F4) | `sine` |
| `--min-value` / `--max-value` | zakres generowanych liczb | `0.0` / `100.0` |
| `--constant-value` | stała wartość w trybie `constant` | `50.0` |
| `--count` | liczba pomiarów (`0` = pętla nieskończona) | `20` |
| `--interval` | odstęp między pomiarami na żywo [s] | `2.0` |
| `--history` | pomiary ze znacznikami czasu z przeszłości | wyłączony |
| `--step-minutes` | krok czasowy pomiarów historycznych [min] | `15.0` |

Gdy serwer odrzuci pomiar (np. `422` za przekroczenie przedziału serii lub `401` za nieprawidłowy klucz), CLI wypisuje w logu czytelny komunikat z pola `detail` standardu RFC 9457 (F4).

### 3.4. Wybór technologii i jego uzasadnienie (T1–T2, T4)

* **FastAPI (Python)** – asynchroniczne I/O, automatyczna dokumentacja OpenAPI 3.1 (Swagger UI na `/docs`), natywna obsługa WebSocket; mniejsza powierzchnia błędów niż ręczne API.
* **SQLAlchemy 2.0** – pełny ORM, dzięki czemu wszystkie zapytania są parametryzowane i nie ma sklejania SQL z danymi użytkownika (T5, pkt 2).
* **SQLite** – relacyjna baza plikowa bez zewnętrznej infrastruktury (wymagana przez T4 dopuszczalna opcja); przy skali projektu wystarczająca wydajność, a indeks kompozytowy `(series_id, timestamp)` gwarantuje szybkie zapytania zakresowe.
* **React 19 + TypeScript + Vite** – SPA z bezpieczeństwem typów w czasie kompilacji; układ responsywny (F9/F10) na Flexbox/Grid i zapytaniach medialnych, od 360 px.
* **Wykres SVG pisany własnoręcznie** – brak ciężkiej biblioteki wykresów; pełna kontrola nad dostępnością (serie rozróżnione kolorem **i** kształtem punktu, T6).

---

## 4. Diagram ERD i Struktura Bazy Danych (T4, B4)

System wykorzystuje relacyjną bazę **SQLite** (zarówno lokalnie, jak i w wdrożeniu produkcyjnym – plik [waterdeep.db](../waterdeep.db)); strukturę tabel tworzy automatycznie ORM przy starcie aplikacji (SQLAlchemy `create_all`), a równoważny skrypt DDL stanowi [docs/schema.sql](schema.sql) (dane przykładowe wprowadza wyłącznie generator przez API).

```mermaid
erDiagram
    users {
        int id PK
        string username UK
        string password_hash
        datetime created_at
    }
    user_tokens {
        int id PK
        string token UK
        int user_id FK
        datetime expires_at
        datetime created_at
    }
    series {
        int id PK
        string name
        float min_value
        float max_value
        string color
        string icon
        string unit
        datetime created_at
    }
    sensors {
        int id PK
        string name
        int series_id FK
        string api_key_hash UK
        datetime last_measurement_at
        datetime created_at
    }
    measurements {
        int id PK
        int series_id FK
        int sensor_id FK
        float value
        datetime timestamp
    }
    users ||--o{ user_tokens : "posiada sesje (1:N)"
    series ||--o{ sensors : "grupuje czujniki (1:N)"
    series ||--o{ measurements : "grupuje wyniki (1:N)"
    sensors |o--o{ measurements : "generuje wyniki (1:N)"
```

**Opis tabel i relacji:**

1. **`users`** – konta administratorów; hasło wyłącznie jako skrót **Argon2id**.
2. **`user_tokens`** – aktywne sesje Bearer (ważność 24 h), relacja `ON DELETE CASCADE` z kontem; wylogowanie trwale usuwa token.
3. **`series`** – serie pomiarowe z ograniczeniem `CHECK (min_value < max_value)`; usunięcie serii kaskadowo usuwa jej czujniki i pomiary.
4. **`sensors`** – zarejestrowane czujniki przypisane do serii (`ON DELETE CASCADE`); klucz API przechowywany jest **wyłącznie jako skrót SHA-256** (64 znaki hex).
5. **`measurements`** – niezmiennicze odczyty telemetryczne; wyrejestrowanie czujnika zachowuje jego pomiary (`sensor_id → NULL`, `ON DELETE SET NULL`), usunięcie serii usuwa je kaskadowo.
6. **Indeksy wydajnościowe:** `ix_measurements_series_timestamp ON measurements(series_id, timestamp)` (kluczowy dla zapytań `GET /api/measurements?series=…&from=…&to=…`), `ix_measurements_timestamp`, `ix_sensors_api_key_hash` (autoryzacja `X-API-Key`), `ix_user_tokens_token` (weryfikacja sesji).

---

## 5. Elementy Bezpieczeństwa (T5, B3)

### 5.1. Hasła haszowane Algorytmem Argon2id

* **Gdzie w kodzie:** [backend/app/security.py](../backend/app/security.py) (funkcje `hash_password`, `verify_password`, `verify_dummy_password`) oraz [router logowania backend/app/routers/auth.py](../backend/app/routers/auth.py).
* **Przed czym chroni:** przed atakami słownikowymi i siłowymi (w tym na klastrach GPU/ASIC) w przypadku wycieku bazy danych – Argon2id jest funkcją *memory-hard*, zwycięzcą Password Hashing Competition, odporną również na ataki kanałem czasowym.
* **Dodatkowa ochrona:** przy logowaniu się nieistniejącym loginem serwer wykonuje weryfikację hasła wobec stałego skrótu „pozornego” (`verify_dummy_password`), co ujednolica czas odpowiedzi i uniemożliwia wyliczanie istniejących kont (user enumeration).

### 5.2. Klucze API Czujników: Jednorazowy Podgląd i Haszowanie SHA-256

* **Gdzie w kodzie:** [backend/app/security.py](../backend/app/security.py) (funkcje `generate_api_key`, `hash_api_key`), [backend/app/routers/sensors.py](../backend/app/routers/sensors.py) oraz [backend/app/routers/measurements.py](../backend/app/routers/measurements.py).
* **Przed czym chroni:** przed przejęciem tożsamości czujnika i fałszowaniem telemetrii miejskiej w razie nieautoryzowanego odczytu bazy danych.
* **Zasada działania:** przy rejestracji czujnika generowany jest kryptograficznie losowy klucz `secrets.token_urlsafe(32)` (43 znaki, spełnia minimalne 32 znaki z T5). Klucz jest wyświetlany administratorowi **dokładnie jeden raz** (panel admina i odpowiedź `201 Created`). W bazie zapisywany jest wyłącznie skrót **SHA-256**; przy każdym pomiarze serwer haszuje otrzymany nagłówek `X-API-Key` i porównuje jego skrót z bazą.

---

## 6. Rozszerzenia Kontraktu API

1. **Transmisja na żywo przez WebSocket (`/ws/telemetry`, punkt dodatkowe +3):** przy każdym poprawnym zapisie `POST /api/measurements` serwer asynchronicznie rozsyła pomiar do połączonych klientów; wykres i tabela aktualizują się natychmiast bez odpytywania serwera.
2. **Globalny nagłówek `Content-Security-Policy`** (oraz `X-Content-Type-Options: nosniff`): `default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; img-src 'self' data: https:; connect-src 'self' ws: wss: https:; font-src 'self' data: https://cdn.jsdelivr.net; frame-ancestors 'none'; base-uri 'self'; form-action 'self'` – ochrona przed XSS i clickjackingiem (domena `cdn.jsdelivr.net` wymagana wyłącznie dla Swagger UI pod `/docs`).
3. **CI w GitHub Actions (punkt dodatkowe +2):** trójstopniowy pipeline uruchamiany przy push/PR – testy Pytest na macierzy Python 3.11/3.12/3.14, kompilacja i typecheck frontendu (Node 20), weryfikacja wdrożenia oficjalnymi testami kontraktu [zai-tests.mjs](zai-tests.mjs) (etap E1).

---

## 7. Deklaracja Użycia Narzędzi Sztucznej Inteligencji (AI)

Zgodnie z zasadami realizacji projektu ZAI 26Z:

* **Zastosowane narzędzie:** asystent programistyczny Antigravity (Google DeepMind) w trybie pair programming.
* **Zakres wykorzystania:**
  1. Konsultacja architektury modułowej FastAPI oraz modeli bazodanowych SQLAlchemy.
  2. Generowanie przypadków testowych w Pytest (obsługa błędów RFC 9457, walidacja granic przedziałów serii).
  3. Audyt kryteriów dostępności WCAG 2.2 AA (rozróżnianie serii kształtami geometrycznymi, obsługa klawiatury, kontrast kolorów).
* **Oświadczenie:** cały oddany kod, konfiguracja oraz dokumentacja zostały przeze mnie zweryfikowane, przetestowane i wdrożone; ponoszę pełną odpowiedzialność za działanie i bezpieczeństwo aplikacji.
