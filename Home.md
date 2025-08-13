# Tall om Alkohol (TOA)
Relevant informasjon angående rapporten til **Tall om Alkohol**

## Rusundersøkelsen
- Info om undersøkelsen finnes hos [SSB](https://www.ssb.no/helse/undersokelsen-om-tobakk-og-rusmiddelbruk-i-norge)
- Kart over filtreringsprosessen i spørreskjema kan ses [her](https://github.com/folkehelsestats/toa/blob/main/misc/toa.png)

### Kodebok 
 [2012](https://folkehelsestats.github.io/toa/rus2012) 
 [2013](https://folkehelsestats.github.io/toa/rus2013)
 [2014](https://folkehelsestats.github.io/toa/rus2014)
 [2015](https://folkehelsestats.github.io/toa/rus2015)
 [2016](https://folkehelsestats.github.io/toa/rus2016)
 [2017](https://folkehelsestats.github.io/toa/rus2017)
 [2018](https://folkehelsestats.github.io/toa/rus2018)
 [2019](https://folkehelsestats.github.io/toa/rus2019)
 [2020](https://folkehelsestats.github.io/toa/rus2020)
 [2021](https://folkehelsestats.github.io/toa/rus2021)
 [2022](https://folkehelsestats.github.io/toa/rus2022)
 [2023](https://folkehelsestats.github.io/toa/rus2023)
 [2024](https://folkehelsestats.github.io/toa/rus2024)


## Kommunenes forvaltning av alkoholloven (KFA)
Denne undersøkelsen sendes til kommunene, i henhold til §7-3  i alkoholforskriften. Undersøkelsen handler om kommunens arbeid med salgs- og skjenkesteder for alkohol, med utgangspunkt i de forpliktelsene alkoholloven og alkoholforskriften pålegger kommunene. Undersøkelsen er gjennomført årlig siden 1990 med unntak av 1998 og 1999. Svarprosenten er på 95-98 %. Informasjonen fra kommunene har varierende kvalitet.

### Generell info om dataoppsett, databehandling og kvalitetssikring:
- Datafilene har to årstall i seg for å indikere året dataene er samlet inn og året dataene er samlet inn for. For eksempel: KFA_2023_2024_orginal indikerer at dataene er samlet inn i 2024, men tallene i datasettet gjelder for kommunenes forvaltning av alkoholloven i 2023. Tidligere filer fra har hatt ett årstall. Da er det viktig å være oppmerksom på hvilket år som er brukt i navngivelsen av fila. 
- Vær oppmerksom på at det kan ha forekommet endringer i kommuner (ev. fylker)
- Generelt er det mest aktuelt å kvalitetssikre tall mot tidligere år (siste, og ev. 2-3 år tilbake i tid) og se på "outliers". 
- I hovedsak benyttes alle tall som er fylt ut, selv om leverandør av undersøkelsen ikke har satt kommunen som "complete" eller "gjennomført". Disse tallene vil uansett kvalitetssikres.

#### Data om antall salgs- og skjenkesteder
- For kommuner som ikke har svart, benytt antall salgs- og skjenkesteder fra sist gang kommunen har svar slik at totalen bli omtrentlig riktig på nasjonalt nivå.
- Ta ut antall salgs og skjenkesteder totalt og etter fra året før og evt lenger tilbake. Se på endringene og om disse virker plausible. Kontakt kommunen hvis endringene virker merkelige for å høre hva som er riktig. Rett og opp og lagre filen under et annet navn (f.eks. behandlet i motsetning til original).

#### Salgs- og skjenketider
- Kvalitetssikring av salgs og skjenketider, om det er endringer kan man søke opp kommunens alkoholpolitiske handlingsplan evt. se om det har vært mediesaker om endringer i salgs- eller skjenketider.

## Taxfree-omsetning
Taxfree-omsetningen fås i 2024 fra Travel Retain Norway (TRN) og Airport Retain Norway (ARN). Tallene benyttes for å gi tall på omsetning av alkohol og tobakk fra taxfree. TRN har omsetningen på taxfree på de største flyplassene, mens ARN har fra de mindre flyplassene. Over tid har det vært større endringer i både hvilke flyplasser som har omsetning ifm med utlandsreiser, samt kvoteendringer.

For å beregne taxfree-omsetning, på lik linje med tidligere, er det behov for følgende data:
- Omsetning av alkohol og tobakksvarer i l, kg og/eller stykk (sigaretter). Fås direkte fra TRN og ARN.
- Passasjer-data etter ved ankomst (rute-fly og charter), avgang, bytte (transfer) og transitt. Dette hentes fra SSB.no
- Særavgiftsrapporter, vinmonopolets salgsdata og SSBs alkoholstatistikk.

### Relevante endringer over tid:
- Fra og med 1. januar 2023: halvering av tobakkskvoten for personer som bor i Norge, fra  200 sigaretter eller 250 gram tobakk til 100 sigaretter eller 125 gram tobakk. https://www.regjeringen.no/no/aktuelt/endring-i-vareforselsreglene/id2952575/ / https://lovdata.no/dokument/LTI/forskrift/2022-12-20-2346. 
- Fra og med 1. januar 2022: Byttekvoten for tobakk fjernes (mulighet for å bytte tobakkskvoten med 1,5 liter vin eller øl ekstra). https://kommunikasjon.ntb.no/pressemelding/17923333/endringer-i-alkohol--og-tobakkskvoten-fra-1-januar-2022?publisherId=17847994 
- Fra og med 1. juli 2014: Innføring av "byttekvote" for tobakk: mulighet for å bytte tobakkskvoten med 1,5 liter vin eller øl/rusbrus. https://www.regjeringen.no/no/dokumenter/Prop-94-LS-2013-2014/id759716/?ch=6 
