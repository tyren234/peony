# Scenariusz filmiku

## Przygotowanie

- Otworzyć wdrożoną aplikację pod adresem
  [https://waterdeep-watchtower-dvhshwbba8dvg4en.swedencentral-01.azurewebsites.net](https://waterdeep-watchtower-dvhshwbba8dvg4en.swedencentral-01.azurewebsites.net).
- Cały czas nagrywać widoczny pasek adresu. Pokazywać aplikację wdrożoną na Azure, a nie wersję lokalną.
- Zalogować się jako administrator:
  - login: `admin`
  - hasło: `HasloAdministratora123!`
- Przygotować terminal z generatorem, widocznym oknem aplikacji i panelem administratora.

```bash
cd ~/projects/peony
```

- Zachować pełny klucz API pokazany po rejestracji czujnika i zapisać go w zmiennej terminala:

```bash
export SENSOR_API_KEY='WKLEJ_TUTAJ_KLUCZ_API'
export API_URL='https://waterdeep-watchtower-dvhshwbba8dvg4en.swedencentral-01.azurewebsites.net'
```

## F1. Wynik pomiaru

- Przed prezentacją powiedzieć lub wyświetlić `F1`.
- Pokazać wykres i tabelę z przykładowymi pomiarami.
- Wyjaśnić, że każdy wynik zawiera wartość liczbową, znacznik czasu oraz identyfikatory serii i czujnika.
- Pokazać jeden wynik przesłany przez API w tabeli i na wykresie.
- Dla potwierdzenia implementacji krótko pokazać:
  [router pomiarów](../backend/app/routers/measurements.py),
  [model pomiaru](../backend/app/models.py),
  [schemat pomiaru](../backend/app/schemas/measurements.py).

## F2. Seria pomiarowa

- Przed prezentacją powiedzieć lub wyświetlić `F2`.
- Pokazać serię z nazwą, zakresem `min/max`, kolorem i jednostką.
- Wystarczy pokazać serię na wykresie jako osobną krzywą i w tabeli jako osobną wartość.
- Wyjaśnić, że seria grupuje pomiary z jednego eksperymentu lub przypisanych do niej czujników.

## F3. Role użytkowników i uprawnienia

- Przed prezentacją powiedzieć lub wyświetlić `F3`.
- Najpierw pokazać aplikację jako czytelnik bez logowania i potwierdzić możliwość przeglądania wykresu i tabeli.
- Zalogować się jako administrator i pokazać panel zarządzania seriami i czujnikami.
- Zaznaczyć, że czytelnik nie może wysyłać ani edytować pomiarów z poziomu interfejsu.

## F8. Konto administratora

- Przed prezentacją powiedzieć lub wyświetlić `F8`.
- Pokazać zalogowanie administratora.
- Otworzyć ekran zmiany hasła i krótko pokazać formularz.
- Dla demonstracji można zmienić hasło, następnie się wylogować i zalogować ponownie nowym hasłem.
- Po logowaniu pokazać wylogowanie i ponowne zalogowanie.

## F12 i F13. Rejestracja czujnika i generator

- Przed prezentacją powiedzieć lub wyświetlić `F12`, a następnie `F13`.
- Zalogowanym administratorze otworzyć zarządzanie czujnikami.
- Zarejestrować serię `Przykładowa Metryka` z zakresem `0–100`.
- Zarejestrować czujnik `Czujnik demonstracyjny`, wybierając serię `Przykładowa Metryka`.
- Po utworzeniu czujnika pokazać klucz API wyświetlony przez aplikację dokładnie jeden raz.
- Skopiować klucz do zmiennej `SENSOR_API_KEY` zgodnie z komendami z sekcji przygotowania.
- Pokazać uruchomienie [generatora](../generator/cli.py) dla poprawnych pomiarów:

```bash
python3 generator/cli.py \
  --api "$API_URL" \
  --key "$SENSOR_API_KEY" \
  --mode sine \
  --min-value 0 \
  --max-value 100 \
  --count 20 \
  --interval 3
```

- W tej komendzie `--count 20` oznacza 20 pomiarów, `--interval 1` oznacza jeden pomiar co sekundę, a `--mode sine` generuje wartości z przedziału `0–100`.
- Pokazać pomyślnie wysłane wyniki na wykresie i w tabeli.

## F4. Walidacja zakresu

- Przed prezentacją powiedzieć lub wyświetlić `F4`.
- Uruchomić generator w trybie `out-of-range`, który dla zakresu `0–100` generuje wartość `115`:

```bash
python3 generator/cli.py \
  --api "$API_URL" \
  --key "$SENSOR_API_KEY" \
  --mode out-of-range \
  --min-value 0 \
  --max-value 100 \
  --count 5 \
  --interval 1
```

- Pokazać odpowiedź serwera `422` z czytelnym komunikatem o przekroczeniu zakresu `0–100`.
- Pokazać, że niepoprawny pomiar nie pojawia się na wykresie ani w tabeli.
- Dla dodatkowego, jednoznacznego żądania HTTP można uruchomić również:

```bash
curl -i \
  -X POST "$API_URL/api/measurements" \
  -H "X-API-Key: $SENSOR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": 150}'
```

- Odpowiedź powinna mieć kod `422` i komunikat o wartości spoza zakresu serii.
- Opcjonalnie pokazać próbę zmiany zakresu serii tak, aby wykluczyć istniejący pomiar; formularz lub serwer powinien odrzucić zmianę.
- Można krótko wskazać [walidację w routerze pomiarów](../backend/app/routers/measurements.py).
- Można też pokazać to w swaggerze

## F5. Filtrowanie

- Przed prezentacją powiedzieć lub wyświetlić `F5`.
- Wybrać konkretną serię lub kilka serii widocznych na wykresie.
- Zmienić zakres dat i czasu, a następnie pokazać zawężenie wyników w wykresie i tabeli.
- Wyjaśnić, że zmiana filtrów ogranicza obie prezentacje danych.

## F6. Powiązanie tabeli z wykresem

- Przed prezentacją powiedzieć lub wyświetlić `F6`.
- Kliknąć jeden z wierszy tabeli.
- Pokazać odpowiadający mu wyróżniony punkt na wykresie.
- Powtórzyć czynność dla drugiego rekordu, aby potwierdzić działanie powiązania.

## F7. Wydruk

- Przed prezentacją powiedzieć lub wyświetlić `F7`.
- Wybrać interesujące serie i przedział czasu.
- Otworzyć podgląd wydruku lub funkcję drukowania przeglądarki.
- Pokazać, że wydruk zawiera skonfigurowany wykres i tabelę.
- Potwierdzić, że przyciski, formularze i inne elementy sterujące nie są widoczne na wydruku.

## F9. Zachowanie interfejsu i obsługa błędów

- Przed prezentacją powiedzieć lub wyświetlić `F9`.
- Pokazać zatwierdzanie formularza klawiszem Enter.
- Wrócić do formularza administratora i przesłać niepoprawne dane; pokazać walidację po stronie interfejsu.
- Pokazać komunikat ładowania podczas wykonywanego żądania.
- Krótko pokazać komunikat błędu dla problemu z połączeniem z serwerem.

## F10. Responsywność

- Przed prezentacją powiedzieć lub wyświetlić `F10`.
- Rozszerzyć przeglądarkę w wersję mobilną o szerokości co najmniej 360 px.
- Pokazać widok dashboardu i panelu administratora na telefonie.
- Następnie pokazać tablet lub okno pośredniej szerokości i wersję desktopową.
- Potwierdzić, że wykres, tabela i formularze pozostają czytelne i używalne.

## F11. Przykładowe dane

- Przed prezentacją powiedzieć lub wyświetlić `F11`.
- Pokazać co najmniej trzy serie z co najmniej 15 pomiarami każda.
- Wyjaśnić, że dane zostały przygotowane przez generator, a nie wpisane bezpośrednio do bazy.
- Dane przykładowe można przygotować za pomocą skryptu startowego:

```bash
./run.sh --seed-only
```

- Polecenie zasilenia bazy uruchamia seeder [seed_waterdeep.py](../generator/seed_waterdeep.py), który wysyła dane przez API.

## F13. Możliwości generatora

- Przed prezentacją powiedzieć lub wyświetlić ponownie `F13`.
- Pokazać adres API, klucz czujnika, liczbę pomiarów i profil wartości.
- Pokazać tryby losowy i sinusoidalny za pomocą konkretnych komend:

```bash
python3 generator/cli.py \
  --api "$API_URL" \
  --key "$SENSOR_API_KEY" \
  --mode random \
  --min-value 0 \
  --max-value 100 \
  --count 10 \
  --interval 1
```

```bash
python3 generator/cli.py \
  --api "$API_URL" \
  --key "$SENSOR_API_KEY" \
  --mode sine \
  --min-value 0 \
  --max-value 100 \
  --count 10 \
  --interval 1
```

- Jeśli czujnik został wyrejestrowany, ponownie zarejestrować czujnik `Czujnik demonstracyjny` i zapisać nowy klucz jako `SENSOR_API_KEY` przed pokazaniem pomiarów historycznych.
- Pokazać możliwość generowania danych historycznych, np. następującą komendą:

```bash
python3 generator/cli.py \
  --api "$API_URL" \
  --key "$SENSOR_API_KEY" \
  --mode sine \
  --min-value 0 \
  --max-value 100 \
  --history \
  --count 20 \
  --step-minutes 15
```

- Parametr `--history` powoduje ustawienie znacznika czasu pomiarów w przeszłości, a `--step-minutes 15` ustawia odstęp 15 minut między kolejnymi wynikami.

## F12. Końcowy cykl wyrejestrowania czujnika

- Przed prezentacją powiedzieć lub wyświetlić ponownie `F12`.
- Powrócić do listy czujników i wyrejestrować czujnik użyty wcześniej w demonstracji.
- Pokazać, że klucz tego czujnika natychmiast przestaje działać.
- Uruchomić generator z tym samym kluczem i pokazać odpowiedź `401`:

```bash
python3 generator/cli.py \
  --api "$API_URL" \
  --key "$SENSOR_API_KEY" \
  --mode constant \
  --constant-value 50 \
  --count 3 \
  --interval 1
```

- Można dodatkowo wysłać jeden pomiar bezpośrednio przez `curl`, aby jasno pokazać odmowę API:

```bash
curl -i \
  -X POST "$API_URL/api/measurements" \
  -H "X-API-Key: $SENSOR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": 50}'
```

- Odpowiedź powinna mieć kod `401 Unauthorized` i komunikat `Invalid sensor API key`.
- Potwierdzić, że wcześniej zapisane pomiary czujnika pozostają na wykresie i w tabeli.

## Elementy bezpieczeństwa

- Krótko pokażyć dwa wybrane elementy zabezpieczeń.
- Pierwszy element: hasła administratorów są przechowywane jako skróty Argon2id.
  Można wskazać [moduł bezpieczeństwa](../backend/app/security.py).
- Drugi element: klucze API czujników są jednorazowo wyświetlane, a w bazie przechowywany jest tylko ich skrót SHA-256.
  Można wskazać [rejestrację czujnika](../backend/app/routers/sensors.py) i [autoryzację pomiaru](../backend/app/routers/measurements.py).

## Rozszerzenia i zakończenie

- Krótko powiedzieć o możliwych rozszerzeniach: aktualizacja wykresu przez WebSocket, testy CI lub inne zaimplementowane elementy dodatkowe.
- Na zakończenie pokazać ostatni obraz z wykresem i listą czujników.
- Pokazać ponownie pełny adres wdrożonej aplikacji w pasku przeglądarki.
- Nagranie zakończyć na stronie aplikacji, bez przełączania do środowiska lokalnego.
