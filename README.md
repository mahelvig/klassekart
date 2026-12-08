# Klassekart

Lag klassekart med trekning, regler for hvem som skal sitte sammen eller ikke, låste og sperrede pulter, flere rom og lagrede kart.

Publisert på [hvemsitterhvor.no](https://hvemsitterhvor.no).

## Personvern

- Klasselister limes inn og tolkes i nettleseren. Bare fornavn, med etternavnets forbokstav ved like navn, tas vare på.
- Med konto krypteres alt om klassene i nettleseren før det lagres i Supabase. Databasen ser bare kryptert innhold.
- Hver klasse har sin egen nøkkel, som deles med kolleger via deres offentlige nøkkel. Ingen deler passord.
- Uten konto lagres alt bare i nettleseren på maskinen.

## Oppsett

1. Kjør `klassekart-supabase.sql` i Supabase → SQL Editor (endre e-postdomenet øverst ved behov).
2. Sett Supabase-adressen og den publiserbare nøkkelen i `SKY` i `js/oppsett.js`. Sett samme adresse i `Content-Security-Policy` øverst i `index.html`, ellers stopper nettleseren kontakten med Supabase.
3. Publiser repoet, for eksempel med GitHub Pages, og legg adressen inn i Supabase under Authentication → URL Configuration.
4. I Supabase → Authentication → Emails → **Reset Password**: la lenken i e-posten gå til `{{ .RedirectTo }}?token_hash={{ .TokenHash }}&type=recovery` i stedet for `{{ .ConfirmationURL }}`. Lenken kan bare brukes én gang, og e-postfiltre som Microsoft Safe Links åpner lenker før læreren ser dem. Med denne malen åpner lenken bare siden, og den brukes først når læreren trykker «Fortsett».

Den publiserbare nøkkelen er ment å ligge i nettsiden. Tilgangen styres av tilgangsreglene (RLS) i databasen.

## Filene

Siden er ren HTML, CSS og JavaScript uten byggesteg.

| Fil | Innhold |
| --- | --- |
| `index.html` | Markup for hele appen |
| `css/klassekart.css` | All styling, også mobil og utskrift |
| `js/oppsett.js` | Supabase-prosjekt og startklasse |
| `js/grunnlag.js` | Lagring, hjelpere og datamodellen |
| `js/trekning.js` | Trekning etter reglene, angre og nabominne |
| `js/kart.js` | Tegning av kartet, paneler, dialoger og verktøylinjen |
| `js/grupper.js` | Gruppefarger og tilfeldige grupper |
| `js/klasser.js` | Klasseoversikten, rom, import og sikkerhetskopier |
| `js/sky.js` | Kryptering og lagring i Supabase |
| `js/innlogging.js` | Kontomeny, innlogging og oppstart |
| `personvern.html` | Personvernerklæringen |
| `klassekart-supabase.sql` | Tabeller, tilgangsregler og funksjoner i Supabase |

Skriptene deler ett globalt navnerom og lastes i rekkefølgen i `index.html`. Kode som kjører mens en fil lastes (for eksempel `vedKlikk('knapp', funksjon)` utenfor en funksjon), kan bare bruke navn fra samme fil eller tidligere filer. Testen under sjekker dette.

## Testing

```
npm install
npm test
```

Testene åpner siden i Chromium, både som PC og som iPhone. De sjekker blant annet:

- trekningen (reglene for sammen, ikke sammen, foran og bak, låste og sperrede pulter, nye naboer), importen av klasselister og gruppeinndelingen
- dialogene, lagring per rom, lagrede kart og mobilvisningen
- konto, «Forbli innlogget» og deling av rom, mot en etterligning av Supabase (`tester/falsk-supabase.js`)
- sikkerhet og tilgjengelighet: Content-Security-Policy, ondsinnede data, navn for skjermlesere og tastaturbruk
- at ingen skript avhenger av et som lastes senere

Trekningen er tilfeldig, så reglene sjekkes over mange trekninger. Skjermbilder lagres i `tester/skjermbilder/`. Tilgangsreglene i databasen og det ekte Supabase-prosjektet testes ikke her.
