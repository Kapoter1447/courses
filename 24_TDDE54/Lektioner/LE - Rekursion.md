## Exempel 1

~~~~
procedure Hp is

	function  Fib (N : in positive) return positive is
	begin	
		if N=1 or N=2 then
			return 1;
		else
			return fib(N-1) + Fib(N-2);
	end Fib;

	n : Integer;
	d
	
begin

Put("Mata in N: ");
Put("Talet är: ");
Put(Fib(), width => 0);

end Hp;

~~~~

Bra för: ifall man har basfall och behöver ett tal i någon sorts serie.


## Exempel 2

~~~~
-- basfall
n = 0: =1

n<0: 1/x

n>0: X*X^(n-1)
~~~~

~~~~
procedure Hp is
	function power(X : in Float;
	     	 N : in Integer) return Float is	
	 begin
	
		if n>0 then
			return 1;
		elif n<0 then
			return 1/Power(x, -n);
		elif n>0 then
			return x* power(x,n1);
		end if;
		
	end power;
begin

	put("Mata in X och n");
	put(power(x,n));

end Hp;



~~~~

Basfall är för att rekursionen ska sluta någon gång. 

## Ex 3
Skriv ett program som uppmanar användaren att mata in ett antal tal. Därefter ska talen matas in utan ledtext. Inmatningen avslutas då talet 0 matas in. Funktionen ska dessutom skriva ut tal, men i omvänd ordning. 

~~~~

procedure Hp is begin

	procedure up () is 
		i : integer; 
	begin
	
	Get(I);
	if I/=0 then;
		up;
	end if;
	
	end up;




~~~~


Notera att rekursioner kommer gå ner för en lång trappa typ poch sen arbeta sig uppåt. 

## Övrigt

**Sträng till heltal**
~~~~
Integer(float'value(String)); 
~~~~

**Heltal till sträng**
~~~~
Integer'Image(Integer)
~~~~

**Längd**
~~~~
String'Length(String)
~~~~

