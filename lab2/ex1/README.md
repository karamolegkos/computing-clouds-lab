# Ex1 — MySQL και one-shot Writer

## Στόχοι

Σε αυτή την άσκηση θα δείτε πώς το Compose:

- ορίζει δύο services στο ίδιο αρχείο,
- χτίζει ένα image από Dockerfile και κατεβάζει ένα έτοιμο image,
- δημιουργεί κοινό δίκτυο και DNS μεταξύ των services,
- περιμένει ένα health check πριν ξεκινήσει εξαρτώμενο service,
- χειρίζεται ένα container που ολοκληρώνει τη δουλειά του και τερματίζει.

## Πριν την εκτέλεση

Μελετήστε το `docker-compose.yml` και προβλέψτε:

1. Ποιο service χτίζεται τοπικά και ποιο κατεβαίνει από registry;
2. Γιατί το `DB_HOST` έχει τιμή `mysql` και όχι `localhost`;
3. Τι πιστεύετε ότι θα συμβεί στο `writer` αφού εισαγάγει μία εγγραφή;

Το όνομα `mysql` είναι ταυτόχρονα όνομα service και DNS hostname μέσα στο δίκτυο του Compose. Από το container του writer, το `localhost` σημαίνει «το ίδιο το container του writer».

Το health check εκτελείται μέσα στο container της MySQL. Το `condition: service_healthy` σημαίνει ότι το Compose δεν ξεκινά τον writer απλώς επειδή ξεκίνησε η διεργασία της MySQL, αλλά όταν η βάση αρχίσει να απαντά.

## Εκτέλεση

Τρέξτε σε foreground ώστε να παρακολουθείτε τα logs:

```shell
docker compose up --build
```

Σε δεύτερο terminal:

```shell
docker compose ps
docker compose logs mysql
docker compose logs writer
docker compose exec mysql mysql -uuser -puserpass testdb -e "SELECT * FROM messages;"
```

Ο writer αναμένεται να εμφανίζεται ως `Exited (0)`. Αυτό δεν είναι αποτυχία: είναι one-shot εργασία που ολοκληρώθηκε επιτυχώς. Η MySQL συνεχίζει να εκτελείται.

## Τι δημιουργήθηκε

```shell
docker compose config
docker compose images
docker network ls
```

Η `docker compose config` εμφανίζει την τελική ρύθμιση που διάβασε το Compose. Το Compose δημιουργεί επίσης ένα απομονωμένο default network για το project.

## Πείραμα αποτυχίας

Αλλάξτε προσωρινά το `DB_HOST` σε `localhost`, εκτελέστε ξανά και παρατηρήστε τα logs του writer. Επαναφέρετε μετά την τιμή σε `mysql`.

Ερώτηση: γιατί η δημοσίευση της θύρας `3306:3306` δεν κάνει το `localhost` σωστό μέσα στον writer;

## Καθαρισμός

```shell
docker compose down
```

Το `down` αφαιρεί containers και δίκτυο, όχι το locally built image. Εδώ η βάση δεν έχει volume, επομένως τα δεδομένα χάνονται μαζί με το container.

## Συμπέρασμα

Ένα service μπορεί να επικοινωνεί με άλλο μέσω του ονόματός του, χωρίς δημοσιευμένη host port. Το `depends_on` με health condition ελέγχει την ετοιμότητα, ενώ ένα container με exit code `0` μπορεί απλώς να έχει ολοκληρώσει σωστά την εργασία του.
