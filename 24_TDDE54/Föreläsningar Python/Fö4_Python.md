
## **Filhantering**

**Öppna fil**
~~~~
f = open("Filnamn.txt", "r") # 'r' för read
# Saker som har med filen att göra
f.close()
~~~~

**Stänger fil automatiskt**
- Detta efter with-satsen är avslutad (intenderingsberoende)
- Slipper hålla koll på att filen måste stängas
~~~~
with open ("Filnamn.txt", "r") as f:
	# Satser

print("File Closed")
~~~~

**Läsa eller skriva**
- R - read
- w - write. Skriver i början på filen. Skriver över
- x - exclusive. Skapar filen. Inget annat.
- a - append. Öppnar filen för skrivning i botten av filen.

### **Läsa från fil**
- Vilket sätt är bäst?
- Datan är strängar men kan sparas på olika sätt. 

**Läs tecken från fil**
~~~~
with open("handla.txt", "r") as f
	text = f.read(n) # n är antal karaktärer att hämta. Lämna tom = hela filen

print(text)
~~~~

**Hämta rader och spara i lista**
~~~~
f.readlines() # Hämtar varje rad och sparar i lista

f.readline() # Hämtar en rad
~~~~

**Radbryttecken**
~~~~
1
2
3
Samma som:
1\n2\n3\n
~~~~

**Läsa från fil**
GÖR INTE
~~~~
with open("handla.txt", "r") as f:
	for line in f:
		# text = f.readline() <-- Denna behövs inte
		print(text) # Lägger till en rad i slutet. Finns också \n i fil. Akta!
~~~~

GÖR INTE - blir error 
~~~~
with open("handla.txt", "r") as f:
	while true:
		text = f.readline()
		print(text)	
~~~~

Man vill alltid att en fil ska vara öppen så kort tid som möjligt. Apporach: Spara all data direkt, sen behandla den. Fungerar dock inte om jättestora datamängder.

GÖR SÅ HÄR
~~~~
with open("handla.txt", "r") as f:
	content = f.readlines()

for line in content:
	print(line)
~~~~

### **Skriva till fil**
~~~~
with open("handla.txt", "r") as f:
	f.write("Text att sättta in i filen")
	f.write("\n")

with open("handla.txt", "r") as f:
	f.writelines(["Lista", "Med", "Ord"])
~~~~

**Print skriver entertecknet åt oss**
~~~~
with open("handla.txt", "r") as f:
	print("Texten hamnar på en rad", file = f)
	print("Ny rad utan krux", file = f)
~~~~

### **Filnamn**
Där det står "filnamn.text" antas filen vara i samma mapp. Annars går det att specifiera med t.ex "../filnam.txt" osv. "~/filnamn.txt", börjar från home folder.

### **om uppgifterna**
I de vanliga svaren finns nu vad som ska skrivas i terminalen, men också hur filen ska se ut när man öppnar den. 

## **Smått och gott**
Saker som vi får använda, men inte behöver.
### **Set**
Får bara ha unika värden. T.ex inte två st "hej".
~~~~
set1 = {"x", 3}
set.add()
set1.add("y")

if "c" in set1: # Ligger "c" i settet
	# Tralalala

~~~~

### **Undantag**
Kan testa om det fungerar
~~~~
try:
	i = int("Exempel")

except ValueError:
~~~~

### **Bibliotek**
Finns massa paket att göra massa saker. Extra funktionalitet!
- sys
- re
- math
- matplotlib
- med mera

**Sys** - Kommandoradsargument
~~~~
import sys
for arg in sys.argv:
	print(arg)

file_name = sys.argv[1]
	
print("Antalet argument:", len(sys.argv))



~~~~

**re** - Reguljära uttryck
Hitta information i text.
~~~~
import re
text = "Jultomten är snygg"
result1 = re.match("snygg") 

# Man kan hålla på och tramsa sig genom att hitta information efter nyckeolrd tror jag.
~~~~

Funktioner
- match
- search
- findall
- group

- * säger 0 eller fler tecken
- + säger 1 eller fler tecken
- [] allt i hakparantesen .... något något

**math** - matematiska uttryck
Kan plotta grafer!