functional programming is a restriction on how we write programs, but not on what programs we can express. That's mean How we write programming without side effects or - we construct our programs using only _pure functions_

> _side effect_ is does something in the function other than simply return exact results
> Example: perform I/O, handle errors, and modify data.
 
### Benefit
- Modularity - effective of pure function -> easy to test, reuse, parallelize and less bug 

Pure Function จะมี 2 คุณสมบัติเรียกว่า Referential transparency และ Substitution model

> ### Referential transparency and purity 
> การเรียก function ด้วย arguments แบบเดิม จะได้ค่ากลับมาเป็นค่าเดิมเสมอ
> 
> An expression `e` is referentially transparent if,
> for all programs `p`, all occurrences of `e` in `p` can be replaced by the result of evaluating `e` 
> without affecting the meaning of `p`.
> A function f is pure if the expression f(x) is referentially transparent for all referentially
> transparent x.
> 
> ตัวอย่างที่ไม่ใช่ RT เช่นฟังก์ชันที่ยุ่งเกี่ยวกับ Input/Output หรือฟังก์ชันที่ยุ่งเกี่ยวกับเวลา และ การrandom

Fundamental
- Pure Function
- Tail Recursion
- Higher Order Function
- Curry Function
- Partially Applied Functions
- Anonymous Function
- Type in Scala
- Functor, Monoid and Monad
- Inheritance
- Polymorphism
- Error Handling

Functional Data Structure
- Pattern Matching 
- Trees

Other 
- Circe - Json API