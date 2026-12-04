---
id: slides-lec19-struct-assign
kind: slides
title: "Ανάθεση με δομές"
source:
  title: "Διάλεξη 18, διαφάνειες 47–48"
  url: https://progintro.github.io/assets/pdf/lec18.pdf
  years: [2025, 2026]
chapters: [19]
topics: [structs, variables]
difficulty: 1
type: trace
---

Για να αντιγραφούν τα περιεχόμενα μιας δομής σε μια άλλη, χρησιμοποιούμε τον τελεστή
ανάθεσης. Τι θα τυπώσει αυτό το πρόγραμμα;

```c
#include <stdio.h>
struct point { int x;  int y; };
int main() {
  struct point pt1 = { 3, 4 };
  struct point pt2;
  printf("%d %d\n", pt2.x, pt2.y);
  pt2 = pt1;
  printf("%d %d\n", pt2.x, pt2.y);
  return 0;
}
```

## Υπόδειξη

Εξετάστε χωριστά τα δύο `printf`: τι περιέχει το `pt2` πριν από την ανάθεση, αφού
δεν αρχικοποιήθηκε; Και τι αντιγράφει η ανάθεση ανάμεσα σε δύο δομές ίδιου τύπου;
