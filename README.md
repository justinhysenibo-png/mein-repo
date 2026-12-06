# Justin Hyseni – persönliche Website

Eine einzelne Datei: `index.html`. Es gibt keinen Build-Schritt und kein Framework, und die Seite lädt nichts von fremden Servern
(keine Google Fonts, keine CDN-Skripte, keine Cookies, kein Tracking). Öffne die Datei einfach im Browser.

## Aufbau

- **Kopfbereich:** Name, Begrüßung und eine sich ständig drehende Erde (Punkt-Raster mit Küstenlinien und Satellitenbahn),
  darunter eine Messleiste mit Ortszeit und Zeitzone der Besucher und dem aktuellen Blickpunkt auf der Erde
- **Über mich:** kurzer Text und ein Profil mit den öffentlichen Angaben
- **Grundsätze dieser Seite:** nur öffentliche Angaben, keine Cookies, direkter Kontakt
- **Kontakt:** E-Mail (mit Kopier-Knopf), Instagram, GitHub und ein Formular, das die Nachricht im E-Mail-Programm öffnet

## Was auf der Seite steht und was nicht

| Steht drauf (öffentlich) | Steht bewusst nicht drauf |
| --- | --- |
| Name: Justin Hyseni | Wohnadresse, Stadt, Telefonnummer |
| E-Mail: justinhyseni.bo@gmail.com | weitere private E-Mail-Adressen |
| Instagram: @justin.hyseni | Geburtsdatum, Alter |
| GitHub: justinhysenibo-png | Schule, Arbeitgeber, Familie |
| | erfundene Projekte oder Lebensläufe |

## Inhalte ändern

- Texte stehen direkt im HTML in den Abschnitten `ueber-mich`, `grundsaetze` und `kontakt`.
- Die E-Mail-Adresse steht an mehreren Stellen; im Skript zusätzlich als `MAIL`.
- Die Erddaten (Landpunkte und Küstenlinien, abgeleitet aus Natural Earth / world-atlas, gemeinfrei)
  stehen im Skript in `DATA`. Diese Zeile nicht von Hand bearbeiten.

## Online stellen mit GitHub Pages

1. Auf GitHub im Repository: **Settings → Pages**.
2. Bei „Source“ **Deploy from a branch** wählen, dann den Branch und den Ordner `/ (root)`.
3. Nach ungefähr einer Minute ist die Seite unter `https://justinhysenibo-png.github.io/mein-repo/` erreichbar.

Für eine rein private Seite ist in Deutschland normalerweise kein Impressum nötig. Wenn du die Seite geschäftlich nutzt,
brauchst du ein Impressum und eine Datenschutzerklärung.
