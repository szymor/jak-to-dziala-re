# Jak to działa? — port na C i SDL3

[![build](https://github.com/szymor/jak-to-dziala-re/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/szymor/jak-to-dziala-re/actions/workflows/build.yml)

Multimedialna encyklopedia *Jak to działa?* (DK, 1996; w oryginale *The Way Things Work*) uruchamiana na współczesnym Linuksie i Windowsie, bez emulatora. To napisany od nowa odtwarzacz w C17 i SDL3, który czyta dane z **Twojej własnej kopii** płyty CD.

**Repozytorium i paczki nie zawierają plików z płyty.** Potrzebny jest obraz ISO albo katalog ze skopiowaną zawartością CD.

*English: a C17/SDL3 reimplementation of the player for the Polish edition of DK's* The Way Things Work *(1996). You need your own copy of the CD. The technical documentation in [`docs/`](docs) is in English.*

![Ekran Warsztatu w porcie: półki z przyrządami, a po lewej pasek nawigacji](docs/screenshot.png)

## Stan projektu

Działa całość: wszystkie działy, animacje i dźwięki, Indeks, pomoc oraz Opcje. Zachowanie programu odtworzono na podstawie analizy oryginalnego kodu. 17 ekranów kontrolnych porównano z oryginałem uruchomionym pod Wine: są identyczne poza [opisanymi wyjątkami](docs/TESTING.md#regression-against-the-original).

Port powstał dla polskiego wydania i tylko z nim był sprawdzany.

## Szybki start

1. Pobierz paczkę dla Linuksa lub Windowsa (x86_64) z [najnowszego wydania](https://github.com/szymor/jak-to-dziala-re/releases/latest) i rozpakuj ją. SDL jest już wbudowane.
2. Uruchom `twtw.exe` (Windows) albo `bin/twtw` (Linux).
3. Wskaż obraz ISO płyty. Program zapamięta wybór.

Ścieżkę do obrazu ISO lub katalogu z zawartością płyty można też podać w wierszu poleceń:

```bash
bin/twtw "Jak To Działa.iso"
```

## Sterowanie

Mysz działa tak jak w oryginale. Na ekranie Indeksu można też pisać, przewijać listę klawiszami strzałek, Page Up, Page Down, Home i End oraz zatwierdzać wybór klawiszem Enter. Port dodaje kilka skrótów:

| Klawisz | Działanie |
|---|---|
| Backspace | Wróć |
| Esc | zatrzymanie dźwięku lub animacji albo zamknięcie okienka |
| F11, Alt+Enter | pełny ekran |

## Opcje

| Opcja | Działanie |
|---|---|
| `--fullscreen` / `--windowed` | pełny ekran / okno |
| `--integer-scale` / `--smooth-scale` | skalowanie o całkowitą wielokrotność pikseli / płynne |
| `--viewer DANE [NAZWA]` | przeglądarka bitmap i animacji, np. `--viewer "Jak To Działa.iso" AIRP0M1A` |

`DANE` to obraz ISO lub katalog z zawartością płyty. Ustawienia ekranu i skalowania są zapamiętywane; na Linuksie w pliku `~/.local/share/twtw/Jak to dziala/settings.cfg`.

Lista w Indeksie korzysta z czcionki Times New Roman lub zgodnej z nią, np. Liberation Serif. Jeśli program żadnej nie znajdzie, wskaż plik `.ttf` w zmiennej środowiskowej `TWTW_FONT`.

## Kompilacja

Potrzebne są: CMake 3.20 lub nowszy, Ninja, kompilator C17 oraz biblioteki SDL3 i SDL3_ttf.

```bash
cmake -S . -B build -G Ninja
```

```bash
cmake --build build
```

```bash
build/twtw "Jak To Działa.iso"
```

Jeśli nie masz SDL3 lub SDL3_ttf w systemie, dodaj do pierwszego polecenia `-DTWTW_VENDOR_SDL=ON`. CMake pobierze wtedy ich źródła i dołączy obie biblioteki statycznie. Pakiety systemowe potrzebne do zbudowania SDL na Ubuntu wymienia [build.yml](.github/workflows/build.yml).

### Instalacja i paczki

```bash
cmake --install build --prefix ~/.local
```

Paczkę (`.tar.gz` na Linuksie, `.zip` na Windowsie) tworzy `cpack` uruchomiony w katalogu `build`. Wersję dla Windowsa można skompilować na Linuksie za pomocą MinGW-w64:

```bash
cmake -S . -B build-win -G Ninja -DCMAKE_BUILD_TYPE=Release -DTWTW_VENDOR_SDL=ON -DCMAKE_TOOLCHAIN_FILE=cmake/mingw-w64-x86_64.cmake
```

```bash
cmake --build build-win
```

GitHub Actions buduje obie paczki po każdym pushu do `master` i dla każdego pull requesta. Wydanie `latest` zawsze odpowiada ostatniej udanej kompilacji gałęzi `master`.

## Dla programistów

| Ścieżka | Zawartość |
|---|---|
| `src/main.c`, `src/viewer.c` | aplikacja SDL3: odtwarzacz i przeglądarka zasobów |
| `src/engine/` | silnik: strony, okienka, akcje, multimedia, nawigacja, animacje |
| `src/formats/` | czytniki formatów: DIB, ANI, DKMM (`TWTW.PNG`), zasoby `TWTW.EXE` |
| `src/vfs/` | odczyt danych z obrazu ISO 9660 lub katalogu |
| `src/platform/` | bufor ekranu i plik ustawień |
| `src/ui/`, `src/text/`, `src/util/` | czcionka Indeksu, konwersja CP1250 → UTF-8, odczyt liczb big-endian |
| `src/tool.c` | `twtw-tool`: testy i zrzuty danych bez okna |
| `tools/` | czytniki wzorcowe i skrypty analityczne, głównie w Pythonie |
| `docs/` | analiza i dokumentacja |

`TWTW.PNG` nie jest obrazkiem, tylko skompilowanym plikiem stron programu.

Dokumentacja (po angielsku):

- [analiza i plan portu](docs/ANALYSIS_PLAN.md)
- formaty plików: [strony (DKMM)](docs/formats/dkmm.md), [animacje (ANI)](docs/formats/ani.md), [zasoby EXE](docs/formats/exe_resources.md)
- [analiza oryginalnego programu](docs/re/TWTW_EXE.md)
- [testy i porównanie z oryginałem](docs/TESTING.md)

Przy diagnozowaniu błędów przydają się `--page N` (start od obiektu `N` z `TWTW.PNG`) i zmienna `SDL_LOGGING=app=debug` (dziennik zmian stron, okienek i multimediów).

## Licencja

Kod, narzędzia i dokumentacja portu są wolnym oprogramowaniem na licencji GNU GPL w wersji 3 lub (według uznania) dowolnej późniejszej. Pełny tekst: [LICENSE](LICENSE).

Licencja obejmuje wyłącznie to repozytorium. *Jak to działa?* / *The Way Things Work* oraz zawartość płyty (obrazy, animacje, dźwięki, teksty i oryginalny program) należą do właścicieli praw autorskich i nie są częścią projektu. Dotyczy to także grafiki widocznej na zrzucie ekranu powyżej, który służy wyłącznie do pokazania działania portu i nie jest objęty licencją GPL.
