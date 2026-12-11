---
id: exam-2026-midterm-ex5-q1
kind: exam
title: "Mystery (|| και &&)"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 5, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [5, 6]
topics: [operators, conditionals]
difficulty: 2
level: 1
type: trace
---

**Mystery [33 Μονάδες]**

Η συνάρτηση mystery καλείται με τα 3 τελευταία ψηφία του sdi σας: αν ο sdi σας είναι ο
sdi2600789, καλούμε mystery(789). Τι θα τυπώσει για το δικό σας sdi; Αιτιολογήστε.

```c
int mystery(int number) {
  int a = number % 10, b = number / 100, c = 0;
  if (a > 5 || ++c)
    printf("first: c=%d\n", c);
  if (b < 5 && c++)
    printf("second: c=%d\n", c);
  printf("a=%d b=%d c=%d\n", a, b, c);
  return c;
}
```

## Υπόδειξη

Οι `||` και `&&` υπολογίζουν το δεξί τους μέρος μόνο όταν χρειάζεται (short-circuit): αν το αριστερό μέρος του `||` είναι αληθές, το `++c` δεν εκτελείται. Προσέξτε επίσης τη διαφορά των `++c` και `c++` στην τιμή που ελέγχει το `if`.
