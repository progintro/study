---
id: exam-2026-midterm-ex3-q1
kind: exam
title: "Η scanf όταν αποτυγχάνει"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 3, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [9]
topics: [input-output, input-validation]
difficulty: 2
level: 1
type: trace
---

**Η scanf όταν αποτυγχάνει [33 Μονάδες]**

Τι τυπώνει το παρακάτω τμήμα κώδικα αν η είσοδος είναι `"12 abc"`; Τι αλλάζει αν η είσοδος
είναι μόνο `"7"`;

```c
int x = 0, r;
r = scanf("%d", &x);
printf("%d %d\n", r, x);
r = scanf("%d", &x);
printf("%d %d\n", r, x);
int ch = getchar();
printf("[%c]\n", ch);
```

## Υπόδειξη

Η `scanf` επιστρέφει πόσες τιμές διάβασε με επιτυχία, ή `EOF` αν τελείωσε η είσοδος πριν διαβάσει οτιδήποτε, και δεν αλλάζει το `x` όταν αποτυγχάνει. Σκεφτείτε ποιοι χαρακτήρες μένουν αδιάβαστοι μετά από κάθε κλήση: από εκεί θα συνεχίσει η `getchar`.
