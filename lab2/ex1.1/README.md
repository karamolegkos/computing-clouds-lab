# Ex1.1 — Συνεχής Writer σε detached mode

## Τι αλλάζει από το Ex1

Ο writer δεν εισάγει μία μόνο εγγραφή. Εκτελεί ατέρμονο βρόχο, γράφει μία εγγραφή κάθε 5 δευτερόλεπτα και χρησιμοποιεί `restart: unless-stopped`. Το `-u` στο Dockerfile κάνει unbuffered τα Python logs· δεν είναι αυτό που μετατρέπει το πρόγραμμα σε daemon.

Στόχος είναι να ξεχωρίσετε:

- τη συμπεριφορά της εφαρμογής από το detached mode του Compose,
- το `restart` policy από το `docker compose up -d`,
- τα live logs από την κατάσταση των containers.

## Εκτέλεση

```shell
docker compose up -d --build
docker compose ps
docker compose logs -f writer
```

Σταματήστε το live log με `Ctrl+C`. Αυτό σταματά μόνο την παρακολούθηση των logs, όχι τα containers.

Ελέγξτε τις εγγραφές:

```shell
docker compose exec mysql mysql -uuser -puserpass testdb -e "SELECT * FROM messages;"
```

Περιμένετε λίγα δευτερόλεπτα και εκτελέστε το query ξανά.

## Παρατήρηση του restart policy

```shell
docker compose kill writer
docker compose ps
docker compose logs --tail=20 writer
```

Μετά από λίγο ο writer θα ξαναξεκινήσει. Δείτε το restart count αντιγράφοντας πρώτα το ID από `docker compose ps -q writer`:

```shell
docker inspect --format='{{.RestartCount}}' CONTAINER_ID
```

## Ερωτήσεις ανάλυσης

1. Ποια διεργασία κρατά το container ζωντανό;
2. Θα παρέμενε ενεργό το container αν αφαιρούσαμε το `restart` policy;
3. Τι διαφορά έχει το `docker compose stop writer` από το `docker compose kill writer`;
4. Γιατί το `python -u` επηρεάζει τα logs αλλά όχι τον κύκλο ζωής;

## Καθαρισμός

```shell
docker compose down
```

## Συμπέρασμα

Detached mode σημαίνει ότι το Compose επιστρέφει το terminal στον χρήστη. Δεν σημαίνει ότι η εφαρμογή έγινε daemon. Ο κύκλος ζωής καθορίζεται από την κύρια διεργασία του container και το restart policy.
