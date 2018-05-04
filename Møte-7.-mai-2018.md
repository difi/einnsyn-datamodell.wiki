## Tidsplan
```
09:00 - 10:00 Program
10:00 - 10:10 Kaffe
10:10 - 11:00 Program
11:00 - 11:10 Kaffe
11:10 - 12:30 Program
```

## Innhold

### Generell gjennomgang av det vi har gjort
  - Intro til Github siden - hvordan rapportere issues der? (Ernst dokumenterer issues fra møtet fortløpende i Github)
  - Gå gjennom skissen igjen
  - XML eksempel
  - XSD se på diff
     - rydde opp i linjeskifte i XSD
     - fjerne UUID for Klasse og Klassifikasjon, og referanseTilKlasse
  - Status Difi (hva har vi gjort?)
      - XSD
      - Eksempler
      - Validering
      - Konvertering 
  - Historiske data? UUID v/5

### Tilbakemeldinger
 - Gå gjennom tilbakemelding fra Evry
   - UUID på Klasse
   - Slå sammen Registrering og Basisregistrering
 - Selve overføringen
    - Hva skal overføres (følge lenker)?
    - finne UUID på tvers av systemer (skal vi ha en tjeneste på eInnsyn for oppslag/søk)?
 - Rekkefølge på sakene i et møte
 - Saker i møte med "sub-saker", eg. delegerte saker

### Status trekke-tilbake-melding
 - XML eksempel
 - XSD
 - Namespace?
 - Ønsker dere å levere mer data?

### Status Postjournal
 - Hvordan påvirker dette levering av Journalpost/Saksmappe?
    - Noark 5 blir streng (UUID krav)
    - Noark 4 blir som den er (uten UUID muligheter)

### Avsjekk
  - Er vi enige?
  - Må vi ha større endringer for å gå videre?

### Hva trenger arkivleverandørene?
   - eg. validerings system?
      - hva med soft-feil, eg. de fleste journalposter koblet til Moetesaksregistrering bør være Saksframlegg
   - konverteringstjeneste (noark -> json-ld)
   - hjelp og bistand?
   - flere eksempler?
   - laste opp og vise system? (for å sjekke om dataene vises riktig)
   - rapportering av feil/mangler i våre system

### Veien videre
   - Hva blir klart når i eInnsyn?
     - Validering
        - XSD
        - SHACL
        - Soft validering
     - Konvertering til JSON-LD
     - Prosessering og lagring av data
     - Trekke-tilbake meldinger
     - Visning frontend
   - Hva blir klart når hos arkivleverandørene?