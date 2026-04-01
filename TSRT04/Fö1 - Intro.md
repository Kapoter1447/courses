# Om kursen

**Tutorial 1** är högst grundläggande (antagligen oviktig för oss).
**Tutorial 2** Är för att skriva underprogram och sånt. 

**Lab**
Måste regristera för labbserien. Man gör 1 (av 2) lättare plot assignment och ett (av 3) större "mini-projekt". Dessa presenteras på labb 2-4 vilket räknas som *examination*.

**Homework**
5-6 timmar självstudier per vecka. 
Första två veckorna verkar det vara fokus på homework (se lesson 1), sedan mini-projekt och plot assignemnts.

---


**Vectors**
~~~~
%Row:
[a b c] or [a, b, c]

%Column:
[1; 2; 3]
~~~~

- Går att kombinera
- Transponera med " .' "

**Semi kolon** i slutet på linjen gör att inget resultat skrivs i terminalen.

**Yields** ==???==

**Element wise computation** använd punkt '.' efter variabel.

**1 based indexing**

**lookfor** för att hitta commands. Men lättare med google. 

**Köra program** genom $filnamn.m$ i terminal. 


~~~~ ExFunktion
function xxx = yyy(a,b,c)
% xxx agerar output, yyy agerar namn på funktion.
% Varje funktion ny .m fil med samma namn.
	xxx = 2;
end
~~~~

~~~~
x = 0:0.1:10;
y= sin(x);

figure;
plot(x, y);
~~~~


**Errors:**
Kan skicka egna error meddelanden
~~~~
if xxxxx
	error('Det blev fel för du är dum')
end
~~~~
