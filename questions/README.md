# Τράπεζα ασκήσεων

Όλες οι ασκήσεις του οδηγού μελέτης, από τις διαφάνειες, τα εργαστήρια, τις
εργασίες και τα θέματα εξετάσεων, ανά κεφάλαιο. Κάθε άσκηση έχει υπόδειξη,
όχι λύση. Δυσκολία: ★☆☆ άμεση εφαρμογή, ★★☆ συνδυασμός ιδεών, ★★★ επιπέδου εξέτασης.

Κάθε άσκηση έχει έναν αριθμό, π.χ. **Α12.16** (άσκηση 16 του Κεφαλαίου 12) ή **Κ12.2**
(Kahoot), και ένα μόνιμο αναγνωριστικό, π.χ. `exam-2025-jan-q2`. Ο αριθμός
ακολουθεί την τρέχουσα έκδοση του οδηγού· το αναγνωριστικό δεν αλλάζει ποτέ.

Τα θέματα εξετάσεων, ταξινομημένα σε τέσσερα επίπεδα δυσκολίας, είναι και στη σελίδα
[Θέματα εξετάσεων](exam-questions.md). Τα προβλήματα της τεχνικής συνέντευξης
είναι στη σελίδα [Τράπεζα θεμάτων τεχνικής συνέντευξης](interview-questions.md).

