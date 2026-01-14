# Tall om Alkohol (TOA)
Relevant informasjon angående rapporten til **Tall om Alkohol**

## Rusundersøkelsen
- Info om undersøkelsen finnes hos [SSB](https://www.ssb.no/helse/undersokelsen-om-tobakk-og-rusmiddelbruk-i-norge)
- Kart over filtreringsprosessen i spørreskjema kan ses [her](https://github.com/folkehelsestats/toa/blob/main/misc/toa.png)

### Kodebok

Alle kodebøkene ligger på en standardadresse: https://folkehelsestats.github.io/rusus/kodebok/rususXXXX der **XXXX** erstattes med årstallet. For eksempel: kodeboken for 2025 finnes på https://folkehelsestats.github.io/rusus/kodebok/rusus2025.html 

For å se kodeboken for en annen årgang dvs. 2012 - 2024, bytt årstallet i URL-en.

## Definisjon for alkohol enhet

### En alkoholenhet
- I Norge så er en enhet tilsvare 15ml (12 gram) ren alkohol.
  - dvs. for vin med ABV 12% er det 15/0.12 = 125 ml

- En alkoholenhet tilsvarer:
     - 0,33 l øl
     - 1,25 dl vin
    - 4 cl brennevin

### En cl ren alkohol
- Øl med 4.5% alkohol 1/0.045 = 22.2 cl
- Vin med 12% alkohol 1/0.12 = 8.33 cl
- Brennevin med 40% alkohol 1/0.40 = 2.5 cl

### Øl
- Alcohol By Volume (ABV) verdig ~4.5%
#### En enhet 0.33l
- 33 * 0.045 = 1.485 cl ren alkohol
#### For halvliter 0.5l
- 0.5 * 0.045 = 0.0225 l = 2.25 cl ren alkohol
- 18.6 cl ren alkohol = (18.6/0.045)/50cl
- eller 18.6/2.25

### Vin
- ABV ~12%
  En enhet vin 1.5/0.12 = 12.5 cl. 1.5cl er en enhet 15ml ren alkohol.
#### Glass
- Et glass med 1.5dl vin
- 15*0.12 = 1.8 cl rent alkohol
- Et glass 1.5dl inneholder 1.8 cl ren alkohol dvs. 1.2 enheter pga. en enhet er 1.5cl ren alkohol
- Det er 1.2 alkoholenhet dvs. 1.8 cl / 1.5 cl (siden en enhet er 15ml rent alkohol)
#### Flaske
- En flaske 0.75l
- 0.75*0.12 = 0.09l = 9 cl ren alkohol
- En flaske med 9 cl ren alkohol har 6 alkoholenheter dvs. 9 cl / 1.5 cl

### Brennevin
- ABV ~40%
#### Glass
- En drink 4cl
- 0.04*0.40 = 0.016 = 1.6 cl
#### Flaske
- En flaske 17.5 enheter (18 enheter i SSB notat)
- En flaske 0.7l og liten flaske 0.35l (Rusundersøkelse spørreskjema)
- 70*0.40 = 28 cl

### Cider/Rusbrus
- ABV ~4.5%
#### Liten flaske
- En liten flase 0.275 l
- 27.5*0.045 = 1.2 cl ren alkohol
- Tidligere analyser fra FHI brukte 0.33 l dvs. 1.485 cl ren alkohol
#### En halvliter
- En flaske 0.5 l
- 0.5*0.045 = 0.0225 = 2.25 cl

## Alkoholenhet kalkulator

Enkle måte å beregne enheter til tilsvarende øl, vin eller sprit

```
alcohol_unit <- function(ren_alkohol_cl) {
  # Alkoholmengde per enhet
  ol_enhet <- 50 * 0.045     # 0,5 l øl med 4,5 %
  vin_enhet12 <- 12.5 * 0.12     # 12.5 cl vin med 12 %
  vin_enhet15 <- 15 * 0.12     # 15 cl vin med 12 %
  sprit_enhet <- 4 * 0.40    # 4 cl sprit med 40 %

  # Beregning av antall enheter
  ol_antall <- ren_alkohol_cl / ol_enhet
  vin_antall12 <- ren_alkohol_cl / vin_enhet12
  vin_antall15 <- ren_alkohol_cl / vin_enhet15
  sprit_antall <- ren_alkohol_cl / sprit_enhet

  # Resultattabell
  data.frame(
    Drikke = c("Øl (50 cl, 4,5%)", "Vin (12.5 cl, 12%)", "Vin (15 cl, 12%)","Sprit (4 cl, 40%)"),
    Antall_enheter = round(c(ol_antall, vin_antall12, vin_antall15, sprit_antall), 2)
  )
}
```

Alkohol unit

```
wine_unit <- function(abv, cl){
  alc <- abv/100*cl
  unit <- alc/1.5 #1.5 is 15ml pure alcohol per unit
  paste0(round(unit, digits = 1), " unit")
}

wine_unit(abv = 11, cl = 20)
```


Antall enhet for en liten flaske vin 20cl med 11% ABV er 1.5 unit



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
