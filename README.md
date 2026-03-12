# Don't Break the Streak - Legal Pages (GitHub Pages)

Denne mappen inneholder Terms of Use og Privacy Policy for appen **Don't Break the Streak**. Sidene hostes på GitHub Pages.

## Slik publiserer du på GitHub

### 1. Opprett et nytt repository på GitHub

1. Gå til [github.com/new](https://github.com/new)
2. **Repository name:** `streak-app`
3. Velg **Public**
4. Ikke huk av "Add a README" (vi har allerede filer)
5. Klikk **Create repository**

### 2. Last opp filene

Fra prosjektmappen, kopier innholdet i `github-pages/` til ditt nye repo:

```bash
cd /Users/jornlarsen/Desktop/streakApp
cd github-pages

# Initialiser git (hvis du vil bruke git)
git init
git add .
git commit -m "Add Terms and Privacy Policy"
git branch -M main
git remote add origin https://github.com/jornlarsen/streak-app.git
git push -u origin main
```

**Alternativ:** Dra og slipp mappen `github-pages` inn i GitHub's webbaserte upload-funksjon, eller bruk GitHub Desktop.

### 3. Aktiver GitHub Pages

1. Gå til repoet: `https://github.com/jornlarsen/streak-app`
2. **Settings** → **Pages** (i venstre meny)
3. Under **Build and deployment** → **Source:** Velg **Deploy from a branch**
4. **Branch:** Velg `main` (eller `master`)
5. **Folder:** Velg `/ (root)` – eller `/docs` hvis du flytter filene til en `docs`-mappe
6. Klikk **Save**

### 4. Vent på publisering

GitHub Pages tar typisk 1–2 minutter. Sidene blir tilgjengelige på:

- **Terms of Use:** https://jornlarsen.github.io/streak-app/terms/
- **Privacy Policy:** https://jornlarsen.github.io/streak-app/privacy/

### Viktig

Sjekk at URL-ene i `constants/legal.ts` matcher:
- `https://jornlarsen.github.io/streak-app/terms`
- `https://jornlarsen.github.io/streak-app/privacy`

GitHub Pages støtter både med og uten avsluttende `/`.
