# Ex3 — Flask API και MinIO Object Storage

## Στόχοι

Σε αυτή την άσκηση θα συνδέσετε μία web εφαρμογή με object storage και θα διακρίνετε:

- το API port του MinIO (`9000`) από το console port (`9001`),
- την εσωτερική διεύθυνση `minio:9000` από τις host διευθύνσεις,
- ένα bind mount από το writable filesystem ενός container,
- το application API από το management UI.

```text
Browser --> localhost:5000 --> Flask API --> minio:9000 --> /data
Browser --> localhost:9001 --> MinIO Console ---------> /data
Host ./minio-data <--------------------------- bind mount
```

## Ανάλυση του Compose αρχείου

Το `./minio-data:/data` είναι bind mount: ο αριστερός φάκελος βρίσκεται στον host και ο δεξιός μέσα στο container. Το `MINIO_ENDPOINT` δεν περιέχει `http://`, επειδή έτσι το περιμένει η Python βιβλιοθήκη MinIO.

Το απλό `depends_on` ορίζει σειρά εκκίνησης, όχι ετοιμότητα. Η εφαρμογή εξαρτάται επομένως και από το πόσο γρήγορα θα γίνει διαθέσιμο το MinIO. Σε production εφαρμογή θα προσθέταμε health check και retry logic.

## Εκτέλεση

```shell
docker compose up --build
```

Ανοίξτε:

- Flask UI: `http://localhost:5000`
- MinIO Console: `http://localhost:9001`
- Flask health endpoint: `http://localhost:5000/health`

MinIO credentials: user `minioadmin`, password `minioadmin123`.

## Παρατήρηση

```shell
docker compose ps
docker compose logs api
docker compose logs minio
docker compose exec api getent hosts minio
```

Ανεβάστε ένα μικρό αρχείο από το Flask UI. Ελέγξτε ότι εμφανίζεται τόσο στο MinIO Console όσο και κάτω από το `./minio-data` του host. Μην επεξεργάζεστε απευθείας τα εσωτερικά αρχεία του MinIO.

## Έλεγχος του API

Με `curl`:

```shell
curl http://localhost:5000/list
curl -F "file=@README.md" http://localhost:5000/upload
```

## Πείραμα persistence

1. Ανεβάστε ένα αρχείο.
2. Εκτελέστε `docker compose down`.
3. Εκτελέστε ξανά `docker compose up -d`.
4. Ελέγξτε αν το αρχείο παραμένει.

Στη συνέχεια μετονομάστε προσωρινά τον host φάκελο `minio-data` και παρατηρήστε τη διαφορά. Επαναφέρετέ τον μετά το πείραμα.

## Ερωτήσεις ανάλυσης

1. Γιατί η εφαρμογή χρησιμοποιεί `minio:9000`, ενώ ο browser `localhost:9001`;
2. Ποια δεδομένα βρίσκονται στο image και ποια στο bind mount;
3. Τι θα συνέβαινε στα objects χωρίς το volume;
4. Γιατί δεν αρκεί πάντα το απλό `depends_on`;

## Καθαρισμός

```shell
docker compose down
```

Ο φάκελος `minio-data` διατηρείται. Η διαγραφή του αφαιρεί τα αποθηκευμένα δεδομένα και δεν αποτελεί μέρος του συνηθισμένου `down`.

## Συμπέρασμα

Τα services επικοινωνούν μέσω του εσωτερικού δικτύου, ενώ τα published ports εξυπηρετούν clients του host. Το bind mount δίνει στα δεδομένα κύκλο ζωής ανεξάρτητο από το container.
