---
id: exam-2026-midterm-ex8-q1
kind: exam
title: "Mystery (αναδρομή)"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 8, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [11]
topics: [recursion, functions]
difficulty: 2
level: 1
type: trace
---

**Mystery [33 Μονάδες]**

Η συνάρτηση mystery καλείται με τα 3 τελευταία ψηφία του sdi σας: αν ο sdi σας είναι ο
sdi2600789, καλούμε mystery(789). Τι θα τυπώσει για το δικό σας sdi; Αιτιολογήστε.

```c
int mystery(int number) {
  if (number < 10) {
    printf("base %d\n", number);
    return number;
  }
  int r = mystery(number / 10);
  printf("back %d %d\n", number, r);
  return r + number % 10;
}
```

## Υπόδειξη

Η αναδρομή κατεβαίνει αφαιρώντας το τελευταίο ψηφίο, μέχρι να μείνει ένα ψηφίο, και η `printf` κάθε κλήσης εκτελείται στην επιστροφή. Γράψτε τις κλήσεις τη μία κάτω από την άλλη και συμπληρώστε τις τιμές επιστροφής από κάτω προς τα πάνω. Τι υπολογίζει τελικά η συνάρτηση;
