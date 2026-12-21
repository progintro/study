---
id: slides-lec18-stderr-redirect
kind: slides
title: "Ανακατεύθυνση της stderr"
source:
  title: "Διάλεξη 22, διαφάνεια 76"
  url: https://progintro.github.io/assets/pdf/lec22.pdf
  years: [2025, 2026]
chapters: [18, 1]
topics: [redirection, files]
difficulty: 1
type: tooling
---

Σύγκρινε το `find / -name foo` με το `find / -name foo 2> error.txt`.

## Υπόδειξη

Τρέξτε και τις δύο εντολές και δείτε τι εμφανίζεται στην οθόνη και τι στο
`error.txt`. Ποιον file descriptor έχει η `stderr`, και σε ποιο ρεύμα γράφει η
`find` τα μηνύματα «Permission denied»;
