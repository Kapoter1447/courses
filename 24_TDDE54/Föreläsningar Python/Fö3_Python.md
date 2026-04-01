## **Sammansatta datatyper**
T.ex fält (inkl. strängar) och poster. I Ada behövde vi bestämma storlek och datatyp. I Ada kunde man även räkna på t.ex karaktärer och välja startpunkt. I python har vi dock fasta index (noll och uppåt) och och behöver inte bestämma längd. Går också att mixa datatyper. 

**I python finns**
- Listor och Tupler. *Liknar* fält
- Dictionaries ("ordböcker"). *Liknar* poster

### **Listor**
- Skapas med '[ ]'
- Dynamisk
- Kan innehålla olika datatyper
- Noll index
- Färdigdefinerade funktioner

**Lägga till och skriva ut**
~~~~
l = ["Kasper", 20]
print(l[0])
l[0] = "Kasper John Larsson"
print(l[0])

l.append("skampanpan") # Lägg till i slutet på listan
print(l) # Skriver ut hela grejen
~~~~

**Ta bort**
~~~~
list.remove("B") # Tar bort första instansen av objektet

del list[1:3] # Tar inte bort plats 3.
~~~~

**Sortera**
~~~~
list.sort()
# Alternativt:
sorted(list)
~~~~
Kan bara sortera samma datatyp. 

**Hämta sista elementet**
~~~~
list[-1]
# Negativa tal går från motsatt håll. Dock bara ett 'varv'
~~~~

**Dellista**
~~~~
list[x:y]

list[:y] # Hämtar tills

list[x:] # Börjar på
~~~~

**Steg**
~~~~
list[x:y:s] # Där s är steg

list[3:0:-1] # Räkna baklänges
~~~~

**Loop baklänges ex**
~~~~
for i in range(2,0,-1):
	print(i)

# Alternativt
for i in reversed(range(0,2)):
	print(i)
~~~~

#### **Matriser**
~~~~
list[x][y]
~~~~

### **Tupler**
- Skapas med ()
- Har bestämd längd
- *Ändra data i tuple? Nej!*
- Indexeras likt listor
- Kan konkateneras med +

**Skapa**
~~~~
tup = ("Magnus", "Skägg")
~~~~

**Addera**
~~~~
tup1 = (A, B)
tup2 = (x, y)

tup3 = tup1 + tup2 # Blir (A,B,X,Y)

# Alt
tup3 = (tup[0], tup[1], "Skompadom")
~~~~

**Life hack från magnus - Addera**
~~~~
tup = (X, Y)
tup2 = tup + (Z,) # Tom position. Annars blir det error.
~~~~

**I vissa fall ändra värden - Ifall sammansatta datatyper**
~~~~
tup = ([1,2], [3,4])
tup[0].append(5)
~~~~

**Detta är coolt på något sätt**
~~~~
a = 6
b = 7
tup = (a,b)
print(tup4)
~~~~

### **Dictionaries**
- Skapas med {}
- Använder sig av nyckel som kopplas till värdet
- Dynamiskt storlek
- Värdena kan vara olika datatyper
- Nycklarna måste vara unika och samma datatyp

**Exempel**
~~~~
d = {"Namn" : "Emma",
	 "Ålder" : 29} # Nyckel 'Namn', värdet 'Emma'
~~~~

**Uppdatera värde**
~~~~
d["Namn"] = "Odin"

d["Hårfärg"] = "Grönt hår"
~~~~

**Allmän hantering**
~~~~
dict.keys() # Ger alla nycklar

dict.values() # Ger alla värde

del dict["Namn"]
~~~~
### **Iteration**
Istället för
~~~~
for i in range(len(list)):
~~~~

Skriv
~~~~
for item in list:
~~~~

**Exempel - Dessa är lika.** Var konsekvent
~~~~
for k in d.keys():
	print(k)

for k in d: # Går automatisk till nycklarna
	print(k)
~~~~

**Några reserverade ord**
- Range
- dict
Går att överlagra dessa. Funkar på ytan, men kan bli fel.

### **Strängar**
- Strängar är i grunden listor
- Allt som går för listor fungerar för strängar
- Vissa skillnader dock... (mysterium)

### **Sammansatta datatyper som parametrar**
- Modifikation av innehåll
- Är både In och out typ 
~~~~
def testing(me : dict): 
	me["Ålder"] = me["Ålder"] + 1 # Går bra
	
	me = {} # Det här var det något med. 
~~~~

### **Dagens uppgift**

~~~~
def swap(a : int,
		 b : int) -> tuple:
	return(b,a)

a = 5
b = 7

(a,b) = swap(a,b)

# Alt. Dock fult, gör en swap
(a,b) = (b,a)
~~~~