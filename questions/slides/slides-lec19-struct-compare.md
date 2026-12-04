---
id: slides-lec19-struct-compare
kind: slides
title: "Σύγκριση με δομές"
source:
  title: "Διάλεξη 18, διαφάνεια 50"
  url: https://progintro.github.io/assets/pdf/lec18.pdf
  years: [2025, 2026]
chapters: [19]
topics: [structs, operators]
difficulty: 1
type: short-answer
---

Μπορώ να συγκρίνω δομές με τελεστές σύγκρισης;

```c
struct point pt1 = { 3, 4 };
struct point pt2;
pt2 = pt1;
if (pt1 == pt2) printf("impossible\n");
```

## Υπόδειξη

Δοκιμάστε να το μεταγλωττίσετε και διαβάστε το μήνυμα του `gcc`. Αν η ανάθεση
επιτρέπεται, ισχύει το ίδιο για το `==`; Πώς αλλιώς μπορείτε να ελέγξετε αν δύο
σημεία είναι ίδια;
