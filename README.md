# dodgeiq.app

Statische Website von DodgeIQ (GitHub Pages, Domain `dodgeiq.app`).

| Pfad | Zweck |
|---|---|
| `/` | Landingpage |
| `/datenschutz` | Datenschutzerklärung (App + Website), Link für App Store / Google Play |
| `/impressum` | Anbieterkennzeichnung |
| `/support` | Support-URL für die Stores |
| `/konto-loeschen` | Konto-Löschung (Pflichtangabe bei Google Play) |
| `/challenge?m=…&s=…&t=…&n=…` | Duell-Link. Mit installierter App öffnet iOS/Android direkt die App (Universal Links / App Links), sonst zeigt die Seite das Duell und einen Button `dodgeiq://challenge…` |
| `/.well-known/apple-app-site-association` | Universal Links: `TEAMID` durch die Apple Team ID ersetzen |
| `/.well-known/assetlinks.json` | Android App Links: SHA-256 des App-Signaturschlüssels aus der Play Console eintragen |

Kein Build-Schritt, keine Cookies, keine externen Schriften. `.nojekyll` sorgt dafür, dass `.well-known` ausgeliefert wird.
