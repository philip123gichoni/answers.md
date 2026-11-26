PART --A
1).Difference btn compiled and interpreted language.
	Compiled language is one the entire program is translated into machine code before it runs.eg Go (Golang), C++ while interpreted language is one the translation and execution of code is done line-by-line while the program runs.eg Python,Javascript
2.) Typing ( gcc) GNU Compiler Collection we call it to read our source code (main.c). It translates our C code into raw binary instructions  that our specific computer's processor (CPU) may understands .While node app.js is called when  starting a program called Node.js, which acts as a middleman. Node reads our app.js text file line-by-line, translates it into machine code on the fly while the program is actively running and immediately feeds those instructions to our CPU. Once the program finishes, the translated machine code disappears from  the memory.The editor is called main.exe.
3.) JIT stands for Just-In-Time Compilation.It means a engine that watches our javascript while it run.
	It skips repeated translation: Instead of re-interpreting the same instructions on every loop iteration, the CPU runs the cached machine code thus making javascript faster.
4) Statically typed languages (like Java, C++, Rust, TypeScript) find type errors while you write or compile the code, before the program ever run while Dynamically typed languages (like Python, JavaScript, Ruby, PHP) find type errors while the code is running
5)NO. Because compiled and statically typed are  different.eg GO and typescript are compiled while javascript is interplated.

6)
  language	    Compiled or interpreted 	                Static or dynamic language

C	                    compiled	                                  static
Java	    Compiled into bytecode the run by JVM                  	STATIC
python	                interpreted                             	dynamic
Javascript	        interpreted with jit	                        dynamic
Typescript  	compiled/transpiled to javascript	                 static
GO	                    compiled	                                   static
PHP 	                 interpreted	                                dynamic
	
PART –B ( READ THE CODES )
B1) TYPE SCRIPT—app.ts

1)app.ts:2:1-error TS2322: Type ‘number’ is not assignable to type ‘string’.
	The error is caused in line two
2)Typescript look at the first value given’Valentine’ and new it must be a string even though we never assigned string anywhere.
3)Yes ,app.js was created by default.when it is open the types are gone.Typescript are erased immediately when changes to javascript.
4)It prints 1 .
Because with nodes javascript is dynamically typed and so variable are able to change from strings to numbers.

B2.C-main.c 

1)Error 1:
	Char username=”V” we use single quotes not double when initializing the char value.so with double it appears to be a string.
b)Error2:printf(username);The printf expect a string pointeras is in the first argument but we gave it a character intenger so these types don’t much
2)gcc didn’t complain about the  username is 1 .This is because characters in c stores small numbers therefore 1 is a varied for character’V’.

3)  #include<stdio.h>
     int main()
{
     char userName=’V’;
printf(“%c”,userName);
return 0;
}
Next is
#include<stdio.h>
int main(){
char userName[]=”Valentine”;
printf(“%s”,userName);
return 0;
}

4)Errors were found before the program runs during compilation and  therefore no maiN file was created because the program failed.

B3.Javascript

1)The program will print the string and the number. This is because Javascript is dynamically typed.
2)Re-assignment error and it is not a typed error
3)Typescript and c catch the mistake before running while Javascript catches while running or not

Part C-Variableand data types

1.a)	 your first name- is a constant because it does not change in this  program
b)	your age – let.The age can chage
c)	number of days in a week- is constant, because are always seven
d)	whether you are logged in-let ,because answer yes or no can change to ether one of them .
e)	your favourite colour-let.let colour be blue and etc
f)	pi-constant
2)a.Bigint-example:
	Let bigNumber=456456456456n;//bigint for every big numbers and n is noted
 b.symbol.example:
	let myId=symbol(“id”);// symbol is always unique 

3).typeof”hello”=”string”
    .typeof 42=”number”
     .typeof 3.14=”number”-because JShas no separate float,all are numbers 
      .typeof true=”boolean”
       .typeof null=”object” it is  the famous bug from the version of Javascript since 1995 and it has never been fixed.It is not an object
        .typeof undefined=”undefined”
4)Different between null and undefined and how  they are used.
a)undefined.in Javascript this variable exist but it has not assigned any value yet. example where it is used eg:.let cart; while null  this is empty on purpose example:let age=null-which means the person involved has no age.
5)After somevariable;.its value is undefined.log it and you get undefined

PART D:Strings

