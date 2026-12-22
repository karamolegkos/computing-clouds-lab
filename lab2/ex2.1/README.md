# Ex2.1 — Εσωτερική βάση, συνεχής Writer και Adminer

## Τι αλλάζει από το Ex2

- Η MySQL δεν δημοσιεύει τη θύρα 3306 στον host.
- Ο writer εκτελείται συνεχώς και επανεκκινείται αν αποτύχει.
- Μόνο το Adminer αποτελεί σημείο εισόδου από τον host.

Αυτό είναι πιο κοντά σε πραγματική αρχιτεκτονική: η βάση δεν χρειάζεται να εκτίθεται όταν όλοι οι clients της βρίσκονται στο ίδιο Compose network.

## Εκτέλεση και έλεγχος

```shell
docker compose up -d --build
docker compose ps
docker compose logs -f writer
```

Ανοίξτε `http://localhost:8080` και χρησιμοποιήστε server `mysql`, user `user`, password `userpass`, database `testdb`.

```shell
docker compose port mysql 3306
docker compose port adminer 8080
```

Η πρώτη εντολή δεν πρέπει να επιστρέψει published port. Παρ’ όλα αυτά, από το Adminer και τον writer η βάση παραμένει προσβάσιμη.

## Πείραμα απομόνωσης

```shell
docker compose stop adminer
docker compose ps
docker compose logs --tail=10 writer
docker compose start adminer
```

Ο writer συνεχίζει να λειτουργεί. Το Adminer είναι ανεξάρτητος client και όχι ενδιάμεσος κρίκος μεταξύ writer και MySQL.

## Ερωτήσεις ανάλυσης

1. Ποιο είναι το μικρότερο σύνολο published ports που χρειάζεται η εφαρμογή;
2. Η απουσία `ports` σημαίνει ότι η MySQL δεν ακούει στη θύρα 3306;
3. Τι θα συμβεί στα δεδομένα μετά από `docker compose down`;
4. Πώς θα προσθέτατε persistence στη βάση;

## Καθαρισμός

```shell
docker compose down
```

## Συμπέρασμα

Η μη δημοσίευση μιας θύρας μειώνει την εξωτερική επιφάνεια πρόσβασης χωρίς να εμποδίζει την εσωτερική επικοινωνία των services.
