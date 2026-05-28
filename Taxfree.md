Denne siden beskriver beregning av salg av alkohol fra Taxfree. 

# Kvoteendringer
Vær oppmerksom på kvote-endringer som kan påvirke omsetning i Taxfree-handelen, som f.eks.:
* Den 1. januar 2022 endres kvoten for hva du kan ta med til Norge uten å fortolle. Muligheten til å bytte tobakkskvoten med 1,5 liter vin eller øl ekstra blir borte fra 2022. [Endringer i alkohol- og tobakkskvoten fra 1. januar 2022 | Tolletaten](https://kommunikasjon.ntb.no/pressemelding/17923333/endringer-i-alkohol--og-tobakkskvoten-fra-1-januar-2022?publisherId=17847994). "Byttekvoten" ble innført 1. juli 2014. [Endring av avgiftsfrie kvotar ved privat innførsel av alkohol og tobakk](https://www.regjeringen.no/no/dokumenter/Prop-94-LS-2013-2014/id759716/?ch=6) Byttekvoten gjorde at man kunn bytte hele tobakkskvoten med maksimalt 1,5 liter vin eller øl. 


# Datakilder
## Omsetningstall
Omsetningstall fås fra Airport Retail Norge (ARN) og Travel Retail Norge (TRN). Tallene leveres i rapporter med omsetning (i kg, liter og/eller enhet) etter spesifiserte varegrupper/kategorier. 

Omsetningstall leveres, der mulig, etter om salget gjelder i butikk ved ankomst eller avgang. For noen butikker på noen flyplasser er det ikke mulig å skille dette. For disse butikkene/flyplassene, estimeres kjøpet som tas inn i landet ved bruk andeler fra flyplasser som skiller på omsetning etter ankomst og avgang, varegruppe, kvartal, og andel ankomstpassasjerer fra utlandet. 


## Varegrupper
Detalj på varegruppene kan variere mellom leverandører og slås sammen for å få overordnede varegrupper på følgende nivå:
* Brennevin
* Hetvin
* Vin
* Øl

ARN leverer omsetning etter følgende kategorier per 2022 (tidligere leveranser kan variere):
* Aquavit (brennevin)
* Armagnac (brennevin)
* Beer (øl)
* Brandy (brennevin)
* Champagne (vin)
* Clear Spirits (brennevin)
* Cognac (brennevin)
* Digestif & Aperitif (brennevin)
* Fruitbrandy & Grappa (brennevin)
* Fruity Spirits & Other Premix (brennevin)
* Gin & Genever (brennevin)
* Liqueur (brennevin)
* Miscellaneous Spirit (brennevin)
* Rum (brennevin)
* Sherry & Port & Fruit (hetvin)
* Sparkling wine (vin)
* Tequila (brennevin)
* Vermouth (hetvin)
* Vodka (brennevin)
* Whisk(e)y (brennevin)
* Wine (vin)

TRN leverer etter følgende per 2022 (tidligere leveranser kan variere):
* Strong Wine
* Sparkling Wine
* Table Wine
* Spirits
* Beer


## Flyplasser
Følgende ut- og innfartssteder får vi tall fra fra ARN og TRN, per 2025:
* Bergen (TRN)
* Oslo (TRN)
* Stavanger (TRN)
* Trondheim (TRN)
* Torp (ARN)
* Haugesund (ARN)
* Bodø (ARN)
* Evenes (ARN)
* Kristiansand (ARN)
* Molde (ARN)
* Tromsø (ARN)
* Ålesund (ARN)
* Kristiansund (ARN)
* Rygge (lagt ned i 2017)

Fra tidligere leveranser er også Fagernes og Lakselv flyplass med.

## Flypassasjerer
For å estimere omsetning som tas med inn i Norge fra butikker på flyplasser hvor det ikke skilles mellom butikker for ankomst og avgang, estimeres dette ved bruk av blant annet passasjertall fra de ulike flyplassene med omsetning. Passasjertall hentes fra ssb.no (https://www.ssb.no/statbank/table/08507/). Det benyttes tall for kommersiell trafikk: passasjerer om bord ved ankomst (fra rutefly/regelbunden trafikk og charter/passasjerflygning i ikke-regelbunden trafikk), og tilsvarende for avgang, bytte (transfer) og transitt. SSB har følgende relevante definisjoner (https://www.ssb.no/transport-og-reiseliv/luftfart/statistikk/lufttransport#om-statistikken):
* Utenlandsflyging: Flyving mellom en norsk og utenlandsk lufthavn.
* Flypassasjer: Avgrenset til 1 person og 1 flyging (en person og en reise mellom 2 lufthavner). Dette er ikke det same som en flyreise, da dette ofte kan væra en person på flere flyginger (mer enn 2 lufthavner) med transfer eller transit på en eller flere lufthavner.
> * Transitt-passasjer: Passasjerer som, ved ankomst til en flyplass, reiser videre med samme fly og samme rutenummer.
> * Transfer-passasjer: Passasjerer som, ved ankomst til en flyplass, reiser videre med et annet fly og et annet rutenummer. Passasjeren foretar et flybytte.
* Passasjerer om bord ved ankomst: 
> * Passasjerer som ikke forlater flyet (transit ved ankomst)
> * Passasjerer som forlater flyet (avstigende) kan videre grupperes etter:
>> * Passasjerer som forlater flyet og som avslutter flyreisen> 
>>  * Passasjerer som forlater flyet og som går over i et annet fly (transfer ved ankomst)
* Passasjerer om bord ved avgang grupperes tilsvarende:
> * Passasjerer som allerede sitter i flyet (transit ved avgang)
> * Passasjerer som går om bord i flyet (påstigende) kan vidare grupperes etter:
>> * Passasjerer som går om bord og som starter flyreisen
>> * Passasjerer som går om bord og som kommer fra et annet fly (transfer ved avgang)
Transit- og transferpassasjerene på lufthavnen telles to ganger.
* Med kommersiell trafikk menes all trafikk som innebærer transport av passasjerer eller gods mot betaling. Det er: Passasjerflygning i regelbunden trafikk; Passasjerflygning ikke i regelbunden trafikk; Fraktflyging; Helikopterflyging til kontinentalsokkelen; Annen kommersiell helikopterflyging; og Annen kommersiell flyging.

I tråd med FHIs kode benyttes passasjertall på følgende måte:
(1) Kun terminalpassasjerer ved ankomst og avgang:
* For å få AvgangRute så trekker man fra passasjerer i TransitRute fra AvgangRute
* For å få AvgangCharter så trekker man fra transitCharter fra AvgangCharter
* For å få AnkomstRute trekker man fra TransitRute fra AnkomstRute
* For å få AnkomstCharter trekker man fra TransitCharter

(2) Ikke tell med tranfer dobbelt. Ikke tell transit:
* For å få TotalRute legg sammen AvgangRute og AnkomstRute minus BytteRute
* For å få TotalCharter legg sammen AvgangCharter og AnkomstCharter minus BytteCharter

# Databehandling
* Omsetning for Haugesund Q1 og delvis Q2 i 2023 er kun levert i antall på overordnede varegrupper. Vi ønsker tall for omsetning i liter. Estimering av omsetning i liter ble basert på antall (som var tilgjengelig) ved å beregne en konverteringsfaktor fra antall til liter (estimere flaskestørrelse). Flaskestørrelsen kan variere mellom varegruppene (øl, vin, hetvin og brennevin), men ser ut til å være relativt stabil for øl, hetvin og vin. For brennevin var det større variasjon i flaskestørrelse (tequila og vodka selges i større grad i større flasker enn f.eks. likør og aperitif). For brennevin ble derfor l-til-antall-konverteringsfaktoren vektet etter andel omsatt brennevin for undergruppene etter kvartal basert på kvartaler med kjent omsatt mengde i liter og antall. Andre metoder ble vurdert til å estimere liter for Q1 og Q2, men pga få datapunkter fra Haugesund og større variasjoner mellom flyplasser og sesong, ble denne metoden valgt i dette tilfellet.