Σε μορφή για εργαλεία: [`questions.json`](https://progintro.github.io/study/downloads/questions.json).

Στα θέματα της online εξέτασης Δεκεμβρίου 2023 (`exam-2023-fall-*`) ισχύει για όλες τις ασκήσεις: τα προγράμματα πρέπει να είναι ευανάγνωστα, αποδοτικά σε χώρο και χρόνο και να έχουν έξοδο ίδια με τα παραδείγματα εκτέλεσης. Για είσοδο εκτός προδιαγραφών το πρόγραμμα τερματίζει με exit code 1 και μήνυμα σφάλματος.

## [Κεφάλαιο 0: Καλημέρα Κόσμε!](../chapters/00-hello-world/)

### Kahoot από το αμφιθέατρο (Κ0.1–Κ0.6)

- **[Κ0.1](../questions/kahoot/kahoot-printf-prints.md)** Τι κάνει η printf: Kahoot «Καλημέρα Κόσμε - lec00!», «Καλημέρα Κόσμε!» (διάλεξη 0) · ★☆☆ · multiple-choice · 94% σωστές απαντήσεις · `kahoot-printf-prints`
- **[Κ0.2](../questions/kahoot/kahoot-printf-newline.md)** Εκτύπωση με νέα γραμμή: Kahoot «Καλημέρα Κόσμε - lec00!», «Καλημέρα Κόσμε!» (διάλεξη 0) · ★☆☆ · multiple-choice · 86% σωστές απαντήσεις · `kahoot-printf-newline`
- **[Κ0.3](../questions/kahoot/kahoot-course-form.md)** Η φόρμα του μαθήματος: Kahoot «Καλημέρα Κόσμε - lec00!», «Καλημέρα Κόσμε!» (διάλεξη 0) · ★☆☆ · multiple-choice · 85% σωστές απαντήσεις · `kahoot-course-form`
- **[Κ0.4](../questions/kahoot/kahoot-course-tools.md)** Τα εργαλεία του μαθήματος: Kahoot «Καλημέρα Κόσμε - lec00!» (διάλεξη 0) · ★☆☆ · multiple-choice · 82% σωστές απαντήσεις · `kahoot-course-tools`
- **[Κ0.5](../questions/kahoot/kahoot-c-main-feature.md)** Το χαρακτηριστικό της C: Kahoot «Καλημέρα Κόσμε - lec00!» (διάλεξη 0) · ★★☆ · multiple-choice · 61% σωστές απαντήσεις · `kahoot-c-main-feature`
- **[Κ0.6](../questions/kahoot/kahoot-ask-question.md)** Έχω μια ερώτηση για το μάθημα: Kahoot «Καλημέρα Κόσμε - lec00!», «Καλημέρα Κόσμε!» (διάλεξη 0) · ★★☆ · multiple-choice · 57% σωστές απαντήσεις · `kahoot-ask-question`

### Ζέσταμα: από τις διαφάνειες (Α0.1–Α0.9)

- **[Α0.1](../questions/slides/slides-lec00-ai-homework.md)** Τεχνητή νοημοσύνη στις εργασίες;: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 12 · ★☆☆ · short-answer · `slides-lec00-ai-homework`
- **[Α0.2](../questions/slides/slides-lec00-ask-question.md)** Έχω μια ερώτηση, τι κάνω;: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 17 · ★☆☆ · multiple-choice · `slides-lec00-ask-question`
- **[Α0.3](../questions/slides/slides-lec00-bread-and-eggs.md)** Ψωμί και αυγά: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 31 · ★☆☆ · short-answer · `slides-lec00-bread-and-eggs`
- **[Α0.4](../questions/slides/slides-lec00-hello-world.md)** Hello World σε online compiler: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 37 · ★☆☆ · tooling · `slides-lec00-hello-world`
- **[Α0.5](../questions/slides/slides-lec00-highest-mountain.md)** Το πιο ψηλό βουνό του κόσμου: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 29 · ★☆☆ · short-answer · `slides-lec00-highest-mountain`
- **[Α0.6](../questions/slides/slides-lec00-pass-without-labs.md)** Περνάω χωρίς εργασίες και εργαστήριο;: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 11 · ★☆☆ · short-answer · `slides-lec00-pass-without-labs`
- **[Α0.7](../questions/slides/slides-lec00-program-vs-algorithm.md)** Πρόγραμμα και αλγόριθμος: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 25 · ★☆☆ · short-answer · `slides-lec00-program-vs-algorithm`
- **[Α0.8](../questions/slides/slides-lec00-programs-you-know.md)** Παραδείγματα προγραμμάτων: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 27 · ★☆☆ · short-answer · `slides-lec00-programs-you-know`
- **[Α0.9](../questions/slides/slides-lec00-why-programming.md)** Γιατί προγραμματισμός το 2026;: Διάλεξη 0: Καλημέρα Κόσμε!, διαφάνεια 5 · ★☆☆ · short-answer · `slides-lec00-why-programming`

## [Κεφάλαιο 1: Η Γραμμή Εντολών](../chapters/01-command-line/)

### Kahoot από το αμφιθέατρο (Κ1.1–Κ1.10)

- **[Κ1.1](../questions/kahoot/kahoot-linux-unix.md)** Η καταγωγή του Linux: Kahoot «Command Line» (διάλεξη 1) · ★☆☆ · multiple-choice · 87% σωστές απαντήσεις · `kahoot-linux-unix`
- **[Κ1.2](../questions/kahoot/kahoot-echo-second-arg.md)** Το 2ο όρισμα του echo: Kahoot «Command Line» (διάλεξη 1) · ★☆☆ · multiple-choice · 73% σωστές απαντήσεις · `kahoot-echo-second-arg`
- **[Κ1.3](../questions/kahoot/kahoot-man-command.md)** Η εντολή man: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★☆☆ · multiple-choice · 72% σωστές απαντήσεις · `kahoot-man-command`
- **[Κ1.4](../questions/kahoot/kahoot-everything-is-a-file.md)** Στο Linux όλα είναι…: Kahoot «Command Line» (διάλεξη 1) · ★☆☆ · multiple-choice · 71% σωστές απαντήσεις · `kahoot-everything-is-a-file`
- **[Κ1.5](../questions/kahoot/kahoot-sudo.md)** Δικαιώματα υπερχρήστη: Kahoot «Command Line» (διάλεξη 1) · ★★☆ · multiple-choice · 68% σωστές απαντήσεις · `kahoot-sudo`
- **[Κ1.6](../questions/kahoot/kahoot-linux-servers.md)** Το ΛΣ των web servers: Kahoot «Command Line» (διάλεξη 1) · ★★☆ · multiple-choice · 65% σωστές απαντήσεις · `kahoot-linux-servers`
- **[Κ1.7](../questions/kahoot/kahoot-basename.md)** Το basename ενός αρχείου: Kahoot «Command Line» (διάλεξη 1) · ★★☆ · multiple-choice · 53% σωστές απαντήσεις · `kahoot-basename`
- **[Κ1.8](../questions/kahoot/kahoot-uptime.md)** Φορτίο απομακρυσμένου server: Kahoot «Command Line» (διάλεξη 1) · ★★☆ · multiple-choice · 53% σωστές απαντήσεις · `kahoot-uptime`
- **[Κ1.9](../questions/kahoot/kahoot-cat-prints-file.md)** Εκτύπωση περιεχομένων αρχείου: Kahoot «Command Line» (διάλεξη 1) · ★★★ · multiple-choice · 29% σωστές απαντήσεις · `kahoot-cat-prints-file`
- **[Κ1.10](../questions/kahoot/kahoot-filepath.md)** Το μονοπάτι ενός αρχείου: Kahoot «Command Line» (διάλεξη 1) · ★★★ · multiple-choice · 20% σωστές απαντήσεις · `kahoot-filepath`

### Ζέσταμα: από τις διαφάνειες (Α1.1–Α1.5)

- **[Α1.1](../questions/slides/slides-lec01-architecture-examples.md)** Παραδείγματα για κάθε επίπεδο ενός υπολογιστικού συστήματος: Διάλεξη 1: Η Γραμμή Εντολών, διαφάνεια 7 · ★☆☆ · short-answer · `slides-lec01-architecture-examples`
- **[Α1.2](../questions/slides/slides-lec01-echo-arguments.md)** Πρόγραμμα και ορίσματα στο /bin/echo: Διάλεξη 1: Η Γραμμή Εντολών, διαφάνεια 15 · ★☆☆ · tooling · `slides-lec01-echo-arguments`
- **[Α1.3](../questions/slides/slides-lec01-try-commands.md)** Τρέξτε μόνοι σας τις εντολές της διάλεξης: Διάλεξη 1: Η Γραμμή Εντολών, διαφάνεια 42 · ★☆☆ · tooling · `slides-lec01-try-commands`
- **[Α1.4](../questions/slides/slides-lec01-why-os.md)** Γιατί χρειαζόμαστε λειτουργικό σύστημα: Διάλεξη 1: Η Γραμμή Εντολών, διαφάνεια 9 · ★☆☆ · short-answer · `slides-lec01-why-os`
- **[Α1.5](../questions/slides/slides-lec01-explore-coreutils.md)** Εξερευνήστε κι άλλα βασικά προγράμματα: Διάλεξη 1: Η Γραμμή Εντολών, διαφάνεια 31 · ★★☆ · tooling · `slides-lec01-explore-coreutils`

### Εργαστήριο (Α1.6–Α1.10)

- **[Α1.6](../questions/labs/lab-lab01-step1-navigation.md)** Πλοήγηση στο σύστημα αρχείων: Εργαστήριο 1, Βήμα 1 · ★☆☆ · tooling · `lab-lab01-step1-navigation`
- **[Α1.7](../questions/labs/lab-lab01-step2-compile-link.md)** Μεταγλώττιση, σύνδεση και εκτέλεση: Εργαστήριο 1, Βήμα 2 · ★☆☆ · tooling · `lab-lab01-step2-compile-link`
- **[Α1.8](../questions/labs/lab-lab01-step3-copy-view.md)** Αντιγραφή, μετονομασία και προβολή αρχείων: Εργαστήριο 1, Βήμα 3 · ★☆☆ · tooling · `lab-lab01-step3-copy-view`
- **[Α1.9](../questions/labs/lab-lab01-step4-permissions.md)** Δικαιώματα προστασίας: Εργαστήριο 1, Βήμα 4 · ★☆☆ · tooling · `lab-lab01-step4-permissions`
- **[Α1.10](../questions/labs/lab-lab01-step5-grep-pipes.md)** Αναζήτηση, ανακατεύθυνση και σωληνώσεις: Εργαστήριο 1, Βήμα 5 · ★★☆ · tooling · `lab-lab01-step5-grep-pipes`

### Εργασίες (Α1.11–Α1.12)

- **[Α1.11](../questions/homework/hw-2023-hw0-bandit.md)** Ξεκινώντας με την γραμμή εντολών (bandit): Εργασία 0 (2023-24), Άσκηση 2 · ★★☆ · tooling · `hw-2023-hw0-bandit`
- **[Α1.12](../questions/homework/hw-2025-hw0-cmdline.md)** Παιχνίδια με Κονσόλα (cmdline): Εργασία 0 (2025-26), Άσκηση 2 · ★★☆ · tooling · `hw-2025-hw0-cmdline`

## [Κεφάλαιο 2: Μνήμη και Μεταβλητές](../chapters/02-memory-variables/)

### Kahoot από το αμφιθέατρο (Κ2.1–Κ2.15)

- **[Κ2.1](../questions/kahoot/kahoot-bit-vs-byte.md)** Bit ή byte;: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★☆☆ · multiple-choice · 93% σωστές απαντήσεις · `kahoot-bit-vs-byte`
- **[Κ2.2](../questions/kahoot/kahoot-int-overflow-sign.md)** Άθροισμα θετικών int: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★☆☆ · multiple-choice · 87% σωστές απαντήσεις · `kahoot-int-overflow-sign`
- **[Κ2.3](../questions/kahoot/kahoot-volatile-memory.md)** Κύρια και δευτερεύουσα μνήμη: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★☆☆ · multiple-choice · 84% σωστές απαντήσεις · `kahoot-volatile-memory`
- **[Κ2.4](../questions/kahoot/kahoot-ip-address-format.md)** Η μορφή μιας IP διεύθυνσης: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★☆☆ · multiple-choice · 82% σωστές απαντήσεις · `kahoot-ip-address-format`
- **[Κ2.5](../questions/kahoot/kahoot-byte-values.md)** Τιμές ενός byte: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★☆☆ · multiple-choice · 78% σωστές απαντήσεις · `kahoot-byte-values`
- **[Κ2.6](../questions/kahoot/kahoot-ariane-uint16.md)** Η ταχύτητα του Ariane 5: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★☆☆ · multiple-choice · 70% σωστές απαντήσεις · `kahoot-ariane-uint16`
- **[Κ2.7](../questions/kahoot/kahoot-unsigned-sum-sign.md)** Άθροισμα θετικών unsigned int: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★☆ · multiple-choice · 63% σωστές απαντήσεις · `kahoot-unsigned-sum-sign`
- **[Κ2.8](../questions/kahoot/kahoot-ip-address-count.md)** Πλήθος διευθύνσεων IPv4: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★☆ · multiple-choice · 57% σωστές απαντήσεις · `kahoot-ip-address-count`
- **[Κ2.9](../questions/kahoot/kahoot-uint64-range.md)** Πόσους αριθμούς χωράει ένας uint64_t: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★☆ · multiple-choice · 57% σωστές απαντήσεις · `kahoot-uint64-range`
- **[Κ2.10](../questions/kahoot/kahoot-ip-octet-size.md)** Πόσος χώρος για ένα κομμάτι IP: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★☆ · multiple-choice · 45% σωστές απαντήσεις · `kahoot-ip-octet-size`
- **[Κ2.11](../questions/kahoot/kahoot-gangnam-views.md)** Ο μετρητής του Gangnam Style: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★☆ · multiple-choice · 41% σωστές απαντήσεις · `kahoot-gangnam-views`
- **[Κ2.12](../questions/kahoot/kahoot-two-pow-64.md)** Πόσο είναι το 2^64: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★★ · multiple-choice · 38% σωστές απαντήσεις · `kahoot-two-pow-64`
- **[Κ2.13](../questions/kahoot/kahoot-int-size.md)** Το μέγεθος του int: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★★ · multiple-choice · 37% σωστές απαντήσεις · `kahoot-int-size`
- **[Κ2.14](../questions/kahoot/kahoot-ascii-next-letter.md)** Ο κωδικός ASCII του 'J': Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★★ · multiple-choice · 33% σωστές απαντήσεις · `kahoot-ascii-next-letter`
- **[Κ2.15](../questions/kahoot/kahoot-signed-char-ff.md)** Το 0xFF σε signed char: Kahoot «Μεταβλητές και Μνήμη», «Μεταβλητές και Συναρτήσεις» (διάλεξη 2) · ★★★ · multiple-choice · 33% σωστές απαντήσεις · `kahoot-signed-char-ff`

### Ζέσταμα: από τις διαφάνειες (Α2.1–Α2.8)

- **[Α2.1](../questions/slides/slides-lec02-ascii-count.md)** Πόσοι χαρακτήρες ASCII υπάρχουν: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 17 · ★☆☆ · short-answer · `slides-lec02-ascii-count`
- **[Α2.2](../questions/slides/slides-lec02-byte-values.md)** Πόσα διαφορετικά bytes υπάρχουν: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 5 · ★☆☆ · short-answer · `slides-lec02-byte-values`
- **[Α2.3](../questions/slides/slides-lec02-hex-digits.md)** Δεκαεξαδικά ψηφία ενός byte: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 10 · ★☆☆ · short-answer · `slides-lec02-hex-digits`
- **[Α2.4](../questions/slides/slides-lec02-int-size.md)** Πόσο μεγάλος είναι ένας int: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 27 · ★☆☆ · short-answer · `slides-lec02-int-size`
- **[Α2.5](../questions/slides/slides-lec02-int32-count.md)** Ακέραιοι με 32 bit: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 18 · ★☆☆ · short-answer · `slides-lec02-int32-count`
- **[Α2.6](../questions/slides/slides-lec02-man.md)** Η εντολή για να μάθουμε για ένα πρόγραμμα: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 16 · ★☆☆ · tooling · `slides-lec02-man`
- **[Α2.7](../questions/slides/slides-lec02-twos-complement.md)** Αρνητικοί αριθμοί σε συμπλήρωμα ως προς 2: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 21 · ★☆☆ · short-answer · `slides-lec02-twos-complement`
- **[Α2.8](../questions/slides/slides-lec02-overflow.md)** Υπερχείλιση ακεραίων: Διάλεξη 2: Μνήμη και Μεταβλητές, διαφάνεια 26 · ★★☆ · debug · `slides-lec02-overflow`

### Εργαστήριο (Α2.9–Α2.11)

- **[Α2.9](../questions/labs/lab-lab00-about.md)** Στοιχεία φοιτητή (Παλιό θέμα): Εργαστήριο 0, Άσκηση 1 · ★☆☆ · programming · `lab-lab00-about`
- **[Α2.10](../questions/labs/lab-lab00-overflow.md)** Υπερχείλιση ακεραίων: Εργαστήριο 0, Άσκηση 2 · ★☆☆ · short-answer · `lab-lab00-overflow`
- **[Α2.11](../questions/labs/lab-lab04-printchar.md)** Εκτύπωση χαρακτήρων: Εργαστήριο 4, Άσκηση 1 · ★☆☆ · programming · `lab-lab04-printchar`

### Θέματα εξετάσεων (Α2.12)

- **[Α2.12](../questions/exams/exam-2023-fall-ex4-q3.md)** Rickroll Τριπλέτες: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #4 (Rick Astley Themed), Θέμα 3 · ★★★ · programming · `exam-2023-fall-ex4-q3`

## [Κεφάλαιο 3: Συναρτήσεις](../chapters/03-functions/)

### Kahoot από το αμφιθέατρο (Κ3.1–Κ3.8)

- **[Κ3.1](../questions/kahoot/kahoot-printf-format-order.md)** Προσδιοριστικά %d με σειρά: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★☆☆ · multiple-choice · 87% σωστές απαντήσεις · `kahoot-printf-format-order`
- **[Κ3.2](../questions/kahoot/kahoot-square-double-return.md)** Τιμή επιστροφής double: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★☆ · multiple-choice · 58% σωστές απαντήσεις · `kahoot-square-double-return`
- **[Κ3.3](../questions/kahoot/kahoot-c-program-functions.md)** Από τι αποτελείται ένα πρόγραμμα C: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★☆ · multiple-choice · 55% σωστές απαντήσεις · `kahoot-c-program-functions`
- **[Κ3.4](../questions/kahoot/kahoot-printf-carriage-return.md)** Η ακολουθία `\r`: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-printf-carriage-return`
- **[Κ3.5](../questions/kahoot/kahoot-printf-char-42.md)** printf με %c και 42: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-printf-char-42`
- **[Κ3.6](../questions/kahoot/kahoot-printf-escapes-backslash-quote.md)** Ακολουθίες διαφυγής για `\\` και `"`: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★☆ · multiple-choice · 43% σωστές απαντήσεις · `kahoot-printf-escapes-backslash-quote`
- **[Κ3.7](../questions/kahoot/kahoot-function-definition-parts.md)** Τα μέρη του ορισμού συνάρτησης: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★★ · multiple-choice · 31% σωστές απαντήσεις · `kahoot-function-definition-parts`
- **[Κ3.8](../questions/kahoot/kahoot-function-return-type.md)** Ο τύπος επιστροφής μιας συνάρτησης: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★★★ · multiple-choice · 28% σωστές απαντήσεις · `kahoot-function-return-type`

### Ζέσταμα: από τις διαφάνειες (Α3.1–Α3.6)

- **[Α3.1](../questions/slides/slides-lec03-function-call.md)** Τιμή μετά από κλήση συνάρτησης: Διάλεξη 3: Συναρτήσεις, διαφάνεια 37 · ★☆☆ · trace · `slides-lec03-function-call`
- **[Α3.2](../questions/slides/slides-lec03-int-size.md)** Πόσα bytes είναι ένας int;: Διάλεξη 3: Συναρτήσεις, διαφάνεια 9 · ★☆☆ · short-answer · `slides-lec03-int-size`
- **[Α3.3](../questions/slides/slides-lec03-power-outage.md)** Διακοπή ρεύματος και μνήμη: Διάλεξη 3 (2025-26): Συναρτήσεις, διαφάνεια 3 · ★☆☆ · multiple-choice · `slides-lec03-power-outage`
- **[Α3.4](../questions/slides/slides-lec03-pyth.md)** Πυθαγόρειο θεώρημα (pyth.c): Διάλεξη 3: Συναρτήσεις, διαφάνεια 41 · ★☆☆ · programming · `slides-lec03-pyth`
- **[Α3.5](../questions/slides/slides-lec03-leibniz-pi.md)** Προσέγγιση του π με τη σειρά Leibniz: Διάλεξη 3: Συναρτήσεις, διαφάνεια 44 · ★★☆ · programming · `slides-lec03-leibniz-pi`
- **[Α3.6](../questions/slides/slides-lec03-overflow.md)** Υπερχείλιση ακεραίων: Διάλεξη 3: Συναρτήσεις, διαφάνεια 8 · ★★☆ · trace · `slides-lec03-overflow`

### Εργαστήριο (Α3.7)

- **[Α3.7](../questions/labs/lab-lab02-pyth.md)** Πυθαγόρειο θεώρημα: Εργαστήριο 2, Άσκηση 2 · ★☆☆ · programming · `lab-lab02-pyth`

### Θέματα εξετάσεων (Α3.8)

- **[Α3.8](../questions/exams/exam-2024-sep-q1.md)** Η συνάρτηση about: Εξέταση Σεπτεμβρίου 2024, Θέμα 1 · ★☆☆ · programming · `exam-2024-sep-q1`

## [Κεφάλαιο 4: Git και Τελεστές](../chapters/04-git-operators/)

### Kahoot από το αμφιθέατρο (Κ4.1–Κ4.9)

- **[Κ4.1](../questions/kahoot/kahoot-git-forgot-commit.md)** Ξέχασα κάτι στο git;: Kahoot «Ροή Ελέγχου #2» (διάλεξη 8) · ★☆☆ · multiple-choice · 95% σωστές απαντήσεις · `kahoot-git-forgot-commit`
- **[Κ4.2](../questions/kahoot/kahoot-git-vs-github.md)** Git και GitHub: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★☆☆ · multiple-choice · 82% σωστές απαντήσεις · `kahoot-git-vs-github`
- **[Κ4.3](../questions/kahoot/kahoot-or-mask-ff.md)** 0xFF | 0x42: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★☆ · multiple-choice · 57% σωστές απαντήσεις · `kahoot-or-mask-ff`
- **[Κ4.4](../questions/kahoot/kahoot-shift-left.md)** 3 << 2: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★☆ · multiple-choice · 55% σωστές απαντήσεις · `kahoot-shift-left`
- **[Κ4.5](../questions/kahoot/kahoot-git-commands.md)** Ποιες είναι εντολές git;: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★★ · multiple-choice · 34% σωστές απαντήσεις · `kahoot-git-commands`
- **[Κ4.6](../questions/kahoot/kahoot-git-order.md)** Η σειρά των εντολών git: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★★ · short-answer · 34% σωστές απαντήσεις · `kahoot-git-order`
- **[Κ4.7](../questions/kahoot/kahoot-or-combine.md)** 0xbeef | 0xcafe0000: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★★ · multiple-choice · 29% σωστές απαντήσεις · `kahoot-or-combine`
- **[Κ4.8](../questions/kahoot/kahoot-and-mask-ff.md)** 0x42 & 0xFF: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★★ · multiple-choice · 18% σωστές απαντήσεις · `kahoot-and-mask-ff`
- **[Κ4.9](../questions/kahoot/kahoot-msb-mask.md)** Απομόνωση του πιο σημαντικού bit: Kahoot «Git και Τελεστές» (διάλεξη 4) · ★★★ · multiple-choice · 14% σωστές απαντήσεις · `kahoot-msb-mask`

### Ζέσταμα: από τις διαφάνειες (Α4.1–Α4.10)

- **[Α4.1](../questions/slides/slides-lec04-cafebeef.md)** Η τιμή του 0xbeef | 0xcafe0000: Διάλεξη 4 (2025-26): Git και Τελεστές, διαφάνεια 30 · ★☆☆ · multiple-choice · `slides-lec04-cafebeef`
- **[Α4.2](../questions/slides/slides-lec04-git-cycle.md)** Ο κύκλος clone, add, commit, push, pull: Διάλεξη 4: Git και Τελεστές, διαφάνειες 9-12 · ★☆☆ · tooling · `slides-lec04-git-cycle`
- **[Α4.3](../questions/slides/slides-lec04-grade-adjustment.md)** Κανόνας αναπροσαρμογής βαθμού ασκήσεων: Διάλεξη 4 (2025-26): Git και Τελεστές, διαφάνεια 8 · ★☆☆ · programming · `slides-lec04-grade-adjustment`
- **[Α4.4](../questions/slides/slides-lec04-grade-program.md)** Υπολογισμός βαθμολογίας πρωτοετών: Διάλεξη 4 (2025-26): Git και Τελεστές, διαφάνεια 8 · ★☆☆ · programming · `slides-lec04-grade-program`
- **[Α4.5](../questions/slides/slides-lec04-max-conditional.md)** Συνάρτηση max με τον τελεστή συνθήκης: Διάλεξη 4: Git και Τελεστές, διαφάνεια 23 · ★☆☆ · programming · `slides-lec04-max-conditional`
- **[Α4.6](../questions/slides/slides-lec04-msb.md)** Απομόνωση του πιο σημαντικού bit: Διάλεξη 4 (2025-26): Git και Τελεστές, διαφάνεια 29 · ★☆☆ · multiple-choice · `slides-lec04-msb`
- **[Α4.7](../questions/slides/slides-lec04-operator-arity.md)** Τι τύπου τελεστές είναι;: Διάλεξη 4: Git και Τελεστές, διαφάνειες 19-22 και 23 · ★☆☆ · short-answer · `slides-lec04-operator-arity`
- **[Α4.8](../questions/slides/slides-lec04-operators-as-functions.md)** Τελεστές ως συναρτήσεις: Διάλεξη 4: Git και Τελεστές, διαφάνειες 15 και 19 · ★☆☆ · short-answer · `slides-lec04-operators-as-functions`
- **[Α4.9](../questions/slides/slides-lec04-precedence.md)** Προτεραιότητα και προσεταιριστικότητα: Διάλεξη 4: Git και Τελεστές, διαφάνεια 31 · ★☆☆ · trace · `slides-lec04-precedence`
- **[Α4.10](../questions/slides/slides-lec04-cast-division.md)** Τι επιστρέφει το (double)3/4;: Διάλεξη 4: Git και Τελεστές, διαφάνεια 24 · ★★☆ · trace · `slides-lec04-cast-division`

### Εργαστήριο (Α4.11)

- **[Α4.11](../questions/labs/lab-lab01-info.md)** Το πρώτο σας repository: Εργαστήριο 1, Άσκηση 1 · ★☆☆ · tooling · `lab-lab01-info`

### Εργασίες (Α4.12)

- **[Α4.12](../questions/homework/hw-2025-hw0-pages.md)** Νέο URL στο GitHub (pages): Εργασία 0 (2025-26), Άσκηση 1 · ★☆☆ · tooling · `hw-2025-hw0-pages`

### Θέματα εξετάσεων (Α4.13)

- **[Α4.13](../questions/exams/exam-2023-fall-ex8-q1.md)** Άρτια Bits: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #8, Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex8-q1`

## [Κεφάλαιο 5: Τελεστές και Εντολές](../chapters/05-operators-statements/)

### Kahoot από το αμφιθέατρο (Κ5.1–Κ5.3)

- **[Κ5.1](../questions/kahoot/kahoot-cast-truncation.md)** Μετατροπή double σε int: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★☆☆ · multiple-choice · 86% σωστές απαντήσεις · `kahoot-cast-truncation`
- **[Κ5.2](../questions/kahoot/kahoot-num-divisible-3-31.md)** Ποιος αριθμός ικανοποιεί τη συνθήκη: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★★☆ · multiple-choice · 58% σωστές απαντήσεις · `kahoot-num-divisible-3-31`
- **[Κ5.3](../questions/kahoot/kahoot-post-pre-increment.md)** x++ και ++y: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-post-pre-increment`

### Ζέσταμα: από τις διαφάνειες (Α5.1–Α5.7)

- **[Α5.1](../questions/slides/slides-lec05-bitwise-or-hex.md)** Η τιμή της 0xbeef | 0xcafe0000: Διάλεξη 5: Τελεστές και Εντολές, διαφάνεια 12 · ★☆☆ · multiple-choice · `slides-lec05-bitwise-or-hex`
- **[Α5.2](../questions/slides/slides-lec05-cast-division.md)** Cast και διαίρεση: (double)3/4: Διάλεξη 5: Τελεστές και Εντολές, διαφάνεια 14 · ★☆☆ · trace · `slides-lec05-cast-division`
- **[Α5.3](../questions/slides/slides-lec05-msb.md)** Απομόνωση του πιο σημαντικού bit: Διάλεξη 5: Τελεστές και Εντολές, διαφάνεια 11 · ★☆☆ · multiple-choice · `slides-lec05-msb`
- **[Α5.4](../questions/slides/slides-lec05-operator-arity.md)** Τι τύπου τελεστές είναι;: Διάλεξη 5: Τελεστές και Εντολές, διαφάνειες 7-10, 13 · ★☆☆ · short-answer · `slides-lec05-operator-arity`
- **[Α5.5](../questions/slides/slides-lec05-operator-as-function.md)** Οι αριθμητικοί τελεστές ως συναρτήσεις: Διάλεξη 5: Τελεστές και Εντολές, διαφάνεια 7 · ★☆☆ · short-answer · `slides-lec05-operator-as-function`
- **[Α5.6](../questions/slides/slides-lec05-precedence.md)** Προτεραιότητα και προσεταιριστικότητα: Διάλεξη 5: Τελεστές και Εντολές, διαφάνεια 21 · ★☆☆ · trace · `slides-lec05-precedence`
- **[Α5.7](../questions/slides/slides-lec05-ternary-max.md)** Συνάρτηση max με τον τελεστή συνθήκης: Διάλεξη 5: Τελεστές και Εντολές, διαφάνεια 13 · ★☆☆ · programming · `slides-lec05-ternary-max`

### Εργαστήριο (Α5.8)

- **[Α5.8](../questions/labs/lab-lab03-birthdate.md)** Υπολογισμός ημέρας μίας δεδομένης ημερομηνίας: Εργαστήριο 3, Άσκηση 3 · ★☆☆ · programming · `lab-lab03-birthdate`

### Θέματα εξετάσεων (Α5.9–Α5.12)

- **[Α5.9](../questions/exams/exam-2025-jan-q1.md)** Mystery: Εξέταση Ιανουαρίου 2025, Θέμα 1 · ★☆☆ · trace · `exam-2025-jan-q1`
- **[Α5.10](../questions/exams/exam-2026-jan-q1.md)** Mystery: Εξέταση Ιανουαρίου 2026, Θέμα 1 · ★☆☆ · trace · `exam-2026-jan-q1`
- **[Α5.11](../questions/exams/exam-2026-jun-q1.md)** Η συνάρτηση mystery: Εξέταση Ιουνίου 2026, Θέμα 1 · ★☆☆ · trace · `exam-2026-jun-q1`
- **[Α5.12](../questions/exams/exam-2026-midterm-ex5-q1.md)** Mystery (|| και &&): Πρόοδος Δεκεμβρίου 2026, Σειρά 5, Θέμα 1 · ★★☆ · trace · `exam-2026-midterm-ex5-q1`

## [Κεφάλαιο 6: Εντολές και Ροή Ελέγχου](../chapters/06-control-flow/)

### Kahoot από το αμφιθέατρο (Κ6.1–Κ6.9)

- **[Κ6.1](../questions/kahoot/kahoot-if-else-trace.md)** Απλό if-else: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★☆☆ · multiple-choice · 91% σωστές απαντήσεις · `kahoot-if-else-trace`
- **[Κ6.2](../questions/kahoot/kahoot-while-vs-do-while.md)** while και do-while: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★☆☆ · multiple-choice · 85% σωστές απαντήσεις · `kahoot-while-vs-do-while`
- **[Κ6.3](../questions/kahoot/kahoot-for-empty-init.md)** Η σύνταξη του for: Kahoot «Πίνακες» (διάλεξη 10) · ★★☆ · multiple-choice · 59% σωστές απαντήσεις · `kahoot-for-empty-init`
- **[Κ6.4](../questions/kahoot/kahoot-for-step-two.md)** Επαναλήψεις με βήμα 2: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★★☆ · multiple-choice · 57% σωστές απαντήσεις · `kahoot-for-step-two`
- **[Κ6.5](../questions/kahoot/kahoot-for-missing-increment.md)** Ένα for χωρίς βήμα: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★★☆ · multiple-choice · 56% σωστές απαντήσεις · `kahoot-for-missing-increment`
- **[Κ6.6](../questions/kahoot/kahoot-if-without-parens.md)** if χωρίς παρενθέσεις: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★★☆ · multiple-choice · 42% σωστές απαντήσεις · `kahoot-if-without-parens`
- **[Κ6.7](../questions/kahoot/kahoot-while-as-for.md)** while γραμμένο ως for: Kahoot «Τελεστές, Εντολές και Ροή Ελέγχου» (διάλεξη 6) · ★★★ · multiple-choice · 24% σωστές απαντήσεις · `kahoot-while-as-for`
- **[Κ6.8](../questions/kahoot/kahoot-for-n-times-trap.md)** Πόσες φορές εκτελείται ένα for μέχρι N: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7), δύο εκδοχές · ★★★ · multiple-choice · 23% σωστές απαντήσεις · `kahoot-for-n-times-trap`
- **[Κ6.9](../questions/kahoot/kahoot-while-not-42.md)** while(!42): Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★★★ · multiple-choice · 17% σωστές απαντήσεις · `kahoot-while-not-42`

### Ζέσταμα: από τις διαφάνειες (Α6.1–Α6.9)

- **[Α6.1](../questions/slides/slides-lec06-do-while.md)** Τι τυπώνει η do-while: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 26 · ★☆☆ · trace · `slides-lec06-do-while`
- **[Α6.2](../questions/slides/slides-lec06-expression-statements.md)** Τιμές μετά από εντολές έκφρασης: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 7 · ★☆☆ · trace · `slides-lec06-expression-statements`
- **[Α6.3](../questions/slides/slides-lec06-for-count.md)** Πόσες φορές εκτελείται μια for: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 24 · ★☆☆ · short-answer · `slides-lec06-for-count`
- **[Α6.4](../questions/slides/slides-lec06-for-empty.md)** Ο βρόχος for (;;): Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 23 · ★☆☆ · short-answer · `slides-lec06-for-empty`
- **[Α6.5](../questions/slides/slides-lec06-if-else-max.md)** Μέγιστο με if-else και εναλλακτικές: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 13 · ★☆☆ · short-answer · `slides-lec06-if-else-max`
- **[Α6.6](../questions/slides/slides-lec06-while-forever.md)** Ο βρόχος while (1): Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 20 · ★☆☆ · short-answer · `slides-lec06-while-forever`
- **[Α6.7](../questions/slides/slides-lec06-while-sum.md)** Άθροισμα με while: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 19 · ★☆☆ · trace · `slides-lec06-while-sum`
- **[Α6.8](../questions/slides/slides-lec06-dangling-else.md)** Το πρόβλημα του dangling else: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 15 · ★★☆ · trace · `slides-lec06-dangling-else`
- **[Α6.9](../questions/slides/slides-lec06-while-semicolon.md)** Το ερωτηματικό μετά το while: Διάλεξη 6: Εντολές και Ροή Ελέγχου, διαφάνεια 21 · ★★☆ · trace · `slides-lec06-while-semicolon`

### Εργαστήριο (Α6.10–Α6.13)

- **[Α6.10](../questions/labs/lab-lab03-limit.md)** Αποσφαλμάτωση αθροίσματος με όριο: Εργαστήριο 3, Άσκηση 4 · ★☆☆ · debug · `lab-lab03-limit`
- **[Α6.11](../questions/labs/lab-lab04-pyramid.md)** Κατασκευή πυραμίδας: Εργαστήριο 4, Άσκηση 2 · ★☆☆ · programming · `lab-lab04-pyramid`
- **[Α6.12](../questions/labs/lab-lab03-root.md)** Υπολογισμός ριζών τριωνύμου: Εργαστήριο 3, Άσκηση 2 · ★★☆ · programming · `lab-lab03-root`
- **[Α6.13](../questions/labs/lab-lab03-seq.md)** Υπολογισμός αθροίσματος σειράς: Εργαστήριο 3, Άσκηση 1 · ★★☆ · programming · `lab-lab03-seq`

### Εργασίες (Α6.14–Α6.15)

- **[Α6.14](../questions/homework/hw-2023-hw0-collatz.md)** Η εικασία Collatz: Εργασία 0 (2023-24), Άσκηση 3 · ★★☆ · programming · `hw-2023-hw0-collatz`
- **[Α6.15](../questions/homework/hw-2025-hw0-aliquot.md)** Οι Ακολουθίες Aliquot: Εργασία 0 (2025-26), Άσκηση 3 · ★★☆ · programming · `hw-2025-hw0-aliquot`

### Θέματα εξετάσεων (Α6.16–Α6.29)

- **[Α6.16](../questions/exams/exam-2023-fall-ex6-q1.md)** Μέγιστος Κοινός Διαιρέτης: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #6 (Crypto Themed), Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex6-q1`
- **[Α6.17](../questions/exams/exam-2024-dec-q1.md)** Προσεγγίζοντας το π: Κατατακτήριες Δεκεμβρίου 2024, Θέμα 1 · ★☆☆ · programming · `exam-2024-dec-q1`
- **[Α6.18](../questions/exams/exam-2025-dec-q1.md)** Μια Μονάδα την Φορά - leibniz: Κατατακτήριες Δεκεμβρίου 2025, Θέμα 1 · ★☆☆ · programming · `exam-2025-dec-q1`
- **[Α6.19](../questions/exams/exam-2025-sep-q1.md)** Mystery: Εξέταση Σεπτεμβρίου 2025, Θέμα 1 · ★☆☆ · trace · `exam-2025-sep-q1`
- **[Α6.20](../questions/exams/exam-2026-midterm-ex1-q1.md)** Mystery (switch): Πρόοδος Δεκεμβρίου 2026, Σειρά 1, Θέμα 1 · ★☆☆ · trace · `exam-2026-midterm-ex1-q1`
- **[Α6.21](../questions/exams/exam-2026-midterm-ex1-q2.md)** Δυαδική αναπαράσταση: Πρόοδος Δεκεμβρίου 2026, Σειρά 1, Θέμα 2 · ★☆☆ · programming · `exam-2026-midterm-ex1-q2`
- **[Α6.22](../questions/exams/exam-2026-midterm-ex3-q2.md)** Πρώτοι αριθμοί: Πρόοδος Δεκεμβρίου 2026, Σειρά 3, Θέμα 2 · ★☆☆ · programming · `exam-2026-midterm-ex3-q2`
- **[Α6.23](../questions/exams/exam-2026-sep-q1.md)** Mystery: Εξέταση Σεπτεμβρίου 2026, Θέμα 1 · ★☆☆ · trace · `exam-2026-sep-q1`
- **[Α6.24](../questions/exams/exam-2023-dec-q1.md)** Κάντο όπως ο Βιετά: Κατατακτήριες Δεκεμβρίου 2023, Θέμα 1 · ★★☆ · programming · `exam-2023-dec-q1`
- **[Α6.25](../questions/exams/exam-2023-fall-ex10-q2.md)** Ασημένιο Κλάσμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #10, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex10-q2`
- **[Α6.26](../questions/exams/exam-2023-fall-ex13-q1.md)** Κάντο όπως ο Βιετά: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #13, Θέμα 1 · ★★☆ · programming · `exam-2023-fall-ex13-q1`
- **[Α6.27](../questions/exams/exam-2023-fall-ex15-q2.md)** Τυπώνοντας τον Πίνακα ASCII: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #15, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex15-q2`
- **[Α6.28](../questions/exams/exam-2023-fall-ex9-q2.md)** Πετυχαίνοντας τον Στόχο: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #9, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex9-q2`
- **[Α6.29](../questions/exams/exam-2026-jan-q3.md)** Εύρεση Πρώτων Παραγόντων - factor: Εξέταση Ιανουαρίου 2026, Θέμα 3 · ★★☆ · programming · `exam-2026-jan-q3`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α6.30–Α6.39)

