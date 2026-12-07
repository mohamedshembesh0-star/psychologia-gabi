# Psychologia, III rok, 1. semestr

Aplikacja na Maca do nauki trzech przedmiotów z 1. semestru III roku psychologii. Każdy przedmiot ma książkę z wykładu i książkę z ćwiczeń, po polsku i po angielsku:

- **Psychologia pracy i organizacji**
- **Psychologia kliniczna i zdrowia**
- **Psychologia edukacji**

W aplikacji są fiszki, testy przed egzaminem i tutor AI, który odpowiada na pytania i egzaminuje (także głosowo). Tutor działa bez internetu.

## Instalacja jedną komendą

Otwórz Terminal (⌘ + spacja, wpisz „Terminal”, Enter), wklej tę linię i naciśnij Enter:

```bash
curl -fsSL https://github.com/mohamedshembesh0-star/psychologia-gabi/releases/latest/download/install.sh | bash
```

Komenda sama wybiera wersję dla twojego Maca (Apple albo Intel). Pobiera aplikację (ok. 115 MB), sprawdza, czy plik nie jest uszkodzony, instaluje ją w folderze Programy, zdejmuje blokadę macOS i otwiera aplikację. Ta sama komenda aktualizuje aplikację, a postępy zostają, także te z wcześniejszej wersji „Psychologia Gabi”.

## Wymagania

- Mac z procesorem Apple (M1, M2, M3…) albo Intel
- macOS 11 (Big Sur) lub nowszy
- ok. 2 GB wolnego miejsca na instalację

## Tutor AI

Przy pierwszym użyciu aplikacja pobiera tutora AI i dobiera go do pamięci twojego Maca. Lżejsza wersja (ok. 1,2 GB) działa już na 8 GB pamięci, a pełna wersja zajmuje ok. 3,5 GB. Po pobraniu tutor działa bez internetu.

## Instalacja ręczna

Pliki są w [Releases](https://github.com/mohamedshembesh0-star/psychologia-gabi/releases/latest):

- `Psychologia-Apple.dmg` dla Maca z procesorem Apple
- `Psychologia-Intel.dmg` dla Maca z procesorem Intel

Otwórz plik .dmg i przeciągnij aplikację do Programów. Potem w Terminalu:

```bash
chmod -R u+w "/Applications/Psychologia, III rok, 1. semestr.app"
xattr -cr "/Applications/Psychologia, III rok, 1. semestr.app"
```

Postępy są zapisane tylko na twoim Macu.

Materiały do własnej nauki.
