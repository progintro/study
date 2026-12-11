---
id: exam-2026-midterm-ex7-q1
kind: exam
title: "Η συνάρτηση clone"
source:
  title: "Πρόοδος Δεκεμβρίου 2026, Σειρά 7, Θέμα 1"
  url: https://progintro.github.io/exams/2026/progintro-midterm-dec-26.pdf
  years: [2026]
chapters: [14, 12]
topics: [strings, pointers]
difficulty: 2
level: 1
type: debug
---

**Η συνάρτηση clone [33 Μονάδες]**

Τι τυπώνει το παρακάτω τμήμα κώδικα; Υπάρχει σφάλμα στην `clone`; Πώς θα τη διορθώνατε;

```c
void clone(char *dst, const char *src) {
  while (*src)
    *dst++ = *src++;
}

char w[8] = "abcdefg";
clone(w, "XYZ");
printf("%s\n", w);
```

## Υπόδειξη

Γράψτε τα 8 bytes του `w` πριν και μετά την κλήση. Ποιον χαρακτήρα του `src` δεν αντιγράφει ποτέ ο βρόχος; Η `printf` με `%s` τυπώνει μέχρι τον πρώτο τερματικό χαρακτήρα που θα βρει.
