> a pure function is one that lacks side effects

A pure function is modular and composable
because it separates the logic of the computation itself from “what to do with the
result” and “how to obtain the input”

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