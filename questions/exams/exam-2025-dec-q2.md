---
id: exam-2025-dec-q2
kind: exam
title: "Οι Αριθμοί Kaprekar - kaprekar"
source:
  title: "Κατατακτήριες Δεκεμβρίου 2025, Θέμα 2"
  url: https://progintro.github.io/exams/2025/progintro-exam-dec-25.pdf
  years: [2025]
chapters: [16, 9, 2]
topics: [math-algorithms, loops, input-validation, integer-representation]
difficulty: 2
level: 2
type: programming
---

**Οι Αριθμοί Kaprekar - kaprekar [25 Μονάδες]**

Ένας φυσικός αριθμός λέγεται Kaprekar (ονομάστηκαν έτσι προς τιμήν του Ινδού
μαθηματικού D. R. Kaprekar) όταν το τετράγωνο του αριθμού μπορεί να χωριστεί σε δύο
μη-μηδενικά κομμάτια που να αθροίζουν στον αρχικό αριθμό. Για παράδειγμα, ο αριθμός 45
είναι αριθμός Kaprekar, καθώς $45^2 = 2025$ και το 2025 μπορεί να σπάσει σε δύο τμήματα
που αθροίζουν στο αρχικό: $20 + 25 = 45$. Αντιθέτως, ο αριθμός 13 δεν είναι αριθμός
Kaprekar καθώς $13^2 = 169$ και $16 + 9 \neq 13$ και $1 + 69 \neq 13$. Ο αριθμός 10 επίσης
δεν είναι αριθμός Kaprekar παρόλο που $10^2 = 100$ και $10 + 0 = 10$ καθώς δεν είναι και
τα δύο τμήματα μη-μηδενικά.

Γράψτε ένα πρόγραμμα C το οποίο δέχεται αριθμούς από την πρότυπη είσοδο μέχρι ο
χρήστης να δώσει End-of-File (EOF) και αποφαίνεται για το αν ο κάθε αριθμός είναι
Kaprekar ή όχι. Παραδείγματα εκτέλεσης ακολουθούν:

```text
$ ./kaprekar
Please give me a number: 45
45 is a Kaprekar number since 45^2 = 2025 and 20 + 25 = 45
Please give me a number: 13
13 is not a Kaprekar number
Please give me a number: 100
100 is not a Kaprekar number
Please give me a number: 297
297 is a Kaprekar number since 297^2 = 88209 and 88 + 209 = 297
Please give me a number:
EOF detected, exiting.
```

## Υπόδειξη

Ελέγξτε την τιμή επιστροφής της `scanf` για να εντοπίσετε το `EOF`. Για κάθε αριθμό,
δοκιμάστε όλα τα σημεία όπου μπορεί να «κοπεί» το τετράγωνο: με μια δύναμη του 10 στη
θέση του διαιρέτη, το `/` και το `%` δίνουν το αριστερό και το δεξί κομμάτι χωρίς
συμβολοσειρές. Προσέξτε ότι το τετράγωνο ξεπερνά γρήγορα το `int`.
