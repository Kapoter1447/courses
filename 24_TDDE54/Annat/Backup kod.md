~~~~

-- kasla898 : Arbetat enskilt

with Ada.Text_Io;          use Ada.Text_Io;
with Ada.Integer_Text_Io;  use Ada.Integer_Text_Io;
  
procedure Hp is 
   
   -- Types
   type Numb_Type is
     array (-58..-55, 34..37) of Character; 
   
   type Xb_Type is
      record
	 X : Numb_Type;
	 B : Numb_Type;
      end record;
	   
   type T_Type is 
     array (Boolean range False..True) of Xb_Type; 
   -- Boolean'range
   
   -- Numb_type
   procedure Get (Numb : out Numb_Type) is
     
      Trash : Character;
      
   begin
      for I in Numb'Range(1) loop
	 for J in reverse Numb'Range(2) loop
	    Get(Numb(I, J));
	    if (J/= Numb'First(2) and I /= Numb'Last(1)) then
	       Get(Trash);
	    end if;
	 end loop;
	 -- if I /= Numb'Last(1) then
	 --    Get(Trash);   
	 -- end if;
      end loop;
   end Get;
   
   procedure Put (Numb : in Numb_Type) is
      
   begin
      for I in reverse Numb'Range(1) loop
	 for J in Numb'Range(2) loop
	    Put(Numb(I, J));	    
	    if J /= Numb'Last(2) then
	       Put(' ');
	    end if;
	 end loop;      
	 if i /= Numb'First(1) then
	    Put(' ');
	 end if;	 
      end loop;
   end Put;
   
   -- Xb_type
   procedure Get (Xb : out Xb_Type) is
      
      Trash : Character;
      
   begin
      Get(Xb.X);
      Get(Trash);
      Get(Xb.B);
   end Get;
   
   procedure Put (Xb : in Xb_Type) is
      
   begin
      Put(Xb.X);
      Put(' ');
      Put(Xb.B);      
   end Put;
      
   -- T_type
   procedure Get (T : out T_Type) is
      
      Trash : Character;
      
   begin
      for I in T'Range loop
	 Get(T(I));
	 if I /= T'Last then
	    Get(Trash);
	 end if;
      end loop;
   end Get;
   
   procedure Put (T :  in T_Type) is
      
   begin
      for I in reverse T'Range loop
	 Put(T(I));
	 if I /= T'First then
	    Put(' ');
	 end if;
      end loop;
   end Put;
   
   -- Variables
   T : T_Type;
   
begin   
   Put("Mata in datamängd: ");      
   Get(T);
   Skip_Line;
     
   Put("Inmatad datamängd: ");
   Put(T);   
end Hp;

~~~~

~~~~
 function "*" (N : Character;
		 X : Integer) return String is
      
      N_Val : Integer := Character'Pos(N) - Character'Pos('0');
      X_Len : Integer := Integer'Image(X)'Length;
      Res : String(1 .. N_Val * X_Len);
      
   begin     
      for I in 1..N_Val loop	 
	 Res := Res & ;	 
      end loop;
      
      return Res;    
   end "*";

~~~~


~~~~
-- Kasla898: Arbetat enskilt

with Ada.Text_Io;          use Ada.Text_Io;
with Ada.Integer_Text_Io;  use Ada.Integer_Text_Io;
with Ada.Float_Text_Io;    use Ada.Float_Text_Io;

procedure Hp is 
   
   ---------- Du1 ----------
   function Up1 (S : in Float) return Integer is 
      Area : Integer;
   begin
      
      Area := Integer(S*S);	
      
      return Area; -- Vad betyder typomvandling??
   end Up1;
   
   ---------- Du2 ----------
   function "+" (Int1 : in Integer;
		 Flt1 : in Float) return Float is
      Sum : Float;
   begin
      
      Sum := Float'Floor(Float(Int1) + Flt1);
      
      return Sum;
   end "+"; 
   
   
   ---------- Du3 ----------
   procedure Up2 (Char1_Int, Char2_Int, Res : out Integer) is 
      Char1 : Character;
      Char2 : Character;
   begin
      
      Put("Mata in ett tecken: ");
      Get(Char1);
      Put("Mata in ett tecken: ");
      Get(Char2);
      Skip_Line;
      
      Char1_Int := Character'Pos(Char1) - Character'Pos('0');
      Char2_Int := Character'Pos(Char2) - Character'Pos('0');        
      Res := Char1_Int / Char2_Int;
      
   end Up2;
              
   Flt1 : Float;
   Int1, Int2, Res : Integer;
   Sum : Float;   
   
