<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/logo-liggende-mork.svg">
    <img src="logo/logo-liggende-lys.svg" alt="Avanto" height="96">
  </picture>
</h1>

**Notater, oppgaver og kalender i én rolig app som bor på maskinen din.**

[Last ned for Mac og Windows](https://github.com/OTMosti/avanto-releases/releases/latest) · [English](README.md)

> [!NOTE]
> Avanto virker fullt ut på din egen maskin for alle. Synk, deling og kalendere fra Google, Outlook og iCloud går via en privat server og er foreløpig bare for inviterte. Du kan sette deg på ventelisten fra appen.

![Avanto med Kommende, et notat i lesevisning med et innebygd notat, og innboksen med et varsel fra Claude](bilder/oversikt.png)

De fleste har notatene i én app, oppgavene i en annen og kalenderen i en tredje, og dagen faller fra hverandre et sted mellom dem. Avanto legger alt på én tidslinje. Notatene er vanlige Markdown-filer på din egen disk, og synken mellom enhetene er ende-til-ende-kryptert.

## Hvorfor Avanto

**Én tidslinje for alt.** Avtaler, oppgaver og notater med dato står side om side i Kommende og ukevisningen. Møtenotater kobles til møtet, og oppgaver du skriver i et notat dukker opp på riktig dag.

**De ekte kalenderne dine, begge veier.** Koble til Google, Outlook og iCloud, eller Kalender-appen på Macen. Det du endrer i Avanto, havner i den ekte kalenderen, og det som endres der, dukker opp i Avanto.

**Dine filer, ikke en database.** Et rom i Avanto er en vanlig mappe, og hvert notat er en `.md`-fil du eier. Et Obsidian-hvelv åpnes som det er: lenker, innebygde notater, alias, dagsnotater, callouts, egenskaper, frister som i Tasks og enkle Dataview-lister. Avanto legger ikke egne felt inn i notatene dine. Flytter du et notat eller gir det nytt navn i Finder eller Utforsker, beholder det kommentarer, ikon og farge.

**Laget for å passe på teksten din.** Nesten alt kan angres eller hentes tilbake. Hvert notat har versjoner du kan sammenligne og gjenopprette, slettede notater ligger i **Nylig slettet**, og på Mac og Windows lager Avanto gjenopprettingspunkter og en daglig zip-kopi av hvert rom du åpner. Legges mange filer til eller flyttes på en gang i et synket rom, tar synken pause og spør deg først.

**Virker sammen med git.** Klon et repo som et nytt rom, eller koble én mappe til et repo under **Mappeinnstillinger**. Avanto sier fra når det er noe nytt, og du henter når du vil, med et gjenopprettingspunkt laget først. Det du endrer selv, sender du fortsatt med git.

**Synk som ikke kan lese notatene dine.** Rom, vedlegg og notathistorikk synkes mellom enheter ende-til-ende-kryptert. Serveren ser hvem som er med i et rom, og når og hvor mye som lagres, men ikke hva du skriver. En mappe merket **Bare denne enheten** sendes aldri til synken.

**Del et rom, ikke hele livet.** Inviter folk som redigerere eller lesere, skriv i samme notat samtidig, kommenter rett i teksten og nevn folk med `@`. For hver mappe kan du velge hvem som ser den: alle i rommet, bare du, eller de du plukker ut. Svar på kommentarene dine havner under **Innboks → Varsler**.

**Påminnelser som kommer fram.** På Mac og Windows kjører Avanto videre i bakgrunnen når du lukker vinduet, og viser påminnelser for avtaler og oppgaver som systemvarsler. På mobil kommer påminnelsene som push (det krever innlogging i synken), med teksten kryptert på dine egne enheter.

**Les, ikke bare rediger.** Bytt et notat til lesevisning for å se det som ferdig tekst uten Markdown-tegn. Tabeller kan ha formler som i Excel, maler gir nye notater et utgangspunkt, og **Lenket fra** viser alle notater som peker hit. Velg mellom flere lyse og mørke temaer, og still tekststørrelsen per enhet (`⌘+` / `⌘−`).

**La Claude hjelpe, på dine vilkår.** Claude Desktop og Claude Code kan jobbe i rommene dine via en lokal MCP-server. Under **Innstillinger → Claude og AI** velger du Av, **Kan lese** eller **Kan lese og endre** for hvert rom, og mapper merket **Skjult for AI** holdes utenfor. Det Claude endrer eller kommenterer, logges i 30 dager og kan angres én endring om gangen. Serveren kjører på din egen maskin, og det Claude leser, sendes bare til Claude når du ber om noe.

**Skriv det som du ville sagt det.** «Lunsj med Sara i morgen kl 12», «Trening hver mandag og torsdag», «Gjennomgang torsdag om 2 uker». Avanto finner dato, tid og gjentakelse, og du kan angre tolkningen. Det virker på norsk og engelsk, som resten av appen.

**Laget for tastaturet.** `⌘K` søker eller lager hva som helst, `/` setter inn blokker, `G T` åpner dagens dagsnotat, og fokusmodus skjuler alt annet enn teksten. `?` viser alle hurtigtastene, og du kan endre dem. På Windows bruker du `Ctrl` for `⌘`.

![Ukevisningen med avtaler fra flere kalendere og oppgaver](bilder/kalender.png)

![Claude svarer på en kommentar til en setning i et notat](bilder/kommentarer.png)

![Innstillinger → Claude og AI med tilgang per rom og loggen over endringer fra Claude](bilder/ai-tilgang.png)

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

Avanto kjører også i nettleseren på **[app.avanto.page](https://app.avanto.page)**, med egen utforming for mobil. Rommene lagres da i nettleseren, og mapper på disken, git og Claude-tilgang krever appen for Mac eller Windows. På iPhone og iPad trykker du **Del → Legg til på Hjem-skjerm** og åpner Avanto derfra for å få påminnelser som push, og for at Safari ikke skal slette data du ikke har brukt på en stund.

## Oppdateringer

Avanto ser etter nye versjoner når den starter og hver sjette time, og spør før den installerer. Du kan også sjekke under **Innstillinger → Om Avanto → Se etter oppdateringer**. Etter en oppdatering viser **Hva er nytt?** hva som er endret. Bruker du flere maskiner med synk, oppdater alle omtrent samtidig. Oppdateringene er signert, og appen installerer bare filer som er signert med Avantos egen nøkkel.

## Dataene dine

- Alt lagres først på maskinen din. Avanto virker uten konto og uten nett.
- Den daglige kopien ligger i mappen «Avanto sikkerhetskopier» i hjemmemappen din. Under **Innstillinger → Sikkerhetskopi** kan du flytte den eller slå den av, eksportere et rom som zip og gjenopprette et helt rom.
- Synk, deling og kalenderkoblinger går via en privat synkserver og krever innlogging. Nye kontoer slippes inn fra ventelisten. Serveradressen kan byttes under **Innstillinger → Avansert**.
- Avanto er et personlig prosjekt i tidlig fase, og krypteringen er ikke gjennomgått av noen utenfra ennå. Ta vare på en egen kopi av det som er viktig.

Kildekoden er privat. Dette repoet inneholder bare installasjonsfilene.
