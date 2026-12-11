---
id: exam-2026-midterm-ex1-q1
kind: exam
title: "Mystery (switch)"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 1, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [6]
topics: [conditionals, control-flow]
difficulty: 1
level: 1
type: trace
---

**Mystery [33 Μονάδες]**

Η συνάρτηση mystery καλείται με τα 3 τελευταία ψηφία του sdi σας: αν ο sdi σας είναι ο
sdi2600789, καλούμε mystery(789). Τι θα τυπώσει για το δικό σας sdi; Αιτιολογήστε.

```c
void mystery(int number) {
  int d = number % 10;
  int x = 0;
  switch (d % 4) {
    case 0: x += 1;
    case 1: x += 10;
      break;
    case 2: x += 100;
    default: x += 1000;
  }
  printf("d=%d, d%%4=%d, x=%d\n", d, d % 4, x);
}
```

## Υπόδειξη

Μόνο το τελευταίο ψηφίο μετράει. Βρείτε σε ποιο `case` πηγαίνει το `d % 4` και από εκεί εκτελέστε κάθε εντολή προς τα κάτω μέχρι το πρώτο `break` ή το τέλος του `switch`: χωρίς `break` η εκτέλεση «πέφτει» στο επόμενο `case`. Προσέξτε τι τυπώνει το `%%` στην `printf`.
