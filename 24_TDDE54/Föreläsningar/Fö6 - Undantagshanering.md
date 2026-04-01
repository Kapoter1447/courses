
~~~~
Get_Safe(Val,min,max);
~~~~

~~~~
procedure Get_correct_string(S: out String) is
begin

if End_Of_Line then
	raise Length_Error; 

end Get_correct_string;

--------------------

procedure UPG2 (Length: in Natural) is
	S : String(1..Length);
begin
	Get_correct_string(S);
end UPG2;

--------------------

Procedure HP is
	Length_error: exception; -- Gäller även för alla underprogram.

begin

	UPG2(Length);

excexption
	when Length_Error =>

end HP;
~~~~

Vi ska göra program som automatiskt ignorerar vittecken. 

Skapa en datatyp för datum. Post.  Skottår om jämnt delbart med 4. Läs in som sträng. Kan finnas tecken. Kontrollera delar innan gör om till integer. 

Inga huvud- eller underprogram får ha mer än 20 rader kod. 

Gå inte på fel P pass

Digitala anteckningar. Lägg på Campus system

Prata med assistenten. Allt hinns inte med på föreläsning. 

**Operator exempel**
~~~~
function "+" (Vl : in Integer;
              Hl : in Float) return FLoat is
begin

	return Float(Vl) + H);

end "+";


-- Avrunda uppåt Float'Ceil, Avrunda ner Float'Floor, Avrunda adaptivt Float'Rounding
~~~~