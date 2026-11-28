Spekemat
============

Bygger opp «pølsene» i Speil: hvilke behandlinger som hører sammen i rader, og rekkefølgen på radene. Spleis henter pølsene fra Spekemat når den lager personbildet til Speil.

## Apper

| App | Modul | Hva den gjør |
|---|---|---|
| spekemat-slakter | [slakter](slakter) | Leser hendelser om behandlinger fra rapiden og sender dem til spekemat |
| spekemat | [foredler](foredler) | Lagrer pølsene og svarer med dem over HTTP |

Modulen [fabrikk](fabrikk) er et bibliotek med reglene for hvordan pølsene og radene bygges.

## Hva appen gjør

![håndtering av behandling_opprettet](docs/flyt.png)

Spleis oppretter en ny behandling på en vedtaksperiode når noe nytt har skjedd i saken og det skal fattes et nytt vedtak. Hver behandling blir en pølse.

- **Ny vedtaksperiode:** Den første behandlingen legges i den nyeste raden.
- **Revurdering:** Får Spekemat en ny behandling på en vedtaksperiode den kjenner fra før, lager den en ny rad. En revurdering kan berøre mange vedtaksperioder. Spekemat husker hvilken hendelse som startet raden, så revurderingen gir bare én ny rad.
- **Annullering:** Ser ut som en revurdering, men den nye behandlingen blir forkastet.
- **Forkastet før vedtak:** En behandling blir forkastet uten at vedtaksperioden har en eldre behandling.

## Integrasjoner

### spekemat-slakter

- **Mottar** hendelser fra Spleis på rapiden når behandlinger opprettes, lukkes eller forkastes.
- **Sender** endringene til spekemat.

### spekemat

- **Mottar** endringer i behandlingene fra spekemat-slakter.
- **Svarer** spleis-api med pølsene for en person.

I dev sletter appene også testpersoner når de får beskjed om det på rapiden.

# Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

## For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #sykepenger-værsågod.
