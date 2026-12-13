# Avanto

**Notater, oppgaver og kalender i én rolig app som bor på maskinen din.**

[Last ned for Mac og Windows](https://github.com/OTMosti/avanto-releases/releases/latest) · [English](README.md)

> [!NOTE]
> Avanto virker fullt ut på din egen maskin for alle. Synk, deling og kalendere fra Google, Outlook og iCloud går via en privat server og er foreløpig bare for inviterte.

![Avanto med Kommende, et notat i lesevisning med et innebygd notat, og innboksen med et varsel fra Claude](bilder/oversikt.png)

De fleste har notatene i én app, oppgavene i en annen og kalenderen i en tredje, og dagen faller fra hverandre et sted mellom dem. Avanto legger alt på én tidslinje. Notatene er vanlige Markdown-filer på din egen disk, og ingenting forlater maskinen ukryptert.

## Hvorfor Avanto

**Én tidslinje for alt.** Avtaler, oppgaver og notater med dato står side om side i Kommende og ukevisningen. Møtenotater kobles til møtet, og oppgaver du skriver i et notat dukker opp på riktig dag.

**De ekte kalenderne dine, begge veier.** Koble til Google, Outlook og iCloud, eller Kalender-appen på Macen. Det du endrer i Avanto, havner i den ekte kalenderen, og det som endres der, dukker opp i Avanto.

**Dine filer, ikke en database.** Åpne en hvilken som helst mappe som rom, og hvert notat er en `.md`-fil du eier. Et Obsidian-hvelv åpnes som det er: lenker, innebygde notater, alias, dagsnotater, callouts, egenskaper, frister som i Tasks og enkle Dataview-lister. Avanto legger ikke egne felt inn i filene dine.

**Trygt når filene endres utenfra.** Ligger rommappen i et git-repo, viser Avanto **Hent endringer** når det finnes nye commits, og under **Innstillinger → Git** kan du klone et repo rett inn i et nytt rom. Før henting, og når flere notater endres utenfra, lager Avanto et gjenopprettingspunkt. **Endringer i rommet** viser hva som er endret siden da, notat for notat, og lar deg angre ett notat eller alt. Mapper og notater du velger **Skrivebeskytt** på, kan ikke endres, flyttes eller slettes før du låser dem opp.

**Synk du ikke trenger å stole på.** Rom, vedlegg og notathistorikk synkes mellom enheter ende-til-ende-kryptert, så serveren lagrer bare data den ikke kan lese. Innstillinger og oppsett kan følge kontoen din på samme måte. Det du merker «Bare på denne enheten», forlater aldri maskinen.

**Del et rom, ikke hele livet.** Inviter folk til ett rom, kommenter rett i teksten og se hvem som har ansvar for hva. Svar på kommentarene dine havner under **Innboks → Varsler**. Hvert notat har historikk, så du kan sammenligne og hente tilbake eldre versjoner, og notater og mapper kan flyttes eller kopieres mellom rom.

**Påminnelser som kommer fram.** På Mac og Windows kjører Avanto videre i bakgrunnen når du lukker vinduet, og viser påminnelser for avtaler og oppgaver som systemvarsler. På mobil kommer påminnelsene som push (det krever innlogging i synken), med teksten kryptert på dine egne enheter.

**Les, ikke bare rediger.** Bytt et notat mellom **Rediger** og **Les** for å se det som ferdig tekst uten Markdown-tegn. Tabeller kan ha formler som i Excel, **Lenket fra** viser alle notater som peker hit, og tekststørrelsen kan endres per enhet (`⌘+` / `⌘−`).

**La Claude hjelpe, på dine vilkår.** Claude Desktop og Claude Code kan jobbe i rommene dine via en lokal MCP-server. Under **Innstillinger → AI-tilgang** velger du Av, **Kan lese** eller **Kan lese og endre** for hvert rom, og **Skjul for AI** holder valgte mapper utenfor. Alt Claude endrer eller kommenterer, logges og kan angres, og **Installer i Claude Desktop** setter det opp med ett klikk. Alt kjører på din egen maskin, og ingenting sendes til Claude før du spør.

**Skriv det som du ville sagt det.** «Lunsj med Sara i morgen kl 12», «Trening hver mandag og torsdag», «Gjennomgang torsdag om 2 uker». Avanto finner dato, tid og gjentakelse, og du kan angre tolkningen.

**Laget for tastaturet.** `⌘K` søker eller lager hva som helst, `/` setter inn blokker, `?` viser alle hurtigtastene, `G T` åpner dagens dagsnotat, `⌥⌘E` bytter til lesevisning, og fokusmodus (`⌥⌘F`) skjuler alt annet enn teksten. På Windows bruker du `Ctrl` for `⌘` (lesevisning er `Ctrl+Alt+R`).

![Ukevisningen med avtaler fra flere kalendere og oppgaver](bilder/kalender.png)

![Claude svarer på en kommentar til en setning i et notat](bilder/kommentarer.png)

![Innstillinger → AI-tilgang med tilgang per rom og loggen over endringer fra Claude](bilder/ai-tilgang.png)

_Skjermbildene viser oppdiktede demodata._

## Installer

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

### Nettleser og mobil

Avanto kjører også i nettleseren på **[app.avanto.page](https://app.avanto.page)**, med en enklere utforming på mobil. Rommene lagres da i nettleseren. På iPhone og iPad trykker du **Del → Legg til på Hjem-skjerm** og åpner Avanto derfra for å få påminnelser som push.

## Oppdateringer

Avanto ser etter nye versjoner når den starter og hver sjette time, og spør før den installerer. Du kan også sjekke under **Innstillinger → Om Avanto → Se etter oppdateringer**. Oppdateringene er signert, og appen installerer bare filer som er signert med Avantos egen nøkkel.

## Dataene dine

- Alt lagres først på maskinen din. Avanto virker uten konto og uten nett.
- Du kan eksportere et rom som zip, med vedlegg og eventuelt versjoner, under **Innstillinger → Data**.
- Synk, deling og kalenderkoblinger går via en privat synkserver og krever innlogging. Foreløpig kan bare inviterte kontoer registrere seg. Serveradressen kan byttes under **Innstillinger → Synk**.
- Avanto er et personlig prosjekt i tidlig fase. Ta gjerne vare på en kopi av det som er viktig.

Kildekoden er privat. Dette repoet inneholder bare installasjonsfilene.
