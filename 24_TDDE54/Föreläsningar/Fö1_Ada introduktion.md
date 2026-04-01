
Ada är ett bra mellansteg innan Python. 

"procedure" Början på programmet. En konstruktion. Ada är inte case sensitive (tror jag det heter)


Ex:
=

~~~
with Ada.Text_IO; // *
wtih Ada.Integer_Text_IO;

procedure  Las_In_Skriv_Ut is
	I:Integer;
	
	
begin


Ada.Text_IO.Put("Mata in ett heltal: "); // **

Ada.Integer_Text_IO.Get(I); // ***

Ada.Text_IO.Put("Mata in ett heltal till: ")

Ada.Integer_Text_IO.Get(I); // ****

end Las_In_Skriv_Ut




==========
*Paket där "Put" finns.Jättemycket saker som händer för att skriva saker på skärmen men "Put" gör allt åt oss. 

**Det vi vill skriva ut. "I paketet  finns en funtion som Put".

***Ta data och stoppa den i "I". Datorn tar emot talet. Men ENTER tecknet kommer finnas kvar i bufferten. Nästa rad som skrivs hamnar därför autamitskt på nästa rad.

**** Alla "vita" tecken (blanksteg, enter) måste kastas. Ifall de står innan något så sabbar det. Tror detta händer autmatiskt?

==========


~~~

// Dom förklarar lite hur en dator fungerar och grundläggande programmering. Se exempel ovan.

Operativsystem - Managern i datorn. Klistret mellan vårt program och våra externa enheter (skärm, tangentbord, osv)

Text går uppifrån och ner. Det under kommer vänta på att det över är klart. 

**Buffertar!**
Utmatningsbuffert. Den OS använder för att skriva saker på skärmen. 
Finns en inmatning också.