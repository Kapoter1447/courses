## Översikt
1. Vilka fel kan tänkas uppkomma i konstruktionen/tillverkningen?
2. Vad blir effekterna av felen?
3. Vad är orsaken till felen?
4. Hur åtgärdas felen?

Failure Mode, Effect (and Criticality) Analysis.
Svenska: Feleffektsanalys.
Syfte: 
- Hitta problem i lösningen och rätta till dom.
- Görs i förebyggnade syfte (oftast) för att konstruktörerna ska få pröva sin lösning i ett tidigt skede. 
- Undviker sena och kostsamma ändringar.
- Undvika att tidigare fel upprerpas.
- Påtala områden där det krävs kvalitetskontroll.

**Fas - Hur dyrt det är att ändra sig**
Kostruktionsstatiode - x1
Prototytillverkning - x10
Serieproduktion - x100
Hos kund - x1000 (inte bara pengar, även anseende)
--> Fokus i början.

**Användingsområden**
- Analyser under utveckling och konstruktion
- UTvärering och frbättrin av tillverkningsprocessen
- Underlättar vid trouble shooting
- Underlag för felanalyser, FTA:

**Olika typer**
- [Missade. Var det utveckling?]
- Process/Produktions-FMECA. Delar upp process i steg och granskar varje del för sig. 
- Konstruktions-FMECA. Tittar på varje komponent. 

FMECA =isch FMEA
- Felsätt. T.ex punktering. 
- Feleffekt. Då kan bilen inte köras säkert.
- Felorsak. Kan bero på t.ex en vass plåtbit.

## Angreppsätt
1. Möjligt felsätt. Vilak finns för den här komponenten? Hur kan den fallera?
	- Ange komponent

2. VIlka möjliga effekterhar felet?
	- Följder som skadar konstruktionen och/eller processen.
	- Speciellt viktigt om personskador.

3. Vad orsakar felet?
	 - T.ex. Material, monteringsfel, större belastning eller förslitning. 

Nuvarande förhållande:
4. Existerande kontroller
	- Konstruktion: Felets upptäcks innan anvädning
	- Process: Tillverknings/ankomstkontroll. Slutfunktionenstester mm. 

5. Sannolikhet för **F**örekomst av fel (1-10)
	- Kan vara svårt. Ha en bedömningsgrund. Se tabell.
	- Kan vara bra att ta med massa människor med olika bakgrund för att få ne bra bedömning. 
	- ![[Pasted image 20260224112342.png]]

6. **A**llvarlighet (1-10)
	- Se tabell för bedömningsgrund.
	- ![[Pasted image 20260224112413.png]]

7. Sannolikhet för **U**pptäckt av fel (1-10). (Kanske ignoreras)
	- Likt steg 5 och 6.
	- ![[Pasted image 20260224112426.png]]

8. Risppriotal (RPT) = FxAx(U)
	- Det blir ett tal mellan 1-100 eller 1-100. Ju högre siffra desto värre fel bedöms det vara. 

9. Rekommenderad åtgärd
	- Exempel
		- Redundans. Flera system med samma effekt
		- Inför säkring
		- Byt material
		- Ändra geometri, form och dimensioner.
		- Förbättrea produktens semantik. Minsak risk för felanävnding genom utformning öka intuitiv förståelse..
		- Inför serviceintervaller.


## Exemepl
Felsätt:
- Extrudering. Oringen kryper in i gapet mellan ytter och innercylinder. 

Effekt:
- Skadad o ring och läckage

Orsaker:
- Övertryck
- För mycket spel mellan kolv och cylinder
- För mjukt material
- Spåret är för litet för Oringen
- Tillverkning av spåret är felaktigt (dimensioner, toleranser)
- Inget smörjmedel.

Åtgärder:
- Minska eller reglera trycket
- Tillverkningskontroller, kontrollera dimensionering, undiva koncentricitet
- Välja hårdare material
- Välja rätt oring (tvärsnitt)
- Bearbeta om spåret

Kolla manualer = Bra (ta den smilla)

**Uppgift Handbroms**
tre komponenter
Två felsätt
Felorsaker
Antag sannolikher allvarlighet och upptäck sampt beräkna RPN/RPT
Utifrån resultatet definera åtgärder kopplade till felorsakera
Prioritera tre åtgärder som ni skulle föreslå.


## Prat med läraren
Man kollar mer på funktioner kanske än delar. Viktigt att inte kolla på "subassemblys" utan på minsta möjliga beståndsdel. Klurigt hur man behandlar interaktioner mellan komponenter.

Det är svårt att veta hur länge en o ring håller. Beror på applikation. En förmåga man får utveckla. 

## Historia
(Ignorerar)