begin
   
   ---------- Du1 ----------
   Put("Mata in längden: ");
   Get(Flt1);
   Skip_Line;
   
   Put("Den beräknade arean blev: ");
   Put(Up1(Flt1), Width => 0); 
   New_Line(2);
   
   ---------- Du2 ----------
   Put("Mata in ett heltal: ");
   Get(Int1);
   Put("Mata in ett flyttal: ");
   Get(Flt1);
   Skip_Line;
   
   Put("Den beräknade summan av ");   
   Put(Int1, Width => 0);
   Put(" och ");
   Put(Flt1, Aft => 1, Exp => 0, Fore => 0);
   Put(" blir ");
   
   Sum := Int1 + Flt1;
   Put(Sum, Aft => 1, Exp => 0, Fore => 0);
   New_Line(2);
   
   ---------- Du3 --------- 
   Up2(Int1, Int2, Res);
   Put("Du matade in tecknet: ");
   Put(Int1, Width => 0);
   Put(" och tecknet: ");
   Put(Int2, Width => 0);
   Put(" och kvoten blev ");
   Put(Res);
   
end Hp;

~~~~


~~~~
-- kasla898: Samarbetat med jacol620, Jacob Olivius, samma program

with Ada.Text_IO;                       use Ada.Text_IO;
with Ada.Integer_Text_IO;               use Ada.Integer_Text_IO;
with Ada.Float_Text_IO;                 use Ada.Float_Text_IO;
with Ada.Numerics.Elementary_Functions; use Ada.Numerics.Elementary_Functions;
with Ada.Numerics;                      use Ada.Numerics;


procedure Calculator is

   Selection : Integer;
   
   Endprogram : Boolean; 
   
   ---------------PYTHAGORAS---------------
   function Calculate_Hypothenuse(A, B: Float) return Float is
   begin
      return Sqrt(A**2 + B**2);
   end Calculate_Hypothenuse;  
   
   procedure Hypothenuse_Program is
      Hypothenuse,A,B : Float;
      
   begin
      
      Put("Mata in kateternas längder: ");
      Get(A); -- Get(Item => A);
      Get(B);

      Hypothenuse := Calculate_Hypothenuse(A, B);
      Put("Hypotenusan är ");
      Put(Hypothenuse, Fore => 1, Aft => 2, Exp => 0);
   end Hypothenuse_Program;
   
   
   ---------------ANGLE--------------
   procedure Calculate_Angles(Hc,Sa : in Float;
			      Va,Vb,Vc : out Float) is      
   begin
      
      
      Va := Arcsin(Float(Sa) / Float(Hc)); -- Sa / Hc
      
      Vc := Float(Pi/2);
      
      Vb := Vc-Va;
      Va := (180.0/Pi)*Va;
      Vb := (180.0/Pi)*Vb;
      Vc := (180.0/Pi)*Vc;

      
      
   end Calculate_Angles;
   
   procedure Angle_Program is
      Hc,Sa,Va,Vb,Vc : Float;
   begin

      Put("Mata in hypotenusans längd: ");
      Get(Hc);
      Put("Mata in vertikala katetens längd: ");
      Get(Sa);
      
      Calculate_Angles(Hc,Sa,Va,Vb,Vc);
      
      Put("Va: ");
      Put(Va, Fore => 1, Aft => 1, Exp => 0);
      Put(" grader");
      New_Line;
      Put("Vb: ");
      Put(Vb, Fore =>1, Aft => 1, Exp => 0);
      Put(" grader"); 
      New_Line;
      Put("Vc: ");
      Put(Vc, Fore =>1, Aft => 1, Exp =>0);
      Put(" grader");
   end Angle_Program;
   
   ---------------FACTORIAL---------------
   function Calculate_Factorial(N: Integer) return Integer is
      Counter : Integer := 1;
   begin      
      for I in 1..N loop
         Counter := Counter * I;
      end loop;
      return Counter;
   end Calculate_Factorial; 
   
   procedure Factorial_Program is
      N : Integer;
      Result : Integer;
   begin
      Put("Mata in N: ");
      Get(N);
      
      Result := Calculate_Factorial(N);
      Put(N, Width => 0);
      Put("-fakultet = ");
      Put(Result,Width =>0);
      
   end Factorial_Program;
   
   ---------------Print----------------
   procedure Print is
   begin
      Put("=== HUVUDMENY ===");
      New_Line;
      Put("1. Beräkna hypotenusa");
      New_Line;
      Put("2. Beräkna triangelvinklar");
      New_Line;
      Put("3. Beräkna N-fakultet");
      New_Line;
      Put("4. Avsluta programmet"); 
      New_Line;

      
   end Print;
   
   ------ MAIN LOOP ----------------
   
   procedure Main (Endprogram : out Boolean) is
   begin
      loop
	 Put("Val: ");
	 Get(Selection);

	 case Selection is
            when 1 =>
	       Hypothenuse_Program;
	       New_Line;
	       New_Line;
	       exit;
            when 2 =>
	       Angle_Program;
	       New_Line;
	       New_Line;
	       exit;
            when 3 =>
	       Factorial_Program;
	       New_Line;
	       New_Line;
	       exit;
            when 4 =>
	       Put("Ha en bra dag!");
	       Endprogram := True;
	       exit;
            when others =>
	       Put("Felaktigt val!");
	       New_Line;
	       
	 end case;
      end loop;
      
   end Main;
   
   ---------------Start program---------------
