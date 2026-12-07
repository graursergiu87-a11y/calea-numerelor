# Calea Numerelor – construirea APK-ului pe GitHub

## Ce conține pachetul
- `app/src/main/assets/index.html` – toată aplicația (clasele 1–5, RO/RU/EN)
- `app/src/main/java/.../MainActivity.java` – fereastra Android care afișează aplicația + vocea telefonului
- `app/src/main/res/mipmap-*` – pictograma aplicației
- `.github/workflows/build-apk.yml` – GitHub construiește singur APK-ul

## Pașii (o singură dată)
1. Pe GitHub: **New repository** → nume `calea-numerelor` → Private → Create.
2. **Add file → Upload files** → trage în pagină TOT conținutul acestui folder
   (inclusiv folderul `.github`) → **Commit changes**.
   - Dacă folderul `.github` nu se încarcă (pe unele calculatoare e ascuns):
     **Add file → Create new file**, scrie numele `.github/workflows/build-apk.yml`
     și lipește conținutul fișierului `build-apk.yml` din acest pachet.
3. Tab-ul **Actions** → „Build APK” pornește singur (sau apasă **Run workflow**).
4. După ~3–5 minute, deschide rularea verde → jos la **Artifacts** → descarcă
   `CaleaNumerelor-APK` → în arhivă e `CaleaNumerelor.apk`.
5. Copiază APK-ul pe telefon și instalează-l (permite „surse necunoscute”).

## Când schimbi ceva
Înlocuiești doar `app/src/main/assets/index.html` și, la fiecare versiune nouă,
mărești în `app/build.gradle` numerele `versionCode` (1 → 2 → 3…) și `versionName`.
GitHub construiește automat un APK nou la fiecare încărcare.

## Note
- Progresul copiilor și grădina rămân pe telefon (se pierd doar la dezinstalare).
- Vocea folosește motorul „Text-to-Speech” al telefonului; dacă nu vorbește
  românește/rusește, instalează limba din Setări → Limbă → Ieșire text-în-vorbire.
- Fontul Andika se încarcă când telefonul are internet; fără internet se folosește
  fontul telefonului, aplicația funcționează la fel.
- Acesta e un APK de test (debug). Pentru Google Play se face o versiune semnată
  (AAB) – pasul acesta îl facem împreună când ajungem acolo.
