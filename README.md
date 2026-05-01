Solve all js questions


🟢 Section 1: JavaScript Basics (1–5)

1. JavaScript kya hoti hai?

ANS:    JavaScript ek programming language hai jo websites ko interactive banati hai.
Iska use browser mein dynamic content create karne ke liye hota hai.

2. JavaScript ka use kaha hota hai? (3 examples)

ANS:    Web development (buttons, forms, animations)
Mobile apps (React Native)
Server-side (Node.js)

3. Browser JavaScript ko kaise run karta hai?

ANS:    Browser ke andar JavaScript engine hota hai (jaise Chrome ka V8) jo code ko execute karta hai.

4. JavaScript compiled language hai ya interpreted?

ANS:    JavaScript mostly interpreted language kehlati hai (engine line-by-line run karta hai).

5. Hello World program

console.log("Hello World");


🟢 Section 2: Interpreter vs Compiler (6–10)

6. Interpreter kya hota hai?

ANS:    Interpreter code ko line-by-line execute karta hai.

7. Compiler kya hota hai?

ANS:    Compiler pura code ek saath machine code mein convert karta hai.


8. JavaScript interpreter-based kyun kehlati hai?

ANS:    Kyuki yeh runtime par directly execute hoti hai without full compilation step.

9. Interpreter vs Compiler (2 differences)

ANS:    Interpreter: line-by-line | Compiler: full code ek saath
Interpreter slow | Compiler fast

10. Compiler use karne wali language (example)

ANS:    C, C++


🟡 Section 3: Variables (11–20)

11. Variable kya hota hai?

ANS:    Data store karne ke liye container.

12. var, let, const difference

ANS:
var: old, function scope
let: block scope
const: block scope, fixed value

13. var ka scope

ANS:    Function scope

14. let ka scope

ANS:    Block scope { }

15. const ka use kab?

ANS:    Jab value change nahi karni ho

16. const reassign ho sakta hai?

ANS:    Nahi

17. Output
var x = 10;
var x = 20;
console.log(x);

ANS:    Output: 20

18. Output
let y = 10;
y = 15;
console.log(y);

ANS:    Output: 15

19. Error identify
const z = 5;
z = 10;

ANS:    Error: Assignment to constant variable



🟡 Section 4: Data Types (21–28)

20. JavaScript Data types kitne hote hain?

ANS:    2 types: Primitive & Non-Primitive

21. Primitive types

ANS:    string, number, boolean, null, undefined, bigint, symbol

22. string kya hoti hai?

ANS:
Text data
Example:    "Hello"

23. number Data type kya hota hai?

ANS:
Numeric values
Example:    10, 3.14

24. boolean kya hota hai?

ANS:
True ya False
Example:    true, false

25. null vs undefined

ANS:
null: intentionally empty
undefined: value assign nahi hui

26. Object kya hota hai?

ANS:    Key-value pair structure

27. Array kya hota hai?

ANS:
Multiple values ka collection
Example:    let arr = [1, 2, 3];



🟡 Section 5: typeof (29–32)

28. typeof kya karta hai?

ANS:    Data type batata hai

29. Output
typeof "Hello"

ANS:    "string"

30. Output
typeof 123

ANS:    "number"

31. Output
typeof null

ANS:    "object" (JavaScript bug)



🟠 Section 6: Truthy & Falsy (33–37)

32. Truthy value kya hoti hai?
ANS:    Jo true behave kare

33. Falsy values (5)

ANS:    false, 0, "", null, undefined, NaN

34. Output
if (0) {
 console.log("Yes");
} else {
 console.log("No");
}

ANS:    "No"

35. Output
if ("Hello") {
 console.log("True");
}

ANS:    "True"

36. false, 0, "" kya yeh truthy hain ya falsy?

ANS:    Sab falsy hain



🟠 Section 7: Operators (38–42)

37. Arithmetic operators

ANS:    +, -, *, /, %

38. Output
let a = 5 + 3 * 2;
console.log(a);

ANS:     11

39. = vs ==

ANS:    
= → assignment
== → value compare

40. === kyun use hota hai?

ANS:    Strict comparison (type + value)

41. Output
5 == "5"

ANS:    true



🔵 Section 8: Comparison Operators (43–45)

42. Comparison operators

ANS:     <, >=, <=, ==, ===, !=

43. Output
10 > 5

ANS:     true

44. Output
10 === "10"

ANS:     false



🔵 Section 9: Logical Operators (46–48)

45. Logical operators

ANS:    &&, ||, !

46. Output
true && false

ANS:     false

47. Output
true || false

ANS:    true



🔴 Section 10: Increment / Decrement (49–50)

48. Output
let x = 5;
x++;
console.log(x);

ANS:    6

49. Output
let y = 5;
console.log(++y);

ANS:    6