- **[Α6.30](../questions/interview/interview-06-control-digit-count.md)** Πλήθος ψηφίων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-control-digit-count`
- **[Α6.31](../questions/interview/interview-06-control-digit-sum.md)** Άθροισμα ψηφίων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-control-digit-sum`
- **[Α6.32](../questions/interview/interview-06-control-gcd-lcm.md)** ΜΚΔ και ΕΚΠ: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-control-gcd-lcm`
- **[Α6.33](../questions/interview/interview-06-control-is-prime.md)** Πρώτος αριθμός: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-control-is-prime`
- **[Α6.34](../questions/interview/interview-06-control-palindrome-number.md)** Παλίνδρομος αριθμός: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-control-palindrome-number`
- **[Α6.35](../questions/interview/interview-06-control-times-table.md)** Προπαίδεια σε στήλες: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-control-times-table`
- **[Α6.36](../questions/interview/interview-06-functions-fib-iterative.md)** Αριθμοί Fibonacci: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-functions-fib-iterative`
- **[Α6.37](../questions/interview/interview-06-operators-bit-set.md)** Πλήθος bits που είναι 1: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-operators-bit-set`
- **[Α6.38](../questions/interview/interview-06-operators-even-parity.md)** Άρτια ισοτιμία bits: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-operators-even-parity`
- **[Α6.39](../questions/interview/interview-06-operators-msb-pos.md)** Θέση του υψηλότερου bit: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-06-operators-msb-pos`

## [Κεφάλαιο 7: Επίλυση Προβλημάτων](../chapters/07-problem-solving/)

### Kahoot από το αμφιθέατρο (Κ7.1–Κ7.5)

- **[Κ7.1](../questions/kahoot/kahoot-comments-good-practice.md)** Αξίζει να σχολιάζω τον κώδικα;: Kahoot «Τύπωμα και Συναρτήσεις» (διάλεξη 3) · ★☆☆ · multiple-choice · 91% σωστές απαντήσεις · `kahoot-comments-good-practice`
- **[Κ7.2](../questions/kahoot/kahoot-readme-markdown.md)** Η γλώσσα του README.md: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★☆☆ · multiple-choice · 84% σωστές απαντήσεις · `kahoot-readme-markdown`
- **[Κ7.3](../questions/kahoot/kahoot-homework-comments.md)** Εργασία χωρίς σχόλια: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★☆☆ · multiple-choice · 71% σωστές απαντήσεις · `kahoot-homework-comments`
- **[Κ7.4](../questions/kahoot/kahoot-good-comment.md)** Καλό σχόλιο;: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★★☆ · multiple-choice · 61% σωστές απαντήσεις · `kahoot-good-comment`
- **[Κ7.5](../questions/kahoot/kahoot-comment-syntax.md)** Πώς γράφουμε σχόλια: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★★☆ · multiple-choice · 46% σωστές απαντήσεις · `kahoot-comment-syntax`

### Ζέσταμα: από τις διαφάνειες (Α7.1–Α7.2)

- **[Α7.1](../questions/slides/slides-lec07-even-descending.md)** Τριψήφιοι άρτιοι σε φθίνουσα σειρά: Διάλεξη 7: Επίλυση Προβλημάτων, διαφάνεια 12 · ★☆☆ · programming · `slides-lec07-even-descending`
- **[Α7.2](../questions/slides/slides-lec07-odd-multiples-of-7.md)** Γινόμενο τριψήφιων περιττών πολλαπλασίων του 7: Διάλεξη 7: Επίλυση Προβλημάτων, διαφάνεια 14 · ★★☆ · programming · `slides-lec07-odd-multiples-of-7`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α7.3)

- **[Α7.3](../questions/interview/interview-07-control-perfect-numbers.md)** Τέλειοι αριθμοί: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-07-control-perfect-numbers`

## [Κεφάλαιο 8: Ροή Ελέγχου #2](../chapters/08-control-flow-2/)

### Kahoot από το αμφιθέατρο (Κ8.1–Κ8.5)

- **[Κ8.1](../questions/kahoot/kahoot-goto-in-exam.md)** goto στο διαγώνισμα: Kahoot «Ροή Ελέγχου #2» (διάλεξη 8) · ★☆☆ · multiple-choice · 97% σωστές απαντήσεις · `kahoot-goto-in-exam`
- **[Κ8.2](../questions/kahoot/kahoot-break-only-way.md)** Μόνο με break σταματά ένας βρόχος;: Kahoot «Ροή Ελέγχου #2» (διάλεξη 8) · ★☆☆ · multiple-choice · 94% σωστές απαντήσεις · `kahoot-break-only-way`
- **[Κ8.3](../questions/kahoot/kahoot-switch-if-else-equivalence.md)** switch και if-else: Kahoot «Ροή Ελέγχου #2» (διάλεξη 8) · ★★☆ · multiple-choice · 46% σωστές απαντήσεις · `kahoot-switch-if-else-equivalence`
- **[Κ8.4](../questions/kahoot/kahoot-for-break-overflow.md)** for χωρίς συνθήκη με break: Kahoot «Ροή Ελέγχου #2» (διάλεξη 8) · ★★★ · multiple-choice · 36% σωστές απαντήσεις · `kahoot-for-break-overflow`
- **[Κ8.5](../questions/kahoot/kahoot-while-predecrement-overflow.md)** while(--i) με i = 0: Kahoot «Επίλυση Προβλημάτων» (διάλεξη 7) · ★★★ · multiple-choice · 17% σωστές απαντήσεις · `kahoot-while-predecrement-overflow`

### Ζέσταμα: από τις διαφάνειες (Α8.1–Α8.6)

- **[Α8.1](../questions/slides/slides-lec08-digit-names.md)** Το αγγλικό όνομα κάθε ψηφίου: Διάλεξη 8: Ροή Ελέγχου #2, διαφάνεια 13 · ★☆☆ · programming · `slides-lec08-digit-names`
- **[Α8.2](../questions/slides/slides-lec08-print-all-issue.md)** Υπάρχει θέμα με αυτή την υλοποίηση;: Διάλεξη 8: Ροή Ελέγχου #2, διαφάνεια 7 · ★☆☆ · debug · `slides-lec08-print-all-issue`
- **[Α8.3](../questions/slides/slides-lec08-product-multiples-of-7.md)** Γινόμενο τριψήφιων περιττών πολλαπλασίων του 7: Διάλεξη 8: Ροή Ελέγχου #2, διαφάνεια 5 · ★☆☆ · programming · `slides-lec08-product-multiples-of-7`
- **[Α8.4](../questions/slides/slides-lec08-product-overflow.md)** Αρνητικό γινόμενο σε βρόχο: Διάλεξη 8: Ροή Ελέγχου #2, διαφάνεια 2 · ★☆☆ · debug · `slides-lec08-product-overflow`
- **[Α8.5](../questions/slides/slides-lec08-season.md)** Η εποχή κάθε μήνα: Διάλεξη 8: Ροή Ελέγχου #2, διαφάνεια 17 · ★☆☆ · programming · `slides-lec08-season`
- **[Α8.6](../questions/slides/slides-lec08-smallest-three-digit.md)** Ο μικρότερος τριψήφιος πολλαπλάσιο του 2 και του 5 αλλά όχι του 4: Διάλεξη 8: Ροή Ελέγχου #2, διαφάνεια 6 · ★☆☆ · programming · `slides-lec08-smallest-three-digit`

### Εργασίες (Α8.7)

- **[Α8.7](../questions/homework/hw-2023-hw1-newton.md)** Η Μέθοδος Newton-Raphson: Εργασία 1 (2023-24), Άσκηση 1 · ★★☆ · programming · `hw-2023-hw1-newton`

## [Κεφάλαιο 9: Δεδομένα Εισόδου](../chapters/09-input/)

### Kahoot από το αμφιθέατρο (Κ9.1–Κ9.9)

- **[Κ9.1](../questions/kahoot/kahoot-float-equality.md)** Σύγκριση float με ==: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★☆☆ · multiple-choice · 94% σωστές απαντήσεις · `kahoot-float-equality`
- **[Κ9.2](../questions/kahoot/kahoot-eof-key.md)** Πώς στέλνω EOF: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★☆☆ · multiple-choice · 90% σωστές απαντήσεις · `kahoot-eof-key`
- **[Κ9.3](../questions/kahoot/kahoot-input-buffering.md)** Φτάνουν αμέσως τα δεδομένα;: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★☆☆ · multiple-choice · 82% σωστές απαντήσεις · `kahoot-input-buffering`
- **[Κ9.4](../questions/kahoot/kahoot-eof-value.md)** Η τιμή του EOF: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★☆☆ · multiple-choice · 79% σωστές απαντήσεις · `kahoot-eof-value`
- **[Κ9.5](../questions/kahoot/kahoot-getchar-return-type.md)** Ο τύπος επιστροφής της getchar: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) και «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★☆☆ · multiple-choice · 66% σωστές απαντήσεις · `kahoot-getchar-return-type`
- **[Κ9.6](../questions/kahoot/kahoot-scanf-int-syntax.md)** Διάβασμα ακεραίου με scanf: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★★☆ · multiple-choice · 53% σωστές απαντήσεις · `kahoot-scanf-int-syntax`
- **[Κ9.7](../questions/kahoot/kahoot-charcount-eof.md)** Μετρητής χαρακτήρων μέχρι την αλλαγή γραμμής: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★★★ · multiple-choice · 31% σωστές απαντήσεις · `kahoot-charcount-eof`
- **[Κ9.8](../questions/kahoot/kahoot-getchar-257-values.md)** Πόσες τιμές επιστρέφει η getchar: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★★★ · multiple-choice · 18% σωστές απαντήσεις · `kahoot-getchar-257-values`
- **[Κ9.9](../questions/kahoot/kahoot-scanf-return-partial.md)** Τιμή επιστροφής της scanf με λάθος είσοδο: Kahoot «Δεδομένα Εισόδου» (διάλεξη 9) · ★★★ · multiple-choice · 11% σωστές απαντήσεις · `kahoot-scanf-return-partial`

### Ζέσταμα: από τις διαφάνειες (Α9.1–Α9.10)

- **[Α9.1](../questions/slides/slides-lec09-charcount.md)** Μετρητής χαρακτήρων με getchar: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 21 · ★☆☆ · trace · `slides-lec09-charcount`
- **[Α9.2](../questions/slides/slides-lec09-scanf-square.md)** Τι κάνει το πρόγραμμα με τη scanf;: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 32 · ★☆☆ · trace · `slides-lec09-scanf-square`
- **[Α9.3](../questions/slides/slides-lec09-scanf-two.md)** scanf με πολλά ορίσματα: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 38–39 · ★☆☆ · trace · `slides-lec09-scanf-two`
- **[Α9.4](../questions/slides/slides-lec09-addnums.md)** Άθροισμα δύο αριθμών από την πρότυπη είσοδο: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 26–27 · ★★☆ · programming · `slides-lec09-addnums`
- **[Α9.5](../questions/slides/slides-lec09-cat-char.md)** Μια cat με char: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 24 · ★★☆ · debug · `slides-lec09-cat-char`
- **[Α9.6](../questions/slides/slides-lec09-float-equality.md)** OK ή Not OK;: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 4 · ★★☆ · trace · `slides-lec09-float-equality`
- **[Α9.7](../questions/slides/slides-lec09-getinteger.md)** Η συνάρτηση getinteger: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 27, 40 · ★★☆ · trace · `slides-lec09-getinteger`
- **[Α9.8](../questions/slides/slides-lec09-letter-frequencies.md)** Μέτρηση γραμμάτων στην είσοδο: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 41 · ★★☆ · trace · `slides-lec09-letter-frequencies`
- **[Α9.9](../questions/slides/slides-lec09-scanf-no-ampersand.md)** scanf χωρίς &: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 34 · ★★☆ · short-answer · `slides-lec09-scanf-no-ampersand`
- **[Α9.10](../questions/slides/slides-lec09-scanf-return.md)** Είναι σωστό αυτό το πρόγραμμα;: Διάλεξη 9: Δεδομένα Εισόδου, διαφάνεια 35–37 · ★★☆ · debug · `slides-lec09-scanf-return`

### Εργαστήριο (Α9.11–Α9.14)

- **[Α9.11](../questions/labs/lab-lab02-calc.md)** Ένα απλό κομπιουτεράκι: Εργαστήριο 2, Άσκηση 1 · ★☆☆ · programming · `lab-lab02-calc`
- **[Α9.12](../questions/labs/lab-lab02-readint.md)** Διάβασμα ακεραίου με scanf: Εργαστήριο 2, Βήμα 3 · ★☆☆ · short-answer · `lab-lab02-readint`
- **[Α9.13](../questions/labs/lab-lab04-lowercase.md)** Τροποποίηση κειμένου: Εργαστήριο 4, Άσκηση 3 · ★☆☆ · programming · `lab-lab04-lowercase`
- **[Α9.14](../questions/labs/lab-lab04-encode-decode.md)** Κωδικοποίηση και αποκωδικοποίηση κειμένου: Εργαστήριο 4, Άσκηση 4 · ★★☆ · programming · `lab-lab04-encode-decode`

### Εργασίες (Α9.15–Α9.17)

- **[Α9.15](../questions/homework/hw-2023-hw2-coop.md)** Συνεργασία (Prisoner's Dilemma): Εργασία 2 (2023-24), Άσκηση 3 · ★★☆ · programming · `hw-2023-hw2-coop`
- **[Α9.16](../questions/homework/hw-2024-hw0-trolley.md)** Το Πρόβλημα του Τρόλεϊ (trolley): Εργασία 0 (2024-25), Άσκηση 3 · ★★☆ · programming · `hw-2024-hw0-trolley`
- **[Α9.17](../questions/homework/hw-2025-hw1-soundwave.md)** Επεξεργασία Ήχου (soundwave): Εργασία 1 (2025-26), Άσκηση 1 · ★★★ · programming · `hw-2025-hw1-soundwave`

### Θέματα εξετάσεων (Α9.18–Α9.38)

- **[Α9.18](../questions/exams/exam-2023-fall-ex0-q1.md)** Ραβασάκι: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #0 (Valentine's Themed), Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex0-q1`
- **[Α9.19](../questions/exams/exam-2023-fall-ex1-q1.md)** Δεκαεξαδικοί: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #1 (Coreutils Themed), Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex1-q1`
- **[Α9.20](../questions/exams/exam-2023-fall-ex12-q1.md)** Γραμμή και Γράμμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #12, Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex12-q1`
- **[Α9.21](../questions/exams/exam-2023-fall-ex14-q1.md)** Ορεκτικό: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #14, Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex14-q1`
- **[Α9.22](../questions/exams/exam-2023-fall-ex15-q1.md)** Πλαγιαστά Γράμματα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #15, Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex15-q1`
- **[Α9.23](../questions/exams/exam-2023-fall-ex6-q2.md)** Μήνυμα από τον Καίσαρα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #6 (Crypto Themed), Θέμα 2 · ★☆☆ · programming · `exam-2023-fall-ex6-q2`
- **[Α9.24](../questions/exams/exam-2023-fall-ex7-q1.md)** Ανάβεις Φωτιές: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #7 (Star Wars Themed), Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex7-q1`
- **[Α9.25](../questions/exams/exam-2024-jul-q1.md)** ASCII Encoding: Εξέταση Ιουλίου 2024, Θέμα 1 · ★☆☆ · programming · `exam-2024-jul-q1`
- **[Α9.26](../questions/exams/exam-2026-midterm-ex2-q2.md)** Αποχρώσεις του γκρι: Πρόοδος Δεκεμβρίου 2026, Σειρά 2, Θέμα 2 · ★☆☆ · programming · `exam-2026-midterm-ex2-q2`
- **[Α9.27](../questions/exams/exam-2026-midterm-ex4-q2.md)** Το φωτεινότερο σημείο: Πρόοδος Δεκεμβρίου 2026, Σειρά 4, Θέμα 2 · ★☆☆ · programming · `exam-2026-midterm-ex4-q2`
- **[Α9.28](../questions/exams/exam-2026-midterm-ex6-q2.md)** Φωτεινά εικονοστοιχεία: Πρόοδος Δεκεμβρίου 2026, Σειρά 6, Θέμα 2 · ★☆☆ · programming · `exam-2026-midterm-ex6-q2`
- **[Α9.29](../questions/exams/exam-2026-midterm-ex8-q2.md)** Φωτεινότητα ανά γραμμή: Πρόοδος Δεκεμβρίου 2026, Σειρά 8, Θέμα 2 · ★☆☆ · programming · `exam-2026-midterm-ex8-q2`
- **[Α9.30](../questions/exams/exam-2023-fall-ex10-q1.md)** Αφαίρεση Μη Λατινικών Χαρακτήρων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #10, Θέμα 1 · ★★☆ · programming · `exam-2023-fall-ex10-q1`
- **[Α9.31](../questions/exams/exam-2023-fall-ex11-q1.md)** Αναζητώντας τον Blinky: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #11, Θέμα 1 · ★★☆ · programming · `exam-2023-fall-ex11-q1`
- **[Α9.32](../questions/exams/exam-2023-fall-ex2-q1.md)** Pikaκίστικα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #2 (Pokémon Themed), Θέμα 1 · ★★☆ · programming · `exam-2023-fall-ex2-q1`
- **[Α9.33](../questions/exams/exam-2023-fall-ex3-q1.md)** Προσθήκη Νιφάδων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #3 (Frozen Themed), Θέμα 1 · ★★☆ · programming · `exam-2023-fall-ex3-q1`
- **[Α9.34](../questions/exams/exam-2023-fall-ex8-q2.md)** Αποκωδικοποίηση: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #8, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex8-q2`
- **[Α9.35](../questions/exams/exam-2024-sep-q4.md)** Μετρητής λέξεων: Εξέταση Σεπτεμβρίου 2024, Θέμα 4 · ★★☆ · programming · `exam-2024-sep-q4`
- **[Α9.36](../questions/exams/exam-2026-midterm-ex3-q1.md)** Η scanf όταν αποτυγχάνει: Πρόοδος Δεκεμβρίου 2026, Σειρά 3, Θέμα 1 · ★★☆ · trace · `exam-2026-midterm-ex3-q1`
- **[Α9.37](../questions/exams/exam-2026-midterm-ex7-q3.md)** Αφαίρεση σχολίων: Πρόοδος Δεκεμβρίου 2026, Σειρά 7, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex7-q3`
- **[Α9.38](../questions/exams/exam-2026-midterm-ex8-q3.md)** Αρίθμηση γραμμών: Πρόοδος Δεκεμβρίου 2026, Σειρά 8, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex8-q3`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α9.39)

