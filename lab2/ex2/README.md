# Ex2 — Προσθήκη Adminer

## Στόχοι

Η άσκηση επεκτείνει το Ex1 με τρίτο service. Θα εξετάσετε πώς ένας browser, ένα container εφαρμογής και ένα container βάσης χρησιμοποιούν διαφορετικές διαδρομές επικοινωνίας.

```text
Browser --localhost:8080--> Adminer --mysql:3306--> MySQL
Writer -------------------------------mysql:3306--> MySQL
```

Μόνο ο browser βρίσκεται εκτός του Compose network. Γι’ αυτό χρειάζεται δημοσιευμένη θύρα για το Adminer. Τα containers χρησιμοποιούν service names και container ports.

## Εκτέλεση

```shell
docker compose up --build
```

Ανοίξτε `http://localhost:8080` και συνδεθείτε με:

- System: `MySQL`
- Server: `mysql`
- Username: `user`
- Password: `userpass`
- Database: `testdb`

Προσέξτε ότι στο πεδίο Server γράφουμε `mysql`, όχι `localhost`.

## Παρατήρηση

Σε δεύτερο terminal:

```shell
docker compose ps
docker compose logs adminer
docker compose exec adminer getent hosts mysql
docker compose port adminer 8080
```

## Πείραμα δικτύου

Σχολιάστε προσωρινά το mapping `3306:3306` της MySQL και εκτελέστε `docker compose up -d`. Ελέγξτε αν ο writer και το Adminer συνεχίζουν να συνδέονται. Θα πρέπει να λειτουργούν, επειδή η δημοσίευση της 3306 απαιτείται μόνο για πρόσβαση από τον host.

## Ερωτήσεις ανάλυσης

1. Γιατί το Adminer χρειάζεται `ports`, ενώ ο writer όχι;
2. Τι θα σήμαινε `8081:8080`;
3. Είναι το `depends_on` μηχανισμός δικτύωσης ή σειράς/ετοιμότητας εκκίνησης;
4. Ποια services είναι προσβάσιμα από άλλον υπολογιστή του LAN;

## Καθαρισμός

```shell
docker compose down
```

## Συμπέρασμα

Οι container ports χρησιμοποιούνται μέσα στο Compose network. Η οδηγία `ports` δημοσιεύει μία θύρα στον host και πρέπει να προστίθεται μόνο όταν απαιτείται εξωτερική πρόσβαση.
