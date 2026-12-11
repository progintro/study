---
id: exam-2026-midterm-ex2-q1
kind: exam
title: "Η συνάρτηση echo"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 2, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [11]
topics: [recursion, functions]
difficulty: 1
level: 1
type: trace
---

**Η συνάρτηση echo [33 Μονάδες]**

Τι τυπώνει η κλήση `echo(3);` Πόσους αριθμούς τυπώνει η κλήση `echo(10);` Αιτιολογήστε.

```c
void echo(int n) {
  if (n == 0) return;
  echo(n - 1);
  printf("%d ", n);
  echo(n - 1);
}
```

## Υπόδειξη

Γράψτε πρώτα τι τυπώνουν οι `echo(1)` και `echo(2)` και δείτε πώς η έξοδος της `echo(n)` φτιάχνεται από δύο αντίγραφα της `echo(n - 1)`. Για το πλήθος, γράψτε μια σχέση για το πόσους αριθμούς τυπώνει η `echo(n)` σε σχέση με την `echo(n - 1)` και λύστε την.
