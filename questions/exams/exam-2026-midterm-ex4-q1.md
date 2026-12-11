---
id: exam-2026-midterm-ex4-q1
kind: exam
title: "Δείκτες και ++"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 4, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [12, 5]
topics: [pointer-arithmetic, operators, precedence]
difficulty: 2
level: 1
type: trace
---

**Δείκτες και ++ [33 Μονάδες]**

Τι τυπώνει το παρακάτω τμήμα κώδικα; Αιτιολογήστε όπου νομίζετε πως χρειάζεται.

```c
int x[] = {10, 20, 30, 40, 50};
int *p = x;
int a = *p++;
int b = *++p;
int c = ++*p;
int d = *(p + 2) - *p;
printf("%d %d %d %d\n", a, b, c, d);
printf("%d %d\n", (int) (p - x), x[2]);
```

## Υπόδειξη

Οι μοναδιαίοι τελεστές `*` και `++` ομαδοποιούνται από δεξιά προς τα αριστερά. Για κάθε γραμμή ρωτήστε: αυξάνεται ο δείκτης ή η τιμή που δείχνει, και πριν ή μετά τη χρήση; Κρατήστε σε έναν πίνακα πού δείχνει ο `p` και τι έχει ο `x` μετά από κάθε εντολή.
