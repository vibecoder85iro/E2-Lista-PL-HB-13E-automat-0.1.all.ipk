# E2-Lista-PL-HB-13E-automat-0.3.1.all.ipk

# Aktualizuj Listę HB – Enigma2

Automatyczny skrypt do pobierania, aktualizacji i instalacji listy kanałów HB i pikon kanałów w dekoderach opartych na systemie Enigma2 OpenATV 7.x-8.0.1 
Na starszych wersjach OpenATV też powinno działać ale ale za ewentualne błędy nie odpowiadam.

Skrypt pobiera listę kanałów i ikony, sprawdza jej poprawność, wykonuje kopię zapasową aktualnej konfiguracji, a następnie instaluje nową listę kanałów. Dodatkowo konfiguruje podstawowe ustawienia enigma2 aby trochę lepiej wyglądało i działało. 

## ✨ Funkcje

- Automatyczne pobieranie najnowszej listy HB.
- Instalacja listy kanałów bez konieczności ręcznego rozpakowywania archiwum.
- Sprawdzanie poprawności pobranego archiwum przed instalacją.
- Weryfikacja wymaganych plików, w tym `lamedb`, `bouquets.tv` oraz `userbouquet.polskie.tv`.
- Automatyczna kopia zapasowa aktualnej konfiguracji Enigma2.
- Usuwanie starych bukietów przed instalacją nowej listy.
- Pomijanie pliku `settings` podczas instalacji archiwum.
- Ustawianie odpowiednich opcji Enigma2, w tym domyślnego bukietu kanałów.
- Zachowanie aktualnie wybranego kanału (`config.tv.lastservice`).
- Usuwanie nieaktualnego pliku `lamedb5`.
- Blokada równoczesnego uruchomienia kilku instancji skryptu.
- Logowanie przebiegu aktualizacji.
- Automatyczne przywracanie poprzedniej konfiguracji w przypadku błędu (mechanizm awaryjny).
- Możliwość automatycznego uruchamiania aktualizacji według harmonogramu.

## 📦 Instalacja
One-Liner Instalacja z Terminala:
```bash
wget -O /tmp/aktualizuj-liste-hb_0.3.1_all.ipk "https://raw.githubusercontent.com/vibecoder85iro/E2-Lista-PL-HB-13E-automat-0.1.all.ipk/main/aktualizuj-liste-hb_0.3.1_all.ipk" && opkg install /tmp/aktualizuj-liste-hb_0.3.1_all.ipk
```
### Metoda 2 – instalacja pakietu IPK

1. Pobierz pakiet `aktualizuj-liste-hb` w formacie IPK.
2.
```bash
https://github.com/vibecoder85iro/E2-Lista-PL-HB-13E-automat-0.1.all.ipk/blob/main/aktualizuj-liste-hb_0.3.1_all.ipk
```
3. Prześlij plik na dekoder.
4. Zainstaluj z wtyczki Menedzer Plików lub:
5. Zaloguj się do dekodera przez SSH lub terminal
6. Wykonaj polecenie:

```bash
opkg install /ścieżka/do/pliku.ipk
```

Przykład, jeśli plik znajduje się na dysku HDD:

```bash
opkg install /tmp/aktualizuj-liste-hb.ipk
```

Pakiet instaluje skrypt w odpowiedniej lokalizacji i automatycznie uruchamia pierwszą aktualizację po instalacji.

## ▶️ Uruchamianie skryptu

Aktualizację można uruchomić ręcznie z poziomu terminala:

```bash
/usr/script/aktualizuj_liste_hb.sh
```

Skrypt sam pobierze archiwum, sprawdzi jego poprawność, wykona kopię zapasową i rozpocznie instalację listy.

Po zakończeniu aktualizacji Enigma2 zostanie ponownie uruchomiona, aby załadować nową listę kanałów.

## 🔄 Automatyczne aktualizacje