- **[Α9.39](../questions/interview/interview-09-io-capitalize.md)** Μετατροπή σε κεφαλαία: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-09-io-capitalize`

## [Κεφάλαιο 10: Πίνακες](../chapters/10-arrays/)

### Kahoot από το αμφιθέατρο (Κ10.1–Κ10.10)

- **[Κ10.1](../questions/kahoot/kahoot-out-of-bounds.md)** Πρόσβαση εκτός ορίων: Kahoot «Πίνακες» (διάλεξη 10) · ★☆☆ · multiple-choice · 85% σωστές απαντήσεις · `kahoot-out-of-bounds`
- **[Κ10.2](../questions/kahoot/kahoot-array-assignment.md)** Αντιγραφή πίνακα με ανάθεση: Kahoot «Πίνακες» (διάλεξη 10) · ★☆☆ · multiple-choice · 84% σωστές απαντήσεις · `kahoot-array-assignment`
- **[Κ10.3](../questions/kahoot/kahoot-first-index.md)** Ο δείκτης του πρώτου στοιχείου: Kahoot «Πίνακες» (διάλεξη 10) · ★☆☆ · multiple-choice · 82% σωστές απαντήσεις · `kahoot-first-index`
- **[Κ10.4](../questions/kahoot/kahoot-last-element.md)** Το τελευταίο στοιχείο πίνακα: Kahoot «Πίνακες» (διάλεξη 10) · ★☆☆ · multiple-choice · 81% σωστές απαντήσεις · `kahoot-last-element`
- **[Κ10.5](../questions/kahoot/kahoot-excess-initializers.md)** Αρχικοποίηση με περισσότερες τιμές: Kahoot «Πίνακες» (διάλεξη 10) · ★☆☆ · multiple-choice · 71% σωστές απαντήσεις · `kahoot-excess-initializers`
- **[Κ10.6](../questions/kahoot/kahoot-nested-index.md)** Δείκτης μέσα σε δείκτη: Kahoot «Πίνακες» (διάλεξη 10) · ★★☆ · multiple-choice · 69% σωστές απαντήσεις · `kahoot-nested-index`
- **[Κ10.7](../questions/kahoot/kahoot-int-array-bytes.md)** Μέγεθος πίνακα int: Kahoot «Πίνακες» (διάλεξη 10) · ★★☆ · multiple-choice · 49% σωστές απαντήσεις · `kahoot-int-array-bytes`
- **[Κ10.8](../questions/kahoot/kahoot-int-array-address.md)** Διεύθυνση στοιχείου πίνακα int: Kahoot «Πίνακες» (διάλεξη 10) · ★★☆ · multiple-choice · 47% σωστές απαντήσεις · `kahoot-int-array-address`
- **[Κ10.9](../questions/kahoot/kahoot-string-char-index.md)** Χαρακτήρας σε συμβολοσειρά: Kahoot «Πίνακες» (διάλεξη 10) · ★★★ · multiple-choice · 27% σωστές απαντήσεις · `kahoot-string-char-index`
- **[Κ10.10](../questions/kahoot/kahoot-char-array-address.md)** Διεύθυνση στοιχείου πίνακα char: Kahoot «Πίνακες» (διάλεξη 10) · ★★★ · multiple-choice · 19% σωστές απαντήσεις · `kahoot-char-array-address`

### Ζέσταμα: από τις διαφάνειες (Α10.1–Α10.14)

- **[Α10.1](../questions/slides/slides-lec10-addnums.md)** Πρόσθεση δύο αριθμών από την είσοδο: Διάλεξη 10, διαφάνεια 5 · ★☆☆ · programming · `slides-lec10-addnums`
- **[Α10.2](../questions/slides/slides-lec10-array-assign.md)** Ανάθεση πίνακα σε πίνακα: Διάλεξη 10, διαφάνεια 42 · ★☆☆ · short-answer · `slides-lec10-array-assign`
- **[Α10.3](../questions/slides/slides-lec10-array-memory.md)** Ποιος πίνακας πιάνει περισσότερη μνήμη;: Διάλεξη 10, διαφάνεια 40 · ★☆☆ · short-answer · `slides-lec10-array-memory`
- **[Α10.4](../questions/slides/slides-lec10-average.md)** Μέσος όρος πίνακα: Διάλεξη 10, διαφάνειες 45-46 · ★☆☆ · programming · `slides-lec10-average`
- **[Α10.5](../questions/slides/slides-lec10-find.md)** Αναζήτηση στοιχείου σε πίνακα: Διάλεξη 10, διαφάνειες 47-48 · ★☆☆ · programming · `slides-lec10-find`
- **[Α10.6](../questions/slides/slides-lec10-find-max.md)** Το μεγαλύτερο αρκουδάκι: Διάλεξη 10, διαφάνειες 21-26 και 37 · ★☆☆ · programming · `slides-lec10-find-max`
- **[Α10.7](../questions/slides/slides-lec10-out-of-bounds.md)** Πρόσβαση εκτός ορίων πίνακα: Διάλεξη 10, διαφάνεια 44 · ★☆☆ · short-answer · `slides-lec10-out-of-bounds`
- **[Α10.8](../questions/slides/slides-lec10-scanf-square.md)** Τι κάνει το πρόγραμμα με τη scanf;: Διάλεξη 10, διαφάνειες 9-10 · ★☆☆ · trace · `slides-lec10-scanf-square`
- **[Α10.9](../questions/slides/slides-lec10-scanf-two-numbers.md)** scanf με πολλά ορίσματα: Διάλεξη 10, διαφάνειες 15-16 · ★☆☆ · trace · `slides-lec10-scanf-two-numbers`
- **[Α10.10](../questions/slides/slides-lec10-atoi.md)** Η συνάρτηση atoi: Διάλεξη 10, διαφάνειες 49-50 · ★★☆ · programming · `slides-lec10-atoi`
- **[Α10.11](../questions/slides/slides-lec10-getinteger.md)** Τι κάνει η getinteger;: Διάλεξη 10, διαφάνεια 17 · ★★☆ · trace · `slides-lec10-getinteger`
- **[Α10.12](../questions/slides/slides-lec10-letter-frequency.md)** Τι κάνει ο πίνακας letfr;: Διάλεξη 10, διαφάνεια 18 · ★★☆ · trace · `slides-lec10-letter-frequency`
- **[Α10.13](../questions/slides/slides-lec10-scanf-correct.md)** Είναι σωστό αυτό το πρόγραμμα;: Διάλεξη 10, διαφάνειες 12-14 · ★★☆ · debug · `slides-lec10-scanf-correct`
- **[Α10.14](../questions/slides/slides-lec10-scanf-no-ampersand.md)** scanf χωρίς &: Διάλεξη 10, διαφάνεια 11 · ★★☆ · debug · `slides-lec10-scanf-no-ampersand`

### Εργαστήριο (Α10.15–Α10.17)

- **[Α10.15](../questions/labs/lab-lab06-judgement.md)** Πίνακες και συναρτήσεις: Εργαστήριο 6, Άσκηση 4 · ★☆☆ · programming · `lab-lab06-judgement`
- **[Α10.16](../questions/labs/lab-lab06-sieve.md)** Το κόσκινο του Ερατοσθένη: Εργαστήριο 6, Άσκηση 2 · ★☆☆ · programming · `lab-lab06-sieve`
- **[Α10.17](../questions/labs/lab-lab07-my_prog.md)** Εντοπισμός σφάλματος μνήμης με τον gdb: Εργαστήριο 7, Άσκηση 6 · ★☆☆ · debug · `lab-lab07-my_prog`

### Θέματα εξετάσεων (Α10.18–Α10.25)

- **[Α10.18](../questions/exams/exam-2023-fall-ex5-q1.md)** Αναποδογύρισμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #5 (HP Themed), Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex5-q1`
- **[Α10.19](../questions/exams/exam-2026-sep-q2.md)** Η συνάρτηση cons: Εξέταση Σεπτεμβρίου 2026, Θέμα 2 · ★☆☆ · trace · `exam-2026-sep-q2`
- **[Α10.20](../questions/exams/exam-2023-fall-ex11-q2.md)** Τοποθέτηση του Pacman: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #11, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex11-q2`
- **[Α10.21](../questions/exams/exam-2023-fall-ex3-q2.md)** Φορτωμένο Έλκηθρο: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #3 (Frozen Themed), Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex3-q2`
- **[Α10.22](../questions/exams/exam-2023-fall-ex4-q1.md)** Αναγράμματα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #4 (Rick Astley Themed), Θέμα 1 · ★★☆ · programming · `exam-2023-fall-ex4-q1`
- **[Α10.23](../questions/exams/exam-2023-fall-ex5-q2.md)** Μαγικό Ζευγάρι: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #5 (HP Themed), Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex5-q2`
- **[Α10.24](../questions/exams/exam-2026-jun-q2.md)** Η συνάρτηση paws: Εξέταση Ιουνίου 2026, Θέμα 2 · ★★☆ · debug · `exam-2026-jun-q2`
- **[Α10.25](../questions/exams/exam-2026-midterm-ex5-q2.md)** Μέγιστο κέρδος: Πρόοδος Δεκεμβρίου 2026, Σειρά 5, Θέμα 2 · ★★☆ · programming · `exam-2026-midterm-ex5-q2`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α10.26–Α10.31)

- **[Α10.26](../questions/interview/interview-10-arrays-array-sum.md)** Άθροισμα πίνακα: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-10-arrays-array-sum`
- **[Α10.27](../questions/interview/interview-10-arrays-max-distance.md)** Μέγιστη απόσταση διαδοχικών στοιχείων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-10-arrays-max-distance`
- **[Α10.28](../questions/interview/interview-10-arrays-max-element.md)** Μέγιστο και δεύτερο μεγαλύτερο στοιχείο: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-10-arrays-max-element`
- **[Α10.29](../questions/interview/interview-10-arrays-opposite.md)** Αντίθετα στοιχεία: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-10-arrays-opposite`
- **[Α10.30](../questions/interview/interview-10-control-freq-dig.md)** Συχνότητες ψηφίων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-10-control-freq-dig`
- **[Α10.31](../questions/interview/interview-10-io-read-token.md)** Διάβασμα μέχρι την τελεία: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-10-io-read-token`

## [Κεφάλαιο 11: Δείκτες και Αναδρομή](../chapters/11-pointers-recursion/)

### Kahoot από το αμφιθέατρο (Κ11.1–Κ11.14)

- **[Κ11.1](../questions/kahoot/kahoot-recursion-terminates.md)** Τερματισμός αναδρομής: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★☆☆ · multiple-choice · 87% σωστές απαντήσεις · `kahoot-recursion-terminates`
- **[Κ11.2](../questions/kahoot/kahoot-array-vs-pointer.md)** Πίνακας και δείκτης: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★☆☆ · multiple-choice · 71% σωστές απαντήσεις · `kahoot-array-vs-pointer`
- **[Κ11.3](../questions/kahoot/kahoot-ptr-offset-equals-index.md)** *(ptr + 4) και ptr[4]: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) · ★★☆ · multiple-choice · 67% σωστές απαντήσεις · `kahoot-ptr-offset-equals-index`
- **[Κ11.4](../questions/kahoot/kahoot-null-is-zero.md)** Η τιμή του NULL: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★★☆ · multiple-choice · 65% σωστές απαντήσεις · `kahoot-null-is-zero`
- **[Κ11.5](../questions/kahoot/kahoot-pointer-plus-one.md)** Η τιμή του ptr + 1: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) · ★★☆ · multiple-choice · 61% σωστές απαντήσεις · `kahoot-pointer-plus-one`
- **[Κ11.6](../questions/kahoot/kahoot-address-is-integer.md)** Διεύθυνση και ακέραιος: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) · ★★☆ · multiple-choice · 50% σωστές απαντήσεις · `kahoot-address-is-integer`
- **[Κ11.7](../questions/kahoot/kahoot-variable-increment-via-ptr.md)** Αλλαγή μεταβλητής και δείκτης: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-variable-increment-via-ptr`
- **[Κ11.8](../questions/kahoot/kahoot-pointer-size.md)** Μέγεθος δεικτών: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) · ★★☆ · multiple-choice · 46% σωστές απαντήσεις · `kahoot-pointer-size`
- **[Κ11.9](../questions/kahoot/kahoot-pointer-increment-scalar.md)** Αύξηση του ίδιου του δείκτη: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★★★ · multiple-choice · 37% σωστές απαντήσεις · `kahoot-pointer-increment-scalar`
- **[Κ11.10](../questions/kahoot/kahoot-deref-address-of.md)** Η έκφραση *&x: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★★★ · multiple-choice · 35% σωστές απαντήσεις · `kahoot-deref-address-of`
- **[Κ11.11](../questions/kahoot/kahoot-deref-increment.md)** Αύξηση μέσω δείκτη: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★★★ · multiple-choice · 34% σωστές απαντήσεις · `kahoot-deref-increment`
- **[Κ11.12](../questions/kahoot/kahoot-pointer-plus-int-hex.md)** Δείκτης συν 4 σε δεκαεξαδικό: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) · ★★★ · multiple-choice · 31% σωστές απαντήσεις · `kahoot-pointer-plus-int-hex`
- **[Κ11.13](../questions/kahoot/kahoot-pointer-addition.md)** Άθροισμα δύο δεικτών: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★★★ · multiple-choice · 28% σωστές απαντήσεις · `kahoot-pointer-addition`
- **[Κ11.14](../questions/kahoot/kahoot-ptr-index-offset.md)** Δείκτης στη μέση πίνακα: Kahoot «Δείκτες και Αναδρομή» (διάλεξη 11) και «Δείκτες Παντού!» (διάλεξη 12) · ★★★ · short-answer · 12% σωστές απαντήσεις · `kahoot-ptr-index-offset`

### Ζέσταμα: από τις διαφάνειες (Α11.1–Α11.13)

- **[Α11.1](../questions/slides/slides-lec11-access-by-address.md)** Πρόσβαση σε μεταβλητή μόνο μέσω της διεύθυνσής της: Διάλεξη 11, διαφάνεια 20 · ★☆☆ · short-answer · `slides-lec11-access-by-address`
- **[Α11.2](../questions/slides/slides-lec11-array-pointer-trace.md)** Αναφορά σε στοιχεία πίνακα μέσω δείκτη: Διάλεξη 11, διαφάνειες 29–30 · ★☆☆ · trace · `slides-lec11-array-pointer-trace`
- **[Α11.3](../questions/slides/slides-lec11-assign-through-pointers.md)** Αναθέσεις μέσω δεικτών: Διάλεξη 11, διαφάνεια 24 · ★☆☆ · trace · `slides-lec11-assign-through-pointers`
- **[Α11.4](../questions/slides/slides-lec11-average.md)** Μέσος όρος πίνακα 100 ακεραίων: Διάλεξη 11, διαφάνειες 37–38 · ★☆☆ · programming · `slides-lec11-average`
- **[Α11.5](../questions/slides/slides-lec11-factorial.md)** Το παραγοντικό αναδρομικά σε C: Διάλεξη 11, διαφάνειες 44–45 · ★☆☆ · programming · `slides-lec11-factorial`
- **[Α11.6](../questions/slides/slides-lec11-factorial-calls.md)** Πόσες αναδρομικές κλήσεις κάνει το factorial: Διάλεξη 11, διαφάνεια 46 · ★☆☆ · short-answer · `slides-lec11-factorial-calls`
- **[Α11.7](../questions/slides/slides-lec11-factorial-overflow.md)** Αρνητικό παραγοντικό: Διάλεξη 11, διαφάνεια 46 · ★☆☆ · short-answer · `slides-lec11-factorial-overflow`
- **[Α11.8](../questions/slides/slides-lec11-find.md)** Θέση στοιχείου σε πίνακα ή -1: Διάλεξη 11, διαφάνειες 39–40 · ★☆☆ · programming · `slides-lec11-find`
- **[Α11.9](../questions/slides/slides-lec11-pointer-sizes.md)** Το μέγεθος δεικτών διαφορετικών τύπων: Διάλεξη 11, διαφάνεια 18 · ★☆☆ · trace · `slides-lec11-pointer-sizes`
- **[Α11.10](../questions/slides/slides-lec11-print-world.md)** Πώς τυπώνω μόνο το World: Διάλεξη 11, διαφάνειες 34–35 · ★☆☆ · programming · `slides-lec11-print-world`
- **[Α11.11](../questions/slides/slides-lec11-atoi.md)** Η δική μας atoi: Διάλεξη 11, διαφάνειες 41–42 · ★★☆ · programming · `slides-lec11-atoi`
- **[Α11.12](../questions/slides/slides-lec11-atoi-pitfalls.md)** Τι μπορεί να πάει στραβά με την atoi: Διάλεξη 11, διαφάνεια 42 · ★★☆ · debug · `slides-lec11-atoi-pitfalls`
- **[Α11.13](../questions/slides/slides-lec11-factorial-negative.md)** Αρνητικό όρισμα στο αναδρομικό παραγοντικό: Διάλεξη 11, διαφάνεια 46 · ★★☆ · short-answer · `slides-lec11-factorial-negative`

### Εργαστήριο (Α11.14–Α11.18)

- **[Α11.14](../questions/labs/lab-lab06-myprog.md)** Πέρασμα δεδομένων μέσω δεικτών: Εργαστήριο 6, Άσκηση 1 · ★☆☆ · programming · `lab-lab06-myprog`
- **[Α11.15](../questions/labs/lab-lab05-collatz.md)** Η εικασία του Collatz: Εργαστήριο 5, Άσκηση 1 · ★★☆ · programming · `lab-lab05-collatz`
- **[Α11.16](../questions/labs/lab-lab05-fib.md)** Η ακολουθία Fibonacci: Εργαστήριο 5, Άσκηση 2 · ★★☆ · programming · `lab-lab05-fib`
- **[Α11.17](../questions/labs/lab-lab06-pointers.md)** Πίνακες και αριθμητική δεικτών: Εργαστήριο 6, Άσκηση 3 · ★★☆ · trace · `lab-lab06-pointers`
- **[Α11.18](../questions/labs/lab-lab08-wages.md)** Υπολογισμός μισθών: Εργαστήριο 8, Άσκηση 4 · ★★☆ · debug · `lab-lab08-wages`

### Εργασίες (Α11.19–Α11.21)

- **[Α11.19](../questions/homework/hw-2024-hw1-gcd.md)** Ο Αλγόριθμος του Ευκλείδη (gcd): Εργασία 1 (2024-25), Άσκηση 1 · ★★☆ · programming · `hw-2024-hw1-gcd`
- **[Α11.20](../questions/homework/hw-2023-hw1-flawless.md)** Άψογα Τετράγωνα (Bonus): Εργασία 1 (2023-24), Άσκηση 3 (Bonus) · ★★★ · programming · `hw-2023-hw1-flawless`
- **[Α11.21](../questions/homework/hw-2024-hw1-rsa.md)** Ο Αλγόριθμος RSA (rsa): Εργασία 1 (2024-25), Άσκηση 2 · ★★★ · programming · `hw-2024-hw1-rsa`

### Θέματα εξετάσεων (Α11.22–Α11.24)

- **[Α11.22](../questions/exams/exam-2026-jan-q6.md)** Ο Στέργιος Ξαναχτυπά: Εξέταση Ιανουαρίου 2026, Θέμα 6 · ★☆☆ · trace · `exam-2026-jan-q6`
- **[Α11.23](../questions/exams/exam-2026-midterm-ex2-q1.md)** Η συνάρτηση echo: Πρόοδος Δεκεμβρίου 2026, Σειρά 2, Θέμα 1 · ★☆☆ · trace · `exam-2026-midterm-ex2-q1`
- **[Α11.24](../questions/exams/exam-2026-midterm-ex8-q1.md)** Mystery (αναδρομή): Πρόοδος Δεκεμβρίου 2026, Σειρά 8, Θέμα 1 · ★★☆ · trace · `exam-2026-midterm-ex8-q1`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α11.25)

- **[Α11.25](../questions/interview/interview-11-functions-factorial-recursive.md)** Αναδρομικό παραγοντικό: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-11-functions-factorial-recursive`

## [Κεφάλαιο 12: Δείκτες και Πίνακες](../chapters/12-pointers-arrays/)

### Kahoot από το αμφιθέατρο (Κ12.1–Κ12.9)

- **[Κ12.1](../questions/kahoot/kahoot-3d-array-dims.md)** Διαστάσεις πίνακα: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Πίνακες και Δείκτες» (διάλεξη 12) · ★☆☆ · multiple-choice · 93% σωστές απαντήσεις · `kahoot-3d-array-dims`
- **[Κ12.2](../questions/kahoot/kahoot-static-vs-dynamic-arrays.md)** Στατικοί και δυναμικοί πίνακες: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Πίνακες και Δείκτες» (διάλεξη 12) · ★☆☆ · multiple-choice · 92% σωστές απαντήσεις · `kahoot-static-vs-dynamic-arrays`
- **[Κ12.3](../questions/kahoot/kahoot-2d-array-count.md)** Πλήθος στοιχείων δισδιάστατου πίνακα: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Πίνακες και Δείκτες» (διάλεξη 12) · ★☆☆ · multiple-choice · 81% σωστές απαντήσεις · `kahoot-2d-array-count`
- **[Κ12.4](../questions/kahoot/kahoot-sizeof-2d-double.md)** sizeof δισδιάστατου πίνακα: Kahoot «Πίνακες και Δείκτες» (διάλεξη 12) · ★★☆ · multiple-choice · 68% σωστές απαντήσεις · `kahoot-sizeof-2d-double`
- **[Κ12.5](../questions/kahoot/kahoot-2d-last-element.md)** Το τελευταίο στοιχείο δισδιάστατου πίνακα: Kahoot «Πίνακες και Δείκτες» (διάλεξη 12) · ★★☆ · multiple-choice · 67% σωστές απαντήσεις · `kahoot-2d-last-element`
- **[Κ12.6](../questions/kahoot/kahoot-argv-type.md)** Ο τύπος του argv: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Πίνακες και Δείκτες» (διάλεξη 12) · ★★☆ · multiple-choice · 44% σωστές απαντήσεις · `kahoot-argv-type`
- **[Κ12.7](../questions/kahoot/kahoot-sizeof-row.md)** sizeof μιας γραμμής: Kahoot «Πίνακες και Δείκτες» (διάλεξη 12) · ★★☆ · multiple-choice · 42% σωστές απαντήσεις · `kahoot-sizeof-row`
- **[Κ12.8](../questions/kahoot/kahoot-string-array-element.md)** Χαρακτήρας από πίνακα συμβολοσειρών: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Πίνακες και Δείκτες» (διάλεξη 12) · ★★★ · multiple-choice · 38% σωστές απαντήσεις · `kahoot-string-array-element`
- **[Κ12.9](../questions/kahoot/kahoot-2d-element-address.md)** Διεύθυνση στοιχείου δισδιάστατου πίνακα: Kahoot «Πίνακες και Δείκτες» (διάλεξη 12) · ★★★ · multiple-choice · 33% σωστές απαντήσεις · `kahoot-2d-element-address`

