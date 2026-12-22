# Ex4 — Pipeline Creator, MySQL και Watcher

## Στόχοι

Αυτή η άσκηση συνδυάζει τέσσερα services:

- `creator`: παράγει εγγραφές στη βάση,
- `my-mysql`: αποθηκεύει τις εγγραφές,
- `watcher`: διαβάζει νέες εγγραφές και δημιουργεί αρχεία,
- `adminer`: επιτρέπει παρατήρηση της βάσης από browser.

```text
Creator --> MySQL --> Watcher --> /app/data
               ^                    |
               |                    v
            Adminer            host ./data
```

## Πριν την εκτέλεση

Μελετήστε τα `creator.py`, `watcher.py` και `docker-compose.yml`.

1. Ποιο service γράφει στη βάση και ποιο διαβάζει;
2. Πώς αποφεύγει ο watcher να ξαναγράψει τις ίδιες εγγραφές όσο τρέχει;
3. Ποια κατάσταση χάνεται αν επανεκκινηθεί ο watcher;
4. Ποια δεδομένα επιβιώνουν από την αφαίρεση του watcher container;

## Εκτέλεση

```shell
docker compose up -d --build
docker compose ps
docker compose logs -f creator watcher
```

Παρατηρήστε τον φάκελο `./data`. Θα δημιουργούνται αρχεία `log_<id>.txt`.

Ανοίξτε `http://localhost:8080` και συνδεθείτε με server `my-mysql`, user `root`, password `root`, database `testdb`.

## Έλεγχος κάθε σταδίου

```shell
docker compose exec my-mysql mysql -uroot -proot testdb -e "SELECT * FROM logs;"
docker compose exec watcher ls -la /app/data
```

Το `./data:/app/data` συνδέει τον host φάκελο με τον watcher. Ο creator δεν βλέπει αυτόματα αυτόν τον φάκελο, παρότι βρίσκεται στο ίδιο Compose project.

## Πείραμα 1 — Διακοπή καταναλωτή

```shell
docker compose stop watcher
```

Περιμένετε περίπου 15 δευτερόλεπτα. Ο creator συνεχίζει να γράφει στη βάση, αλλά δεν δημιουργούνται νέα αρχεία. Μετά:

```shell
docker compose start watcher
docker compose logs --tail=30 watcher
```

Ο watcher ξεκινά με `last_id = 0`, διαβάζει όλες τις εγγραφές και ξαναγράφει υπάρχοντα αρχεία με το ίδιο όνομα. Αυτό δείχνει ότι το bind mount διατηρεί αρχεία, αλλά η μεταβλητή `last_id` είναι προσωρινή in-memory κατάσταση.

## Πείραμα 2 — Διακοπή βάσης

```shell
docker compose stop my-mysql
docker compose ps
docker compose logs --tail=20 creator watcher
```

Παρατηρήστε πώς αντιδρούν οι clients όταν χάνεται μια ήδη ανοιχτή σύνδεση. Το startup health check δεν αντικαθιστά retry/reconnect logic κατά τη λειτουργία.

Επαναφέρετε τη βάση και, αν χρειάζεται, τους clients:

```shell
docker compose start my-mysql
docker compose restart creator watcher
```

## Ερωτήσεις ανάλυσης

1. Γιατί το health check λύνει το startup race αλλά όχι μία μεταγενέστερη διακοπή;
2. Γιατί τα δεδομένα της MySQL χάνονται μετά από `down`, ενώ τα αρχεία του watcher μένουν;
3. Πώς θα κάνατε persistent τόσο τη βάση όσο και το `last_id`;
4. Ποια services χρειάζονται πραγματικά published port;

## Καθαρισμός

```shell
docker compose down
```

Το `./data` δεν διαγράφεται αυτόματα.

## Συμπέρασμα

Το Compose οργανώνει τα services και τις εξαρτήσεις τους, αλλά η εφαρμογή παραμένει υπεύθυνη για reconnects, idempotency και persistent state. Ένα volume διατηρεί αρχεία· δεν διατηρεί αυτόματα τη μνήμη μιας διεργασίας.
