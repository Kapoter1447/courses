**Ganska onödig**

~~~~
with Ada.Integer_Text_IO;
with Ada.Text_IO;

procedure Summa is

	A,B,C,D,E : Integer; -- deklarera
	Sum : Integer

begin

Ada.Text_IO.Put("Mata in fem heltal");
Ada.Integer_Text_IO.Get(A);
Ada.Integer_Text_IO.Get(B);
Ada.Integer_Text_IO.Get(C);
Ada.Integer_Text_IO.Get(D);
Ada.Integer_Text_IO.Get(E); -- Smartare med en array? Om går i Ada

Sum := A+B+C+D+E;

Ada.text.IO.Put("Summan av de fem heltalen");

Ada.Integer_Text_IO.Put(Sum);

end Summa;

~~~~

"Use [paket]" gör koden mer lättläst. Dock blir programmet lite lite långsammare då Ada måste leta paket. 


**Alternativ**
~~~~
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Text_IO; use Ada.Text_IO;

procedure Summa is

	A,B,C,D,E : Integer; -- deklarera
	Sum : Integer

begin

	Put("Mata in fem heltal");
	Get(A);
	Get(B);
	Get(C);
	Get(D);
	Get(E);

Sum := A+B+C+D+E;

	Put("Summan av de fem heltalen blev: "); -- &Integer'Image(Sum);

	Put(Sum, Width =>0);

end Summa;

~~~~



**Loop exempel**

~~~~

procedure Summa is
I,A,Sum : Integer

begin

Sum := 0;
I ;= 1;

While I <= 5 loop
	Get(A);
	Sum := I + 1;
end loop




~~~~