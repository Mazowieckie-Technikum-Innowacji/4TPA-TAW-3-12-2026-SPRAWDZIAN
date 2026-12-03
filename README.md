# TAW – zadanie z dnia 2026-12-03

## Cel

Utworzenie repozytorium na GitHubie, przygotowanie w nim projektu React, wykonanie zadania z arkusza **ZADANIE** i wysłanie gotowej pracy na GitHub.

## Wymagania

- konto na [GitHub](https://github.com)
- zainstalowany [Git](https://git-scm.com)
- zainstalowany [Node.js](https://nodejs.org) (wersja LTS)
- edytor kodu, np. Visual Studio Code

Sprawdź w terminalu, czy narzędzia działają:

```bash
git --version
node --version
npm --version
```

## Krok 0. Utwórz repozytorium na GitHubie

1. Zaloguj się na GitHub.
2. Kliknij **New repository**.
3. Wpisz nazwę według wzoru:

   ```
   TAW-2026-12-03_imie_nazwisko
   ```

   Przykład: `TAW-2026-12-03_jan_kowalski` (bez polskich znaków i spacji).

4. Zaznacz opcję **Add a README file**.
5. Kliknij **Create repository**.

## Krok 1. Sklonuj repozytorium na komputer

Na stronie repozytorium kliknij **Code** i skopiuj adres HTTPS. Następnie w terminalu wykonaj:

```bash
git clone https://github.com/TWOJ_LOGIN/TAW-2026-12-03_imie_nazwisko.git
cd TAW-2026-12-03_imie_nazwisko
```

## Krok 2. Utwórz projekt React o nazwie `projekt`

Będąc w folderze sklonowanego repozytorium, wykonaj:

```bash
npm create vite@latest projekt -- --template react
```

Jeśli instalator zada dodatkowe pytania, zatwierdź domyślne odpowiedzi. Następnie zainstaluj zależności i uruchom projekt:

```bash
cd projekt
npm install
npm run dev
```

Otwórz w przeglądarce adres wyświetlony w terminalu (zwykle `http://localhost:5173`). Serwer zatrzymasz skrótem `Ctrl + C`.

Struktura repozytorium powinna wyglądać tak:

```
TAW-2026-12-03_imie_nazwisko/
├── README.md
└── projekt/
    ├── public/
    ├── src/
    ├── index.html
    └── package.json
```

## Krok 3. Wykonaj zadanie z arkusza

Wykonaj w projekcie `projekt` zadanie opisane w arkuszu **ZADANIE**. Kod aplikacji umieść w folderze `projekt/src`.

Przed wysłaniem sprawdź, czy aplikacja uruchamia się bez błędów (`npm run dev`).

## Krok 4. Wyślij zadanie do repozytorium na GitHubie

Wróć do głównego folderu repozytorium (jeśli jesteś w folderze `projekt`):

```bash
cd ..
```

Dodaj pliki, utwórz commit i wyślij zmiany:

```bash
git add .
git commit -m "Wykonane zadanie"
git push
```

> **Uwaga:** folderu `node_modules` nie wysyłamy do repozytorium. Plik `.gitignore` utworzony przez Vite w folderze `projekt` pomija go automatycznie – nie usuwaj tego pliku.

Jeśli Git poprosi o dane autora, ustaw je i ponów commit:

```bash
git config --global user.name "Imię Nazwisko"
git config --global user.email "twoj@email.pl"
```

## Lista kontrolna

- [ ] repozytorium ma nazwę `TAW-2026-12-03_imie_nazwisko`
- [ ] repozytorium zostało sklonowane na komputer
- [ ] w repozytorium znajduje się projekt React o nazwie `projekt`
- [ ] zadanie z arkusza **ZADANIE** zostało wykonane
- [ ] zmiany są widoczne na GitHubie
- [ ] folder `node_modules` nie został wysłany