begin
   Put_Line("Välkommen till miniräknaren!");
   
   loop
      Print;
      Main(Endprogram);
      if Endprogram then
	 exit;
      end if;
   end loop;
   
end Calculator;


~~~~

~~~~

-- kasla898: Samarbetat med jacol620, Jacob Olivius, samma program

with Ada.Text_IO;        use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Float_Text_IO;  use Ada.Float_Text_IO;
with Ada.Numerics.Elementary_Functions;       use Ada.Numerics.Elementary_Functions;
with Ada.Numerics; use Ada.Numerics;


procedure Calculator is

   Selection : Integer;
   
   ---------------PYTHAGORAS---------------
   function Calculate_Hypothenuse(A, B: Float) return Float is
   begin
      return Sqrt(A**2 + B**2);
   end Calculate_Hypothenuse;  
   
   procedure Hypothenuse_Program is
      Hypothenuse,A,B : Float;
      
   begin
      
      Put("Mata in kateternas längder: ");
      Get(A); -- Get(Item => A);
      Get(B);

      Hypothenuse := Calculate_Hypothenuse(A, B);
      Put("Hypotenusan är ");
      Put(Hypothenuse, Fore => 1, Aft => 2, Exp => 0);
   end Hypothenuse_Program;
   
   
   ---------------ANGLE--------------
   procedure Calculate_Angles(Hc,Sa : in Float;
			      Va,Vb,Vc : out Float) is      
   begin
      
      
      Va := Arcsin(Float(Sa) / Float(Hc)); -- Sa / Hc
      
      Vc := Float(Pi/2);
            
      Vb := Vc-Va;
      Va := (180.0/Pi)*Va;
      Vb := (180.0/Pi)*Vb;
      Vc := (180.0/Pi)*Vc;

      
 
   end Calculate_Angles;
   
   procedure Angle_Program is
      Hc,Sa,Va,Vb,Vc : Float;
   begin

      Put("Mata in hypotenusans längd: ");
      Get(Hc);
      Put("Mata in vertikala katetens längd: ");
      Get(Sa);
      
      Calculate_Angles(Hc,Sa,Va,Vb,Vc);
      
      Put("Va: ");
      Put(Va,Fore =>1,Aft => 2,Exp => 0);
      New_Line;
      Put("Vb: ");
      Put(Vb,Fore =>1,Aft => 2,Exp => 0);
      New_Line;
      Put("Vc: ");
      Put(Vc, Fore =>1, Aft =>2,Exp =>0);
   end Angle_Program;
   
   ---------------FACTORIAL---------------
   function Calculate_Factorial(N: Integer) return Integer is
      Counter : Integer := 1;
   begin
      for I in 1..N loop
         Counter := Counter * I;
       end loop;
      return Counter;
   end Calculate_Factorial;

   procedure Factorial_Program is
      N : Integer;
      Result : Integer;
   begin
      Put("Mata in N: ");
      Get(N);
      
      Result := Calculate_Factorial(N);
      Put(N,Width => 0);
      Put("-fakultet ");
      Put(Result,Width =>0);
      
   end Factorial_Program;
   
   
   ---------------Print----------------
   procedure Print is
   begin
      Put("=== HUVUDMENY ===");
      New_Line;
      Put("1. Beräkna hypotenusa");
      New_Line;
      Put("2. Beräkna triangelvinklar");
      New_Line;
      Put("3. Beräkna N-fakultet");
      New_Line;
      Put("4. Avsluta programmet"); 
      New_Line;
      Put("Val: ");
      
   end Print;
   
   ------ MAIN LOOP ----------------
   
   procedure Main is
   begin
      loop
	 
	 Print;
	 Get(Selection);

	 if Selection < 1 or Selection > 4 then
            Put_Line("Felaktigt val!");
	 else
            case Selection is
               when 1 =>
		  Hypothenuse_Program;
		  New_Line;
		  New_Line;
               when 2 =>
		  Angle_Program;
		  New_Line;
		  New_Line;
               when 3 =>
		  Factorial_Program;
		  New_Line;
		  New_Line;
               when 4 =>
		  Put("Ha en bra dag!");
		  exit;
               when others =>
		  Put_Line("Felaktigt val!");
            end case;
	 end if;
      end loop;
   end Main;
   
   ---------------Start program---------------
