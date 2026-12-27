# Radio-Control-By-JWK

Sterowanie radiami **Yaesu** i **Icom** z komputera: przez USB na miejscu albo przez sieć (VPN) z drugiego komputera i z przeglądarki. Od 1 do 3 radiów w jednym oknie, wbudowane FT8/FT4, dekoder CW, SSTV i log łączności. Interfejs po polsku. Windows, Linux i Raspberry Pi.

**[⬇ Pobierz najnowszą wersję](https://github.com/sq9jwk/Radio-Control-by-JWK/releases/latest)**

![Dwa radia w jednym oknie: FTDX10 z wodospadem i FT-991](screeny/panel.png)

<sub>Zrzuty pochodzą z programu pracującego na symulatorze radia, z przykładowymi danymi. Sygnały na zrzutach FT8, CW i SSTV są testowe, podane z zewnątrz: sam symulator nie nadaje stacji, więc te okna będą w nim puste.</sub>

## Spis treści

- [Co potrafi](#co-potrafi)
- [Tryby pracy: OFFLINE i ONLINE](#tryby-pracy-offline-i-online)
- [Instalacja i pierwsze uruchomienie](#instalacja-i-pierwsze-uruchomienie)
- [Obsługiwane radia](#obsługiwane-radia)
- [Bezpieczeństwo nadawania](#bezpieczeństwo-nadawania)
- [Czego jeszcze nie sprawdzono](#czego-jeszcze-nie-sprawdzono)

## Co potrafi

Zakres funkcji zależy od radia: najwięcej mają FTDX10 i FT-991.

### Panel radia

- Częstotliwość na dużym wyświetlaczu (strojenie kółkiem myszy nad cyfrą, dwuklik = wpisanie), VFO A/B.
- S-metr / moc, ALC i SWR.
- Pasmo, emisja, moc, szerokość filtra, blokada szumów, NB, DNR, PTT.
- Clarifier, shift przemiennika, tuner, kanały pamięci i skanowanie.
- Odsłuch radia w głośnikach komputera i nadawanie z mikrofonu komputera (przez kartę USB radia).
- Widmo audio z notchem i konturem przeciąganymi myszą, bandplan IARU.
- Wodospad pasma w FTDX10 z klikaniem w sygnał. **Wymaga dodatkowej płytki ESP32-C3** podłączonej do gniazda ACC radia (nie jest częścią programu).

### FT8 i FT4

Własny dekoder i nadawanie, bez WSJT-X: wodospad, lista stacji z kolorami (woła mnie, nowa strefa, nowy kraj, już w logu), auto-sekwencja QSO, kontrola odchyłki zegara, import i eksport ADIF.

![Okno FT8 w trakcie nadawania](screeny/ft8.png)

### CW

Dekoder z siecią neuronową (działa lokalnie, bez internetu), do 8 stacji naraz, podpowiadanie znaku korespondenta, makra F1–F8 i nadawanie przez keyer radia (tylko Yaesu).

![Okno CW z trzema stacjami](screeny/cw.png)

### SSTV (tylko odbiór)

Martin, Scottie, Robot i PD. Tryb rozpoznaje się z nagłówka, program sam koryguje niedostrojenie i pochylenie obrazu, a obrazy zapisuje do PNG.

![Odebrany obraz SSTV](screeny/sstv.png)

### Log łączności

Jeden log ADIF dla FT8/FT4, CW i łączności wpisywanych ręcznie (SSB). Częstotliwość, pasmo, emisja i czas biorą się z radia. Pola SOTA, POTA, WWFF i inne. Opcjonalnie dane korespondenta z HamQTH (z własnym kluczem).

![Formularz łączności pod panelem FT-991](screeny/log.png)

### EQ: korektor mikrofonu i filtry odbioru

Graficzna edycja ustawień z menu radia (FTDX10, FT-991), z pięcioma zapisywanymi zestawami.

![Korektor mikrofonu](screeny/eq.png)

### Ponadto

- **Transwertery** (np. QO-100, 23 cm, 13 cm): częstotliwość po stronie transwertera i ograniczenie mocy radia.
- **Nagrywanie** odbioru i własnego głosu do plików WAV.
- **Kamery** USB i IP (RTSP, MJPEG) w osobnych oknach, np. podgląd anten.
- **Kopia i przywracanie** wszystkich danych do pliku ZIP.

## Tryby pracy: OFFLINE i ONLINE

Obok nazwy radia widać, w którym trybie pracujesz.

- **OFFLINE**: radio jest podłączone kablem USB do tego komputera. Nazwa dotyczy miejsca, w którym stoi radio, a nie internetu: ten tryb działa całkiem bez sieci.
- **ONLINE**: radio stoi przy innym komputerze (serwerze), a Ty sterujesz nim przez sieć, z programu albo z przeglądarki.

```mermaid
flowchart LR
    subgraph dom["Komputer przy radiu (serwer)"]
        R["Radio"] -- USB --- S["Program / serwer"]
    end
    S -- "VPN lub LAN (TLS)" --- A["Program na drugim komputerze<br/>ONLINE"]
    S -- "HTTPS" --- W["Przeglądarka, telefon<br/>ONLINE"]
```

### Co gdzie działa

| | OFFLINE (program przy radiu) | ONLINE: program | ONLINE: przeglądarka |
|---|---|---|---|
| Co instalujesz u siebie | program | program | nic |
| Liczba radiów w oknie | 1–3 | 1–3 | pierwsze 2 |
| Odsłuch i mikrofon | tak | tak, przez sieć | tak, przez sieć |
| Gdzie zapisują się łączności | na tym komputerze | na Twoim komputerze | w przeglądarce, potem „Pobierz ADIF” |
| Obrazy SSTV | na tym komputerze | przenoszą się na Twój komputer | lista na stronie, pobierasz |
| Znak i lokator do FT8 | z ustawień programu | z Twojego komputera | wpisane na stronie |
| Kto liczy FT8/FT4 | ten komputer | serwer | serwer |
| Dekoder CW | tak | tak | tak |
| Nadawanie CW | tak | tak | nie |
| SSTV (odbiór) | tak | tak | tak |
| Nagrywanie | tak | tak, na Twoim komputerze | nie |
| EQ i edycja logu | tak | tak | nie |
| Wodospad radia (FTDX10 + ESP32) | tak | tak, jeśli serwer udostępnia | tak, jeśli serwer udostępnia |
| Kamery | tak | tak, jeśli serwer udostępnia | nie |
| Częstotliwość po stronie transwertera | tak | tak | tylko w sekcji FT8, gdy transwerter ustawiono na serwerze; panel pokazuje częstotliwość radia |

W trybie ONLINE pliki zostają na serwerze tylko do czasu odebrania. Gdy łącze padnie, czekają i dochodzą po ponownym połączeniu. Ustawienia, hasło i certyfikat serwera zostają na serwerze.

### Program zdalny

![Dwa radia w trybie ONLINE](screeny/online.png)

### Przeglądarka i telefon

Strona rusza razem z serwerem. Nadawanie trzeba najpierw odblokować (przytrzymanie kłódki).

![Strona www na komputerze](screeny/www-komputer.png)

<img src="screeny/www-telefon.png" alt="Strona www na telefonie" width="300">

### Jak uruchomić pracę zdalną

**1. Serwer** (komputer z radiami) można uruchomić na trzy sposoby:

| Sposób | Jak |
|---|---|
| W zwykłym programie | ⚙ > Sieć > Serwer: włącz i ustaw hasło |
| Okno serwera (mały podgląd radiów) | plik `Radio-Control-By-JWK-Serwer` |
| Bez ekranu, np. Raspberry Pi przez SSH | `--setup`, potem `--server` albo `install-service.sh` |

![Okno serwera po uruchomieniu](screeny/serwer.png)

**2. Program na drugim komputerze:** ⚙ > Sieć > Klient: adres serwera, port (domyślnie 50432) i hasło. Przy pierwszym połączeniu porównaj odcisk certyfikatu z tym na serwerze. Potem ⚙ > Radio > Port CAT: wybierz „Zdalne: …”.

**3. Przeglądarka:** `https://adres-serwera:50433` i hasło serwera. Przeglądarka raz ostrzeże o własnym certyfikacie.

> Pracuj zdalnie tylko w sieci lokalnej albo przez VPN. Nie wystawiaj portów serwera do internetu.
> Serwer i program zdalny muszą być w **tej samej wersji**, aktualizuj je razem.

## Instalacja i pierwsze uruchomienie

### Pliki do pobrania

| System | Plik w [wydaniu](https://github.com/sq9jwk/Radio-Control-by-JWK/releases/latest) |
|---|---|
| Windows | `Radio-Control-By-JWK-<wersja>.exe` (bez instalacji) |
| Windows, samo okno serwera | `Radio-Control-By-JWK-Serwer-<wersja>.exe` |
| Linux x86_64 | `…-linux-x86_64.tar.gz` |
| Raspberry Pi 64-bit | `…-linux-arm64-rpi.tar.gz` |

**Linux / Raspberry Pi** (Ubuntu 22.04+, Debian 12+, Raspberry Pi OS Bookworm 64-bit lub nowszy):

```bash
sudo apt install libportaudio2 libxcb-cursor0
sudo usermod -aG dialout $USER      # dostęp do portów radia; potem zaloguj się ponownie
tar xzf Radio-Control-By-JWK-*-linux-*.tar.gz
cd Radio-Control-By-JWK
./Radio-Control-By-JWK
```

Serwer bez ekranu:

```bash
./Radio-Control-By-JWK --setup      # ustawienia w terminalu
./Radio-Control-By-JWK --server     # serwer
./install-service.sh                # serwer jako usługa, start razem z komputerem
```

### Podłączenie radia

1. Zainstaluj sterownik USB producenta radia (Yaesu: „Virtual COM Port Driver”).
2. Ustaw w radiu prędkość CAT (np. 38400). W FT-991: menu **031** CAT RATE, **033** CAT RTS = DISABLE.
3. W programie: ⚙ > Radio: wybierz model i port (w Yaesu to **Enhanced COM Port**) albo użyj „Wykryj radio”. Kliknij „Połącz”.
4. Zamknij inne programy korzystające z tego portu (WSJT-X, Log4OM, flrig).

Żeby FT-991 nadawał dźwięk z komputera, w menu ustaw źródło modulacji na **REAR** i port na **USB** (dla SSB menu 108 i 111, DATA 070 i 072, AM 045 i 048, FM 074 i 077).

**Bez radia:** w ⚙ > Radio wybierz port **Symulator** i obejrzyj program.

## Obsługiwane radia

| Radio | Sprawdzone na prawdziwym sprzęcie |
|---|---|
| Yaesu FT-991 / FT-991A | **tak** (FT-991) |
| Yaesu FTDX10 | **tak** |
| Yaesu FTX-1 | **tak** |
| Yaesu FT-891, FT-710, FTDX101D/MP | nie |
| Icom IC-7300, IC-705, IC-7610, IC-9700 | nie |

Radia niesprawdzone mają w programie dopisek „niesprawdzone na sprzęcie” i mniej funkcji (w Icomach nie ma m.in. pamięci, skanu, notcha i EQ). Zgłoszenia z prób są mile widziane.

## Bezpieczeństwo nadawania

- PTT działa tylko w pasmach amatorskich (przy transwerterze: w jego zakresie).
- Nadawanie wyłącza się po 3 minutach, przy rozłączeniu i przy zamknięciu programu.
- Zdalnie: gdy łącze zniknie na 1,5 s, serwer sam kończy nadawanie z PTT i FT8.
- Jedno radio ma jednego sterującego, pozostali tylko podglądają.
- Połączenie jest szyfrowane (TLS), a hasło nie jest przesyłane przez sieć w programie zdalnym.

## Czego jeszcze nie sprawdzono

- Nadawanie CW przez keyer radia nie było sprawdzone na sprzęcie. Uwaga: nadpisuje **pamięć keyera nr 1**.
- FT8/FT4: zgodność z WSJT-X i praca w eterze nie są sprawdzone.
- Praca zdalna: okno serwera z prawdziwym radiem, klient z innego komputera, VPN i słabe łącze nie są sprawdzone (przy słabym łączu nadawanie FT8 może się wyłączać).
- SSTV i dekoder CW były testowane na ograniczonej liczbie prawdziwych sygnałów.
- Kamery, Safari/iOS i Firefox: niesprawdzone.

## Dane i aktualizacje

Ustawienia, log i certyfikat są w `%APPDATA%\Radio-Control-By-JWK` (Windows) albo `~/.local/share/Radio-Control-By-JWK` (Linux), więc podmiana programu niczego nie kasuje. Uwaga: klucze i hasła (np. kamer) są zapisane w pliku ustawień bez szyfrowania.

Gdy pojawi się nowe wydanie, program pokazuje to przy starcie i w ⚙ > „O programie”. Sam niczego nie podmienia.
