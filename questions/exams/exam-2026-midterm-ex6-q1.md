---
id: exam-2026-midterm-ex6-q1
kind: exam
title: "Mystery (static)"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 6, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [14, 3]
topics: [scope, functions, loops]
difficulty: 2
level: 1
type: trace
---

**Mystery [33 Μονάδες]**

Η συνάρτηση mystery καλείται με τα 3 τελευταία ψηφία του sdi σας: αν ο sdi σας είναι ο
sdi2600789, καλούμε mystery(789). Τι θα τυπώσει για το δικό σας sdi; Αιτιολογήστε.

```c
int counter(int x) {
  static int total = 0;
  int calls = 0;
  total += x;
  calls++;
  return total * 10 + calls;
}

void mystery(int number) {
  for (int i = 0; i < 3; i++)
    printf("%d\n", counter(number % 10 + i));
}
```

## Υπόδειξη

Μια τοπική μεταβλητή `static` αρχικοποιείται μία φορά και κρατά την τιμή της ανάμεσα στις κλήσεις, ενώ μια απλή τοπική μεταβλητή ξεκινά από την αρχή σε κάθε κλήση. Κρατήστε σε έναν πίνακα τα `x`, `total` και `calls` για κάθε μία από τις τρεις κλήσεις.
