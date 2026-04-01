## **Underprogram**
Ada: Procedurer, Funktioner, Operatorer
Python: Procedurer, Funktioner
## **Funktioner**
1. Shebang
2. Importer (paket)
3. _Funktioner_

~~~~
def funktionsnamn():
	print("Utskrivningstest")

#Huvudprogram
funktionsnamn()
~~~~

## **Inparametrar**
~~~~
def funktionsnam(inparam1,
				inparam2):
	print(param1,param2)

#hp
funktionsnamn("hej", 14)
~~~~

**Exempel: Formatering**
~~~~
def fomrat_print(heltal):
	print("Mitt heltal: {:.<5d}".format(heltal))
~~~~
- '>' och '<' i "{}" kan välja om höger eller vänsterjustera. 
- Just nu fyller den på med '.' så att bredden matchar. Om tom: mellanslag.

## **Utdata**
~~~~
def namn():
	return "returtext"

#hp
s = namn()
#vs
namn()
~~~~
Var noggrann. Se till att de blir rätt med typer.

???:
~~~~
def funktion():
	return "Hejsan!"
~~~~

## **Mix'n'match**
~~~~
def funktion(param):
	return param + 7

#hp - Observera typer
s = funktionsnam("Hej")
~~~~
![[Pasted image 20241112133344.png]]

~~~~
def hej_print(param):
	print("Hej", param)

#hp
hej_print("Kalas kurre")
~~~~

**Side note:** Indentera avbryter. Bl.a definitioner av funktioner. Indentera rätt! Gör med tab.

## **Ökad läsbarhet**
### **Exempel Fel och rätt sätt:**
~~~~
def test_if_magnus(param):
	if == "Magnus":
		return true;
	else:
		return "Du är inte magnus"

#hp
if test_if_magnus("Emma"):
	print("Du är magnus, *swoon*")
~~~~
- *Denna blir true!* Detta då den returnerar en sträng:
- Något som innehåller något är av natur true. Kan leda till knas om blandar typer.
- *Markera typer*! Bör se ut så här:
~~~~
def test_if_magnus(param : str) -> bool:
	if == "Magnus":
		return True;
	else:
		return False

#hp
if test_if_magnus("Emma"):
	print("Du är magnus, *swoon*")
~~~~

Bra att skriva också om ingen return:
~~~~
def funktion() -> none:
~~~~

Se typ med typ(?)
~~~~
type()
~~~~

## **Bryt ut huvudprogram!**
**Fel**
~~~~
def plus() -> int:
	return x+y

x = 5
Y = 10
print(plus())
~~~~
- Kommer skriva 15!
- Allt som är längst åt vänster är *GLOBALT!*

**Hur det bör skrivas:**
~~~~
def plus(X : int,
		y : int) -> int:
	return x+y

def main():
	x = 5
	Y = 10
	print(plus(x, y))

main()
~~~~

**Skriver inte över globala variabler. Kommer välja den senare 'x'**
~~~~
def plus_with_a_bonus():
	x = 42
	return x+y

x = 10
y = 5
print(plus_with_a_bonus())
print(x)
~~~~


~~~~
# Nej
def funktion(x, y : int)
 
# Ja
den funktion(x : int,
			y : int)

~~~~

## **Skönsvärden** (defaults)
Förvalda värden?
~~~~
def up(param1 : str,
		param2 : int = 5,
		p3 : str = "slut"): # De sista parametrarna bör vara skönsvärden. 
	for i in range(param2):
		print(param1)
	print(p3)

up("hej", 9)

# alt
up("hej", param2 = 1)

# alt
up("hej", p3 = "the end")

~~~~
- De utan "skönsvärden" måste ju skickas med. Dessa bör deklareras förre de som har tilldelade värden.

---
**Side note: Håll in vänster alt**
comment-region
uncomment-region

---



## **Dagens uppgift**
- Genom att göra underprogram "smalare" så kan de användas mer brett. Fokus gör ett program bättre! Blir mer flexibelt. 
- Bygg på din kodbaser så de kan återanvändas, för all framtid. Backup och sånt är bra.
- Planera!

~~~~
#!/usr/bin/python3
# -*- coding: utf-8; mode: python; -*-

def paranteskontroll(rad : str)
	opened = 0
	for i in range(len(rad))
		if rad[i] = "(":
			opened = opened + 1
		elif rad[i] == ")":
			opened = opened - 1

	return opened == 0
	
def main() -> bool:
	my_line = input("Skriv en rad")
	if paranteskontroll(my_line):
		#jadijaderijada
	else:
		#jabadabado

main()
~~~~