### Ζέσταμα: από τις διαφάνειες (Α12.1–Α12.7)

- **[Α12.1](../questions/slides/slides-lec12-2d-element.md)** Στοιχείο δισδιάστατου πίνακα: Διάλεξη 12, διαφάνεια 14 · ★☆☆ · trace · `slides-lec12-2d-element`
- **[Α12.2](../questions/slides/slides-lec12-array-of-pointers.md)** Πίνακας από δείκτες: Διάλεξη 12, διαφάνεια 29 · ★☆☆ · trace · `slides-lec12-array-of-pointers`
- **[Α12.3](../questions/slides/slides-lec12-pointer-to-pointer.md)** Δείκτης σε δείκτη: Διάλεξη 12, διαφάνεια 27 · ★☆☆ · trace · `slides-lec12-pointer-to-pointer`
- **[Α12.4](../questions/slides/slides-lec12-endianness.md)** Παράδειγμα endianness: Διάλεξη 12, διαφάνεια 42 · ★★☆ · trace · `slides-lec12-endianness`
- **[Α12.5](../questions/slides/slides-lec12-malloc-sizeof.md)** Πόση μνήμη δεσμεύει η malloc και τι λέει το sizeof: Διάλεξη 12, διαφάνειες 39–40 · ★★☆ · short-answer · `slides-lec12-malloc-sizeof`
- **[Α12.6](../questions/slides/slides-lec12-multidim-necessary.md)** Είναι απαραίτητοι οι πολυδιάστατοι πίνακες;: Διάλεξη 12, διαφάνεια 23 · ★★☆ · short-answer · `slides-lec12-multidim-necessary`
- **[Α12.7](../questions/slides/slides-lec12-pointer-copy-loop.md)** Περιεχόμενα του x μετά από βρόχο με δείκτη: Διάλεξη 12, διαφάνεια 25 · ★★☆ · trace · `slides-lec12-pointer-copy-loop`

### Εργαστήριο (Α12.8–Α12.11)

- **[Α12.8](../questions/labs/lab-lab07-array.md)** Δυναμική δέσμευση μνήμης για μονοδιάστατο πίνακα: Εργαστήριο 7, Άσκηση 2 · ★☆☆ · programming · `lab-lab07-array`
- **[Α12.9](../questions/labs/lab-lab08-argcalc.md)** Ορίσματα γραμμής εντολής: Εργαστήριο 8, Άσκηση 2 · ★☆☆ · programming · `lab-lab08-argcalc`
- **[Α12.10](../questions/labs/lab-lab07-twodim.md)** Δισδιάστατοι πίνακες: Εργαστήριο 7, Άσκηση 1 · ★★☆ · programming · `lab-lab07-twodim`
- **[Α12.11](../questions/labs/lab-lab08-legolas.md)** Πετυχαίνοντας τον στόχο (Παλιό θέμα): Εργαστήριο 8, Άσκηση 3 · ★★☆ · programming · `lab-lab08-legolas`

### Εργασίες (Α12.12)

- **[Α12.12](../questions/homework/hw-2023-hw2-fauxtoshop.md)** FauxtoShop: περιστροφή εικόνας BMP: Εργασία 2 (2023-24), Άσκηση 1 · ★★★ · programming · `hw-2023-hw2-fauxtoshop`

### Θέματα εξετάσεων (Α12.13–Α12.23)

- **[Α12.13](../questions/exams/exam-2023-fall-ex13-q2.md)** Αλλαγή Τέρματος: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #13, Θέμα 2 · ★☆☆ · programming · `exam-2023-fall-ex13-q2`
- **[Α12.14](../questions/exams/exam-2023-fall-ex2-q2.md)** Τουρνουά: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #2 (Pokémon Themed), Θέμα 2 · ★☆☆ · programming · `exam-2023-fall-ex2-q2`
- **[Α12.15](../questions/exams/exam-2025-sep-q3.md)** Μέση Τιμή Τυχαίων Μεταβλητών - mean: Εξέταση Σεπτεμβρίου 2025, Θέμα 3 · ★☆☆ · programming · `exam-2025-sep-q3`
- **[Α12.16](../questions/exams/exam-2023-fall-ex1-q3.md)** Περιστροφή Πίνακα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #1 (Coreutils Themed), Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex1-q3`
- **[Α12.17](../questions/exams/exam-2023-fall-ex11-q3.md)** Κινήσεις σε Πλέγμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #11, Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex11-q3`
- **[Α12.18](../questions/exams/exam-2023-fall-ex8-q3.md)** Πολλαπλασιασμός Πινάκων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #8, Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex8-q3`
- **[Α12.19](../questions/exams/exam-2023-fall-ex9-q3.md)** Πολύτιμοι Πίνακες: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #9, Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex9-q3`
- **[Α12.20](../questions/exams/exam-2024-jul-q2.md)** Στατιστικές: Εξέταση Ιουλίου 2024, Θέμα 2 · ★★☆ · programming · `exam-2024-jul-q2`
- **[Α12.21](../questions/exams/exam-2025-jan-q3.md)** Κινούμενος Μέσος Όρος - sma: Εξέταση Ιανουαρίου 2025, Θέμα 3 · ★★☆ · programming · `exam-2025-jan-q3`
- **[Α12.22](../questions/exams/exam-2026-midterm-ex4-q1.md)** Δείκτες και ++: Πρόοδος Δεκεμβρίου 2026, Σειρά 4, Θέμα 1 · ★★☆ · trace · `exam-2026-midterm-ex4-q1`
- **[Α12.23](../questions/exams/exam-2026-sep-q3.md)** Το μεγαλύτερο άλμα - polevault: Εξέταση Σεπτεμβρίου 2026, Θέμα 3 · ★★☆ · programming · `exam-2026-sep-q3`

## [Κεφάλαιο 13: Μνήμη](../chapters/13-memory/)

### Kahoot από το αμφιθέατρο (Κ13.1–Κ13.11)

- **[Κ13.1](../questions/kahoot/kahoot-double-free.md)** Διπλό free: Kahoot «Μνήμη» (διάλεξη 13) · ★☆☆ · multiple-choice · 92% σωστές απαντήσεις · `kahoot-double-free`
- **[Κ13.2](../questions/kahoot/kahoot-memory-categories.md)** Κατηγορίες μνήμης: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Μνήμη» (διάλεξη 13) · ★☆☆ · multiple-choice · 87% σωστές απαντήσεις · `kahoot-memory-categories`
- **[Κ13.3](../questions/kahoot/kahoot-stack-lifo.md)** Αφαίρεση από στοίβα: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Μνήμη» (διάλεξη 13) · ★☆☆ · multiple-choice · 80% σωστές απαντήσεις · `kahoot-stack-lifo`
- **[Κ13.4](../questions/kahoot/kahoot-heap-not-contiguous.md)** Είναι συνεχόμενος ο σωρός;: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Μνήμη» (διάλεξη 13) · ★☆☆ · multiple-choice · 75% σωστές απαντήσεις · `kahoot-heap-not-contiguous`
- **[Κ13.5](../questions/kahoot/kahoot-malloc-may-fail.md)** Πάντα πετυχαίνει η malloc;: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Μνήμη» (διάλεξη 13) · ★☆☆ · multiple-choice · 70% σωστές απαντήσεις · `kahoot-malloc-may-fail`
- **[Κ13.6](../questions/kahoot/kahoot-heap-free-any.md)** Αποδέσμευση από τον σωρό: Kahoot «Μνήμη» (διάλεξη 13) · ★★☆ · multiple-choice · 67% σωστές απαντήσεις · `kahoot-heap-free-any`
- **[Κ13.7](../questions/kahoot/kahoot-malloc-doubles.md)** Δέσμευση 10⁹ double: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Μνήμη» (διάλεξη 13) · ★★☆ · multiple-choice · 66% σωστές απαντήσεις · `kahoot-malloc-doubles`
- **[Κ13.8](../questions/kahoot/kahoot-large-array-placement.md)** Πού βάζω έναν μεγάλο πίνακα: Kahoot «Δείκτες Παντού!» (διάλεξη 12) και «Μνήμη» (διάλεξη 13) · ★★☆ · multiple-choice · 65% σωστές απαντήσεις · `kahoot-large-array-placement`
- **[Κ13.9](../questions/kahoot/kahoot-malloc-int-array.md)** malloc για πίνακα 10000 int: Kahoot «Ταξινόμηση και Δομές» · ★★☆ · multiple-choice · 60% σωστές απαντήσεις · `kahoot-malloc-int-array`
- **[Κ13.10](../questions/kahoot/kahoot-memory-functions.md)** malloc, calloc, realloc και free: Kahoot «Μνήμη» (διάλεξη 13) · ★★★ · multiple-choice · 27% σωστές απαντήσεις · `kahoot-memory-functions`
- **[Κ13.11](../questions/kahoot/kahoot-stack-overflow-depth.md)** Βάθος αναδρομής μέχρι να γεμίσει η στοίβα: Kahoot «Μνήμη» (διάλεξη 13) · ★★★ · multiple-choice · 20% σωστές απαντήσεις · `kahoot-stack-overflow-depth`

### Ζέσταμα: από τις διαφάνειες (Α13.1–Α13.7)

- **[Α13.1](../questions/slides/slides-lec13-after-free.md)** Τι γίνεται μετά την free;: Διάλεξη 14, διαφάνειες 47–51 · ★☆☆ · short-answer · `slides-lec13-after-free`
- **[Α13.2](../questions/slides/slides-lec13-infinite-recursion.md)** Γιατί η αναδρομή πρέπει να τελειώνει;: Διάλεξη 14, διαφάνεια 27 · ★☆☆ · short-answer · `slides-lec13-infinite-recursion`
- **[Α13.3](../questions/slides/slides-lec13-stack-frames.md)** Τα stack frames της equalIgnoreCase: Διάλεξη 14, διαφάνειες 20–26 · ★☆☆ · short-answer · `slides-lec13-stack-frames`
- **[Α13.4](../questions/slides/slides-lec13-dynamic-2d.md)** Δυναμικός δισδιάστατος πίνακας MxN: Διάλεξη 14, διαφάνειες 56–58 · ★★☆ · programming · `slides-lec13-dynamic-2d`
- **[Α13.5](../questions/slides/slides-lec13-heap-bomb.md)** Ένας τεράστιος πίνακας στον σωρό: Διάλεξη 14, διαφάνειες 43–46 · ★★☆ · trace · `slides-lec13-heap-bomb`
- **[Α13.6](../questions/slides/slides-lec13-quiz-5x5.md)** Κουίζ: πίνακας 5x5 σε συνάρτηση: Διάλεξη 14, διαφάνειες 61–63 · ★★☆ · debug · `slides-lec13-quiz-5x5`
- **[Α13.7](../questions/slides/slides-lec13-stack-bomb.md)** Ένας τεράστιος πίνακας στη στοίβα: Διάλεξη 14, διαφάνειες 28–31 · ★★☆ · trace · `slides-lec13-stack-bomb`

### Εργαστήριο (Α13.8–Α13.9)

- **[Α13.8](../questions/labs/lab-lab07-mines.md)** Δυναμική δέσμευση μνήμης για δισδιάστατο πίνακα: Εργαστήριο 7, Άσκηση 3 · ★★☆ · programming · `lab-lab07-mines`
- **[Α13.9](../questions/labs/lab-lab07-pacman.md)** Κινήσεις σε πλέγμα (Παλιό θέμα): Εργαστήριο 7, Άσκηση 5 · ★★★ · programming · `lab-lab07-pacman`

### Θέματα εξετάσεων (Α13.10–Α13.11)

- **[Α13.10](../questions/exams/exam-2023-fall-ex1-q4.md)** Debugging: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #1 (Coreutils Themed), Θέμα 4 · ★★☆ · debug · `exam-2023-fall-ex1-q4`
- **[Α13.11](../questions/exams/exam-2023-fall-ex9-q4.md)** Κάδρο: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #9, Θέμα 4 · ★★★ · programming · `exam-2023-fall-ex9-q4`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α13.12–Α13.16)

- **[Α13.12](../questions/interview/interview-13-arrays-array-add.md)** Άθροισμα πινάκων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-13-arrays-array-add`
- **[Α13.13](../questions/interview/interview-13-arrays-concat.md)** Συνένωση πινάκων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-13-arrays-concat`
- **[Α13.14](../questions/interview/interview-13-arrays-div4.md)** Διαίρεση στοιχείων με το 4: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-13-arrays-div4`
- **[Α13.15](../questions/interview/interview-13-arrays-product.md)** Γινόμενο των άλλων στοιχείων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-13-arrays-product`
- **[Α13.16](../questions/interview/interview-13-arrays-reverse-array.md)** Αντιστροφή πίνακα: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-13-arrays-reverse-array`

## [Κεφάλαιο 14: Εμβέλεια, Μνήμη και Συμβολοσειρές](../chapters/14-scope-strings/)

### Kahoot από το αμφιθέατρο (Κ14.1–Κ14.8)

- **[Κ14.1](../questions/kahoot/kahoot-global-declaration.md)** Πού δηλώνονται οι παγκόσμιες μεταβλητές: Kahoot «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★☆☆ · multiple-choice · 93% σωστές απαντήσεις · `kahoot-global-declaration`
- **[Κ14.2](../questions/kahoot/kahoot-two-kinds-of-scope.md)** Δύο είδη εμβέλειας: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★☆ · multiple-choice · 63% σωστές απαντήσεις · `kahoot-two-kinds-of-scope`
- **[Κ14.3](../questions/kahoot/kahoot-strcat-sequence.md)** Διαδοχικές strcat: Kahoot «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★☆ · multiple-choice · 60% σωστές απαντήσεις · `kahoot-strcat-sequence`
- **[Κ14.4](../questions/kahoot/kahoot-char-array-storage.md)** Πού αποθηκεύεται το char str[]: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★☆ · multiple-choice · 49% σωστές απαντήσεις · `kahoot-char-array-storage`
- **[Κ14.5](../questions/kahoot/kahoot-strcmp-equal.md)** Η τιμή της strcmp για ίσες συμβολοσειρές: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-strcmp-equal`
- **[Κ14.6](../questions/kahoot/kahoot-strcpy-literal-to-array.md)** strcpy από literal σε πίνακα: Kahoot «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★★ · multiple-choice · 32% σωστές απαντήσεις · `kahoot-strcpy-literal-to-array`
- **[Κ14.7](../questions/kahoot/kahoot-strcat-self-overflow.md)** Η strcat με τον εαυτό της: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★★ · multiple-choice · 24% σωστές απαντήσεις · `kahoot-strcat-self-overflow`
- **[Κ14.8](../questions/kahoot/kahoot-local-variable-storage.md)** Πού αποθηκεύονται οι τοπικές μεταβλητές: Kahoot «Εμβέλεια, Μνήμη και Συμβολοσειρές» (διάλεξη 14) · ★★★ · multiple-choice · 23% σωστές απαντήσεις · `kahoot-local-variable-storage`

### Ζέσταμα: από τις διαφάνειες (Α14.1–Α14.8)

- **[Α14.1](../questions/slides/slides-lec14-check-boo.md)** Είναι το πρώτο όρισμα "--boo";: Διάλεξη 13, διαφάνεια 42 · ★☆☆ · programming · `slides-lec14-check-boo`
- **[Α14.2](../questions/slides/slides-lec14-local-param.md)** Αύξηση παραμέτρου μέσα σε συνάρτηση: Διάλεξη 13, διαφάνειες 11–12 · ★☆☆ · trace · `slides-lec14-local-param`
- **[Α14.3](../questions/slides/slides-lec14-local-same-name.md)** Τοπική μεταβλητή με το ίδιο όνομα σε δύο συναρτήσεις: Διάλεξη 13, διαφάνειες 9–10 · ★☆☆ · trace · `slides-lec14-local-same-name`
- **[Α14.4](../questions/slides/slides-lec14-palindrome.md)** Παλινδρομικό string: Διάλεξη 13, διαφάνειες 43–44 · ★☆☆ · programming · `slides-lec14-palindrome`
- **[Α14.5](../questions/slides/slides-lec14-shadowing.md)** Επισκίαση παγκόσμιας μεταβλητής: Διάλεξη 13, διαφάνειες 14–16 · ★☆☆ · trace · `slides-lec14-shadowing`
- **[Α14.6](../questions/slides/slides-lec14-static-counter.md)** Στατική και τοπική μεταβλητή σε τρεις κλήσεις: Διάλεξη 13, διαφάνειες 17–18 · ★☆☆ · trace · `slides-lec14-static-counter`
- **[Α14.7](../questions/slides/slides-lec14-static-assign.md)** Στατική μεταβλητή με ανάθεση εκτός δήλωσης: Διάλεξη 13, διαφάνεια 19 · ★★☆ · trace · `slides-lec14-static-assign`
- **[Α14.8](../questions/slides/slides-lec14-str-plus-plus.md)** Η έκφραση *str++: Διάλεξη 13, διαφάνεια 34 · ★★☆ · short-answer · `slides-lec14-str-plus-plus`

### Εργαστήριο (Α14.9)

- **[Α14.9](../questions/labs/lab-lab08-string.md)** Επεξεργασία συμβολοσειρών: Εργαστήριο 8, Άσκηση 1 · ★★☆ · programming · `lab-lab08-string`

### Εργασίες (Α14.10)

- **[Α14.10](../questions/homework/hw-2024-hw2-jason.md)** Το Δικό σου Chatbot (jason): Εργασία 2 (2024-25), Άσκηση 3 · ★★★ · programming · `hw-2024-hw2-jason`

### Θέματα εξετάσεων (Α14.11–Α14.30)

- **[Α14.11](../questions/exams/exam-2025-jan-q2.md)** Η συνάρτηση dog: Εξέταση Ιανουαρίου 2025, Θέμα 2 · ★☆☆ · trace · `exam-2025-jan-q2`
- **[Α14.12](../questions/exams/exam-2025-sep-q2.md)** Η συνάρτηση transform: Εξέταση Σεπτεμβρίου 2025, Θέμα 2 · ★☆☆ · trace · `exam-2025-sep-q2`
- **[Α14.13](../questions/exams/exam-2023-fall-ex0-q2.md)** Ταιριαστές Καρδιές: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #0 (Valentine's Themed), Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex0-q2`
- **[Α14.14](../questions/exams/exam-2023-fall-ex1-q2.md)** Εντοπισμός Διπλών Ορισμάτων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #1 (Coreutils Themed), Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex1-q2`
- **[Α14.15](../questions/exams/exam-2023-fall-ex12-q2.md)** Προσεγγίζοντας την Λέξη: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #12, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex12-q2`
- **[Α14.16](../questions/exams/exam-2023-fall-ex12-q3.md)** Κρεμάλα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #12, Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex12-q3`
- **[Α14.17](../questions/exams/exam-2023-fall-ex15-q4.md)** Δυνατότητες: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #15, Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex15-q4`
- **[Α14.18](../questions/exams/exam-2023-fall-ex3-q3.md)** Εύρεση Λέξεων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #3 (Frozen Themed), Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex3-q3`
- **[Α14.19](../questions/exams/exam-2023-fall-ex4-q2.md)** Τα Πάνω Κάτω: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #4 (Rick Astley Themed), Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex4-q2`
- **[Α14.20](../questions/exams/exam-2023-fall-ex6-q3.md)** Σπάσε το PIN: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #6 (Crypto Themed), Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex6-q3`
- **[Α14.21](../questions/exams/exam-2025-jan-q5.md)** Συνένωση Αλφαριθμητικών - join: Εξέταση Ιανουαρίου 2025, Θέμα 5 · ★★☆ · programming · `exam-2025-jan-q5`
- **[Α14.22](../questions/exams/exam-2026-midterm-ex1-q3.md)** Αφαίρεση χαρακτήρα: Πρόοδος Δεκεμβρίου 2026, Σειρά 1, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex1-q3`
- **[Α14.23](../questions/exams/exam-2026-midterm-ex2-q3.md)** Μέτρηση λέξεων: Πρόοδος Δεκεμβρίου 2026, Σειρά 2, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex2-q3`
- **[Α14.24](../questions/exams/exam-2026-midterm-ex3-q3.md)** Αναγραμματισμοί: Πρόοδος Δεκεμβρίου 2026, Σειρά 3, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex3-q3`
- **[Α14.25](../questions/exams/exam-2026-midterm-ex4-q3.md)** Ισορροπημένες παρενθέσεις: Πρόοδος Δεκεμβρίου 2026, Σειρά 4, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex4-q3`
- **[Α14.26](../questions/exams/exam-2026-midterm-ex5-q3.md)** Η δική σας strcmp: Πρόοδος Δεκεμβρίου 2026, Σειρά 5, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex5-q3`
- **[Α14.27](../questions/exams/exam-2026-midterm-ex6-q1.md)** Mystery (static): Πρόοδος Δεκεμβρίου 2026, Σειρά 6, Θέμα 1 · ★★☆ · trace · `exam-2026-midterm-ex6-q1`
- **[Α14.28](../questions/exams/exam-2026-midterm-ex6-q3.md)** Αφαίρεση κενών από τα άκρα: Πρόοδος Δεκεμβρίου 2026, Σειρά 6, Θέμα 3 · ★★☆ · programming · `exam-2026-midterm-ex6-q3`
- **[Α14.29](../questions/exams/exam-2026-midterm-ex7-q1.md)** Η συνάρτηση clone: Πρόοδος Δεκεμβρίου 2026, Σειρά 7, Θέμα 1 · ★★☆ · debug · `exam-2026-midterm-ex7-q1`
- **[Α14.30](../questions/exams/exam-2023-fall-ex5-q4.md)** Μεταμορφώσιμες Προτάσεις: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #5 (HP Themed), Θέμα 4 · ★★★ · programming · `exam-2023-fall-ex5-q4`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α14.31–Α14.35)

- **[Α14.31](../questions/interview/interview-14-arrays-concat-string.md)** Συνένωση strings: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-14-arrays-concat-string`
- **[Α14.32](../questions/interview/interview-14-arrays-freq-letter.md)** Συχνότητες γραμμάτων: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-14-arrays-freq-letter`
- **[Α14.33](../questions/interview/interview-14-arrays-mystrcpy.md)** Η δική σας strcpy: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-14-arrays-mystrcpy`
- **[Α14.34](../questions/interview/interview-14-arrays-mystrlen.md)** Η δική σας strlen: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-14-arrays-mystrlen`
- **[Α14.35](../questions/interview/interview-14-arrays-reverse-string.md)** Αντιστροφή string: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-14-arrays-reverse-string`

