# Signering av Mac- og Windows-appen

«Bygg Avanto» signerer appene når hemmelighetene og variablene under finnes.
Mangler de, bygges appen usignert som før, og loggen viser en gul advarsel.
Alt settes under **Settings → Secrets and variables → Actions** i dette repoet.
Lim aldri inn noe av dette i en chat, en issue eller en commit.

## Mac: Developer ID og notarisering

Krever Apple Developer Program (99 USD i året). Som enkeltperson eller ENK
melder du deg inn som *Individual*. Da står navnet ditt som utvikler.

1. **Sertifikat.** På en Mac: developer.apple.com → Certificates → **+** →
   *Developer ID Application* (velg «G2 Sub-CA»). Lag forespørselen (CSR) i
   Nøkkelring → Sertifikatassistent → «Be om et sertifikat fra en
   sertifiseringsinstans», lagre til disk. Last opp, last ned `.cer`, dobbeltklikk.
2. **Eksporter som .p12.** Nøkkelring → Mine sertifikater → høyreklikk
   «Developer ID Application: …» → Eksporter → `.p12` med et sterkt passord.
3. **Gjør om til én linje base64** i Terminal: `base64 -i Sertifikat.p12 | pbcopy`
4. **API-nøkkel for notarisering.** appstoreconnect.apple.com → Users and Access →
   Integrations → App Store Connect API → Team Keys → **+**, rolle *Developer*.
   Noter *Issuer ID* og *Key ID*, last ned `AuthKey_XXXX.p8` (kan bare lastes ned én gang).
5. **Hemmeligheter** (Secrets-fanen):

   | Navn | Innhold |
   |---|---|
   | `APPLE_CERTIFICATE` | base64-teksten fra steg 3 |
   | `APPLE_CERTIFICATE_PASSWORD` | passordet fra steg 2 |
   | `APPLE_API_ISSUER` | Issuer ID |
   | `APPLE_API_KEY` | Key ID |
   | `APPLE_API_PRIVATE_KEY` | hele innholdet i `.p8`-filen, med BEGIN/END-linjene |

6. Slett `.p12`-filen og `.p8`-filen fra skrivebordet når du har tatt sikkerhetskopi
   av dem i en passordbehandler.

## Windows: Azure Artifact Signing

Koster rundt 9,99 USD i måneden (Basic). Enkeltpersoner kan bare bruke den i USA
og Canada, så i Norge må det være en *organisasjon* (ENK eller AS med
organisasjonsnummer, nettside og e-post på eget domene).

1. **Azure-konto** med et abonnement (Pay-As-You-Go) på portal.azure.com.
2. **Artifact Signing-konto:** Søk «Artifact Signing» → Create. Velg region
   North Europe eller West Europe og plan Basic. Noter kontonavnet og
   endepunktet (f.eks. `https://neu.codesigning.azure.net`).
3. **Identitetsvalidering:** I kontoen → Identity validation → New → *Organization*,
   *Public Trust*. Navn og adresse må stå nøyaktig som i Brønnøysundregistrene.
   Gi deg selv rollen *Artifact Signing Identity Verifier* først (Access control).
   Dette kan ta fra noen dager til et par uker.
4. **Sertifikatprofil:** Certificate profiles → Create → *Public Trust*, koble til
   valideringen. Noter profilnavnet.
5. **App Registration for GitHub (uten passord):** Microsoft Entra ID → App
   registrations → New. Under *Certificates & secrets* → *Federated credentials* →
   Add → *GitHub Actions deploying Azure resources*: organisasjon `OTMosti`,
   repo `avanto-releases`, entitet *Branch*, gren `main`.
6. **Gi appen lov til å signere:** I Artifact Signing-kontoen → Access control →
   Add role assignment → *Artifact Signing Certificate Profile Signer* → velg
   App Registration fra steg 5.
7. **Variabler** (Variables-fanen, ikke Secrets, for dette er ikke hemmelig):

   | Navn | Innhold |
   |---|---|
   | `AZURE_CLIENT_ID` | Application (client) ID fra steg 5 |
   | `AZURE_TENANT_ID` | Directory (tenant) ID |
   | `AZURE_SUBSCRIPTION_ID` | ID-en til abonnementet |
   | `ARTIFACT_SIGNING_ENDPOINT` | endepunktet fra steg 2 |
   | `ARTIFACT_SIGNING_ACCOUNT` | kontonavnet fra steg 2 |
   | `ARTIFACT_SIGNING_PROFILE` | profilnavnet fra steg 4 |

Merk: Selv signerte Windows-apper kan få SmartScreen-varselet de første
ukene, til Microsoft har sett nok nedlastinger. Det forsvinner av seg selv
når samme sertifikat brukes hver gang.

## Prøv det

Start «Bygg Avanto» uten «publiser». Se etter «signeres» i loggen og at
stegene «Kontroller …-signatur» er grønne. Last ned utkastet og åpne det på en
Mac og en Windows-PC før du publiserer.
