# PRIMER

Prototyp gry mobilnej (HTML5, jeden plik `index.html`). Podróżnik w czasie zbiera 10 części wehikułu i wraca do maszyny. Co 4 s z maszyny wychodzi klon – Ty sprzed chwili, idący Twoją trasą. Spotkanie z klonem = paradoks = restart sceny.

## Sterowanie
- Joystick: prawy dolny róg, podąża za kciukiem (PC: WASD / strzałki)
- ❄ STOPER: lewy dolny róg (PC: spacja) – zostawia pułapkę czasu
- Pauza: prawy górny róg (PC: P / Esc)

## Pułapka czasu
- Pierwszy klon, który wejdzie w pułapkę, zostaje w niej uwięziony.
- Kolejne klony przechodzą, ale zwalniają na 1 s.
- Gracz w pustej pułapce: spowolnienie 1 s. W pułapce z klonem: paradoks.
- Ładowanie STOPERA: 3 s.

## Pliki
- `index.html` – grywalny prototyp v0.5 (jedna scena)
- `layout/makiety.html` – makiety v0
- `version.json` – numer bieżącej wersji (przycisk „sprawdź aktualizację”)