## [Κεφάλαιο 15: Πολυπλοκότητα και Προεπεξεργαστής](../chapters/15-complexity-preprocessor/)

### Kahoot από το αμφιθέατρο (Κ15.1–Κ15.8)

- **[Κ15.1](../questions/kahoot/kahoot-seat-search-grid.md)** Γραμμική αναζήτηση σε αμφιθέατρο n × n: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★☆☆ · multiple-choice · 75% σωστές απαντήσεις · `kahoot-seat-search-grid`
- **[Κ15.2](../questions/kahoot/kahoot-define-macro.md)** Ορισμός μακροεντολής: Kahoot «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★☆☆ · multiple-choice · 74% σωστές απαντήσεις · `kahoot-define-macro`
- **[Κ15.3](../questions/kahoot/kahoot-big-o-worst-case.md)** Τι σημαίνει O(n): Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★★☆ · multiple-choice · 62% σωστές απαντήσεις · `kahoot-big-o-worst-case`
- **[Κ15.4](../questions/kahoot/kahoot-matrix-multiplication.md)** Πολυπλοκότητα πολλαπλασιασμού πινάκων: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★★☆ · multiple-choice · 49% σωστές απαντήσεις · `kahoot-matrix-multiplication`
- **[Κ15.5](../questions/kahoot/kahoot-count-set-bits.md)** Πολυπλοκότητα μέτρησης bit: Kahoot «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★★☆ · multiple-choice · 43% σωστές απαντήσεις · `kahoot-count-set-bits`
- **[Κ15.6](../questions/kahoot/kahoot-count-digits.md)** Πολυπλοκότητα μέτρησης ψηφίων: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★★★ · multiple-choice · 38% σωστές απαντήσεις · `kahoot-count-digits`
- **[Κ15.7](../questions/kahoot/kahoot-preprocessor-output.md)** Η έξοδος του προεπεξεργαστή: Kahoot «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» και «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★★★ · multiple-choice · 38% σωστές απαντήσεις · `kahoot-preprocessor-output`
- **[Κ15.8](../questions/kahoot/kahoot-big-o-sum-of-terms.md)** Πολυπλοκότητα O(n² + log n): Kahoot «Πολυπλοκότητα και άλλα» (διάλεξη 15) · ★★★ · multiple-choice · 36% σωστές απαντήσεις · `kahoot-big-o-sum-of-terms`

### Ζέσταμα: από τις διαφάνειες (Α15.1–Α15.15)

- **[Α15.1](../questions/slides/slides-lec15-complexity-atoi.md)** Πολυπλοκότητα της atoi: Διάλεξη 15, διαφάνεια 18 · ★☆☆ · short-answer · `slides-lec15-complexity-atoi`
- **[Α15.2](../questions/slides/slides-lec15-complexity-find-max-2d.md)** Πολυπλοκότητα εύρεσης μέγιστου σε πίνακα N x N: Διάλεξη 15, διαφάνεια 26 · ★☆☆ · short-answer · `slides-lec15-complexity-find-max-2d`
- **[Α15.3](../questions/slides/slides-lec15-complexity-grade.md)** Πολυπλοκότητα υπολογισμού βαθμολογίας: Διάλεξη 15, διαφάνεια 24 · ★☆☆ · short-answer · `slides-lec15-complexity-grade`
- **[Α15.4](../questions/slides/slides-lec15-complexity-malloc.md)** Πολυπλοκότητα δυναμικού πίνακα με malloc: Διάλεξη 15, διαφάνεια 22 · ★☆☆ · short-answer · `slides-lec15-complexity-malloc`
- **[Α15.5](../questions/slides/slides-lec15-complexity-odd-multiples-of-7.md)** Πολυπλοκότητα: γινόμενο περιττών πολλαπλασίων του 7: Διάλεξη 15, διαφάνεια 16 · ★☆☆ · short-answer · `slides-lec15-complexity-odd-multiples-of-7`
- **[Α15.6](../questions/slides/slides-lec15-complexity-strlen.md)** Πολυπλοκότητα της strlen: Διάλεξη 15, διαφάνεια 32 · ★☆☆ · short-answer · `slides-lec15-complexity-strlen`
- **[Α15.7](../questions/slides/slides-lec15-getchar-count.md)** Τι κάνει το πρόγραμμα με την getchar: Διάλεξη 15, διαφάνεια 20 · ★☆☆ · trace · `slides-lec15-getchar-count`
- **[Α15.8](../questions/slides/slides-lec15-macro-prod.md)** Τι επιστρέφει το πρόγραμμα με τη μακροεντολή PROD: Διάλεξη 15, διαφάνεια 50 · ★☆☆ · trace · `slides-lec15-macro-prod`
- **[Α15.9](../questions/slides/slides-lec15-preprocess-if-else.md)** Σε τι προεπεξεργάζεται το #if 0: Διάλεξη 15, διαφάνεια 53 · ★☆☆ · trace · `slides-lec15-preprocess-if-else`
- **[Α15.10](../questions/slides/slides-lec15-complexity-factorial.md)** Πολυπλοκότητα του αναδρομικού παραγοντικού: Διάλεξη 15, διαφάνεια 28 · ★★☆ · short-answer · `slides-lec15-complexity-factorial`
- **[Α15.11](../questions/slides/slides-lec15-complexity-fibonacci.md)** Πολυπλοκότητα του αναδρομικού Fibonacci: Διάλεξη 15, διαφάνεια 30 · ★★☆ · short-answer · `slides-lec15-complexity-fibonacci`
- **[Α15.12](../questions/slides/slides-lec15-complexity-mirror.md)** Πολυπλοκότητα εύρεσης κατόπτρου ακεραίου: Διάλεξη 15, διαφάνεια 40 · ★★☆ · short-answer · `slides-lec15-complexity-mirror`
- **[Α15.13](../questions/slides/slides-lec15-complexity-perfect-squares.md)** Άθροισμα τέλειων τετραγώνων: δύο εκδοχές: Διάλεξη 15, διαφάνεια 36 · ★★☆ · short-answer · `slides-lec15-complexity-perfect-squares`
- **[Α15.14](../questions/slides/slides-lec15-complexity-strcmp.md)** Πολυπλοκότητα της strcmp: Διάλεξη 15, διαφάνεια 34 · ★★☆ · short-answer · `slides-lec15-complexity-strcmp`
- **[Α15.15](../questions/slides/slides-lec15-prime-complexity.md)** Πολυπλοκότητα ελέγχου αν ένας αριθμός είναι πρώτος: Διάλεξη 15, διαφάνεια 42 · ★★☆ · short-answer · `slides-lec15-prime-complexity`

### Εργασίες (Α15.16–Α15.17)

- **[Α15.16](../questions/homework/hw-2023-hw1-mirror.md)** Κατοπτρικά Πρώτα Τετράγωνα: Εργασία 1 (2023-24), Άσκηση 2 · ★★★ · programming · `hw-2023-hw1-mirror`
- **[Α15.17](../questions/homework/hw-2024-hw1-factor.md)** Παραγοντοποίηση ημιπρώτων (factor): Εργασία 1 (2024-25), Άσκηση 3 (Bonus) · ★★★ · programming · `hw-2024-hw1-factor`

### Θέματα εξετάσεων (Α15.18–Α15.19)

- **[Α15.18](../questions/exams/exam-2025-dec-q3.md)** Υπολογίζοντας Δυναμοσύνολα - powerset: Κατατακτήριες Δεκεμβρίου 2025, Θέμα 3 · ★★☆ · programming · `exam-2025-dec-q3`
- **[Α15.19](../questions/exams/exam-2023-fall-ex7-q3.md)** Δίδυμοι Πρώτοι: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #7 (Star Wars Themed), Θέμα 3 · ★★★ · programming · `exam-2023-fall-ex7-q3`

## [Κεφάλαιο 16: Επίλυση Προβλημάτων #2](../chapters/16-problem-solving-2/)

### Ζέσταμα: από τις διαφάνειες (Α16.1–Α16.15)

- **[Α16.1](../questions/slides/slides-lec16-average-complexity.md)** Μέσος όρος πίνακα και πολυπλοκότητα: Διάλεξη 16, διαφάνειες 8–9 · ★☆☆ · programming · `slides-lec16-average-complexity`
- **[Α16.2](../questions/slides/slides-lec16-find-complexity.md)** Αναζήτηση σε πίνακα και πολυπλοκότητα: Διάλεξη 16, διαφάνειες 10 και 15 · ★☆☆ · programming · `slides-lec16-find-complexity`
- **[Α16.3](../questions/slides/slides-lec16-get-two-chars.md)** Η συνάρτηση get_two_chars: Διάλεξη 16, διαφάνεια 20 · ★☆☆ · programming · `slides-lec16-get-two-chars`
- **[Α16.4](../questions/slides/slides-lec16-palindrome-number.md)** Παλινδρομικός αριθμός: Διάλεξη 16, διαφάνεια 21 · ★☆☆ · programming · `slides-lec16-palindrome-number`
- **[Α16.5](../questions/slides/slides-lec16-reverse-digits.md)** Αντιστροφή ψηφίων αριθμού: Διάλεξη 16, διαφάνεια 13 · ★☆☆ · programming · `slides-lec16-reverse-digits`
- **[Α16.6](../questions/slides/slides-lec16-search-2d.md)** yes αν ένα στοιχείο υπάρχει σε δισδιάστατο πίνακα: Διάλεξη 16, διαφάνεια 24 · ★☆☆ · programming · `slides-lec16-search-2d`
- **[Α16.7](../questions/slides/slides-lec16-swap.md)** Η συνάρτηση swap: Διάλεξη 16, διαφάνειες 22–23 · ★☆☆ · programming · `slides-lec16-swap`
- **[Α16.8](../questions/slides/slides-lec16-why-practice.md)** Γιατί εξάσκηση στην επίλυση προβλημάτων;: Διάλεξη 16, διαφάνειες 5–6 · ★☆☆ · short-answer · `slides-lec16-why-practice`
- **[Α16.9](../questions/slides/slides-lec16-atoi.md)** Η atoi και τι μπορεί να πάει στραβά: Διάλεξη 16, διαφάνειες 16–17 · ★★☆ · programming · `slides-lec16-atoi`
- **[Α16.10](../questions/slides/slides-lec16-char-pointer-arrays.md)** char *array[], char **array και char array[10][10]: Διάλεξη 16, διαφάνεια 19 · ★★☆ · short-answer · `slides-lec16-char-pointer-arrays`
- **[Α16.11](../questions/slides/slides-lec16-fibonacci-efficient.md)** Αποδοτική αναδρομική Fibonacci: Διάλεξη 16, διαφάνεια 26 · ★★☆ · programming · `slides-lec16-fibonacci-efficient`
- **[Α16.12](../questions/slides/slides-lec16-find-duplicate.md)** Το στοιχείο που υπάρχει δύο φορές: Διάλεξη 16, διαφάνεια 11 · ★★☆ · programming · `slides-lec16-find-duplicate`
- **[Α16.13](../questions/slides/slides-lec16-heap-2d-array.md)** Δισδιάστατος πίνακας στον σωρό: Διάλεξη 16, διαφάνεια 25 · ★★☆ · programming · `slides-lec16-heap-2d-array`
- **[Α16.14](../questions/slides/slides-lec16-single-unpaired.md)** Το στοιχείο χωρίς ζευγάρι: Διάλεξη 16, διαφάνεια 14 · ★★☆ · programming · `slides-lec16-single-unpaired`
- **[Α16.15](../questions/slides/slides-lec16-sum-perfect-squares.md)** Άθροισμα τέλειων τετραγώνων σε διάστημα: Διάλεξη 16, διαφάνεια 18 · ★★☆ · programming · `slides-lec16-sum-perfect-squares`

### Εργαστήριο (Α16.16–Α16.17)

- **[Α16.16](../questions/labs/lab-lab05-ladder.md)** Σκαλί-σκαλί (Παλιό θέμα, Προαιρετικό): Εργαστήριο 5, Άσκηση 3 · ★★★ · programming · `lab-lab05-ladder`
- **[Α16.17](../questions/labs/lab-lab07-olaf.md)** Χτίζοντας έναν χιονάνθρωπο (Παλιό θέμα): Εργαστήριο 7, Άσκηση 4 · ★★★ · programming · `lab-lab07-olaf`

### Εργασίες (Α16.18)

- **[Α16.18](../questions/homework/hw-2025-bonus0-stergios.md)** Ο Γρίφος του Στέργιου: Bonus #0 (2025-26, προαιρετική) · ★★★ · programming · `hw-2025-bonus0-stergios`

### Θέματα εξετάσεων (Α16.19–Α16.27)

- **[Α16.19](../questions/exams/exam-2023-dec-q2.md)** Εαυτοί Αριθμοί: Κατατακτήριες Δεκεμβρίου 2023, Θέμα 2 · ★★☆ · programming · `exam-2023-dec-q2`
- **[Α16.20](../questions/exams/exam-2023-fall-ex0-q4.md)** Αγαπήσιμοι Αριθμοί: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #0 (Valentine's Themed), Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex0-q4`
- **[Α16.21](../questions/exams/exam-2023-fall-ex11-q4.md)** Clyde Πρώτοι: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #11, Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex11-q4`
- **[Α16.22](../questions/exams/exam-2023-fall-ex12-q4.md)** Εαυτοί Αριθμοί: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #12, Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex12-q4`
- **[Α16.23](../questions/exams/exam-2023-fall-ex13-q4.md)** Τυχεροί Αριθμοί: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #13, Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex13-q4`
- **[Α16.24](../questions/exams/exam-2024-dec-q2.md)** Οι Καλύτεροι Αριθμοί, Παμψηφεί: Κατατακτήριες Δεκεμβρίου 2024, Θέμα 2 · ★★☆ · programming · `exam-2024-dec-q2`
- **[Α16.25](../questions/exams/exam-2025-dec-q2.md)** Οι Αριθμοί Kaprekar - kaprekar: Κατατακτήριες Δεκεμβρίου 2025, Θέμα 2 · ★★☆ · programming · `exam-2025-dec-q2`
- **[Α16.26](../questions/exams/exam-2023-fall-ex3-q4.md)** Χτίζοντας έναν Χιονάνθρωπο: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #3 (Frozen Themed), Θέμα 4 · ★★★ · programming · `exam-2023-fall-ex3-q4`
- **[Α16.27](../questions/exams/exam-2025-jan-q6.md)** Μετρώντας τα Αστέρια - stars: Εξέταση Ιανουαρίου 2025, Θέμα 6 · ★★★ · programming · `exam-2025-jan-q6`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α16.28–Α16.30)

- **[Α16.28](../questions/interview/interview-16-algorithms-find-duplicate.md)** Το διπλό στοιχείο: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-16-algorithms-find-duplicate`
- **[Α16.29](../questions/interview/interview-16-algorithms-find-unique.md)** Το στοιχείο χωρίς ζευγάρι: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-16-algorithms-find-unique`
- **[Α16.30](../questions/interview/interview-16-pointers-get-two-chars.md)** Η get_two_chars: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-16-pointers-get-two-chars`

## [Κεφάλαιο 17: Δυαδική Αναζήτηση και Ταξινόμηση](../chapters/17-binary-search-sorting/)

### Kahoot από το αμφιθέατρο (Κ17.1–Κ17.8)

- **[Κ17.1](../questions/kahoot/kahoot-binary-search-unsorted.md)** Δυαδική αναζήτηση σε μη ταξινομημένο πίνακα: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★☆☆ · multiple-choice · 94% σωστές απαντήσεις · `kahoot-binary-search-unsorted`
- **[Κ17.2](../questions/kahoot/kahoot-linear-vs-binary-search.md)** Αναζήτηση σε μη ταξινομημένο πίνακα: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) και «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» · ★☆☆ · multiple-choice · 85% σωστές απαντήσεις · `kahoot-linear-vs-binary-search`
- **[Κ17.3](../questions/kahoot/kahoot-bubblesort-complexity.md)** Πολυπλοκότητα της bubblesort: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★☆☆ · multiple-choice · 75% σωστές απαντήσεις · `kahoot-bubblesort-complexity`
- **[Κ17.4](../questions/kahoot/kahoot-sort-million-ints.md)** Ταξινόμηση ενός εκατομμυρίου ακεραίων: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) και «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» · ★★☆ · multiple-choice · 68% σωστές απαντήσεις · `kahoot-sort-million-ints`
- **[Κ17.5](../questions/kahoot/kahoot-quicksort-average.md)** Μέση πολυπλοκότητα της quicksort: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★★☆ · multiple-choice · 66% σωστές απαντήσεις · `kahoot-quicksort-average`
- **[Κ17.6](../questions/kahoot/kahoot-binary-search-steps.md)** Βήματα δυαδικής αναζήτησης σε 2^50 στοιχεία: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) και «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» · ★★☆ · multiple-choice · 52% σωστές απαντήσεις · `kahoot-binary-search-steps`
- **[Κ17.7](../questions/kahoot/kahoot-find-seat-sorted.md)** Αναζήτηση αριθμημένης θέσης σε αίθουσα: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) και «Δυαδική Αναζήτηση, Ταξινόμηση, Πολυπλοκότητα και άλλα» · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-find-seat-sorted`
- **[Κ17.8](../questions/kahoot/kahoot-sort-worst-case.md)** Η πιο γρήγορη ταξινόμηση στη χειρότερη περίπτωση: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★★★ · multiple-choice · 28% σωστές απαντήσεις · `kahoot-sort-worst-case`

### Ζέσταμα: από τις διαφάνειες (Α17.1–Α17.9)

