***Slides hittar man i den lila rutan i kurskartan.***

~~~
-- En kommentar som beskriver något

with Ada.Text_IO;

procedure Mini is

	--Deklarationer.
	K : constant Integer := 5; -- Konstanter. 
	X,Y : Integer; -- Skapar flera variabler på samma rad. 

begin
	--Körbar kod.
	Ada.Text_IO.Put("Utskrift");
	x := 10;
	Y := X*K; -- Här beräknar vi.
	Y := X+1;
end Mini
~~~

En variabel har:
- Namn
- Datatyp
- Värde. Variabler har **ALLTID** värden

Ifall man skapar en variabel och inte ger den ett värde, får den något värde. Kan vara typ vilket värde som helst. Ifall man försöker skriva ut värdet så skrivs alltid något random värde ut.

1. Deklarera - Ger ett namn (och datatyp?)
2. Initiera - Ger ett värde. 

___
## Grundläggande datatyper

**Uppräkningsbara datatyper:**
- Characther
- Boolean
- Integer
Vet alltid vad nästa steg är.

**Finns ingen defintion på vad nästa steg är:**
- Float


**Bolean**
True/False

**Integer**
Natural - Noll (0) och uppåt
Positive - Ett (1) och uppåt

**Sammansatta datatyper**
- String - Lagrar characters.

### Programskelett
~~~
with ...;
use ..;

procedure ... is

	-- Deklarationer av t.ex variabler,
	-- konstanter, typer och underprogram

begin

	-- Satser som utför något

end ...
~~~

___

Ada är hårt typat. Går inte att blanda datatyper. T.ex inte float och Int.

En float har alltid decimaler. Inga decimaler, så är det inte en float. Detta beror på hur de är lagrade i minnet. 

~~~~
Integer(X); -- Gör X till en integer
~~~~


___

## Operatorer

- +
- -
- *
- /
- mod (modulus)
- rem (reminder. Typ samma som mod)
- **

Logiska:
- and
- or
- xor
- not
- and then
- or else
- in
- not in

Relationsoperatorer (också logiska operatorer)
- =
- /= (skilt ifrån)
- <
- >
- <=
- >=

Strängsammanslagningsoperation
- &

**OBS**
- Prioritetsordning mellan operatorer kan  ändras med hjälp av paranteser precis som i matematiken.
- För relationsoperationer krävs paranters om man blandar olika operatorer (t.ex and och or)
- nån till

___
## Sekvens

Ett antal satser som utförs efter varandra.

~~~~
begin
	Sats_1;
	Sats_2;
	Sats_3;
	...
	Sats_n;
end;
~~~~


___
**Proffstips**
~~~~
with Ada.Text_IO; Use Ada.Text_IO;

-- Istället för
Ada.Text_IO.Put("---");

-- Skriv
Put("---");
~~~~


___
## If - satser

~~~~
if Villkor then
	Sekvens_av_satser;
end if;

if Villkor then
	Sekvens_av_satser;
else
	Sekvens_av_satser;
end if;


if Villkor then
	Sekvens_av_satser;
else if
	Sekvens_av_satser;
else
	Sekvens_av_satser;
end if;
~~~~

___
## Repetition (iteration)

~~~~
for Styrvariabel in [reverse] -- För känt antal iterationer
		Min_Värde .. Max_Värde loop
	Sekvens
end loop;


while Villkor loop 
	Sekvens_av_satser;
end loop;


loop -- Loop för evigt
	Sekvens_av_satser;
end loop;
~~~~

Att välja fel iteringssats kan ge komplettering. 
1. Om för evigt. Välj Loop
2. Om vet vilket antal. Välj For
3. Vet att det ska avslutas men vet inte när. Minst en gång. Välj While (med exit)
4. Annars, While. 