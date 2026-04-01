- Slides finns i kurskartan.

**Interaktivt läge**
- Finns ett interaktivt (live-progg) läge: Testa saker innan de skrivs i källkod. 

- Sträng = str
~~~~
>>> help(str) -- Ger massa kommandon
~~~~

- Saker med underscores har med om de är privata eller inte? Ignorera?

## Filer
- Bara små bokstäver
- Underscore för att skilja namn

## Shebang! - Kodskelett
Hur man gör i Python vs Ada
https://www.ida.liu.se/~TDDE54/Material/Python_after_Ada/For_students/Ada_to_Python/ 

Obs! *Kopiera in 'intro' kod högst upp i pythonfilerna*. Annars behålls samma struktur.

**Programmskelett:**
~~~~
#!/usr/bin/python3
# -*- coding: utf-8; mode: python; -*-

# import av eventuella bibliotek
# Deklarationer av underprogram

# Variabler för huvudprogrammet i den mån det är möjligt att deklarera dem i förväg
# Satser    
~~~~

**Kör program:**
~~~~
python3 [namn på fil].py
~~~~

Obs! Skillnad på små och stora bokstäver. Använd *alltid* små bokstäver. 

## In- och utmatning. Ada vs Python
~~~~
Put("Hello world");

?
~~~~

~~~~
Put_line("hello world");

print("Hello world")
~~~~

~~~~
New_line();

print()
~~~~

Ingen motsvarighet till vanliga "Get".
~~~~
Get_Line(S, I)

S = input()
~~~~

## Formatera print. "Konkatinera" strängar.
~~~~
print"Hello", "World")
print("Hello" + "World")
print("Hello World", end = "") -- Tar bort nyrad!!
~~~~

~~~~
print(”Hello {}”.format(”World”))
print(”Hello {:d}”.format(2))
print(”Hello {:f}”.format(3.14))
~~~~

Exempel
~~~~
name = "Kasper"
annat_namn = "Hejihopp"
print("Hej {} och {}! Välkommen!".format(name, annat_namn))
~~~~

**Strängformatering**
~~~~
:s (string)
:d (decimal integer)
:f (float)
~~~~

~~~~
print("Mitt tal: {:5d}".format(42)) # Ekvivlaent till width i Ada. 
~~~~

~~~~
print("Mitt tal: {:5.2f}".format(42.123123)) # 2 decimaler
~~~~

**Dela strängar**
~~~~
data = input("Mata in fem heltal: ")
print(data.split()[0])
print(data.split()[1])
print(data.split()[2])
print(data.split()[3])
print(data.split()[4])

# alt
print(data.split()[])
~~~~

Dela specifikt tecken
~~~~
print(data.split(;)[])
~~~~

## Logik. Indentering
Avgör If satser. Se "Logsiak operatorer" på hemsidan. Alltså ingen end.

**Villkor**
~~~~
==
>, <
<=, >=
!=
not
and
or
()
~~~~


Jag gav upp här