- **[Α17.1](../questions/slides/slides-lec17-binary-search-complexity.md)** Πολυπλοκότητα της δυαδικής αναζήτησης: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 18 · ★☆☆ · short-answer · `slides-lec17-binary-search-complexity`
- **[Α17.2](../questions/slides/slides-lec17-faster-than-linear.md)** Γρηγορότερα από O(n);: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 11 · ★☆☆ · short-answer · `slides-lec17-faster-than-linear`
- **[Α17.3](../questions/slides/slides-lec17-guess-billion.md)** Κρυμμένος αριθμός έως 10^9: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 6 · ★☆☆ · short-answer · `slides-lec17-guess-billion`
- **[Α17.4](../questions/slides/slides-lec17-instagram.md)** Αναζήτηση χρήστη στο Instagram: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 19 · ★☆☆ · short-answer · `slides-lec17-instagram`
- **[Α17.5](../questions/slides/slides-lec17-linear-search.md)** Αναζήτηση σε πίνακα 100 ακεραίων: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 9 · ★☆☆ · programming · `slides-lec17-linear-search`
- **[Α17.6](../questions/slides/slides-lec17-swap.md)** Η συνάρτηση swap: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 21 · ★☆☆ · programming · `slides-lec17-swap`
- **[Α17.7](../questions/slides/slides-lec17-binary-search.md)** Δυαδική αναζήτηση σε ταξινομημένο πίνακα: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 14 · ★★☆ · programming · `slides-lec17-binary-search`
- **[Α17.8](../questions/slides/slides-lec17-binary-search-bug.md)** Το σφάλμα της δυαδικής αναζήτησης: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 16 · ★★☆ · debug · `slides-lec17-binary-search-bug`
- **[Α17.9](../questions/slides/slides-lec17-guess-100.md)** Ο γρίφος του κρυμμένου αριθμού: Διάλεξη 17: Δυαδική Αναζήτηση και Ταξινόμηση, διαφάνεια 5 · ★★☆ · short-answer · `slides-lec17-guess-100`

### Θέματα εξετάσεων (Α17.10–Α17.14)

- **[Α17.10](../questions/exams/exam-2024-sep-q2.md)** Η συνάρτηση what: Εξέταση Σεπτεμβρίου 2024, Θέμα 2 · ★☆☆ · trace · `exam-2024-sep-q2`
- **[Α17.11](../questions/exams/exam-2023-fall-ex10-q4.md)** Πλησιάζοντας στον Στόχο: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #10, Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex10-q4`
- **[Α17.12](../questions/exams/exam-2024-sep-q3.md)** Εύρεση μηδενός σε πίνακα: Εξέταση Σεπτεμβρίου 2024, Θέμα 3 · ★★☆ · programming · `exam-2024-sep-q3`
- **[Α17.13](../questions/exams/exam-2026-jan-q2.md)** Η συνάρτηση compute: Εξέταση Ιανουαρίου 2026, Θέμα 2 · ★★☆ · trace · `exam-2026-jan-q2`
- **[Α17.14](../questions/exams/exam-2026-midterm-ex7-q2.md)** Ταξινόμηση 0, 1 και 2: Πρόοδος Δεκεμβρίου 2026, Σειρά 7, Θέμα 2 · ★★☆ · programming · `exam-2026-midterm-ex7-q2`

### Τράπεζα θεμάτων τεχνικής συνέντευξης (Α17.15)

- **[Α17.15](../questions/interview/interview-17-algorithms-popular-element.md)** Δημοφιλές στοιχείο: Τράπεζα θεμάτων τεχνικής συνέντευξης 2026 · ★☆☆ · programming · `interview-17-algorithms-popular-element`

## [Κεφάλαιο 18: Ταξινόμηση και Δεδομένα Εισόδου #2](../chapters/18-sorting-input-2/)

### Kahoot από το αμφιθέατρο (Κ18.1–Κ18.5)

- **[Κ18.1](../questions/kahoot/kahoot-stdin-vs-files.md)** stdin και αρχεία: Kahoot «Δομές + Αρχεία», «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★☆☆ · multiple-choice · 84% σωστές απαντήσεις · `kahoot-stdin-vs-files`
- **[Κ18.2](../questions/kahoot/kahoot-little-endian-read.md)** Ανάγνωση int σε little endian: Kahoot «Δομές + Αρχεία» · ★★☆ · multiple-choice · 62% σωστές απαντήσεις · `kahoot-little-endian-read`
- **[Κ18.3](../questions/kahoot/kahoot-stderr-fd.md)** Ο file descriptor του stderr: Kahoot «Δομές + Αρχεία», «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★★☆ · multiple-choice · 51% σωστές απαντήσεις · `kahoot-stderr-fd`
- **[Κ18.4](../questions/kahoot/kahoot-fopen-failure.md)** Αποτυχία της fopen: Kahoot «Δομές + Αρχεία» · ★★☆ · multiple-choice · 50% σωστές απαντήσεις · `kahoot-fopen-failure`
- **[Κ18.5](../questions/kahoot/kahoot-qsort-compare-ascending.md)** Συνάρτηση σύγκρισης για αύξουσα ταξινόμηση: Kahoot «Ταξινόμηση και Δομές» · ★★★ · multiple-choice · 12% σωστές απαντήσεις · `kahoot-qsort-compare-ascending`

### Ζέσταμα: από τις διαφάνειες (Α18.1–Α18.6)

- **[Α18.1](../questions/slides/slides-lec18-2d-sizeof.md)** Μέγεθος δισδιάστατου πίνακα και μιας γραμμής του: Διάλεξη 18, διαφάνεια 3 · ★☆☆ · short-answer · `slides-lec18-2d-sizeof`
- **[Α18.2](../questions/slides/slides-lec18-fopen-fail.md)** Γιατί μπορεί να αποτύχει η fopen;: Διάλεξη 18, διαφάνειες 43–44 · ★☆☆ · short-answer · `slides-lec18-fopen-fail`
- **[Α18.3](../questions/slides/slides-lec18-hypotenuse.md)** Υποτείνουσα με scanf: Διάλεξη 18, διαφάνειες 29–30 · ★☆☆ · trace · `slides-lec18-hypotenuse`
- **[Α18.4](../questions/slides/slides-lec18-stderr-redirect.md)** Ανακατεύθυνση της stderr: Διάλεξη 18, διαφάνεια 56 · ★☆☆ · tooling · `slides-lec18-stderr-redirect`
- **[Α18.5](../questions/slides/slides-lec18-fread-int.md)** Ακέραιοι από αρχείο κειμένου με fread: Διάλεξη 18, διαφάνειες 50–51 · ★★☆ · trace · `slides-lec18-fread-int`
- **[Α18.6](../questions/slides/slides-lec18-scanf-string.md)** Μια λέξη σε char[7] με scanf: Διάλεξη 18, διαφάνειες 31–35 · ★★☆ · debug · `slides-lec18-scanf-string`

### Εργαστήριο (Α18.7–Α18.10)

- **[Α18.7](../questions/labs/lab-lab10-count.md)** Μέτρηση στατιστικών αρχείων: Εργαστήριο 10, Άσκηση 4 · ★☆☆ · programming · `lab-lab10-count`
- **[Α18.8](../questions/labs/lab-lab10-filediff.md)** Σύγκριση αρχείων: Εργαστήριο 10, Άσκηση 3 · ★☆☆ · programming · `lab-lab10-filediff`
- **[Α18.9](../questions/labs/lab-lab10-bgrades.md)** Δυαδικά αρχεία: Εργαστήριο 10, Άσκηση 2 · ★★☆ · programming · `lab-lab10-bgrades`
- **[Α18.10](../questions/labs/lab-lab10-more.md)** Αρχεία κειμένου: Εργαστήριο 10, Άσκηση 1 · ★★☆ · programming · `lab-lab10-more`

### Εργασίες (Α18.11)

- **[Α18.11](../questions/homework/hw-2024-hw2-future.md)** Προβλέποντας το Μέλλον (future): Εργασία 2 (2024-25), Άσκηση 1 · ★★☆ · programming · `hw-2024-hw2-future`

### Θέματα εξετάσεων (Α18.12–Α18.23)

- **[Α18.12](../questions/exams/exam-2023-fall-ex7-q2.md)** Κρυφό Μήνυμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #7 (Star Wars Themed), Θέμα 2 · ★☆☆ · programming · `exam-2023-fall-ex7-q2`
- **[Α18.13](../questions/exams/exam-2023-fall-ex7-q4.md)** Κόψιμο Αρχείων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #7 (Star Wars Themed), Θέμα 4 · ★☆☆ · programming · `exam-2023-fall-ex7-q4`
- **[Α18.14](../questions/exams/exam-2023-fall-ex9-q1.md)** Έλεγχος Εκτελέσιμου: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #9, Θέμα 1 · ★☆☆ · programming · `exam-2023-fall-ex9-q1`
- **[Α18.15](../questions/exams/exam-2023-fall-ex10-q3.md)** Κρυμμένο Μήνυμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #10, Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex10-q3`
- **[Α18.16](../questions/exams/exam-2023-fall-ex14-q3.md)** Μετρήσεις Θερμοκρασίας: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #14, Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex14-q3`
- **[Α18.17](../questions/exams/exam-2023-fall-ex4-q4.md)** Αλλαγή Μεγέθους: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #4 (Rick Astley Themed), Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex4-q4`
- **[Α18.18](../questions/exams/exam-2023-fall-ex5-q3.md)** Επιλογή: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #5 (HP Themed), Θέμα 3 · ★★☆ · programming · `exam-2023-fall-ex5-q3`
- **[Α18.19](../questions/exams/exam-2023-fall-ex6-q4.md)** Ταξινόμηση Αρχείων Καταγραφής: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #6 (Crypto Themed), Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex6-q4`
- **[Α18.20](../questions/exams/exam-2023-fall-ex0-q3.md)** Καλύτερο Ταίριασμα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #0 (Valentine's Themed), Θέμα 3 · ★★★ · programming · `exam-2023-fall-ex0-q3`
- **[Α18.21](../questions/exams/exam-2023-fall-ex15-q3.md)** Ταξινομώντας τα Άλματα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #15, Θέμα 3 · ★★★ · programming · `exam-2023-fall-ex15-q3`
- **[Α18.22](../questions/exams/exam-2023-fall-ex2-q3.md)** Μίνι Βάση Δεδομένων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #2 (Pokémon Themed), Θέμα 3 · ★★★ · programming · `exam-2023-fall-ex2-q3`
- **[Α18.23](../questions/exams/exam-2023-fall-ex8-q4.md)** Ταξινόμηση Πακέτων: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #8, Θέμα 4 · ★★★ · programming · `exam-2023-fall-ex8-q4`

## [Κεφάλαιο 19: Δομές](../chapters/19-structs/)

### Kahoot από το αμφιθέατρο (Κ19.1–Κ19.9)

