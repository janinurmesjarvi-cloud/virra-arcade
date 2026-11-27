# Virra Arcade

Työpaikan pelisali selaimessa. Pelit: **Viemäri Rally**, **Snake** ja **Sanajahti**. Ensimmäinen peli on **Viemäri Rally**: ylhäältä kuvattu ajopeli kahdella radalla
(Hervanta Hockenheim Circuit ja Suorama Sepang Circuit), yhteisajolla, livesijoituksilla ja yhteisellä tulostaulukolla.

## Rakenne

| Tiedosto | Mitä |
|---|---|
| `index.html` | Koko peli: pelisalin etusivu ja Viemäri Rally |
| `firebase-config.js` | Firebase-projektin asetukset (`null` = paikallinen tila ilman yhteistä tietokantaa) |
| `database.rules.json` | Firebase Realtime Databasen tietoturvasäännöt |
| `words-fi.txt` | Sanajahdin sanasto: Kotimaisten kielten tutkimuskeskuksen nykysuomen sanalista (GNU LGPL), siivottu perusmuodot |

## Käyttöönotto

1. **Firebase:** luo projekti, ota käyttöön *Authentication → Anonymous* ja *Realtime Database* (Belgia, europe-west1).
   Kopioi `database.rules.json` tietokannan *Rules*-välilehdelle ja julkaise.
2. Rekisteröi web-sovellus projektin asetuksissa ja liitä sen `firebaseConfig` tiedostoon `firebase-config.js`:
   ```js
   window.VIRRA_FIREBASE = { apiKey: "...", authDomain: "...", databaseURL: "...", projectId: "...", appId: "..." };
   ```
   Asetukset eivät ole salaisia: pääsy rajataan tietokannan säännöillä.
3. **GitHub Pages:** *Settings → Pages → Deploy from a branch → main / (root)*. Peli aukeaa osoitteessa
   `https://<käyttäjä>.github.io/virra-arcade/`.

Ilman Firebase-asetuksia peli toimii paikallisessa tilassa: tulokset tallentuvat selaimeen ja moninpeli toimii vain saman selaimen välilehtien kesken.