1)Const firstName=”Philip”
Const lastName=”Murithi”
Console.log(“D +:”,firstName +” ”lastName);
Console.log(“D concat:”,firstName.concat(“ “,lastName));
Console.log(“D template:”,`${firstName}${lastName}`);

2)const message=”our session start at 9pm.”;
Console.log(“B upper:”,message.toUpperCase());
Console.log(“B lower:”,message.toLowerCase());
Console.log(“B original:”,message);
3)let greeting=”Hello World”;
Console.log(“C slice hello:,”greeting.slice(0,5));
Console.log(“C slice world:,”greeting.slice(-5));
Console.log(“C slice (-5):,”greeting.slice(-5));
Console.log(“C substring(-5):,”greeting.substring(-5));

4) let greeting=”introduction to Javascript”;
Console.log(“C2 first a:,”meetingName.index0f(“a”));
Console.log(“C2 last a:,”meetingName.lastIndex0f(“a”));
Console.log(“C 2replace :,”meetingName.replace(“Javascript”,”Typescript”));
Console.log(“C 2replace  banana:,””banana”.replace(“ a”,”o”));	
Console.log(“C2 replaceAllBanana:,””banana”.replaceAll(“ a”,”o”));

5 )Const=“hello@example.com”;
Console.log(“C3 length before:,”userInput.length);
Console.log(“C3 length after trim:,”user.Input.trim().length);
Console.log(“C3 trimmed:,”userInput.trim());

6) Console.log(“C4 AEIOU”,”AEIOU”.split(“”));
Console.log(“C4 languages:”,”HTML,CSS,Javascript.split(“,”));


7) let title=“My Project Proposal”;
Console.log(“C5 padEnd 30:”, title.padEnd (30,“-”));
Console.log(“C5 padStart 30:”,tittle.padStart (30,“-”));


8) Console.log(“C6 Bread:”, “ Bread”.padEnd(30,“.”)+”60.00”);
Console.log(“C6 Milk:”, “milk”.padEnd(20,“.”)+”55.00”); 
Console.log(“C6 sugar:”, “ sugar”.padEnd(20,“.”)+”120.00”);

PART E-OPERATORS

1)	Arithmetic –a=7,b=3
.a+b=10
.a-b=4
.a_b=21
.a/b=2.33333333335
.a%b=1
.a_*b=343(7 to power)
-	Is odd because a%2=1.if it could be zero then even

2)increment

let count=5;
console.log(count++);
console.log(++count);
console.log(count--);
console.log(count);


3)let score=10;
Score+=90;
console.log(“after+=:”,score);
score-=50;
console.log(“after-=:”,score);
score*=2;
console.log(“after*=:”score);

4)COMPARISON:

“5”====5 this statement is false.=== checks value and type, string is not number
0==false  this statement is true.== convert false to zero
0===false this statement   is false – number is not a Boolean
Null==undefined  this is true because is special rule.they are considered equal with ==
Null ===undefined this is false because are of different types
“b”>”a” it is true because  the compares alphabet/ASCII,b comes after a

5)Part Rule-Truth Table
boy	girl	rule
true	true	true
true	false	false
false	true	false
false	false	false
		



6)Putting it together
num1=5 and num2=10 
num2 is double num1:num2 ===num1*2 is true
even:num1%2=0||num2%2=0 and this is true
both are positive:num1>0&&num>0=true
num1is odd and num2 is even
num1%2=1&&num2%2=0 of which is true

BONUS

TYPE DETECTIVES

1)let value=”hello”;
Console.log(typeof value);
Value=123;
Console.log(typeof value);
Value=true;
Console.log(typeof value)
Value=null;
Console.log(typeof value);
Value=undefined;
Console.log(typeof value);
//in bonus.ts,Typescript will error on value =123 and every line after because it is an inferred value .
And thus is a string from the first assignment.javascript allows it because it is dynamic while typescript 
Is static.

	PROFILE CARD

Cons fullName=”Philip murithi”;
Const course=”web Development”;
Let age=22;
Let isLoggedIn=true;
Const isEligible=age>=18 && isLoggedIn;
Console.log(“==============”);
Console.log(“NAME:”+fullName);
Console.log(“COURSE:”+ course);
Console.log(“AGE:”+age);
Console.log(“ELIGIBLE:”+ isEligible);
Console.log(“==============”);

	
	



