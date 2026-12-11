# Avanto

Et rolig sted for notater, oppgaver og kalender.

![Avanto med Kommende, et notat og innboksen side om side](bilder/oversikt.png)

Avanto samler det du skriver, det du skal gjøre og det som står i kalenderen i én flate. Appen kjører lokalt på maskinen din, virker uten nett og er laget for å brukes fra tastaturet. Notatene kan ligge som vanlige Markdown-filer, også i et Obsidian-hvelv du har fra før.

Dette repoet inneholder bare installasjonsfilene. Kildekoden ligger privat.

## Hva den gjør

**Notater**
- Vanlig Markdown, der formateringen vises mens du skriver. Mapper, etiketter, `[[lenker]]` og callouts.
- Favoritter og Nylig øverst i sidefeltet. Dra og slipp for å ordne rekkefølgen.
- Omriss, infofelt og forhåndsvisning av lenker når du holder over dem.
- Fokusmodus (`⌥⌘F` / `Ctrl Alt F`) skjuler alt annet enn teksten.

**Oppgaver og kalender**
- Kommende viser avtaler, oppgaver og notater per dag, i én tidslinje. Kalenderen viser hele uka.
- Skriv dato og tid rett i teksten, for eksempel «tannlege 14.1 kl 8.20». Nye oppgaver får frist og liste der du lager dem.
- Koble til iCloud, Google eller Outlook. Avtalene synkes begge veier, så det du endrer i Avanto, endres også der.

**Mapper som Obsidian-hvelv**
- Åpne en vanlig mappe som rom, og notatene er `.md`-filer du kan åpne i hvilken som helst annen app.
- Et Obsidian-hvelv kan åpnes som det er: lenker med sti, callouts, egenskaper, avkrysninger med frist (📅) som i Tasks og enkle Dataview-lister. Avanto legger ikke egne felt inn i filene dine.

**Synk mellom enheter**
- Logg inn med e-post for å holde et rom likt på flere maskiner. Hvert notat synkes for seg, og endringer slås sammen, også når du har jobbet uten nett.
- Mapper og notater kan merkes «Bare på denne enheten», så de aldri forlater maskinen.

**Tastatur først**
- `⌘K` / `Ctrl K` søker eller lager noe nytt, `/` på en tom linje setter inn overskrift, liste eller oppgave, og `?` viser alle hurtigtastene.

![Kalenderen med en uke av avtaler og oppgaver](bilder/kalender.png)

![Et notat med callout og koblet oppgave, og Favoritter og Nylig i sidefeltet](bilder/notat.png)

![Samme notat i fokusmodus](bilder/fokus.png)

_Skjermbildene viser oppdiktede demodata._

## Last ned

Hent siste versjon under **[Releases](https://github.com/OTMosti/avanto-releases/releases/latest)**.

| System | Fil |
| --- | --- |
| Mac (Apple Silicon og Intel) | `Avanto_x.y.z_universal.dmg` |
| Windows 10 og 11 | `Avanto_x.y.z_x64-setup.exe` (eller `.msi`) |

De andre filene (`.sig`, `.tar.gz`, `latest.json`) brukes av de automatiske oppdateringene og trengs ikke for å installere.

### Mac

1. Åpne `.dmg`-filen og dra Avanto til Programmer.
2. Første gang sier macOS at appen ikke kan åpnes, fordi den ikke er signert av Apple. Gå til **Systeminnstillinger → Personvern og sikkerhet**, bla ned og trykk **Åpne likevel**.
3. Sier macOS at appen er «skadet», kjør dette i Terminal og prøv igjen:

   ```sh
   xattr -cr /Applications/Avanto.app
   ```

### Windows

1. Kjør `setup.exe`.
2. Viser Windows «Windows beskyttet PC-en», trykk **Mer informasjon** og så **Kjør likevel**. Advarselen kommer fordi appen ikke er signert med et kjøpt sertifikat.

## Oppdateringer

Avanto ser etter nye versjoner når den starter og hver sjette time, og spør før den installerer. Du kan også sjekke under **Innstillinger → Om Avanto → Se etter oppdateringer**. Oppdateringene er signert, og appen installerer bare filer som er signert med Avantos egen nøkkel.

## Data og personvern

- Alt lagres lokalt på maskinen din. Avanto virker uten konto og uten nett.
- Det du merker «Bare på denne enheten», sendes aldri til synkserveren.
- Synk og eksterne kalendere går via en synkserver og krever innlogging. Serveradressen kan byttes under **Innstillinger → Synk**.
- Avanto er et personlig prosjekt i tidlig fase. Ta gjerne vare på en kopi av det som er viktig.