Skrypt może być uruchamiany automatycznie przez system CRON.

Domyślny harmonogram:

```cron
0 12 1,10,20 * * /usr/script/aktualizuj_liste_hb.sh # HB_AUTO_UPDATE
```

Oznacza to automatyczną aktualizację:

- pierwszego dnia miesiąca o godzinie 12:00.
- dziesiątego dnia miesiąca o godzinie 12:00.
- dwudziestego dnia miesiąca o godzinie 12:00.

Nie ma potrzeby ręcznego uruchamiania aktualizacji, jeśli harmonogram jest aktywny.

## 💾 Kopie zapasowe

Przed instalacją nowej listy skrypt wykonuje kopię zapasową aktualnych plików Enigma2.

Lokalizacja kopii:

```bash
/etc/enigma2/Backup/
```

Każda aktualizacja tworzy osobny katalog z datą i godziną wykonania.

Przykład:

```text
/etc/enigma2/Backup/
└── backup_20261212_054238_5003/
```

Dzięki temu można zachować poprzednią konfigurację przed instalacją nowej listy.

## 📝 Logi

Skrypt zapisuje przebieg aktualizacji w pliku:

```bash
/var/log/aktualizuj_liste_hb.log
```

Aby wyświetlić cały log:

```bash
cat /var/log/aktualizuj_liste_hb.log
```

Aby obserwować przebieg aktualizacji na bieżąco:

```bash
tail -f /var/log/aktualizuj_liste_hb.log
```

## ⚙️ Wymagania

Dekoder powinien posiadać:
Skrypt automatycznie sprawdza te zależności i instaluje w razie potrzeby.
- System Enigma2.
- Dostęp do Internetu.
- Narzędzie `wget`.
- Narzędzie `unzip`.
- Możliwość wykonywania skryptów powłoki.
- Dostęp do katalogu `/etc/enigma2`.

## 📂 Lokalizacje plików

| Element | Lokalizacja |
|---|---|
| Skrypt aktualizujący | `/usr/script/aktualizuj_liste_hb.sh` |
| Kopie zapasowe | `/etc/enigma2/Backup/` |
| Log aktualizacji | `/var/log/aktualizuj_liste_hb.log` |
| Znacznik ostatniej aktualizacji | `/etc/enigma2/.aktualizuj_liste_last_update` |
| Blokada uruchomienia | `/tmp/aktualizuj_liste_hb.lock` |

## ❗ Ważne informacje

- Przed instalacją nowej listy wykonywana jest kopia zapasowa istniejących plików.
- Plik `/etc/enigma2/settings` nie jest zastępowany zawartością archiwum.
- Skrypt ustawia wymagane opcje Enigma2, w tym domyślny bukiet kanałów.
- Aktualnie wybrany kanał (`lastservice`) pozostaje bez zmian.
- Przed instalacją sprawdzana jest poprawność pobranego archiwum.
- W przypadku wykrycia błędu instalacja nie powinna być kontynuowana.
- Przywracanie poprzedniej konfiguracji jest mechanizmem awaryjnym i nie zastępuje niezależnej kopii zapasowej dekodera.

## 🧑‍💻 Informacje o projekcie

**Nazwa:** Aktualizuj Listę HotBird 13.E
**Wersja:** 0.3.1 Beta  
**Platforma:** Enigma2  OpenATV 7.x-8.x

Projekt powstał w celu uproszczenia aktualizacji listy kanałów HB oraz zautomatyzowania całego procesu konfiguracji i wgrywania picon (standardowych ikon) kanałów.

Wszelkie uwagi, propozycje zmian i zgłoszenia błędów są mile widziane.

*uruchamiasz ten skrypt na własną odpowiedzialność. ogólnie nic nie powinno się zepsuć ale zawsze istnieje takie ryzyko. To jest kod open source. Każdy może przeczytać i nie zgodzić się z kodem i nie instalować. 
