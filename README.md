# Psychologia Gabi

Aplikacja do nauki psychologii pracy i organizacji (wykład i ćwiczenia) z wbudowanym tutorem AI, który działa bez internetu. Dla Maca z procesorem Apple (M1, M2, M3…).

## Instalacja jedną komendą

Otwórz Terminal (⌘ + spacja, wpisz „Terminal”, Enter), wklej tę linię i naciśnij Enter:

```bash
curl -fsSL https://github.com/mohamedshembesh0-star/psychologia-gabi/releases/latest/download/install.sh | bash
```

Komenda pobiera aplikację (3,3 GB), instaluje ją w folderze Programy, zdejmuje blokadę macOS i otwiera aplikację. Potrzeba ok. 8 GB wolnego miejsca. Ta sama komenda aktualizuje aplikację; postępy zostają.

## Ręcznie

Pliki są w [Releases](https://github.com/mohamedshembesh0-star/psychologia-gabi/releases/latest). Sklej części i otwórz plik .dmg:

```bash
cat PsychologiaGabi.dmg.part-* > "Psychologia Gabi.dmg"
```

Po przeciągnięciu aplikacji do Programów:

```bash
chmod -R u+w "/Applications/Psychologia Gabi.app"
xattr -cr "/Applications/Psychologia Gabi.app"
```

Materiały do własnej nauki.