begin
   Put_Line("Välkommen till miniräknaren!");
   Main;
   
end Calculator;

~~~~

~~~~
-- kasla898: Samarbetat med jacol620, Jacob Olivius, samma program

with Ada.Text_IO;         use Ada.Text_IO;
with Ada.Float_Text_IO;   use Ada.Float_Text_IO;

procedure MOMSTABELL is
   First_Price,Last_Price,Steps,Momsprocent,Moms,Price_With_Moms    : Float;
   
   
begin
   -- Inmatning
   loop
      Put("Första pris: ");
      Get(First_Price);
      if (First_Price < 0.0)then
	 Put("Felaktigt värde!");
	 New_Line;
      else
	 exit;
      end if;
   end loop;
   
   
   loop
      
      Put("Sista pris: ");
      Get(Last_Price);
      if (Last_Price > 0.0 and First_Price < Last_Price) then
	 exit;
	 
      else
	 Put("Felaktigt värde!");
	 New_Line;
      end if;
   end loop;
   
   loop
      
      Put("Steg: ");
      Get(Steps);
      if (Steps < 0.0) then
	 
	 Put("Felaktigt värde!");
	 New_Line;
      else
	 exit;
      end if;
   end loop;
   

   loop
      
      Put("Momsprocent: ");
      Get(Momsprocent);
      if Momsprocent < 0.0 or Momsprocent > 100.0 then
	 Put("Felaktigt värde!");
	 New_Line;
      else
	 exit;
      end if;
   end loop;
   
   New_Line;
   Put_Line("============ Momstabell ============");
   Put_Line("Pris utan moms  Moms   Pris med moms");

   while First_Price <= Last_Price loop
      Moms := First_Price * (Momsprocent / 100.0);
      Price_With_Moms := First_Price + Moms;

      Ada.Float_Text_IO.Put(Item => First_Price, Fore => 6 ,  Aft => 2, Exp => 0);
     -- Put("            ");
      Ada.Float_Text_IO.Put(Item => Moms, Fore => 8, Aft => 2, Exp => 0);
    --  Put("        ");
      Ada.Float_Text_IO.Put(Item => Price_With_Moms, Fore => 9,Aft => 2, Exp => 0);
      New_Line;

      First_Price := First_Price + Steps;
   end loop;

end MOMSTABELL;

~~~~