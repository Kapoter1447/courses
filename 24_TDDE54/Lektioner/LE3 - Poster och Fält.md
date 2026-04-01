## Uppgift
Skriv ett program som med ledtrådar läser in ett koordinatpar och sedan skriver ut det (x,y).

- [ ] HP
- [ ] Koordinatpar
- [ ] Läsa in koordinater
- [ ] Skriv ut koordinater

**Post** - Egen datatyp. "Klass"
**Fält** - Behöver indexering. "List/array"

- Få bort jobbiga tecken med hjälp av Get(character);
- All deklaration högst upp i huvudprogrammet


**Bara lite kod, kan ignoreras**
~~~~
with ...; use;

procedure HP is 

	type Koordinatpar_type is -- Initiera
		record
			x : integer;
			y : integer;
		end record;
	Kp : Koordinatpar_type;	- Deklarera

	procedure Get (Item : out Koordinatpar_type) is
	begin
		Get(Item.X);
		Get(Item.Y);
	end Get;

begin

		Get(KP);

Koordinatpar.x 
Koordinatpar.y

end HP;
~~~~

**array**