- **[Κ19.1](../questions/kahoot/kahoot-custom-types.md)** Δικοί μας τύποι: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★☆☆ · multiple-choice · 81% σωστές απαντήσεις · `kahoot-custom-types`
- **[Κ19.2](../questions/kahoot/kahoot-typedef-purpose.md)** Σε τι χρησιμεύει το typedef: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★☆☆ · multiple-choice · 79% σωστές απαντήσεις · `kahoot-typedef-purpose`
- **[Κ19.3](../questions/kahoot/kahoot-struct-uninitialized.md)** Δομή χωρίς αρχικοποίηση: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★☆☆ · multiple-choice · 74% σωστές απαντήσεις · `kahoot-struct-uninitialized`
- **[Κ19.4](../questions/kahoot/kahoot-typedef-array-size.md)** sizeof ενός typedef πίνακα: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★★☆ · multiple-choice · 66% σωστές απαντήσεις · `kahoot-typedef-array-size`
- **[Κ19.5](../questions/kahoot/kahoot-struct-comparison.md)** Σύγκριση δομών με ==: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★★☆ · multiple-choice · 57% σωστές απαντήσεις · `kahoot-struct-comparison`
- **[Κ19.6](../questions/kahoot/kahoot-struct-padding-size.md)** Μέγεθος δομής και padding: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★★☆ · multiple-choice · 52% σωστές απαντήσεις · `kahoot-struct-padding-size`
- **[Κ19.7](../questions/kahoot/kahoot-struct-assignment.md)** Ανάθεση δομών: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★★☆ · multiple-choice · 49% σωστές απαντήσεις · `kahoot-struct-assignment`
- **[Κ19.8](../questions/kahoot/kahoot-arrow-operator.md)** Ο τελεστής ->: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-arrow-operator`
- **[Κ19.9](../questions/kahoot/kahoot-struct-partial-init.md)** Μερική αρχικοποίηση δομής: Kahoot «Δομές + Αρχεία», «Ταξινόμηση και Δομές» · ★★☆ · multiple-choice · 42% σωστές απαντήσεις · `kahoot-struct-partial-init`

### Ζέσταμα: από τις διαφάνειες (Α19.1–Α19.8)

- **[Α19.1](../questions/slides/slides-lec19-field-assignment.md)** Ανάθεση και χρήση πεδίων δομής: Διάλεξη 18, διαφάνειες 30–31 · ★☆☆ · trace · `slides-lec19-field-assignment`
- **[Α19.2](../questions/slides/slides-lec19-many-students.md)** Πώς αναπαριστούμε 100 φοιτητές;: Διάλεξη 18, διαφάνειες 24–25 · ★☆☆ · short-answer · `slides-lec19-many-students`
- **[Α19.3](../questions/slides/slides-lec19-struct-assign.md)** Ανάθεση με δομές: Διάλεξη 18, διαφάνειες 47–48 · ★☆☆ · trace · `slides-lec19-struct-assign`
- **[Α19.4](../questions/slides/slides-lec19-struct-compare.md)** Σύγκριση με δομές: Διάλεξη 18, διαφάνεια 50 · ★☆☆ · short-answer · `slides-lec19-struct-compare`
- **[Α19.5](../questions/slides/slides-lec19-date-pointers.md)** Δείκτες σε δομές: διαφορά ημερομηνιών: Διάλεξη 18, διαφάνειες 60–61 · ★★☆ · trace · `slides-lec19-date-pointers`
- **[Α19.6](../questions/slides/slides-lec19-padding-interleaved.md)** Padding: η σειρά των πεδίων μετράει: Διάλεξη 18, διαφάνειες 43–45 · ★★☆ · trace · `slides-lec19-padding-interleaved`
- **[Α19.7](../questions/slides/slides-lec19-padding-pixel.md)** Padding: το μέγεθος ενός pixel: Διάλεξη 18, διαφάνειες 40–42 · ★★☆ · trace · `slides-lec19-padding-pixel`
- **[Α19.8](../questions/slides/slides-lec19-sizeof-student.md)** Το μέγεθος του struct student: Διάλεξη 18, διαφάνειες 38–39, 46 · ★★☆ · trace · `slides-lec19-sizeof-student`

### Εργαστήριο (Α19.9–Α19.10)

- **[Α19.9](../questions/labs/lab-lab09-point.md)** Δομές και συναρτήσεις: Εργαστήριο 9, Άσκηση 1 · ★☆☆ · programming · `lab-lab09-point`
- **[Α19.10](../questions/labs/lab-lab09-person.md)** Δομές και δείκτες: Εργαστήριο 9, Άσκηση 2 · ★★☆ · programming · `lab-lab09-person`

### Θέματα εξετάσεων (Α19.11–Α19.12)

- **[Α19.11](../questions/exams/exam-2023-fall-ex13-q3.md)** Πρωτάθλημα: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #13, Θέμα 3 · ★★★ · programming · `exam-2023-fall-ex13-q3`
- **[Α19.12](../questions/exams/exam-2026-jun-q4.md)** World Cup 2026: Εξέταση Ιουνίου 2026, Θέμα 4 · ★★★ · programming · `exam-2026-jun-q4`

## [Κεφάλαιο 20: Προχωρημένες Δομές](../chapters/20-advanced-structs/)

### Kahoot από το αμφιθέατρο (Κ20.1–Κ20.8)

- **[Κ20.1](../questions/kahoot/kahoot-node-binary-tree.md)** Κόμβος με left και right: Kahoot «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 67% σωστές απαντήσεις · `kahoot-node-binary-tree`
- **[Κ20.2](../questions/kahoot/kahoot-union-purpose.md)** Σε τι χρησιμεύει η ένωση: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 65% σωστές απαντήσεις · `kahoot-union-purpose`
- **[Κ20.3](../questions/kahoot/kahoot-struct-vs-union.md)** Δομή ή ένωση;: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 63% σωστές απαντήσεις · `kahoot-struct-vs-union`
- **[Κ20.4](../questions/kahoot/kahoot-self-referential-struct.md)** Αυτοαναφορική δομή: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 56% σωστές απαντήσεις · `kahoot-self-referential-struct`
- **[Κ20.5](../questions/kahoot/kahoot-node-linked-list.md)** Κόμβος με next: Kahoot «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 52% σωστές απαντήσεις · `kahoot-node-linked-list`
- **[Κ20.6](../questions/kahoot/kahoot-enum-values.md)** Τιμές απαρίθμησης: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 48% σωστές απαντήσεις · `kahoot-enum-values`
- **[Κ20.7](../questions/kahoot/kahoot-bitfield-limits.md)** Περιορισμοί πεδίων bit: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 44% σωστές απαντήσεις · `kahoot-bitfield-limits`
- **[Κ20.8](../questions/kahoot/kahoot-union-size.md)** Μέγεθος ένωσης: Kahoot «Προχωρημένες Δομές» (διάλεξη 20), «Προχωρημένες Δομές #2» · ★★★ · multiple-choice · 36% σωστές απαντήσεις · `kahoot-union-size`

### Ζέσταμα: από τις διαφάνειες (Α20.1–Α20.13)

- **[Α20.1](../questions/slides/slides-lec20-bitfield-sizeof.md)** Μέγεθος δομής με πεδία bit: Διάλεξη 19, διαφάνεια 16 · ★☆☆ · trace · `slides-lec20-bitfield-sizeof`
- **[Α20.2](../questions/slides/slides-lec20-enum-loop.md)** Βρόχος με απαρίθμηση: Διάλεξη 19, διαφάνεια 36 · ★☆☆ · trace · `slides-lec20-enum-loop`
- **[Α20.3](../questions/slides/slides-lec20-enum-values.md)** Τιμές απαρίθμησης: Διάλεξη 19, διαφάνεια 34 · ★☆☆ · trace · `slides-lec20-enum-values`
- **[Α20.4](../questions/slides/slides-lec20-family-tree.md)** Γενεαλογικό δέντρο: Διάλεξη 20, διαφάνεια 22 · ★☆☆ · short-answer · `slides-lec20-family-tree`
- **[Α20.5](../questions/slides/slides-lec20-folder-parent.md)** Γονικοί φάκελοι: Διάλεξη 20, διαφάνεια 12 · ★☆☆ · trace · `slides-lec20-folder-parent`
- **[Α20.6](../questions/slides/slides-lec20-folder-struct.md)** Δομή για φάκελο: Διάλεξη 20, διαφάνεια 10 · ★☆☆ · short-answer · `slides-lec20-folder-struct`
- **[Α20.7](../questions/slides/slides-lec20-list-layout.md)** Η διάταξη των φακέλων: Διάλεξη 20, διαφάνεια 17 · ★☆☆ · short-answer · `slides-lec20-list-layout`
- **[Α20.8](../questions/slides/slides-lec20-bitfield-assign.md)** Ανάθεση σε πεδία bit: Διάλεξη 19, διαφάνεια 21 · ★★☆ · trace · `slides-lec20-bitfield-assign`
- **[Α20.9](../questions/slides/slides-lec20-filesystem-children.md)** Σύστημα αρχείων με υποφακέλους: Διάλεξη 20, διαφάνεια 26 · ★★☆ · short-answer · `slides-lec20-filesystem-children`
- **[Α20.10](../questions/slides/slides-lec20-folder-iterate.md)** Διάσχιση φακέλων: Διάλεξη 20, διαφάνεια 14 · ★★☆ · trace · `slides-lec20-folder-iterate`
- **[Α20.11](../questions/slides/slides-lec20-union-size.md)** Χρήση ένωσης και μέγεθος: Διάλεξη 19, διαφάνεια 28 · ★★☆ · trace · `slides-lec20-union-size`
- **[Α20.12](../questions/slides/slides-lec20-graph-map.md)** Χάρτης ως γράφος: Διάλεξη 20, διαφάνεια 25 · ★★★ · short-answer · `slides-lec20-graph-map`
- **[Α20.13](../questions/slides/slides-lec20-quine.md)** Ένα πρόγραμμα που τυπώνει τον εαυτό του (quine): Διάλεξη 20, διαφάνεια 5 · ★★★ · programming · `slides-lec20-quine`

## [Κεφάλαιο 21: Λίστες και Δέντρα](../chapters/21-lists-trees/)

### Kahoot από το αμφιθέατρο (Κ21.1–Κ21.3)

- **[Κ21.1](../questions/kahoot/kahoot-list-use-after-free.md)** Ανάγνωση διαγραμμένου στοιχείου: Kahoot «Λίστες, Δέντρα and Beyond» · ★☆☆ · multiple-choice · 92% σωστές απαντήσεις · `kahoot-list-use-after-free`
- **[Κ21.2](../questions/kahoot/kahoot-valgrind.md)** Εργαλείο για memory leaks: Kahoot «Δυαδική Αναζήτηση και Ταξινόμηση» (διάλεξη 17) · ★☆☆ · multiple-choice · 86% σωστές απαντήσεις · `kahoot-valgrind`
- **[Κ21.3](../questions/kahoot/kahoot-list-insert-middle.md)** Εισαγωγή στη μέση λίστας: Kahoot «Λίστες, Δέντρα and Beyond» · ★★★ · multiple-choice · 39% σωστές απαντήσεις · `kahoot-list-insert-middle`

### Ζέσταμα: από τις διαφάνειες (Α21.1–Α21.6)

- **[Α21.1](../questions/slides/slides-lec21-insert-how.md)** Προσθήκη στοιχείου σε λίστα: Διάλεξη 20, διαφάνειες 33–34 · ★☆☆ · short-answer · `slides-lec21-insert-how`
- **[Α21.2](../questions/slides/slides-lec21-insert-output.md)** Τι τυπώνει η εισαγωγή σε λίστα;: Διάλεξη 20, διαφάνειες 35–38 · ★☆☆ · trace · `slides-lec21-insert-output`
- **[Α21.3](../questions/slides/slides-lec21-recursive-length.md)** Αναδρομικό μήκος λίστας: Διάλεξη 20, διαφάνεια 40 · ★☆☆ · programming · `slides-lec21-recursive-length`
- **[Α21.4](../questions/slides/slides-lec21-delete-how.md)** Αφαίρεση στοιχείου από λίστα: Διάλεξη 20, διαφάνειες 45–47 · ★★☆ · short-answer · `slides-lec21-delete-how`
- **[Α21.5](../questions/slides/slides-lec21-find-output.md)** Τι τυπώνει η find σε λίστα;: Διάλεξη 20, διαφάνειες 43–44 · ★★☆ · trace · `slides-lec21-find-output`
- **[Α21.6](../questions/slides/slides-lec21-length-complexity.md)** Πολυπλοκότητα του μήκους λίστας: Διάλεξη 20, διαφάνειες 41–42 · ★★☆ · short-answer · `slides-lec21-length-complexity`

### Εργαστήριο (Α21.7)

- **[Α21.7](../questions/labs/lab-lab09-grades.md)** Συνδεδεμένες λίστες: Εργαστήριο 9, Άσκηση 3 · ★★☆ · programming · `lab-lab09-grades`

### Θέματα εξετάσεων (Α21.8–Α21.10)

- **[Α21.8](../questions/exams/exam-2024-sep-q5.md)** Αντιστροφή λίστας: Εξέταση Σεπτεμβρίου 2024, Θέμα 5 · ★★☆ · programming · `exam-2024-sep-q5`
- **[Α21.9](../questions/exams/exam-2025-sep-q4.md)** Μεσαίο Στοιχείο Λίστας: Εξέταση Σεπτεμβρίου 2025, Θέμα 4 · ★★☆ · programming · `exam-2025-sep-q4`
- **[Α21.10](../questions/exams/exam-2026-sep-q4.md)** Ν-οστό Στοιχείο Λίστας: Εξέταση Σεπτεμβρίου 2026, Θέμα 4 · ★★☆ · programming · `exam-2026-sep-q4`

## [Κεφάλαιο 22: Δέντρα](../chapters/22-trees/)

### Kahoot από το αμφιθέατρο (Κ22.1–Κ22.9)

- **[Κ22.1](../questions/kahoot/kahoot-perfect-tree-nodes.md)** Κόμβοι τέλειου δυαδικού δέντρου: Kahoot «Λίστες, Δέντρα and Beyond» · ★☆☆ · multiple-choice · 81% σωστές απαντήσεις · `kahoot-perfect-tree-nodes`
- **[Κ22.2](../questions/kahoot/kahoot-best-search-algorithm.md)** Ο καλύτερος αλγόριθμος αναζήτησης: Kahoot «Λίστες, Δέντρα and Beyond» · ★☆☆ · multiple-choice · 75% σωστές απαντήσεις · `kahoot-best-search-algorithm`
- **[Κ22.3](../questions/kahoot/kahoot-bst-sorted-traversal.md)** Ταξινομημένη εκτύπωση BST: Kahoot «Λίστες, Δέντρα and Beyond» · ★★☆ · multiple-choice · 66% σωστές απαντήσεις · `kahoot-bst-sorted-traversal`
- **[Κ22.4](../questions/kahoot/kahoot-tree-levels-nodes.md)** Κόμβοι δέντρου με n επίπεδα: Kahoot «Λίστες, Δέντρα and Beyond» · ★★☆ · multiple-choice · 53% σωστές απαντήσεις · `kahoot-tree-levels-nodes`
- **[Κ22.5](../questions/kahoot/kahoot-tree-min-depth.md)** Ελάχιστο βάθος δυαδικού δέντρου: Kahoot «Προχωρημένες Δομές #2» · ★★☆ · multiple-choice · 47% σωστές απαντήσεις · `kahoot-tree-min-depth`
- **[Κ22.6](../questions/kahoot/kahoot-perfect-tree-leaves.md)** Φύλλα τέλειου δυαδικού δέντρου: Kahoot «Λίστες, Δέντρα and Beyond» · ★★☆ · multiple-choice · 45% σωστές απαντήσεις · `kahoot-perfect-tree-leaves`
- **[Κ22.7](../questions/kahoot/kahoot-bfs-perfect-tree.md)** BFS σε τέλειο δυαδικό δέντρο: Kahoot «Λίστες, Δέντρα and Beyond» · ★★★ · multiple-choice · 37% σωστές απαντήσεις · `kahoot-bfs-perfect-tree`
- **[Κ22.8](../questions/kahoot/kahoot-expression-tree-eval.md)** Αποτίμηση δέντρου εκφράσεων: Kahoot «Λίστες, Δέντρα and Beyond» · ★★★ · multiple-choice · 35% σωστές απαντήσεις · `kahoot-expression-tree-eval`
- **[Κ22.9](../questions/kahoot/kahoot-bst-worst-case.md)** Χειρότερη περίπτωση αναζήτησης σε BST: Kahoot «Λίστες, Δέντρα and Beyond» · ★★★ · multiple-choice · 29% σωστές απαντήσεις · `kahoot-bst-worst-case`

### Ζέσταμα: από τις διαφάνειες (Α22.1–Α22.13)

- **[Α22.1](../questions/slides/slides-lec22-best-search.md)** Ποιος αλγόριθμος αναζήτησης είναι καλύτερος;: Διαλέξεις 21–22: Δέντρα, διαφάνεια 38 (διάλεξη 21: διαφάνεια 60) · ★☆☆ · short-answer · `slides-lec22-best-search`
- **[Α22.2](../questions/slides/slides-lec22-bst-exists.md)** Έλεγχος ύπαρξης σε δυαδικό δέντρο αναζήτησης: Διαλέξεις 21–22: Δέντρα, διαφάνειες 35–37 (διάλεξη 21: διαφάνειες 57–59) · ★☆☆ · programming · `slides-lec22-bst-exists`
- **[Α22.3](../questions/slides/slides-lec22-perfect-tree-nodes.md)** Κόμβοι τέλειου δυαδικού δέντρου: Διαλέξεις 21–22: Δέντρα, διαφάνεια 10 (διάλεξη 21: διαφάνεια 32) · ★☆☆ · short-answer · `slides-lec22-perfect-tree-nodes`
- **[Α22.4](../questions/slides/slides-lec22-traversals.md)** Διασχίσεις pre-order, in-order, post-order: Διαλέξεις 21–22: Δέντρα, διαφάνειες 22–28 (διάλεξη 21: διαφάνειες 44–50) · ★☆☆ · trace · `slides-lec22-traversals`
- **[Α22.5](../questions/slides/slides-lec22-tree-max.md)** Μέγιστο στοιχείο δέντρου: BFS ή DFS;: Διαλέξεις 21–22: Δέντρα, διαφάνεια 41 (διάλεξη 21: διαφάνεια 63) · ★☆☆ · short-answer · `slides-lec22-tree-max`
- **[Α22.6](../questions/slides/slides-lec22-depth-complexity.md)** Πολυπλοκότητα της depth: Διαλέξεις 21–22: Δέντρα, διαφάνεια 20 (διάλεξη 21: διαφάνειες 41–42) · ★★☆ · short-answer · `slides-lec22-depth-complexity`
- **[Α22.7](../questions/slides/slides-lec22-expression-evaluator.md)** Διάσχιση για αποτιμητή εκφράσεων: Διαλέξεις 21–22: Δέντρα, διαφάνεια 29 (διάλεξη 21: διαφάνεια 51) · ★★☆ · short-answer · `slides-lec22-expression-evaluator`
- **[Α22.8](../questions/slides/slides-lec22-generic-list.md)** Λίστα για το BFS και λίστες κάθε τύπου: Διαλέξεις 21–22: Δέντρα, διαφάνεια 33 (διάλεξη 21: διαφάνεια 55) · ★★☆ · short-answer · `slides-lec22-generic-list`
- **[Α22.9](../questions/slides/slides-lec22-maze-shortest-path.md)** Συντομότερο μονοπάτι σε δέντρα-λαβύρινθους: BFS ή DFS;: Διαλέξεις 21–22: Δέντρα, διαφάνεια 40 (διάλεξη 21: διαφάνεια 62) · ★★☆ · short-answer · `slides-lec22-maze-shortest-path`
- **[Α22.10](../questions/slides/slides-lec22-petabyte.md)** Αποθήκευση και αναζήτηση σε 1 PetaByte: Διαλέξεις 21–22: Δέντρα, διαφάνεια 39 (διάλεξη 21: διαφάνεια 61) · ★★☆ · short-answer · `slides-lec22-petabyte`
- **[Α22.11](../questions/slides/slides-lec22-tictactoe-tree.md)** Δέντρο καταστάσεων τρίλιζας: Διάλεξη 22: Δέντρα, διαφάνεια 15 · ★★☆ · short-answer · `slides-lec22-tictactoe-tree`
- **[Α22.12](../questions/slides/slides-lec22-tree-insert.md)** Προσθήκη στοιχείου σε δυαδικό δέντρο: Διαλέξεις 21–22: Δέντρα, διαφάνεια 16 (διάλεξη 21: διαφάνεια 38) · ★★☆ · programming · `slides-lec22-tree-insert`
- **[Α22.13](../questions/slides/slides-lec22-tree-delete.md)** Αφαίρεση στοιχείου από δυαδικό δέντρο: Διαλέξεις 21–22: Δέντρα, διαφάνεια 16 (διάλεξη 21: διαφάνεια 38) · ★★★ · programming · `slides-lec22-tree-delete`

### Εργαστήριο (Α22.14)

- **[Α22.14](../questions/labs/lab-lab09-tree.md)** Δυαδικά δένδρα: Εργαστήριο 9, Άσκηση 4 · ★★☆ · programming · `lab-lab09-tree`

### Εργασίες (Α22.15–Α22.17)

- **[Α22.15](../questions/homework/hw-2023-hw3-zoomba.md)** Zoomba: συντομότερη διαδρομή σε δωμάτιο: Εργασία 3 (2023-24), Άσκηση 1 · ★★★ · programming · `hw-2023-hw3-zoomba`
- **[Α22.16](../questions/homework/hw-2024-hw3-chess.md)** Νέα Μηχανή Σκακιού (chess engine): Εργασία 3 (2024-25), Άσκηση 1 · ★★★ · programming · `hw-2024-hw3-chess`
- **[Α22.17](../questions/homework/hw-2025-hw3-goteam.md)** Νέα Μηχανή Go (goteam): Εργασία 3 (2025-26), Άσκηση 1 · ★★★ · programming · `hw-2025-hw3-goteam`

### Θέματα εξετάσεων (Α22.18–Α22.20)

- **[Α22.18](../questions/exams/exam-2025-jan-q4.md)** Αθροιστής Δέντρων - sumtree: Εξέταση Ιανουαρίου 2025, Θέμα 4 · ★☆☆ · programming · `exam-2025-jan-q4`
- **[Α22.19](../questions/exams/exam-2024-jul-q4.md)** Reverse Inorder Traversal: Εξέταση Ιουλίου 2024, Θέμα 4 · ★★☆ · programming · `exam-2024-jul-q4`
- **[Α22.20](../questions/exams/exam-2026-jan-q4.md)** Διερμηνέας Αριθμητικών Εκφράσεων - eval: Εξέταση Ιανουαρίου 2026, Θέμα 4 · ★★☆ · programming · `exam-2026-jan-q4`

## [Κεφάλαιο 23: Οργάνωση Κώδικα](../chapters/23-code-organization/)

### Ζέσταμα: από τις διαφάνειες (Α23.1–Α23.4)

- **[Α23.1](../questions/slides/slides-lec23-implicit-declaration.md)** Κλήση πριν από τον ορισμό: Διάλεξη 19, διαφάνειες 52-54 · ★☆☆ · debug · `slides-lec23-implicit-declaration`
- **[Α23.2](../questions/slides/slides-lec23-organize-40kloc.md)** Ένα σύστημα 40.000 γραμμών: Διάλεξη 19, διαφάνειες 44 και 47 · ★☆☆ · short-answer · `slides-lec23-organize-40kloc`
- **[Α23.3](../questions/slides/slides-lec23-const-violations.md)** Αλλάζοντας κάτι const: Διάλεξη 23, διαφάνειες 23-24 · ★★☆ · trace · `slides-lec23-const-violations`
- **[Α23.4](../questions/slides/slides-lec23-dependencies.md)** Εξαρτήσεις ανάμεσα σε αρχεία: Διάλεξη 19, διαφάνεια 48 · ★★☆ · short-answer · `slides-lec23-dependencies`

### Εργαστήριο (Α23.5)

- **[Α23.5](../questions/labs/lab-lab10-more-modules.md)** Σπάστε το πρόγραμμά σας σε αρθρώματα: Εργαστήριο 10, Άσκηση 5 · ★★☆ · tooling · `lab-lab10-more-modules`

### Εργασίες (Α23.6)

- **[Α23.6](../questions/homework/hw-2023-hw3-fractal.md)** Η Newton-Raphson Ξαναχτυπά! (Bonus): Εργασία 3 (2023-24), Άσκηση 2 (Bonus) και 2.1 (Bonus) · ★★★ · programming · `hw-2023-hw3-fractal`

## [Κεφάλαιο 24: Προχωρημένα Θέματα](../chapters/24-advanced-topics/)

### Ζέσταμα: από τις διαφάνειες (Α24.1)

- **[Α24.1](../questions/slides/slides-lec24-binary-literal.md)** Ο τυχερός αριθμός σε δυαδικό: Διάλεξη 24: Προχωρημένα Θέματα, διαφάνεια 32 · ★☆☆ · trace · `slides-lec24-binary-literal`

## [Κεφάλαιο 25: Επίλυση Προβλημάτων #3](../chapters/25-problem-solving-3/)

### Εργαστήριο (Α25.1)

- **[Α25.1](../questions/labs/lab-lab09-grades-tree.md)** Καθαρή διαχείριση μνήμης: Εργαστήριο 9, Άσκηση 5 · ★★☆ · programming · `lab-lab09-grades-tree`

### Εργασίες (Α25.2–Α25.4)

- **[Α25.2](../questions/homework/hw-2023-hw2-dna.md)** DNA Matching: Εργασία 2 (2023-24), Άσκηση 2 · ★★★ · programming · `hw-2023-hw2-dna`
- **[Α25.3](../questions/homework/hw-2024-hw2-jabbamaps.md)** Το Καλύτερο GPS (jabbamaps): Εργασία 2 (2024-25), Άσκηση 2 · ★★★ · programming · `hw-2024-hw2-jabbamaps`
- **[Α25.4](../questions/homework/hw-2025-hw2-elevate.md)** Ανελκυστήρες για Ανυπόμονους και Ανυπόμονες (elevate): Εργασία 2 (2025-26), Άσκηση 1 · ★★★ · programming · `hw-2025-hw2-elevate`

### Θέματα εξετάσεων (Α25.5–Α25.18)

- **[Α25.5](../questions/exams/exam-2023-dec-q3.md)** Σκαλί-Σκαλί: Κατατακτήριες Δεκεμβρίου 2023, Θέμα 3 · ★★☆ · programming · `exam-2023-dec-q3`
- **[Α25.6](../questions/exams/exam-2023-fall-ex14-q2.md)** Μένοντας στις Σωστές Θερμίδες: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #14, Θέμα 2 · ★★☆ · programming · `exam-2023-fall-ex14-q2`
- **[Α25.7](../questions/exams/exam-2023-fall-ex2-q4.md)** Ανεβαίνοντας Επίπεδο: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #2 (Pokémon Themed), Θέμα 4 · ★★☆ · programming · `exam-2023-fall-ex2-q4`
- **[Α25.8](../questions/exams/exam-2026-jun-q3.md)** Επενδύσεις στο Χρηματιστήριο: Εξέταση Ιουνίου 2026, Θέμα 3 · ★★☆ · programming · `exam-2026-jun-q3`
- **[Α25.9](../questions/exams/exam-2023-dec-q4.md)** Το Νερό Νεράκι: Κατατακτήριες Δεκεμβρίου 2023, Θέμα 4 · ★★★ · programming · `exam-2023-dec-q4`
- **[Α25.10](../questions/exams/exam-2023-fall-ex14-q4.md)** Τρόποι να Φάμε Παϊδάκια: Online τελική εξέταση Δεκεμβρίου 2023, Εξέταση #14, Θέμα 4 · ★★★ · programming · `exam-2023-fall-ex14-q4`
- **[Α25.11](../questions/exams/exam-2024-dec-q3.md)** Η Τριπλέτα Στόχος: Κατατακτήριες Δεκεμβρίου 2024, Θέμα 3 · ★★★ · programming · `exam-2024-dec-q3`
- **[Α25.12](../questions/exams/exam-2024-dec-q4.md)** Λύσε τον Λαβύρινθο: Κατατακτήριες Δεκεμβρίου 2024, Θέμα 4 · ★★★ · programming · `exam-2024-dec-q4`
- **[Α25.13](../questions/exams/exam-2024-jul-q3.md)** Βέλτιστη Μοιρασιά Πίτσας: Εξέταση Ιουλίου 2024, Θέμα 3 · ★★★ · programming · `exam-2024-jul-q3`
- **[Α25.14](../questions/exams/exam-2024-sep-q6.md)** Γεμίζοντας με χρώμα: Εξέταση Σεπτεμβρίου 2024, Θέμα 6 · ★★★ · programming · `exam-2024-sep-q6`
- **[Α25.15](../questions/exams/exam-2025-dec-q4.md)** Το Πρόβλημα του Χρυσοθήρα - goldmine: Κατατακτήριες Δεκεμβρίου 2025, Θέμα 4 · ★★★ · programming · `exam-2025-dec-q4`
- **[Α25.16](../questions/exams/exam-2025-sep-q5.md)** Το Καλό το Μονοπάτι - path: Εξέταση Σεπτεμβρίου 2025, Θέμα 5 · ★★★ · programming · `exam-2025-sep-q5`
- **[Α25.17](../questions/exams/exam-2026-jan-q5.md)** Περικύκλωση - encirclement: Εξέταση Ιανουαρίου 2026, Θέμα 5 · ★★★ · programming · `exam-2026-jan-q5`
- **[Α25.18](../questions/exams/exam-2026-sep-q5.md)** Η Μεγαλύτερη Χωρητικότητα - capacity: Εξέταση Σεπτεμβρίου 2026, Θέμα 5 · ★★★ · programming · `exam-2026-sep-q5`

## [Παράρτημα Α: How to Make? (προσκεκλημένη διάλεξη)](../chapters/26-make/)

### Ζέσταμα: από τις διαφάνειες (Α26.1–Α26.5)

- **[Α26.1](../questions/slides/slides-lecmake-build-pipeline.md)** Τα στάδια του C build process: How to Make? (προσκεκλημένη διάλεξη), διαφάνεια 5 · ★☆☆ · short-answer · `slides-lecmake-build-pipeline`
- **[Α26.2](../questions/slides/slides-lecmake-forgot-recompile.md)** Script ή recompile με το χέρι;: How to Make? (προσκεκλημένη διάλεξη), διαφάνειες 17-21 · ★☆☆ · short-answer · `slides-lecmake-forgot-recompile`
- **[Α26.3](../questions/slides/slides-lecmake-per-file-flags.md)** Διαφορετικά flags ανά αρχείο: How to Make? (προσκεκλημένη διάλεξη), διαφάνειες 10-14 · ★☆☆ · tooling · `slides-lecmake-per-file-flags`
- **[Α26.4](../questions/slides/slides-lecmake-sqrt-errors.md)** Compiler error ή linking error; (math.h και libm.so): How to Make? (προσκεκλημένη διάλεξη), διαφάνειες 6-8 · ★☆☆ · debug · `slides-lecmake-sqrt-errors`
- **[Α26.5](../questions/slides/slides-lecmake-short-makefile.md)** Ένα Makefile 2-3 γραμμών: How to Make? (προσκεκλημένη διάλεξη), διαφάνειες 31-39 · ★★☆ · tooling · `slides-lecmake-short-makefile`
