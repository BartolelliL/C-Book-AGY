# Soluzioni commentate (solo per il docente)

Le soluzioni sono state compilate ed eseguite sui casi di prova del blueprint.

## Capitolo 1 - Il primo programma

### 1.1 - Scheda di benvenuto del laboratorio

```c
#include <stdio.h>

int main(void) {
    printf("Laboratorio di informatica: postazione pronta.\n");
    return 0;
}
```

La soluzione di riferimento include `<stdio.h>`, definisce `int main(void)`, invoca `printf` una sola volta passando la stringa esatta terminata dalla sequenza di escape `\n` e restituisce `0`. Il programma funziona perché il preprocessore rende disponibile la dichiarazione di `printf` dalla libreria standard, consentendo al compilatore e al collegatore di generare l'eseguibile. Gli errori più probabili riguardano la dimenticanza di `#include <stdio.h>`, l'omissione del punto e virgola finale, la mancanza di `\n` a fine riga o piccole imprecisioni nei caratteri stampati (maiuscole, due punti, punto finale). È altrettanto corretta una soluzione che suddivida la stampa in più chiamate consecutive a `printf` senza aggiungere `\n` intermedi, oppure che aggiunga commenti esplicativi, purché l'output prodotto su terminale coincida carattere per carattere.

### 1.2 - Biglietto del museo

```c
#include <stdio.h>

int main(void) {
    printf("MUSEO DELLA SCIENZA\n");
    printf("Ingresso: Mostra di Astronomia\n");
    printf("Settore: Planetario\n");
    printf("Stato: Valido\n");
    return 0;
}
```

La soluzione di riferimento esegue quattro chiamate sequenziali a `printf`, una per ciascuna riga del biglietto, terminando ogni stringa con `\n` e chiudendo `main` con `return 0;`. L'esecuzione sequenziale all'interno delle parentesi graffe garantisce l'ordine esatto delle righe, mentre il valore restituito segnala al sistema operativo la terminazione senza errori. Gli errori più frequenti degli studenti sono dimenticare `\n` in una delle prime tre chiamate (incollando due righe insieme), confondere maiuscole e minuscole nei nomi (`Printf`, `Main`), omettere il punto e virgola o restituire un valore diverso da zero. Una variante che rispetti la consegna delle quattro chiamate può usare forme equivalenti di spaziature nel codice sorgente o commenti interni, ma non dovrebbe accorpare tutto in un'unica chiamata a `printf` poiché il testo richiede esplicitamente una chiamata per riga.

### 1.3 - Scheda di archivio con sequenze di escape

```c
#include <stdio.h>

int main(void) {
    printf("Archivio: \"Progetto C\"\n");
    printf("Percorso: C:\\progetti\\capitolo_1\\note.txt\n");
    printf("Voce\tStato\n");
    printf("Sorgente\tPronto\n");
    printf("Manuale\tIn attesa\n");
    return 0;
}
```

La soluzione di riferimento impiega cinque chiamate a `printf` per stampare la scheda combinando le sequenze di escape `\"`, `\\`, `\t` e `\n`. Ogni sequenza è necessaria perché le virgolette doppie delimitano la stringa e la barra rovesciata introduce i caratteri speciali: per ottenere una singola barra rovesciata in uscita occorre scriverne due nel codice sorgente. Gli errori più comuni includono l'uso di virgolette non precedute da `\` (errore di compilazione), la scrittura di una sola `\` nei percorsi (che genera sequenze di escape non valide o avvisi del compilatore) e la sostituzione di `\t` con spazi manuali, che altera l'output atteso. Sono pienamente valide soluzioni che raggruppano più righe in un'unica chiamata a `printf` o che usano un numero diverso di chiamate, purché le sequenze di escape producano esattamente le cinque righe e le tabulazioni richieste.

### 1.4 - Programma di controllo pulito e commentato

```c
/*
 * Scheda di controllo prima della consegna di un programma C.
 */
#include <stdio.h>

int main(void) {
    // Stampa l'intestazione e l'elenco delle verifiche completate
    printf("=== Controllo programma ===\n");
    printf("1) Compilato con \"-Wall -Wextra -Wpedantic -Werror\"\n");
    printf("2) Nessun errore di compilazione\n");
    printf("3) Nessun avviso del compilatore\n");

    // Riepilogo finale separato da tabulazione
    printf("Esito:\tPronto per la consegna\n");
    return 0;
}
```

La soluzione di riferimento ricostruisce il programma da zero correggendo tutti i difetti della bozza: include `<stdio.h>`, usa `printf` in minuscolo, chiude ogni istruzione con `;`, separa un commento di intestazione `/* ... */` da commenti `//` interni non annidati e stampa le cinque righe con `\"` e `\t`. Il codice compila senza errori di compilazione né avvisi del compilatore con `-Wall -Wextra -Wpedantic -Werror`. Gli errori più probabili riguardano l'annidamento accidentale di `/* ... */` (che chiude il commento al primo `*/`), la dimenticanza delle virgolette con escape attorno ai flag o l'uso di spazi al posto di `\t` nell'ultima riga. È accettabile qualsiasi organizzazione dei commenti (purché presenti sia `/* ... */` in testa sia almeno un `//` in `main`) e qualsiasi suddivisione delle chiamate a `printf` che produca l'output identico.

## Capitolo 2 - Variabili e tipi

### 2.1 - Aggiornare il contatore di un'aula studio

```c
#include <stdio.h>

int main(void) {
    int posti_liberi = 24;
    printf("Posti liberi iniziali: %d\n", posti_liberi);

    posti_liberi = 18;
    printf("Posti liberi dopo la pausa: %d\n", posti_liberi);

    posti_liberi = 0;
    printf("Posti liberi a fine giornata: %d\n", posti_liberi);
    return 0;
}
```

La soluzione di riferimento dichiara e inizializza la variabile intera `posti_liberi` a `24`, la stampa con `%d`, quindi la aggiorna due volte con l'operatore `=` stampandola dopo ciascun assegnamento. Il programma funziona perché una variabile può essere letta e modificata più volte mantenendo lo stesso tipo di dato dichiarato all'inizio. Gli errori più probabili degli studenti consistono nel riscrivere `int` davanti a `posti_liberi` al momento dell'aggiornamento (errore di ridefinizione), nel dimenticare la prima inizializzazione o nello sbagliare il testo delle etichette. Una soluzione alternativa che usi tre variabili distinte non rispetta la richiesta di aggiornare la stessa variabile; è invece accettabile variare la spaziatura o aggiungere commenti, purché `posti_liberi` venga aggiornata e l'output coincida carattere per carattere.

### 2.2 - Scheda di un satellite meteorologico

```c
#include <stdio.h>

int main(void) {
    long codice_orbita = 1'450'000L;
    int anno_lancio = 2025;
    double quota_km = 824.5;
    char classe_orbita = 'P';
    bool attivo = true;

    printf("Codice orbita: %ld\n", codice_orbita);
    printf("Anno di lancio: %d\n", anno_lancio);
    printf("Quota (km): %f\n", quota_km);
    printf("Classe: %c\n", classe_orbita);
    printf("Attivo (1=vero, 0=falso): %d\n", attivo);
    return 0;
}
```

La soluzione di riferimento dichiara cinque variabili con i tipi richiesti (`long`, `int`, `double`, `char`, `bool`), sfruttando il separatore di cifre C23 per `codice_orbita`, gli apici singoli per `classe_orbita` e le parole chiave C23 `bool` e `true` per `attivo`, poi stampa ciascun valore con il proprio specificatore di formato (`%ld`, `%d`, `%f`, `%c`, `%d`). Funziona perché ogni specificatore corrisponde esattamente al tipo passato a `printf`. Gli errori più frequenti riguardano l'uso di `%d` al posto di `%ld` per `codice_orbita`, l'uso delle virgolette doppie `"P"` invece di `'P'` per `char`, oppure l'inclusione non necessaria di `<stdbool.h>`. È valida anche una variante che ometta il suffisso `L` nel letterale di `codice_orbita` (purché `printf` usi `%ld`) o che combini più stampe, purché i tipi delle variabili e l'output siano identici.

### 2.3 - Prospetto di un impianto fotovoltaico

```c
#include <stdio.h>

int main(void) {
    unsigned int numero_pannelli = 12U;
    long long energia_totale_wh = 12'450'800LL;
    double potenza_kw = 4.35;
    double rendimento = 21.8;
    char classe_efficienza = 'A';

    printf("=== IMPIANTO FOTOVOLTAICO ===\n");
    printf("Pannelli installati : %6u\n", numero_pannelli);
    printf("Energia prodotta    : %lld Wh\n", energia_totale_wh);
    printf("Potenza nominale    : %6.2f kW\n", potenza_kw);
    printf("Rendimento          : %5.1f%%\n", rendimento);
    printf("Classe energetica   : %6c\n", classe_efficienza);
    return 0;
}
```

La soluzione di riferimento memorizza i cinque dati nei tipi indicati (`unsigned int`, `long long`, `double`, `char`) e formatta la tabella con `%6u`, `%lld`, `%6.2f`, `%5.1f%%` e `%6c`. L'allineamento e la precisione funzionano grazie alla combinazione di larghezza minima di campo e numero di cifre decimali negli specificatori di formato, mentre `%%` stampa un singolo carattere percentuale. Gli errori più probabili sono usare `%d` per `unsigned int` o `long long`, dimenticare di raddoppiare `%` (comportamento indefinito in `printf`), invertire larghezza e precisione o sbagliare il numero di spazi nelle etichette. Sono corrette anche soluzioni che omettano i suffissi `U` e `LL` sui letterali o che stampino la tabella con un numero diverso di chiamate a `printf`, a patto che tipi e allineamento dell'output risultino identici.

### 2.4 - Parametri di configurazione di una stampante 3D

```c
#include <stdio.h>

int main(void) {
    constexpr int LARGHEZZA_PIATTO_MM = 220;
    constexpr int ALTEZZA_MAX_MM = 250;
    constexpr double DIAMETRO_UGELLO_MM = 0.40;
    constexpr char PROFILO_QUALITA = 'M';

    const int TEMPERATURA_ESTRUSORE = 210;
    const bool VENTOLA_ATTIVA = true;

    printf("=== CONFIGURAZIONE STAMPANTE 3D ===\n");
    printf("Piatto (mm): %d x %d\n", LARGHEZZA_PIATTO_MM, ALTEZZA_MAX_MM);
    printf("Ugello (mm): %.2f\n", DIAMETRO_UGELLO_MM);
    printf("Profilo: %c\n", PROFILO_QUALITA);
    printf("Temperatura estrusore (C): %d\n", TEMPERATURA_ESTRUSORE);
    printf("Ventola attiva (1=vero, 0=falso): %d\n", VENTOLA_ATTIVA);
    return 0;
}
```

La soluzione di riferimento separa le quattro costanti note a tempo di compilazione con `constexpr` dalle due impostazioni di sola lettura con `const`, tutte con nomi in maiuscolo, e stampa il riepilogo usando `%.2f` per `DIAMETRO_UGELLO_MM` e `%d` per `VENTOLA_ATTIVA`. Questo approccio funziona perché sia `constexpr` sia `const` impediscono modifiche accidentali dopo l'inizializzazione e rispettano i tipi richiesti da `printf`. Gli errori più comuni includono provare a dichiarare una costante senza inizializzarla, usare `%f` senza `.2` (stampando sei decimali anziché due), oppure confondere `constexpr` e `const` rispetto a quanto chiesto dalla traccia. Una variante che stampi ogni dato con una chiamata separata o che raggruppi più righe è ugualmente valida, purché mantenga la distinzione richiesta tra `constexpr` e `const` e produca lo stesso output.

### 2.5 - Tabella di dimensioni e limiti dei tipi

```c
#include <limits.h>
#include <stddef.h>
#include <stdio.h>

int main(void) {
    const size_t DIM_CHAR = sizeof(char);
    const size_t DIM_BOOL = sizeof(bool);
    const size_t DIM_SHORT = sizeof(short);
    const size_t DIM_INT = sizeof(int);
    const size_t DIM_LLONG = sizeof(long long);
    const size_t DIM_DOUBLE = sizeof(double);

    printf("Bit per byte: %d\n", CHAR_BIT);
    printf("char       : %zu byte (signed: %d .. %d, unsigned max: %d)\n",
           DIM_CHAR, SCHAR_MIN, SCHAR_MAX, UCHAR_MAX);
    printf("bool       : %zu byte\n", DIM_BOOL);
    printf("short      : %zu byte (%d .. %d)\n", DIM_SHORT, SHRT_MIN, SHRT_MAX);
    printf("int        : %zu byte (%d .. %d, unsigned max: %u)\n",
           DIM_INT, INT_MIN, INT_MAX, UINT_MAX);
    printf("long long  : %zu byte (%lld .. %lld, unsigned max: %llu)\n",
           DIM_LLONG, LLONG_MIN, LLONG_MAX, ULLONG_MAX);
    printf("double     : %zu byte\n", DIM_DOUBLE);
    return 0;
}
```

La soluzione di riferimento include `<limits.h>`, `<stddef.h>` e `<stdio.h>`, salva in sei costanti `size_t` il risultato di `sizeof` per i tipi richiesti e stampa `CHAR_BIT`, le dimensioni con `%zu` e i limiti con `%d`, `%u`, `%lld` e `%llu`. Il programma è portabile rispetto alle dimensioni e ai valori limite perché li ricava dal compilatore e dagli header standard anziché scriverli come numeri fissi. Gli errori più probabili sono usare `%d` o `%lu` al posto di `%zu` per `size_t`, usare `%d` per `UINT_MAX` o `ULLONG_MAX`, oppure scrivere `CHAR_MIN` al posto di `SCHAR_MIN`. È altrettanto corretta una soluzione che passi direttamente `sizeof(...)` a `printf` senza variabili intermedie `DIM_*`, purché utilizzi sempre `%zu` e produca l'output atteso sulle piattaforme a 32/64 bit.

## Capitolo 3 - Operatori ed espressioni

### 3.1 - Confezionamento di libri in scatole e bancali

```c
#include <stdio.h>

int main(void) {
    constexpr int LIBRI_TOTALI = 535;
    constexpr int LIBRI_PER_SCATOLA = 12;
    constexpr int SCATOLE_PER_BANCALE = 8;
    constexpr double PESO_CAMPIONE_KG = 3.0;
    constexpr double LIBRI_CAMPIONE = 8.0;

    int scatole_complete = LIBRI_TOTALI / LIBRI_PER_SCATOLA;
    int libri_sfusi = LIBRI_TOTALI % LIBRI_PER_SCATOLA;
    int bancali_completi = scatole_complete / SCATOLE_PER_BANCALE;
    int scatole_avanzate = scatole_complete % SCATOLE_PER_BANCALE;
    int libri_su_bancali = bancali_completi * SCATOLE_PER_BANCALE * LIBRI_PER_SCATOLA;
    double peso_medio_kg = PESO_CAMPIONE_KG / LIBRI_CAMPIONE;

    printf("Libri totali: %d\n", LIBRI_TOTALI);
    printf("Scatole complete: %d (libri sfusi: %d)\n", scatole_complete, libri_sfusi);
    printf("Bancali completi: %d (scatole avanzate: %d)\n", bancali_completi, scatole_avanzate);
    printf("Libri su bancali completi: %d\n", libri_su_bancali);
    printf("Peso medio di un libro: %.3f kg\n", peso_medio_kg);
    return 0;
}
```

La soluzione di riferimento definisce con `constexpr` i parametri del problema, ricava `scatole_complete` e `libri_sfusi` tramite `/` e `%` su `LIBRI_TOTALI`, poi ripete lo stesso schema su `scatole_complete` per ottenere `bancali_completi` e `scatole_avanzate`. Il totale su bancali usa la moltiplicazione `*`, mentre `peso_medio_kg` divide due `double` per ottenere una divisione in virgola mobile stampata con `%.3f`. Gli errori più probabili sono dividere due interi per il peso medio (ottenendo `0`), usare `/` al posto di `%` per i resti oppure calcolare i libri sui bancali moltiplicando `scatole_complete` invece di `bancali_completi`. Sono valide anche varianti che usino `const` al posto di `constexpr` o che convertano con cast esplicito `3 / 8.0`, purché non introducano divisioni intere errate e producano l'output esatto.

### 3.2 - Punteggio di una gara ciclistica a tappe

```c
#include <stdio.h>

int main(void) {
    int punti = 50;
    int tappe = 0;

    // Prima tappa
    ++tappe;
    punti += 30;

    // Seconda tappa
    punti *= 2;
    ++tappe;

    // Terza tappa
    punti -= 15;
    punti /= 3;
    ++tappe;

    int bonus_pre = 10;
    int bonus_post = 10;
    int val_pre = ++bonus_pre;
    int val_post = bonus_post++;

    int senza_parentesi = 10 + 4 * 3 - 6 / 2;
    int con_parentesi = (10 + 4) * 3 - 6 / 2;

    printf("Tappe completate: %d\n", tappe);
    printf("Punteggio finale: %d\n", punti);
    printf("Pre-incremento: valore=%d, variabile=%d\n", val_pre, bonus_pre);
    printf("Post-incremento: valore=%d, variabile=%d\n", val_post, bonus_post);
    printf("Senza parentesi: %d\n", senza_parentesi);
    printf("Con parentesi: %d\n", con_parentesi);
    return 0;
}
```

La soluzione di riferimento aggiorna `punti` e `tappe` attraverso le tre fasi usando gli assegnamenti composti (`+=`, `*=`, `-=`, `/=`) e l'incremento `++tappe`. Isola poi in istruzioni separate `++bonus_pre` e `bonus_post++` per mostrare che il pre-incremento restituisce il valore già incrementato (`11`) mentre il post-incremento restituisce il valore precedente (`10`), pur portando entrambi la variabile a `11`. Infine confronta due espressioni con e senza parentesi per evidenziare la precedenza degli operatori (`*` e `/` prima di `+` e `-`). Gli errori più comuni riguardano lo scambio tra pre- e post-incremento, l'uso di espressioni con più incrementi sulla stessa variabile (comportamento indefinito) o errori nell'ordine delle operazioni della terza tappa. È accettabile usare `tappe++` al posto di `++tappe` nelle prime tre tappe, poiché il valore dell'espressione non viene usato.

### 3.3 - Verifica di sicurezza prima del volo di un drone

```c
#include <stdio.h>

int main(void) {
    int batteria = 68;
    int vento_kmh = 22;
    int temperatura_c = 14;
    int modalita_volo = 2;
    bool gps_attivo = true;
    bool pioggia = false;

    bool batteria_ok = (batteria >= 30);
    bool vento_ok = (vento_kmh < 35);
    bool temperatura_ok = (temperatura_c >= 0 && temperatura_c <= 40);
    bool modalita_ok = (modalita_volo != 0);
    bool meteo_ok = (vento_ok && temperatura_ok && !pioggia);
    bool pronto_al_volo = (batteria_ok && meteo_ok && modalita_ok && gps_attivo);
    bool allerta = (batteria < 20 || !gps_attivo);

    printf("=== CONTROLLO PRE-VOLO DRONE ===\n");
    printf("Batteria sufficiente : %d\n", batteria_ok);
    printf("Vento sicuro         : %d\n", vento_ok);
    printf("Temperatura valida   : %d\n", temperatura_ok);
    printf("Modalita attiva      : %d\n", modalita_ok);
    printf("Meteo favorevole     : %d\n", meteo_ok);
    printf("Pronto al volo       : %d\n", pronto_al_volo);
    printf("Allerta attiva       : %d\n", allerta);
    return 0;
}
```

La soluzione di riferimento dichiara i dati dei sensori e valuta sette espressioni booleane usando esclusivamente operatori relazionali e logici (`>=`, `<`, `<=`, `!=`, `&&`, `||`, `!`), stampando i `bool` con `%d`. Il punto chiave è la verifica dell'intervallo `temperatura_c >= 0 && temperatura_c <= 40` e la composizione progressiva di `meteo_ok` e `pronto_al_volo`. Gli errori più probabili degli studenti sono concatenare il confronto `0 <= temperatura_c <= 40` (che in C valuta prima `0 <= temperatura_c` ottenendo `0` o `1`, poi confronta quel risultato con `40`), usare `=` al posto di `==` o `!=`, oppure dimenticare `!` davanti a `pioggia` e `gps_attivo`. Sono ugualmente corrette soluzioni che sostituiscano `gps_attivo` con `gps_attivo == true` o che raggruppino le condizioni direttamente dentro `pronto_al_volo`, purché non usino `if` e producano lo stesso output.

### 3.4 - Percentuali e seggi di un sondaggio scolastico

```c
#include <stddef.h>
#include <stdio.h>

int main(void) {
    int favorevoli = 118;
    int contrari = 39;
    int astenuti = 18;
    int totale = favorevoli + contrari + astenuti;
    constexpr int SEGGI_TOTALI = 15;

    int perc_intera = favorevoli * 100 / totale;
    double perc_tardiva = (double)(favorevoli / totale) * 100.0;
    double perc_favorevoli = (double)favorevoli * 100.0 / totale;
    double perc_contrari = (double)contrari * 100.0 / totale;
    double perc_astenuti = (double)astenuti * 100.0 / totale;

    double quota_comitato = (double)favorevoli / totale * SEGGI_TOTALI;
    int seggi_assegnati = (int)quota_comitato;

    short quota_a = 1200;
    short quota_b = 350;
    int somma_quote = quota_a + quota_b;
    size_t dim_espressione = sizeof(quota_a + quota_b);

    printf("Totale risposte: %d\n", totale);
    printf("Percentuale intera favorevoli: %d%%\n", perc_intera);
    printf("Cast tardivo (errato): %.2f%%\n", perc_tardiva);
    printf("Favorevoli: %.2f%%\n", perc_favorevoli);
    printf("Contrari: %.2f%%\n", perc_contrari);
    printf("Astenuti: %.2f%%\n", perc_astenuti);
    printf("Quota comitato (15 seggi): %.2f -> seggi assegnati: %d\n",
           quota_comitato, seggi_assegnati);
    printf("Somma quote short: %d (dimensione espressione: %zu byte)\n",
           somma_quote, dim_espressione);
    return 0;
}
```

La soluzione di riferimento calcola il totale delle risposte e confronta tre modi di dividere: divisione intera (`favorevoli * 100 / totale`), cast tardivo `(double)(favorevoli / totale) * 100.0` (che azzera il risultato perché la divisione tra `int` avviene prima del cast esplicito) e cast preventivo `(double)favorevoli * 100.0 / totale`. Mostra inoltre il troncamento verso lo zero con `(int)quota_comitato` e la promozione intera degli operandi `short` tramite `sizeof(quota_a + quota_b)`. Gli errori più frequenti sono applicare il cast dopo la divisione anche per le percentuali corrette, dimenticare `%%` in `printf` o usare `%d` invece di `%zu` per `size_t`. È valida una variante che scriva `(double)favorevoli / totale * 100.0` o che moltiplichi per `100.0` prima di dividere senza cast, poiché la promozione a `double` avviene comunque.

### 3.5 - Preventivo per la pavimentazione di una terrazza

```c
#include <math.h>
#include <stdio.h>

int main(void) {
    constexpr double LUNGHEZZA = 7.4;
    constexpr double LARGHEZZA = 4.8;
    constexpr double RESA_SCATOLA = 1.44;
    constexpr double PREZZO_SCATOLA = 48.75;
    constexpr double BUDGET = 1200.0;
    constexpr double LUNGHEZZA_ROTOLO = 3.5;
    constexpr double CAPITALE_INIZIALE = 1000.0;
    constexpr double FATTORE_ANNUO = 1.04;
    constexpr double ANNI = 3.0;

    double area = LUNGHEZZA * LARGHEZZA;
    double perimetro = 2.0 * (LUNGHEZZA + LARGHEZZA);
    double diagonale = sqrt(LUNGHEZZA * LUNGHEZZA + LARGHEZZA * LARGHEZZA);
    double scatole = ceil(area / RESA_SCATOLA);
    double rotoli_completi = floor(perimetro / LUNGHEZZA_ROTOLO);
    double resto_perimetro = fmod(perimetro, LUNGHEZZA_ROTOLO);
    double costo_piastrelle = scatole * PREZZO_SCATOLA;
    double costo_arrotondato = round(costo_piastrelle);
    double scostamento = fabs(costo_piastrelle - BUDGET);
    double fondo_finale = CAPITALE_INIZIALE * pow(FATTORE_ANNUO, ANNI);

    printf("Area terrazza: %.2f mq\n", area);
    printf("Diagonale: %.2f m\n", diagonale);
    printf("Scatole necessarie: %.0f\n", scatole);
    printf("Perimetro: %.2f m (rotoli completi: %.0f, resto: %.2f m)\n",
           perimetro, rotoli_completi, resto_perimetro);
    printf("Costo piastrelle: %.2f euro (arrotondato: %.0f euro)\n",
           costo_piastrelle, costo_arrotondato);
    printf("Scostamento dal budget: %.2f euro\n", scostamento);
    printf("Fondo dopo 3 anni: %.2f euro\n", fondo_finale);
    return 0;
}
```

La soluzione di riferimento include `<math.h>` e `<stdio.h>`, definisce le misure come `constexpr double` e usa `sqrt` per la diagonale, `ceil` per le scatole intere (arrotondamento per eccesso per non restare scoperti), `floor` e `fmod` per rotoli completi e resto del perimetro, `round` per il costo arrotondato, `fabs` per lo scostamento assoluto dal budget e `pow` per il montante composto. Gli errori più probabili includono dimenticare `-lm` in fase di collegamento, usare `floor` o `round` al posto di `ceil` per le scatole, tentare di usare `%` su valori `double` invece di `fmod`, oppure calcolare `costo_piastrelle - BUDGET` senza `fabs`. È accettabile calcolare `LUNGHEZZA * LUNGHEZZA` con `pow(LUNGHEZZA, 2.0)` o usare `const` al posto di `constexpr`, purché il programma compili senza avvisi e produca l'output identico.

### 3.6 - Prevenzione dell'overflow e controllo di tolleranza in virgola mobile

```c
#include <float.h>
#include <limits.h>
#include <math.h>
#include <stdio.h>

int main(void) {
    int a = 2'000'000'000;
    int b = 500'000'000;
    bool somma_sicura_int = (a <= INT_MAX - b);
    long long somma_esatta = (long long)a + b;

    unsigned int max_u = UINT_MAX;
    unsigned int dopo_wrap = max_u + 1U;
    unsigned int sotto_zero = 0U - 1U;

    double somma_dec = 0.1 + 0.1 + 0.1;
    double atteso = 0.3;
    bool uguali_esatti = (somma_dec == atteso);
    double errore = fabs(somma_dec - atteso);
    bool uguali_tolleranza = (errore <= 1e-12);

    printf("Somma sicura in int: %d\n", somma_sicura_int);
    printf("Somma esatta in long long: %lld\n", somma_esatta);
    printf("Unsigned UINT_MAX + 1U: %u\n", dopo_wrap);
    printf("Unsigned 0U - 1U: %u\n", sotto_zero);
    printf("0.1 + 0.1 + 0.1 = %.17f\n", somma_dec);
    printf("0.3             = %.17f\n", atteso);
    printf("Confronto con == : %d\n", uguali_esatti);
    printf("Errore assoluto  : %e\n", errore);
    printf("Confronto tolleranza (1e-12): %d\n", uguali_tolleranza);
    printf("Precisione cifre: float=%d, double=%d\n", FLT_DIG, DBL_DIG);
    printf("Epsilon: float=%e, double=%e\n", FLT_EPSILON, DBL_EPSILON);
    return 0;
}
```

La soluzione di riferimento esegue tre verifiche senza provocare comportamento indefinito: controlla la sicurezza della somma di `int` confrontando `a <= INT_MAX - b` prima di sommare e usa `(long long)a + b` per la somma esatta; calcola `UINT_MAX + 1U` e `0U - 1U` sfruttando l'aritmetica modulare definita degli interi senza segno; confronta `0.1 + 0.1 + 0.1` con `0.3` sia con `==` sia con `fabs(somma_dec - atteso) <= 1e-12`, stampando infine le costanti di `<float.h>`. Gli errori più comuni sono verificare `a + b <= INT_MAX` (che causa overflow prima del confronto), scrivere `(long long)(a + b)` (cast tardivo che non evita l'overflow), omettere `U` in `0U - 1U` o usare `%f` invece di `%e` per gli epsilon. È valida una variante che usi `1e-12` o `DBL_EPSILON` solo se rispetta esattamente la soglia `1e-12` richiesta dalla traccia.

## Capitolo 4 - Decisioni

### 4.1 - Tariffa di spedizione a scaglioni

```c
#include <stdio.h>

int main(void) {
    double peso_kg = 6.4;
    bool prioritaria = true;

    if (peso_kg <= 0.0) {
        printf("Peso non valido.\n");
    } else if (peso_kg > 25.0) {
        printf("Pacco fuori misura.\n");
    } else {
        double tariffa_base = 0.0;
        double supplemento = 0.0;

        printf("Peso pacco: %.2f kg\n", peso_kg);
        if (peso_kg <= 2.0) {
            tariffa_base = 5.00;
            printf("Fascia: Leggero\n");
        } else if (peso_kg <= 10.0) {
            tariffa_base = 9.50;
            printf("Fascia: Medio\n");
        } else {
            tariffa_base = 16.00;
            printf("Fascia: Pesante\n");
        }

        if (prioritaria) {
            supplemento = 4.50;
        }

        double totale = tariffa_base + supplemento;
        printf("Tariffa base: %.2f euro\n", tariffa_base);
        printf("Supplemento prioritaria: %.2f euro\n", supplemento);
        printf("Totale spedizione: %.2f euro\n", totale);
    }

    return 0;
}
```

La soluzione di riferimento gestisce il flusso di controllo con una catena `if / else if / else` che esclude prima i casi non validi (`peso_kg <= 0.0` e `peso_kg > 25.0`), poi nel ramo `else` annida un'altra catena `if / else if / else` in ordine crescente di soglia (`<= 2.0`, `<= 10.0`, altrimenti) per assegnare fascia e tariffa base, e infine un `if (prioritaria)` per il supplemento. L'ordine crescente delle soglie evita condizioni doppie e sovrapposizioni. Gli errori più probabili sono scrivere `if` separati senza `else` (eseguendo più rami), invertire l'ordine delle soglie o omettere le parentesi graffe nei blocchi annidati. È valida anche una variante che assegni una variabile `supplemento = prioritaria ? 4.50 : 0.0` oppure che controlli prima l'intervallo valido `peso_kg > 0.0 && peso_kg <= 25.0`, purché mantenga le graffe e produca lo stesso output.

### 4.2 - Controlli difensivi con valutazione a corto circuito

```c
#include <math.h>
#include <stdio.h>

int main(void) {
    int campioni_a = 0;
    int somma_a = 420;
    if (campioni_a > 0 && somma_a / campioni_a >= 50) {
        printf("Sensore A: media sufficiente (%d)\n", somma_a / campioni_a);
    } else if (campioni_a > 0) {
        printf("Sensore A: media insufficiente (%d)\n", somma_a / campioni_a);
    } else {
        printf("Sensore A: nessun campione disponibile\n");
    }

    int campioni_b = 6;
    int somma_b = 390;
    if (campioni_b > 0 && somma_b / campioni_b >= 50) {
        printf("Sensore B: media sufficiente (%d)\n", somma_b / campioni_b);
    } else if (campioni_b > 0) {
        printf("Sensore B: media insufficiente (%d)\n", somma_b / campioni_b);
    } else {
        printf("Sensore B: nessun campione disponibile\n");
    }

    double a = 1.0;
    double b = -5.0;
    double c = 6.0;
    double delta = b * b - 4.0 * a * c;
    if (fabs(a) > 1e-12 && delta >= 0.0 && sqrt(delta) > 0.0) {
        double radice_delta = sqrt(delta);
        double x1 = (-b - radice_delta) / (2.0 * a);
        double x2 = (-b + radice_delta) / (2.0 * a);
        printf("Equazione: due radici reali distinte (x1 = %.2f, x2 = %.2f)\n", x1, x2);
    } else {
        printf("Equazione: nessuna coppia di radici reali distinte\n");
    }

    double tensione = 0.1 + 0.2;
    double nominale = 0.3;
    if (fabs(tensione - nominale) <= 1e-9) {
        printf("Tensione: entro la tolleranza nominale\n");
    } else {
        printf("Tensione: fuori tolleranza\n");
    }

    return 0;
}
```

La soluzione di riferimento sfrutta la valutazione a corto circuito dell'operatore `&&` per proteggere operazioni potenzialmente pericolose: per i sensori controlla `campioni > 0` prima della divisione `somma / campioni`, evitando la divisione per zero; per l'equazione controlla `fabs(a) > 1e-12` e `delta >= 0.0` prima di chiamare `sqrt(delta)`; infine confronta `0.1 + 0.2` con `0.3` tramite `fabs(tensione - nominale) <= 1e-9`. Gli errori più comuni degli studenti sono invertire l'ordine degli operandi nella guardia con `&&`, usare `==` tra valori in virgola mobile o dimenticare `-lm` in compilazione. Sono accettabili varianti che annidino gli `if` al posto di concatenarli con `&&` oppure che salvino la media intera in una variabile dopo aver verificato `campioni > 0`, purché non eseguano mai divisioni per zero o radici di numeri negativi.

### 4.3 - Biglietteria ferroviaria con switch e [[fallthrough]]

```c
#include <stdio.h>

int main(void) {
    char codice_treno = 'i';
    int distanza_km = 150;
    int livello_servizio = 2;

    double tariffa_km = 0.0;
    bool codice_valido = true;

    switch (codice_treno) {
        case 'R':
        case 'r':
            tariffa_km = 0.12;
            printf("Categoria treno: Regionale\n");
            break;
        case 'I':
        case 'i':
            tariffa_km = 0.18;
            printf("Categoria treno: Intercity\n");
            break;
        case 'A':
        case 'a':
            tariffa_km = 0.26;
            printf("Categoria treno: Alta Velocita\n");
            break;
        default:
            codice_valido = false;
            printf("Codice treno non valido.\n");
            break;
    }

    if (codice_valido) {
        double prezzo_base = distanza_km * tariffa_km;
        printf("Distanza: %d km\n", distanza_km);
        printf("Prezzo base: %.2f euro\n", prezzo_base);
        printf("Servizi inclusi (livello %d):\n", livello_servizio);

        switch (livello_servizio) {
            case 3:
                printf("- Accesso lounge stazione\n");
                [[fallthrough]];
            case 2:
                printf("- Posto riservato con presa elettrica\n");
                [[fallthrough]];
            case 1:
                printf("- Trasporto bagaglio a mano\n");
                break;
            default:
                printf("- Livello servizio non riconosciuto\n");
                break;
        }
    }

    return 0;
}
```

La soluzione di riferimento usa due `switch`: il primo su `codice_treno` raggruppa le etichette `case` maiuscole e minuscole senza `break` intermedi per impostare la tariffa e stampare la categoria, gestendo in `default` i codici errati tramite `codice_valido`; il secondo su `livello_servizio` sfrutta il fall-through intenzionale dal livello 3 verso 2 e 1, annotando ciascun passaggio con l'attributo C23 `[[fallthrough]];` per evitare avvisi del compilatore. Gli errori più frequenti sono dimenticare `break` nel primo `switch`, omettere `[[fallthrough]];` nel secondo o dimenticare `default`. Una variante che usi `if / else if` al posto di `switch` non rispetta la consegna; è invece accettabile calcolare e stampare `prezzo_base` dentro ciascun ramo del primo `switch` oppure usare `default` per impostare direttamente un flag di uscita.

### 4.4 - Valutazione di una gara di salto in lungo con ?:

```c
#include <stdio.h>

int main(void) {
    double salto_1 = 6.45;
    double salto_2 = 6.78;
    double vento_ms = 1.6;
    bool categoria_junior = true;

    const double miglior_salto = (salto_1 >= salto_2) ? salto_1 : salto_2;
    const double peggior_salto = (salto_1 <= salto_2) ? salto_1 : salto_2;
    const double scarto = (salto_1 >= salto_2) ? (salto_1 - salto_2) : (salto_2 - salto_1);
    const double soglia_qualifica = categoria_junior ? 6.50 : 7.10;
    const char esito_vento = (vento_ms <= 2.0) ? 'V' : 'I';
    const int punti_base = (miglior_salto >= soglia_qualifica) ? 100 : 60;
    const int punti_totali = punti_base + (esito_vento == 'V' ? 15 : 0);

    printf("Miglior salto: %.2f m\n", miglior_salto);
    printf("Peggior salto: %.2f m\n", peggior_salto);
    printf("Scarto tra i salti: %.2f m\n", scarto);
    printf("Soglia qualifica: %.2f m\n", soglia_qualifica);
    printf("Codice vento: %c\n", esito_vento);
    printf("Punti base: %d\n", punti_base);
    printf("Punti totali: %d\n", punti_totali);

    if (miglior_salto >= soglia_qualifica) {
        printf("Esito: Qualificato per la finale\n");
    } else {
        printf("Esito: Non qualificato\n");
    }

    return 0;
}
```

La soluzione di riferimento usa l'operatore condizionale `?:` per inizializzare direttamente sette variabili `const` (cosa impossibile con `if / else` senza variabili mutabili), includendo le parentesi tonde in `punti_base + (esito_vento == 'V' ? 15 : 0)` perché `?:` ha precedenza inferiore a `+`. Usa poi un semplice `if / else` per stampare l'esito finale. Gli errori più probabili sono omettere le parentesi attorno a `?:` nell'espressione di `punti_totali` (alterando il risultato perché `punti_base + esito_vento == 'V'` verrebbe valutato come condizione), annidare più `?:` riducendo la leggibilità o provare a dichiarare `const` senza inizializzatore. È ugualmente valida una variante che scriva `miglior_salto - peggior_salto` per `scarto` usando `?:` oppure che inverta le condizioni di confronto mantenendo i valori `const` identici.

## Capitolo 5 - Leggere dalla tastiera

### 5.1 - Scheda di iscrizione al torneo di scacchi

```c
#include <stdio.h>

int main(void) {
    char giocatore[100];
    char circolo[100];

    printf("Inserisci il nome del giocatore:\n");
    if (fgets(giocatore, (int)sizeof(giocatore), stdin) == nullptr) {
        printf("Errore: lettura del giocatore interrotta.\n");
        return 1;
    }

    printf("Inserisci il circolo di appartenenza:\n");
    if (fgets(circolo, (int)sizeof(circolo), stdin) == nullptr) {
        printf("Errore: lettura del circolo interrotta.\n");
        return 1;
    }

    printf("=== ISCRIZIONE TORNEO ===\n");
    printf("Giocatore: %s", giocatore);
    printf("Circolo: %s", circolo);
    return 0;
}
```

La soluzione di riferimento alloca due buffer `giocatore` e `circolo` di 100 byte e legge una riga alla volta da `stdin` con `fgets`, passando `(int)sizeof(...)` come limite e confrontando il valore restituito con `nullptr` per intercettare subito la fine dell'input. Poiché `fgets` conserva il ritorno a capo `\n` nel buffer quando la riga entra nei 99 caratteri utili, la stampa finale con `%s` non aggiunge un ulteriore `\n`. Gli errori più frequenti degli studenti sono dimenticare il cast `(int)` o scrivere la dimensione a mano invece di usare `sizeof`, oppure aggiungere `\n` nelle `printf` finali ottenendo righe vuote indesiderate. Sono altrettanto corrette soluzioni che usano una costante simbolica per la dimensione o `NULL` al posto di `nullptr` su compilatori pre-C23.

### 5.2 - Riepilogo di una sessione di ricarica elettrica

```c
#include <stdio.h>

int main(void) {
    char riga[128];
    double energia_kwh = 0.0;
    double tariffa_kwh = 0.0;
    int minuti_sosta = 0;
    char codice_tessera = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%lf %lf", &energia_kwh, &tariffa_kwh) != 2) {
        printf("Errore: prima riga non valida.\n");
        return 1;
    }
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &minuti_sosta, &codice_tessera) != 2) {
        printf("Errore: seconda riga non valida.\n");
        return 1;
    }
    if (energia_kwh < 0.0 || tariffa_kwh < 0.0 || minuti_sosta < 0) {
        printf("Errore: valori negativi non ammessi.\n");
        return 1;
    }

    double aliquota_sconto = 0.0;
    switch (codice_tessera) {
        case 'A':
        case 'a':
            aliquota_sconto = 0.10;
            break;
        case 'O':
        case 'o':
            aliquota_sconto = 0.0;
            break;
        default:
            printf("Errore: codice tessera non valido.\n");
            return 1;
    }

    double costo_lordo = energia_kwh * tariffa_kwh;
    double sconto = costo_lordo * aliquota_sconto;
    double totale = costo_lordo - sconto;
    printf("Energia: %.2f kWh\n", energia_kwh);
    printf("Costo lordo: %.2f euro\n", costo_lordo);
    printf("Sconto: %.2f euro\n", sconto);
    printf("Totale da pagare: %.2f euro\n", totale);
    if (minuti_sosta > 0) {
        double potenza_media = energia_kwh / (minuti_sosta / 60.0);
        printf("Potenza media: %.2f kW\n", potenza_media);
    } else {
        printf("Potenza media: non calcolabile\n");
    }
    return 0;
}
```

La soluzione separa la lettura della riga con `fgets` dall'estrazione dei campi con `sscanf`, verificando in sequenza che `fgets` non restituisca `nullptr` e che ogni `sscanf` restituisca esattamente `2`. Dopo aver controllato la non negatività dei valori numerici, uno `switch` su `codice_tessera` gestisce maiuscole e minuscole, mentre un `if` protegge il calcolo di `potenza_media` dal caso `minuti_sosta == 0`. Gli studenti sbagliano spesso scrivendo `%f` invece di `%lf` per i `double`, omettendo `&` davanti alle variabili, dimenticando lo spazio prima di `%c` (leggendo così lo spazio separatore) o controllando `sscanf(...) != 0` invece di `== 2` (fallendo su righe vuote che restituiscono `EOF`). Sono valide anche soluzioni con `if`/`else if` al posto di `switch` o che stampano gli errori su `stderr`.

### 5.3 - Validatore di prenotazione per una sala conferenze

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    int fila = 0;
    int posto = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) {
        fprintf(stderr, "Errore: fine dell'input durante la lettura della fila.\n");
        return EXIT_FAILURE;
    }
    if (sscanf(riga, "%d %c", &fila, &extra) != 1) {
        fprintf(stderr, "Errore: formato della fila non valido.\n");
        return EXIT_FAILURE;
    }
    if (fila < 1 || fila > 20) {
        fprintf(stderr, "Errore: la fila deve essere compresa tra 1 e 20.\n");
        return EXIT_FAILURE;
    }

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) {
        fprintf(stderr, "Errore: fine dell'input durante la lettura del posto.\n");
        return EXIT_FAILURE;
    }
    if (sscanf(riga, "%d %c", &posto, &extra) != 1) {
        fprintf(stderr, "Errore: formato del posto non valido.\n");
        return EXIT_FAILURE;
    }
    if (posto < 1 || posto > 15) {
        fprintf(stderr, "Errore: il posto deve essere compreso tra 1 e 15.\n");
        return EXIT_FAILURE;
    }

    fprintf(stdout, "Prenotazione confermata: fila %d, posto %d\n", fila, posto);
    if (fila <= 5) {
        fprintf(stdout, "Settore: Platea anteriore\n");
    } else if (fila <= 12) {
        fprintf(stdout, "Settore: Platea centrale\n");
    } else {
        fprintf(stdout, "Settore: Platea posteriore\n");
    }
    if (posto == 1 || posto == 15) {
        fprintf(stdout, "Posizione: Corridoio\n");
    } else {
        fprintf(stdout, "Posizione: Interno\n");
    }
    return EXIT_SUCCESS;
}
```

La soluzione legge `fila` e `posto` in due passaggi distinti con `fgets`, applicando per ciascuno tre controlli ordinati: fine dell'input (`nullptr`), formato tramite `sscanf(riga, "%d %c", ..., &extra) != 1` per rifiutare caratteri spuri in coda, e appartenenza all'intervallo ammesso. Ogni errore viene inviato su `stderr` con `fprintf` terminando con `EXIT_FAILURE`, mentre l'esito positivo scrive su `stdout` e restituisce `EXIT_SUCCESS`. Gli errori tipici riguardano l'inversione dell'ordine dei controlli (leggendo variabili non inizializzate), la dimenticanza di `<stdlib.h>` o l'uso di `printf` invece di `fprintf(stderr, ...)`. È ugualmente corretta una soluzione che usa `printf` per l'uscita standard anziché `fprintf(stdout, ...)`, oppure che accorpa le condizioni di errore mantenendo lo stesso ordine logico.

### 5.4 - Verifica di un codice di accesso con getchar e putchar

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int c1 = getchar();
    int c2 = getchar();
    int c3 = getchar();
    int c4 = getchar();
    int c5 = getchar();

    if (c1 == EOF || c2 == EOF || c3 == EOF || c4 == EOF) {
        fprintf(stderr, "Errore: codice incompleto (fine dell'input).\n");
        return EXIT_FAILURE;
    }
    if (c5 != '\n' && c5 != EOF) {
        fprintf(stderr, "Errore: il codice deve avere esattamente 4 caratteri.\n");
        return EXIT_FAILURE;
    }
    if ((c1 != 'A' && c1 != 'B' && c1 != 'C') ||
        c2 < '0' || c2 > '9' || c3 < '0' || c3 > '9' || c4 < '0' || c4 > '9') {
        fprintf(stderr, "Errore: formato codice non valido.\n");
        return EXIT_FAILURE;
    }

    int d1 = c2 - '0';
    int d2 = c3 - '0';
    int d3 = c4 - '0';
    int numero = d1 * 100 + d2 * 10 + d3;
    int somma_cifre = d1 + d2 + d3;
    int controllo = somma_cifre % 10;

    printf("Codice verificato: ");
    putchar(c1);
    putchar('-');
    putchar(c2);
    putchar(c3);
    putchar(c4);
    putchar('-');
    putchar('0' + controllo);
    putchar('\n');

    switch (c1) {
        case 'A':
            printf("Settore: Archivio\n");
            break;
        case 'B':
            printf("Settore: Biblioteca\n");
            break;
        default:
            printf("Settore: Centro calcolo\n");
            break;
    }
    printf("Numero: %d\n", numero);
    printf("Somma cifre: %d\n", somma_cifre);
    return EXIT_SUCCESS;
}
```

La soluzione legge esattamente cinque caratteri con `getchar()` in variabili `int` (`c1`..`c4` per il codice e `c5` per il terminatore di riga), verificando prima l'assenza di `EOF` nei primi quattro, poi che `c5` sia `'\n'` o `EOF`, quindi la validità del settore e delle tre cifre. Converte ciascuna cifra con `c - '0'`, ricostruisce `numero`, `somma_cifre` e `controllo`, e stampa il codice formattato carattere per carattere con `putchar` (usando `'0' + controllo`). L'errore più insidioso degli studenti è dichiarare `c1`..`c5` come `char` invece di `int`, rendendo `EOF` indistinguibile da caratteri validi o causando confronti sempre falsi; altri errori comuni sono dimenticare il controllo su `c5` o stampare `controllo` senza sommare `'0'`. Soluzioni che usano `if`/`else if` invece di `switch` per il settore sono equivalenti.

## Capitolo 6 - Ripetizioni

### 6.1 - Statistiche delle temperature giornaliere

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    double temp = 0.0;
    char extra = '\0';
    int conteggio = 0;
    int giorni_gelo = 0;
    double somma = 0.0;
    double minima = 0.0;
    double massima = 0.0;

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%lf %c", &temp, &extra) != 1) {
            fprintf(stderr, "Errore: temperatura non valida.\n");
            return EXIT_FAILURE;
        }
        if (conteggio == 0) {
            minima = temp;
            massima = temp;
        } else {
            if (temp < minima) {
                minima = temp;
            }
            if (temp > massima) {
                massima = temp;
            }
        }
        if (temp <= 0.0) {
            ++giorni_gelo;
        }
        somma += temp;
        ++conteggio;
    }

    if (conteggio == 0) {
        printf("Nessuna temperatura inserita.\n");
        return EXIT_SUCCESS;
    }

    double media = somma / conteggio;
    printf("Letture valide: %d\n", conteggio);
    printf("Minima: %.2f C\n", minima);
    printf("Massima: %.2f C\n", massima);
    printf("Media: %.2f C\n", media);
    printf("Giorni con gelo (<= 0 C): %d\n", giorni_gelo);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento legge righe da `stdin` con un ciclo `while` basato su `fgets(...) != nullptr`, validando ogni riga con `sscanf(riga, "%lf %c", &temp, &extra) != 1`. Quando `conteggio == 0`, inizializza `minima` e `massima` al primo valore valido letto, evitando soglie arbitrarie come `0.0`. Al termine del ciclo gestisce il caso limite di stream vuoto (`conteggio == 0`) prima di calcolare `media`. Gli errori più probabili degli studenti sono inizializzare `minima = 0.0` (fallendo se tutte le temperature sono positive) o dividere `somma / conteggio` senza controllare `conteggio == 0`. È ugualmente corretta una soluzione che usa una variabile booleana `primo` per il primo elemento o che gestisce le righe vuote in modo diverso se non richiesto diversamente.

### 6.2 - Analisi delle cifre di un intero non negativo con do-while

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    long long numero = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%lld %c", &numero, &extra) != 1 ||
        numero < 0 || numero > 1'000'000'000LL) {
        fprintf(stderr, "Errore: inserisci un intero tra 0 e 1000000000.\n");
        return EXIT_FAILURE;
    }

    long long residuo = numero;
    int conteggio_cifre = 0;
    int somma_cifre = 0;
    int cifra_massima = 0;
    long long inverso = 0;

    do {
        int cifra = (int)(residuo % 10);
        ++conteggio_cifre;
        somma_cifre += cifra;
        if (cifra > cifra_massima) {
            cifra_massima = cifra;
        }
        inverso = inverso * 10 + cifra;
        residuo /= 10;
    } while (residuo > 0);

    printf("Numero: %lld\n", numero);
    printf("Cifre: %d\n", conteggio_cifre);
    printf("Somma cifre: %d\n", somma_cifre);
    printf("Cifra massima: %d\n", cifra_massima);
    printf("Numero invertito: %lld\n", inverso);
    return EXIT_SUCCESS;
}
```

La soluzione valida l'ingresso `long long` nell'intervallo `0..1'000'000'000`, poi esegue un ciclo `do-while` su `residuo` estraendo le cifre con `% 10` e `/= 10` fino a `residuo > 0`. Il costrutto `do-while` garantisce almeno un'iterazione, gestendo naturalmente il caso `numero == 0` (`1` cifra, somma `0`, massima `0`, inverso `0`) senza un `if` dedicato. Gli studenti sbagliano spesso dichiarando `residuo` dentro il blocco `do` (rendendolo invisibile nella condizione `while`), dimenticando il punto e virgola finale dopo `while (residuo > 0);`, oppure usando `int` per `inverso` rischiando overflow. È accettabile anche un ciclo `while` con gestione esplicita del caso `0`, ma va segnalato che `do-while` era richiesto dalla traccia.

### 6.3 - Piano di risparmio mensile con ciclo for

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    double capitale_iniziale = 0.0;
    double versamento_mensile = 0.0;
    double tasso_annuo = 0.0;
    int mesi = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%lf %lf %lf %d %c",
               &capitale_iniziale, &versamento_mensile, &tasso_annuo, &mesi, &extra) != 4 ||
        capitale_iniziale < 0.0 || versamento_mensile < 0.0 ||
        tasso_annuo < 0.0 || tasso_annuo > 50.0 || mesi < 1 || mesi > 60) {
        fprintf(stderr, "Errore: parametri del piano non validi.\n");
        return EXIT_FAILURE;
    }

    double tasso_mensile = (tasso_annuo / 100.0) / 12.0;
    double saldo = capitale_iniziale;
    double totale_versato = capitale_iniziale;
    double interessi_totali = 0.0;

    for (int mese = 1; mese <= mesi; ++mese) {
        double interessi = saldo * tasso_mensile;
        interessi_totali += interessi;
        saldo += interessi + versamento_mensile;
        totale_versato += versamento_mensile;
        printf("Mese %2d: interessi = %.2f, saldo = %.2f\n", mese, interessi, saldo);
    }

    printf("Totale versato: %.2f\n", totale_versato);
    printf("Interessi maturati: %.2f\n", interessi_totali);
    printf("Saldo finale: %.2f\n", saldo);
    return EXIT_SUCCESS;
}
```

La soluzione legge e valida i quattro parametri su una sola riga con `sscanf(..., &extra) != 4`, calcola `tasso_mensile` e usa un ciclo `for` con `mese` da `1` a `mesi` inclusi (`<=`). A ogni iterazione calcola `interessi` sul `saldo` corrente, aggiorna `interessi_totali`, `saldo` e `totale_versato`, e stampa la riga formattata con `%2d` e `%.2f`. Gli errori tipici sono gli off-by-one (`mese < mesi` partendo da `1`, saltando l'ultimo mese), il calcolo degli interessi dopo aver sommato `versamento_mensile` al saldo, oppure l'uso di un contatore `double` al posto di `int`. Soluzioni che dichiarano `mese` prima del `for` o che calcolano `totale_versato` alla fine come `capitale_iniziale + mesi * versamento_mensile` sono equivalenti.

### 6.4 - Carico di un furgone con break e continue

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    constexpr double CAPACITA_MAX = 50.0;
    char riga[128];
    int caricati = 0;
    int scartati = 0;
    int righe_vuote = 0;
    double carico_attuale = 0.0;
    int motivo_arresto = 0;

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        char primo = '\0';
        if (sscanf(riga, " %c", &primo) == EOF) {
            ++righe_vuote;
            continue;
        }

        double peso = 0.0;
        char extra = '\0';
        if (sscanf(riga, "%lf %c", &peso, &extra) != 1) {
            fprintf(stderr, "Errore: peso non valido.\n");
            return EXIT_FAILURE;
        }
        if (peso == 0.0) {
            motivo_arresto = 1;
            break;
        }
        if (peso < 0.0) {
            ++scartati;
            continue;
        }
        if (carico_attuale + peso > CAPACITA_MAX) {
            motivo_arresto = 2;
            break;
        }
        carico_attuale += peso;
        ++caricati;
    }

    printf("Pacchi caricati: %d\n", caricati);
    printf("Peso totale: %.2f kg\n", carico_attuale);
    printf("Pacchi scartati: %d\n", scartati);
    printf("Righe vuote ignorate: %d\n", righe_vuote);
    switch (motivo_arresto) {
        case 1:
            printf("Arresto: codice sentinella\n");
            break;
        case 2:
            printf("Arresto: furgone pieno\n");
            break;
        default:
            printf("Arresto: fine dell'input\n");
            break;
    }
    return EXIT_SUCCESS;
}
```

La soluzione legge le righe con `while (fgets(...) != nullptr)`, usa `sscanf(riga, " %c", &primo) == EOF` per intercettare righe vuote o di soli spazi e saltarle con `continue`, poi estrae `peso`. Con `peso == 0.0` imposta `motivo_arresto = 1` e usa `break`; con `peso < 0.0` incrementa `scartati` e usa `continue`; se `carico_attuale + peso > CAPACITA_MAX` imposta `motivo_arresto = 2` e usa `break`. Gli studenti sbagliano spesso l'ordine dei controlli (ad esempio scambiando `peso == 0.0` e `peso < 0.0` o controllando la capacità prima del sentinella), oppure dimenticano di registrare `motivo_arresto` prima del `break`. È valida anche una soluzione che usa `if`/`else if` al posto di `switch` finale o un `enum`/costanti intere per il motivo di arresto.

### 6.5 - Tabella di divisibilità con cicli annidati e invarianti

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    int n = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n, &extra) != 1 ||
        n < 2 || n > 12) {
        fprintf(stderr, "Errore: inserisci un intero compreso tra 2 e 12.\n");
        return EXIT_FAILURE;
    }

    int conteggio_primi = 0;
    int miglior_numero = 1;
    int max_divisori = 0;

    printf("Tabella di divisibilita (1..%d):\n", n);
    // Invariante esterno: stampate le righe 1..riga_val-1 con statistiche aggiornate
    for (int riga_val = 1; riga_val <= n; ++riga_val) {
        int divisori = 0;
        printf("%2d:", riga_val);
        // Invariante interno: divisori conta i divisori di riga_val in 1..col-1
        for (int col = 1; col <= n; ++col) {
            putchar(' ');
            if (riga_val % col == 0) {
                putchar('X');
                ++divisori;
            } else {
                putchar('.');
            }
        }
        if (divisori == 2) {
            printf(" | divisori: %d (primo)\n", divisori);
            ++conteggio_primi;
        } else {
            printf(" | divisori: %d\n", divisori);
        }
        if (divisori > max_divisori) {
            max_divisori = divisori;
            miglior_numero = riga_val;
        }
    }

    printf("Numeri primi trovati: %d\n", conteggio_primi);
    printf("Numero con piu divisori: %d (%d divisori)\n", miglior_numero, max_divisori);
    return EXIT_SUCCESS;
}
```

La soluzione legge `n` in `2..12` e usa due cicli `for` annidati (`riga_val` e `col` da `1` a `n`), azzerando `divisori` all'inizio di ogni iterazione esterna e stampando `'X'` o `'.'` con `putchar`. Nei commenti esplicita l'invariante esterno (righe già stampate e statistiche aggiornate) e interno (`divisori` conta i divisori di `riga_val` in `1..col-1`). Con `divisori > max_divisori` (stretto) conserva il numero più piccolo in caso di parità. Gli errori più comuni sono dimenticare di azzerare `divisori` dentro il ciclo esterno, usare `>=` invece di `>` per `miglior_numero`, o confondere `riga_val % col` con `col % riga_val`. Soluzioni che usano `printf` al posto di `putchar` per `'X'` e `'.'` sono funzionalmente equivalenti, ma `putchar` era indicato dalla traccia.

## Capitolo 7 - Funzioni

### 7.1 - Scheda di un lotto di terreno rettangolare

```c
#include <math.h>
#include <stdio.h>
#include <stdlib.h>

void stampa_intestazione(void) {
    printf("=== SCHEDA LOTTO ===\n");
}

double calcola_area(double larghezza, double lunghezza) {
    return larghezza * lunghezza;
}

double calcola_perimetro(double larghezza, double lunghezza) {
    return 2.0 * (larghezza + lunghezza);
}

bool e_quadrato(double larghezza, double lunghezza) {
    return fabs(larghezza - lunghezza) <= 1e-9;
}

int main(void) {
    char riga[128];
    double larghezza = 0.0;
    double lunghezza = 0.0;
    double prezzo_mq = 0.0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%lf %lf %lf %c", &larghezza, &lunghezza, &prezzo_mq, &extra) != 3 ||
        larghezza <= 0.0 || lunghezza <= 0.0 || prezzo_mq < 0.0) {
        fprintf(stderr, "Errore: dati del lotto non validi.\n");
        return EXIT_FAILURE;
    }

    double area = calcola_area(larghezza, lunghezza);
    double perimetro = calcola_perimetro(larghezza, lunghezza);
    double valore = area * prezzo_mq;

    stampa_intestazione();
    printf("Area: %.2f mq\n", area);
    printf("Perimetro: %.2f m\n", perimetro);
    if (e_quadrato(larghezza, lunghezza)) {
        printf("Forma: Quadrato\n");
    } else {
        printf("Forma: Rettangolo\n");
    }
    printf("Valore stimato: %.2f euro\n", valore);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento definisce prima di `main` le quattro funzioni richieste (`stampa_intestazione`, `calcola_area`, `calcola_perimetro`, `e_quadrato`), poi in `main` legge e valida la riga di ingresso con `fgets` e `sscanf(..., &extra) != 3`, controllando `larghezza > 0.0`, `lunghezza > 0.0` e `prezzo_mq >= 0.0`. Per il predicato `bool`, `e_quadrato` usa `fabs(larghezza - lunghezza) <= 1e-9` evitando il confronto diretto `==` tra `double`. Gli errori più comuni degli studenti sono confrontare i `double` con `==`, dimenticare `<math.h>` per `fabs`, oppure omettere `void` tra parentesi in `stampa_intestazione(void)`. Sono valide anche soluzioni che usano i prototipi prima di `main` e le definizioni dopo, oppure che includono `<stdbool.h>` su compilatori pre-C23.

### 7.2 - Percorso di un rover con prototipi, passaggio per valore e abs/labs/llabs

```c
#include <stdio.h>
#include <stdlib.h>

long distanza_manhattan(long x1, long y1, long x2, long y2);
int sbilanciamento_assi(long x1, long y1, long x2, long y2);
long long differenza_energia(long long e1, long long e2);
int applica_margine(int soglia);

int main(void) {
    char riga[128];
    long x1 = 0, y1 = 0, x2 = 0, y2 = 0;
    int soglia = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%ld %ld %ld %ld %d %c", &x1, &y1, &x2, &y2, &soglia, &extra) != 5 ||
        labs(x1) > 1'000'000L || labs(y1) > 1'000'000L ||
        labs(x2) > 1'000'000L || labs(y2) > 1'000'000L ||
        soglia < 0 || soglia > 10'000'000) {
        fprintf(stderr, "Errore: parametri del percorso non validi.\n");
        return EXIT_FAILURE;
    }

    long distanza = distanza_manhattan(x1, y1, x2, y2);
    int sbilanciamento = sbilanciamento_assi(x1, y1, x2, y2);
    long long e1 = (long long)x1 * x1 + (long long)y1 * y1;
    long long e2 = (long long)x2 * x2 + (long long)y2 * y2;
    long long diff_en = differenza_energia(e1, e2);
    int soglia_estesa = applica_margine(soglia);

    printf("Distanza Manhattan: %ld\n", distanza);
    printf("Sbilanciamento assi: %d\n", sbilanciamento);
    printf("Differenza energia: %lld\n", diff_en);
    printf("Soglia originale in main: %d\n", soglia);
    printf("Soglia estesa restituita: %d\n", soglia_estesa);
    if (distanza <= soglia_estesa) {
        printf("Esito: Entro soglia estesa\n");
    } else {
        printf("Esito: Oltre soglia estesa\n");
    }
    return EXIT_SUCCESS;
}

long distanza_manhattan(long x1, long y1, long x2, long y2) {
    return labs(x2 - x1) + labs(y2 - y1);
}

int sbilanciamento_assi(long x1, long y1, long x2, long y2) {
    long dx = labs(x2 - x1);
    long dy = labs(y2 - y1);
    return abs((int)(dx - dy));
}

long long differenza_energia(long long e1, long long e2) {
    return llabs(e1 - e2);
}

int applica_margine(int soglia) {
    soglia += 10;
    return soglia;
}
```

La soluzione dichiara i quattro prototipi prima di `main` e colloca le definizioni dopo `main`, illustrando il passaggio per valore tramite `applica_margine`: modificare il parametro `soglia` nella funzione non altera la variabile `soglia` in `main`, che rimane invariata. Per gli scarti di coordinate e di energia usa `labs`, `abs` e `llabs`, mentre i limiti imposti in ingresso prevengono overflow e comportamento indefinito su `INT_MIN`/`LONG_MIN`/`LLONG_MIN`. Gli studenti sbagliano spesso scrivendo `abs` per valori `long` o `long long` (troncando il valore), dimenticando il cast `(long long)` prima di `x1 * x1`, oppure aspettandosi che `applica_margine` modifichi la variabile di `main`. Soluzioni con `return soglia + 10;` in `applica_margine` sono equivalenti.

### 7.3 - Registratore di consumi elettrici con variabili static locali

```c
#include <stdio.h>
#include <stdlib.h>

long aggiorna_totale_wh(int consumo);
int aggiorna_picco_wh(int consumo);
int conta_oltre_soglia(int consumo, int soglia);

int main(void) {
    constexpr int SOGLIA_WH = 500;
    char riga[128];
    int consumo = 0;
    char extra = '\0';
    int cicli = 0;
    long totale = 0;
    int picco = 0;
    int oltre_soglia = 0;

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%d %c", &consumo, &extra) != 1 ||
            consumo < 0 || consumo > 100'000) {
            fprintf(stderr, "Errore: consumo non valido.\n");
            return EXIT_FAILURE;
        }
        ++cicli;
        totale = aggiorna_totale_wh(consumo);
        picco = aggiorna_picco_wh(consumo);
        oltre_soglia = conta_oltre_soglia(consumo, SOGLIA_WH);
        printf("Ciclo %d: consumo=%d Wh, cumulato=%ld Wh, picco=%d Wh\n",
               cicli, consumo, totale, picco);
    }

    if (cicli == 0) {
        printf("Nessun ciclo registrato.\n");
        return EXIT_SUCCESS;
    }
    printf("Cicli totali: %d\n", cicli);
    printf("Consumo totale: %ld Wh\n", totale);
    printf("Picco massimo: %d Wh\n", picco);
    printf("Cicli sopra %d Wh: %d\n", SOGLIA_WH, oltre_soglia);
    return EXIT_SUCCESS;
}

long aggiorna_totale_wh(int consumo) {
    static long totale = 0;
    totale += consumo;
    return totale;
}

int aggiorna_picco_wh(int consumo) {
    static int picco = -1;
    if (consumo > picco) {
        picco = consumo;
    }
    return picco;
}

int conta_oltre_soglia(int consumo, int soglia) {
    static int conteggio = 0;
    if (consumo > soglia) {
        ++conteggio;
    }
    return conteggio;
}
```

La soluzione mantiene lo stato cumulativo in tre funzioni con prototipo prima di `main`, usando variabili locali `static`: `totale` in `aggiorna_totale_wh`, `picco = -1` in `aggiorna_picco_wh` (valido perché i consumi sono `>= 0`) e `conteggio` in `conta_oltre_soglia`. In `main`, `constexpr int SOGLIA_WH = 500;` fissa la soglia e il ciclo `while` salva i valori restituiti per il riepilogo finale, gestendo il caso di input vuoto. Gli errori più frequenti sono dimenticare `static` (azzerando lo stato a ogni chiamata), inizializzare `picco` a `0` senza distinguere il caso di consumi tutti nulli, o usare variabili globali mutabili al posto di `static` locale. È accettabile anche un'inizializzazione esplicita con un flag `static bool primo = true;` per `picco`.

### 7.4 - Potenza veloce, somma delle cifre e stampa binaria con ricorsione

```c
#include <stdio.h>
#include <stdlib.h>

long long potenza_veloce(int base, int esponente);
int somma_cifre_ric(long long n);
void stampa_binario_ric(long long n);

int main(void) {
    char riga[128];
    int base = 0;
    int esponente = 0;
    long long numero = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %lld %c", &base, &esponente, &numero, &extra) != 3 ||
        base < -10 || base > 10 || esponente < 0 || esponente > 15 ||
        numero < 0 || numero > 1'000'000'000LL) {
        fprintf(stderr, "Errore: parametri non validi.\n");
        return EXIT_FAILURE;
    }

    printf("Potenza %d^%d: %lld\n", base, esponente, potenza_veloce(base, esponente));
    printf("Somma cifre di %lld: %d\n", numero, somma_cifre_ric(numero));
    printf("Binario di %lld: ", numero);
    stampa_binario_ric(numero);
    putchar('\n');
    return EXIT_SUCCESS;
}

long long potenza_veloce(int base, int esponente) {
    if (esponente == 0) {
        return 1;
    }
    long long meta = potenza_veloce(base, esponente / 2);
    if (esponente % 2 == 0) {
        return meta * meta;
    }
    return meta * meta * base;
}

int somma_cifre_ric(long long n) {
    if (n < 10) {
        return (int)n;
    }
    return (int)(n % 10) + somma_cifre_ric(n / 10);
}

void stampa_binario_ric(long long n) {
    if (n >= 2) {
        stampa_binario_ric(n / 2);
    }
    putchar('0' + (int)(n % 2));
}
```

La soluzione implementa tre funzioni ricorsive pure senza cicli: `potenza_veloce` con caso base `esponente == 0` e una sola chiamata ricorsiva su `esponente / 2` salvata in `meta`; `somma_cifre_ric` con caso base `n < 10`; `stampa_binario_ric` che richiama se stessa su `n / 2` prima di stampare `'0' + (int)(n % 2)` con `putchar` durante la risalita della pila delle chiamate. Gli studenti sbagliano spesso chiamando `potenza_veloce` due volte invece di usare `meta` (perdendo l'efficienza), stampando il bit prima della chiamata ricorsiva (ottenendo il binario invertito), o non gestendo `n == 0` in `stampa_binario_ric`. Soluzioni che usano `if (n == 0)` separato in `stampa_binario_ric` sono corrette purché stampino `0`.

### 7.5 - Validatore di calendario e distanza tra due date

```c
#include <stdio.h>
#include <stdlib.h>

bool e_bisestile(int anno);
int giorni_del_mese(int mese, int anno);
bool data_valida(int g, int m, int a);
int giorno_dell_anno(int g, int m, int a);
long giorni_dal_1900(int g, int m, int a);

int main(void) {
    char riga[128];
    int g1 = 0, m1 = 0, a1 = 0, g2 = 0, m2 = 0, a2 = 0;
    char extra = '\0';
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %d %c", &g1, &m1, &a1, &extra) != 3 ||
        !data_valida(g1, m1, a1)) {
        fprintf(stderr, "Errore: prima data non valida.\n");
        return EXIT_FAILURE;
    }
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %d %c", &g2, &m2, &a2, &extra) != 3 ||
        !data_valida(g2, m2, a2)) {
        fprintf(stderr, "Errore: seconda data non valida.\n");
        return EXIT_FAILURE;
    }
    long d1 = giorni_dal_1900(g1, m1, a1);
    long d2 = giorni_dal_1900(g2, m2, a2);
    printf("Data 1: %d/%d/%d (giorno %d, bisestile=%d)\n",
           g1, m1, a1, giorno_dell_anno(g1, m1, a1), e_bisestile(a1));
    printf("Data 2: %d/%d/%d (giorno %d, bisestile=%d)\n",
           g2, m2, a2, giorno_dell_anno(g2, m2, a2), e_bisestile(a2));
    printf("Distanza: %ld giorni\n", labs(d2 - d1));
    return EXIT_SUCCESS;
}

bool e_bisestile(int anno) {
    return (anno % 400 == 0) || (anno % 4 == 0 && anno % 100 != 0);
}

int giorni_del_mese(int mese, int anno) {
    switch (mese) {
        case 4: case 6: case 9: case 11: return 30;
        case 2: return e_bisestile(anno) ? 29 : 28;
        default: return (mese >= 1 && mese <= 12) ? 31 : 0;
    }
}

bool data_valida(int g, int m, int a) {
    return a >= 1900 && a <= 2100 && m >= 1 && m <= 12 &&
           g >= 1 && g <= giorni_del_mese(m, a);
}

int giorno_dell_anno(int g, int m, int a) {
    int tot = g;
    for (int i = 1; i < m; ++i) {
        tot += giorni_del_mese(i, a);
    }
    return tot;
}

long giorni_dal_1900(int g, int m, int a) {
    long tot = giorno_dell_anno(g, m, a);
    for (int y = 1900; y < a; ++y) {
        tot += e_bisestile(y) ? 366L : 365L;
    }
    return tot;
}
```

La soluzione scompone il problema in cinque funzioni pure e coese (`e_bisestile`, `giorni_del_mese`, `data_valida`, `giorno_dell_anno`, `giorni_dal_1900`), lasciando a `main` solo lettura, validazione con `data_valida` e stampa finale con `labs(d2 - d1)`. La regola dei bisestili gestisce correttamente i secolari (`1900` non bisestile, `2000` bisestile). Gli errori più probabili sono semplificare `e_bisestile` a `anno % 4 == 0`, sbagliare gli estremi del ciclo in `giorno_dell_anno` (`i <= m` invece di `i < m`) o in `giorni_dal_1900` (`y <= a` invece di `y < a`), oppure inserire `printf` di errore dentro `data_valida`. Sono valide anche soluzioni che usano un `if`/`else if` in `giorni_del_mese` invece di `switch`, purché rispettino la struttura richiesta.

## Capitolo 8 - Array

### 8.1 - Istogramma delle valutazioni con inizializzatore designato

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int frequenze[6] = {0};
    const int punti[6] = {[1] = 0, [2] = 25, [3] = 50, [4] = 75, [5] = 100};
    const size_t dim = sizeof(frequenze) / sizeof(frequenze[0]);
    char riga[128];
    int voto = 0;
    char extra = '\0';
    int totale = 0;

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%d %c", &voto, &extra) != 1 || voto < 1 || voto > 5) {
            fprintf(stderr, "Errore: voto non valido (atteso 1..5).\n");
            return EXIT_FAILURE;
        }
        ++frequenze[voto];
        ++totale;
    }
    if (totale == 0) {
        printf("Nessuna valutazione inserita.\n");
        return EXIT_SUCCESS;
    }

    int somma_voti = 0;
    int somma_punti = 0;
    size_t voto_modale = 1;
    for (size_t i = 1; i < dim; ++i) {
        printf("Voto %zu: %d (", i, frequenze[i]);
        for (int k = 0; k < frequenze[i]; ++k) {
            putchar('*');
        }
        printf(")\n");
        somma_voti += (int)i * frequenze[i];
        somma_punti += punti[i] * frequenze[i];
        if (frequenze[i] > frequenze[voto_modale]) {
            voto_modale = i;
        }
    }
    printf("Totale valutazioni: %d\n", totale);
    printf("Media voti: %.2f\n", (double)somma_voti / totale);
    printf("Gradimento medio: %.2f / 100\n", (double)somma_punti / totale);
    printf("Voto piu frequente: %zu (%d voti)\n", voto_modale, frequenze[voto_modale]);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento usa `frequenze[6] = {0}` per indicizzare direttamente i voti `1..5`, e `const int punti[6]` con inizializzatore designato (`{[1] = 0, ..., [5] = 100}`), ricavando la dimensione con `sizeof(frequenze) / sizeof(frequenze[0])`. Dopo il ciclo di lettura e la gestione dell'input vuoto (`totale == 0`), scorre gli indici `1..dim-1` con `size_t` stampando l'istogramma con `putchar('*')`, accumulando le somme e scegliendo `voto_modale` con `>` stretto (che conserva il voto più piccolo in caso di parità). Gli errori più frequenti degli studenti sono dichiarare `frequenze` di 5 elementi indicizzando `frequenze[voto]` fuori dai limiti quando `voto == 5`, usare `>=` invece di `>` per il voto più frequente, o dimenticare il cast `(double)` nel calcolo delle medie. Soluzioni che usano `int` per il ciclo `1..5` invece di `size_t` sono equivalenti.

### 8.2 - Interrogazioni su sotto-intervalli con controlli sui limiti

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    constexpr int MAX_STAZIONI = 20;
    double misure[MAX_STAZIONI] = {0};
    char riga[128];
    int n = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n, &extra) != 1 || n < 1 || n > MAX_STAZIONI) {
        fprintf(stderr, "Errore: numero di stazioni non valido (1..20).\n");
        return EXIT_FAILURE;
    }
    for (int i = 0; i < n; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%lf %c", &misure[i], &extra) != 1) {
            fprintf(stderr, "Errore: misura non valida alla stazione %d.\n", i);
            return EXIT_FAILURE;
        }
    }

    int valide = 0;
    int respinte = 0;
    int inizio = 0;
    int fine = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%d %d %c", &inizio, &fine, &extra) != 2) {
            fprintf(stderr, "Errore: formato interrogazione non valido.\n");
            return EXIT_FAILURE;
        }
        if (inizio < 0 || fine < inizio || fine >= n) {
            printf("Intervallo [%d..%d]: fuori dai limiti (validi 0..%d)\n",
                   inizio, fine, n - 1);
            ++respinte;
            continue;
        }
        double minimo = misure[inizio];
        double massimo = misure[inizio];
        double somma = 0.0;
        for (int i = inizio; i <= fine; ++i) {
            if (misure[i] < minimo) {
                minimo = misure[i];
            }
            if (misure[i] > massimo) {
                massimo = misure[i];
            }
            somma += misure[i];
        }
        int lunghezza = fine - inizio + 1;
        printf("Intervallo [%d..%d]: min=%.2f, max=%.2f, media=%.2f\n",
               inizio, fine, minimo, massimo, somma / lunghezza);
        ++valide;
    }
    printf("Interrogazioni valide: %d, respinte: %d\n", valide, respinte);
    return EXIT_SUCCESS;
}
```

La soluzione alloca `misure` di capacità `MAX_STAZIONI = 20`, legge il numero effettivo `n` e le `n` misure, poi processa le interrogazioni fino alla fine dell'input. Prima di accedere a `misure`, verifica `inizio < 0 || fine < inizio || fine >= n` evitando qualsiasi accesso fuori dai limiti; per gli intervalli validi inizializza `minimo` e `massimo` a `misure[inizio]` e calcola la media su `fine - inizio + 1` elementi. Gli errori più comuni sono accedere a `misure[inizio]` prima di controllare i limiti, dimenticare il caso `fine < inizio` (intervallo invertito) o scrivere `fine > n` invece di `fine >= n` (causando accesso fuori dai limiti su `misure[n]`). È valida anche una soluzione che usa `if`/`else` al posto di `continue` dopo il controllo dei limiti.

### 8.3 - Saturazione e inversione di un segnale con funzioni su array

```c
#include <stdio.h>
#include <stdlib.h>

size_t satura_array(int a[], size_t n, int minimo, int massimo);
void inverti_array(int a[], size_t n);
void stampa_array(const int a[], size_t n);

int main(void) {
    constexpr size_t MAX_CAMPIONI = 30;
    int campioni[MAX_CAMPIONI] = {0};
    char riga[128];
    int n_in = 0, minimo = 0, massimo = 0;
    char extra = '\0';
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %d %c", &n_in, &minimo, &massimo, &extra) != 3 ||
        n_in < 1 || n_in > (int)MAX_CAMPIONI || minimo > massimo ||
        minimo < -10'000 || massimo > 10'000) {
        fprintf(stderr, "Errore: intestazione non valida.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    for (size_t i = 0; i < n; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%d %c", &campioni[i], &extra) != 1 ||
            campioni[i] < -10'000 || campioni[i] > 10'000) {
            fprintf(stderr, "Errore: campione non valido.\n");
            return EXIT_FAILURE;
        }
    }
    printf("Originali: ");
    stampa_array(campioni, n);
    size_t mod = satura_array(campioni, n, minimo, massimo);
    inverti_array(campioni, n);
    printf("Elementi modificati: %zu\n", mod);
    printf("Elaborati: ");
    stampa_array(campioni, n);
    return EXIT_SUCCESS;
}

size_t satura_array(int a[], size_t n, int minimo, int massimo) {
    size_t mod = 0;
    for (size_t i = 0; i < n; ++i) {
        int orig = a[i];
        if (a[i] < minimo) { a[i] = minimo; }
        if (a[i] > massimo) { a[i] = massimo; }
        if (a[i] != orig) { ++mod; }
    }
    return mod;
}

void inverti_array(int a[], size_t n) {
    for (size_t i = 0; i < n / 2; ++i) {
        int tmp = a[i];
        a[i] = a[n - 1 - i];
        a[n - 1 - i] = tmp;
    }
}

void stampa_array(const int a[], size_t n) {
    for (size_t i = 0; i < n; ++i) {
        if (i > 0) { putchar(' '); }
        printf("%d", a[i]);
    }
    putchar('\n');
}
```

La soluzione dichiara prima di `main` i tre prototipi (`satura_array`, `inverti_array`, `stampa_array` con `const int a[]` per sola lettura) e li definisce dopo `main`. Poiché un array passato a funzione permette la modifica diretta degli elementi nel chiamante, `satura_array` e `inverti_array` operano sul posto; in particolare `inverti_array` scambia `a[i]` con `a[n - 1 - i]` fermandosi a `i < n / 2`. Gli errori tipici sono far arrivare il ciclo di `inverti_array` fino a `n` (annullando l'inversione), dimenticare `const` in `stampa_array`, o usare `sizeof(a) / sizeof(a[0])` dentro una funzione. Soluzioni che usano due indici `sinistra` e `destra` in `inverti_array` sono equivalenti.

### 8.4 - Somme per righe, colonne e trasposta di una matrice

```c
#include <stdio.h>
#include <stdlib.h>

constexpr size_t MAX_DIM = 6;

void stampa_matrice(const int m[][MAX_DIM], size_t righe, size_t colonne);
int somma_riga(const int m[][MAX_DIM], size_t riga, size_t colonne);
void trasponi(const int orig[][MAX_DIM], int trasp[][MAX_DIM], size_t righe, size_t colonne);

int main(void) {
    int mat[MAX_DIM][MAX_DIM] = {0}, trasp[MAX_DIM][MAX_DIM] = {0};
    char riga[128];
    int r_in = 0, c_in = 0;
    char extra = '\0';
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &r_in, &c_in, &extra) != 2 ||
        r_in < 1 || r_in > (int)MAX_DIM || c_in < 1 || c_in > (int)MAX_DIM) {
        fprintf(stderr, "Errore: dimensioni matrice non valide (1..6).\n");
        return EXIT_FAILURE;
    }
    size_t righe = (size_t)r_in, colonne = (size_t)c_in;
    for (size_t r = 0; r < righe; ++r) {
        for (size_t c = 0; c < colonne; ++c) {
            if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
                sscanf(riga, "%d %c", &mat[r][c], &extra) != 1 ||
                mat[r][c] < -1000 || mat[r][c] > 1000) {
                fprintf(stderr, "Errore: elemento matrice non valido.\n");
                return EXIT_FAILURE;
            }
        }
    }
    trasponi(mat, trasp, righe, colonne);
    printf("Matrice originale:\n");
    stampa_matrice(mat, righe, colonne);
    printf("Somma righe:");
    for (size_t r = 0; r < righe; ++r) { printf(" %d", somma_riga(mat, r, colonne)); }
    printf("\nSomma colonne:");
    for (size_t c = 0; c < colonne; ++c) { printf(" %d", somma_riga(trasp, c, righe)); }
    printf("\nMatrice trasposta:\n");
    stampa_matrice(trasp, colonne, righe);
    return EXIT_SUCCESS;
}

void stampa_matrice(const int m[][MAX_DIM], size_t righe, size_t colonne) {
    for (size_t r = 0; r < righe; ++r) {
        for (size_t c = 0; c < colonne; ++c) { printf("%4d", m[r][c]); }
        putchar('\n');
    }
}

int somma_riga(const int m[][MAX_DIM], size_t riga, size_t colonne) {
    int s = 0;
    for (size_t c = 0; c < colonne; ++c) { s += m[riga][c]; }
    return s;
}

void trasponi(const int orig[][MAX_DIM], int trasp[][MAX_DIM], size_t righe, size_t colonne) {
    for (size_t r = 0; r < righe; ++r) {
        for (size_t c = 0; c < colonne; ++c) { trasp[c][r] = orig[r][c]; }
    }
}
```

La soluzione definisce `constexpr size_t MAX_DIM = 6;` a livello di file e dichiara le tre funzioni su matrici con seconda dimensione costante `MAX_DIM`. Legge la matrice per righe, calcola la trasposta `trasp` scrivendo `orig[r][c]` in `trasp[c][r]`, poi stampa la matrice originale, le somme delle righe con `somma_riga(mat, r, colonne)`, le somme delle colonne riutilizzando `somma_riga(trasp, c, righe)` e infine `stampa_matrice(trasp, colonne, righe)`. Gli errori più probabili sono scambiare `righe` e `colonne` nella chiamata su `trasp`, omettere `MAX_DIM` nella seconda dimensione dei parametri, o leggere la matrice per colonne. È accettabile anche una soluzione che calcola le somme delle colonne con una funzione dedicata, ma il riuso di `somma_riga` su `trasp` era richiesto.

### 8.5 - Ordinamento per inserzione e confronto tra ricerca lineare e binaria

```c
#include <stdio.h>
#include <stdlib.h>

size_t ordina_inserzione(int a[], size_t n);
int ricerca_lineare(const int a[], size_t n, int chiave);
int ricerca_binaria(const int a[], size_t n, int chiave);

int main(void) {
    constexpr size_t MAX_ELEM = 50;
    int dati[MAX_ELEM] = {0};
    char riga[128];
    int n_in = 0, chiave = 0;
    char extra = '\0';
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n_in, &extra) != 1 || n_in < 1 || n_in > (int)MAX_ELEM) {
        fprintf(stderr, "Errore: numero di elementi non valido (1..50).\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    for (size_t i = 0; i < n; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%d %c", &dati[i], &extra) != 1) {
            fprintf(stderr, "Errore: elemento non valido.\n");
            return EXIT_FAILURE;
        }
    }
    size_t spostamenti = ordina_inserzione(dati, n);
    printf("Array ordinato:");
    for (size_t i = 0; i < n; ++i) { printf(" %d", dati[i]); }
    printf("\nSpostamenti inserzione: %zu\n", spostamenti);
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%d %c", &chiave, &extra) != 1) {
            fprintf(stderr, "Errore: chiave non valida.\n");
            return EXIT_FAILURE;
        }
        printf("Chiave %d: lineare=%d, binaria=%d\n",
               chiave, ricerca_lineare(dati, n, chiave), ricerca_binaria(dati, n, chiave));
    }
    return EXIT_SUCCESS;
}

size_t ordina_inserzione(int a[], size_t n) {
    size_t spostamenti = 0;
    for (size_t i = 1; i < n; ++i) {
        int chiave = a[i];
        size_t j = i;
        while (j > 0 && a[j - 1] > chiave) {
            a[j] = a[j - 1];
            --j;
            ++spostamenti;
        }
        a[j] = chiave;
    }
    return spostamenti;
}

int ricerca_lineare(const int a[], size_t n, int chiave) {
    for (size_t i = 0; i < n; ++i) {
        if (a[i] == chiave) { return (int)i; }
    }
    return -1;
}

int ricerca_binaria(const int a[], size_t n, int chiave) {
    size_t sinistra = 0, destra = n;
    while (sinistra < destra) {
        size_t medio = sinistra + (destra - sinistra) / 2;
        if (a[medio] < chiave) { sinistra = medio + 1; } else { destra = medio; }
    }
    return (sinistra < n && a[sinistra] == chiave) ? (int)sinistra : -1;
}
```

La soluzione implementa `ordina_inserzione`, `ricerca_lineare` e `ricerca_binaria` su array di capacità `MAX_ELEM = 50`. `ordina_inserzione` mantiene il prefisso ordinato `0..i-1` e conta ogni spostamento `a[j] = a[j - 1]`; `ricerca_binaria` usa l'intervallo semiaperto `[sinistra, destra)` su `size_t` con `medio = sinistra + (destra - sinistra) / 2` e `destra = medio` quando `a[medio] >= chiave`, trovando così la prima occorrenza anche con duplicati ed evitando underflow su `size_t`. Gli errori più frequenti sono scrivere `destra = medio - 1` (underflow quando `medio == 0`), `(sinistra + destra) / 2`, o restituire un indice qualsiasi invece del primo in presenza di duplicati. Soluzioni che usano `ricerca_binaria` con controllo esplicito di `medio == 0` prima di `medio - 1` e scansione a sinistra per i duplicati sono corrette se restituiscono il primo indice.

## Capitolo 9 - Stringhe

### 9.1 - Analisi e inversione manuale di una stringa senza <string.h>

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

size_t rimuovi_newline(char s[]);
size_t conta_carattere(const char s[], char bersaglio);
bool e_palindroma(const char s[], size_t lunghezza);
void inverti_stringa(char s[], size_t lunghezza);

int main(void) {
    char testo[128];
    char riga_c[32];
    char bersaglio = '\0';
    char extra = '\0';

    if (fgets(testo, (int)sizeof(testo), stdin) == nullptr ||
        fgets(riga_c, (int)sizeof(riga_c), stdin) == nullptr ||
        sscanf(riga_c, " %c %c", &bersaglio, &extra) != 1) {
        fprintf(stderr, "Errore: input non valido.\n");
        return EXIT_FAILURE;
    }
    size_t len = rimuovi_newline(testo);
    size_t occ = conta_carattere(testo, bersaglio);
    bool pal = e_palindroma(testo, len);
    inverti_stringa(testo, len);

    printf("Lunghezza: %zu\n", len);
    printf("Occorrenze di '%c': %zu\n", bersaglio, occ);
    printf("Palindroma: %s\n", pal ? "si" : "no");
    printf("Invertita:\n");
    puts(testo);
    return EXIT_SUCCESS;
}

size_t rimuovi_newline(char s[]) {
    size_t i = 0;
    while (s[i] != '\0' && s[i] != '\n') {
        ++i;
    }
    s[i] = '\0';
    return i;
}

size_t conta_carattere(const char s[], char bersaglio) {
    size_t conteggio = 0;
    for (size_t i = 0; s[i] != '\0'; ++i) {
        if (s[i] == bersaglio) { ++conteggio; }
    }
    return conteggio;
}

bool e_palindroma(const char s[], size_t lunghezza) {
    for (size_t i = 0; i < lunghezza / 2; ++i) {
        if (s[i] != s[lunghezza - 1 - i]) { return false; }
    }
    return true;
}

void inverti_stringa(char s[], size_t lunghezza) {
    for (size_t i = 0; i < lunghezza / 2; ++i) {
        char tmp = s[i];
        s[i] = s[lunghezza - 1 - i];
        s[lunghezza - 1 - i] = tmp;
    }
}
```

La soluzione di riferimento lavora esclusivamente sul terminatore nullo e sugli indici dell'array di `char`, senza includere `<string.h>`. In `rimuovi_newline` il ciclo avanza finché non incontra `'\0'` o `'\n'`, scrive `'\0'` in quella posizione e restituisce l'indice raggiunto come lunghezza logica. `conta_carattere` scorre fino a `'\0'`, mentre `e_palindroma` e `inverti_stringa` confrontano o scambiano gli elementi simmetrici fino a `lunghezza / 2`, evitando di toccare il terminatore nullo. Il caso limite della stringa vuota (`lunghezza == 0`) è sicuro perché il ciclo `for` non esegue alcuna iterazione e non accede a `s[lunghezza - 1]`. Errore frequente degli studenti: scambiare anche il terminatore nullo in `inverti_stringa` oppure usare `printf("%s", testo)` al posto di `puts(testo)` dimenticando il ritorno a capo finale. Una soluzione alternativa con due indici `sinistra` e `destra` è ugualmente corretta se gestisce `lunghezza == 0` senza underflow su `size_t`.

### 9.2 - Filtro e ordine lessicografico di etichette con <string.h>

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    const char AMMESSI[] = "abcdefghijklmnopqrstuvwxyz0123456789-_";
    char chiave[32], voce[48], prima_less[48] = "", ultima_less[48] = "", trovate[128] = "";
    if (fgets(chiave, (int)sizeof(chiave), stdin) == nullptr) {
        fprintf(stderr, "Errore: chiave mancante.\n");
        return EXIT_FAILURE;
    }
    chiave[strcspn(chiave, "\n")] = '\0';
    size_t len_chiave = strlen(chiave);
    if (len_chiave == 0) {
        fprintf(stderr, "Errore: chiave vuota.\n");
        return EXIT_FAILURE;
    }
    int valide = 0, scartate = 0, uguali = 0, prefissi = 0, contenute = 0, con_sep = 0;
    while (fgets(voce, (int)sizeof(voce), stdin) != nullptr) {
        voce[strcspn(voce, "\n")] = '\0';
        size_t len = strlen(voce);
        if (len == 0) { continue; }
        if (strspn(voce, AMMESSI) != len) {
            ++scartate;
            continue;
        }
        if (valide == 0) {
            strcpy(prima_less, voce);
            strcpy(ultima_less, voce);
        } else {
            if (strcmp(voce, prima_less) < 0) { strcpy(prima_less, voce); }
            if (strcmp(voce, ultima_less) > 0) { strcpy(ultima_less, voce); }
        }
        ++valide;
        if (strcmp(voce, chiave) == 0) { ++uguali; }
        if (strncmp(voce, chiave, len_chiave) == 0) { ++prefissi; }
        if (strpbrk(voce, "-_") != nullptr) { ++con_sep; }
        if (strstr(voce, chiave) != nullptr) {
            ++contenute;
            size_t cur = strlen(trovate);
            size_t sep = (cur > 0) ? 2 : 0;
            if (cur + sep + len < sizeof(trovate)) {
                if (sep > 0) { strncat(trovate, ", ", sizeof(trovate) - cur - 1); }
                strncat(trovate, voce, sizeof(trovate) - strlen(trovate) - 1);
            }
        }
    }
    if (valide == 0) {
        printf("Nessuna etichetta valida.\nValide: 0, scartate: %d\n", scartate);
        return EXIT_SUCCESS;
    }
    printf("Valide: %d, scartate: %d\n", valide, scartate);
    printf("Uguali a chiave: %d\nCon prefisso chiave: %d\n", uguali, prefissi);
    printf("Contengono chiave: %d\nCon separatore (- o _): %d\n", contenute, con_sep);
    printf("Prima lessicografica: %s\nUltima lessicografica: %s\n", prima_less, ultima_less);
    printf("Corrispondenze: %s\n", trovate[0] != '\0' ? trovate : "(nessuna)");
    return EXIT_SUCCESS;
}
```

L'esercizio verifica la padronanza di `<string.h>`. Dopo aver letto `chiave` e rimosso `'\n'` con `strcspn`, la soluzione di riferimento scarta le righe vuote e valida ogni etichetta controllando che `strspn(voce, AMMESSI)` coincida con `strlen(voce)`. Per la prima etichetta valida (`valide == 0`) inizializza `prima_less` e `ultima_less` con `strcpy`, poi le aggiorna con `strcmp`. Per accumulare le corrispondenze in `trovate`, calcola prima lo spazio necessario (`cur + sep + len < sizeof(trovate)`) e solo allora accoda `", "` e `voce` con `strncat`, passando la capienza residua meno uno. Errori tipici: usare `==` invece di `strcmp`, dimenticare di rimuovere `'\n'` dopo `fgets`, o passare `sizeof(trovate)` direttamente come terzo argomento di `strncat` rischiando un buffer overflow. Soluzioni che usano `snprintf` al posto di `strncat` per comporre `trovate` o che tengono traccia della lunghezza corrente in una variabile sono valide, purché non lascino separatori orfani.

### 9.3 - Normalizzatore di testo e validatore di colore esadecimale con <ctype.h>

```c
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void normalizza_testo(const char orig[], char dest[], size_t cap);
bool normalizza_colore_hex(const char orig[], char dest[], size_t cap);

int main(void) {
    char frase[128], pulita[128], colore_in[32], colore_out[8];
    if (fgets(frase, (int)sizeof(frase), stdin) == nullptr ||
        fgets(colore_in, (int)sizeof(colore_in), stdin) == nullptr) {
        fprintf(stderr, "Errore: righe mancanti in ingresso.\n");
        return EXIT_FAILURE;
    }
    frase[strcspn(frase, "\n")] = '\0';
    colore_in[strcspn(colore_in, "\n")] = '\0';

    normalizza_testo(frase, pulita, sizeof(pulita));
    int parole = 0, alnum = 0, punt = 0, stamp = 0;
    bool in_parola = false;
    for (size_t i = 0; pulita[i] != '\0'; ++i) {
        unsigned char uc = (unsigned char)pulita[i];
        if (isalnum(uc)) { ++alnum; }
        if (ispunct(uc)) { ++punt; }
        if (isprint(uc)) { ++stamp; }
        if (!isspace(uc) && !in_parola) { ++parole; in_parola = true; }
        else if (isspace(uc)) { in_parola = false; }
    }
    printf("Testo normalizzato: [%s]\n", pulita);
    printf("Parole: %d\n", parole);
    printf("Alfanumerici: %d, punteggiatura: %d, stampabili: %d\n", alnum, punt, stamp);
    if (normalizza_colore_hex(colore_in, colore_out, sizeof(colore_out))) {
        printf("Colore valido: %s\n", colore_out);
    } else {
        printf("Colore non valido\n");
    }
    return EXIT_SUCCESS;
}

void normalizza_testo(const char orig[], char dest[], size_t cap) {
    if (cap == 0) { return; }
    size_t out = 0;
    bool spazio_pendente = false;
    for (size_t i = 0; orig[i] != '\0'; ++i) {
        unsigned char uc = (unsigned char)orig[i];
        if (isspace(uc)) {
            if (out > 0) { spazio_pendente = true; }
        } else {
            if (spazio_pendente && out + 1 < cap) { dest[out++] = ' '; }
            spazio_pendente = false;
            if (out + 1 < cap) { dest[out++] = (char)tolower(uc); }
        }
    }
    dest[out] = '\0';
}

bool normalizza_colore_hex(const char orig[], char dest[], size_t cap) {
    if (cap < 8 || strlen(orig) != 7 || orig[0] != '#') { return false; }
    dest[0] = '#';
    for (size_t i = 1; i < 7; ++i) {
        unsigned char uc = (unsigned char)orig[i];
        if (!isxdigit(uc)) { return false; }
        dest[i] = (char)toupper(uc);
    }
    dest[7] = '\0';
    return true;
}
```

La soluzione di riferimento applica sistematicamente il cast `(unsigned char)` prima di chiamare qualsiasi funzione di `<ctype.h>`, evitando comportamento indefinito su caratteri con valore negativo. In `normalizza_testo` usa un flag booleano `spazio_pendente` per comprimere le sequenze interne di spazi e tabulazioni in un solo `' '` senza lasciare spazi iniziali o finali, scrivendo poi i caratteri convertiti con `tolower` solo se resta spazio per `'\0'`. In `normalizza_colore_hex` verifica subito `cap < 8`, `strlen(orig) != 7` e `orig[0] != '#'`, poi controlla le sei cifre con `isxdigit` e le converte con `toupper`. In `main` conta le parole tramite il flag `in_parola`. Errori comuni: omettere il cast `(unsigned char)`, confrontare il ritorno di `isalnum` o `ispunct` con `== 1` invece di usarlo come valore booleano, o lasciare uno spazio finale in `dest`. È accettabile anche una `normalizza_testo` che salti gli spazi iniziali con un ciclo preliminare e poi gestisca i separatori interni.

### 9.4 - Generatore di record CSV con verifica di troncamento tramite snprintf

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int formatta_record(char dest[], size_t cap, const char codice[],
                    const char titolo[], int anno, double prezzo);

int main(void) {
    char riga[128], codice[24], titolo[80], completo[128], anteprima[24];
    int anno = 0;
    double prezzo = 0.0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%23s %c", codice, &extra) != 1) {
        fprintf(stderr, "Errore: codice non valido.\n");
        return EXIT_FAILURE;
    }
    if (fgets(titolo, (int)sizeof(titolo), stdin) == nullptr) {
        fprintf(stderr, "Errore: titolo mancante.\n");
        return EXIT_FAILURE;
    }
    titolo[strcspn(titolo, "\n")] = '\0';
    if (titolo[0] == '\0') {
        fprintf(stderr, "Errore: titolo vuoto.\n");
        return EXIT_FAILURE;
    }
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %lf %c", &anno, &prezzo, &extra) != 2 ||
        anno < 1900 || anno > 2100 || prezzo < 0.0) {
        fprintf(stderr, "Errore: anno o prezzo non validi.\n");
        return EXIT_FAILURE;
    }

    int req = snprintf(nullptr, 0, "%s;%s;%d;%.2f", codice, titolo, anno, prezzo);
    int r_comp = formatta_record(completo, sizeof(completo), codice, titolo, anno, prezzo);
    int r_ant = formatta_record(anteprima, sizeof(anteprima), codice, titolo, anno, prezzo);
    if (req < 0 || r_comp < 0 || r_ant < 0) {
        fprintf(stderr, "Errore: formattazione fallita.\n");
        return EXIT_FAILURE;
    }

    bool comp_tronc = (size_t)r_comp >= sizeof(completo);
    bool ant_tronc = (size_t)r_ant >= sizeof(anteprima);
    printf("Lunghezza richiesta: %d\n", req);
    printf("Completo (%s): %s\n", comp_tronc ? "troncato" : "ok", completo);
    printf("Anteprima (%s): %s\n", ant_tronc ? "troncato" : "ok", anteprima);
    if (ant_tronc) {
        int omessi = req - (int)(sizeof(anteprima) - 1);
        printf("Caratteri omessi in anteprima: %d\n", omessi);
    }
    return EXIT_SUCCESS;
}

int formatta_record(char dest[], size_t cap, const char codice[],
                    const char titolo[], int anno, double prezzo) {
    return snprintf(dest, cap, "%s;%s;%d;%.2f", codice, titolo, anno, prezzo);
}
```

La soluzione di riferimento mostra come usare `snprintf` in modo difensivo. Dopo aver validato codice (con `sscanf` e larghezza `%23s` per evitare buffer overflow), titolo e coppia anno-prezzo, calcola la lunghezza richiesta tramite `snprintf(nullptr, 0, ...)`, che non scrive in memoria. Poi formatta lo stesso record in `completo` (128 byte) e in `anteprima` (24 byte) tramite `formatta_record`. Il troncamento viene rilevato controllando `ris < 0` per gli errori e `(size_t)ris >= sizeof(buffer)` per il troncamento, poiché `snprintf` esclude `'\0'` dal valore restituito. Quando `anteprima` è troncata, i caratteri omessi sono `req - (int)(sizeof(anteprima) - 1)`. Errori frequenti: scrivere `ris > sizeof(buffer)` mancando il caso limite esatto di `24` caratteri, usare `%s` senza larghezza in `sscanf`, o dimenticare che `snprintf` garantisce comunque `'\0'` finale. È valida qualsiasi soluzione che usi direttamente `snprintf` in `main` purché rispetti i controlli e il formato.

### 9.5 - Raccolta sicura di nomi in buffer limitati contro il buffer overflow

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int leggi_riga_limitata(char buf[], size_t cap);
bool accoda_voce(char dest[], size_t cap, const char voce[], const char sep[]);

int main(void) {
    char riga[16];
    char elenco[40] = "";
    int inserite = 0;
    int omesse = 0;
    int troncate = 0;

    int stato = 0;
    while ((stato = leggi_riga_limitata(riga, sizeof(riga))) != 0) {
        if (stato == 2) {
            ++troncate;
        }
        if (riga[0] == '\0') {
            continue;
        }
        if (accoda_voce(elenco, sizeof(elenco), riga, " | ")) {
            ++inserite;
        } else {
            ++omesse;
        }
    }

    printf("Voci inserite: %d\n", inserite);
    printf("Voci omesse per capienza: %d\n", omesse);
    printf("Righe troncate in ingresso: %d\n", troncate);
    printf("Elenco (%zu/%zu): %s\n", strlen(elenco), sizeof(elenco) - 1, elenco);
    return EXIT_SUCCESS;
}

int leggi_riga_limitata(char buf[], size_t cap) {
    if (cap == 0 || fgets(buf, (int)cap, stdin) == nullptr) {
        return 0;
    }
    size_t len = strcspn(buf, "\n");
    if (buf[len] == '\n') {
        buf[len] = '\0';
        return 1;
    }
    int c = getchar();
    if (c == '\n' || c == EOF) {
        return 1;
    }
    while (c != '\n' && c != EOF) {
        c = getchar();
    }
    return 2;
}

bool accoda_voce(char dest[], size_t cap, const char voce[], const char sep[]) {
    size_t len_dest = strlen(dest);
    size_t len_sep = (len_dest > 0) ? strlen(sep) : 0;
    size_t len_voce = strlen(voce);
    if (len_dest + len_sep + len_voce >= cap) {
        return false;
    }
    if (len_sep > 0) {
        strcat(dest, sep);
    }
    strcat(dest, voce);
    return true;
}
```

L'esercizio affronta la prevenzione del buffer overflow sia in ingresso sia in uscita. `leggi_riga_limitata` usa `fgets` su un buffer da 16 byte e distingue tre casi: fine dell'input (`0`), riga letta interamente (`1`), o riga troncata (`2`). Per gestire il caso limite di esattamente `cap - 1` caratteri seguiti da `'\n'` o `EOF`, legge un carattere con `getchar()`: se è `'\n'` o `EOF` la riga era completa; altrimenti svuota il resto della riga fino a `'\n'` o `EOF` e restituisce `2`. `accoda_voce` verifica atomicamente che lunghezza attuale, eventuale separatore e nuova voce stiano in `cap - 1` byte prima di modificare `dest`. Errori tipici: non svuotare `stdin` lasciando residui per la lettura successiva, classificare erroneamente una riga di esattamente 15 caratteri come troncata, o accodare il separatore prima di sapere se entra la voce. Soluzioni che usano `snprintf` o `memcpy` invece di `strcat` dentro `accoda_voce` sono ugualmente corrette.

## Capitolo 10 - Puntatori

### 10.1 - Controllo di due serbatoi tramite puntatore selettore

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    double serbatoio_a = 0.0, serbatoio_b = 0.0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%lf %lf %c", &serbatoio_a, &serbatoio_b, &extra) != 2 ||
        serbatoio_a < 0.0 || serbatoio_b < 0.0) {
        fprintf(stderr, "Errore: livelli iniziali non validi.\n");
        return EXIT_FAILURE;
    }

    double *attivo = &serbatoio_a;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        char cmd = '\0', bersaglio = '\0';
        double delta = 0.0;
        if (sscanf(riga, " %c", &cmd) != 1) {
            continue;
        }
        if (cmd == 'S' && sscanf(riga, " S %c %c", &bersaglio, &extra) == 1) {
            if (bersaglio == 'A') { attivo = &serbatoio_a; }
            else if (bersaglio == 'B') { attivo = &serbatoio_b; }
            else {
                fprintf(stderr, "Errore: serbatoio sconosciuto.\n");
                return EXIT_FAILURE;
            }
        } else if (cmd == 'A' && sscanf(riga, " A %lf %c", &delta, &extra) == 1) {
            *attivo += delta;
            if (*attivo < 0.0) { *attivo = 0.0; }
        } else if (cmd == 'D' && sscanf(riga, " %c %c", &cmd, &extra) == 1) {
            *attivo *= 2.0;
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }

    char nome_attivo = (attivo == &serbatoio_a) ? 'A' : 'B';
    printf("Serbatoio attivo: %c\n", nome_attivo);
    printf("Livello attivo (*attivo): %.2f L\n", *attivo);
    printf("Serbatoio A: %.2f L\n", serbatoio_a);
    printf("Serbatoio B: %.2f L\n", serbatoio_b);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento usa il puntatore `attivo` come selettore dinamico tra `serbatoio_a` e `serbatoio_b`, evitandone la duplicazione logica nei comandi. Dopo aver validato i livelli iniziali, `attivo` punta ad `serbatoio_a`; il comando `S` riassegna l'indirizzo (`&serbatoio_a` o `&serbatoio_b`), mentre `A` e `D` operano sempre tramite dereferenziazione (`*attivo += delta` e `*attivo *= 2.0`), con azzeramento se il livello scende sotto zero. Al termine, l'identificazione del serbatoio attivo avviene confrontando gli indirizzi (`attivo == &serbatoio_a`) senza ricorrere a flag separati né stampare indirizzi. Errori tipici: confondere `attivo = &serbatoio_b` con `*attivo = serbatoio_b`, dimenticare l'operatore `*` nelle modifiche, o non gestire i comandi con caratteri extra. Una soluzione che usi una variabile booleana o `char` per tracciare il serbatoio attivo funziona comunque, ma perde il senso didattico dell'indirezione tramite puntatore.

### 10.2 - Ricerca e correzione sicura con puntatori e nullptr

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

int *trova_massimo(int dati[], size_t n);
int *trova_primo_oltre_soglia(int dati[], size_t n, int soglia);

int main(void) {
    constexpr size_t MAX_ELEM = 20;
    int misure[MAX_ELEM] = {0};
    char riga[128];
    int n_in = 0, soglia = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &n_in, &soglia, &extra) != 2 ||
        n_in < 0 || n_in > (int)MAX_ELEM) {
        fprintf(stderr, "Errore: parametri non validi (n in 0..20).\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    for (size_t i = 0; i < n; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%d %c", &misure[i], &extra) != 1) {
            fprintf(stderr, "Errore: misura non valida.\n");
            return EXIT_FAILURE;
        }
    }

    int *p_max = trova_massimo(misure, n);
    if (p_max != nullptr) {
        printf("Massimo: %d\n", *p_max);
    } else {
        printf("Massimo: nessuno (array vuoto)\n");
    }

    int *p_oltre = trova_primo_oltre_soglia(misure, n, soglia);
    if (p_oltre != nullptr) {
        printf("Primo oltre soglia: %d\n", *p_oltre);
        *p_oltre = soglia;
        printf("Dati aggiornati:");
        for (size_t i = 0; i < n; ++i) { printf(" %d", misure[i]); }
        putchar('\n');
    } else {
        printf("Oltre soglia: nessuno\n");
    }
    return EXIT_SUCCESS;
}

int *trova_massimo(int dati[], size_t n) {
    if (n == 0) { return nullptr; }
    int *migliore = &dati[0];
    for (size_t i = 1; i < n; ++i) {
        if (dati[i] > *migliore) { migliore = &dati[i]; }
    }
    return migliore;
}

int *trova_primo_oltre_soglia(int dati[], size_t n, int soglia) {
    for (size_t i = 0; i < n; ++i) {
        if (dati[i] > soglia) { return &dati[i]; }
    }
    return nullptr;
}
```

L'esercizio introduce il puntatore nullo (`nullptr` in C23) come valore di ritorno per segnalare l'assenza di un risultato valido. `trova_massimo` restituisce `&dati[0]` aggiornandolo quando trova un valore strettamente maggiore (mantenendo così il primo massimo in caso di parità), oppure `nullptr` se `n == 0`. `trova_primo_oltre_soglia` restituisce l'indirizzo del primo elemento che supera `soglia`, o `nullptr`. In `main`, prima di ogni dereferenziazione si verifica `p_max != nullptr` e `p_oltre != nullptr`; nel secondo caso `*p_oltre = soglia` modifica direttamente l'elemento dentro `misure`. Errori probabili: dereferenziare `p_max` quando `n == 0` provocando comportamento indefinito, oppure restituire l'indirizzo di una variabile locale della funzione. Soluzioni che usano l'aritmetica dei puntatori (`dati + i`) invece di `&dati[i]` sono del tutto equivalenti.

### 10.3 - Finestre scorrevoli su array tramite decadimento e puntatori

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

int somma_finestra(const int *inizio, size_t k);
void stampa_sequenza(const int *p, size_t n);

int main(void) {
    constexpr size_t MAX_DATI = 30;
    int dati[MAX_DATI] = {0};
    char riga[128];
    int n_in = 0, k_in = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &n_in, &k_in, &extra) != 2 ||
        n_in < 1 || n_in > (int)MAX_DATI || k_in < 1 || k_in > n_in) {
        fprintf(stderr, "Errore: parametri n e k non validi.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in, k = (size_t)k_in;
    for (size_t i = 0; i < n; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%d %c", &dati[i], &extra) != 1 ||
            dati[i] < -10'000 || dati[i] > 10'000) {
            fprintf(stderr, "Errore: valore non valido.\n");
            return EXIT_FAILURE;
        }
    }

    printf("Serie: ");
    stampa_sequenza(dati, n);
    const int *migliore = &dati[0];
    int somma_max = somma_finestra(migliore, k);
    for (size_t i = 0; i <= n - k; ++i) {
        const int *finestra = &dati[i];
        int somma = somma_finestra(finestra, k);
        printf("Finestra %zu: somma=%d\n", i, somma);
        if (somma > somma_max) {
            somma_max = somma;
            migliore = finestra;
        }
    }
    printf("Somma massima: %d\n", somma_max);
    printf("Finestra migliore: ");
    stampa_sequenza(migliore, k);
    return EXIT_SUCCESS;
}

int somma_finestra(const int *inizio, size_t k) {
    int somma = 0;
    for (size_t i = 0; i < k; ++i) {
        somma += *(inizio + i);
    }
    return somma;
}

void stampa_sequenza(const int *p, size_t n) {
    for (size_t i = 0; i < n; ++i) {
        if (i > 0) { putchar(' '); }
        printf("%d", p[i]);
    }
    putchar('\n');
}
```

La soluzione di riferimento sfrutta il decadimento degli array a puntatori e l'equivalenza tra `p[i]` e `*(p + i)`. `stampa_sequenza` e `somma_finestra` ricevono `const int *`, permettendo a `main` di passare sia l'intero array `dati` sia una porzione interna tramite `&dati[i]`. Il ciclo sulle finestre scorre `i` da `0` a `n - k` inclusi, garantendo che `finestra[k - 1]` resti sempre nei limiti dell'array, e aggiorna `migliore` solo con `somma > somma_max` per conservare la prima finestra in caso di parità. Errori frequenti: fermare il ciclo a `i < n - k` saltando l'ultima finestra, oppure dichiarare `migliore` come `int *` anziché `const int *` perdendo la qualificazione `const`. Una soluzione che calcoli la somma scorrevole aggiornandola in O(1) è corretta, purché usi comunque `somma_finestra` come richiesto.

### 10.4 - Distanze tra delimitatori e inversione di intervalli con aritmetica dei puntatori

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

ptrdiff_t lunghezza_ptr(const char *s);
void inverti_intervallo(char *inizio, char *fine);

int main(void) {
    char testo[128], riga_s[32];
    char sep = '\0', extra = '\0';
    if (fgets(testo, (int)sizeof(testo), stdin) == nullptr ||
        fgets(riga_s, (int)sizeof(riga_s), stdin) == nullptr ||
        sscanf(riga_s, " %c %c", &sep, &extra) != 1) {
        fprintf(stderr, "Errore: input non valido.\n");
        return EXIT_FAILURE;
    }
    testo[strcspn(testo, "\n")] = '\0';
    ptrdiff_t len = lunghezza_ptr(testo);
    printf("Lunghezza: %td\n", len);

    char *prima = strchr(testo, (unsigned char)sep);
    if (prima == nullptr) {
        printf("Delimitatore '%c' assente.\n", sep);
        inverti_intervallo(testo, testo + len);
        printf("Risultato: %s\n", testo);
        return EXIT_SUCCESS;
    }
    char *ultima = strrchr(testo, (unsigned char)sep);
    int occ = 0;
    const char *cur = prima;
    while ((cur = strchr(cur, (unsigned char)sep)) != nullptr) {
        ++occ;
        ++cur;
    }
    printf("Occorrenze di '%c': %d\n", sep, occ);
    printf("Prima: %td, ultima: %td, distanza: %td\n",
           prima - testo, ultima - testo, ultima - prima);
    if (ultima > prima + 1) {
        inverti_intervallo(prima + 1, ultima);
    }
    printf("Risultato: %s\n", testo);
    return EXIT_SUCCESS;
}

ptrdiff_t lunghezza_ptr(const char *s) {
    const char *p = s;
    while (*p != '\0') { ++p; }
    return p - s;
}

void inverti_intervallo(char *inizio, char *fine) {
    char *sx = inizio;
    char *dx = fine;
    while (sx < dx) {
        --dx;
        char tmp = *sx;
        *sx = *dx;
        *dx = tmp;
        ++sx;
    }
}
```

L'esercizio applica l'aritmetica dei puntatori e il tipo `ptrdiff_t`. `lunghezza_ptr` avanza un puntatore `const char *p` fino a `'\0'` e restituisce `p - s`. `inverti_intervallo` opera sull'intervallo semiaperto `[inizio, fine)`: il puntatore destro `dx` parte da `fine` e viene decrementato (`--dx`) prima di essere dereferenziato, evitando di accedere a `fine` (che può puntare a `'\0'` o oltre). Quando `sep` è presente, `main` conta le occorrenze avanzando `cur` dopo ogni `strchr`, calcola indici e distanza con `%td`, e inverte `[prima + 1, ultima)` solo se `ultima > prima + 1`. Errori comuni: dereferenziare `fine` prima di decrementarlo, dimenticare `++cur` entrando in un ciclo infinito, o usare `%zu` al posto di `%td` per `ptrdiff_t`. Soluzioni che usano `do-while` o indici locali dentro `inverti_intervallo` sono valide se rispettano la firma e non dereferenziano `fine`.

### 10.5 - Ordinamento e scomposizione di tempi di gara con passaggio per puntatore

```c
#include <stdio.h>
#include <stdlib.h>

void scambia_int(int *a, int *b);
void ordina_tre(int *a, int *b, int *c);
bool scomponi_secondi(int secondi_totali, int *ore, int *minuti, int *secondi);

int main(void) {
    char riga[128];
    int t1 = 0, t2 = 0, t3 = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %d %c", &t1, &t2, &t3, &extra) != 3 ||
        t1 < 0 || t1 > 86'399 || t2 < 0 || t2 > 86'399 || t3 < 0 || t3 > 86'399) {
        fprintf(stderr, "Errore: tempi non validi (0..86399).\n");
        return EXIT_FAILURE;
    }

    ordina_tre(&t1, &t2, &t3);
    int tempi[3] = {t1, t2, t3};
    for (int i = 0; i < 3; ++i) {
        int h = 0, m = 0, s = 0;
        scomponi_secondi(tempi[i], &h, &m, &s);
        printf("%do tempo: %02d:%02d:%02d (%d s)\n", i + 1, h, m, s, tempi[i]);
    }
    int dh = 0, dm = 0, ds = 0, sec_med = 0;
    scomponi_secondi(t3 - t1, &dh, &dm, &ds);
    scomponi_secondi(t2, nullptr, nullptr, &sec_med);
    printf("Distacco primo-ultimo: %02d:%02d:%02d (%d s)\n", dh, dm, ds, t3 - t1);
    printf("Secondi residui del mediano: %d\n", sec_med);
    return EXIT_SUCCESS;
}

void scambia_int(int *a, int *b) {
    if (a == nullptr || b == nullptr) { return; }
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

void ordina_tre(int *a, int *b, int *c) {
    if (a == nullptr || b == nullptr || c == nullptr) { return; }
    if (*a > *b) { scambia_int(a, b); }
    if (*b > *c) { scambia_int(b, c); }
    if (*a > *b) { scambia_int(a, b); }
}

bool scomponi_secondi(int secondi_totali, int *ore, int *minuti, int *secondi) {
    if (secondi_totali < 0) { return false; }
    if (ore != nullptr) { *ore = secondi_totali / 3600; }
    if (minuti != nullptr) { *minuti = (secondi_totali % 3600) / 60; }
    if (secondi != nullptr) { *secondi = secondi_totali % 60; }
    return true;
}
```

La soluzione mostra il passaggio per puntatore per simulare parametri di uscita multipli e opzionali. `scambia_int` controlla `a == nullptr || b == nullptr` prima di scambiare `*a` e `*b`. `ordina_tre` riceve già puntatori (`int *`), quindi li passa direttamente a `scambia_int(a, b)` senza `&`, eseguendo tre confronti in sequenza per garantire `*a <= *b <= *c`. `scomponi_secondi` restituisce `false` se `secondi_totali < 0` e aggiorna separatamente ciascun puntatore di uscita solo se diverso da `nullptr`, permettendo a `main` di estrarre i soli secondi residui di `t2` passando `nullptr` per ore e minuti. Errori tipici: passare `&a` dentro `ordina_tre` (passando `int **` invece di `int *`), o dereferenziare `ore` e `minuti` senza controllare `!= nullptr`. Qualsiasi altra sequenza di tre scambi che garantisca l'ordinamento è ugualmente corretta.

### 10.6 - Estrattore di coppie chiave=valore con const, puntatori e C23

```c
#include <ctype.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

const char *trova_valore(const char *riga, const char *chiave_attesa);
bool copia_trim(const char *inizio, char *const dest, size_t cap, ptrdiff_t *lunghezza_out);

int main(void) {
    char chiave[32], riga[128], valore[32];
    if (fgets(chiave, (int)sizeof(chiave), stdin) == nullptr) {
        fprintf(stderr, "Errore: chiave mancante.\n");
        return EXIT_FAILURE;
    }
    chiave[strcspn(chiave, "\n")] = '\0';
    if (chiave[0] == '\0') {
        fprintf(stderr, "Errore: chiave vuota.\n");
        return EXIT_FAILURE;
    }
    int num_riga = 0, trovate = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        ++num_riga;
        riga[strcspn(riga, "\n")] = '\0';
        const char *val = trova_valore(riga, chiave);
        if (val == nullptr) { continue; }
        ptrdiff_t len = 0;
        if (copia_trim(val, valore, sizeof(valore), &len)) {
            ++trovate;
            printf("Riga %d: [%s] (len=%td)\n", num_riga, valore, len);
        } else {
            printf("Riga %d: valore troppo lungo\n", num_riga);
        }
    }
    printf("Corrispondenze trovate: %d\n", trovate);
    return EXIT_SUCCESS;
}

const char *trova_valore(const char *riga, const char *chiave_attesa) {
    if (riga == nullptr || chiave_attesa == nullptr) { return nullptr; }
    const char *eq = strchr(riga, '=');
    if (eq == nullptr) { return nullptr; }
    size_t len_chiave = strlen(chiave_attesa);
    if ((size_t)(eq - riga) != len_chiave || strncmp(riga, chiave_attesa, len_chiave) != 0) {
        return nullptr;
    }
    return eq + 1;
}

bool copia_trim(const char *inizio, char *const dest, size_t cap, ptrdiff_t *lunghezza_out) {
    if (inizio == nullptr || dest == nullptr || cap == 0) { return false; }
    while (*inizio != '\0' && isspace((unsigned char)*inizio)) { ++inizio; }
    const char *fine = inizio + strlen(inizio);
    while (fine > inizio && isspace((unsigned char)*(fine - 1))) { --fine; }
    ptrdiff_t len = fine - inizio;
    if ((size_t)len >= cap) { return false; }
    char *d = dest;
    for (const char *s = inizio; s < fine; ++s) { *d++ = *s; }
    *d = '\0';
    if (lunghezza_out != nullptr) { *lunghezza_out = len; }
    return true;
}
```

L'esercizio combina `const` sui puntatori, aritmetica dei puntatori e C23. `trova_valore` usa `strchr(riga, '=')` sfruttando la preservazione di `const` introdotta in C23, poi verifica sia `(size_t)(eq - riga) == len_chiave` sia `strncmp` per evitare falsi positivi su chiavi con prefisso comune (come `host` rispetto a `hostname`). `copia_trim` distingue `const char *inizio` (dato costante) da `char *const dest` (puntatore costante): per scrivere in `dest` usa un puntatore locale `char *d = dest`, elimina gli spazi con `isspace((unsigned char)...)` avanzando `inizio` e arretrando `fine`, e controlla `(size_t)len >= cap` prima di copiare. Errori frequenti: omettere il controllo sulla lunghezza esatta della chiave, tentare `++dest` su `char *const`, o dimenticare `(unsigned char)` in `isspace`. Soluzioni che copiano con `memcpy` invece del ciclo `for` sono altrettanto valide.

## Capitolo 11 - Memoria dinamica

### 11.1 - Simulatore di stack delle chiamate e soglia heap

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    constexpr size_t MAX_FRAME = 32;
    char nomi[MAX_FRAME][32];
    size_t dim_frame[MAX_FRAME] = {0};
    char riga[128], cmd[16], nome[32];
    int lim_in = 0, byte_in = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &lim_in, &extra) != 1 || lim_in < 1 || lim_in > 1'000'000) {
        fprintf(stderr, "Errore: limite stack non valido.\n");
        return EXIT_FAILURE;
    }
    size_t limite = (size_t)lim_in, prof = 0, usati = 0, picco = 0, heap_tot = 0;

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "CALL") == 0) {
            if (sscanf(riga, "CALL %31s %d %c", nome, &byte_in, &extra) != 2 ||
                byte_in < 1 || byte_in > 1'000'000) {
                fprintf(stderr, "Errore: comando CALL non valido.\n");
                return EXIT_FAILURE;
            }
            size_t dim = (size_t)byte_in;
            if (prof == MAX_FRAME || dim > limite - usati) {
                printf("STACK OVERFLOW: %s richiede %zu B (disponibili %zu B)\n",
                       nome, dim, limite - usati);
            } else {
                strcpy(nomi[prof], nome);
                dim_frame[prof++] = dim;
                usati += dim;
                if (usati > picco) { picco = usati; }
                printf("CALL %s (+%zu B) -> stack=%zu/%zu B\n", nome, dim, usati, limite);
            }
        } else if (strcmp(cmd, "RET") == 0 && sscanf(riga, "RET %c", &extra) != 1) {
            if (prof == 0) {
                printf("ERRORE: stack vuoto\n");
            } else {
                --prof;
                usati -= dim_frame[prof];
                printf("RET %s (-%zu B) -> stack=%zu/%zu B\n",
                       nomi[prof], dim_frame[prof], usati, limite);
            }
        } else if (strcmp(cmd, "HEAP") == 0) {
            if (sscanf(riga, "HEAP %31s %d %c", nome, &byte_in, &extra) != 2 ||
                byte_in < 1 || byte_in > 1'000'000) {
                fprintf(stderr, "Errore: comando HEAP non valido.\n");
                return EXIT_FAILURE;
            }
            heap_tot += (size_t)byte_in;
            printf("HEAP %s (+%d B) -> heap=%zu B\n", nome, byte_in, heap_tot);
        } else {
            fprintf(stderr, "Errore: comando sconosciuto.\n");
            return EXIT_FAILURE;
        }
    }
    printf("Picco stack: %zu B\nFrame rimasti sullo stack: %zu\nTotale richiesto sullo heap: %zu B\n",
           picco, prof, heap_tot);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento simula in modo deterministico lo stack delle chiamate (LIFO) tramite due array paralleli (`nomi` e `dim_frame`) e i contatori `prof`, `usati` e `picco`. Prima di inserire un frame con `CALL`, verifica sia il limite sul numero di frame (`prof == MAX_FRAME`) sia la capacità residua (`dim > limite - usati`, evitando overflow aritmetico nella somma), così da non alterare `usati` in caso di stack overflow. `RET` decrementa `prof` e sottrae `dim_frame[prof]`, mentre `HEAP` accumula in `heap_tot` senza incidere sullo stack. Errori probabili: aggiornare `usati` prima del controllo di capacità, scrivere `usati + dim > limite` rischiando overflow se `usati` fosse grande, oppure accettare `RET` con argomenti extra. Una soluzione che usi un'unica struttura o che controlli `usati + dim > limite` su `size_t` per valori fino a `1'000'000` è comunque valida.

### 11.2 - Analisi dinamica di punteggi e targhette con malloc, calloc, strdup e strndup

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void errore_fatale(const char *messaggio);

int main(void) {
    char riga[128], buf_nome[64];
    int n_in = 0, k_in = 0;
    char extra = '\0';

    if (fgets(buf_nome, (int)sizeof(buf_nome), stdin) == nullptr) {
        errore_fatale("etichetta mancante.");
    }
    buf_nome[strcspn(buf_nome, "\n")] = '\0';
    if (buf_nome[0] == '\0') { errore_fatale("etichetta vuota."); }
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &n_in, &k_in, &extra) != 2 ||
        n_in < 1 || n_in > 1000 || k_in < 1 || k_in > 63) {
        errore_fatale("parametri n o k non validi.");
    }
    size_t n = (size_t)n_in, k = (size_t)k_in;
    char *nome = strdup(buf_nome);
    char *codice = strndup(buf_nome, k);
    int *punteggi = malloc(n * sizeof(*punteggi));
    int *freq = calloc(101, sizeof(*freq));
    if (nome == nullptr || codice == nullptr || punteggi == nullptr || freq == nullptr) {
        free(nome); free(codice); free(punteggi); free(freq);
        errore_fatale("allocazione memoria fallita.");
    }
    long long somma = 0;
    for (size_t i = 0; i < n; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%d %c", &punteggi[i], &extra) != 1 ||
            punteggi[i] < 0 || punteggi[i] > 100) {
            free(nome); free(codice); free(punteggi); free(freq);
            errore_fatale("punteggio non valido (atteso 0..100).");
        }
        somma += punteggi[i];
        ++freq[punteggi[i]];
    }
    int minimo = punteggi[0], massimo = punteggi[0], modale = 0, distinti = 0;
    for (size_t i = 1; i < n; ++i) {
        if (punteggi[i] < minimo) { minimo = punteggi[i]; }
        if (punteggi[i] > massimo) { massimo = punteggi[i]; }
    }
    for (int v = 0; v <= 100; ++v) {
        if (freq[v] > 0) { ++distinti; }
        if (freq[v] > freq[modale]) { modale = v; }
    }
    printf("Etichetta: %s (codice: %s)\n", nome, codice);
    printf("Campioni: %zu, distinti: %d\n", n, distinti);
    printf("Min: %d, max: %d, media: %.2f\n", minimo, massimo, (double)somma / (double)n);
    printf("Punteggio piu frequente: %d (%d volte)\n", modale, freq[modale]);
    free(nome); nome = nullptr;
    free(codice); codice = nullptr;
    free(punteggi); punteggi = nullptr;
    free(freq); freq = nullptr;
    return EXIT_SUCCESS;
}

void errore_fatale(const char *messaggio) {
    fprintf(stderr, "Errore: %s\n", messaggio);
    exit(EXIT_FAILURE);
}
```

L'esercizio combina `malloc`, `calloc`, `strdup` e `strndup` con gestione centralizzata degli errori fatali. La soluzione alloca quattro blocchi sullo heap (`nome`, `codice`, `punteggi`, `freq`) e controlla subito se almeno uno è `nullptr`: in tal caso libera tutti i puntatori (sfruttando il fatto che `free(nullptr)` è sicura) prima di chiamare `errore_fatale`. Lo stesso avviene se fallisce la lettura di un punteggio. `calloc` azzera automaticamente i `101` contatori di `freq`, permettendo di trovare `distinti` e `modale` (con `<` stretto implicito nel ciclo crescente `0..100`, così da preferire il punteggio minore a parità di frequenza). Errori frequenti: allocare `malloc(n)` anziché `n * sizeof(*punteggi)`, dimenticare di liberare `nome` e `codice` restituiti da `strdup`/`strndup`, o dimenticare `free` sui rami di errore. Soluzioni che allocano i blocchi in ordine diverso o usano `malloc` + azzeramento manuale al posto di `calloc` sono ugualmente corrette.

### 11.3 - Array dinamico a crescita geometrica e compattazione con realloc

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char riga[128];
    int soglia = 0, valore = 0;
    char extra = '\0';

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &soglia, &extra) != 1) {
        fprintf(stderr, "Errore: soglia non valida.\n");
        return EXIT_FAILURE;
    }

    int *dati = nullptr;
    size_t len = 0, cap = 0, ridim = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%d %c", &valore, &extra) != 1 ||
            valore < -100'000 || valore > 100'000) {
            free(dati);
            fprintf(stderr, "Errore: valore non valido.\n");
            return EXIT_FAILURE;
        }
        if (len == cap) {
            size_t nuova_cap = (cap == 0) ? 2 : cap * 2;
            int *tmp = realloc(dati, nuova_cap * sizeof(*dati));
            if (tmp == nullptr) {
                free(dati);
                fprintf(stderr, "Errore: riallocazione fallita.\n");
                return EXIT_FAILURE;
            }
            dati = tmp;
            cap = nuova_cap;
            ++ridim;
        }
        dati[len++] = valore;
    }
    size_t cap_picco = cap;
    size_t len_filt = 0;
    long long somma = 0;
    for (size_t i = 0; i < len; ++i) {
        if (dati[i] >= soglia) {
            dati[len_filt++] = dati[i];
            somma += dati[i];
        }
    }
    if (len_filt == 0) {
        free(dati); dati = nullptr; cap = 0;
    } else if (len_filt < cap) {
        int *tmp = realloc(dati, len_filt * sizeof(*dati));
        if (tmp != nullptr) { dati = tmp; cap = len_filt; }
    }
    printf("Letti: %zu, capacita picco: %zu, ridimensionamenti: %zu\n", len, cap_picco, ridim);
    printf("Capacita finale: %zu, filtrati (>= %d): %zu\n", cap, soglia, len_filt);
    if (len_filt == 0) {
        printf("Valori: (nessuno)\n");
    } else {
        printf("Valori:");
        for (size_t i = 0; i < len_filt; ++i) { printf(" %d", dati[i]); }
        printf("\nSomma filtrati: %lld\n", somma);
    }
    free(dati); dati = nullptr;
    return EXIT_SUCCESS;
}
```

La soluzione implementa un array dinamico a crescita geometrica (`cap` che parte da `0` e raddoppia: `2, 4, 8, ...`) usando `realloc` in modo sicuro. Alla prima crescita `dati` vale `nullptr`, quindi `realloc(nullptr, ...)` si comporta come `malloc`; il risultato è sempre salvato in `tmp` prima di aggiornare `dati`, così da non perdere il vecchio blocco se `realloc` fallisce. Dopo la lettura, il filtraggio avviene sul posto mantenendo l'ordine relativo. Quando `len_filt == 0`, la soluzione chiama esplicitamente `free(dati); dati = nullptr; cap = 0;` evitando `realloc(dati, 0)` (comportamento indefinito in C23); se `0 < len_filt < cap`, compatta il blocco con `realloc`. Errori tipici: scrivere `dati = realloc(dati, ...)`, chiamare `realloc(dati, 0)`, o dimenticare `free(dati)` prima di uscire su errore di input. È valida anche una crescita che parta da capacità `1` o `4` solo se non altera il conteggio atteso dei ridimensionamenti, quindi qui va mantenuta la partenza a `2`.

### 11.4 - Gestione sicura di buffer attivo e backup senza perdite né doppie liberazioni

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char riga[128];
    char *attivo = nullptr, *backup = nullptr;

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        riga[strcspn(riga, "\n")] = '\0';
        if (riga[0] == '\0') { continue; }
        if (strncmp(riga, "IMPOSTA ", 8) == 0 && riga[8] != '\0') {
            char *copia = strdup(riga + 8);
            if (copia == nullptr) {
                free(attivo); free(backup);
                fprintf(stderr, "Errore: allocazione fallita.\n");
                return EXIT_FAILURE;
            }
            free(attivo);
            attivo = copia;
            printf("Attivo impostato: [%s]\n", attivo);
        } else if (strcmp(riga, "BACKUP") == 0) {
            if (attivo == nullptr) {
                printf("Backup impossibile: attivo vuoto\n");
            } else {
                char *copia = strdup(attivo);
                if (copia == nullptr) {
                    free(attivo); free(backup);
                    fprintf(stderr, "Errore: allocazione fallita.\n");
                    return EXIT_FAILURE;
                }
                free(backup);
                backup = copia;
                printf("Backup salvato: [%s]\n", backup);
            }
        } else if (strcmp(riga, "RIPRISTINA") == 0) {
            if (backup == nullptr) {
                printf("Ripristino impossibile: backup vuoto\n");
            } else {
                char *copia = strdup(backup);
                if (copia == nullptr) {
                    free(attivo); free(backup);
                    fprintf(stderr, "Errore: allocazione fallita.\n");
                    return EXIT_FAILURE;
                }
                free(attivo);
                attivo = copia;
                printf("Attivo ripristinato: [%s]\n", attivo);
            }
        } else if (strcmp(riga, "SVUOTA A") == 0) {
            if (attivo == nullptr) { printf("Attivo gia vuoto\n"); }
            else { free(attivo); attivo = nullptr; printf("Attivo svuotato\n"); }
        } else if (strcmp(riga, "SVUOTA B") == 0) {
            if (backup == nullptr) { printf("Backup gia vuoto\n"); }
            else { free(backup); backup = nullptr; printf("Backup svuotato\n"); }
        } else if (strcmp(riga, "STATO") == 0) {
            printf("Stato -> attivo=[%s], backup=[%s]\n",
                   attivo != nullptr ? attivo : "vuoto",
                   backup != nullptr ? backup : "vuoto");
        } else {
            free(attivo); free(backup);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    int rilasciati = (attivo != nullptr ? 1 : 0) + (backup != nullptr ? 1 : 0);
    free(attivo); attivo = nullptr;
    free(backup); backup = nullptr;
    printf("Buffer rilasciati alla chiusura: %d\n", rilasciati);
    return EXIT_SUCCESS;
}
```

L'esercizio allena il possesso indipendente della memoria dinamica per evitare perdite di memoria, uso dopo la liberazione e doppie liberazioni. Nei comandi `IMPOSTA`, `BACKUP` e `RIPRISTINA`, la soluzione crea sempre una nuova copia indipendente con `strdup` in un puntatore temporaneo `copia`, ne verifica il successo, e solo dopo libera il vecchio puntatore (`free(attivo)` o `free(backup)`) prima di riassegnarlo. In `SVUOTA A` e `SVUOTA B`, dopo `free` il puntatore viene subito impostato a `nullptr`, rendendo innocui eventuali comandi ripetuti. Su ogni ramo di errore (allocazione fallita o comando sconosciuto) entrambi i puntatori vengono liberati prima di `EXIT_FAILURE`. Errori comuni: scrivere `backup = attivo` creando aliasing e doppia liberazione finale, oppure non azzerare il puntatore dopo `free`. Soluzioni che usano `malloc(strlen(s) + 1)` + `strcpy` al posto di `strdup` sono equivalenti.

### 11.5 - Estrattore e concatenatore dinamico di sottostringhe verificato con sanitizer

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char testo[256], sep[16], riga[128];
    if (fgets(testo, (int)sizeof(testo), stdin) == nullptr ||
        fgets(sep, (int)sizeof(sep), stdin) == nullptr) {
        fprintf(stderr, "Errore: testo o separatore mancante.\n");
        return EXIT_FAILURE;
    }
    testo[strcspn(testo, "\n")] = '\0';
    sep[strcspn(sep, "\n")] = '\0';
    size_t len_testo = strlen(testo), len_sep = strlen(sep);
    if (len_testo == 0) {
        fprintf(stderr, "Errore: testo vuoto.\n");
        return EXIT_FAILURE;
    }
    char *risultato = nullptr;
    size_t len_ris = 0;
    int validi = 0, scartati = 0, inizio = 0, lunghezza = 0;
    char extra = '\0';

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%d %d %c", &inizio, &lunghezza, &extra) != 2) {
            free(risultato);
            fprintf(stderr, "Errore: richiesta non valida.\n");
            return EXIT_FAILURE;
        }
        if (inizio < 0 || lunghezza <= 0 || (size_t)inizio >= len_testo ||
            (size_t)lunghezza > len_testo - (size_t)inizio) {
            ++scartati;
            printf("Richiesta (%d, %d): fuori dai limiti\n", inizio, lunghezza);
            continue;
        }
        char *fetta = strndup(testo + inizio, (size_t)lunghezza);
        if (fetta == nullptr) {
            free(risultato);
            fprintf(stderr, "Errore: allocazione fetta fallita.\n");
            return EXIT_FAILURE;
        }
        size_t agg_sep = (validi > 0) ? len_sep : 0;
        size_t nuova_len = len_ris + agg_sep + (size_t)lunghezza;
        char *tmp = realloc(risultato, nuova_len + 1);
        if (tmp == nullptr) {
            free(fetta); free(risultato);
            fprintf(stderr, "Errore: riallocazione fallita.\n");
            return EXIT_FAILURE;
        }
        risultato = tmp;
        if (agg_sep > 0) { strcpy(risultato + len_ris, sep); }
        strcpy(risultato + len_ris + agg_sep, fetta);
        len_ris = nuova_len;
        ++validi;
        printf("Fetta %d: [%s]\n", validi, fetta);
        free(fetta); fetta = nullptr;
    }
    printf("Fette valide: %d, scartate: %d\n", validi, scartati);
    printf("Risultato (len=%zu): [%s]\n", len_ris, risultato != nullptr ? risultato : "");
    free(risultato); risultato = nullptr;
    return EXIT_SUCCESS;
}
```

La soluzione è progettata per superare AddressSanitizer e UndefinedBehaviorSanitizer senza segnalazioni. Prima di estrarre ogni fetta con `strndup`, verifica `inizio < 0 || lunghezza <= 0 || (size_t)inizio >= len_testo || (size_t)lunghezza > len_testo - (size_t)inizio`, evitando overflow nella somma degli indici. Per accodare `sep` e `fetta` a `risultato`, ridimensiona con `realloc` riservando `nuova_len + 1` byte per `'\0'`, usa un puntatore temporaneo `tmp`, e libera subito `fetta` (`free(fetta); fetta = nullptr;`) al termine di ogni iterazione. Nel caso limite di zero fette valide, `risultato` resta `nullptr` e la stampa finale usa `risultato != nullptr ? risultato : ""`. Errori frequenti: allocare `nuova_len` byte dimenticando `+ 1` (heap-buffer-overflow), dimenticare `free(fetta)` nel ciclo (perdita di memoria), o passare `nullptr` a `printf("%s", risultato)`. Soluzioni che usano `memcpy` invece di `strcpy` per accodare in `risultato` sono altrettanto corrette.

## Capitolo 12 - Strutture, enumerazioni, typedef

### 12.1 - Gestione di un lotto di magazzino con struct e inizializzatori designati

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct lotto_merce {
    char codice[16];
    int quantita;
    double prezzo_unitario;
    bool deperibile;
};

int main(void) {
    const struct lotto_merce riferimento = {
        .codice = "BASE-00", .quantita = 10, .prezzo_unitario = 5.00, .deperibile = false
    };
    struct lotto_merce attivo = {};
    char riga[128], cmd[16], extra = '\0';
    int dep = 0, q = 0, rifiutati = 0;

    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%15s %d %lf %d %c", attivo.codice, &attivo.quantita,
               &attivo.prezzo_unitario, &dep, &extra) != 4 ||
        attivo.quantita < 0 || attivo.prezzo_unitario < 0.0 || (dep != 0 && dep != 1)) {
        fprintf(stderr, "Errore: dati lotto non validi.\n");
        return EXIT_FAILURE;
    }
    attivo.deperibile = (dep == 1);

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s %d %c", cmd, &q, &extra) != 2 || q <= 0) {
            fprintf(stderr, "Errore: movimento non valido.\n");
            return EXIT_FAILURE;
        }
        if (strcmp(cmd, "CARICO") == 0) {
            attivo.quantita += q;
        } else if (strcmp(cmd, "SCARICO") == 0) {
            if (q > attivo.quantita) {
                ++rifiutati;
                printf("Scarico rifiutato: disponibili %d\n", attivo.quantita);
            } else {
                attivo.quantita -= q;
            }
        } else {
            fprintf(stderr, "Errore: comando sconosciuto.\n");
            return EXIT_FAILURE;
        }
    }
    double val_att = attivo.quantita * attivo.prezzo_unitario;
    double val_rif = riferimento.quantita * riferimento.prezzo_unitario;
    printf("Lotto: %s (deperibile: %s)\n", attivo.codice, attivo.deperibile ? "si" : "no");
    printf("Quantita finale: %d, prezzo: %.2f euro\n", attivo.quantita, attivo.prezzo_unitario);
    printf("Scarichi rifiutati: %d\n", rifiutati);
    printf("Valore attivo: %.2f euro (diff da %s: %+.2f euro)\n",
           val_att, riferimento.codice, val_att - val_rif);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento usa `struct lotto_merce` per raggruppare quattro campi di tipo diverso (`char[]`, `int`, `double`, `bool`), sfruttando l'inizializzatore designato per `riferimento` e l'inizializzatore vuoto `{}` di C23 per `attivo`. In `sscanf`, `attivo.codice` decade a puntatore senza `&`, mentre gli altri campi scalari richiedono `&`; il flag `deperibile` viene letto come `int` (`0` o `1`) e poi convertito in `bool`. I comandi `CARICO` e `SCARICO` aggiornano `attivo.quantita` tramite l'operatore punto (`.`), rifiutando lo scarico se `q > attivo.quantita`. Errori probabili: dimenticare il punto e virgola dopo la definizione della `struct`, mettere `&` davanti ad `attivo.codice`, o non validare `dep` nell'intervallo `0..1`. Qualsiasi soluzione che legga `riferimento` o calcoli la differenza con una funzione ausiliaria è ugualmente corretta.

### 12.2 - Smistamento di pacchi postali con enum e typedef

```c
#include <stdio.h>
#include <stdlib.h>

typedef enum zona_consegna : int {
    ZONA_URBANA = 0,
    ZONA_NAZIONALE = 1,
    ZONA_ISOLE = 2,
    ZONA_ESTERO = 3
} zona_t;

typedef struct pacco {
    int id;
    zona_t zona;
    double peso_kg;
} pacco_t;

const char *nome_zona(zona_t z);
double calcola_tariffa(pacco_t p);

int main(void) {
    char riga[128], extra = '\0';
    int n = 0, conteggi[4] = {0};
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n, &extra) != 1 || n < 1 || n > 50) {
        fprintf(stderr, "Errore: numero pacchi non valido.\n");
        return EXIT_FAILURE;
    }
    double totale = 0.0;
    for (int i = 0; i < n; ++i) {
        int id = 0, cod_z = 0;
        double peso = 0.0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%d %d %lf %c", &id, &cod_z, &peso, &extra) != 3 ||
            id <= 0 || cod_z < 0 || cod_z > 3 || peso <= 0.0) {
            fprintf(stderr, "Errore: dati pacco non validi.\n");
            return EXIT_FAILURE;
        }
        pacco_t p = {.id = id, .zona = (zona_t)cod_z, .peso_kg = peso};
        double costo = calcola_tariffa(p);
        ++conteggi[p.zona];
        totale += costo;
        printf("Pacco #%d [%s, %.2f kg]: %.2f euro\n", p.id, nome_zona(p.zona), p.peso_kg, costo);
    }
    printf("Riepilogo zone -> Urbana: %d, Nazionale: %d, Isole: %d, Estero: %d\n",
           conteggi[0], conteggi[1], conteggi[2], conteggi[3]);
    printf("Incasso totale: %.2f euro\n", totale);
    return EXIT_SUCCESS;
}

const char *nome_zona(zona_t z) {
    switch (z) {
        case ZONA_URBANA: return "Urbana";
        case ZONA_NAZIONALE: return "Nazionale";
        case ZONA_ISOLE: return "Isole";
        default: return "Estero";
    }
}

double calcola_tariffa(pacco_t p) {
    switch (p.zona) {
        case ZONA_URBANA: return 4.00 + 0.50 * p.peso_kg;
        case ZONA_NAZIONALE: return 6.50 + 0.80 * p.peso_kg;
        case ZONA_ISOLE: return 9.00 + 1.10 * p.peso_kg;
        default: return 14.00 + 2.00 * p.peso_kg;
    }
}
```

L'esercizio abbina `typedef` ed `enum` con tipo sottostante esplicito `: int` (C23) a una `struct pacco`. La soluzione valida `cod_z` nell'intervallo `0..3` prima di convertirlo in `zona_t`, poi costruisce `pacco_t` con un inizializzatore designato e lo passa per valore a `calcola_tariffa`. I valori dell'enumerazione (`0..3`) fungono direttamente da indici sicuri dell'array `conteggi[4]`, mentre `nome_zona` traduce `zona_t` in stringa tramite `switch`. Errori tipici: usare numeri magici negli `switch` invece delle costanti `ZONA_*`, dimenticare di validare `cod_z` prima del cast a `zona_t`, o omettere `typedef` usando `pacco_t` senza `struct`. Soluzioni che usano un array di stringhe indicizzato da `z` invece dello `switch` in `nome_zona` sono altrettanto valide.

### 12.3 - Controllo di un'unità batteria tramite puntatori a struct e operatore ->

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct batteria {
    char seriale[20];
    int capacita_wh;
    int carica_wh;
    int cicli_completi;
    bool in_allarme;
} batteria_t;

bool ricarica_batteria(batteria_t *b, int wh);
bool scarica_batteria(batteria_t *b, int wh);
void stampa_batteria(const batteria_t *b);

int main(void) {
    batteria_t unita = {};
    batteria_t *ptr = &unita;
    char riga[128], cmd[16], extra = '\0';
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%19s %d %d %c", ptr->seriale, &ptr->capacita_wh, &ptr->carica_wh, &extra) != 3 ||
        ptr->capacita_wh <= 0 || ptr->carica_wh < 0 || ptr->carica_wh > ptr->capacita_wh) {
        fprintf(stderr, "Errore: dati batteria non validi.\n");
        return EXIT_FAILURE;
    }
    ptr->in_allarme = (ptr->carica_wh * 10 < ptr->capacita_wh);
    int wh = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) == 1 && strcmp(cmd, "RESET") == 0 &&
            sscanf(riga, "RESET %c", &extra) != 1) {
            ptr->in_allarme = false;
            printf("RESET allarme eseguito\n");
        } else if (sscanf(riga, "%15s %d %c", cmd, &wh, &extra) == 2 && wh > 0) {
            if (strcmp(cmd, "CARICA") == 0) {
                if (ricarica_batteria(ptr, wh)) {
                    printf("CARICA %d: ok (carica=%d Wh, cicli=%d)\n", wh, ptr->carica_wh, ptr->cicli_completi);
                } else { printf("CARICA %d: rifiutata\n", wh); }
            } else if (strcmp(cmd, "SCARICA") == 0) {
                if (scarica_batteria(ptr, wh)) {
                    printf("SCARICA %d: ok (carica=%d Wh, allarme=%d)\n", wh, ptr->carica_wh, ptr->in_allarme);
                } else { printf("SCARICA %d: rifiutata\n", wh); }
            } else { fprintf(stderr, "Errore: comando.\n"); return EXIT_FAILURE; }
        } else { fprintf(stderr, "Errore: formato.\n"); return EXIT_FAILURE; }
    }
    stampa_batteria(ptr);
    return EXIT_SUCCESS;
}

bool ricarica_batteria(batteria_t *b, int wh) {
    if (b == nullptr || b->in_allarme || wh <= 0) { return false; }
    b->carica_wh = (b->carica_wh + wh >= b->capacita_wh) ? b->capacita_wh : (b->carica_wh + wh);
    if (b->carica_wh == b->capacita_wh) { ++b->cicli_completi; }
    return true;
}

bool scarica_batteria(batteria_t *b, int wh) {
    if (b == nullptr || b->in_allarme || wh <= 0 || wh > b->carica_wh) { return false; }
    b->carica_wh -= wh;
    if (b->carica_wh * 10 < b->capacita_wh) { b->in_allarme = true; }
    return true;
}

void stampa_batteria(const batteria_t *b) {
    if (b != nullptr) {
        printf("Batteria %s: %d/%d Wh, cicli=%d, allarme=%d\n",
               b->seriale, b->carica_wh, b->capacita_wh, b->cicli_completi, b->in_allarme);
    }
}
```

La soluzione mostra il passaggio per puntatore di una `struct` (`batteria_t *` e `const batteria_t *`) e l'accesso ai campi con l'operatore freccia (`->`). Tutte e tre le funzioni controllano `b != nullptr` prima di dereferenziare; `ricarica_batteria` e `scarica_batteria` modificano sul posto `unita` di `main`, mentre `stampa_batteria` riceve `const batteria_t *` garantendo la sola lettura. La soglia del 10% è verificata esattamente in aritmetica intera (`b->carica_wh * 10 < b->capacita_wh`) evitando approssimazioni in virgola mobile. Errori frequenti: scrivere `*b.carica_wh` (che fallisce per precedenza dell'operatore `.`), dimenticare il controllo `b == nullptr`, o usare la divisione intera `b->carica_wh / b->capacita_wh < 0.1`. Soluzioni che usano `(*b).campo` al posto di `b->campo` sono sintatticamente equivalenti, ma `->` è la forma idiomatica.

### 12.4 - Registro dinamico di eventi con struct annidate e stringhe sullo heap

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct orario { int ore; int minuti; } orario_t;
typedef struct evento { orario_t inizio; int durata_min; char *titolo; } evento_t;

void libera_agenda(evento_t *a, size_t n) {
    for (size_t i = 0; i < n; ++i) { free(a[i].titolo); }
    free(a);
}

int main(void) {
    char riga[128], buf_tit[64], extra = '\0';
    orario_t filtro = {};
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &filtro.ore, &filtro.minuti, &extra) != 2 ||
        filtro.ore < 0 || filtro.ore > 23 || filtro.minuti < 0 || filtro.minuti > 59) {
        fprintf(stderr, "Errore: orario filtro non valido.\n");
        return EXIT_FAILURE;
    }
    evento_t *agenda = nullptr;
    size_t len = 0, cap = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        int h = 0, m = 0, dur = 0;
        if (sscanf(riga, "%d %d %d %63s %c", &h, &m, &dur, buf_tit, &extra) != 4 ||
            h < 0 || h > 23 || m < 0 || m > 59 || dur <= 0) {
            libera_agenda(agenda, len);
            fprintf(stderr, "Errore: evento non valido.\n");
            return EXIT_FAILURE;
        }
        if (len == cap) {
            size_t ncap = (cap == 0) ? 2 : cap * 2;
            evento_t *tmp = realloc(agenda, ncap * sizeof(*agenda));
            if (tmp == nullptr) { libera_agenda(agenda, len); return EXIT_FAILURE; }
            agenda = tmp; cap = ncap;
        }
        char *copia = strdup(buf_tit);
        if (copia == nullptr) { libera_agenda(agenda, len); return EXIT_FAILURE; }
        agenda[len++] = (evento_t){.inizio = {.ore = h, .minuti = m}, .durata_min = dur, .titolo = copia};
    }
    int sel = 0, dur_tot = 0;
    for (size_t i = 0; i < len; ++i) {
        orario_t t = agenda[i].inizio;
        if (t.ore > filtro.ore || (t.ore == filtro.ore && t.minuti >= filtro.minuti)) {
            printf("%02d:%02d (%d min) - %s\n", t.ore, t.minuti, agenda[i].durata_min, agenda[i].titolo);
            ++sel; dur_tot += agenda[i].durata_min;
        }
    }
    printf("Eventi totali: %zu (capacita array: %zu)\n", len, cap);
    printf("Selezionati da %02d:%02d: %d (durata totale: %d min)\n", filtro.ore, filtro.minuti, sel, dur_tot);
    libera_agenda(agenda, len);
    return EXIT_SUCCESS;
}
```

L'esercizio combina `struct` annidate (`orario_t` dentro `evento_t`), array dinamico ridimensionato con `realloc` e stringhe sullo heap (`char *titolo` allocato con `strdup`). La funzione `libera_agenda` incapsula il rilascio ordinato: prima libera `a[i].titolo` per ogni elemento, poi libera `a`, ed è richiamata sia a fine `main` sia su tutti i rami di errore. I nuovi eventi vengono costruiti con un letterale composto annidato `(evento_t){.inizio = {.ore = h, .minuti = m}, ...}`. Errori comuni: chiamare `free(agenda)` senza aver prima liberato ogni `agenda[i].titolo` (perdita di memoria), oppure invertire l'ordine accedendo ad `agenda[i]` dopo `free(agenda)` (uso dopo la liberazione). Soluzioni che usano `malloc` + `strcpy` al posto di `strdup` o una funzione separata per il confronto degli orari sono pienamente valide.

### 12.5 - Operazioni su intervalli per valore, letterali composti e copia profonda di fasce

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct intervallo { int min; int max; } intervallo_t;
typedef struct fascia { intervallo_t lim; char *etichetta; } fascia_t;

intervallo_t crea_intervallo(int a, int b);
bool intervallo_uguale(const intervallo_t *a, const intervallo_t *b);
bool intersezione(intervallo_t a, intervallo_t b, intervallo_t *out);
bool clona_fascia(const fascia_t *orig, fascia_t *dest);

int main(void) {
    char riga[128], nome[32], extra = '\0';
    int a1 = 0, b1 = 0, a2 = 0, b2 = 0, delta = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %31s %c", &a1, &b1, nome, &extra) != 3) { return EXIT_FAILURE; }
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %d %c", &a2, &b2, &delta, &extra) != 3) { return EXIT_FAILURE; }
    fascia_t f1 = {.lim = crea_intervallo(a1, b1), .etichetta = strdup(nome)};
    fascia_t f2 = {};
    if (f1.etichetta == nullptr || !clona_fascia(&f1, &f2)) { free(f1.etichetta); return EXIT_FAILURE; }
    f2.lim.min += delta; f2.lim.max += delta;
    f2.etichetta[0] = '@';
    intervallo_t sec = crea_intervallo(a2, b2), inter = {};
    printf("Originale f1: [%d, %d] etichetta=%s\n", f1.lim.min, f1.lim.max, f1.etichetta);
    printf("Clone mod f2: [%d, %d] etichetta=%s\n", f2.lim.min, f2.lim.max, f2.etichetta);
    printf("Secondo intervallo: [%d, %d] (uguale a f1: %s)\n",
           sec.min, sec.max, intervallo_uguale(&f1.lim, &sec) ? "si" : "no");
    if (intersezione(f1.lim, sec, &inter)) {
        printf("Intersezione f1 e secondo: [%d, %d]\n", inter.min, inter.max);
    } else { printf("Intersezione f1 e secondo: vuota\n"); }
    free(f1.etichetta); free(f2.etichetta);
    return EXIT_SUCCESS;
}

intervallo_t crea_intervallo(int a, int b) {
    return (intervallo_t){.min = (a <= b ? a : b), .max = (a <= b ? b : a)};
}

bool intervallo_uguale(const intervallo_t *a, const intervallo_t *b) {
    return a != nullptr && b != nullptr && a->min == b->min && a->max == b->max;
}

bool intersezione(intervallo_t a, intervallo_t b, intervallo_t *out) {
    int lo = (a.min > b.min) ? a.min : b.min, hi = (a.max < b.max) ? a.max : b.max;
    if (lo > hi) { return false; }
    if (out != nullptr) { *out = (intervallo_t){.min = lo, .max = hi}; }
    return true;
}

bool clona_fascia(const fascia_t *orig, fascia_t *dest) {
    if (orig == nullptr || dest == nullptr) { return false; }
    char *copia = strdup(orig->etichetta);
    if (copia == nullptr) { return false; }
    *dest = (fascia_t){.lim = orig->lim, .etichetta = copia};
    return true;
}
```

La soluzione distingue tra piccole `struct` passate/restituite per valore (`intervallo_t`, costruite con letterali composti in `crea_intervallo` e `intersezione`) e `struct` con possesso di memoria dinamica (`fascia_t`), che richiedono copia profonda. `intervallo_uguale` confronta i campi tramite puntatori a `const` (poiché `==` non esiste per le `struct`). `clona_fascia` duplica `orig->etichetta` con `strdup` in un puntatore temporaneo prima di popolare `*dest`, rendendo `f2` indipendente da `f1`: la modifica di `f2.etichetta[0]` non altera `f1` e le due `free` finali non causano doppia liberazione. Errori tipici: copiare `f2 = f1` con assegnamento superficiale, tentare `i1 == i2`, o dimenticare `free(f1.etichetta)` in caso di errore su `f2`. Soluzioni che passano `intervallo_t` per valore anche a `intervallo_uguale` sono accettabili se rispettano i prototipi richiesti.

## Capitolo 13 - Dati a basso livello

### 13.1 - Analizzatore di parole a 16 bit in complemento a due con <stdint.h> e <inttypes.h>

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

int16_t interpreta_c2_16(uint16_t u);
int conta_bit_16(uint16_t u);
void formatta_bin16(uint16_t u, char out[20]);

int main(void) {
    char riga[128], bin[20], extra = '\0';
    int n = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n, &extra) != 1 || n < 0 || n > 64) {
        fprintf(stderr, "Errore: numero campioni non valido.\n");
        return EXIT_FAILURE;
    }
    if (n == 0) {
        printf("Nessuna parola da analizzare.\n");
        return EXIT_SUCCESS;
    }
    uint64_t somma_u = 0;
    int64_t somma_s = 0;
    int16_t min_s = INT16_MAX, max_s = INT16_MIN;
    int negativi = 0, estremi = 0;
    for (int i = 0; i < n; ++i) {
        unsigned int v = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%u %c", &v, &extra) != 1 || v > UINT16_MAX) {
            fprintf(stderr, "Errore: parola a 16 bit non valida.\n");
            return EXIT_FAILURE;
        }
        uint16_t u = (uint16_t)v;
        int16_t s = interpreta_c2_16(u);
        formatta_bin16(u, bin);
        printf("#%d: hex=0x%04" PRIx16 " bin=%s u=%" PRIu16 " c2=%" PRId16 " bit1=%d\n",
               i, u, bin, u, s, conta_bit_16(u));
        somma_u += u;
        somma_s += s;
        if (s < min_s) { min_s = s; }
        if (s > max_s) { max_s = s; }
        if (s < 0) { ++negativi; }
        if (s == INT16_MIN || s == INT16_MAX) { ++estremi; }
    }
    printf("Somma unsigned: %" PRIu64 ", somma c2: %" PRId64 "\n", somma_u, somma_s);
    printf("Min c2: %" PRId16 ", max c2: %" PRId16 "\n", min_s, max_s);
    printf("Negativi: %d, estremi (INT16_MIN/MAX): %d\n", negativi, estremi);
    return EXIT_SUCCESS;
}

int16_t interpreta_c2_16(uint16_t u) {
    if ((u & 0x8000U) == 0U) { return (int16_t)u; }
    uint16_t mag = (uint16_t)((uint16_t)(~u) + 1U);
    return (mag == 0x8000U) ? INT16_MIN : (int16_t)(-(int32_t)mag);
}

int conta_bit_16(uint16_t u) {
    int c = 0;
    for (int b = 0; b < 16; ++b) {
        if ((u & (uint16_t)(1U << b)) != 0U) { ++c; }
    }
    return c;
}

void formatta_bin16(uint16_t u, char out[20]) {
    size_t pos = 0;
    for (int b = 15; b >= 0; --b) {
        out[pos++] = ((u & (uint16_t)(1U << b)) != 0U) ? '1' : '0';
        if (b > 0 && b % 4 == 0) { out[pos++] = '_'; }
    }
    out[pos] = '\0';
}
```

La soluzione legge `n` e ciascun valore come `unsigned int` tramite `fgets` e `sscanf`, verificando che rientri nell'intervallo di `uint16_t` prima di convertirlo. In `interpreta_c2_16`, l'idea chiave è interpretare i 16 bit in complemento a due senza provocare comportamento indefinito: se il bit più significativo è spento basta un cast esplicito a `int16_t`; se è acceso si calcola il valore assoluto in `mag` su `uint16_t`, gestendo esplicitamente il caso limite `INT16_MIN` per evitare l'overflow nella negazione. Le somme usano `uint64_t` e `int64_t` e la stampa impiega le macro `PRI*` di `<inttypes.h>`. Gli errori tipici degli studenti sono negare direttamente un intero con segno nel caso `INT16_MIN`, dimenticare la conversione a `uint16_t` dopo l'inversione bit a bit (promossa a `int`), gestire male il caso `n` nullo inizializzando minimo e massimo, o omettere il trattino basso di separazione in `formatta_bin16`. Una soluzione alternativa è ugualmente corretta se usa l'azzeramento del bit meno significativo in `conta_bit_16` o ricostruisce il valore con segno sottraendo `65536` in `int32_t` quando il bit 15 è attivo.

### 13.2 - Codificatore e decodificatore di istruzioni a 32 bit per una mini-CPU con maschere e spostamenti

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct istruzione {
    uint8_t opcode;
    uint8_t rd;
    uint8_t rs;
    uint8_t flags;
    int16_t imm;
} istruzione_t;

uint32_t codifica_istruzione(const istruzione_t *i);
istruzione_t decodifica_istruzione(uint32_t w);
uint32_t aggiorna_flags(uint32_t w, uint8_t set_m, uint8_t clr_m, uint8_t tog_m);

int main(void) {
    char riga[128], cmd[16], extra = '\0';
    int tot = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "ENC") == 0) {
            int op = 0, rd = 0, rs = 0, fl = 0, im = 0;
            if (sscanf(riga, "ENC %d %d %d %d %d %c", &op, &rd, &rs, &fl, &im, &extra) != 5 ||
                (op | rd | rs | fl) < 0 || (op | rd | rs | fl) > 15 ||
                im < INT16_MIN || im > INT16_MAX) {
                fprintf(stderr, "Errore: parametri ENC non validi.\n");
                return EXIT_FAILURE;
            }
            istruzione_t ist = {(uint8_t)op, (uint8_t)rd, (uint8_t)rs, (uint8_t)fl, (int16_t)im};
            printf("ENC -> 0x%08" PRIx32 "\n", codifica_istruzione(&ist));
        } else if (strcmp(cmd, "DEC") == 0) {
            unsigned int w_in = 0;
            if (sscanf(riga, "DEC %u %c", &w_in, &extra) != 1) {
                fprintf(stderr, "Errore: parametro DEC non valido.\n");
                return EXIT_FAILURE;
            }
            uint32_t w = (uint32_t)w_in;
            istruzione_t d = decodifica_istruzione(w);
            printf("DEC 0x%08" PRIx32 " -> op=%" PRIu8 " rd=%" PRIu8 " rs=%" PRIu8 " flags=0x%" PRIx8 " imm=%" PRId16 "\n",
                   w, d.opcode, d.rd, d.rs, d.flags, d.imm);
        } else if (strcmp(cmd, "FLG") == 0) {
            unsigned int w_in = 0;
            int s = 0, c = 0, t = 0;
            if (sscanf(riga, "FLG %u %d %d %d %c", &w_in, &s, &c, &t, &extra) != 4 ||
                (s | c | t) < 0 || (s | c | t) > 15) {
                fprintf(stderr, "Errore: parametri FLG non validi.\n");
                return EXIT_FAILURE;
            }
            uint32_t nw = aggiorna_flags((uint32_t)w_in, (uint8_t)s, (uint8_t)c, (uint8_t)t);
            printf("FLG 0x%08" PRIx32 " -> 0x%08" PRIx32 " (flags=0x%" PRIx8 ")\n",
                   (uint32_t)w_in, nw, (uint8_t)((nw >> 16) & 0x0FU));
        } else {
            fprintf(stderr, "Errore: comando sconosciuto.\n");
            return EXIT_FAILURE;
        }
        ++tot;
    }
    printf("Operazioni eseguite: %d\n", tot);
    return EXIT_SUCCESS;
}

uint32_t codifica_istruzione(const istruzione_t *i) {
    uint32_t imm_u = (uint32_t)(uint16_t)i->imm;
    return ((uint32_t)(i->opcode & 0x0FU) << 28) |
           ((uint32_t)(i->rd & 0x0FU) << 24) |
           ((uint32_t)(i->rs & 0x0FU) << 20) |
           ((uint32_t)(i->flags & 0x0FU) << 16) | imm_u;
}

istruzione_t decodifica_istruzione(uint32_t w) {
    uint16_t u = (uint16_t)(w & 0xFFFFU);
    int16_t imm = ((u & 0x8000U) == 0U) ? (int16_t)u :
                  ((u == 0x8000U) ? INT16_MIN : (int16_t)(-(int32_t)(uint16_t)((uint16_t)(~u) + 1U)));
    return (istruzione_t){
        .opcode = (uint8_t)((w >> 28) & 0x0FU),
        .rd = (uint8_t)((w >> 24) & 0x0FU),
        .rs = (uint8_t)((w >> 20) & 0x0FU),
        .flags = (uint8_t)((w >> 16) & 0x0FU),
        .imm = imm
    };
}

uint32_t aggiorna_flags(uint32_t w, uint8_t set_m, uint8_t clr_m, uint8_t tog_m) {
    uint8_t f = (uint8_t)((w >> 16) & 0x0FU);
    f = (uint8_t)(f | (set_m & 0x0FU));
    f = (uint8_t)(f & (uint8_t)~(clr_m & 0x0FU));
    f = (uint8_t)(f ^ (tog_m & 0x0FU));
    return (w & ~(0x0FU << 16)) | ((uint32_t)f << 16);
}
```

La soluzione impacchetta i cinque campi in un `uint32_t` convertendo prima ogni campo a tipo senza segno per evitare spostamenti su interi con segno. In `codifica_istruzione`, il passaggio di `imm` prima a `uint16_t` e poi a `uint32_t` è cruciale: azzera i 16 bit superiori di un valore negativo evitando che l'estensione del segno sovrascriva `opcode`, registri e `flags`. In `decodifica_istruzione`, gli spostamenti a destra su `uint32_t` e le maschere di bit isolano i campi, mentre `imm` viene ricostruito in complemento a due gestendo separatamente `INT16_MIN`. In `aggiorna_flags`, i quattro bit estratti subiscono in sequenza impostazione, azzeramento e inversione prima di essere reinseriti nella parola azzerando i vecchi bit dei flag. Gli errori più comuni sono dimenticare il cast esplicito intermedio a `uint16_t` per `imm`, usare costanti letterali con segno negli spostamenti di 28 bit (overflow), oppure applicare le maschere di bit dei flag nell'ordine sbagliato. È valida anche una soluzione che aggiorni i bit direttamente su `w` spostando `set_m`, `clr_m` e `tog_m` alla posizione `16`.

### 13.3 - Valutatore di celle di un foglio di calcolo basato su unioni etichettate

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef enum tipo_cella : int {
    CELLA_VUOTA = 0, CELLA_INT = 1, CELLA_REAL = 2, CELLA_TESTO = 3, CELLA_ERR = 4
} tipo_cella_t;

typedef union dato_cella {
    int64_t intero;
    double reale;
    char testo[16];
    int cod_err;
} dato_cella_t;

typedef struct cella {
    tipo_cella_t tipo;
    dato_cella_t dato;
} cella_t;

cella_t somma_celle(const cella_t *a, const cella_t *b);
void stampa_cella(int idx, const cella_t *c);

int main(void) {
    cella_t foglio[8] = {};
    char riga[128], cmd[16], buf[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        int idx = 0, i1 = 0, i2 = 0;
        long long v_int = 0;
        double v_real = 0.0;
        if (strcmp(cmd, "INT") == 0 && sscanf(riga, "INT %d %lld %c", &idx, &v_int, &extra) == 2 && idx >= 0 && idx < 8) {
            foglio[idx] = (cella_t){.tipo = CELLA_INT, .dato = {.intero = (int64_t)v_int}};
        } else if (strcmp(cmd, "REAL") == 0 && sscanf(riga, "REAL %d %lf %c", &idx, &v_real, &extra) == 2 && idx >= 0 && idx < 8) {
            foglio[idx] = (cella_t){.tipo = CELLA_REAL, .dato = {.reale = v_real}};
        } else if (strcmp(cmd, "TXT") == 0 && sscanf(riga, "TXT %d %15s %c", &idx, buf, &extra) == 2 && idx >= 0 && idx < 8) {
            foglio[idx] = (cella_t){.tipo = CELLA_TESTO};
            strncpy(foglio[idx].dato.testo, buf, sizeof(foglio[idx].dato.testo) - 1);
        } else if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %d %d %d %c", &idx, &i1, &i2, &extra) == 3 &&
                   (idx | i1 | i2) >= 0 && idx < 8 && i1 < 8 && i2 < 8) {
            foglio[idx] = somma_celle(&foglio[i1], &foglio[i2]);
        } else if (strcmp(cmd, "CLR") == 0 && sscanf(riga, "CLR %d %c", &idx, &extra) == 1 && idx >= 0 && idx < 8) {
            foglio[idx] = (cella_t){.tipo = CELLA_VUOTA};
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    printf("Verifica sizeof(union) <= sizeof(struct): %d\n", sizeof(dato_cella_t) <= sizeof(cella_t));
    int num = 0, txt = 0, err = 0;
    for (int i = 0; i < 8; ++i) {
        stampa_cella(i, &foglio[i]);
        if (foglio[i].tipo == CELLA_INT || foglio[i].tipo == CELLA_REAL) { ++num; }
        else if (foglio[i].tipo == CELLA_TESTO) { ++txt; }
        else if (foglio[i].tipo == CELLA_ERR) { ++err; }
    }
    printf("Riepilogo -> numeriche: %d, testo: %d, errori: %d\n", num, txt, err);
    return EXIT_SUCCESS;
}

cella_t somma_celle(const cella_t *a, const cella_t *b) {
    if (a->tipo == CELLA_ERR) { return *a; }
    if (b->tipo == CELLA_ERR) { return *b; }
    if (a->tipo == CELLA_VUOTA || b->tipo == CELLA_VUOTA) {
        return (cella_t){.tipo = CELLA_ERR, .dato = {.cod_err = 10}};
    }
    if (a->tipo == CELLA_TESTO || b->tipo == CELLA_TESTO) {
        return (cella_t){.tipo = CELLA_ERR, .dato = {.cod_err = 20}};
    }
    if (a->tipo == CELLA_INT && b->tipo == CELLA_INT) {
        return (cella_t){.tipo = CELLA_INT, .dato = {.intero = a->dato.intero + b->dato.intero}};
    }
    double va = (a->tipo == CELLA_INT) ? (double)a->dato.intero : a->dato.reale;
    double vb = (b->tipo == CELLA_INT) ? (double)b->dato.intero : b->dato.reale;
    return (cella_t){.tipo = CELLA_REAL, .dato = {.reale = va + vb}};
}

void stampa_cella(int idx, const cella_t *c) {
    switch (c->tipo) {
        case CELLA_INT: printf("C%d [INT]: %" PRId64 "\n", idx, c->dato.intero); break;
        case CELLA_REAL: printf("C%d [REAL]: %.2f\n", idx, c->dato.reale); break;
        case CELLA_TESTO: printf("C%d [TXT]: %s\n", idx, c->dato.testo); break;
        case CELLA_ERR: printf("C%d [ERR]: #%d\n", idx, c->dato.cod_err); break;
        default: break;
    }
}
```

La soluzione modella ogni cella come un'unione etichettata (`cella_t`) formata dall'enumerazione `tipo_cella_t` e dall'unione `dato_cella_t`, garantendo che ogni accesso avvenga esclusivamente sul campo attivo indicato dall'etichetta. In `main`, l'inizializzazione completa delle strutture `foglio` e il limite di copia in `strncpy` assicurano la presenza del terminatore nullo nelle stringhe e l'azzeramento delle celle vuote. In `somma_celle`, la catena di controlli rispetta la precedenza prevista: propagazione di `CELLA_ERR` (prima `a`, poi `b`), codice `10` per celle vuote, codice `20` per testo, somma esatta in `int64_t` se entrambe sono `CELLA_INT`, altrimenti conversione a `double`. Restituire `cella_t` per valore protegge da interferenze quando `idx` coincide con `i1` o `i2`. Gli errori frequenti sono leggere `reale` senza controllare `tipo`, invertire la priorità tra `CELLA_VUOTA` e `CELLA_TESTO`, o scordare il terminatore nullo in `testo`. È corretta anche una soluzione che usi selezioni annidate in `somma_celle` o `snprintf` al posto di `strncpy`.

### 13.4 - Configurazione di porte di uno switch di rete con campi di bit ed esportazione portabile

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct porta_bf {
    unsigned int attiva : 1;
    unsigned int duplex : 1;
    unsigned int velocita : 2;
    unsigned int vlan : 4;
    unsigned int priorita : 3;
    unsigned int : 5;
} porta_bf_t;

uint16_t esporta_porta(const porta_bf_t *p);
porta_bf_t importa_porta(uint16_t reg);

int main(void) {
    porta_bf_t porte[4] = {};
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        int id = 0, a = 0, d = 0, v = 0, vl = 0, pr = 0;
        unsigned int reg_in = 0;
        if (strcmp(cmd, "SET") == 0 &&
            sscanf(riga, "SET %d %d %d %d %d %d %c", &id, &a, &d, &v, &vl, &pr, &extra) == 6 &&
            id >= 0 && id < 4 && (a | d) >= 0 && (a | d) <= 1 &&
            v >= 0 && v <= 3 && vl >= 0 && vl <= 15 && pr >= 0 && pr <= 7) {
            porte[id] = (porta_bf_t){
                .attiva = (unsigned int)a, .duplex = (unsigned int)d,
                .velocita = (unsigned int)v, .vlan = (unsigned int)vl, .priorita = (unsigned int)pr
            };
        } else if (strcmp(cmd, "IMP") == 0 &&
                   sscanf(riga, "IMP %d %u %c", &id, &reg_in, &extra) == 2 &&
                   id >= 0 && id < 4 && reg_in <= 0x07FFU) {
            porte[id] = importa_porta((uint16_t)reg_in);
        } else if (strcmp(cmd, "INC_PRIO") == 0 &&
                   sscanf(riga, "INC_PRIO %d %c", &id, &extra) == 1 && id >= 0 && id < 4) {
            porte[id].priorita = (unsigned int)(porte[id].priorita + 1U);
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    int attive = 0;
    for (int i = 0; i < 4; ++i) {
        uint16_t r = esporta_porta(&porte[i]);
        if (porte[i].attiva != 0U) { ++attive; }
        printf("P%d: attiva=%u duplex=%u vel=%u vlan=%u prio=%u -> reg=0x%04" PRIx16 "\n",
               i, porte[i].attiva, porte[i].duplex, porte[i].velocita,
               porte[i].vlan, porte[i].priorita, r);
    }
    printf("Porte attive: %d\n", attive);
    return EXIT_SUCCESS;
}

uint16_t esporta_porta(const porta_bf_t *p) {
    return (uint16_t)((p->attiva & 1U) |
                      ((p->duplex & 1U) << 1) |
                      ((p->velocita & 3U) << 2) |
                      ((p->vlan & 15U) << 4) |
                      ((p->priorita & 7U) << 8));
}

porta_bf_t importa_porta(uint16_t reg) {
    return (porta_bf_t){
        .attiva = (unsigned int)(reg & 1U),
        .duplex = (unsigned int)((reg >> 1) & 1U),
        .velocita = (unsigned int)((reg >> 2) & 3U),
        .vlan = (unsigned int)((reg >> 4) & 15U),
        .priorita = (unsigned int)((reg >> 8) & 7U)
    };
}
```

La soluzione utilizza una struttura con campi di bit senza segno (`porta_bf_t`) per mantenere in memoria lo stato di ogni porta, associandola a due funzioni di conversione verso un registro `uint16_t` a disposizione fissa. Poiché l'ordine fisico dei campi di bit nella struttura è comportamento dipendente dall'implementazione, `esporta_porta` e `importa_porta` usano maschere di bit e spostamenti espliciti per garantire una rappresentazione portabile e deterministica. Nel comando di incremento della priorità, l'aumento di `priorita` (largo 3 bit e senza segno) produce automaticamente l'aritmetica modulare modulo 8 passando da `7` a `0`. Gli errori tipici degli studenti consistono nel tentare di leggere direttamente i campi di bit passando il loro indirizzo di memoria a `sscanf` (vietato dallo standard), nel copiare la struttura grezza in un `uint16_t` tramite puntatori o `union`, o nel dimenticare di validare l'intervallo di ciascun campo in ingresso. Sono altrettanto valide soluzioni che usino l'operatore di post-incremento su `priorita` o inizializzino esplicitamente tutti i campi di `porte` a zero.

### 13.5 - Serializzatore e decodificatore di trame binarie in formato big-endian e little-endian

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void scrivi_u16_be(uint8_t b[2], uint16_t v) {
    b[0] = (uint8_t)((v >> 8) & 0xFFU);
    b[1] = (uint8_t)(v & 0xFFU);
}

void scrivi_u32_be(uint8_t b[4], uint32_t v) {
    b[0] = (uint8_t)((v >> 24) & 0xFFU);
    b[1] = (uint8_t)((v >> 16) & 0xFFU);
    b[2] = (uint8_t)((v >> 8) & 0xFFU);
    b[3] = (uint8_t)(v & 0xFFU);
}

uint16_t leggi_u16_be(const uint8_t b[2]) {
    return (uint16_t)(((uint16_t)b[0] << 8) | (uint16_t)b[1]);
}

uint32_t leggi_u32_be(const uint8_t b[4]) {
    return ((uint32_t)b[0] << 24) | ((uint32_t)b[1] << 16) |
           ((uint32_t)b[2] << 8) | (uint32_t)b[3];
}

uint16_t swap_u16(uint16_t v) {
    return (uint16_t)((v >> 8) | (v << 8));
}

uint32_t swap_u32(uint32_t v) {
    return ((v >> 24) & 0x000000FFU) | ((v >> 8) & 0x0000FF00U) |
           ((v << 8) & 0x00FF0000U) | ((v << 24) & 0xFF000000U);
}

void stampa_8byte(const char *pref, const uint8_t b[8]) {
    printf("%s:", pref);
    for (int i = 0; i < 8; ++i) { printf(" %02" PRIx8, b[i]); }
    printf("\n");
}

int main(void) {
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "PACK") == 0) {
            unsigned int id = 0, len = 0, ch = 0;
            if (sscanf(riga, "PACK %u %u %u %c", &id, &len, &ch, &extra) != 3 ||
                id > UINT16_MAX || len > UINT16_MAX) {
                fprintf(stderr, "Errore: parametri PACK non validi.\n");
                return EXIT_FAILURE;
            }
            uint8_t be[8], le[8];
            scrivi_u16_be(be, (uint16_t)id);
            scrivi_u16_be(be + 2, (uint16_t)len);
            scrivi_u32_be(be + 4, (uint32_t)ch);
            scrivi_u16_be(le, swap_u16((uint16_t)id));
            scrivi_u16_be(le + 2, swap_u16((uint16_t)len));
            scrivi_u32_be(le + 4, swap_u32((uint32_t)ch));
            stampa_8byte("BE", be);
            stampa_8byte("LE", le);
        } else if (strcmp(cmd, "UNPACK_BE") == 0 || strcmp(cmd, "UNPACK_LE") == 0) {
            unsigned int v[8];
            if (sscanf(riga, "%*s %u %u %u %u %u %u %u %u %c",
                       &v[0], &v[1], &v[2], &v[3], &v[4], &v[5], &v[6], &v[7], &extra) != 8) {
                fprintf(stderr, "Errore: byte UNPACK non validi.\n");
                return EXIT_FAILURE;
            }
            uint8_t b[8];
            for (int i = 0; i < 8; ++i) {
                if (v[i] > UINT8_MAX) { return EXIT_FAILURE; }
                b[i] = (uint8_t)v[i];
            }
            uint16_t id = leggi_u16_be(b), len = leggi_u16_be(b + 2);
            uint32_t ch = leggi_u32_be(b + 4);
            if (strcmp(cmd, "UNPACK_LE") == 0) {
                id = swap_u16(id); len = swap_u16(len); ch = swap_u32(ch);
            }
            printf("%s -> id=%" PRIu16 " len=%" PRIu16 " chiave=0x%08" PRIx32 "\n", cmd, id, len, ch);
        } else {
            fprintf(stderr, "Errore: comando sconosciuto.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

La soluzione sfrutta il fatto che gli operatori di spostamento e le maschere di bit operano sul valore matematico dell'intero indipendentemente dall'ordine dei byte della macchina ospite. Le funzioni `scrivi_u16_be` e `scrivi_u32_be` scrivono sempre il byte più significativo all'indice `0`, mentre `leggi_u16_be` e `leggi_u32_be` ricompongono il valore spostando il primo byte verso l'alto dopo averlo convertito al tipo di destinazione (`uint16_t` o `uint32_t`). Per gestire il formato little-endian nei comandi di impacchettamento e spacchettamento, il codice riutilizza le funzioni big-endian combinandole con `swap_u16` e `swap_u32`, sfruttando la dualità tra i due formati. Gli errori più probabili sono spostare a sinistra un byte di 24 posizioni senza cast esplicito a `uint32_t` (rischio di overflow su `int` a 32 bit), ispezionare la memoria nativa con un puntatore anziché serializzare portabilmente, o invertire l'ordine dei sottocampi. È altrettanto corretta una soluzione che implementi funzioni little-endian dedicate anziché comporre `swap_u16` e `swap_u32` con le versioni big-endian.

### 13.6 - Calcolatore e ottimizzatore di layout di struct con alignof, offsetof e riduzione del padding

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct rec_sparso { uint8_t t; uint32_t v; uint8_t f; uint16_t c; } rec_sparso_t;
typedef struct rec_compatto { uint32_t v; uint16_t c; uint8_t t; uint8_t f; } rec_compatto_t;

typedef struct campo_spec {
    char nome[16];
    size_t align;
    size_t bytes;
    size_t offset;
} campo_spec_t;

size_t allinea_su(size_t pos, size_t a) {
    size_t r = pos % a;
    return (r == 0) ? pos : (pos + (a - r));
}

size_t calcola_layout(campo_spec_t v[], size_t n, size_t *align_out, size_t *pad_out) {
    size_t pos = 0, max_a = 1, pad = 0;
    for (size_t i = 0; i < n; ++i) {
        if (v[i].align > max_a) { max_a = v[i].align; }
        size_t allineato = allinea_su(pos, v[i].align);
        pad += allineato - pos;
        v[i].offset = allineato;
        pos = allineato + v[i].bytes;
    }
    size_t tot = allinea_su(pos, max_a);
    pad += tot - pos;
    *align_out = max_a;
    *pad_out = pad;
    return tot;
}

int main(void) {
    char riga[128], extra = '\0';
    int n_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n_in, &extra) != 1 || n_in < 1 || n_in > 20) {
        fprintf(stderr, "Errore: numero campi non valido.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    campo_spec_t orig[20] = {}, ord[20] = {};
    for (size_t i = 0; i < n; ++i) {
        int d = 0, cnt = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%15s %d %d %c", orig[i].nome, &d, &cnt, &extra) != 3 ||
            (d != 1 && d != 2 && d != 4 && d != 8) || cnt < 1 || cnt > 16) {
            fprintf(stderr, "Errore: specifica campo non valida.\n");
            return EXIT_FAILURE;
        }
        orig[i].align = (size_t)d;
        orig[i].bytes = (size_t)d * (size_t)cnt;
        ord[i] = orig[i];
    }
    for (size_t i = 1; i < n; ++i) {
        campo_spec_t chiave = ord[i];
        size_t j = i;
        while (j > 0 && ord[j - 1].align < chiave.align) {
            ord[j] = ord[j - 1];
            --j;
        }
        ord[j] = chiave;
    }
    size_t a_orig = 0, p_orig = 0, a_ott = 0, p_ott = 0;
    size_t s_orig = calcola_layout(orig, n, &a_orig, &p_orig);
    size_t s_ott = calcola_layout(ord, n, &a_ott, &p_ott);
    printf("Verifica struct C -> sparso: size=%zu align=%zu off_v=%zu, compatto: size=%zu align=%zu off_c=%zu\n",
           sizeof(rec_sparso_t), alignof(rec_sparso_t), offsetof(rec_sparso_t, v),
           sizeof(rec_compatto_t), alignof(rec_compatto_t), offsetof(rec_compatto_t, c));
    printf("Layout originale:\n");
    for (size_t i = 0; i < n; ++i) {
        printf("  %s: off=%zu dim=%zu align=%zu\n", orig[i].nome, orig[i].offset, orig[i].bytes, orig[i].align);
    }
    printf("Originale -> size=%zu align=%zu padding=%zu\n", s_orig, a_orig, p_orig);
    printf("Ottimizzato -> size=%zu align=%zu padding=%zu (risparmio=%zu byte)\n",
           s_ott, a_ott, p_ott, s_orig - s_ott);
    return EXIT_SUCCESS;
}
```

La soluzione verifica dapprima su due strutture reali le proprietà di allineamento e padding tramite `sizeof`, l'operatore `alignof` (C23) e la macro `offsetof`, poi simula il posizionamento in memoria dei campi descritti in ingresso. In `calcola_layout`, ogni campo viene collocato tramite `allinea_su` al minimo multiplo del proprio allineamento non inferiore alla posizione corrente `pos`, accumulando i byte di padding interno; al termine, la dimensione complessiva viene arrotondata al multiplo dell'allineamento massimo `max_a` aggiungendo il padding di coda. La copia `ord` viene ordinata per allineamento decrescente con un ordinamento stabile per inserimento così da preservare l'ordine relativo a parità di allineamento. Gli errori più frequenti degli studenti sono dimenticare il padding finale dopo l'ultimo campo, confondere l'occupazione totale di un array di campo con il suo allineamento, oppure usare un ordinamento non stabile. È valida anche una soluzione che arrotondi `pos` al multiplo superiore tramite divisione intera o adotti un altro algoritmo di ordinamento stabile.

## Capitolo 14 - Puntatori avanzati

### 14.1 - Parser di coppie chiave=valore e tabella dinamica gestiti tramite puntatori a puntatori

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct coppia {
    char *chiave;
    char *valore;
} coppia_t;

int estrai_coppia(const char **cursore, char chiave_out[32], char valore_out[32]);
bool aggiungi_coppia(coppia_t **tab, size_t *len, size_t *cap, const char *chiave, const char *valore);
void scambia_puntatori(char **a, char **b);
void libera_tabella(coppia_t **tab, size_t *len, size_t *cap);

int main(void) {
    char riga[256], extra = '\0';
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) {
        fprintf(stderr, "Errore: input mancante.\n");
        return EXIT_FAILURE;
    }
    riga[strcspn(riga, "\r\n")] = '\0';

    coppia_t *tabella = nullptr;
    size_t len = 0, cap = 0;
    const char *cursore = riga;
    char k[32], v[32];
    int esito = 0;
    while ((esito = estrai_coppia(&cursore, k, v)) == 1) {
        if (!aggiungi_coppia(&tabella, &len, &cap, k, v)) {
            libera_tabella(&tabella, &len, &cap);
            fprintf(stderr, "Errore: memoria esaurita.\n");
            return EXIT_FAILURE;
        }
    }
    if (esito == -1) {
        libera_tabella(&tabella, &len, &cap);
        fprintf(stderr, "Errore: sintassi coppia non valida.\n");
        return EXIT_FAILURE;
    }
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        char cmd[16];
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t i = 0, j = 0;
        if (strcmp(cmd, "SWAP") == 0 && sscanf(riga, "SWAP %zu %zu %c", &i, &j, &extra) == 2 &&
            i < len && j < len) {
            scambia_puntatori(&tabella[i].valore, &tabella[j].valore);
        } else {
            libera_tabella(&tabella, &len, &cap);
            fprintf(stderr, "Errore: comando SWAP non valido.\n");
            return EXIT_FAILURE;
        }
    }
    for (size_t i = 0; i < len; ++i) {
        printf("[%zu] %s=%s\n", i, tabella[i].chiave, tabella[i].valore);
    }
    printf("Totale coppie: %zu (capacita: %zu)\n", len, cap);
    libera_tabella(&tabella, &len, &cap);
    printf("Dopo rilascio: ptr_nullo=%d len=%zu cap=%zu\n", tabella == nullptr, len, cap);
    return EXIT_SUCCESS;
}

int estrai_coppia(const char **cursore, char chiave_out[32], char valore_out[32]) {
    if (cursore == nullptr || *cursore == nullptr) { return -1; }
    const char *p = *cursore;
    while (*p == ' ' || *p == '\t' || *p == ';') { ++p; }
    if (*p == '\0') { *cursore = p; return 0; }
    size_t lk = 0;
    while (*p != '\0' && *p != '=' && *p != ';' && *p != ' ' && *p != '\t') {
        if (lk >= 31) { return -1; }
        chiave_out[lk++] = *p++;
    }
    chiave_out[lk] = '\0';
    if (lk == 0 || *p != '=') { return -1; }
    ++p;
    size_t lv = 0;
    while (*p != '\0' && *p != '=' && *p != ';' && *p != ' ' && *p != '\t') {
        if (lv >= 31) { return -1; }
        valore_out[lv++] = *p++;
    }
    valore_out[lv] = '\0';
    if (lv == 0 || (*p != '\0' && *p != ';' && *p != ' ' && *p != '\t')) { return -1; }
    *cursore = p;
    return 1;
}

bool aggiungi_coppia(coppia_t **tab, size_t *len, size_t *cap, const char *chiave, const char *valore) {
    if (tab == nullptr || len == nullptr || cap == nullptr) { return false; }
    if (*len == *cap) {
        size_t ncap = (*cap == 0) ? 2 : (*cap * 2);
        coppia_t *tmp = realloc(*tab, ncap * sizeof(*tmp));
        if (tmp == nullptr) { return false; }
        *tab = tmp;
        *cap = ncap;
    }
    char *ck = strdup(chiave);
    char *cv = strdup(valore);
    if (ck == nullptr || cv == nullptr) {
        free(ck);
        free(cv);
        return false;
    }
    (*tab)[*len] = (coppia_t){.chiave = ck, .valore = cv};
    ++(*len);
    return true;
}

void scambia_puntatori(char **a, char **b) {
    if (a != nullptr && b != nullptr) {
        char *tmp = *a;
        *a = *b;
        *b = tmp;
    }
}

void libera_tabella(coppia_t **tab, size_t *len, size_t *cap) {
    if (tab != nullptr && *tab != nullptr) {
        for (size_t i = 0; i < *len; ++i) {
            free((*tab)[i].chiave);
            free((*tab)[i].valore);
        }
        free(*tab);
        *tab = nullptr;
    }
    if (len != nullptr) { *len = 0; }
    if (cap != nullptr) { *cap = 0; }
}
```

La soluzione usa il puntatore a puntatore in quattro ruoli distinti: `estrai_coppia` aggiorna `cursore` in `main` per ricordare la posizione raggiunta nella riga, `aggiungi_coppia` modifica `tabella` durante l'espansione con `realloc`, `scambia_puntatori` scambia due stringhe in tempo costante muovendo solo i puntatori, e `libera_tabella` rilascia la memoria azzerando il puntatore del chiamante. La tabella possiede tutte le stringhe duplicate con `strdup` e usa un puntatore temporaneo `tmp` per non perdere il vecchio blocco se `realloc` fallisce; inoltre gestisce l'eventuale fallimento parziale di `strdup` liberando la stringa già allocata e ripulisce tutto su ogni ramo d'errore. Gli errori tipici degli studenti sono passare `tab` per valore (perdendo il nuovo blocco dopo `realloc`), scordare di aggiornare `*cursore`, dimenticare di liberare `chiave` e `valore` prima di `tabella`, o non azzerare `*tab`. È valida anche una soluzione che alloca manualmente le copie con `malloc` e `strcpy` invece di `strdup`.

### 14.2 - Trasposizione di matrice contigua e ordinamento di righe tramite array di puntatori

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct matrice_contigua {
    size_t righe;
    size_t cols;
    int *dati;
} matrice_contigua_t;

bool crea_contigua(matrice_contigua_t *m, size_t r, size_t c);
void libera_contigua(matrice_contigua_t *m);
bool trasponi_contigua(const matrice_contigua_t *src, matrice_contigua_t *dst);
int **crea_per_righe(size_t r, size_t c);
void libera_per_righe(int **m, size_t r);
long long somma_riga(const int *riga, size_t c);
void ordina_righe_per_somma(int **m, size_t r, size_t c);

int main(void) {
    char riga[512], extra = '\0';
    int r_in = 0, c_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &r_in, &c_in, &extra) != 2 ||
        r_in < 1 || r_in > 32 || c_in < 1 || c_in > 32) {
        fprintf(stderr, "Errore: dimensioni matrice non valide.\n");
        return EXIT_FAILURE;
    }
    size_t r = (size_t)r_in, c = (size_t)c_in;
    matrice_contigua_t orig = {}, trasp = {};
    int **per_righe = crea_per_righe(r, c);
    if (!crea_contigua(&orig, r, c) || per_righe == nullptr) {
        libera_contigua(&orig);
        libera_per_righe(per_righe, r);
        fprintf(stderr, "Errore: allocazione fallita.\n");
        return EXIT_FAILURE;
    }
    for (size_t i = 0; i < r; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) {
            libera_contigua(&orig); libera_per_righe(per_righe, r);
            fprintf(stderr, "Errore: riga mancante.\n");
            return EXIT_FAILURE;
        }
        const char *p = riga;
        for (size_t j = 0; j < c; ++j) {
            int val = 0, letti = 0;
            if (sscanf(p, "%d%n", &val, &letti) != 1) {
                libera_contigua(&orig); libera_per_righe(per_righe, r);
                fprintf(stderr, "Errore: valore intero non valido.\n");
                return EXIT_FAILURE;
            }
            orig.dati[i * c + j] = val;
            per_righe[i][j] = val;
            p += letti;
        }
        if (sscanf(p, " %c", &extra) == 1) {
            libera_contigua(&orig); libera_per_righe(per_righe, r);
            fprintf(stderr, "Errore: dati in eccesso sulla riga.\n");
            return EXIT_FAILURE;
        }
    }
    if (!trasponi_contigua(&orig, &trasp)) {
        libera_contigua(&orig); libera_per_righe(per_righe, r);
        return EXIT_FAILURE;
    }
    printf("Trasposta (%zux%zu):\n", trasp.righe, trasp.cols);
    for (size_t i = 0; i < trasp.righe; ++i) {
        for (size_t j = 0; j < trasp.cols; ++j) {
            printf("%s%d", (j > 0) ? " " : "", trasp.dati[i * trasp.cols + j]);
        }
        printf("\n");
    }
    ordina_righe_per_somma(per_righe, r, c);
    printf("Righe ordinate per somma:\n");
    for (size_t i = 0; i < r; ++i) {
        for (size_t j = 0; j < c; ++j) {
            printf("%s%d", (j > 0) ? " " : "", per_righe[i][j]);
        }
        printf(" (somma=%lld)\n", somma_riga(per_righe[i], c));
    }
    libera_contigua(&orig);
    libera_contigua(&trasp);
    libera_per_righe(per_righe, r);
    return EXIT_SUCCESS;
}

bool crea_contigua(matrice_contigua_t *m, size_t r, size_t c) {
    if (m == nullptr || r == 0 || c == 0 || r > SIZE_MAX / c) { return false; }
    int *d = calloc(r * c, sizeof(*d));
    if (d == nullptr) { return false; }
    m->righe = r; m->cols = c; m->dati = d;
    return true;
}

void libera_contigua(matrice_contigua_t *m) {
    if (m != nullptr) { free(m->dati); m->dati = nullptr; m->righe = 0; m->cols = 0; }
}

bool trasponi_contigua(const matrice_contigua_t *src, matrice_contigua_t *dst) {
    if (!crea_contigua(dst, src->cols, src->righe)) { return false; }
    for (size_t i = 0; i < src->righe; ++i) {
        for (size_t j = 0; j < src->cols; ++j) {
            dst->dati[j * dst->cols + i] = src->dati[i * src->cols + j];
        }
    }
    return true;
}

int **crea_per_righe(size_t r, size_t c) {
    if (r == 0 || c == 0) { return nullptr; }
    int **m = calloc(r, sizeof(*m));
    if (m == nullptr) { return nullptr; }
    for (size_t i = 0; i < r; ++i) {
        m[i] = calloc(c, sizeof(*m[i]));
        if (m[i] == nullptr) {
            libera_per_righe(m, i);
            return nullptr;
        }
    }
    return m;
}

void libera_per_righe(int **m, size_t r) {
    if (m == nullptr) { return; }
    for (size_t i = 0; i < r; ++i) { free(m[i]); }
    free(m);
}

long long somma_riga(const int *riga, size_t c) {
    long long s = 0;
    for (size_t j = 0; j < c; ++j) { s += riga[j]; }
    return s;
}

void ordina_righe_per_somma(int **m, size_t r, size_t c) {
    for (size_t i = 1; i < r; ++i) {
        int *chiave = m[i];
        long long s_chiave = somma_riga(chiave, c);
        size_t j = i;
        while (j > 0 && somma_riga(m[j - 1], c) > s_chiave) {
            m[j] = m[j - 1];
            --j;
        }
        m[j] = chiave;
    }
}
```

La soluzione affianca due rappresentazioni dinamiche della stessa griglia: `matrice_contigua_t`, allocata con una sola `calloc` dopo aver controllato l'assenza di overflow nel prodotto tra righe e colonne tramite `SIZE_MAX`, e `per_righe`, allocata come array di puntatori alle singole righe. In `crea_per_righe`, se un'allocazione intermedia fallisce, vengono liberate solo le righe già create fino all'indice raggiunto prima di rilasciare l'array principale; analogamente `libera_per_righe` libera prima le righe e poi il contenitore esterno per evitare uso dopo la liberazione o perdite di memoria. In `ordina_righe_per_somma`, un ordinamento stabile per inserimento scambia soltanto i puntatori `int *` senza spostare i dati delle righe, preservando l'ordine relativo a parità di somma. Gli errori più frequenti degli studenti sono liberare l'array dei puntatori prima delle righe, usare un ordinamento instabile o copiare gli elementi anziché i puntatori, o dimenticare la pulizia parziale in `crea_per_righe`. Sono ugualmente corrette soluzioni che usino un altro ordinamento stabile.

### 14.3 - Elaboratore di argomenti da riga di comando con strtol, strtod ed errno

```c
#include <ctype.h>
#include <errno.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int parsa_long(const char *s, int base, long *out);
bool parsa_double(const char *s, double *out);
int esegui_comando(int argc, char *argv[]);

int main(int argc, char *argv[]) {
    if (argc > 1) {
        return (esegui_comando(argc, argv) == 0) ? EXIT_SUCCESS : EXIT_FAILURE;
    }
    char riga[512];
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        riga[strcspn(riga, "\r\n")] = '\0';
        char prog[] = "cli";
        char *args[33];
        int n = 0;
        args[n++] = prog;
        char *p = riga;
        while (*p != '\0' && n < 32) {
            while (*p != '\0' && isspace((unsigned char)*p)) { ++p; }
            if (*p == '\0') { break; }
            args[n++] = p;
            while (*p != '\0' && !isspace((unsigned char)*p)) { ++p; }
            if (*p != '\0') { *p++ = '\0'; }
        }
        args[n] = nullptr;
        if (n > 1) {
            esegui_comando(n, args);
        }
    }
    return EXIT_SUCCESS;
}

int parsa_long(const char *s, int base, long *out) {
    if (s == nullptr || *s == '\0' || isspace((unsigned char)*s)) { return 1; }
    char *end = nullptr;
    errno = 0;
    long val = strtol(s, &end, base);
    if (end == s || *end != '\0') { return 1; }
    if (errno == ERANGE) { return 2; }
    *out = val;
    return 0;
}

bool parsa_double(const char *s, double *out) {
    if (s == nullptr || *s == '\0' || isspace((unsigned char)*s)) { return false; }
    char *end = nullptr;
    errno = 0;
    double val = strtod(s, &end);
    if (end == s || *end != '\0' || errno == ERANGE) { return false; }
    if (val != val || fabs(val) == HUGE_VAL) { return false; }
    *out = val;
    return true;
}

int esegui_comando(int argc, char *argv[]) {
    int base = 10;
    double scala = 1.0;
    int validi = 0, scartati = 0;
    long long somma = 0;
    for (int i = 1; i < argc && argv[i] != nullptr; ++i) {
        if (strcmp(argv[i], "--base") == 0) {
            long b = 0;
            if (i + 1 >= argc || parsa_long(argv[i + 1], 10, &b) != 0 ||
                (b != 0 && b != 2 && b != 8 && b != 10 && b != 16)) {
                printf("ERRORE OPZIONE: --base\n");
                return 1;
            }
            base = (int)b;
            ++i;
        } else if (strcmp(argv[i], "--scala") == 0) {
            if (i + 1 >= argc || !parsa_double(argv[i + 1], &scala)) {
                printf("ERRORE OPZIONE: --scala\n");
                return 1;
            }
            ++i;
        } else if (argv[i][0] == '-' && argv[i][1] == '-') {
            printf("ERRORE OPZIONE: %s\n", argv[i]);
            return 1;
        } else {
            long v = 0;
            int err = parsa_long(argv[i], base, &v);
            if (err == 0) {
                somma += v;
                ++validi;
            } else {
                ++scartati;
                printf("SCARTATO: %s (%s)\n", argv[i], (err == 2) ? "overflow" : "formato");
            }
        }
    }
    printf("RISULTATO -> base=%d scala=%.2f validi=%d scartati=%d somma=%lld scalata=%.2f\n",
           base, scala, validi, scartati, somma, (double)somma * scala);
    return 0;
}
```

La soluzione unifica l'esecuzione da riga di comando e la lettura interattiva da `stdin` costruendo, quando `argc` è `1`, un array di puntatori terminato dal valore sentinella `nullptr` compatibile con `esegui_comando`. Le funzioni `parsa_long` e `parsa_double` rifiutano stringhe vuote o con spazi iniziali, azzerano `errno` immediatamente prima di invocare `strtol` o `strtod` e verificano `end` per escludere ingressi privi di cifre o con suffissi residui; infine controllano `ERANGE` (e `HUGE_VAL` o valori non numerici per `double`) per distinguere gli errori di formato dall'overflow. Gli errori tipici degli studenti sono dimenticare di azzerare `errno` prima di ogni conversione (ereditando errori precedenti), accettare stringhe parziali omettendo il controllo del terminatore nullo su `end`, trascurare il controllo dei limiti su `i` per gli argomenti delle opzioni, o dimenticare la sentinella finale. È valida anche una soluzione che usi `isfinite` di `<math.h>` in `parsa_double` o che scarti gli spazi iniziali con regole equivalenti.

### 14.4 - Filtro di segnale con restrict, gestione sicura della sovrapposizione e const a due livelli

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

bool fette_sovrapposte(size_t off_a, size_t off_b, size_t len);
void media_mobile_restrict(double *restrict dst, const double *restrict src, size_t n);
bool applica_filtro(double *buf, size_t cap, size_t off_dst, size_t off_src, size_t len, bool *usato_tmp);
double energia_fette(const double *const *fette, const size_t *lunghezze, size_t k);

int main(void) {
    char riga[512], cmd[16], extra = '\0';
    int cap_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &cap_in, &extra) != 1 || cap_in < 1 || cap_in > 100) {
        fprintf(stderr, "Errore: capacita non valida.\n");
        return EXIT_FAILURE;
    }
    size_t cap = (size_t)cap_in;
    double *buf = calloc(cap, sizeof(*buf));
    if (buf == nullptr) { return EXIT_FAILURE; }
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) {
        free(buf);
        fprintf(stderr, "Errore: campioni mancanti.\n");
        return EXIT_FAILURE;
    }
    const char *p = riga;
    for (size_t i = 0; i < cap; ++i) {
        int letti = 0;
        if (sscanf(p, "%lf%n", &buf[i], &letti) != 1) {
            free(buf);
            fprintf(stderr, "Errore: campione non valido.\n");
            return EXIT_FAILURE;
        }
        p += letti;
    }
    if (sscanf(p, " %c", &extra) == 1) {
        free(buf);
        fprintf(stderr, "Errore: campioni in eccesso.\n");
        return EXIT_FAILURE;
    }
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t dst = 0, src = 0, len = 0;
        bool usato_tmp = false;
        if (strcmp(cmd, "FILTRA") != 0 ||
            sscanf(riga, "FILTRA %zu %zu %zu %c", &dst, &src, &len, &extra) != 3 ||
            !applica_filtro(buf, cap, dst, src, len, &usato_tmp)) {
            free(buf);
            fprintf(stderr, "Errore: comando FILTRA non valido.\n");
            return EXIT_FAILURE;
        }
        printf("FILTRA [%zu..+%zu] -> [%zu..+%zu] (tmp=%s)\n",
               src, len, dst, len, usato_tmp ? "si" : "no");
    }
    printf("Buffer:");
    for (size_t i = 0; i < cap; ++i) { printf(" %.2f", buf[i]); }
    printf("\n");
    size_t meta = cap / 2;
    const double *fette[2] = {buf, buf + meta};
    size_t lun[2] = {meta, cap - meta};
    printf("Energia totale: %.2f\n", energia_fette(fette, lun, 2));
    free(buf);
    return EXIT_SUCCESS;
}

bool fette_sovrapposte(size_t off_a, size_t off_b, size_t len) {
    return (off_a < off_b + len) && (off_b < off_a + len);
}

void media_mobile_restrict(double *restrict dst, const double *restrict src, size_t n) {
    if (n == 1) {
        dst[0] = src[0];
        return;
    }
    dst[0] = (src[0] + src[1]) / 2.0;
    for (size_t i = 1; i + 1 < n; ++i) {
        dst[i] = (src[i - 1] + src[i] + src[i + 1]) / 3.0;
    }
    dst[n - 1] = (src[n - 2] + src[n - 1]) / 2.0;
}

bool applica_filtro(double *buf, size_t cap, size_t off_dst, size_t off_src, size_t len, bool *usato_tmp) {
    if (buf == nullptr || usato_tmp == nullptr || len == 0 || len > cap ||
        off_dst > cap - len || off_src > cap - len) {
        return false;
    }
    if (!fette_sovrapposte(off_dst, off_src, len)) {
        *usato_tmp = false;
        media_mobile_restrict(buf + off_dst, buf + off_src, len);
        return true;
    }
    double *tmp = malloc(len * sizeof(*tmp));
    if (tmp == nullptr) { return false; }
    media_mobile_restrict(tmp, buf + off_src, len);
    for (size_t i = 0; i < len; ++i) {
        buf[off_dst + i] = tmp[i];
    }
    free(tmp);
    *usato_tmp = true;
    return true;
}

double energia_fette(const double *const *fette, const size_t *lunghezze, size_t k) {
    double somma = 0.0;
    for (size_t j = 0; j < k; ++j) {
        for (size_t i = 0; i < lunghezze[j]; ++i) {
            somma += fette[j][i] * fette[j][i];
        }
    }
    return somma;
}
```

La soluzione protegge il contratto del qualificatore `restrict` in `media_mobile_restrict` delegando a `applica_filtro` la verifica dei limiti e il rilevamento di eventuali sovrapposizioni. Controllando `off_dst` e `off_src` rispetto alla differenza tra `cap` e `len` (dopo aver verificato `len` non nullo e non maggiore di `cap`), si evitano overflow aritmetici sugli indici `size_t`. Quando gli intervalli sono disgiunti il filtro scrive direttamente nella destinazione; quando si sovrappongono alloca un buffer temporaneo `tmp`, esegue il filtro su memoria disgiunta, ricopia il risultato e libera `tmp`, evitando comportamento indefinito. In `energia_fette`, il tipo `const double *const *` impedisce la modifica sia dei puntatori sia dei campioni. Gli errori più probabili sono invocare `media_mobile_restrict` su fette sovrapposte senza buffer temporaneo, dimenticare il caso `n` unitario oppure sommare `off_dst` e `len` esponendosi a overflow. È corretta anche una soluzione che usi `memcpy` per ricopiare `tmp`.

### 14.5 - Elenco dinamico terminato da sentinella nullptr con segnalibro per indice immune a realloc

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct elenco {
    char **voci;
    bool ha_evid;
    size_t idx_evid;
} elenco_t;

size_t conta_voci(char *const *voci);
bool aggiungi_voce(elenco_t *e, const char *testo);
bool rimuovi_voce(elenco_t *e, size_t pos);
void libera_elenco(elenco_t *e);

int main(void) {
    elenco_t e = {};
    char riga[128], cmd[16], parola[32], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t idx = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %31s %c", parola, &extra) == 1) {
            if (!aggiungi_voce(&e, parola)) {
                libera_elenco(&e);
                fprintf(stderr, "Errore: memoria esaurita.\n");
                return EXIT_FAILURE;
            }
        } else if (strcmp(cmd, "MARK") == 0 && sscanf(riga, "MARK %zu %c", &idx, &extra) == 1) {
            if (idx < conta_voci(e.voci)) {
                e.ha_evid = true;
                e.idx_evid = idx;
            } else {
                printf("MARK non valido\n");
            }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %zu %c", &idx, &extra) == 1) {
            if (!rimuovi_voce(&e, idx)) {
                printf("DEL non valido\n");
            }
        } else if (strcmp(cmd, "LIST") == 0 && sscanf(riga, "LIST %c", &extra) != 1) {
            size_t n = conta_voci(e.voci);
            if (n == 0) {
                printf("(vuoto)\n");
            } else {
                for (size_t i = 0; e.voci[i] != nullptr; ++i) {
                    printf("[%zu] %s%s\n", i, e.voci[i],
                           (e.ha_evid && e.idx_evid == i) ? " *" : "");
                }
            }
        } else {
            libera_elenco(&e);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    size_t tot = conta_voci(e.voci);
    printf("Totale finale: %zu\n", tot);
    printf("Evidenziata: %s\n", e.ha_evid ? e.voci[e.idx_evid] : "nessuna");
    libera_elenco(&e);
    printf("Puntatore azzerato: %d\n", e.voci == nullptr);
    return EXIT_SUCCESS;
}

size_t conta_voci(char *const *voci) {
    if (voci == nullptr) { return 0; }
    size_t n = 0;
    while (voci[n] != nullptr) { ++n; }
    return n;
}

bool aggiungi_voce(elenco_t *e, const char *testo) {
    if (e == nullptr || testo == nullptr) { return false; }
    size_t n = conta_voci(e->voci);
    char *copia = strdup(testo);
    if (copia == nullptr) { return false; }
    char **tmp = realloc(e->voci, (n + 2) * sizeof(*tmp));
    if (tmp == nullptr) {
        free(copia);
        return false;
    }
    e->voci = tmp;
    e->voci[n] = copia;
    e->voci[n + 1] = nullptr;
    return true;
}

bool rimuovi_voce(elenco_t *e, size_t pos) {
    if (e == nullptr || e->voci == nullptr) { return false; }
    size_t n = conta_voci(e->voci);
    if (pos >= n) { return false; }
    free(e->voci[pos]);
    for (size_t i = pos; i < n; ++i) {
        e->voci[i] = e->voci[i + 1];
    }
    if (e->ha_evid) {
        if (e->idx_evid == pos) {
            e->ha_evid = false;
            e->idx_evid = 0;
        } else if (e->idx_evid > pos) {
            --e->idx_evid;
        }
    }
    return true;
}

void libera_elenco(elenco_t *e) {
    if (e == nullptr) { return; }
    if (e->voci != nullptr) {
        for (size_t i = 0; e->voci[i] != nullptr; ++i) {
            free(e->voci[i]);
        }
        free(e->voci);
        e->voci = nullptr;
    }
    e->ha_evid = false;
    e->idx_evid = 0;
}
```

La soluzione mantiene l'elenco dinamico `voci` privo di un campo lunghezza separato, affidandosi interamente al valore sentinella `nullptr` e usando l'indice `idx_evid` al posto di un puntatore diretto all'elemento evidenziato. In `aggiungi_voce`, il blocco viene riallocato per `n` più due puntatori in modo da riservare sempre lo slot per la sentinella finale, usando un puntatore temporaneo `tmp` e liberando la stringa duplicata se `realloc` fallisce. Poiché `realloc` può spostare l'intero array sullo heap, tracciare l'evidenziazione tramite `idx_evid` anziché con un puntatore previene i puntatori pendenti; in `rimuovi_voce`, lo scorrimento a sinistra include la sentinella e aggiorna coerentemente `ha_evid` e `idx_evid`. `libera_elenco` rilascia ogni stringa, poi `voci`, e azzera i campi. Gli errori tipici sono allocare solo `n` più uno slot dimenticando la sentinella, non aggiornare `idx_evid` nella rimozione, o omettere l'azzeramento di `voci`. Sono valide anche soluzioni che restringano l'array con `realloc` dopo la rimozione.

## Capitolo 15 - Programmazione generica con void *

### 15.1 - Registro eterogeneo di parametri con puntatori generici void * e indirizzamento a byte

```c
#include <ctype.h>
#include <errno.h>
#include <limits.h>
#include <math.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef enum tipo_param : int {
    TIPO_INT = 0, TIPO_DOUBLE = 1, TIPO_BOOL = 2
} tipo_param_t;

typedef struct voce_reg {
    char nome[16];
    tipo_param_t tipo;
    void *ptr;
} voce_reg_t;

const void *elemento_generico(const void *base, size_t idx, size_t dim_elem);
void stampa_parametro(const voce_reg_t *v);
bool aggiorna_parametro(voce_reg_t *v, const char *val_str);
voce_reg_t *cerca_voce(voce_reg_t reg[], size_t n, const char *nome);

int main(void) {
    int contatori[3] = {10, 20, 30};
    double soglie[2] = {1.5, 9.25};
    bool attivo = false;
    voce_reg_t reg[6] = {
        {"c0", TIPO_INT, &contatori[0]}, {"c1", TIPO_INT, &contatori[1]},
        {"c2", TIPO_INT, &contatori[2]}, {"s0", TIPO_DOUBLE, &soglie[0]},
        {"s1", TIPO_DOUBLE, &soglie[1]}, {"attivo", TIPO_BOOL, &attivo}
    };
    bool indirizzi_ok = true;
    for (size_t i = 0; i < 3; ++i) {
        if (elemento_generico(contatori, i, sizeof(int)) != &contatori[i]) { indirizzi_ok = false; }
    }
    for (size_t i = 0; i < 2; ++i) {
        if (elemento_generico(soglie, i, sizeof(double)) != &soglie[i]) { indirizzi_ok = false; }
    }
    char riga[128], cmd[16], nome[32], val[64], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %31s %c", nome, &extra) == 1) {
            voce_reg_t *v = cerca_voce(reg, 6, nome);
            if (v == nullptr) { printf("Parametro sconosciuto: %s\n", nome); }
            else { stampa_parametro(v); }
        } else if (strcmp(cmd, "SET") == 0 && sscanf(riga, "SET %31s %63s %c", nome, val, &extra) == 2) {
            voce_reg_t *v = cerca_voce(reg, 6, nome);
            if (v == nullptr) { printf("Parametro sconosciuto: %s\n", nome); }
            else if (!aggiorna_parametro(v, val)) { printf("Valore non valido per %s\n", nome); }
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    printf("Stato finale:\n");
    for (size_t i = 0; i < 6; ++i) { stampa_parametro(&reg[i]); }
    printf("Verifica indirizzi a byte: %s\n", indirizzi_ok ? "OK" : "ERRORE");
    return EXIT_SUCCESS;
}

const void *elemento_generico(const void *base, size_t idx, size_t dim_elem) {
    const unsigned char *bytes = base;
    return bytes + idx * dim_elem;
}

void stampa_parametro(const voce_reg_t *v) {
    const void *p = v->ptr;
    if (v->tipo == TIPO_INT) {
        const int *pi = p;
        printf("%s (int) = %d\n", v->nome, *pi);
    } else if (v->tipo == TIPO_DOUBLE) {
        const double *pd = p;
        printf("%s (double) = %.2f\n", v->nome, *pd);
    } else {
        const bool *pb = p;
        printf("%s (bool) = %s\n", v->nome, *pb ? "true" : "false");
    }
}

bool aggiorna_parametro(voce_reg_t *v, const char *val_str) {
    if (v == nullptr || val_str == nullptr || *val_str == '\0' || isspace((unsigned char)*val_str)) {
        return false;
    }
    char *end = nullptr;
    errno = 0;
    if (v->tipo == TIPO_INT) {
        long x = strtol(val_str, &end, 10);
        if (end == val_str || *end != '\0' || errno == ERANGE || x < INT_MIN || x > INT_MAX) {
            return false;
        }
        int *pi = v->ptr;
        *pi = (int)x;
        return true;
    }
    if (v->tipo == TIPO_DOUBLE) {
        double d = strtod(val_str, &end);
        if (end == val_str || *end != '\0' || errno == ERANGE || d != d || fabs(d) == HUGE_VAL) {
            return false;
        }
        double *pd = v->ptr;
        *pd = d;
        return true;
    }
    if (strcmp(val_str, "0") == 0 || strcmp(val_str, "1") == 0) {
        bool *pb = v->ptr;
        *pb = (val_str[0] == '1');
        return true;
    }
    return false;
}

voce_reg_t *cerca_voce(voce_reg_t reg[], size_t n, const char *nome) {
    for (size_t i = 0; i < n; ++i) {
        if (strcmp(reg[i].nome, nome) == 0) { return &reg[i]; }
    }
    return nullptr;
}
```

La soluzione usa `voce_reg_t` per associare un nome e un'etichetta di tipo a un puntatore generico `ptr` che indirizza variabili preesistenti di tipi differenti. In `elemento_generico`, la conversione di `base` a `const unsigned char *` permette di calcolare lo spiazzamento in byte in modo portabile, evitando l'aritmetica dei puntatori su `void *` vietata dallo standard. In `stampa_parametro` e `aggiorna_parametro`, la riconversione di `ptr` al tipo esatto originale avviene solo dopo aver controllato `tipo`, mentre la validazione dell'ingresso con `strtol` e `strtod` esclude spazi iniziali, suffissi residui ed overflow. Gli errori più frequenti degli studenti sono applicare direttamente l'aritmetica o la dereferenziazione su `void *`, riconvertire `ptr` al tipo sbagliato provocando comportamento indefinito, o accettare interi fuori dall'intervallo di `int` o booleani diversi da zero e uno. È corretta anche una soluzione che usi uno `switch` su `tipo` invece di selezioni annidate.

### 15.2 - Editor di buffer binario con memcpy, memmove, memset, memcmp e memchr

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t CAP_BUF = 64;

typedef struct buf_bin {
    uint8_t dati[CAP_BUF];
    size_t len;
} buf_bin_t;

bool buf_inserisci(buf_bin_t *b, size_t pos, const uint8_t *src, size_t n);
bool buf_rimuovi(buf_bin_t *b, size_t pos, size_t n);
bool buf_riempi(buf_bin_t *b, size_t pos, size_t n, uint8_t val);
ptrdiff_t buf_trova_byte(const buf_bin_t *b, size_t da, uint8_t val);
int buf_confronta(const buf_bin_t *b, size_t p1, size_t p2, size_t n, bool *ok);

int main(void) {
    buf_bin_t b = {};
    char riga[256], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "INS") == 0) {
            size_t pos = 0, k = 0;
            int letti = 0;
            if (sscanf(riga, "INS %zu %zu%n", &pos, &k, &letti) != 2 || k > 16) {
                fprintf(stderr, "Errore: comando INS non valido.\n");
                return EXIT_FAILURE;
            }
            uint8_t tmp[16] = {};
            const char *p = riga + letti;
            for (size_t i = 0; i < k; ++i) {
                unsigned int v = 0;
                int step = 0;
                if (sscanf(p, "%u%n", &v, &step) != 1 || v > UINT8_MAX) {
                    fprintf(stderr, "Errore: byte INS non valido.\n");
                    return EXIT_FAILURE;
                }
                tmp[i] = (uint8_t)v;
                p += step;
            }
            if (sscanf(p, " %c", &extra) == 1) { return EXIT_FAILURE; }
            if (buf_inserisci(&b, pos, tmp, k)) { printf("INS ok (len=%zu)\n", b.len); }
            else { printf("INS rifiutato\n"); }
        } else if (strcmp(cmd, "DEL") == 0) {
            size_t pos = 0, n = 0;
            if (sscanf(riga, "DEL %zu %zu %c", &pos, &n, &extra) != 2) { return EXIT_FAILURE; }
            if (buf_rimuovi(&b, pos, n)) { printf("DEL ok (len=%zu)\n", b.len); }
            else { printf("DEL rifiutato\n"); }
        } else if (strcmp(cmd, "FILL") == 0) {
            size_t pos = 0, n = 0;
            unsigned int val = 0;
            if (sscanf(riga, "FILL %zu %zu %u %c", &pos, &n, &val, &extra) != 3 || val > UINT8_MAX) {
                return EXIT_FAILURE;
            }
            if (buf_riempi(&b, pos, n, (uint8_t)val)) { printf("FILL ok\n"); }
            else { printf("FILL rifiutato\n"); }
        } else if (strcmp(cmd, "FIND") == 0) {
            size_t da = 0;
            unsigned int val = 0;
            if (sscanf(riga, "FIND %zu %u %c", &da, &val, &extra) != 2 || val > UINT8_MAX) {
                return EXIT_FAILURE;
            }
            printf("FIND -> %td\n", buf_trova_byte(&b, da, (uint8_t)val));
        } else if (strcmp(cmd, "CMP") == 0) {
            size_t p1 = 0, p2 = 0, n = 0;
            bool ok = false;
            if (sscanf(riga, "CMP %zu %zu %zu %c", &p1, &p2, &n, &extra) != 3) { return EXIT_FAILURE; }
            int r = buf_confronta(&b, p1, p2, n, &ok);
            if (ok) { printf("CMP -> %d\n", r); }
            else { printf("CMP rifiutato\n"); }
        } else if (strcmp(cmd, "DUMP") == 0 && sscanf(riga, "DUMP %c", &extra) != 1) {
            printf("DUMP (%zu):", b.len);
            if (b.len == 0) { printf(" (vuoto)\n"); }
            else {
                for (size_t i = 0; i < b.len; ++i) { printf(" %02" PRIx8, b.dati[i]); }
                printf("\n");
            }
        } else {
            fprintf(stderr, "Errore: comando sconosciuto.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}

bool buf_inserisci(buf_bin_t *b, size_t pos, const uint8_t *src, size_t n) {
    if (b == nullptr || pos > b->len || n > CAP_BUF - b->len) { return false; }
    if (n > 0) {
        if (pos < b->len) {
            memmove(b->dati + pos + n, b->dati + pos, b->len - pos);
        }
        memcpy(b->dati + pos, src, n);
        b->len += n;
    }
    return true;
}

bool buf_rimuovi(buf_bin_t *b, size_t pos, size_t n) {
    if (b == nullptr || pos > b->len || n > b->len - pos) { return false; }
    if (n > 0) {
        if (pos + n < b->len) {
            memmove(b->dati + pos, b->dati + pos + n, b->len - (pos + n));
        }
        b->len -= n;
    }
    return true;
}

bool buf_riempi(buf_bin_t *b, size_t pos, size_t n, uint8_t val) {
    if (b == nullptr || pos > b->len || n > b->len - pos) { return false; }
    if (n > 0) { memset(b->dati + pos, val, n); }
    return true;
}

ptrdiff_t buf_trova_byte(const buf_bin_t *b, size_t da, uint8_t val) {
    if (b == nullptr || da >= b->len) { return -1; }
    const void *trovato = memchr(b->dati + da, val, b->len - da);
    if (trovato == nullptr) { return -1; }
    return (const uint8_t *)trovato - b->dati;
}

int buf_confronta(const buf_bin_t *b, size_t p1, size_t p2, size_t n, bool *ok) {
    if (b == nullptr || ok == nullptr || n > b->len || p1 > b->len - n || p2 > b->len - n) {
        if (ok != nullptr) { *ok = false; }
        return 0;
    }
    *ok = true;
    if (n == 0) { return 0; }
    int r = memcmp(b->dati + p1, b->dati + p2, n);
    return (r < 0) ? -1 : (r > 0 ? 1 : 0);
}
```

La soluzione manipola un buffer binario di `uint8_t` capace di contenere byte nulli senza ambiguità, scegliendo ogni funzione di memoria in base alla possibile sovrapposizione. Negli inserimenti e nelle rimozioni intermedie, lo spostamento della coda avviene dentro lo stesso array `dati` e richiede quindi `memmove`, mentre la copia dei nuovi byte da `src` usa `memcpy` su aree disgiunte; tutte le chiamate sono protette dal controllo su `n` positivo, conforme alla regola C23 che vieta puntatori nulli anche con lunghezza zero. `buf_trova_byte` sfrutta la `memchr` di C23 che preserva `const`, e `buf_confronta` normalizza il segno restituito da `memcmp`. Gli errori tipici degli studenti sono usare `memcpy` su zone sovrapposte, sommare `pos` e `n` rischiando overflow nei controlli dei limiti, o usare funzioni per stringhe come `strchr` che si fermano al primo byte zero. È valida anche una soluzione che normalizzi l'esito di `memcmp` con istruzioni condizionali.

### 15.3 - Vettore dinamico generico vettore_gen_t riutilizzato per int64_t e struct misura_t

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct vettore_gen {
    void *dati;
    size_t dim_elem;
    size_t len;
    size_t cap;
} vettore_gen_t;

typedef struct misura {
    int id;
    double valore;
} misura_t;

void vg_init(vettore_gen_t *v, size_t dim_elem);
void vg_free(vettore_gen_t *v);
bool vg_riserva(vettore_gen_t *v, size_t nuova_cap);
bool vg_inserisci(vettore_gen_t *v, size_t pos, const void *elem);
bool vg_rimuovi(vettore_gen_t *v, size_t pos, void *out);
const void *vg_leggi(const vettore_gen_t *v, size_t pos);
bool vg_scambia(vettore_gen_t *v, size_t i, size_t j);

int main(void) {
    vettore_gen_t v_num, v_mis;
    vg_init(&v_num, sizeof(int64_t));
    vg_init(&v_mis, sizeof(misura_t));
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t pos = 0, i = 0, j = 0;
        long long v64 = 0;
        int id = 0;
        double val = 0.0;
        if (strcmp(cmd, "NUM_INS") == 0 && sscanf(riga, "NUM_INS %zu %lld %c", &pos, &v64, &extra) == 2) {
            int64_t x = (int64_t)v64;
            if (!vg_inserisci(&v_num, pos, &x)) { printf("ERR\n"); }
        } else if (strcmp(cmd, "NUM_DEL") == 0 && sscanf(riga, "NUM_DEL %zu %c", &pos, &extra) == 1) {
            int64_t rim = 0;
            if (vg_rimuovi(&v_num, pos, &rim)) { printf("DEL_NUM: %" PRId64 "\n", rim); }
            else { printf("ERR\n"); }
        } else if (strcmp(cmd, "NUM_SWAP") == 0 && sscanf(riga, "NUM_SWAP %zu %zu %c", &i, &j, &extra) == 2) {
            if (!vg_scambia(&v_num, i, j)) { printf("ERR\n"); }
        } else if (strcmp(cmd, "MIS_INS") == 0 && sscanf(riga, "MIS_INS %zu %d %lf %c", &pos, &id, &val, &extra) == 3) {
            misura_t m = {.id = id, .valore = val};
            if (!vg_inserisci(&v_mis, pos, &m)) { printf("ERR\n"); }
        } else if (strcmp(cmd, "MIS_DEL") == 0 && sscanf(riga, "MIS_DEL %zu %c", &pos, &extra) == 1) {
            misura_t rim = {};
            if (vg_rimuovi(&v_mis, pos, &rim)) { printf("DEL_MIS: #%d=%.2f\n", rim.id, rim.valore); }
            else { printf("ERR\n"); }
        } else if (strcmp(cmd, "MIS_SWAP") == 0 && sscanf(riga, "MIS_SWAP %zu %zu %c", &i, &j, &extra) == 2) {
            if (!vg_scambia(&v_mis, i, j)) { printf("ERR\n"); }
        } else {
            vg_free(&v_num); vg_free(&v_mis);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    printf("NUM (len=%zu, cap=%zu):", v_num.len, v_num.cap);
    if (v_num.len == 0) { printf(" (vuoto)\n"); }
    else {
        for (size_t k = 0; k < v_num.len; ++k) {
            const int64_t *p = vg_leggi(&v_num, k);
            printf(" %" PRId64, *p);
        }
        printf("\n");
    }
    printf("MIS (len=%zu, cap=%zu):", v_mis.len, v_mis.cap);
    if (v_mis.len == 0) { printf(" (vuoto)\n"); }
    else {
        for (size_t k = 0; k < v_mis.len; ++k) {
            const misura_t *m = vg_leggi(&v_mis, k);
            printf(" #%d=%.2f", m->id, m->valore);
        }
        printf("\n");
    }
    vg_free(&v_num);
    vg_free(&v_mis);
    return EXIT_SUCCESS;
}

void vg_init(vettore_gen_t *v, size_t dim_elem) {
    *v = (vettore_gen_t){.dati = nullptr, .dim_elem = dim_elem, .len = 0, .cap = 0};
}

void vg_free(vettore_gen_t *v) {
    if (v != nullptr) { free(v->dati); v->dati = nullptr; v->len = 0; v->cap = 0; }
}

bool vg_riserva(vettore_gen_t *v, size_t nuova_cap) {
    if (v == nullptr || v->dim_elem == 0 || nuova_cap <= v->cap) { return nuova_cap <= v->cap; }
    if (nuova_cap > SIZE_MAX / v->dim_elem) { return false; }
    void *tmp = realloc(v->dati, nuova_cap * v->dim_elem);
    if (tmp == nullptr) { return false; }
    v->dati = tmp;
    v->cap = nuova_cap;
    return true;
}

bool vg_inserisci(vettore_gen_t *v, size_t pos, const void *elem) {
    if (v == nullptr || elem == nullptr || pos > v->len) { return false; }
    if (v->len == v->cap) {
        size_t ncap = (v->cap == 0) ? 2 : (v->cap * 2);
        if (!vg_riserva(v, ncap)) { return false; }
    }
    unsigned char *base = v->dati;
    if (pos < v->len) {
        memmove(base + (pos + 1) * v->dim_elem, base + pos * v->dim_elem, (v->len - pos) * v->dim_elem);
    }
    memcpy(base + pos * v->dim_elem, elem, v->dim_elem);
    ++v->len;
    return true;
}

bool vg_rimuovi(vettore_gen_t *v, size_t pos, void *out) {
    if (v == nullptr || pos >= v->len) { return false; }
    unsigned char *base = v->dati;
    if (out != nullptr) { memcpy(out, base + pos * v->dim_elem, v->dim_elem); }
    if (pos + 1 < v->len) {
        memmove(base + pos * v->dim_elem, base + (pos + 1) * v->dim_elem, (v->len - pos - 1) * v->dim_elem);
    }
    --v->len;
    return true;
}

const void *vg_leggi(const vettore_gen_t *v, size_t pos) {
    if (v == nullptr || pos >= v->len) { return nullptr; }
    const unsigned char *base = v->dati;
    return base + pos * v->dim_elem;
}

bool vg_scambia(vettore_gen_t *v, size_t i, size_t j) {
    if (v == nullptr || i >= v->len || j >= v->len) { return false; }
    if (i == j) { return true; }
    void *tmp = malloc(v->dim_elem);
    if (tmp == nullptr) { return false; }
    unsigned char *base = v->dati;
    memcpy(tmp, base + i * v->dim_elem, v->dim_elem);
    memcpy(base + i * v->dim_elem, base + j * v->dim_elem, v->dim_elem);
    memcpy(base + j * v->dim_elem, tmp, v->dim_elem);
    free(tmp);
    return true;
}
```

La soluzione implementa un contenitore generico riutilizzabile sia per `int64_t` sia per `misura_t`, separando la gestione della memoria dal tipo concreto degli elementi tramite `dim_elem`. In `vg_riserva`, il controllo di overflow con `SIZE_MAX` prima di moltiplicare capacità e dimensione elemento, unito al puntatore temporaneo `tmp` in `realloc`, impedisce allocazioni errate o perdite di memoria. Tutte le operazioni calcolano l'indirizzo dell'elemento convertendo `dati` a `unsigned char *` e spostano i byte con `memmove` nelle traslazioni sovrapposte e `memcpy` nelle copie disgiunte; `vg_scambia` alloca sullo heap un buffer temporaneo di `dim_elem` byte, garantendo l'indipendenza dal tipo. Gli errori più probabili sono l'aritmetica su `void *`, l'uso di `memcpy` negli scorrimenti, la mancata liberazione di `tmp` in `vg_scambia` o la dereferenziazione del puntatore restituito da `vg_leggi` senza riconvertirlo. È valida anche una soluzione che usi un'area temporanea nello stack se di taglia adeguata o liberi in caso di riduzione.

### 15.4 - Dispatch a tempo di compilazione e riconoscimento dei tipi con _Generic e nullptr_t

```c
#include <inttypes.h>
#include <math.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

double norma_i32(int32_t x) { return fabs((double)x); }
double norma_u32(uint32_t x) { return (double)x; }
double norma_dbl(double x) { return fabs(x); }
double norma_str(const char *s) { return (s == nullptr) ? 0.0 : (double)strlen(s); }
double norma_null(nullptr_t p) { (void)p; return 0.0; }
int32_t incrementa_cont(int *c, int32_t x) { ++(*c); return x; }

int main(void) {
    char riga[256], testo[32], extra = '\0';
    long long a_in = 0;
    unsigned long long b_in = 0;
    double c = 0.0;
    int flag_null = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%lld %llu %lf %31s %d %c", &a_in, &b_in, &c, testo, &flag_null, &extra) != 5 ||
        a_in < INT32_MIN || a_in > INT32_MAX || b_in > UINT32_MAX || (flag_null != 0 && flag_null != 1)) {
        fprintf(stderr, "Errore: input non valido.\n");
        return EXIT_FAILURE;
    }
    int32_t a = (int32_t)a_in;
    uint32_t b = (uint32_t)b_in;
    char *p_mut = (flag_null == 1) ? nullptr : testo;
    const char *p_const = "costante";
    nullptr_t np = nullptr;

    const char *t_a = _Generic(a, int32_t: "int32_t", uint32_t: "uint32_t", double: "double",
                               char *: "char *", const char *: "const char *", nullptr_t: "nullptr_t", default: "altro");
    const char *t_b = _Generic(b, int32_t: "int32_t", uint32_t: "uint32_t", double: "double",
                               char *: "char *", const char *: "const char *", nullptr_t: "nullptr_t", default: "altro");
    const char *t_c = _Generic(c, int32_t: "int32_t", uint32_t: "uint32_t", double: "double",
                               char *: "char *", const char *: "const char *", nullptr_t: "nullptr_t", default: "altro");
    const char *t_pm = _Generic(p_mut, int32_t: "int32_t", uint32_t: "uint32_t", double: "double",
                                char *: "char *", const char *: "const char *", nullptr_t: "nullptr_t", default: "altro");
    const char *t_pc = _Generic(p_const, int32_t: "int32_t", uint32_t: "uint32_t", double: "double",
                                char *: "char *", const char *: "const char *", nullptr_t: "nullptr_t", default: "altro");
    const char *t_np = _Generic(np, int32_t: "int32_t", uint32_t: "uint32_t", double: "double",
                                char *: "char *", const char *: "const char *", nullptr_t: "nullptr_t", default: "altro");

    double n_a = _Generic(a, int32_t: norma_i32, uint32_t: norma_u32, double: norma_dbl, char *: norma_str, const char *: norma_str, nullptr_t: norma_null)(a);
    double n_b = _Generic(b, int32_t: norma_i32, uint32_t: norma_u32, double: norma_dbl, char *: norma_str, const char *: norma_str, nullptr_t: norma_null)(b);
    double n_c = _Generic(c, int32_t: norma_i32, uint32_t: norma_u32, double: norma_dbl, char *: norma_str, const char *: norma_str, nullptr_t: norma_null)(c);
    double n_pm = _Generic(p_mut, int32_t: norma_i32, uint32_t: norma_u32, double: norma_dbl, char *: norma_str, const char *: norma_str, nullptr_t: norma_null)(p_mut);
    double n_pc = _Generic(p_const, int32_t: norma_i32, uint32_t: norma_u32, double: norma_dbl, char *: norma_str, const char *: norma_str, nullptr_t: norma_null)(p_const);
    double n_np = _Generic(np, int32_t: norma_i32, uint32_t: norma_u32, double: norma_dbl, char *: norma_str, const char *: norma_str, nullptr_t: norma_null)(np);

    int chiamate = 0;
    const char *t_check = _Generic(incrementa_cont(&chiamate, a), int32_t: "int32_t", default: "altro");

    printf("a: tipo=%s norma=%.2f\n", t_a, n_a);
    printf("b: tipo=%s norma=%.2f\n", t_b, n_b);
    printf("c: tipo=%s norma=%.2f\n", t_c, n_c);
    printf("p_mut: tipo=%s norma=%.2f\n", t_pm, n_pm);
    printf("p_const: tipo=%s norma=%.2f\n", t_pc, n_pc);
    printf("np: tipo=%s norma=%.2f\n", t_np, n_np);
    printf("Effetti collaterali in _Generic: chiamate=%d (tipo=%s)\n", chiamate, t_check);
    printf("Somma norme: %.2f\n", n_a + n_b + n_c + n_pm + n_pc + n_np);
    return EXIT_SUCCESS;
}
```

La soluzione dimostra la selezione statica tramite `_Generic` applicata sia per ricavare il nome del tipo come stringa sia per scegliere a tempo di compilazione la funzione di norma adeguata. Separare la selezione del nome della funzione dentro `_Generic` dal passaggio dell'argomento all'esterno evita errori di tipo nei rami non scelti, poiché il compilatore verifica sintatticamente tutte le associazioni. L'esercizio evidenzia tre proprietà chiave: `char *` e `const char *` restano tipi distinti per la qualificazione del tipo puntato, il tipo C23 `nullptr_t` di `<stddef.h>` permette di gestire `nullptr` in un ramo dedicato, e l'espressione di controllo con `incrementa_cont` non viene eseguita lasciando `chiamate` a zero. Gli errori tipici degli studenti sono invocare le funzioni dentro i singoli rami di `_Generic` con argomenti incompatibili, confondere `nullptr_t` con `void *`, o aspettarsi che `chiamate` venga incrementato. È valida anche una soluzione che usi `default` in modo coerente con i tipi previsti.

### 15.5 - Verificatore di pacchetti C23 con static_assert, typeof, typeof_unqual e auto

```c
#include <inttypes.h>
#include <limits.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

typedef enum stato_pkt : uint8_t {
    PKT_OK = 0,
    PKT_ATTESA = 1,
    PKT_ERRORE = 2,
    PKT_CONTEGGIO = 3
} stato_pkt_t;

static const char *const NOMI_STATO[] = {"OK", "ATTESA", "ERRORE"};

typedef struct pacchetto {
    uint64_t timestamp;
    uint32_t id;
    uint16_t lunghezza;
    uint8_t stato;
    uint8_t flag;
} pacchetto_t;

static_assert(CHAR_BIT == 8, "Richiesti byte da 8 bit");
static_assert(sizeof(pacchetto_t) == 16, "Layout pacchetto_t deve essere di 16 byte");
static_assert(alignof(pacchetto_t) >= alignof(uint64_t));
static_assert(offsetof(pacchetto_t, id) == 8 && offsetof(pacchetto_t, flag) == 15);
static_assert(sizeof(NOMI_STATO) / sizeof(NOMI_STATO[0]) == PKT_CONTEGGIO,
              "NOMI_STATO non allineato a stato_pkt_t");

void scambia_pacchetti(pacchetto_t *a, pacchetto_t *b);
uint64_t peso_pacchetto(const pacchetto_t *p, const uint64_t fattore);

int main(void) {
    char riga[256], extra = '\0';
    int n_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n_in, &extra) != 1 || n_in < 1 || n_in > 32) {
        fprintf(stderr, "Errore: numero pacchetti non valido.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    pacchetto_t *elenco = calloc(n, sizeof(*elenco));
    if (elenco == nullptr) { return EXIT_FAILURE; }
    for (size_t i = 0; i < n; ++i) {
        unsigned long long ts = 0;
        unsigned int id = 0, len = 0, st = 0, fl = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%llu %u %u %u %u %c", &ts, &id, &len, &st, &fl, &extra) != 5 ||
            len > UINT16_MAX || st >= PKT_CONTEGGIO || fl > UINT8_MAX) {
            free(elenco);
            fprintf(stderr, "Errore: dati pacchetto non validi.\n");
            return EXIT_FAILURE;
        }
        elenco[i] = (pacchetto_t){
            .timestamp = (uint64_t)ts, .id = (uint32_t)id,
            .lunghezza = (uint16_t)len, .stato = (uint8_t)st, .flag = (uint8_t)fl
        };
    }
    for (size_t i = 0; i < n; ++i) {
        for (size_t j = i + 1; j < n; ++j) {
            if (elenco[j].timestamp < elenco[i].timestamp ||
                (elenco[j].timestamp == elenco[i].timestamp && elenco[j].id < elenco[i].id)) {
                scambia_pacchetti(&elenco[i], &elenco[j]);
            }
        }
    }
    auto somma_len = (uint64_t)0;
    auto somma_pond = (uint64_t)0;
    const char *tipo_acc = _Generic(somma_len, uint64_t: "uint64_t", default: "altro");
    printf("Verifiche static_assert: superate (sizeof=%zu)\n", sizeof(pacchetto_t));
    printf("Tipo somma_len (auto): %s\n", tipo_acc);
    for (size_t i = 0; i < n; ++i) {
        auto pond = peso_pacchetto(&elenco[i], 2U);
        somma_len += elenco[i].lunghezza;
        somma_pond += pond;
        printf("#%" PRIu32 " ts=%" PRIu64 " len=%" PRIu16 " stato=%s flag=%" PRIu8 " pond=%" PRIu64 "\n",
               elenco[i].id, elenco[i].timestamp, elenco[i].lunghezza,
               NOMI_STATO[elenco[i].stato], elenco[i].flag, pond);
    }
    printf("Totale lunghezza: %" PRIu64 ", totale ponderato: %" PRIu64 "\n", somma_len, somma_pond);
    free(elenco);
    return EXIT_SUCCESS;
}

void scambia_pacchetti(pacchetto_t *a, pacchetto_t *b) {
    typeof(*a) tmp = *a;
    *a = *b;
    *b = tmp;
}

uint64_t peso_pacchetto(const pacchetto_t *p, const uint64_t fattore) {
    typeof_unqual(fattore) molt = fattore;
    if (p->flag != 0U) {
        ++molt;
    }
    auto ris = (uint64_t)p->lunghezza * molt;
    return ris;
}
```

La soluzione combina le asserzioni statiche (`static_assert` in forma C23 a uno e due argomenti) con `typeof`, `typeof_unqual` e `auto`. Le cinque asserzioni verificano a costo zero prima della generazione dell'eseguibile l'architettura a byte da 8 bit, l'esatto layout in memoria di `pacchetto_t` (`sizeof`, `alignof`, `offsetof`) e l'allineamento tra `NOMI_STATO` e l'enumerazione. In `scambia_pacchetti`, `typeof` deduce automaticamente il tipo puntato per `tmp`, mentre in `peso_pacchetto` è indispensabile `typeof_unqual` per rimuovere il qualificatore `const` di `fattore` e consentire l'incremento di `molt`. L'inferenza statica con `auto` su `somma_len` e `somma_pond` richiede un inizializzatore di tipo `uint64_t`, verificato poi con `_Generic`. Gli errori più comuni sono usare `typeof` al posto di `typeof_unqual` (errore di compilazione nella modifica di `molt`), inizializzare `auto` con un intero letterale semplice ottenendo `int`, o dimenticare di liberare `elenco`. È valida anche una soluzione che usi un ordinamento diverso purché rispetti entrambi i criteri.

## Capitolo 16 - Puntatori a funzione

### 16.1 - Pipeline configurabile di filtri numerici con puntatori a funzione

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_STADI = 16;
constexpr size_t MAX_DATI = 32;

typedef double (*trasforma_fn)(double);

typedef struct stadio {
    char nome[24];
    trasforma_fn fn;
} stadio_t;

double raddoppia(double x) { return 2.0 * x; }
double dimezza(double x) { return 0.5 * x; }
double opposto(double x) { return (x == 0.0) ? 0.0 : -x; }
double satura(double x) {
    if (x < -1.0) { return -1.0; }
    if (x > 1.0) { return 1.0; }
    return x;
}

trasforma_fn risolvi_filtro(const char *nome) {
    if (nome == nullptr) { return nullptr; }
    if (strcmp(nome, "raddoppia") == 0) { return raddoppia; }
    if (strcmp(nome, "dimezza") == 0) { return dimezza; }
    if (strcmp(nome, "opposto") == 0) { return opposto; }
    if (strcmp(nome, "satura") == 0) { return satura; }
    return nullptr;
}

bool applica_pipeline(const stadio_t *stadi, size_t num_stadi, double *valori, size_t n) {
    if ((num_stadi > 0 && stadi == nullptr) || (n > 0 && valori == nullptr)) { return false; }
    for (size_t i = 0; i < num_stadi; ++i) {
        if (stadi[i].fn == nullptr) { return false; }
    }
    for (size_t j = 0; j < n; ++j) {
        for (size_t i = 0; i < num_stadi; ++i) {
            valori[j] = stadi[i].fn(valori[j]);
        }
    }
    return true;
}

int main(void) {
    char riga[512], extra = '\0';
    int k_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &k_in, &extra) != 1 || k_in < 0 || (size_t)k_in > MAX_STADI) {
        fprintf(stderr, "Errore: numero di stadi non valido.\n");
        return EXIT_FAILURE;
    }
    stadio_t stadi[MAX_STADI] = {};
    size_t num_stadi = 0;
    for (int i = 0; i < k_in; ++i) {
        char nome[24];
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%23s %c", nome, &extra) != 1) {
            fprintf(stderr, "Errore: nome filtro mancante.\n");
            return EXIT_FAILURE;
        }
        trasforma_fn fn = risolvi_filtro(nome);
        if (fn == nullptr) {
            printf("Filtro sconosciuto: %s\n", nome);
        } else {
            snprintf(stadi[num_stadi].nome, sizeof(stadi[num_stadi].nome), "%s", nome);
            stadi[num_stadi].fn = fn;
            ++num_stadi;
        }
    }
    int n_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n_in, &extra) != 1 || n_in < 0 || (size_t)n_in > MAX_DATI) {
        fprintf(stderr, "Errore: numero di dati non valido.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    double orig[MAX_DATI] = {}, ris[MAX_DATI] = {};
    if (n > 0) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) {
            fprintf(stderr, "Errore: riga dei dati mancante.\n");
            return EXIT_FAILURE;
        }
        const char *p = riga;
        for (size_t j = 0; j < n; ++j) {
            int letti = 0;
            if (sscanf(p, "%lf%n", &orig[j], &letti) != 1) {
                fprintf(stderr, "Errore: valore numerico non valido.\n");
                return EXIT_FAILURE;
            }
            ris[j] = orig[j];
            p += letti;
        }
        if (sscanf(p, " %c", &extra) == 1) {
            fprintf(stderr, "Errore: dati in eccesso.\n");
            return EXIT_FAILURE;
        }
    }
    if (!applica_pipeline(stadi, num_stadi, ris, n)) {
        fprintf(stderr, "Errore: pipeline non valida.\n");
        return EXIT_FAILURE;
    }
    printf("Pipeline (%zu stadi): ", num_stadi);
    if (num_stadi == 0) {
        printf("(vuota)\n");
    } else {
        for (size_t i = 0; i < num_stadi; ++i) {
            printf("%s%s", (i > 0) ? " -> " : "", stadi[i].nome);
        }
        printf("\n");
    }
    if (n == 0) {
        printf("Nessun dato.\n");
    } else {
        for (size_t j = 0; j < n; ++j) {
            printf("val[%zu]: %.2f -> %.2f\n", j, orig[j], ris[j]);
        }
    }
    return EXIT_SUCCESS;
}
```

La soluzione utilizza l'alias `trasforma_fn` per rappresentare puntatori a funzione con firma uniforme, memorizzati insieme al nome simbolico nella struttura `stadio_t`. La funzione `risolvi_filtro` restituisce l'indirizzo della funzione richiesta oppure `nullptr` se il nome è sconosciuto, permettendo a `main` di scartare i filtri inesistenti senza interrompere l'esecuzione. In `applica_pipeline`, tutti i puntatori a funzione dell'array `stadi` vengono controllati contro `nullptr` prima di modificare `valori`, evitando trasformazioni parziali e comportamento indefinito; inoltre `opposto` gestisce esplicitamente lo zero per non stampare uno zero negativo. Gli errori tipici degli studenti sono omettere le parentesi nella definizione di `trasforma_fn`, invocare direttamente il valore restituito da `risolvi_filtro` senza controllare `nullptr`, o sovrascrivere l'array `orig` impedendo la stampa del confronto. Sono ugualmente valide soluzioni che risolvano i nomi tramite una tabella di strutture anziché con selezioni in cascata.

### 16.2 - Motore generico di filtraggio e riduzione con callback e contesto ctx

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_ELEM = 32;

typedef bool (*predicato_fn)(const void *elem, const void *ctx);
typedef void (*accumula_fn)(void *acc, const void *elem, const void *ctx);

typedef struct intervallo { int32_t min; int32_t max; } intervallo_t;
typedef struct stat_int { int64_t somma; int32_t max; bool presente; } stat_int_t;
typedef struct esame { char codice[16]; int voto; int crediti; } esame_t;
typedef struct stat_esami { int64_t somma_pesata; int64_t tot_crediti; } stat_esami_t;

size_t filtra_generico(const void *src, size_t n, size_t dim_elem, void *dst,
                       predicato_fn pred, const void *ctx) {
    if (pred == nullptr || dim_elem == 0 || n == 0 || src == nullptr || dst == nullptr) {
        return 0;
    }
    const unsigned char *s = src;
    unsigned char *d = dst;
    size_t scritti = 0;
    for (size_t i = 0; i < n; ++i) {
        const void *e = s + i * dim_elem;
        if (pred(e, ctx)) {
            memcpy(d + scritti * dim_elem, e, dim_elem);
            ++scritti;
        }
    }
    return scritti;
}

bool riduci_generico(const void *src, size_t n, size_t dim_elem, void *acc,
                     accumula_fn fn, const void *ctx) {
    if (acc == nullptr || fn == nullptr || dim_elem == 0 || (n > 0 && src == nullptr)) {
        return false;
    }
    const unsigned char *s = src;
    for (size_t i = 0; i < n; ++i) {
        fn(acc, s + i * dim_elem, ctx);
    }
    return true;
}

bool pred_in_intervallo(const void *elem, const void *ctx) {
    const int32_t *val = elem;
    const intervallo_t *iv = ctx;
    return *val >= iv->min && *val <= iv->max;
}

void acc_stat_int(void *acc, const void *elem, const void *ctx) {
    (void)ctx;
    stat_int_t *st = acc;
    const int32_t *val = elem;
    st->somma += *val;
    if (!st->presente || *val > st->max) {
        st->max = *val;
        st->presente = true;
    }
}

bool pred_voto_almeno(const void *elem, const void *ctx) {
    const esame_t *es = elem;
    const int *soglia = ctx;
    return es->voto >= *soglia;
}

void acc_stat_esami(void *acc, const void *elem, const void *ctx) {
    (void)ctx;
    stat_esami_t *st = acc;
    const esame_t *es = elem;
    st->somma_pesata += (int64_t)es->voto * (int64_t)es->crediti;
    st->tot_crediti += (int64_t)es->crediti;
}

int main(void) {
    char riga[512], extra = '\0';
    int n_int_in = 0;
    long long min_in = 0, max_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %lld %lld %c", &n_int_in, &min_in, &max_in, &extra) != 3 ||
        n_int_in < 0 || (size_t)n_int_in > MAX_ELEM ||
        min_in < INT32_MIN || max_in > INT32_MAX || min_in > max_in) {
        fprintf(stderr, "Errore: intestazione interi non valida.\n");
        return EXIT_FAILURE;
    }
    size_t n_int = (size_t)n_int_in;
    int32_t numeri[MAX_ELEM] = {}, num_filt[MAX_ELEM] = {};
    if (n_int > 0) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr) { return EXIT_FAILURE; }
        const char *p = riga;
        for (size_t i = 0; i < n_int; ++i) {
            long long v = 0;
            int letti = 0;
            if (sscanf(p, "%lld%n", &v, &letti) != 1 || v < INT32_MIN || v > INT32_MAX) {
                return EXIT_FAILURE;
            }
            numeri[i] = (int32_t)v;
            p += letti;
        }
        if (sscanf(p, " %c", &extra) == 1) { return EXIT_FAILURE; }
    }
    int n_es_in = 0, voto_min = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %d %c", &n_es_in, &voto_min, &extra) != 2 ||
        n_es_in < 0 || (size_t)n_es_in > MAX_ELEM) {
        fprintf(stderr, "Errore: intestazione esami non valida.\n");
        return EXIT_FAILURE;
    }
    size_t n_es = (size_t)n_es_in;
    esame_t esami[MAX_ELEM] = {}, es_filt[MAX_ELEM] = {};
    for (size_t i = 0; i < n_es; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%15s %d %d %c", esami[i].codice, &esami[i].voto, &esami[i].crediti, &extra) != 3 ||
            esami[i].crediti < 0) {
            return EXIT_FAILURE;
        }
    }
    intervallo_t iv = {.min = (int32_t)min_in, .max = (int32_t)max_in};
    size_t k_int = filtra_generico(numeri, n_int, sizeof(int32_t), num_filt, pred_in_intervallo, &iv);
    stat_int_t st_int = {};
    riduci_generico(num_filt, k_int, sizeof(int32_t), &st_int, acc_stat_int, nullptr);
    size_t k_es = filtra_generico(esami, n_es, sizeof(esame_t), es_filt, pred_voto_almeno, &voto_min);
    stat_esami_t st_es = {};
    riduci_generico(es_filt, k_es, sizeof(esame_t), &st_es, acc_stat_esami, nullptr);

    printf("Interi filtrati (%zu):", k_int);
    if (k_int == 0) { printf(" (nessuno)\n"); }
    else {
        for (size_t i = 0; i < k_int; ++i) { printf(" %" PRId32, num_filt[i]); }
        printf("\n");
    }
    if (st_int.presente) {
        printf("Stat interi: somma=%" PRId64 " max=%" PRId32 "\n", st_int.somma, st_int.max);
    } else {
        printf("Stat interi: nessun dato\n");
    }
    printf("Esami filtrati (%zu):", k_es);
    if (k_es == 0) { printf(" (nessuno)\n"); }
    else {
        for (size_t i = 0; i < k_es; ++i) { printf(" %s(%d)", es_filt[i].codice, es_filt[i].voto); }
        printf("\n");
    }
    double media = (st_es.tot_crediti > 0) ? ((double)st_es.somma_pesata / (double)st_es.tot_crediti) : 0.0;
    printf("Stat esami: crediti=%" PRId64 " media=%.2f\n", st_es.tot_crediti, media);
    return EXIT_SUCCESS;
}
```

La soluzione separa la logica di scansione da quella specifica del tipo combinando puntatori generici, `dim_elem` e callback (`predicato_fn` e `accumula_fn`). Poiché il C non possiede chiusure, parametri di filtro come l'intervallo `intervallo_t` o la soglia `voto_min` vengono trasmessi tramite il puntatore di contesto `ctx` ed evitano l'uso di variabili globali. Entrambi gli algoritmi verificano i puntatori e `dim_elem` prima di calcolare gli spiazzamenti in byte con `const unsigned char *`, copiando gli elementi selezionati tramite `memcpy`; in `stat_int_t`, il campo booleano `presente` gestisce correttamente anche serie di interi tutti negativi senza inizializzazioni arbitrarie di `max`. Gli errori più probabili sono usare variabili globali invece di `ctx`, eseguire aritmetica su `void *`, o dimenticare il controllo di `n` nullo in `riduci_generico` o di `tot_crediti` nullo nel calcolo della media. È valida anche una soluzione che azzeri gli accumulatori con funzioni di inizializzazione dedicate.

### 16.3 - Catalogo di libri con ordinamento multi-criterio (qsort) e ricerca binaria (bsearch)

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_LIBRI = 64;
constexpr size_t MAX_QUERY = 16;

typedef struct libro {
    int32_t codice;
    char titolo[32];
    int32_t anno;
    int32_t pagine;
} libro_t;

int cmp_i32(int32_t x, int32_t y) { return (x > y) - (x < y); }

int cmp_per_anno_pagine(const void *a, const void *b) {
    const libro_t *la = a;
    const libro_t *lb = b;
    int r = cmp_i32(la->anno, lb->anno);
    if (r != 0) { return r; }
    r = cmp_i32(lb->pagine, la->pagine);
    if (r != 0) { return r; }
    return cmp_i32(la->codice, lb->codice);
}

int cmp_per_titolo(const void *a, const void *b) {
    const libro_t *la = a;
    const libro_t *lb = b;
    int r = strcmp(la->titolo, lb->titolo);
    if (r != 0) { return r; }
    return cmp_i32(la->codice, lb->codice);
}

int cmp_per_codice(const void *a, const void *b) {
    const libro_t *la = a;
    const libro_t *lb = b;
    return cmp_i32(la->codice, lb->codice);
}

void stampa_catalogo(const char *intestazione, const libro_t *cat, size_t n) {
    printf("%s\n", intestazione);
    if (n == 0) {
        printf("  (vuoto)\n");
        return;
    }
    for (size_t i = 0; i < n; ++i) {
        printf("  [#%" PRId32 "] %s (%" PRId32 ", %" PRId32 " pag)\n",
               cat[i].codice, cat[i].titolo, cat[i].anno, cat[i].pagine);
    }
}

int main(void) {
    char riga[256], extra = '\0';
    int n_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &n_in, &extra) != 1 || n_in < 0 || (size_t)n_in > MAX_LIBRI) {
        fprintf(stderr, "Errore: numero di libri non valido.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    libro_t *catalogo = (n > 0) ? calloc(n, sizeof(*catalogo)) : nullptr;
    if (n > 0 && catalogo == nullptr) {
        fprintf(stderr, "Errore: memoria esaurita.\n");
        return EXIT_FAILURE;
    }
    for (size_t i = 0; i < n; ++i) {
        long long cod = 0, anno = 0, pag = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%lld %31s %lld %lld %c", &cod, catalogo[i].titolo, &anno, &pag, &extra) != 4 ||
            cod < INT32_MIN || cod > INT32_MAX || anno < INT32_MIN || anno > INT32_MAX ||
            pag < 0 || pag > INT32_MAX) {
            free(catalogo);
            fprintf(stderr, "Errore: dati libro non validi.\n");
            return EXIT_FAILURE;
        }
        catalogo[i].codice = (int32_t)cod;
        catalogo[i].anno = (int32_t)anno;
        catalogo[i].pagine = (int32_t)pag;
    }
    int q_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &q_in, &extra) != 1 || q_in < 0 || (size_t)q_in > MAX_QUERY) {
        free(catalogo);
        fprintf(stderr, "Errore: numero di query non valido.\n");
        return EXIT_FAILURE;
    }
    int32_t query[MAX_QUERY] = {};
    size_t q = (size_t)q_in;
    for (size_t i = 0; i < q; ++i) {
        long long cod = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%lld %c", &cod, &extra) != 1 || cod < INT32_MIN || cod > INT32_MAX) {
            free(catalogo);
            fprintf(stderr, "Errore: codice query non valido.\n");
            return EXIT_FAILURE;
        }
        query[i] = (int32_t)cod;
    }
    if (n > 0) { qsort(catalogo, n, sizeof(*catalogo), cmp_per_anno_pagine); }
    stampa_catalogo("Ordinati per anno/pagine:", catalogo, n);
    if (n > 0) { qsort(catalogo, n, sizeof(*catalogo), cmp_per_titolo); }
    stampa_catalogo("Ordinati per titolo:", catalogo, n);
    if (n > 0) { qsort(catalogo, n, sizeof(*catalogo), cmp_per_codice); }
    const libro_t *vista = catalogo;
    for (size_t i = 0; i < q; ++i) {
        const libro_t *trovato = nullptr;
        if (n > 0) {
            libro_t chiave = {.codice = query[i]};
            trovato = bsearch(&chiave, vista, n, sizeof(*vista), cmp_per_codice);
        }
        if (trovato != nullptr) {
            printf("Cerca %" PRId32 ": TROVATO %s (%" PRId32 ", %" PRId32 " pag)\n",
                   query[i], trovato->titolo, trovato->anno, trovato->pagine);
        } else {
            printf("Cerca %" PRId32 ": NON TROVATO\n", query[i]);
        }
    }
    free(catalogo);
    return EXIT_SUCCESS;
}
```

La soluzione impiega tre comparatori conformi a `qsort` e `bsearch` basati su `cmp_i32`, che confronta due `int32_t` senza sottrazioni per evitare overflow con comportamento indefinito sui valori estremi `INT32_MIN` e `INT32_MAX`. Poiché la stabilità di `qsort` è comportamento non specificato, `cmp_per_anno_pagine` e `cmp_per_titolo` usano il campo univoco `codice` come chiave secondaria di spareggio, garantendo un ordine deterministico. Dopo l'ordinamento per `codice`, la ricerca tramite `bsearch` sfrutta la preservazione di `const` introdotta in C23 ricevendo un `const libro_t *` dal puntatore `vista`, mentre tutti gli accessi a `qsort`, `bsearch` e `calloc` proteggono il caso `n` nullo per non passare `nullptr`. Gli errori più comuni sono usare la differenza tra interi nei comparatori, dimenticare lo spareggio su `codice`, cercare con `bsearch` prima di riordinare per `codice` o invocare `qsort` su puntatore nullo. È valida anche una soluzione che confronti gli interi con selezioni condizionali al posto di `cmp_i32`.

### 16.4 - Interprete di istruzioni su registri con tabella di comandi (bsearch) e tabella di stampa indicizzata da enum

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr int NUM_REG = 4;

typedef struct macchina {
    int64_t reg[NUM_REG];
    size_t ops_eseguite;
} macchina_t;

typedef bool (*comando_fn)(macchina_t *m, const char *args);
typedef struct voce_cmd {
    const char *nome;
    comando_fn esegui;
} voce_cmd_t;

typedef enum formato_out {
    FMT_DEC = 0,
    FMT_HEX = 1,
    FMT_SOMMA = 2,
    FMT_CONTEGGIO = 3
} formato_out_t;

typedef void (*stampa_fn)(const macchina_t *m);

bool reg_valido(int r) { return r >= 0 && r < NUM_REG; }

bool cmd_add(macchina_t *m, const char *args) {
    int d = 0, s = 0; char extra = '\0';
    if (sscanf(args, "%d %d %c", &d, &s, &extra) != 2 || !reg_valido(d) || !reg_valido(s)) { return false; }
    m->reg[d] += m->reg[s];
    return true;
}
bool cmd_clr(macchina_t *m, const char *args) {
    char extra = '\0';
    if (sscanf(args, " %c", &extra) == 1) { return false; }
    memset(m->reg, 0, sizeof(m->reg));
    return true;
}
bool cmd_mov(macchina_t *m, const char *args) {
    int d = 0, s = 0; char extra = '\0';
    if (sscanf(args, "%d %d %c", &d, &s, &extra) != 2 || !reg_valido(d) || !reg_valido(s)) { return false; }
    m->reg[d] = m->reg[s];
    return true;
}
bool cmd_mul(macchina_t *m, const char *args) {
    int d = 0; long long k = 0; char extra = '\0';
    if (sscanf(args, "%d %lld %c", &d, &k, &extra) != 2 || !reg_valido(d)) { return false; }
    m->reg[d] *= (int64_t)k;
    return true;
}
bool cmd_set(macchina_t *m, const char *args) {
    int d = 0; long long v = 0; char extra = '\0';
    if (sscanf(args, "%d %lld %c", &d, &v, &extra) != 2 || !reg_valido(d)) { return false; }
    m->reg[d] = (int64_t)v;
    return true;
}
bool cmd_sub(macchina_t *m, const char *args) {
    int d = 0, s = 0; char extra = '\0';
    if (sscanf(args, "%d %d %c", &d, &s, &extra) != 2 || !reg_valido(d) || !reg_valido(s)) { return false; }
    m->reg[d] -= m->reg[s];
    return true;
}
bool cmd_swap(macchina_t *m, const char *args) {
    int a = 0, b = 0; char extra = '\0';
    if (sscanf(args, "%d %d %c", &a, &b, &extra) != 2 || !reg_valido(a) || !reg_valido(b)) { return false; }
    int64_t tmp = m->reg[a];
    m->reg[a] = m->reg[b];
    m->reg[b] = tmp;
    return true;
}

static const voce_cmd_t TABELLA_CMD[] = {
    {"ADD", cmd_add}, {"CLR", cmd_clr}, {"MOV", cmd_mov},
    {"MUL", cmd_mul}, {"SET", cmd_set}, {"SUB", cmd_sub}, {"SWAP", cmd_swap}
};

void stampa_dec(const macchina_t *m) {
    printf("Registri (DEC): R0=%" PRId64 " R1=%" PRId64 " R2=%" PRId64 " R3=%" PRId64 "\n",
           m->reg[0], m->reg[1], m->reg[2], m->reg[3]);
}
void stampa_hex(const macchina_t *m) {
    printf("Registri (HEX): R0=0x%016" PRIx64 " R1=0x%016" PRIx64 " R2=0x%016" PRIx64 " R3=0x%016" PRIx64 "\n",
           (uint64_t)m->reg[0], (uint64_t)m->reg[1], (uint64_t)m->reg[2], (uint64_t)m->reg[3]);
}
void stampa_somma(const macchina_t *m) {
    int64_t s = m->reg[0] + m->reg[1] + m->reg[2] + m->reg[3];
    printf("Somma registri: %" PRId64 "\n", s);
}

static const stampa_fn STAMPATORI[] = {stampa_dec, stampa_hex, stampa_somma};
static_assert(sizeof(STAMPATORI) / sizeof(STAMPATORI[0]) == FMT_CONTEGGIO,
              "STAMPATORI deve avere una voce per ogni formato_out_t");

int cmp_voce_cmd(const void *a, const void *b) {
    const voce_cmd_t *va = a;
    const voce_cmd_t *vb = b;
    return strcmp(va->nome, vb->nome);
}

int main(void) {
    char riga[256], extra = '\0';
    int fmt_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &fmt_in, &extra) != 1 || fmt_in < 0 || fmt_in >= FMT_CONTEGGIO) {
        fprintf(stderr, "Errore: formato di uscita non valido.\n");
        return EXIT_FAILURE;
    }
    size_t fmt = (size_t)fmt_in;
    constexpr size_t num_cmd = sizeof(TABELLA_CMD) / sizeof(TABELLA_CMD[0]);
    macchina_t m = {};
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        char nome[16];
        int letti = 0;
        if (sscanf(riga, "%15s%n", nome, &letti) != 1) { continue; }
        voce_cmd_t chiave = {.nome = nome, .esegui = nullptr};
        const voce_cmd_t *voce = bsearch(&chiave, TABELLA_CMD, num_cmd, sizeof(TABELLA_CMD[0]), cmp_voce_cmd);
        if (voce == nullptr || voce->esegui == nullptr) {
            printf("Comando sconosciuto: %s\n", nome);
        } else if (voce->esegui(&m, riga + letti)) {
            ++m.ops_eseguite;
        } else {
            printf("Argomenti non validi per %s\n", nome);
        }
    }
    if (fmt < FMT_CONTEGGIO && STAMPATORI[fmt] != nullptr) {
        STAMPATORI[fmt](&m);
    }
    printf("Operazioni eseguite: %zu\n", m.ops_eseguite);
    return EXIT_SUCCESS;
}
```

La soluzione sostituisce ogni catena condizionale o `switch` con due tabelle di puntatori a funzione: `TABELLA_CMD`, ordinata alfabeticamente per consentire la ricerca binaria con `bsearch`, e `STAMPATORI`, indicizzata direttamente tramite `formato_out_t`. Tutti i gestori dei comandi condividono la firma uniforme `comando_fn` e ricevono il resto della riga in `args`, validando indici dei registri ed eventuali caratteri residui prima di modificare `m`. Un'asserzione statica (`static_assert`) garantisce a tempo di compilazione che la lunghezza di `STAMPATORI` corrisponda a `FMT_CONTEGGIO`, mentre a tempo di esecuzione il programma verifica l'indice `fmt` e l'assenza di `nullptr` prima di ogni chiamata indiretta. Gli errori tipici degli studenti sono non mantenere in ordine alfabetico `TABELLA_CMD` (invalidando `bsearch`), dimenticare il controllo di caratteri residui negli argomenti dei comandi, o stampare i registri in esadecimale senza conversione a `uint64_t`. È valida anche una soluzione che analizzi gli argomenti dei comandi con `strtol` anziché con `sscanf`.

## Capitolo 17 - Strutture dati dinamiche

### 17.1 - Registro ordinato di attività con lista semplicemente concatenata e rimozione tramite puntatore a puntatore

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct attivita {
    int id;
    int priorita;
    char nome[24];
    struct attivita *prox;
} attivita_t;

typedef struct lista_att {
    attivita_t *testa;
    size_t len;
} lista_att_t;

void lista_init(lista_att_t *l) {
    l->testa = nullptr;
    l->len = 0;
}

const attivita_t *lista_cerca(const lista_att_t *l, int id) {
    for (const attivita_t *curr = l->testa; curr != nullptr; curr = curr->prox) {
        if (curr->id == id) { return curr; }
    }
    return nullptr;
}

int lista_inserisci(lista_att_t *l, int id, int priorita, const char *nome) {
    if (lista_cerca(l, id) != nullptr) { return 0; }
    attivita_t *nuovo = malloc(sizeof(*nuovo));
    if (nuovo == nullptr) { return -1; }
    nuovo->id = id;
    nuovo->priorita = priorita;
    snprintf(nuovo->nome, sizeof(nuovo->nome), "%s", nome);
    nuovo->prox = nullptr;
    attivita_t **cur = &l->testa;
    while (*cur != nullptr && ((*cur)->priorita > priorita ||
           ((*cur)->priorita == priorita && (*cur)->id < id))) {
        cur = &(*cur)->prox;
    }
    nuovo->prox = *cur;
    *cur = nuovo;
    ++l->len;
    return 1;
}

bool lista_rimuovi(lista_att_t *l, int id) {
    attivita_t **cur = &l->testa;
    while (*cur != nullptr && (*cur)->id != id) {
        cur = &(*cur)->prox;
    }
    if (*cur == nullptr) { return false; }
    attivita_t *da_lib = *cur;
    *cur = da_lib->prox;
    free(da_lib);
    --l->len;
    return true;
}

void lista_distruggi(lista_att_t *l) {
    attivita_t *curr = l->testa;
    while (curr != nullptr) {
        attivita_t *prossimo = curr->prox;
        free(curr);
        curr = prossimo;
    }
    l->testa = nullptr;
    l->len = 0;
}

int main(void) {
    lista_att_t lista;
    lista_init(&lista);
    char riga[256], cmd[16], nome[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        int id = 0, prio = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %d %d %23s %c", &id, &prio, nome, &extra) == 3) {
            int esito = lista_inserisci(&lista, id, prio, nome);
            if (esito == -1) {
                lista_distruggi(&lista);
                fprintf(stderr, "Errore: memoria esaurita.\n");
                return EXIT_FAILURE;
            }
            if (esito == 0) { printf("DUPLICATO %d\n", id); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %d %c", &id, &extra) == 1) {
            if (lista_rimuovi(&lista, id)) { printf("RIMOSSO %d\n", id); }
            else { printf("NON TROVATO %d\n", id); }
        } else if (strcmp(cmd, "FIND") == 0 && sscanf(riga, "FIND %d %c", &id, &extra) == 1) {
            const attivita_t *a = lista_cerca(&lista, id);
            if (a != nullptr) { printf("TROVATO %d: %s (prio=%d)\n", a->id, a->nome, a->priorita); }
            else { printf("NON TROVATO %d\n", id); }
        } else if (strcmp(cmd, "LIST") == 0 && sscanf(riga, "LIST %c", &extra) != 1) {
            printf("Lista (%zu):", lista.len);
            if (lista.len == 0) {
                printf(" (vuota)\n");
            } else {
                for (const attivita_t *c = lista.testa; c != nullptr; c = c->prox) {
                    printf("%s[%d] %s (p=%d)", (c == lista.testa) ? " " : " -> ", c->id, c->nome, c->priorita);
                }
                printf("\n");
            }
        } else {
            lista_distruggi(&lista);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    lista_distruggi(&lista);
    printf("Pulizia completata (len=%zu, testa_nulla=%d)\n", lista.len, lista.testa == nullptr);
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento gestisce la lista concatenata ordinata con un puntatore a puntatore (`cur = &l->testa`) sia in `lista_inserisci` sia in `lista_rimuovi`: poiché `cur` punta al campo `testa` oppure al campo `prox` del nodo precedente, l'aggiornamento tramite `*cur` tratta in modo uniforme lista vuota, testa, nodi interni e coda. In `lista_inserisci`, il controllo preliminare con `lista_cerca` evita allocazioni inutili sui duplicati, poi il ciclo avanza finché la priorità corrente supera la nuova o, a parità, l'`id` corrente è minore. In `lista_distruggi`, salvare `prossimo = curr->prox` prima di `free` previene l'uso dopo la liberazione. Gli studenti dimenticano spesso un caso limite sulla testa, accedono a `curr->prox` dopo `free(curr)`, oppure sbagliano il confronto a parità di priorità. È corretta anche un'implementazione con puntatore precedente separato e ramo dedicato per la testa, purché mantenga `len` coerente e azzeri `testa` alla distruzione.

### 17.2 - Cache LRU a capacità fissa con lista doppiamente concatenata

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct nodo_lru {
    int chiave;
    int valore;
    struct nodo_lru *prec;
    struct nodo_lru *prox;
} nodo_lru_t;

typedef struct cache_lru {
    nodo_lru_t *testa;
    nodo_lru_t *coda;
    size_t len;
    size_t cap;
} cache_lru_t;

void scollega_nodo(cache_lru_t *c, nodo_lru_t *n) {
    if (n->prec != nullptr) { n->prec->prox = n->prox; }
    else { c->testa = n->prox; }
    if (n->prox != nullptr) { n->prox->prec = n->prec; }
    else { c->coda = n->prec; }
    n->prec = nullptr;
    n->prox = nullptr;
    --c->len;
}

void collega_in_testa(cache_lru_t *c, nodo_lru_t *n) {
    n->prec = nullptr;
    n->prox = c->testa;
    if (c->testa != nullptr) { c->testa->prec = n; }
    else { c->coda = n; }
    c->testa = n;
    ++c->len;
}

void sposta_in_testa(cache_lru_t *c, nodo_lru_t *n) {
    if (c->testa == n) { return; }
    scollega_nodo(c, n);
    collega_in_testa(c, n);
}

nodo_lru_t *cerca_nodo(cache_lru_t *c, int chiave) {
    for (nodo_lru_t *curr = c->testa; curr != nullptr; curr = curr->prox) {
        if (curr->chiave == chiave) { return curr; }
    }
    return nullptr;
}

void cache_distruggi(cache_lru_t *c) {
    nodo_lru_t *curr = c->testa;
    while (curr != nullptr) {
        nodo_lru_t *prossimo = curr->prox;
        free(curr);
        curr = prossimo;
    }
    c->testa = nullptr;
    c->coda = nullptr;
    c->len = 0;
}

void cache_stampa(const cache_lru_t *c) {
    printf("AVANTI (%zu):", c->len);
    if (c->len == 0) { printf(" (vuota)\n"); }
    else {
        for (const nodo_lru_t *n = c->testa; n != nullptr; n = n->prox) {
            printf(" %d=%d", n->chiave, n->valore);
        }
        printf("\n");
    }
    printf("INDIETRO (%zu):", c->len);
    if (c->len == 0) { printf(" (vuota)\n"); }
    else {
        for (const nodo_lru_t *n = c->coda; n != nullptr; n = n->prec) {
            printf(" %d=%d", n->chiave, n->valore);
        }
        printf("\n");
    }
}

int main(void) {
    char riga[256], cmd[16], extra = '\0';
    int cap_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &cap_in, &extra) != 1 || cap_in < 1 || cap_in > 32) {
        fprintf(stderr, "Errore: capacità cache non valida.\n");
        return EXIT_FAILURE;
    }
    cache_lru_t cache = {.testa = nullptr, .coda = nullptr, .len = 0, .cap = (size_t)cap_in};
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        int k = 0, v = 0;
        if (strcmp(cmd, "PUT") == 0 && sscanf(riga, "PUT %d %d %c", &k, &v, &extra) == 2) {
            nodo_lru_t *esistente = cerca_nodo(&cache, k);
            if (esistente != nullptr) {
                esistente->valore = v;
                sposta_in_testa(&cache, esistente);
                printf("UPDATE %d=%d\n", k, v);
            } else {
                if (cache.len == cache.cap) {
                    nodo_lru_t *vecchio = cache.coda;
                    int k_ev = vecchio->chiave;
                    scollega_nodo(&cache, vecchio);
                    free(vecchio);
                    printf("EVICT %d\n", k_ev);
                }
                nodo_lru_t *nuovo = malloc(sizeof(*nuovo));
                if (nuovo == nullptr) {
                    cache_distruggi(&cache);
                    fprintf(stderr, "Errore: memoria esaurita.\n");
                    return EXIT_FAILURE;
                }
                *nuovo = (nodo_lru_t){.chiave = k, .valore = v, .prec = nullptr, .prox = nullptr};
                collega_in_testa(&cache, nuovo);
                printf("INSERT %d=%d\n", k, v);
            }
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %d %c", &k, &extra) == 1) {
            nodo_lru_t *n = cerca_nodo(&cache, k);
            if (n == nullptr) { printf("MISS %d\n", k); }
            else {
                sposta_in_testa(&cache, n);
                printf("HIT %d=%d\n", n->chiave, n->valore);
            }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %d %c", &k, &extra) == 1) {
            nodo_lru_t *n = cerca_nodo(&cache, k);
            if (n == nullptr) { printf("NON TROVATO %d\n", k); }
            else {
                scollega_nodo(&cache, n);
                free(n);
                printf("DEL %d\n", k);
            }
        } else if (strcmp(cmd, "DUMP") == 0 && sscanf(riga, "DUMP %c", &extra) != 1) {
            cache_stampa(&cache);
        } else {
            cache_distruggi(&cache);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    cache_distruggi(&cache);
    return EXIT_SUCCESS;
}
```

La cache LRU usa una lista doppiamente concatenata in cui `testa` è l'elemento più recente e `coda` è il candidato all'espulsione quando `len == cap`. L'idea chiave è separare `scollega_nodo` e `collega_in_testa`: così `sposta_in_testa` (con uscita anticipata se `c->testa == n`) riordina i nodi in tempo costante su `GET` e `PUT` senza chiamare `malloc` né `free`. In `scollega_nodo`, i quattro casi limite (unico nodo, testa, coda, interno) si riducono a due controlli simmetrici su `n->prec` e `n->prox`, azzerando poi i puntatori del nodo scollegato. Gli errori più frequenti sono dimenticare di aggiornare `c->coda` quando `cap == 1` o si rimuove l'ultimo nodo, lasciando un puntatore pendente, oppure corrompere i collegamenti `prec` (subito visibili con `DUMP`). È valida anche una soluzione con nodi sentinella fittizi alle estremità, purché l'ordine di `EVICT`, `UPDATE`, `DUMP` e la pulizia finale della memoria siano identici.

### 17.3 - Gestore di ticket con coda su buffer circolare dinamico e pila di annullamento su lista concatenata

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct coda {
    int *dati;
    size_t inizio;
    size_t len;
    size_t cap;
} coda_t;

typedef struct nodo_pila {
    int id;
    struct nodo_pila *prox;
} nodo_pila_t;

typedef struct pila {
    nodo_pila_t *cima;
    size_t len;
} pila_t;

void coda_init(coda_t *c) { *c = (coda_t){}; }
void coda_distruggi(coda_t *c) { free(c->dati); *c = (coda_t){}; }

bool coda_espandi(coda_t *c) {
    size_t nuova_cap = (c->cap == 0) ? 2 : (c->cap * 2);
    if (nuova_cap < c->cap || nuova_cap > SIZE_MAX / sizeof(int)) { return false; }
    int *nuovo = malloc(nuova_cap * sizeof(int));
    if (nuovo == nullptr) { return false; }
    for (size_t i = 0; i < c->len; ++i) {
        nuovo[i] = c->dati[(c->inizio + i) % c->cap];
    }
    free(c->dati);
    c->dati = nuovo;
    c->inizio = 0;
    c->cap = nuova_cap;
    return true;
}

bool coda_enqueue(coda_t *c, int id) {
    if (c->len == c->cap && !coda_espandi(c)) { return false; }
    c->dati[(c->inizio + c->len) % c->cap] = id;
    ++c->len;
    return true;
}

bool coda_dequeue(coda_t *c, int *out) {
    if (c->len == 0) { return false; }
    *out = c->dati[c->inizio];
    c->inizio = (c->inizio + 1) % c->cap;
    --c->len;
    return true;
}

bool coda_peek(const coda_t *c, int *out) {
    if (c->len == 0) { return false; }
    *out = c->dati[c->inizio];
    return true;
}

void pila_init(pila_t *p) { *p = (pila_t){}; }

void pila_distruggi(pila_t *p) {
    nodo_pila_t *curr = p->cima;
    while (curr != nullptr) {
        nodo_pila_t *prossimo = curr->prox;
        free(curr);
        curr = prossimo;
    }
    *p = (pila_t){}; }

bool pila_push(pila_t *p, int id) {
    nodo_pila_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return false; }
    n->id = id;
    n->prox = p->cima;
    p->cima = n;
    ++p->len;
    return true;
}

bool pila_pop(pila_t *p, int *out) {
    if (p->cima == nullptr) { return false; }
    nodo_pila_t *n = p->cima;
    *out = n->id;
    p->cima = n->prox;
    free(n);
    --p->len;
    return true;
}

bool pila_peek(const pila_t *p, int *out) {
    if (p->cima == nullptr) { return false; }
    *out = p->cima->id;
    return true;
}

int main(void) {
    coda_t coda;
    pila_t pila;
    coda_init(&coda);
    pila_init(&pila);
    char riga[256], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        int id = 0;
        if (strcmp(cmd, "ENQ") == 0 && sscanf(riga, "ENQ %d %c", &id, &extra) == 1) {
            if (!coda_enqueue(&coda, id)) {
                coda_distruggi(&coda); pila_distruggi(&pila);
                return EXIT_FAILURE;
            }
            printf("ENQ %d (coda len=%zu cap=%zu)\n", id, coda.len, coda.cap);
        } else if (strcmp(cmd, "SERVE") == 0 && sscanf(riga, "SERVE %c", &extra) != 1) {
            if (!coda_peek(&coda, &id)) {
                printf("CODA VUOTA\n");
            } else {
                if (!pila_push(&pila, id)) {
                    coda_distruggi(&coda); pila_distruggi(&pila);
                    return EXIT_FAILURE;
                }
                coda_dequeue(&coda, &id);
                printf("SERVE %d\n", id);
            }
        } else if (strcmp(cmd, "UNDO") == 0 && sscanf(riga, "UNDO %c", &extra) != 1) {
            if (!pila_peek(&pila, &id)) {
                printf("PILA VUOTA\n");
            } else {
                if (!coda_enqueue(&coda, id)) {
                    coda_distruggi(&coda); pila_distruggi(&pila);
                    return EXIT_FAILURE;
                }
                pila_pop(&pila, &id);
                printf("UNDO %d\n", id);
            }
        } else if (strcmp(cmd, "PEEK") == 0 && sscanf(riga, "PEEK %c", &extra) != 1) {
            int vc = 0, vp = 0;
            printf("PEEK coda=");
            if (coda_peek(&coda, &vc)) { printf("%d", vc); } else { printf("vuota"); }
            printf(" pila=");
            if (pila_peek(&pila, &vp)) { printf("%d\n", vp); } else { printf("vuota\n"); }
        } else if (strcmp(cmd, "STAT") == 0 && sscanf(riga, "STAT %c", &extra) != 1) {
            printf("Coda (len=%zu, cap=%zu):", coda.len, coda.cap);
            if (coda.len == 0) { printf(" (vuota)\n"); }
            else {
                for (size_t i = 0; i < coda.len; ++i) { printf(" %d", coda.dati[(coda.inizio + i) % coda.cap]); }
                printf("\n");
            }
            printf("Pila (len=%zu):", pila.len);
            if (pila.len == 0) { printf(" (vuota)\n"); }
            else {
                for (const nodo_pila_t *n = pila.cima; n != nullptr; n = n->prox) { printf(" %d", n->id); }
                printf("\n");
            }
        } else {
            coda_distruggi(&coda); pila_distruggi(&pila);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    coda_distruggi(&coda);
    pila_distruggi(&pila);
    return EXIT_SUCCESS;
}
```

La soluzione abbina una coda FIFO su buffer circolare dinamico e una pila LIFO su lista concatenata. Nella coda, l'elemento `i`-esimo si trova all'indice `(c->inizio + i) % c->cap` e `coda_espandi` alloca un nuovo blocco sullo heap con `malloc` (previo controllo di overflow su `SIZE_MAX`), ricopia gli elementi in ordine logico e reimposta `c->inizio = 0`. In `SERVE` e `UNDO`, leggere prima con `coda_peek` o `pila_peek` ed eseguire l'estrazione solo dopo il successo dell'inserimento evita di perdere un ticket se l'allocazione fallisce. Gli errori tipici degli studenti sono chiamare `realloc` senza riallineare i dati quando `inizio > 0`, sbagliare l'aritmetica modulare o non gestire coda e pila vuote. È valida anche una coda che usa `realloc` seguito da spostamento dei dati in-place o che mantiene un indice di fine esplicito, purché la capacità cresca come `0 -> 2 -> 4 -> 8` e tutta la memoria venga liberata.

### 17.4 - Indice chiave-valore su albero binario di ricerca con rimozione completa e query per intervallo

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct nodo_bst {
    int32_t chiave;
    char etichetta[24];
    struct nodo_bst *sx;
    struct nodo_bst *dx;
} nodo_bst_t;

bool bst_inserisci(nodo_bst_t **rad, int32_t chiave, const char *et, bool *inserito) {
    nodo_bst_t **cur = rad;
    while (*cur != nullptr) {
        if (chiave < (*cur)->chiave) { cur = &(*cur)->sx; }
        else if (chiave > (*cur)->chiave) { cur = &(*cur)->dx; }
        else {
            snprintf((*cur)->etichetta, sizeof((*cur)->etichetta), "%s", et);
            *inserito = false;
            return true;
        }
    }
    nodo_bst_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return false; }
    n->chiave = chiave;
    snprintf(n->etichetta, sizeof(n->etichetta), "%s", et);
    n->sx = nullptr;
    n->dx = nullptr;
    *cur = n;
    *inserito = true;
    return true;
}

const nodo_bst_t *bst_cerca(const nodo_bst_t *rad, int32_t chiave) {
    const nodo_bst_t *cur = rad;
    while (cur != nullptr) {
        if (chiave < cur->chiave) { cur = cur->sx; }
        else if (chiave > cur->chiave) { cur = cur->dx; }
        else { return cur; }
    }
    return nullptr;
}

nodo_bst_t *bst_rimuovi(nodo_bst_t *rad, int32_t chiave, bool *rimosso) {
    if (rad == nullptr) { return nullptr; }
    if (chiave < rad->chiave) {
        rad->sx = bst_rimuovi(rad->sx, chiave, rimosso);
        return rad;
    }
    if (chiave > rad->chiave) {
        rad->dx = bst_rimuovi(rad->dx, chiave, rimosso);
        return rad;
    }
    *rimosso = true;
    if (rad->sx == nullptr) {
        nodo_bst_t *dx = rad->dx;
        free(rad);
        return dx;
    }
    if (rad->dx == nullptr) {
        nodo_bst_t *sx = rad->sx;
        free(rad);
        return sx;
    }
    nodo_bst_t *succ = rad->dx;
    while (succ->sx != nullptr) { succ = succ->sx; }
    rad->chiave = succ->chiave;
    snprintf(rad->etichetta, sizeof(rad->etichetta), "%s", succ->etichetta);
    bool dummy = false;
    rad->dx = bst_rimuovi(rad->dx, succ->chiave, &dummy);
    return rad;
}

void bst_range(const nodo_bst_t *rad, int32_t lo, int32_t hi, size_t *trovati) {
    if (rad == nullptr) { return; }
    if (rad->chiave > lo) { bst_range(rad->sx, lo, hi, trovati); }
    if (rad->chiave >= lo && rad->chiave <= hi) {
        printf(" %" PRId32 "=%s", rad->chiave, rad->etichetta);
        ++(*trovati);
    }
    if (rad->chiave < hi) { bst_range(rad->dx, lo, hi, trovati); }
}

size_t bst_conta(const nodo_bst_t *rad) {
    return (rad == nullptr) ? 0 : (1 + bst_conta(rad->sx) + bst_conta(rad->dx));
}

size_t bst_altezza(const nodo_bst_t *rad) {
    if (rad == nullptr) { return 0; }
    size_t hs = bst_altezza(rad->sx), hd = bst_altezza(rad->dx);
    return 1 + ((hs > hd) ? hs : hd);
}

void bst_stampa_inorder(const nodo_bst_t *rad, bool *primo) {
    if (rad == nullptr) { return; }
    bst_stampa_inorder(rad->sx, primo);
    printf("%s%" PRId32, (*primo) ? "" : " ", rad->chiave);
    *primo = false;
    bst_stampa_inorder(rad->dx, primo);
}

void bst_distruggi(nodo_bst_t *rad) {
    if (rad == nullptr) { return; }
    bst_distruggi(rad->sx);
    bst_distruggi(rad->dx);
    free(rad);
}

int main(void) {
    nodo_bst_t *radice = nullptr;
    char riga[256], cmd[16], et[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long k = 0, lo = 0, hi = 0;
        if (strcmp(cmd, "PUT") == 0 && sscanf(riga, "PUT %lld %23s %c", &k, et, &extra) == 2 &&
            k >= INT32_MIN && k <= INT32_MAX) {
            bool inserito = false;
            if (!bst_inserisci(&radice, (int32_t)k, et, &inserito)) {
                bst_distruggi(radice);
                return EXIT_FAILURE;
            }
            printf("%s %" PRId32 "\n", inserito ? "INSERT" : "UPDATE", (int32_t)k);
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %lld %c", &k, &extra) == 1 &&
                   k >= INT32_MIN && k <= INT32_MAX) {
            const nodo_bst_t *n = bst_cerca(radice, (int32_t)k);
            if (n != nullptr) { printf("GET %" PRId32 ": %s\n", (int32_t)k, n->etichetta); }
            else { printf("GET %" PRId32 ": NON TROVATO\n", (int32_t)k); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %lld %c", &k, &extra) == 1 &&
                   k >= INT32_MIN && k <= INT32_MAX) {
            bool rimosso = false;
            radice = bst_rimuovi(radice, (int32_t)k, &rimosso);
            printf("DEL %" PRId32 ": %s\n", (int32_t)k, rimosso ? "OK" : "NON TROVATO");
        } else if (strcmp(cmd, "RANGE") == 0 && sscanf(riga, "RANGE %lld %lld %c", &lo, &hi, &extra) == 2 &&
                   lo >= INT32_MIN && hi <= INT32_MAX && lo <= hi) {
            size_t trovati = 0;
            printf("RANGE [%" PRId32 ",%" PRId32 "]:", (int32_t)lo, (int32_t)hi);
            bst_range(radice, (int32_t)lo, (int32_t)hi, &trovati);
            if (trovati == 0) { printf(" (nessuno)"); }
            printf("\n");
        } else if (strcmp(cmd, "INFO") == 0 && sscanf(riga, "INFO %c", &extra) != 1) {
            printf("INFO: nodi=%zu altezza=%zu inorder=", bst_conta(radice), bst_altezza(radice));
            if (radice == nullptr) { printf("(vuoto)\n"); }
            else {
                bool primo = true;
                bst_stampa_inorder(radice, &primo);
                printf("\n");
            }
        } else {
            bst_distruggi(radice);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    bst_distruggi(radice);
    return EXIT_SUCCESS;
}
```

La soluzione implementa un albero binario di ricerca con inserimento iterativo tramite puntatore a puntatore, ricerca iterativa e funzioni ricorsive per rimozione, intervallo e distruzione. In `bst_rimuovi`, il caso con due figli trova il successore in-ordine (il nodo più a sinistra di `rad->dx`, che ha al più un figlio destro), ne copia chiave ed etichetta nel nodo corrente e lo elimina ricorsivamente da `rad->dx`. `bst_range` sfrutta l'invariante d'ordine per potare i rami esclusi, scendendo a sinistra solo se `rad->chiave > lo` e a destra solo se `rad->chiave < hi`. `bst_distruggi` libera in post-ordine (`sx`, `dx`, poi `free`) per evitare uso dopo la liberazione. Gli studenti sbagliano spesso il ricollegamento in `bst_rimuovi`, dimenticano di eliminare il nodo originale del successore, visitano l'intero albero in `bst_range` senza potatura, oppure liberano in pre-ordine. Sono valide anche versioni ricorsive di `bst_inserisci` e `bst_cerca` o l'uso del predecessore in-ordine, purché rispettino firme, altezze e output.

### 17.5 - Lista generica con contratti di possesso espliciti: proprietà profonda tramite distruttore e vista in prestito

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef void (*distruggi_fn)(void *dato);
typedef bool (*pred_dato_fn)(const void *dato, const void *ctx);

typedef struct nodo_gen {
    void *dato;
    struct nodo_gen *prox;
} nodo_gen_t;

typedef struct lista_gen {
    nodo_gen_t *testa;
    nodo_gen_t *coda;
    size_t len;
    distruggi_fn distruggi;
} lista_gen_t;

typedef struct documento {
    char *titolo;
    int *voti;
    size_t num_voti;
    size_t *cont_distrutti;
} documento_t;

void lg_init(lista_gen_t *l, distruggi_fn distruggi) {
    *l = (lista_gen_t){.testa = nullptr, .coda = nullptr, .len = 0, .distruggi = distruggi};
}

bool lg_inserisci_coda(lista_gen_t *l, void *dato) {
    nodo_gen_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return false; }
    n->dato = dato;
    n->prox = nullptr;
    if (l->coda != nullptr) { l->coda->prox = n; }
    else { l->testa = n; }
    l->coda = n;
    ++l->len;
    return true;
}

size_t lg_rimuovi_se(lista_gen_t *l, pred_dato_fn pred, const void *ctx) {
    size_t rimossi = 0;
    nodo_gen_t *prev = nullptr;
    nodo_gen_t *curr = l->testa;
    while (curr != nullptr) {
        nodo_gen_t *prossimo = curr->prox;
        if (pred(curr->dato, ctx)) {
            if (prev != nullptr) { prev->prox = prossimo; }
            else { l->testa = prossimo; }
            if (curr == l->coda) { l->coda = prev; }
            if (l->distruggi != nullptr) { l->distruggi(curr->dato); }
            free(curr);
            --l->len;
            ++rimossi;
        } else {
            prev = curr;
        }
        curr = prossimo;
    }
    return rimossi;
}

void lg_distruggi(lista_gen_t *l) {
    nodo_gen_t *curr = l->testa;
    while (curr != nullptr) {
        nodo_gen_t *prossimo = curr->prox;
        if (l->distruggi != nullptr) { l->distruggi(curr->dato); }
        free(curr);
        curr = prossimo;
    }
    l->testa = nullptr;
    l->coda = nullptr;
    l->len = 0;
}

double media_documento(const documento_t *d) {
    if (d->num_voti == 0) { return 0.0; }
    long long s = 0;
    for (size_t i = 0; i < d->num_voti; ++i) { s += d->voti[i]; }
    return (double)s / (double)d->num_voti;
}

void distruggi_documento(void *p) {
    documento_t *d = p;
    if (d == nullptr) { return; }
    if (d->cont_distrutti != nullptr) { ++(*d->cont_distrutti); }
    free(d->titolo);
    free(d->voti);
    free(d);
}

documento_t *crea_documento(const char *titolo, const int *voti, size_t k, size_t *cont_distrutti) {
    documento_t *d = malloc(sizeof(*d));
    if (d == nullptr) { return nullptr; }
    d->titolo = strdup(titolo);
    d->voti = calloc(k, sizeof(int));
    if (d->titolo == nullptr || d->voti == nullptr) {
        free(d->titolo); free(d->voti); free(d);
        return nullptr;
    }
    for (size_t i = 0; i < k; ++i) { d->voti[i] = voti[i]; }
    d->num_voti = k;
    d->cont_distrutti = cont_distrutti;
    return d;
}

bool pred_media_sotto(const void *dato, const void *ctx) {
    const documento_t *d = dato;
    const double *soglia = ctx;
    return media_documento(d) < *soglia;
}

void stampa_lista_doc(const lista_gen_t *l) {
    if (l->len == 0) { printf(" (vuota)\n"); return; }
    for (const nodo_gen_t *n = l->testa; n != nullptr; n = n->prox) {
        const documento_t *d = n->dato;
        printf(" %s(%.2f)", d->titolo, media_documento(d));
    }
    printf("\n");
}

int main(void) {
    char riga[256], titolo[32], extra = '\0';
    int n_in = 0;
    double soglia_vista = 0.0, soglia_elim = 0.0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %lf %lf %c", &n_in, &soglia_vista, &soglia_elim, &extra) != 3 ||
        n_in < 0 || n_in > 16) {
        fprintf(stderr, "Errore: intestazione non valida.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in, distrutti = 0;
    lista_gen_t lista_prop, lista_vista;
    lg_init(&lista_prop, distruggi_documento);
    lg_init(&lista_vista, nullptr);
    for (size_t i = 0; i < n; ++i) {
        int k_in = 0, letti = 0, voti[8] = {};
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%31s %d%n", titolo, &k_in, &letti) != 2 || k_in < 1 || k_in > 8) {
            lg_distruggi(&lista_vista); lg_distruggi(&lista_prop); return EXIT_FAILURE;
        }
        const char *p = riga + letti;
        for (int j = 0; j < k_in; ++j) {
            int step = 0;
            if (sscanf(p, "%d%n", &voti[j], &step) != 1) {
                lg_distruggi(&lista_vista); lg_distruggi(&lista_prop); return EXIT_FAILURE;
            }
            p += step;
        }
        documento_t *doc = crea_documento(titolo, voti, (size_t)k_in, &distrutti);
        if (doc == nullptr || !lg_inserisci_coda(&lista_prop, doc)) {
            distruggi_documento(doc);
            lg_distruggi(&lista_vista); lg_distruggi(&lista_prop); return EXIT_FAILURE;
        }
    }
    for (const nodo_gen_t *c = lista_prop.testa; c != nullptr; c = c->prox) {
        documento_t *d = c->dato;
        if (media_documento(d) >= soglia_vista && !lg_inserisci_coda(&lista_vista, d)) {
            lg_distruggi(&lista_vista); lg_distruggi(&lista_prop); return EXIT_FAILURE;
        }
    }
    printf("Vista prestito (>= %.2f, len=%zu):", soglia_vista, lista_vista.len);
    stampa_lista_doc(&lista_vista);
    lg_distruggi(&lista_vista);
    printf("Dopo distruzione vista: distrutti=%zu\n", distrutti);
    size_t rim = lg_rimuovi_se(&lista_prop, pred_media_sotto, &soglia_elim);
    printf("Rimossi (< %.2f): %zu (distrutti=%zu)\n", soglia_elim, rim, distrutti);
    printf("Proprietaria residua (len=%zu):", lista_prop.len);
    stampa_lista_doc(&lista_prop);
    lg_distruggi(&lista_prop);
    printf("Fine programma: creati=%zu distrutti=%zu\n", n, distrutti);
    return EXIT_SUCCESS;
}
```

L'esercizio formalizza il possesso della memoria su un contenitore generico con puntatore generico `void *`: `lista_prop` possiede i documenti tramite la callback `distruggi_documento`, mentre `lista_vista` riceve `nullptr` e opera in prestito. `crea_documento` alloca la struct e i campi annidati (`titolo` con `strdup` e `voti` con `calloc`), liberando tutto su fallimento parziale; `lg_inserisci_coda` non libera `dato` se l'allocazione del nodo fallisce, lasciando al chiamante la responsabilità. Poiché `lista_vista` contiene riferimenti non posseduti, va distrutta prima di `lg_rimuovi_se` e di `lg_distruggi(&lista_prop)` per evitare puntatori pendenti. In `lg_rimuovi_se` occorre aggiornare correttamente anche `l->coda`. Gli errori più probabili sono passare il distruttore a entrambe le liste (doppia liberazione), invertire l'ordine di distruzione o dimenticare di liberare `titolo` e `voti` (perdita di memoria). Sono valide anche varianti di `lg_rimuovi_se` con puntatore a puntatore `nodo_gen_t **cur`, purché mantengano coerente `l->coda`.

## Capitolo 18 - Tabelle hash

### 18.1 - Analizzatore di funzioni di hash e distribuzione sui secchi per stringhe e interi

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_SECCHI = 64;
constexpr size_t MAX_CHIAVI = 64;

uint64_t hash_fnv1a(const char *s) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *p = (const unsigned char *)s; *p != '\0'; ++p) {
        h ^= (uint64_t)(*p);
        h *= 1099511628211ULL;
    }
    return h;
}

uint64_t hash_djb2(const char *s) {
    uint64_t h = 5381ULL;
    for (const unsigned char *p = (const unsigned char *)s; *p != '\0'; ++p) {
        h = h * 33ULL + (uint64_t)(*p);
    }
    return h;
}

uint64_t hash_mix64(uint64_t x) {
    x ^= x >> 30;
    x *= 0xbf58476d1ce4e5b9ULL;
    x ^= x >> 27;
    x *= 0x94d049bb133111ebULL;
    x ^= x >> 31;
    return x;
}

void stampa_stat(const char *nome, const size_t *cont, size_t m, size_t n) {
    size_t occupati = 0;
    size_t max_carico = 0;
    for (size_t i = 0; i < m; ++i) {
        if (cont[i] > 0) {
            ++occupati;
            if (cont[i] > max_carico) {
                max_carico = cont[i];
            }
        }
    }
    size_t vuoti = m - occupati;
    size_t collisioni = n - occupati;
    printf("STAT %s: occupati=%zu vuoti=%zu collisioni=%zu max_carico=%zu\n",
           nome, occupati, vuoti, collisioni, max_carico);
}

int main(void) {
    char riga[256], modo[8], extra = '\0';
    int m_in = 0, n_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%7s %d %d %c", modo, &m_in, &n_in, &extra) != 3 ||
        m_in < 1 || (size_t)m_in > MAX_SECCHI || n_in < 0 || (size_t)n_in > MAX_CHIAVI ||
        (strcmp(modo, "STR") != 0 && strcmp(modo, "INT") != 0)) {
        fprintf(stderr, "Errore: intestazione non valida.\n");
        return EXIT_FAILURE;
    }
    size_t m = (size_t)m_in;
    size_t n = (size_t)n_in;
    size_t *c1 = calloc(m, sizeof(*c1));
    size_t *c2 = calloc(m, sizeof(*c2));
    if (c1 == nullptr || c2 == nullptr) {
        free(c1);
        free(c2);
        fprintf(stderr, "Errore: memoria esaurita.\n");
        return EXIT_FAILURE;
    }
    if (strcmp(modo, "STR") == 0) {
        for (size_t i = 0; i < n; ++i) {
            char chiave[64];
            if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
                sscanf(riga, "%63s %c", chiave, &extra) != 1) {
                free(c1);
                free(c2);
                fprintf(stderr, "Errore: chiave stringa non valida.\n");
                return EXIT_FAILURE;
            }
            size_t i1 = (size_t)(hash_fnv1a(chiave) % m);
            size_t i2 = (size_t)(hash_djb2(chiave) % m);
            ++c1[i1];
            ++c2[i2];
            printf("%s: fnv1a=%zu djb2=%zu\n", chiave, i1, i2);
        }
        stampa_stat("fnv1a", c1, m, n);
        stampa_stat("djb2", c2, m, n);
    } else {
        for (size_t i = 0; i < n; ++i) {
            unsigned long long val = 0;
            if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
                sscanf(riga, "%llu %c", &val, &extra) != 1) {
                free(c1);
                free(c2);
                fprintf(stderr, "Errore: chiave intera non valida.\n");
                return EXIT_FAILURE;
            }
            uint64_t x = (uint64_t)val;
            size_t i1 = (size_t)(x % m);
            size_t i2 = (size_t)(hash_mix64(x) % m);
            ++c1[i1];
            ++c2[i2];
            printf("%" PRIu64 ": identita=%zu mix64=%zu\n", x, i1, i2);
        }
        stampa_stat("identita", c1, m, n);
        stampa_stat("mix64", c2, m, n);
    }
    free(c1);
    free(c2);
    return EXIT_SUCCESS;
}
```

La soluzione implementa e confronta funzioni di hash su `uint64_t` (`hash_fnv1a`, `hash_djb2`, `hash_mix64`) e il modulo diretto `x % m` su chiavi stringa o intere. Il punto cruciale in C è leggere i byte delle stringhe tramite `const unsigned char *` ed eseguire tutti i calcoli in aritmetica senza segno su `uint64_t`: così si evitano il segno dipendente dall'implementazione di `char` e l'overflow con segno (comportamento indefinito). La funzione `stampa_stat` esamina l'array dei contatori `cont` di `m` secchi e calcola `occupati`, `vuoti = m - occupati`, `collisioni = n - occupati` (poiché ogni secchio non vuoto riceve una prima chiave senza collisione) e `max_carico`. Gli errori più probabili degli studenti sono l'uso di `char` o `int64_t` con segno negli hash, errori nella formula delle collisioni o la mancata liberazione di `c1` e `c2` su input errato. Sono valide anche soluzioni con array fissi di dimensione `64` sullo stack o cicli indicizzati, purché rispettino i calcoli su `uint64_t` e le stampe.

### 18.2 - Contatore di frequenze su tabella hash con concatenamento e ispezione dei secchi

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_CAP = 64;

typedef struct nodo_freq {
    char *chiave;
    int64_t conteggio;
    struct nodo_freq *prox;
} nodo_freq_t;

typedef struct tab_freq {
    nodo_freq_t **secchi;
    size_t cap;
    size_t len;
} tab_freq_t;

uint64_t hash_fnv1a(const char *s) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *p = (const unsigned char *)s; *p != '\0'; ++p) {
        h ^= (uint64_t)(*p);
        h *= 1099511628211ULL;
    }
    return h;
}

bool tab_init(tab_freq_t *t, size_t cap) {
    if (t == nullptr || cap < 1 || cap > MAX_CAP) { return false; }
    t->secchi = malloc(cap * sizeof(*t->secchi));
    if (t->secchi == nullptr) {
        t->cap = 0;
        t->len = 0;
        return false;
    }
    for (size_t i = 0; i < cap; ++i) { t->secchi[i] = nullptr; }
    t->cap = cap;
    t->len = 0;
    return true;
}

const nodo_freq_t *tab_cerca(const tab_freq_t *t, const char *chiave) {
    size_t idx = (size_t)(hash_fnv1a(chiave) % t->cap);
    for (const nodo_freq_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (strcmp(c->chiave, chiave) == 0) { return c; }
    }
    return nullptr;
}

int tab_aggiungi(tab_freq_t *t, const char *chiave, int64_t delta,
                 size_t *secchio_out, int64_t *val_out) {
    size_t idx = (size_t)(hash_fnv1a(chiave) % t->cap);
    *secchio_out = idx;
    for (nodo_freq_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (strcmp(c->chiave, chiave) == 0) {
            c->conteggio += delta;
            *val_out = c->conteggio;
            return 0;
        }
    }
    nodo_freq_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return -1; }
    n->chiave = strdup(chiave);
    if (n->chiave == nullptr) {
        free(n);
        return -1;
    }
    n->conteggio = delta;
    n->prox = t->secchi[idx];
    t->secchi[idx] = n;
    ++t->len;
    *val_out = n->conteggio;
    return 1;
}

bool tab_rimuovi(tab_freq_t *t, const char *chiave) {
    size_t idx = (size_t)(hash_fnv1a(chiave) % t->cap);
    nodo_freq_t **cur = &t->secchi[idx];
    while (*cur != nullptr && strcmp((*cur)->chiave, chiave) != 0) {
        cur = &(*cur)->prox;
    }
    if (*cur == nullptr) { return false; }
    nodo_freq_t *da_lib = *cur;
    *cur = da_lib->prox;
    free(da_lib->chiave);
    free(da_lib);
    --t->len;
    return true;
}

void tab_distruggi(tab_freq_t *t) {
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_freq_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_freq_t *prossimo = c->prox;
            free(c->chiave);
            free(c);
            c = prossimo;
        }
    }
    free(t->secchi);
    t->secchi = nullptr;
    t->cap = 0;
    t->len = 0;
}

void tab_dump(const tab_freq_t *t) {
    printf("Tabella (len=%zu, cap=%zu):\n", t->len, t->cap);
    if (t->len == 0) {
        printf("  (vuota)\n");
        return;
    }
    for (size_t i = 0; i < t->cap; ++i) {
        if (t->secchi[i] == nullptr) { continue; }
        printf("  [%zu]:", i);
        for (const nodo_freq_t *c = t->secchi[i]; c != nullptr; c = c->prox) {
            printf("%s%s=%" PRId64, (c == t->secchi[i]) ? " " : " -> ", c->chiave, c->conteggio);
        }
        printf("\n");
    }
}

int main(void) {
    char riga[256], cmd[16], parola[48], extra = '\0';
    int cap_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &cap_in, &extra) != 1 || cap_in < 1 || (size_t)cap_in > MAX_CAP) {
        fprintf(stderr, "Errore: capacità iniziale non valida.\n");
        return EXIT_FAILURE;
    }
    tab_freq_t tab = {};
    if (!tab_init(&tab, (size_t)cap_in)) { return EXIT_FAILURE; }
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long delta = 0;
        if (strcmp(cmd, "INC") == 0 && sscanf(riga, "INC %47s %lld %c", parola, &delta, &extra) == 2 && delta > 0) {
            size_t secchio = 0;
            int64_t val = 0;
            int r = tab_aggiungi(&tab, parola, (int64_t)delta, &secchio, &val);
            if (r == -1) { tab_distruggi(&tab); return EXIT_FAILURE; }
            printf("%s %s=%" PRId64 " (secchio=%zu)\n", (r == 1) ? "INS" : "UPD", parola, val, secchio);
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %47s %c", parola, &extra) == 1) {
            const nodo_freq_t *n = tab_cerca(&tab, parola);
            if (n != nullptr) { printf("GET %s: %" PRId64 "\n", parola, n->conteggio); }
            else { printf("GET %s: NON TROVATO\n", parola); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %47s %c", parola, &extra) == 1) {
            printf("DEL %s: %s\n", parola, tab_rimuovi(&tab, parola) ? "OK" : "NON TROVATO");
        } else if (strcmp(cmd, "DUMP") == 0 && sscanf(riga, "DUMP %c", &extra) != 1) {
            tab_dump(&tab);
        } else {
            tab_distruggi(&tab);
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    tab_distruggi(&tab);
    return EXIT_SUCCESS;
}
```

La soluzione costruisce una tabella hash a capacità fissa con concatenamento su liste semplicemente concatenate per secchio (`t->secchi`). `tab_init` alloca l'array di puntatori e imposta ogni elemento a `nullptr` in un ciclo; `tab_aggiungi` cerca la chiave nel secchio `idx` aggiornando `conteggio` se presente, oppure alloca nodo e chiave con `strdup` inserendo in testa alla catena e liberando il nodo se `strdup` fallisce. `tab_rimuovi` usa un puntatore a puntatore (`cur = &t->secchi[idx]`) per trattare allo stesso modo il primo nodo e quelli interni; `tab_distruggi` salva `prossimo = c->prox` prima di liberare `c->chiave` e `c`. Gli errori tipici sono dimenticare `free(n)` su fallimento di `strdup`, omettere `free(da_lib->chiave)` (perdita di memoria) o leggere `c->prox` dopo `free(c)`. Sono corrette varianti di `tab_rimuovi` con puntatore precedente esplicito, mentre l'inserimento deve avvenire in testa alla catena perché l'ordine di `DUMP` lo riflette.

### 18.3 - Tabella hash auto-ridimensionante con soglia intera, hash memorizzato nel nodo e spostamento a zero allocazioni

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_CAP_INIT = 16;
constexpr size_t MAX_CAP_TAB = 1024;

typedef struct nodo_cfg {
    char *chiave;
    uint64_t hash;
    int32_t valore;
    struct nodo_cfg *prox;
} nodo_cfg_t;

typedef struct tab_cfg {
    nodo_cfg_t **secchi;
    size_t cap;
    size_t len;
    size_t num_rehash;
    size_t nodi_allocati;
} tab_cfg_t;

uint64_t hash_fnv1a(const char *s) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *p = (const unsigned char *)s; *p != '\0'; ++p) {
        h ^= (uint64_t)(*p);
        h *= 1099511628211ULL;
    }
    return h;
}

bool tab_init(tab_cfg_t *t, size_t cap) {
    if (t == nullptr || cap < 1 || cap > MAX_CAP_INIT) { return false; }
    t->secchi = malloc(cap * sizeof(*t->secchi));
    if (t->secchi == nullptr) { return false; }
    for (size_t i = 0; i < cap; ++i) { t->secchi[i] = nullptr; }
    t->cap = cap;
    t->len = 0;
    t->num_rehash = 0;
    t->nodi_allocati = 0;
    return true;
}

bool tab_ridimensiona(tab_cfg_t *t, size_t nuova_cap, size_t *spostati_out) {
    if (t == nullptr || nuova_cap < 1 || nuova_cap > MAX_CAP_TAB ||
        nuova_cap > SIZE_MAX / sizeof(*t->secchi)) { return false; }
    nodo_cfg_t **nuovi = malloc(nuova_cap * sizeof(*nuovi));
    if (nuovi == nullptr) { return false; }
    for (size_t i = 0; i < nuova_cap; ++i) { nuovi[i] = nullptr; }
    size_t spostati = 0;
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_cfg_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_cfg_t *prossimo = c->prox;
            size_t idx = (size_t)(c->hash % nuova_cap);
            c->prox = nuovi[idx];
            nuovi[idx] = c;
            ++spostati;
            c = prossimo;
        }
    }
    free(t->secchi);
    t->secchi = nuovi;
    t->cap = nuova_cap;
    ++t->num_rehash;
    if (spostati_out != nullptr) { *spostati_out = spostati; }
    return true;
}

const nodo_cfg_t *tab_cerca(const tab_cfg_t *t, const char *chiave) {
    uint64_t h = hash_fnv1a(chiave);
    size_t idx = (size_t)(h % t->cap);
    for (const nodo_cfg_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && strcmp(c->chiave, chiave) == 0) { return c; }
    }
    return nullptr;
}

int tab_put(tab_cfg_t *t, const char *chiave, int32_t val,
            bool *rehash_fatto, size_t *vecchia_cap, size_t *spostati) {
    *rehash_fatto = false;
    uint64_t h = hash_fnv1a(chiave);
    size_t idx = (size_t)(h % t->cap);
    for (nodo_cfg_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && strcmp(c->chiave, chiave) == 0) {
            c->valore = val;
            return 0;
        }
    }
    if ((t->len + 1) * 4 > t->cap * 3) {
        *vecchia_cap = t->cap;
        if (!tab_ridimensiona(t, t->cap * 2, spostati)) { return -1; }
        *rehash_fatto = true;
        idx = (size_t)(h % t->cap);
    }
    nodo_cfg_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return -1; }
    n->chiave = strdup(chiave);
    if (n->chiave == nullptr) { free(n); return -1; }
    n->hash = h;
    n->valore = val;
    n->prox = t->secchi[idx];
    t->secchi[idx] = n;
    ++t->len;
    ++t->nodi_allocati;
    return 1;
}

bool tab_rimuovi(tab_cfg_t *t, const char *chiave) {
    uint64_t h = hash_fnv1a(chiave);
    size_t idx = (size_t)(h % t->cap);
    nodo_cfg_t **cur = &t->secchi[idx];
    while (*cur != nullptr && ((*cur)->hash != h || strcmp((*cur)->chiave, chiave) != 0)) {
        cur = &(*cur)->prox;
    }
    if (*cur == nullptr) { return false; }
    nodo_cfg_t *da_lib = *cur;
    *cur = da_lib->prox;
    free(da_lib->chiave);
    free(da_lib);
    --t->len;
    return true;
}

size_t tab_max_catena(const tab_cfg_t *t) {
    size_t max_c = 0;
    for (size_t i = 0; i < t->cap; ++i) {
        size_t lung = 0;
        for (const nodo_cfg_t *c = t->secchi[i]; c != nullptr; c = c->prox) { ++lung; }
        if (lung > max_c) { max_c = lung; }
    }
    return max_c;
}

void tab_distruggi(tab_cfg_t *t) {
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_cfg_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_cfg_t *p = c->prox;
            free(c->chiave);
            free(c);
            c = p;
        }
    }
    free(t->secchi);
    *t = (tab_cfg_t){};
}

int main(void) {
    char riga[256], cmd[16], chiave[48], extra = '\0';
    int cap_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &cap_in, &extra) != 1 || cap_in < 1 || (size_t)cap_in > MAX_CAP_INIT) {
        fprintf(stderr, "Errore: capacità iniziale non valida.\n");
        return EXIT_FAILURE;
    }
    tab_cfg_t tab = {};
    if (!tab_init(&tab, (size_t)cap_in)) { return EXIT_FAILURE; }
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long v = 0;
        size_t target = 0;
        if (strcmp(cmd, "PUT") == 0 && sscanf(riga, "PUT %47s %lld %c", chiave, &v, &extra) == 2 &&
            v >= INT32_MIN && v <= INT32_MAX) {
            bool rh = false; size_t old_cap = 0, sp = 0;
            int r = tab_put(&tab, chiave, (int32_t)v, &rh, &old_cap, &sp);
            if (r == -1) { tab_distruggi(&tab); return EXIT_FAILURE; }
            if (rh) { printf("REHASH %zu -> %zu (spostati=%zu)\n", old_cap, tab.cap, sp); }
            printf("%s %s=%" PRId32 "\n", (r == 1) ? "INS" : "UPD", chiave, (int32_t)v);
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %47s %c", chiave, &extra) == 1) {
            const nodo_cfg_t *n = tab_cerca(&tab, chiave);
            if (n != nullptr) { printf("GET %s: %" PRId32 "\n", chiave, n->valore); }
            else { printf("GET %s: NON TROVATO\n", chiave); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %47s %c", chiave, &extra) == 1) {
            printf("DEL %s: %s\n", chiave, tab_rimuovi(&tab, chiave) ? "OK" : "NON TROVATO");
        } else if (strcmp(cmd, "RESERVE") == 0 && sscanf(riga, "RESERVE %zu %c", &target, &extra) == 1) {
            if (target < 1 || target > MAX_CAP_TAB) { printf("RESERVE RIFIUTATO\n"); }
            else if (target <= tab.cap) { printf("RESERVE NOOP (cap=%zu)\n", tab.cap); }
            else {
                size_t old_cap = tab.cap, sp = 0;
                if (!tab_ridimensiona(&tab, target, &sp)) { printf("RESERVE RIFIUTATO\n"); }
                else { printf("REHASH %zu -> %zu (spostati=%zu)\n", old_cap, tab.cap, sp); }
            }
        } else if (strcmp(cmd, "STAT") == 0 && sscanf(riga, "STAT %c", &extra) != 1) {
            double carico = (double)tab.len / (double)tab.cap;
            printf("STAT len=%zu cap=%zu carico=%.2f max_catena=%zu rehash=%zu alloc_nodi=%zu\n",
                   tab.len, tab.cap, carico, tab_max_catena(&tab), tab.num_rehash, tab.nodi_allocati);
        } else {
            tab_distruggi(&tab); return EXIT_FAILURE;
        }
    }
    tab_distruggi(&tab);
    return EXIT_SUCCESS;
}
```

La soluzione realizza una tabella hash con ridimensionamento automatico alla soglia di fattore di carico `0.75`, verificata in aritmetica intera tramite `(t->len + 1) * 4 > t->cap * 3`. Salvare `uint64_t hash` dentro `nodo_cfg_t` permette a `tab_ridimensiona` di ricalcolare solo `c->hash % nuova_cap` e spostare i nodi esistenti nel nuovo array di secchi senza chiamare `malloc` per i nodi né ricalcolare FNV-1a (verificato da `nodi_allocati`), mantenendo intatta la tabella precedente se l'allocazione fallisce. In `tab_put`, la ricerca della chiave precede il controllo della soglia per non ridimensionare su un semplice aggiornamento. Gli studenti sbagliano spesso controllando la soglia prima della ricerca di duplicati, trascurando il controllo di overflow su `nuova_cap`, oppure riallocando i nodi invece di spostarli. Sono valide anche implementazioni che usano `calloc` per `nuovi` o un helper di inserimento in catena, purché rispettino la protezione su errore e i contatori `rehash` e `alloc_nodi`.

### 18.4 - Tabella hash generica riutilizzata per chiavi stringa case-insensitive e chiavi struct con padding

```c
#include <ctype.h>
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_POOL = 32;

typedef uint64_t (*hash_fn)(const void *chiave);
typedef bool (*uguali_fn)(const void *a, const void *b);
typedef void (*visita_fn)(const void *chiave, void *valore, void *ctx);

typedef struct nodo_ht {
    void *chiave;
    void *valore;
    uint64_t hash;
    struct nodo_ht *prox;
} nodo_ht_t;

typedef struct tab_ht {
    nodo_ht_t **secchi;
    size_t cap;
    size_t len;
    hash_fn hash;
    uguali_fn uguali;
} tab_ht_t;

typedef struct chiave_cella { uint8_t piano; int32_t stanza; } chiave_cella_t;
typedef struct ctx_calde { double soglia; size_t conteggio; double somma; } ctx_calde_t;

bool ht_init(tab_ht_t *t, size_t cap, hash_fn h, uguali_fn u) {
    t->secchi = malloc(cap * sizeof(*t->secchi));
    if (t->secchi == nullptr) { return false; }
    for (size_t i = 0; i < cap; ++i) { t->secchi[i] = nullptr; }
    t->cap = cap; t->len = 0; t->hash = h; t->uguali = u;
    return true;
}

bool ht_ridimensiona(tab_ht_t *t, size_t nuova_cap) {
    if (nuova_cap == 0 || nuova_cap > SIZE_MAX / sizeof(*t->secchi)) { return false; }
    nodo_ht_t **nuovi = malloc(nuova_cap * sizeof(*nuovi));
    if (nuovi == nullptr) { return false; }
    for (size_t i = 0; i < nuova_cap; ++i) { nuovi[i] = nullptr; }
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_ht_t *p = c->prox;
            size_t idx = (size_t)(c->hash % nuova_cap);
            c->prox = nuovi[idx];
            nuovi[idx] = c;
            c = p;
        }
    }
    free(t->secchi);
    t->secchi = nuovi;
    t->cap = nuova_cap;
    return true;
}

int ht_inserisci(tab_ht_t *t, void *chiave, void *valore) {
    uint64_t h = t->hash(chiave);
    size_t idx = (size_t)(h % t->cap);
    for (nodo_ht_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) { c->valore = valore; return 0; }
    }
    if ((t->len + 1) * 4 > t->cap * 3) {
        if (!ht_ridimensiona(t, t->cap * 2)) { return -1; }
        idx = (size_t)(h % t->cap);
    }
    nodo_ht_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return -1; }
    *n = (nodo_ht_t){.chiave = chiave, .valore = valore, .hash = h, .prox = t->secchi[idx]};
    t->secchi[idx] = n;
    ++t->len;
    return 1;
}

void *ht_cerca(const tab_ht_t *t, const void *chiave) {
    uint64_t h = t->hash(chiave);
    size_t idx = (size_t)(h % t->cap);
    for (const nodo_ht_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) { return c->valore; }
    }
    return nullptr;
}

bool ht_rimuovi(tab_ht_t *t, const void *chiave) {
    uint64_t h = t->hash(chiave);
    size_t idx = (size_t)(h % t->cap);
    nodo_ht_t **cur = &t->secchi[idx];
    while (*cur != nullptr && ((*cur)->hash != h || !t->uguali((*cur)->chiave, chiave))) {
        cur = &(*cur)->prox;
    }
    if (*cur == nullptr) { return false; }
    nodo_ht_t *d = *cur; *cur = d->prox; free(d); --t->len;
    return true;
}

void ht_visita(const tab_ht_t *t, visita_fn fn, void *ctx) {
    for (size_t i = 0; i < t->cap; ++i) {
        for (const nodo_ht_t *c = t->secchi[i]; c != nullptr; c = c->prox) { fn(c->chiave, c->valore, ctx); }
    }
}

void ht_distruggi(tab_ht_t *t) {
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t *c = t->secchi[i];
        while (c != nullptr) { nodo_ht_t *p = c->prox; free(c); c = p; }
    }
    free(t->secchi); *t = (tab_ht_t){};
}

uint64_t hash_str_ci(const void *p) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *s = p; *s != '\0'; ++s) {
        h ^= (uint64_t)(unsigned char)tolower(*s);
        h *= 1099511628211ULL;
    }
    return h;
}

bool uguali_str_ci(const void *a, const void *b) {
    const unsigned char *sa = a, *sb = b;
    while (*sa != '\0' && *sb != '\0') {
        if (tolower(*sa) != tolower(*sb)) { return false; }
        ++sa; ++sb;
    }
    return *sa == *sb;
}

uint64_t hash_cella(const void *p) {
    const chiave_cella_t *c = p;
    uint64_t h = 14695981039346656037ULL;
    h ^= (uint64_t)c->piano; h *= 1099511628211ULL;
    uint32_t st = (uint32_t)c->stanza;
    for (unsigned int sh = 0; sh < 32; sh += 8) {
        h ^= (uint64_t)((st >> sh) & 0xffU); h *= 1099511628211ULL;
    }
    return h;
}

bool uguali_cella(const void *a, const void *b) {
    const chiave_cella_t *ca = a, *cb = b;
    return ca->piano == cb->piano && ca->stanza == cb->stanza;
}

void visita_somma_str(const void *k, void *v, void *ctx) {
    (void)k; *(int64_t *)ctx += *(const int32_t *)v;
}

void visita_calde(const void *k, void *v, void *ctx) {
    (void)k; ctx_calde_t *c = ctx; double t = *(const double *)v;
    if (t >= c->soglia) { ++c->conteggio; c->somma += t; }
}

int main(void) {
    tab_ht_t ht_str = {}, ht_celle = {};
    if (!ht_init(&ht_str, 4, hash_str_ci, uguali_str_ci) ||
        !ht_init(&ht_celle, 4, hash_cella, uguali_cella)) {
        ht_distruggi(&ht_str); ht_distruggi(&ht_celle); return EXIT_FAILURE;
    }
    char pool_ks[MAX_POOL][24] = {}; int32_t pool_vs[MAX_POOL] = {}; size_t ns = 0;
    chiave_cella_t pool_kc[MAX_POOL]; double pool_vc[MAX_POOL] = {}; size_t nc = 0;
    char riga[256], cmd[16], kbuf[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long vi = 0, st = 0; unsigned int pi = 0; double td = 0.0;
        if (strcmp(cmd, "S_PUT") == 0 && sscanf(riga, "S_PUT %23s %lld %c", kbuf, &vi, &extra) == 2 && ns < MAX_POOL) {
            int i = 0; while (kbuf[i] != '\0') { pool_ks[ns][i] = kbuf[i]; ++i; } pool_ks[ns][i] = '\0';
            pool_vs[ns] = (int32_t)vi;
            int r = ht_inserisci(&ht_str, pool_ks[ns], &pool_vs[ns]); ++ns;
            printf("%s %s=%" PRId32 "\n", (r == 1) ? "S_INS" : "S_UPD", kbuf, (int32_t)vi);
        } else if (strcmp(cmd, "S_GET") == 0 && sscanf(riga, "S_GET %23s %c", kbuf, &extra) == 1) {
            const int32_t *v = ht_cerca(&ht_str, kbuf);
            if (v != nullptr) { printf("S_GET %s: %" PRId32 "\n", kbuf, *v); }
            else { printf("S_GET %s: NON TROVATO\n", kbuf); }
        } else if (strcmp(cmd, "S_DEL") == 0 && sscanf(riga, "S_DEL %23s %c", kbuf, &extra) == 1) {
            printf("S_DEL %s: %s\n", kbuf, ht_rimuovi(&ht_str, kbuf) ? "OK" : "NON TROVATO");
        } else if (strcmp(cmd, "C_PUT") == 0 && sscanf(riga, "C_PUT %u %lld %lf %c", &pi, &st, &td, &extra) == 3 && pi <= UINT8_MAX && nc < MAX_POOL) {
            memset(&pool_kc[nc], 0x55, sizeof(pool_kc[nc]));
            pool_kc[nc].piano = (uint8_t)pi; pool_kc[nc].stanza = (int32_t)st; pool_vc[nc] = td;
            int r = ht_inserisci(&ht_celle, &pool_kc[nc], &pool_vc[nc]); ++nc;
            printf("%s (%u,%" PRId32 ")=%.1f\n", (r == 1) ? "C_INS" : "C_UPD", pi, (int32_t)st, td);
        } else if (strcmp(cmd, "C_GET") == 0 && sscanf(riga, "C_GET %u %lld %c", &pi, &st, &extra) == 2 && pi <= UINT8_MAX) {
            chiave_cella_t kc; memset(&kc, 0xAA, sizeof(kc)); kc.piano = (uint8_t)pi; kc.stanza = (int32_t)st;
            const double *v = ht_cerca(&ht_celle, &kc);
            if (v != nullptr) { printf("C_GET (%u,%" PRId32 "): %.1f\n", pi, (int32_t)st, *v); }
            else { printf("C_GET (%u,%" PRId32 "): NON TROVATO\n", pi, (int32_t)st); }
        } else if (strcmp(cmd, "C_DEL") == 0 && sscanf(riga, "C_DEL %u %lld %c", &pi, &st, &extra) == 2 && pi <= UINT8_MAX) {
            chiave_cella_t kc; memset(&kc, 0xAA, sizeof(kc)); kc.piano = (uint8_t)pi; kc.stanza = (int32_t)st;
            printf("C_DEL (%u,%" PRId32 "): %s\n", pi, (int32_t)st, ht_rimuovi(&ht_celle, &kc) ? "OK" : "NON TROVATO");
        } else if (strcmp(cmd, "REPORT") == 0 && sscanf(riga, "REPORT %lf %c", &td, &extra) == 1) {
            int64_t somma_s = 0; ht_visita(&ht_str, visita_somma_str, &somma_s);
            ctx_calde_t cc = {.soglia = td, .conteggio = 0, .somma = 0.0}; ht_visita(&ht_celle, visita_calde, &cc);
            double media = (cc.conteggio > 0) ? (cc.somma / (double)cc.conteggio) : 0.0;
            printf("REPORT str: len=%zu somma=%" PRId64 "\n", ht_str.len, somma_s);
            printf("REPORT celle: len=%zu sopra_soglia=%zu media_sopra=%.2f\n", ht_celle.len, cc.conteggio, media);
        } else { ht_distruggi(&ht_str); ht_distruggi(&ht_celle); return EXIT_FAILURE; }
    }
    ht_distruggi(&ht_str); ht_distruggi(&ht_celle);
    return EXIT_SUCCESS;
}
```

La soluzione usa una singola tabella hash generica su `void *` (`tab_ht_t`) parametrizzata dalle callback `hash_fn`, `uguali_fn` e `visita_fn`, operando in modalità prestito sui pool gestiti in `main`. In `ht_str`, `hash_str_ci` e `uguali_str_ci` normalizzano ogni byte tramite `tolower((unsigned char)*s)`, rispettando l'invariante fondamentale `uguali(a, b) => hash(a) == hash(b)`. In `ht_celle`, `hash_cella` combina separatamente il campo `piano` e i quattro byte di `stanza`: l'inizializzazione dei buffer con `0x55` e `0xAA` in `main` smaschera subito un eventuale hash calcolato sui byte grezzi comprensivi di padding. `ht_visita` usa `void *ctx` per aggregare i risultati senza variabili globali. Gli errori più probabili sono includere il padding nell'hash della struct, violare la coerenza case-insensitive tra `hash` e `uguali`, o dimenticare il ridimensionamento a `0.75`. Sono accettabili soluzioni con allocazione dinamica al posto dei pool, purché liberino ogni risorsa senza perdite di memoria.

### 18.5 - Tabella hash generica con possesso configurabile, indice di alias in prestito ed estrazione del possesso

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef uint64_t (*hash_fn)(const void *chiave);
typedef bool (*uguali_fn)(const void *a, const void *b);
typedef void (*distruggi_fn)(void *ptr);

typedef struct nodo_ht {
    void *chiave; void *valore; uint64_t hash; struct nodo_ht *prox;
} nodo_ht_t;

typedef struct tab_ht {
    nodo_ht_t **secchi; size_t cap; size_t len;
    hash_fn hash; uguali_fn uguali; distruggi_fn d_chiave; distruggi_fn d_valore;
} tab_ht_t;

typedef struct chiave_str { char *testo; size_t *cont_dist; } chiave_str_t;
typedef struct risorsa { char *etichetta; int32_t punteggio; size_t *cont_dist; } risorsa_t;

tab_ht_t *ht_crea(size_t cap, hash_fn h, uguali_fn u, distruggi_fn dc, distruggi_fn dv) {
    tab_ht_t *t = malloc(sizeof(*t));
    if (t == nullptr) { return nullptr; }
    t->secchi = malloc(cap * sizeof(*t->secchi));
    if (t->secchi == nullptr) { free(t); return nullptr; }
    for (size_t i = 0; i < cap; ++i) { t->secchi[i] = nullptr; }
    t->cap = cap; t->len = 0; t->hash = h; t->uguali = u; t->d_chiave = dc; t->d_valore = dv;
    return t;
}

bool ht_ridimensiona(tab_ht_t *t, size_t nuova_cap) {
    if (nuova_cap == 0 || nuova_cap > SIZE_MAX / sizeof(*t->secchi)) { return false; }
    nodo_ht_t **nuovi = malloc(nuova_cap * sizeof(*nuovi));
    if (nuovi == nullptr) { return false; }
    for (size_t i = 0; i < nuova_cap; ++i) { nuovi[i] = nullptr; }
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_ht_t *p = c->prox; size_t idx = (size_t)(c->hash % nuova_cap);
            c->prox = nuovi[idx]; nuovi[idx] = c; c = p;
        }
    }
    free(t->secchi); t->secchi = nuovi; t->cap = nuova_cap;
    return true;
}

int ht_inserisci(tab_ht_t *t, void *chiave, void *valore) {
    uint64_t h = t->hash(chiave);
    size_t idx = (size_t)(h % t->cap);
    for (nodo_ht_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) {
            if (t->d_valore != nullptr && c->valore != valore) { t->d_valore(c->valore); }
            c->valore = valore;
            if (t->d_chiave != nullptr && c->chiave != chiave) { t->d_chiave(chiave); }
            return 0;
        }
    }
    if ((t->len + 1) * 4 > t->cap * 3) {
        if (!ht_ridimensiona(t, t->cap * 2)) { return -1; }
        idx = (size_t)(h % t->cap);
    }
    nodo_ht_t *n = malloc(sizeof(*n));
    if (n == nullptr) { return -1; }
    *n = (nodo_ht_t){.chiave = chiave, .valore = valore, .hash = h, .prox = t->secchi[idx]};
    t->secchi[idx] = n; ++t->len;
    return 1;
}

void *ht_cerca(const tab_ht_t *t, const void *chiave) {
    uint64_t h = t->hash(chiave);
    size_t idx = (size_t)(h % t->cap);
    for (const nodo_ht_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) { return c->valore; }
    }
    return nullptr;
}

bool ht_estrai(tab_ht_t *t, const void *chiave, void **val_out) {
    uint64_t h = t->hash(chiave);
    size_t idx = (size_t)(h % t->cap);
    nodo_ht_t **cur = &t->secchi[idx];
    while (*cur != nullptr && ((*cur)->hash != h || !t->uguali((*cur)->chiave, chiave))) {
        cur = &(*cur)->prox;
    }
    if (*cur == nullptr) { return false; }
    nodo_ht_t *d = *cur; *cur = d->prox;
    if (t->d_chiave != nullptr) { t->d_chiave(d->chiave); }
    if (val_out != nullptr) { *val_out = d->valore; }
    else if (t->d_valore != nullptr) { t->d_valore(d->valore); }
    free(d); --t->len;
    return true;
}

bool ht_rimuovi(tab_ht_t *t, const void *chiave) { return ht_estrai(t, chiave, nullptr); }

size_t ht_rimuovi_per_valore(tab_ht_t *t, const void *valore) {
    size_t rim = 0;
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t **cur = &t->secchi[i];
        while (*cur != nullptr) {
            if ((*cur)->valore == valore) {
                nodo_ht_t *d = *cur; *cur = d->prox;
                if (t->d_chiave != nullptr) { t->d_chiave(d->chiave); }
                if (t->d_valore != nullptr) { t->d_valore(d->valore); }
                free(d); --t->len; ++rim;
            } else { cur = &(*cur)->prox; }
        }
    }
    return rim;
}

void ht_distruggi(tab_ht_t *t) {
    if (t == nullptr) { return; }
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_ht_t *p = c->prox;
            if (t->d_chiave != nullptr) { t->d_chiave(c->chiave); }
            if (t->d_valore != nullptr) { t->d_valore(c->valore); }
            free(c); c = p;
        }
    }
    free(t->secchi); free(t);
}

uint64_t hash_kstr(const void *p) {
    const chiave_str_t *k = p; uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *s = (const unsigned char *)k->testo; *s != '\0'; ++s) {
        h ^= (uint64_t)(*s); h *= 1099511628211ULL;
    }
    return h;
}

bool uguali_kstr(const void *a, const void *b) {
    return strcmp(((const chiave_str_t *)a)->testo, ((const chiave_str_t *)b)->testo) == 0;
}

void distruggi_kstr(void *p) {
    chiave_str_t *k = p; if (k == nullptr) { return; }
    if (k->cont_dist != nullptr) { ++(*k->cont_dist); }
    free(k->testo); free(k);
}

chiave_str_t *crea_kstr(const char *s, size_t *c_cre, size_t *c_dis) {
    chiave_str_t *k = malloc(sizeof(*k));
    if (k == nullptr) { return nullptr; }
    k->testo = strdup(s); if (k->testo == nullptr) { free(k); return nullptr; }
    k->cont_dist = c_dis; ++(*c_cre); return k;
}

void distruggi_risorsa(void *p) {
    risorsa_t *r = p; if (r == nullptr) { return; }
    if (r->cont_dist != nullptr) { ++(*r->cont_dist); }
    free(r->etichetta); free(r);
}

risorsa_t *crea_risorsa(const char *et, int32_t pt, size_t *v_cre, size_t *v_dis) {
    risorsa_t *r = malloc(sizeof(*r)); if (r == nullptr) { return nullptr; }
    r->etichetta = strdup(et); if (r->etichetta == nullptr) { free(r); return nullptr; }
    r->punteggio = pt; r->cont_dist = v_dis; ++(*v_cre); return r;
}

int main(void) {
    size_t k_cre = 0, k_dis = 0, v_cre = 0, v_dis = 0;
    tab_ht_t *tab_prop = ht_crea(4, hash_kstr, uguali_kstr, distruggi_kstr, distruggi_risorsa);
    tab_ht_t *tab_alias = ht_crea(4, hash_kstr, uguali_kstr, distruggi_kstr, nullptr);
    if (tab_prop == nullptr || tab_alias == nullptr) { ht_distruggi(tab_alias); ht_distruggi(tab_prop); return EXIT_FAILURE; }
    char riga[256], cmd[16], a[48], b[48], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long pt = 0;
        if (strcmp(cmd, "PUT") == 0 && sscanf(riga, "PUT %47s %47s %lld %c", a, b, &pt, &extra) == 3) {
            chiave_str_t kq = {.testo = a, .cont_dist = nullptr};
            void *vecchio = ht_cerca(tab_prop, &kq);
            chiave_str_t *kh = crea_kstr(a, &k_cre, &k_dis);
            risorsa_t *rh = crea_risorsa(b, (int32_t)pt, &v_cre, &v_dis);
            int esito = (kh != nullptr && rh != nullptr) ? ht_inserisci(tab_prop, kh, rh) : -1;
            if (esito == -1) { distruggi_kstr(kh); distruggi_risorsa(rh); ht_distruggi(tab_alias); ht_distruggi(tab_prop); return EXIT_FAILURE; }
            if (esito == 0) { printf("PUT %s: AGGIORNATO (alias_invalidati=%zu)\n", a, ht_rimuovi_per_valore(tab_alias, vecchio)); }
            else { printf("PUT %s: INSERITO\n", a); }
        } else if (strcmp(cmd, "ALIAS") == 0 && sscanf(riga, "ALIAS %47s %47s %c", a, b, &extra) == 2) {
            chiave_str_t kq = {.testo = b, .cont_dist = nullptr}; void *val = ht_cerca(tab_prop, &kq);
            if (val == nullptr) { printf("ALIAS %s: ASSENTE %s\n", a, b); continue; }
            chiave_str_t *ka = crea_kstr(a, &k_cre, &k_dis);
            int esito = (ka != nullptr) ? ht_inserisci(tab_alias, ka, val) : -1;
            if (esito == -1) { distruggi_kstr(ka); ht_distruggi(tab_alias); ht_distruggi(tab_prop); return EXIT_FAILURE; }
            printf("ALIAS %s -> %s: %s\n", a, b, (esito == 1) ? "INSERITO" : "AGGIORNATO");
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %47s %c", a, &extra) == 1) {
            chiave_str_t kq = {.testo = a, .cont_dist = nullptr}; const risorsa_t *r = ht_cerca(tab_prop, &kq);
            if (r != nullptr) { printf("GET %s: %s (%" PRId32 ")\n", a, r->etichetta, r->punteggio); }
            else { printf("GET %s: NON TROVATO\n", a); }
        } else if (strcmp(cmd, "GET_ALIAS") == 0 && sscanf(riga, "GET_ALIAS %47s %c", a, &extra) == 1) {
            chiave_str_t kq = {.testo = a, .cont_dist = nullptr}; const risorsa_t *r = ht_cerca(tab_alias, &kq);
            if (r != nullptr) { printf("GET_ALIAS %s: %s (%" PRId32 ")\n", a, r->etichetta, r->punteggio); }
            else { printf("GET_ALIAS %s: NON TROVATO\n", a); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %47s %c", a, &extra) == 1) {
            chiave_str_t kq = {.testo = a, .cont_dist = nullptr}; void *val = ht_cerca(tab_prop, &kq);
            if (val == nullptr) { printf("DEL %s: NON TROVATO\n", a); }
            else { size_t inv = ht_rimuovi_per_valore(tab_alias, val); ht_rimuovi(tab_prop, &kq); printf("DEL %s: OK (alias_invalidati=%zu)\n", a, inv); }
        } else if (strcmp(cmd, "EXTRACT") == 0 && sscanf(riga, "EXTRACT %47s %c", a, &extra) == 1) {
            chiave_str_t kq = {.testo = a, .cont_dist = nullptr}; void *estr = nullptr;
            if (!ht_estrai(tab_prop, &kq, &estr)) { printf("EXTRACT %s: NON TROVATO\n", a); }
            else { size_t inv = ht_rimuovi_per_valore(tab_alias, estr); risorsa_t *r = estr; printf("EXTRACT %s: %s (%" PRId32 ") (alias_invalidati=%zu)\n", a, r->etichetta, r->punteggio, inv); distruggi_risorsa(r); }
        } else if (strcmp(cmd, "BILANCIO") == 0 && sscanf(riga, "BILANCIO %c", &extra) != 1) {
            printf("BILANCIO chiavi=%zu/%zu valori=%zu/%zu\n", k_cre, k_dis, v_cre, v_dis);
        } else { ht_distruggi(tab_alias); ht_distruggi(tab_prop); return EXIT_FAILURE; }
    }
    ht_distruggi(tab_alias); ht_distruggi(tab_prop);
    printf("FINE chiavi=%zu/%zu valori=%zu/%zu\n", k_cre, k_dis, v_cre, v_dis);
    return EXIT_SUCCESS;
}
```

La soluzione estende la tabella hash generica con due callback distruttore indipendenti (`d_chiave`, `d_valore`) per regolare il possesso della memoria. `tab_prop` possiede chiavi e valori, mentre `tab_alias` possiede solo le chiavi (`distruggi_kstr`) e prende in prestito i valori (`nullptr`). Su aggiornamento in `ht_inserisci`, vengono liberati il vecchio valore e la chiave ridondante evitando l'auto-assegnamento (`c->valore != valore`, `c->chiave != chiave`); se l'allocazione fallisce, il chiamante conserva il possesso di chiave e valore. `ht_estrai` scollega il nodo e trasferisce il valore al chiamante tramite `*val_out` senza distruggerlo, mentre `ht_rimuovi` invoca `ht_estrai(t, chiave, nullptr)`. Per evitare puntatori pendenti in `tab_alias`, `main` invalida gli alias collegati prima di aggiornare o rimuovere in `tab_prop` e distrugge `tab_alias` prima di `tab_prop`. Gli errori tipici sono dimenticare l'invalidazione degli alias su `PUT` di aggiornamento, invertire la distruzione delle tabelle o provocare doppia liberazione. Varianti con ricerca/rimozione iterativa in `ht_rimuovi_per_valore` sono valide se mantengono intatti i contatori.

## Capitolo 19 - Programmi su più file

### 19.1 - Modulo di aritmetica razionale su più file con separazione tra interfaccia e implementazione

**main.c**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "razionale.h"

int main(void) {
    char riga[256], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long n1 = 0, d1 = 0, n2 = 0, d2 = 0;
        if (strcmp(cmd, "NORM") == 0 && sscanf(riga, "NORM %lld %lld %c", &n1, &d1, &extra) == 2) {
            bool ok = false;
            razionale_t r = raz_crea((int64_t)n1, (int64_t)d1, &ok);
            if (!ok) { printf("ERRORE DENOMINATORE ZERO\n"); }
            else { raz_stampa(r); }
        } else if ((strcmp(cmd, "ADD") == 0 || strcmp(cmd, "MUL") == 0 || strcmp(cmd, "CMP") == 0) &&
                   sscanf(riga, "%*15s %lld %lld %lld %lld %c", &n1, &d1, &n2, &d2, &extra) == 4) {
            bool ok1 = false, ok2 = false;
            razionale_t a = raz_crea((int64_t)n1, (int64_t)d1, &ok1);
            razionale_t b = raz_crea((int64_t)n2, (int64_t)d2, &ok2);
            if (!ok1 || !ok2) {
                printf("ERRORE DENOMINATORE ZERO\n");
            } else if (strcmp(cmd, "ADD") == 0) {
                raz_stampa(raz_somma(a, b));
            } else if (strcmp(cmd, "MUL") == 0) {
                raz_stampa(raz_moltiplica(a, b));
            } else {
                printf("%d\n", raz_confronta(a, b));
            }
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

**razionale.c**

```c
#include "razionale.h"
#include <inttypes.h>
#include <stdio.h>

int64_t mcd_pos(int64_t a, int64_t b) {
    if (a < 0) { a = -a; }
    if (b < 0) { b = -b; }
    while (b != 0) {
        int64_t r = a % b;
        a = b;
        b = r;
    }
    return (a == 0) ? 1 : a;
}

razionale_t raz_crea(int64_t num, int64_t den, bool *ok) {
    if (den == 0) {
        if (ok != nullptr) { *ok = false; }
        return (razionale_t){.num = 0, .den = 1};
    }
    if (den < 0) {
        num = -num;
        den = -den;
    }
    if (num == 0) {
        den = 1;
    } else {
        int64_t g = mcd_pos(num, den);
        num /= g;
        den /= g;
    }
    if (ok != nullptr) { *ok = true; }
    return (razionale_t){.num = num, .den = den};
}

razionale_t raz_somma(razionale_t a, razionale_t b) {
    bool ok = false;
    return raz_crea(a.num * b.den + b.num * a.den, a.den * b.den, &ok);
}

razionale_t raz_moltiplica(razionale_t a, razionale_t b) {
    bool ok = false;
    return raz_crea(a.num * b.num, a.den * b.den, &ok);
}

int raz_confronta(razionale_t a, razionale_t b) {
    int64_t lhs = a.num * b.den;
    int64_t rhs = b.num * a.den;
    return (lhs > rhs) - (lhs < rhs);
}

void raz_stampa(razionale_t r) {
    if (r.den == 1) {
        printf("%" PRId64 "\n", r.num);
    } else {
        printf("%" PRId64 "/%" PRId64 "\n", r.num, r.den);
    }
}
```

**razionale.h**

```c
#include <stdint.h>

typedef struct razionale {
    int64_t num;
    int64_t den;
} razionale_t;

razionale_t raz_crea(int64_t num, int64_t den, bool *ok);
razionale_t raz_somma(razionale_t a, razionale_t b);
razionale_t raz_moltiplica(razionale_t a, razionale_t b);
int raz_confronta(razionale_t a, razionale_t b);
void raz_stampa(razionale_t r);
```

La soluzione separa interfaccia e implementazione su tre file (`razionale.h`, `razionale.c`, `main.c`) predisposti per la compilazione separata. Il file di intestazione `razionale.h` include `<stdint.h>` per restare autosufficiente ed espone soltanto la struct `razionale_t` e i prototipi; `razionale.c` include `"razionale.h"` come prima direttiva per verificare subito che l'header basti a se stesso e che le firme coincidano. In `raz_crea`, `den == 0` imposta `*ok = false`, mentre i denominatori negativi spostano il segno sul numeratore, lo zero si normalizza in `0/1` e l'algoritmo di Euclide riduce ai minimi termini. Gli studenti sbagliano spesso definendo le funzioni direttamente nel `.h` (errore di definizione multipla al collegatore), omettendo `<stdint.h>` in `razionale.h`, oppure dimenticando di normalizzare segno e zero. Sono valide varianti in cui `mcd_pos` è marcata `static` in `razionale.c` o in cui il calcolo di `raz_somma` usa direttamente `mcd_pos`, purché rispettino la separazione tra `.h` e `.c`.

### 19.2 - Architettura a diamante con protezioni di inclusione e configurazione tramite direttive del preprocessore

**main.c**

```c
#include <stdio.h>
#include <stdlib.h>
#include "misura.h"
#include "statistica.h"
#include "misura.h"

constexpr size_t MAX_MISURE = 64;

int main(void) {
#if defined(MISURA_H) && defined(STATISTICA_H)
    printf("Config: precisione=%d\n", LIVELLO_PRECISIONE);
#endif
    char riga[256], extra = '\0';
    int n_in = 0;
    double soglia = 0.0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %lf %c", &n_in, &soglia, &extra) != 2 ||
        n_in < 0 || (size_t)n_in > MAX_MISURE) {
        fprintf(stderr, "Errore: intestazione non valida.\n");
        return EXIT_FAILURE;
    }
    size_t n = (size_t)n_in;
    misura_t dati[MAX_MISURE] = {};
    for (size_t i = 0; i < n; ++i) {
        long long id = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%lld %lf %c", &id, &dati[i].valore, &extra) != 2 ||
            id < INT32_MIN || id > INT32_MAX) {
            fprintf(stderr, "Errore: misura non valida.\n");
            return EXIT_FAILURE;
        }
        dati[i].id = (int32_t)id;
    }
    riepilogo_t r = {};
    if (calcola_riepilogo(dati, n, &r)) {
        printf("Riepilogo (n=%zu): min=" FMT_VAL " max=" FMT_VAL " media=" FMT_VAL "\n",
               r.n, r.min, r.max, r.media);
    } else {
        printf("Riepilogo (n=0): nessun dato\n");
    }
    size_t anom = conta_anomalie(dati, n, soglia);
    printf("Anomalie (> " FMT_VAL "): %zu\n", soglia, anom);
    return EXIT_SUCCESS;
}
```

**misura.h**

```c
#ifndef MISURA_H
#define MISURA_H

#include <stdint.h>

#ifndef LIVELLO_PRECISIONE
#define LIVELLO_PRECISIONE 2
#endif

#if LIVELLO_PRECISIONE == 1
#define FMT_VAL "%.1f"
#elif LIVELLO_PRECISIONE == 2
#define FMT_VAL "%.2f"
#else
#define FMT_VAL "%.3f"
#endif

typedef struct misura {
    int32_t id;
    double valore;
} misura_t;

#endif
```

**statistica.c**

```c
#include "statistica.h"

bool calcola_riepilogo(const misura_t *arr, size_t n, riepilogo_t *out) {
    if (out == nullptr || n == 0 || arr == nullptr) {
        return false;
    }
    double mn = arr[0].valore;
    double mx = arr[0].valore;
    double somma = 0.0;
    for (size_t i = 0; i < n; ++i) {
        double v = arr[i].valore;
        if (v < mn) { mn = v; }
        if (v > mx) { mx = v; }
        somma += v;
    }
    *out = (riepilogo_t){.n = n, .min = mn, .max = mx, .media = somma / (double)n};
    return true;
}

#define TOLLERANZA_ANOMALIA 1e-9
size_t conta_anomalie(const misura_t *arr, size_t n, double soglia) {
    if (arr == nullptr || n == 0) { return 0; }
    size_t cont = 0;
    for (size_t i = 0; i < n; ++i) {
        if (arr[i].valore > soglia + TOLLERANZA_ANOMALIA) {
            ++cont;
        }
    }
    return cont;
}
#undef TOLLERANZA_ANOMALIA
```

**statistica.h**

```c
#ifndef STATISTICA_H
#define STATISTICA_H

#include <stddef.h>
#include "misura.h"

typedef struct riepilogo {
    size_t n;
    double min;
    double max;
    double media;
} riepilogo_t;

bool calcola_riepilogo(const misura_t *arr, size_t n, riepilogo_t *out);
size_t conta_anomalie(const misura_t *arr, size_t n, double soglia);

#endif
```

La soluzione organizza quattro file (`misura.h`, `statistica.h`, `statistica.c`, `main.c`) con una dipendenza a diamante risolta dalle protezioni di inclusione (`MISURA_H` e `STATISTICA_H`). In `misura.h`, `#ifndef LIVELLO_PRECISIONE` fornisce un valore predefinito sovrascrivibile da riga di comando e la catena `#if`/`#elif`/`#else`/`#endif` seleziona `FMT_VAL`, sfruttato per concatenazione di stringhe letterali nelle `printf` di `main.c`. In `statistica.c`, `#define TOLLERANZA_ANOMALIA` seguito da `#undef` limita la visibilità della macro alla sola `conta_anomalie`. In `main.c`, includere `misura.h` due volte (direttamente e tramite `statistica.h`) verifica le protezioni di inclusione e `defined(...)` controlla le macro presenti. Gli errori tipici degli studenti sono dimenticare la protezione di inclusione (ridefinizione di `struct misura`), usare nomi riservati come `_MISURA_H` o `__MISURA_H__`, oppure omettere `#undef`. È accettabile usare uno `switch` sul livello di precisione al posto della concatenazione di `FMT_VAL`, purché mantenga tutte le direttive richieste.

### 19.3 - Moduli con helper static omonimi, tabelle extern const e funzioni static inline / extern inline

**imposta.c**

```c
#include "imposta.h"

const int32_t ALIQUOTA_PREDEFINITA_MILLI = 220;

static int64_t applica_fattore(int64_t base, int32_t milli) {
    int64_t num = base * (int64_t)milli;
    int64_t quota = (num >= 0) ? ((num + 500) / 1000) : ((num - 500) / 1000);
    return base + quota;
}

int64_t calcola_lordo_cent(int64_t netto_cent, int32_t aliquota_milli) {
    int32_t aliq = (aliquota_milli < 0) ? ALIQUOTA_PREDEFINITA_MILLI : aliquota_milli;
    return applica_fattore(netto_cent, aliq);
}
```

**imposta.h**

```c
#ifndef IMPOSTA_H
#define IMPOSTA_H

#include <stdint.h>

extern const int32_t ALIQUOTA_PREDEFINITA_MILLI;

int64_t calcola_lordo_cent(int64_t netto_cent, int32_t aliquota_milli);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "imposta.h"
#include "valuta.h"

typedef int64_t (*clamp_fn)(int64_t, int64_t, int64_t);

int main(void) {
    clamp_fn fn_satura = satura_cent;
    char riga[256], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long a = 0, b = 0, c = 0;
        size_t cod = 0;
        if (strcmp(cmd, "EURO") == 0 && sscanf(riga, "EURO %lld %c", &a, &extra) == 1) {
            printf("EURO %lld -> %" PRId64 " cent\n", a, cent_da_euro((int64_t)a));
        } else if (strcmp(cmd, "CONV") == 0 && sscanf(riga, "CONV %lld %zu %c", &a, &cod, &extra) == 2) {
            int64_t ris = 0;
            if (converti_cent((int64_t)a, cod, &ris)) {
                printf("CONV %lld [%zu] -> %" PRId64 " cent\n", a, cod, ris);
            } else {
                printf("CONV ERRORE VALUTA %zu\n", cod);
            }
        } else if (strcmp(cmd, "IVA") == 0 && sscanf(riga, "IVA %lld %lld %c", &a, &b, &extra) == 2) {
            printf("IVA %lld -> %" PRId64 " cent\n", a, calcola_lordo_cent((int64_t)a, (int32_t)b));
        } else if (strcmp(cmd, "CLAMP") == 0 && sscanf(riga, "CLAMP %lld %lld %lld %c", &a, &b, &c, &extra) == 3 && b <= c) {
            printf("CLAMP -> %" PRId64 " cent\n", fn_satura((int64_t)a, (int64_t)b, (int64_t)c));
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

**valuta.c**

```c
#include "valuta.h"

const int32_t TASSI_MILLI[] = {1000, 1080, 860};
const size_t NUM_VALUTE = 3;

extern inline int64_t satura_cent(int64_t v, int64_t lo, int64_t hi);

static int64_t applica_fattore(int64_t base, int32_t milli) {
    int64_t num = base * (int64_t)milli;
    return (num >= 0) ? ((num + 500) / 1000) : ((num - 500) / 1000);
}

bool converti_cent(int64_t cent, size_t cod_valuta, int64_t *out) {
    if (out == nullptr || cod_valuta >= NUM_VALUTE) { return false; }
    *out = applica_fattore(cent, TASSI_MILLI[cod_valuta]);
    return true;
}
```

**valuta.h**

```c
#ifndef VALUTA_H
#define VALUTA_H

#include <stddef.h>
#include <stdint.h>

extern const int32_t TASSI_MILLI[];
extern const size_t NUM_VALUTE;

static inline int64_t cent_da_euro(int64_t euro) {
    return euro * 100;
}

inline int64_t satura_cent(int64_t v, int64_t lo, int64_t hi) {
    if (v < lo) { return lo; }
    if (v > hi) { return hi; }
    return v;
}

bool converti_cent(int64_t cent, size_t cod_valuta, int64_t *out);

#endif
```

La soluzione esercita su cinque file (`valuta.h`, `valuta.c`, `imposta.h`, `imposta.c`, `main.c`) il controllo del collegamento tra unità di traduzione. Le costanti condivise (`TASSI_MILLI`, `NUM_VALUTE`, `ALIQUOTA_PREDEFINITA_MILLI`) sono dichiarate `extern const` negli header e definite una sola volta nei rispettivi file `.c`. Sia `valuta.c` sia `imposta.c` definiscono una funzione privata `static applica_fattore` con lo stesso nome: grazie al collegamento interno imposto da `static`, il collegatore non segnala conflitti. Inoltre `valuta.h` distingue `cent_da_euro` (`static inline`, interna a ciascuna unità) da `satura_cent` (`inline` nell'header abbinata a `extern inline` in `valuta.c`), consentendo a `main.c` di prenderne l'indirizzo tramite `fn_satura = satura_cent`. Gli errori più probabili sono omettere `static` su una delle `applica_fattore`, dimenticare `extern inline` in `valuta.c` (simbolo non risolto al collegamento) o inizializzare le costanti `extern` dentro l'header. Varianti interne di arrotondamento sono valide se producono gli stessi centesimi.

### 19.4 - Buffer circolare a sovrascrittura incapsulato come tipo opaco

**anello.c**

```c
#include "anello.h"
#include <stdlib.h>

static constexpr size_t MAX_CAP_ANELLO = 64;

struct anello {
    int32_t *dati;
    size_t cap;
    size_t inizio;
    size_t len;
    size_t scartati;
};

anello_t *anello_crea(size_t cap) {
    if (cap < 1 || cap > MAX_CAP_ANELLO) { return nullptr; }
    anello_t *a = malloc(sizeof(*a));
    if (a == nullptr) { return nullptr; }
    a->dati = malloc(cap * sizeof(*a->dati));
    if (a->dati == nullptr) { free(a); return nullptr; }
    a->cap = cap;
    a->inizio = 0;
    a->len = 0;
    a->scartati = 0;
    return a;
}

void anello_distruggi(anello_t *a) {
    if (a == nullptr) { return; }
    free(a->dati);
    free(a);
}

bool anello_inserisci(anello_t *a, int32_t val, bool *sovrascritto) {
    if (a == nullptr) { return false; }
    if (a->len == a->cap) {
        a->dati[a->inizio] = val;
        a->inizio = (a->inizio + 1) % a->cap;
        ++a->scartati;
        if (sovrascritto != nullptr) { *sovrascritto = true; }
    } else {
        a->dati[(a->inizio + a->len) % a->cap] = val;
        ++a->len;
        if (sovrascritto != nullptr) { *sovrascritto = false; }
    }
    return true;
}

bool anello_estrai(anello_t *a, int32_t *out) {
    if (a == nullptr || a->len == 0) { return false; }
    if (out != nullptr) { *out = a->dati[a->inizio]; }
    a->inizio = (a->inizio + 1) % a->cap;
    --a->len;
    return true;
}

bool anello_leggi_i(const anello_t *a, size_t idx, int32_t *out) {
    if (a == nullptr || out == nullptr || idx >= a->len) { return false; }
    *out = a->dati[(a->inizio + idx) % a->cap];
    return true;
}

void anello_svuota(anello_t *a) {
    if (a == nullptr) { return; }
    a->inizio = 0;
    a->len = 0;
}

size_t anello_len(const anello_t *a) { return (a != nullptr) ? a->len : 0; }
size_t anello_cap(const anello_t *a) { return (a != nullptr) ? a->cap : 0; }
size_t anello_scartati(const anello_t *a) { return (a != nullptr) ? a->scartati : 0; }
```

**anello.h**

```c
#ifndef ANELLO_H
#define ANELLO_H

#include <stddef.h>
#include <stdint.h>

typedef struct anello anello_t;

anello_t *anello_crea(size_t cap);
void anello_distruggi(anello_t *a);
bool anello_inserisci(anello_t *a, int32_t val, bool *sovrascritto);
bool anello_estrai(anello_t *a, int32_t *out);
bool anello_leggi_i(const anello_t *a, size_t idx, int32_t *out);
void anello_svuota(anello_t *a);
size_t anello_len(const anello_t *a);
size_t anello_cap(const anello_t *a);
size_t anello_scartati(const anello_t *a);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "anello.h"

int main(void) {
    anello_t *invalido = anello_crea(0);
    anello_distruggi(invalido);
    char riga[256], cmd[16], extra = '\0';
    int cap_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
        sscanf(riga, "%d %c", &cap_in, &extra) != 1 || cap_in < 1) {
        return EXIT_FAILURE;
    }
    anello_t *a = anello_crea((size_t)cap_in);
    if (a == nullptr) { return EXIT_FAILURE; }
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long v = 0;
        size_t idx = 0;
        if (strcmp(cmd, "PUSH") == 0 && sscanf(riga, "PUSH %lld %c", &v, &extra) == 1 && v >= INT32_MIN && v <= INT32_MAX) {
            bool sovr = false;
            anello_inserisci(a, (int32_t)v, &sovr);
            if (sovr) { printf("PUSH %" PRId32 " (sovrascritto, len=%zu)\n", (int32_t)v, anello_len(a)); }
            else { printf("PUSH %" PRId32 " (len=%zu)\n", (int32_t)v, anello_len(a)); }
        } else if (strcmp(cmd, "POP") == 0 && sscanf(riga, "POP %c", &extra) != 1) {
            int32_t x = 0;
            if (anello_estrai(a, &x)) { printf("POP: %" PRId32 "\n", x); }
            else { printf("POP: VUOTO\n"); }
        } else if (strcmp(cmd, "PEEK") == 0 && sscanf(riga, "PEEK %zu %c", &idx, &extra) == 1) {
            int32_t x = 0;
            if (anello_leggi_i(a, idx, &x)) { printf("PEEK[%zu]: %" PRId32 "\n", idx, x); }
            else { printf("PEEK[%zu]: FUORI LIMITI\n", idx); }
        } else if (strcmp(cmd, "CLEAR") == 0 && sscanf(riga, "CLEAR %c", &extra) != 1) {
            anello_svuota(a); printf("CLEAR\n");
        } else if (strcmp(cmd, "STAT") == 0 && sscanf(riga, "STAT %c", &extra) != 1) {
            printf("STAT len=%zu cap=%zu scartati=%zu\n", anello_len(a), anello_cap(a), anello_scartati(a));
        } else if (strcmp(cmd, "DUMP") == 0 && sscanf(riga, "DUMP %c", &extra) != 1) {
            printf("DUMP (%zu/%zu):", anello_len(a), anello_cap(a));
            if (anello_len(a) == 0) { printf(" (vuoto)\n"); }
            else {
                for (size_t i = 0; i < anello_len(a); ++i) {
                    int32_t x = 0; anello_leggi_i(a, i, &x); printf(" %" PRId32, x);
                }
                printf("\n");
            }
        } else { anello_distruggi(a); return EXIT_FAILURE; }
    }
    anello_distruggi(a);
    return EXIT_SUCCESS;
}
```

La soluzione incapsula il buffer circolare come tipo opaco: `anello.h` espone solo la dichiarazione incompleta `typedef struct anello anello_t;` e i prototipi, mentre `struct anello` (con `dati`, `cap`, `inizio`, `len`, `scartati`) rimane privata in `anello.c`. Così `main.c` opera esclusivamente tramite `anello_t *` e il compilatore impedisce sia `sizeof(anello_t)` sia l'accesso diretto ai campi. `anello_crea` valida `cap` e ripulisce `a` se l'allocazione di `dati` fallisce; `anello_distruggi` gestisce `nullptr`; `anello_inserisci` sovrascrive la posizione `inizio` quando `len == cap`, avanzando `inizio` e incrementando `scartati`. Gli errori più frequenti degli studenti sono lasciare visibili i campi di `struct anello` nell'header, dimenticare il controllo `a == nullptr` in `anello_distruggi` o `anello_svuota`, oppure non incrementare `scartati` alla sovrascrittura. Sono accettabili varianti con un indice di scrittura separato al posto di `(inizio + len) % cap`, purché `anello.h` resti strettamente opaco.

### 19.5 - Libreria opaca tabella_hash su più file con doppio indice (proprietario e in prestito)

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "tabella_hash.h"

typedef struct studente { int32_t matricola; char *nome; int32_t voto; size_t *cont_dist; } studente_t;
typedef struct ctx_media { int64_t somma; size_t n; } ctx_media_t;

static uint64_t hash_i32(const void *p) {
    uint64_t x = (uint32_t)(*(const int32_t *)p);
    x ^= x >> 30; x *= 0xbf58476d1ce4e5b9ULL; x ^= x >> 27; x *= 0x94d049bb133111ebULL; return x ^ (x >> 31);
}

static bool uguali_i32(const void *a, const void *b) { return *(const int32_t *)a == *(const int32_t *)b; }

static void distruggi_studente(void *p) {
    studente_t *s = p; if (s == nullptr) { return; }
    if (s->cont_dist != nullptr) { ++(*s->cont_dist); }
    free(s->nome); free(s);
}

static void somma_voti(const void *k, void *v, void *ctx) {
    (void)k; ctx_media_t *cm = ctx; cm->somma += ((const studente_t *)v)->voto; ++cm->n;
}

int main(void) {
    size_t creati = 0, distrutti = 0;
    tabella_hash_t *per_mat = ht_crea(&(ht_config_t){
        .cap_iniziale = 4, .hash = hash_i32, .uguali = uguali_i32,
        .distruggi_chiave = free, .distruggi_valore = distruggi_studente});
    tabella_hash_t *per_nome = ht_crea(&(ht_config_t){
        .cap_iniziale = 4, .hash = ht_hash_stringa, .uguali = ht_uguali_stringa,
        .distruggi_chiave = free});
    if (per_mat == nullptr || per_nome == nullptr) { ht_distruggi(per_nome); ht_distruggi(per_mat); return EXIT_FAILURE; }
    char riga[256], cmd[16], nome[48], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long mat = 0, voto = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %lld %47s %lld %c", &mat, nome, &voto, &extra) == 3) {
            int32_t m32 = (int32_t)mat;
            studente_t *vecchio = ht_cerca(per_mat, &m32);
            if (vecchio != nullptr) { ht_rimuovi(per_nome, vecchio->nome); }
            int32_t *km = malloc(sizeof(*km)); char *kn = strdup(nome); studente_t *s = malloc(sizeof(*s));
            if (km == nullptr || kn == nullptr || s == nullptr) { free(km); free(kn); free(s); ht_distruggi(per_nome); ht_distruggi(per_mat); return EXIT_FAILURE; }
            s->nome = strdup(nome);
            if (s->nome == nullptr) { free(km); free(kn); free(s); ht_distruggi(per_nome); ht_distruggi(per_mat); return EXIT_FAILURE; }
            *km = m32; s->matricola = m32; s->voto = (int32_t)voto; s->cont_dist = &distrutti; ++creati;
            ht_esito_t es = ht_inserisci(per_mat, km, s);
            if (es == HT_ERRORE || ht_inserisci(per_nome, kn, s) == HT_ERRORE) {
                if (es == HT_ERRORE) { free(km); distruggi_studente(s); }
                free(kn); ht_distruggi(per_nome); ht_distruggi(per_mat); return EXIT_FAILURE;
            }
            printf("ADD %" PRId32 ": %s\n", m32, (es == HT_INSERITO) ? "INSERITO" : "AGGIORNATO");
        } else if (strcmp(cmd, "BY_ID") == 0 && sscanf(riga, "BY_ID %lld %c", &mat, &extra) == 1) {
            int32_t m32 = (int32_t)mat; const studente_t *s = ht_cerca(per_mat, &m32);
            if (s != nullptr) { printf("ID %" PRId32 ": %s (%" PRId32 ")\n", m32, s->nome, s->voto); }
            else { printf("ID %" PRId32 ": NON TROVATO\n", m32); }
        } else if (strcmp(cmd, "BY_NAME") == 0 && sscanf(riga, "BY_NAME %47s %c", nome, &extra) == 1) {
            const studente_t *s = ht_cerca(per_nome, nome);
            if (s != nullptr) { printf("NAME %s: #%" PRId32 " (%" PRId32 ")\n", nome, s->matricola, s->voto); }
            else { printf("NAME %s: NON TROVATO\n", nome); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %lld %c", &mat, &extra) == 1) {
            int32_t m32 = (int32_t)mat; void *estr = nullptr;
            if (!ht_estrai(per_mat, &m32, &estr)) { printf("DEL %" PRId32 ": NON TROVATO\n", m32); }
            else { studente_t *s = estr; ht_rimuovi(per_nome, s->nome); distruggi_studente(s); printf("DEL %" PRId32 ": OK\n", m32); }
        } else if (strcmp(cmd, "MEDIA") == 0 && sscanf(riga, "MEDIA %c", &extra) != 1) {
            ctx_media_t cm = {}; ht_visita(per_mat, somma_voti, &cm);
            double media = (cm.n > 0) ? ((double)cm.somma / (double)cm.n) : 0.0;
            printf("MEDIA (len=%zu, cap=%zu): %.2f\n", ht_len(per_mat), ht_cap(per_mat), media);
        } else { ht_distruggi(per_nome); ht_distruggi(per_mat); return EXIT_FAILURE; }
    }
    ht_distruggi(per_nome); ht_distruggi(per_mat);
    printf("FINE creati=%zu distrutti=%zu\n", creati, distrutti);
    return EXIT_SUCCESS;
}
```

**tabella_hash.c**

```c
#include "tabella_hash.h"
#include <stdlib.h>
#include <string.h>

typedef struct nodo_ht {
    void *chiave; void *valore; uint64_t hash; struct nodo_ht *prox;
} nodo_ht_t;

struct tabella_hash {
    nodo_ht_t **secchi; size_t cap; size_t len;
    ht_hash_fn hash; ht_uguali_fn uguali;
    ht_distruggi_fn d_chiave; ht_distruggi_fn d_valore;
};

static bool ht_ridimensiona(tabella_hash_t *t, size_t nuova_cap) {
    if (nuova_cap == 0 || nuova_cap > SIZE_MAX / sizeof(*t->secchi)) { return false; }
    nodo_ht_t **nuovi = malloc(nuova_cap * sizeof(*nuovi));
    if (nuovi == nullptr) { return false; }
    for (size_t i = 0; i < nuova_cap; ++i) { nuovi[i] = nullptr; }
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_ht_t *p = c->prox; size_t idx = (size_t)(c->hash % nuova_cap);
            c->prox = nuovi[idx]; nuovi[idx] = c; c = p;
        }
    }
    free(t->secchi); t->secchi = nuovi; t->cap = nuova_cap;
    return true;
}

tabella_hash_t *ht_crea(const ht_config_t *cfg) {
    if (cfg == nullptr || cfg->hash == nullptr || cfg->uguali == nullptr) { return nullptr; }
    size_t cap = (cfg->cap_iniziale > 0) ? cfg->cap_iniziale : 8;
    tabella_hash_t *t = malloc(sizeof(*t));
    if (t == nullptr) { return nullptr; }
    t->secchi = malloc(cap * sizeof(*t->secchi));
    if (t->secchi == nullptr) { free(t); return nullptr; }
    for (size_t i = 0; i < cap; ++i) { t->secchi[i] = nullptr; }
    t->cap = cap; t->len = 0; t->hash = cfg->hash; t->uguali = cfg->uguali;
    t->d_chiave = cfg->distruggi_chiave; t->d_valore = cfg->distruggi_valore;
    return t;
}

void ht_distruggi(tabella_hash_t *t) {
    if (t == nullptr) { return; }
    for (size_t i = 0; i < t->cap; ++i) {
        nodo_ht_t *c = t->secchi[i];
        while (c != nullptr) {
            nodo_ht_t *p = c->prox;
            if (t->d_chiave != nullptr) { t->d_chiave(c->chiave); }
            if (t->d_valore != nullptr) { t->d_valore(c->valore); }
            free(c); c = p;
        }
    }
    free(t->secchi); free(t);
}

ht_esito_t ht_inserisci(tabella_hash_t *t, void *chiave, void *valore) {
    if (t == nullptr || chiave == nullptr) { return HT_ERRORE; }
    uint64_t h = t->hash(chiave); size_t idx = (size_t)(h % t->cap);
    for (nodo_ht_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) {
            if (t->d_valore != nullptr && c->valore != valore) { t->d_valore(c->valore); }
            c->valore = valore;
            if (t->d_chiave != nullptr && c->chiave != chiave) { t->d_chiave(chiave); }
            return HT_AGGIORNATO;
        }
    }
    if ((t->len + 1) * 4 > t->cap * 3) {
        if (!ht_ridimensiona(t, t->cap * 2)) { return HT_ERRORE; }
        idx = (size_t)(h % t->cap);
    }
    nodo_ht_t *n = malloc(sizeof(*n)); if (n == nullptr) { return HT_ERRORE; }
    *n = (nodo_ht_t){.chiave = chiave, .valore = valore, .hash = h, .prox = t->secchi[idx]};
    t->secchi[idx] = n; ++t->len;
    return HT_INSERITO;
}

void *ht_cerca(const tabella_hash_t *t, const void *chiave) {
    if (t == nullptr || chiave == nullptr) { return nullptr; }
    uint64_t h = t->hash(chiave); size_t idx = (size_t)(h % t->cap);
    for (const nodo_ht_t *c = t->secchi[idx]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) { return c->valore; }
    }
    return nullptr;
}

bool ht_estrai(tabella_hash_t *t, const void *chiave, void **val_out) {
    if (t == nullptr || chiave == nullptr) { return false; }
    uint64_t h = t->hash(chiave); size_t idx = (size_t)(h % t->cap);
    nodo_ht_t **cur = &t->secchi[idx];
    while (*cur != nullptr && ((*cur)->hash != h || !t->uguali((*cur)->chiave, chiave))) {
        cur = &(*cur)->prox;
    }
    if (*cur == nullptr) { return false; }
    nodo_ht_t *d = *cur; *cur = d->prox;
    if (t->d_chiave != nullptr) { t->d_chiave(d->chiave); }
    if (val_out != nullptr) { *val_out = d->valore; }
    else if (t->d_valore != nullptr) { t->d_valore(d->valore); }
    free(d); --t->len;
    return true;
}

bool ht_rimuovi(tabella_hash_t *t, const void *chiave) { return ht_estrai(t, chiave, nullptr); }

void ht_visita(const tabella_hash_t *t, ht_visita_fn fn, void *ctx) {
    if (t == nullptr || fn == nullptr) { return; }
    for (size_t i = 0; i < t->cap; ++i) {
        for (const nodo_ht_t *c = t->secchi[i]; c != nullptr; c = c->prox) { fn(c->chiave, c->valore, ctx); }
    }
}

size_t ht_len(const tabella_hash_t *t) { return (t != nullptr) ? t->len : 0; }
size_t ht_cap(const tabella_hash_t *t) { return (t != nullptr) ? t->cap : 0; }

uint64_t ht_hash_stringa(const void *chiave) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *p = chiave; *p != '\0'; ++p) { h ^= (uint64_t)(*p); h *= 1099511628211ULL; }
    return h;
}

bool ht_uguali_stringa(const void *a, const void *b) { return strcmp(a, b) == 0; }
```

**tabella_hash.h**

```c
#ifndef TABELLA_HASH_H
#define TABELLA_HASH_H

#include <stddef.h>
#include <stdint.h>

typedef struct tabella_hash tabella_hash_t;
typedef uint64_t (*ht_hash_fn)(const void *chiave);
typedef bool (*ht_uguali_fn)(const void *a, const void *b);
typedef void (*ht_distruggi_fn)(void *ptr);
typedef void (*ht_visita_fn)(const void *chiave, void *valore, void *ctx);

typedef enum ht_esito { HT_ERRORE = -1, HT_AGGIORNATO = 0, HT_INSERITO = 1 } ht_esito_t;

typedef struct ht_config {
    size_t cap_iniziale;
    ht_hash_fn hash;
    ht_uguali_fn uguali;
    ht_distruggi_fn distruggi_chiave;
    ht_distruggi_fn distruggi_valore;
} ht_config_t;

tabella_hash_t *ht_crea(const ht_config_t *cfg);
void ht_distruggi(tabella_hash_t *t);
ht_esito_t ht_inserisci(tabella_hash_t *t, void *chiave, void *valore);
void *ht_cerca(const tabella_hash_t *t, const void *chiave);
bool ht_rimuovi(tabella_hash_t *t, const void *chiave);
bool ht_estrai(tabella_hash_t *t, const void *chiave, void **val_out);
void ht_visita(const tabella_hash_t *t, ht_visita_fn fn, void *ctx);
size_t ht_len(const tabella_hash_t *t);
size_t ht_cap(const tabella_hash_t *t);
uint64_t ht_hash_stringa(const void *chiave);
bool ht_uguali_stringa(const void *a, const void *b);

#endif
```

La soluzione realizza la tabella hash generica come tipo opaco su `tabella_hash.h` e `tabella_hash.c`: `nodo_ht_t`, `struct tabella_hash` e `ht_ridimensiona` restano completamente nascosti in `tabella_hash.c`, mentre l'header dichiara `tabella_hash_t`, l'enum `ht_esito_t` e `ht_config_t` (i cui campi omessi negli inizializzatori designati valgono automaticamente `nullptr`). In `main.c`, `per_mat` possiede chiavi `int32_t *` e valori `studente_t *`, mentre `per_nome` possiede solo le chiavi stringa e riceve i valori in prestito. Su aggiornamento (`ADD`) o eliminazione (`DEL`), `main.c` rimuove prima il vecchio alias da `per_nome`, usa `ht_estrai` per recuperare lo studente prima di liberarlo e infine chiama `ht_distruggi(per_nome)` prima di `ht_distruggi(per_mat)` per evitare puntatori pendenti. Gli errori tipici sono dimenticare di rimuovere il vecchio nome su `ADD` di aggiornamento, invertire l'ordine di distruzione delle tabelle o perdere memoria in `ADD` su allocazione parziale. Varianti che memorizzano le chiavi stringa direttamente nella struct di supporto sono valide se il bilancio finale coincide.

## Capitolo 20 - File e dati binari

### 20.1 - Generatore di ricevute testuali con aggiornamento sicuro tramite rename e remove

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t MAX_VOCI = 64;
constexpr size_t MAX_NOTE = 16;

typedef struct voce {
    char nome[32];
    int qty;
    long long prezzo_cent;
} voce_t;

static bool scrivi_ricevuta(const char *path_tmp, const voce_t *voci, size_t n_voci) {
    FILE *fp = fopen(path_tmp, "w");
    if (fp == nullptr) { return false; }
    bool ok = (fputs("=== RICEVUTA ===\n", fp) != EOF);
    long long totale = 0;
    if (n_voci == 0) {
        ok = ok && (fputs("Nessuna voce.\n", fp) != EOF);
    } else {
        for (size_t i = 0; i < n_voci && ok; ++i) {
            long long sub = (long long)voci[i].qty * voci[i].prezzo_cent;
            totale += sub;
            ok = (fprintf(fp, "%s x%d = %lld.%02lld\n", voci[i].nome, voci[i].qty, sub / 100, sub % 100) >= 0);
        }
    }
    for (int i = 0; i < 16 && ok; ++i) {
        ok = (fputc('-', fp) != EOF);
    }
    ok = ok && (fputc('\n', fp) != EOF);
    ok = ok && (fprintf(fp, "Totale: %lld.%02lld\n", totale / 100, totale % 100) >= 0);
    ok = ok && (fflush(fp) == 0) && (ferror(fp) == 0);
    if (fclose(fp) != 0) { ok = false; }
    return ok;
}

static bool aggiungi_note(const char *path, char note[MAX_NOTE][128], size_t n_note) {
    if (n_note == 0) { return true; }
    FILE *fp = fopen(path, "a");
    if (fp == nullptr) { return false; }
    bool ok = (fputs("Note:\n", fp) != EOF);
    for (size_t i = 0; i < n_note && ok; ++i) {
        ok = (fprintf(fp, "- %s\n", note[i]) >= 0);
    }
    if (fclose(fp) != 0) { ok = false; }
    return ok;
}

int main(void) {
    const char *file_tmp = "ricevuta_20_1.tmp";
    const char *file_fin = "ricevuta_20_1.txt";
    voce_t voci[MAX_VOCI] = {};
    char note[MAX_NOTE][128] = {};
    size_t n_voci = 0, n_note = 0;
    char riga[256], cmd[16], extra = '\0';

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "VOCE") == 0) {
            voce_t v = {};
            if (n_voci >= MAX_VOCI ||
                sscanf(riga, "VOCE %31s %d %lld %c", v.nome, &v.qty, &v.prezzo_cent, &extra) != 3 ||
                v.qty < 1 || v.qty > 1000 || v.prezzo_cent < 0 || v.prezzo_cent > 1000000) {
                fprintf(stderr, "Errore: voce non valida.\n");
                return EXIT_FAILURE;
            }
            voci[n_voci++] = v;
        } else if (strcmp(cmd, "NOTA") == 0) {
            const char *p = riga + 4;
            while (*p == ' ' || *p == '\t') { ++p; }
            size_t len = strlen(p);
            while (len > 0 && (p[len - 1] == '\n' || p[len - 1] == '\r')) { --len; }
            if (n_note >= MAX_NOTE || len == 0 || len >= sizeof(note[0])) {
                fprintf(stderr, "Errore: nota non valida.\n");
                return EXIT_FAILURE;
            }
            memcpy(note[n_note], p, len);
            note[n_note][len] = '\0';
            ++n_note;
        } else {
            fprintf(stderr, "Errore: comando sconosciuto.\n");
            return EXIT_FAILURE;
        }
    }
    if (!scrivi_ricevuta(file_tmp, voci, n_voci) || rename(file_tmp, file_fin) != 0 ||
        !aggiungi_note(file_fin, note, n_note)) {
        remove(file_tmp);
        remove(file_fin);
        fprintf(stderr, "Errore di scrittura file.\n");
        return EXIT_FAILURE;
    }
    FILE *in = fopen(file_fin, "r");
    if (in == nullptr) {
        remove(file_fin);
        return EXIT_FAILURE;
    }
    while (fgets(riga, (int)sizeof(riga), in) != nullptr) {
        fputs(riga, stdout);
    }
    bool err = (ferror(in) != 0);
    fclose(in);
    if (err || remove(file_fin) != 0) {
        fprintf(stderr, "Errore di lettura o rimozione.\n");
        return EXIT_FAILURE;
    }
    printf("Archivio rimosso: OK\n");
    return EXIT_SUCCESS;
}
```

La soluzione costruisce una ricevuta su file di testo seguendo lo schema scrittura su file temporaneo, verifica di svuotamento, rinomina con `rename` e riapertura controllata. `scrivi_ricevuta` apre `ricevuta_20_1.tmp` in modalità `"w"`, scrive intestazione e voci con `fputs` e `fprintf`, traccia la riga separatrice con `fputc` e controlla `fflush`, `ferror` e il ritorno di `fclose` (essenziale perché errori di disco emergono spesso solo allo svuotamento finale). Dopo `rename` verso `ricevuta_20_1.txt`, `aggiungi_note` apre in modalità `"a"` per accodare le note senza cancellare le voci già scritte. Infine `main` rilegge il file in `"r"` con `fgets` e `fputs`, verifica `ferror(in)` e lo elimina con `remove`. Gli errori più probabili degli studenti sono ignorare il valore restituito da `fclose`, usare `"w"` invece di `"a"` per le note o dimenticare `remove` nei percorsi di errore. Varianti con `snprintf` o una funzione unica parametrizzata sono valide se rispettano il temporaneo, `rename` e la pulizia.

### 20.2 - Analizzatore di file di log con gestione delle righe lunghe e diagnostica feof/ferror/clearerr

```c
#include <ctype.h>
#include <errno.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static bool parsa_intero(const char *s, long *out) {
    if (s == nullptr || *s == '\0' || isspace((unsigned char)*s)) { return false; }
    char *end = nullptr;
    errno = 0;
    long v = strtol(s, &end, 10);
    if (errno == ERANGE || end == s || *end != '\0') { return false; }
    *out = v;
    return true;
}

static bool parsa_record(char *riga, int *livello, long long *durata) {
    char *p1 = strchr(riga, ';');
    if (p1 == nullptr) { return false; }
    char *p2 = strchr(p1 + 1, ';');
    if (p2 == nullptr || strchr(p2 + 1, ';') != nullptr) { return false; }
    *p1 = '\0';
    *p2 = '\0';
    if (strcmp(riga, "INFO") == 0) { *livello = 0; }
    else if (strcmp(riga, "WARN") == 0) { *livello = 1; }
    else if (strcmp(riga, "ERR") == 0) { *livello = 2; }
    else { return false; }
    long cod = 0, dur = 0;
    if (!parsa_intero(p1 + 1, &cod) || cod < INT32_MIN || cod > INT32_MAX) { return false; }
    if (!parsa_intero(p2 + 1, &dur) || dur < 0) { return false; }
    *durata = (long long)dur;
    return true;
}

int main(void) {
    const char *path = "log_20_2.txt";
    FILE *out = fopen(path, "w");
    if (out == nullptr) { return EXIT_FAILURE; }
    int ch = 0;
    while ((ch = fgetc(stdin)) != EOF) {
        if (fputc(ch, out) == EOF) { fclose(out); remove(path); return EXIT_FAILURE; }
    }
    if (ferror(stdin) != 0 || fclose(out) != 0) { remove(path); return EXIT_FAILURE; }

    FILE *fp = fopen(path, "r");
    if (fp == nullptr) { remove(path); return EXIT_FAILURE; }
    size_t c_liv[3] = {0, 0, 0};
    size_t ignorate = 0, malformate = 0, troncate = 0;
    long long somma_durata = 0;
    char buf[32];
    while (fgets(buf, (int)sizeof(buf), fp) != nullptr) {
        size_t len = strlen(buf);
        bool ha_nl = (len > 0 && buf[len - 1] == '\n');
        if (!ha_nl && len == sizeof(buf) - 1) {
            int extra = fgetc(fp);
            if (extra != EOF && extra != '\n') {
                while (extra != EOF && extra != '\n') { extra = fgetc(fp); }
                ++troncate;
                continue;
            }
        }
        while (len > 0 && (buf[len - 1] == '\n' || buf[len - 1] == '\r')) { buf[--len] = '\0'; }
        size_t pos = 0;
        while (buf[pos] != '\0' && isspace((unsigned char)buf[pos])) { ++pos; }
        if (buf[pos] == '\0' || buf[pos] == '#') { ++ignorate; continue; }
        int liv = 0;
        long long dur = 0;
        if (parsa_record(buf + pos, &liv, &dur)) {
            ++c_liv[liv];
            somma_durata += dur;
        } else {
            ++malformate;
        }
    }
    printf("Stato fine lettura: EOF=%d ERR=%d\n", (feof(fp) != 0) ? 1 : 0, (ferror(fp) != 0) ? 1 : 0);
    (void)fputc('X', fp);
    printf("Dopo scrittura su sola lettura: ERR=%d\n", (ferror(fp) != 0) ? 1 : 0);
    clearerr(fp);
    printf("Dopo clearerr: EOF=%d ERR=%d\n", (feof(fp) != 0) ? 1 : 0, (ferror(fp) != 0) ? 1 : 0);
    fclose(fp);
    if (remove(path) != 0) { return EXIT_FAILURE; }
    size_t valide = c_liv[0] + c_liv[1] + c_liv[2];
    printf("Valide: %zu (INFO=%zu WARN=%zu ERR=%zu) Durata=%lld ms\n", valide, c_liv[0], c_liv[1], c_liv[2], somma_durata);
    printf("Ignorate: %zu Malformate: %zu Troncate: %zu\n", ignorate, malformate, troncate);
    return EXIT_SUCCESS;
}
```

La soluzione copia `stdin` su `log_20_2.txt` salvando il ritorno di `fgetc` in `int` (mai `char`, per distinguere `EOF` da ogni byte) e rilegge il file con `fgets` su un buffer di 32 byte controllando il risultato della chiamata invece di `while (!feof(fp))`. Per gestire correttamente le righe lunghe, quando manca `'\n'` e `len == sizeof(buf) - 1`, un `fgetc` controlla se il carattere successivo non è né `'\n'` né `EOF`: solo allora scarta il resto della riga e incrementa `troncate`, evitando falsi positivi sulle righe lunghe esattamente 31 caratteri. Al termine verifica `feof` e `ferror`, provoca un errore con `fputc('X', fp)` sullo stream in sola lettura e lo azzera con `clearerr`. Gli studenti sbagliano spesso scrivendo `while (!feof(fp))`, usando `char` per `fgetc` o contando come troncata una riga di 31 caratteri più `'\n'`. Varianti di parsing con `sscanf` anziché `strtol` vanno accettate solo se verificano overflow ed eventuali caratteri residui.

### 20.3 - Compressore e decompressore binario RLE a blocchi con fread e fwrite

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

constexpr size_t DIM_BLOCCO = 16;

static bool comprimi_rle(const char *src, const char *dst, size_t *byte_orig, size_t *byte_comp) {
    FILE *fin = fopen(src, "rb");
    FILE *fout = fopen(dst, "wb");
    if (fin == nullptr || fout == nullptr) {
        if (fin != nullptr) { fclose(fin); }
        if (fout != nullptr) { fclose(fout); }
        return false;
    }
    uint8_t buf[DIM_BLOCCO];
    bool attivo = false;
    uint8_t val = 0, cnt = 0;
    size_t tot_in = 0, tot_out = 0;
    bool ok = true;
    size_t letti = 0;
    while (ok && (letti = fread(buf, 1, sizeof(buf), fin)) > 0) {
        tot_in += letti;
        for (size_t i = 0; i < letti && ok; ++i) {
            if (!attivo) {
                val = buf[i]; cnt = 1; attivo = true;
            } else if (buf[i] == val && cnt < 255) {
                ++cnt;
            } else {
                uint8_t coppia[2] = {cnt, val};
                ok = (fwrite(coppia, 1, 2, fout) == 2);
                tot_out += 2;
                val = buf[i]; cnt = 1;
            }
        }
    }
    if (ok && ferror(fin) != 0) { ok = false; }
    if (ok && attivo) {
        uint8_t coppia[2] = {cnt, val};
        ok = (fwrite(coppia, 1, 2, fout) == 2);
        tot_out += 2;
    }
    if (fclose(fin) != 0) { ok = false; }
    if (fclose(fout) != 0) { ok = false; }
    if (ok) { *byte_orig = tot_in; *byte_comp = tot_out; }
    return ok;
}

static bool decomprimi_rle(const char *src, const char *dst) {
    FILE *fin = fopen(src, "rb");
    FILE *fout = fopen(dst, "wb");
    if (fin == nullptr || fout == nullptr) {
        if (fin != nullptr) { fclose(fin); }
        if (fout != nullptr) { fclose(fout); }
        return false;
    }
    uint8_t buf[DIM_BLOCCO], espanso[255];
    bool ok = true;
    size_t letti = 0;
    while (ok && (letti = fread(buf, 1, sizeof(buf), fin)) > 0) {
        if ((letti % 2) != 0) { ok = false; break; }
        for (size_t i = 0; i < letti && ok; i += 2) {
            if (buf[i] == 0) { ok = false; break; }
            memset(espanso, buf[i + 1], buf[i]);
            ok = (fwrite(espanso, 1, buf[i], fout) == buf[i]);
        }
    }
    if (ok && ferror(fin) != 0) { ok = false; }
    if (fclose(fin) != 0) { ok = false; }
    if (fclose(fout) != 0) { ok = false; }
    return ok;
}

static bool file_identici(const char *a, const char *b) {
    FILE *fa = fopen(a, "rb");
    FILE *fb = fopen(b, "rb");
    if (fa == nullptr || fb == nullptr) {
        if (fa != nullptr) { fclose(fa); }
        if (fb != nullptr) { fclose(fb); }
        return false;
    }
    uint8_t ba[DIM_BLOCCO], bb[DIM_BLOCCO];
    bool uguali = true;
    while (true) {
        size_t na = fread(ba, 1, sizeof(ba), fa);
        size_t nb = fread(bb, 1, sizeof(bb), fb);
        if (na != nb || (na > 0 && memcmp(ba, bb, na) != 0)) { uguali = false; break; }
        if (na == 0) {
            if (ferror(fa) != 0 || ferror(fb) != 0) { uguali = false; }
            break;
        }
    }
    fclose(fa);
    fclose(fb);
    return uguali;
}

int main(void) {
    const char *f_orig = "orig_20_3.bin", *f_comp = "comp_20_3.rle", *f_ric = "ric_20_3.bin";
    FILE *fo = fopen(f_orig, "wb");
    if (fo == nullptr) { return EXIT_FAILURE; }
    char riga[128], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        int cnt = 0;
        unsigned int hexv = 0;
        if (sscanf(riga, " %c", &extra) != 1) { continue; }
        if (sscanf(riga, "RUN %d %x %c", &cnt, &hexv, &extra) != 2 || cnt < 1 || cnt > 600 || hexv > 0xFFU) {
            fclose(fo); remove(f_orig); return EXIT_FAILURE;
        }
        uint8_t b = (uint8_t)hexv;
        for (int i = 0; i < cnt; ++i) {
            if (fwrite(&b, 1, 1, fo) != 1) { fclose(fo); remove(f_orig); return EXIT_FAILURE; }
        }
    }
    if (fclose(fo) != 0) { remove(f_orig); return EXIT_FAILURE; }

    size_t n_orig = 0, n_comp = 0;
    if (!comprimi_rle(f_orig, f_comp, &n_orig, &n_comp) || !decomprimi_rle(f_comp, f_ric) ||
        !file_identici(f_orig, f_ric)) {
        remove(f_orig); remove(f_comp); remove(f_ric); return EXIT_FAILURE;
    }
    printf("Originale: %zu byte\nCompresso: %zu byte (%zu coppie)\nRLE:", n_orig, n_comp, n_comp / 2);
    if (n_comp == 0) {
        printf(" (vuoto)\n");
    } else {
        FILE *fc = fopen(f_comp, "rb");
        if (fc == nullptr) { remove(f_orig); remove(f_comp); remove(f_ric); return EXIT_FAILURE; }
        uint8_t coppia[2];
        while (fread(coppia, 1, 2, fc) == 2) {
            printf(" %" PRIu8 "x%02" PRIX8, coppia[0], coppia[1]);
        }
        printf("\n");
        fclose(fc);
    }
    printf("Integrita: OK\n");
    if (remove(f_orig) != 0 || remove(f_comp) != 0 || remove(f_ric) != 0) { return EXIT_FAILURE; }
    return EXIT_SUCCESS;
}
```

La soluzione elabora file binari in modalità `"rb"`/`"wb"` a blocchi di 16 byte chiamando `fread(buf, 1, sizeof(buf), fin)`, così da ottenere il numero esatto di byte validi anche sull'ultimo blocco parziale. In `comprimi_rle`, lo stato della sequenza corrente (`attivo`, `val`, `cnt`) persiste fra iterazioni successive di `fread`, fondendo le sequenze che attraversano i confini dei blocchi e spezzando oltre 255 byte, per poi emettere l'ultima coppia alla fine del ciclo. `decomprimi_rle` rifiuta file di lunghezza dispari o conteggi nulli; `file_identici` confronta i due file a blocchi verificando `na == nb`, `memcmp` e l'assenza di `ferror`. Gli errori tipici sono invertire `size` e `nmemb` in `fread`, azzerare lo stato RLE a ogni blocco o dimenticare la coppia finale residua. Soluzioni con buffer dinamici o macro diverse restano valide purché l'elaborazione avvenga davvero a blocchi di 16 byte con `fread`/`fwrite` e senza perdite di file temporanei.

### 20.4 - Archivio binario a record fissi con accesso casuale e aggiornamento in loco su più file

**archivio_rec.c**

```c
#include "archivio_rec.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static constexpr size_t DIM_REC = 24;

struct archivio_rec {
    FILE *fp;
    size_t num_record;
};

static void codifica_rec(const record_conto_t *r, uint8_t out[DIM_REC]) {
    memset(out, 0, DIM_REC);
    for (size_t i = 0; i < 4; ++i) { out[i] = (uint8_t)((r->id >> (8 * i)) & 0xFFU); }
    out[4] = r->attivo ? 1U : 0U;
    uint64_t s = (uint64_t)r->saldo_cent;
    for (size_t i = 0; i < 8; ++i) { out[8 + i] = (uint8_t)((s >> (8 * i)) & 0xFFU); }
    for (size_t i = 0; i < 7 && r->codice[i] != '\0'; ++i) { out[16 + i] = (uint8_t)r->codice[i]; }
}

static void decodifica_rec(const uint8_t in[DIM_REC], record_conto_t *r) {
    uint32_t id = 0;
    for (size_t i = 0; i < 4; ++i) { id |= ((uint32_t)in[i]) << (8 * i); }
    uint64_t s = 0;
    for (size_t i = 0; i < 8; ++i) { s |= ((uint64_t)in[8 + i]) << (8 * i); }
    r->id = id;
    r->attivo = (in[4] != 0);
    r->saldo_cent = (int64_t)s;
    memcpy(r->codice, in + 16, 7);
    r->codice[7] = '\0';
}

archivio_rec_t *arch_crea(void) {
    archivio_rec_t *a = malloc(sizeof(*a));
    if (a == nullptr) { return nullptr; }
    a->fp = tmpfile();
    if (a->fp == nullptr) { free(a); return nullptr; }
    a->num_record = 0;
    return a;
}

void arch_distruggi(archivio_rec_t *a) {
    if (a == nullptr) { return; }
    if (a->fp != nullptr) { fclose(a->fp); }
    free(a);
}

bool arch_aggiungi(archivio_rec_t *a, const record_conto_t *r, size_t *idx_out) {
    if (a == nullptr || r == nullptr) { return false; }
    uint8_t raw[DIM_REC];
    codifica_rec(r, raw);
    if (fseek(a->fp, (long)(a->num_record * DIM_REC), SEEK_SET) != 0) { return false; }
    if (fwrite(raw, 1, DIM_REC, a->fp) != DIM_REC || fflush(a->fp) != 0) { return false; }
    if (idx_out != nullptr) { *idx_out = a->num_record; }
    ++a->num_record;
    return true;
}

bool arch_leggi(archivio_rec_t *a, size_t idx, record_conto_t *out) {
    if (a == nullptr || out == nullptr || idx >= a->num_record) { return false; }
    uint8_t raw[DIM_REC];
    if (fseek(a->fp, (long)(idx * DIM_REC), SEEK_SET) != 0) { return false; }
    if (fread(raw, 1, DIM_REC, a->fp) != DIM_REC) { return false; }
    decodifica_rec(raw, out);
    return true;
}

bool arch_aggiorna_saldo(archivio_rec_t *a, size_t idx, int64_t delta_cent, int64_t *nuovo_saldo) {
    record_conto_t rec = {};
    if (!arch_leggi(a, idx, &rec) || !rec.attivo) { return false; }
    rec.saldo_cent += delta_cent;
    uint8_t raw[DIM_REC];
    codifica_rec(&rec, raw);
    if (fseek(a->fp, -(long)DIM_REC, SEEK_CUR) != 0) { return false; }
    if (fwrite(raw, 1, DIM_REC, a->fp) != DIM_REC || fflush(a->fp) != 0) { return false; }
    if (nuovo_saldo != nullptr) { *nuovo_saldo = rec.saldo_cent; }
    return true;
}

bool arch_disattiva(archivio_rec_t *a, size_t idx) {
    record_conto_t rec = {};
    if (!arch_leggi(a, idx, &rec) || !rec.attivo) { return false; }
    rec.attivo = false;
    uint8_t raw[DIM_REC];
    codifica_rec(&rec, raw);
    if (fseek(a->fp, -(long)DIM_REC, SEEK_CUR) != 0) { return false; }
    return fwrite(raw, 1, DIM_REC, a->fp) == DIM_REC && fflush(a->fp) == 0;
}

size_t arch_scansiona_attivi(archivio_rec_t *a, int64_t *somma_saldi) {
    if (a == nullptr) { return 0; }
    rewind(a->fp);
    size_t attivi = 0;
    int64_t somma = 0;
    uint8_t raw[DIM_REC];
    for (size_t i = 0; i < a->num_record; ++i) {
        if (fread(raw, 1, DIM_REC, a->fp) != DIM_REC) { break; }
        record_conto_t rec = {};
        decodifica_rec(raw, &rec);
        if (rec.attivo) { ++attivi; somma += rec.saldo_cent; }
    }
    if (somma_saldi != nullptr) { *somma_saldi = somma; }
    return attivi;
}

long arch_dimensione_byte(archivio_rec_t *a) {
    if (a == nullptr || fseek(a->fp, (long)(a->num_record * DIM_REC), SEEK_SET) != 0) { return -1L; }
    return ftell(a->fp);
}

size_t arch_num_record(const archivio_rec_t *a) { return (a != nullptr) ? a->num_record : 0; }
```

**archivio_rec.h**

```c
#ifndef ARCHIVIO_REC_H
#define ARCHIVIO_REC_H

#include <stddef.h>
#include <stdint.h>

typedef struct archivio_rec archivio_rec_t;

typedef struct record_conto {
    uint32_t id;
    bool attivo;
    int64_t saldo_cent;
    char codice[8];
} record_conto_t;

archivio_rec_t *arch_crea(void);
void arch_distruggi(archivio_rec_t *a);
bool arch_aggiungi(archivio_rec_t *a, const record_conto_t *r, size_t *idx_out);
bool arch_leggi(archivio_rec_t *a, size_t idx, record_conto_t *out);
bool arch_aggiorna_saldo(archivio_rec_t *a, size_t idx, int64_t delta_cent, int64_t *nuovo_saldo);
bool arch_disattiva(archivio_rec_t *a, size_t idx);
size_t arch_scansiona_attivi(archivio_rec_t *a, int64_t *somma_saldi);
long arch_dimensione_byte(archivio_rec_t *a);
size_t arch_num_record(const archivio_rec_t *a);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "archivio_rec.h"

int main(void) {
    archivio_rec_t *a = arch_crea();
    if (a == nullptr) { return EXIT_FAILURE; }
    char riga[256], cmd[16], cod[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned long id = 0;
        long long val = 0;
        size_t idx = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %lu %7s %lld %c", &id, cod, &val, &extra) == 3 && id <= UINT32_MAX) {
            record_conto_t r = {.id = (uint32_t)id, .attivo = true, .saldo_cent = (int64_t)val};
            memcpy(r.codice, cod, strlen(cod) + 1);
            if (!arch_aggiungi(a, &r, &idx)) { arch_distruggi(a); return EXIT_FAILURE; }
            printf("ADD idx=%zu id=%" PRIu32 "\n", idx, r.id);
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %zu %c", &idx, &extra) == 1) {
            record_conto_t r = {};
            if (arch_leggi(a, idx, &r)) {
                printf("GET[%zu]: id=%" PRIu32 " cod=%s saldo=%" PRId64 " stato=%s\n",
                       idx, r.id, r.codice, r.saldo_cent, r.attivo ? "ATTIVO" : "DISATTIVO");
            } else { printf("GET[%zu]: FUORI LIMITI\n", idx); }
        } else if (strcmp(cmd, "DELTA") == 0 && sscanf(riga, "DELTA %zu %lld %c", &idx, &val, &extra) == 2) {
            int64_t nuovo = 0;
            if (arch_aggiorna_saldo(a, idx, (int64_t)val, &nuovo)) {
                printf("DELTA[%zu]: saldo=%" PRId64 "\n", idx, nuovo);
            } else { printf("DELTA[%zu]: NON VALIDO\n", idx); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %zu %c", &idx, &extra) == 1) {
            printf("DEL[%zu]: %s\n", idx, arch_disattiva(a, idx) ? "OK" : "NON VALIDO");
        } else if (strcmp(cmd, "SUM") == 0 && sscanf(riga, "SUM %c", &extra) != 1) {
            int64_t tot = 0;
            size_t att = arch_scansiona_attivi(a, &tot);
            printf("SUM: attivi=%zu/%zu totale=%" PRId64 "\n", att, arch_num_record(a), tot);
        } else if (strcmp(cmd, "SIZE") == 0 && sscanf(riga, "SIZE %c", &extra) != 1) {
            printf("SIZE: %ld byte\n", arch_dimensione_byte(a));
        } else { arch_distruggi(a); return EXIT_FAILURE; }
    }
    arch_distruggi(a);
    return EXIT_SUCCESS;
}
```

La soluzione incapsula un archivio binario a record fissi di 24 byte come tipo opaco `archivio_rec_t` su `tmpfile()`, evitando residui su disco. Per evitare dipendenze da ordine dei byte, allineamento e padding, `codifica_rec` e `decodifica_rec` serializzano esplicitamente campo per campo in little-endian anziché trasferire `record_conto_t` in blocco. L'accesso casuale usa `fseek(..., SEEK_SET)` in `arch_leggi` e `arch_aggiungi`; in `arch_aggiorna_saldo` e `arch_disattiva`, dopo `fread`, `fseek(a->fp, -(long)DIM_REC, SEEK_CUR)` precede `fwrite` e `fflush`, rispettando il vincolo che vieta di passare direttamente da lettura a scrittura su uno stream di aggiornamento. `arch_scansiona_attivi` usa `rewind`, mentre `arch_dimensione_byte` usa `fseek` e `ftell`. Gli errori più frequenti sono scrivere subito dopo `fread` senza `fseek`, dimenticare il cast `long` nella negazione `-(long)DIM_REC`, o usare `fwrite` sulla struct grezza. Varianti con `SEEK_SET` su `(long)(idx * DIM_REC)` prima della riscrittura sono ugualmente corrette.

### 20.5 - Serializzatore binario portabile e versionato (v1/v2) con numero magico e checksum

**catalogo_bin.c**

```c
#include "catalogo_bin.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static constexpr uint32_t MAX_ARTICOLI = 1024;
static constexpr uint16_t MAX_LEN_TITOLO = 128;
static const uint8_t MAGIC[4] = {'C', 'A', 'T', 'B'};

static void scrivi_u16_le(uint8_t b[2], uint16_t v) { b[0] = (uint8_t)(v & 0xFFU); b[1] = (uint8_t)((v >> 8) & 0xFFU); }
static void scrivi_u32_le(uint8_t b[4], uint32_t v) {
    for (size_t i = 0; i < 4; ++i) { b[i] = (uint8_t)((v >> (8 * i)) & 0xFFU); }
}
static uint16_t leggi_u16_le(const uint8_t b[2]) { return (uint16_t)((uint16_t)b[0] | ((uint16_t)b[1] << 8)); }
static uint32_t leggi_u32_le(const uint8_t b[4]) {
    uint32_t v = 0; for (size_t i = 0; i < 4; ++i) { v |= ((uint32_t)b[i]) << (8 * i); } return v;
}
static uint32_t fnv1a_aggiorna(uint32_t h, const uint8_t *dati, size_t n) {
    for (size_t i = 0; i < n; ++i) { h ^= dati[i]; h *= 16777619U; } return h;
}

void cat_libera(catalogo_t *c) {
    if (c == nullptr) { return; }
    for (size_t i = 0; i < c->len; ++i) { free(c->dati[i].titolo); }
    free(c->dati); c->dati = nullptr; c->len = 0; c->cap = 0;
}

bool cat_aggiungi(catalogo_t *c, uint32_t codice, const char *titolo, int32_t prezzo_cent, uint16_t giacenza, uint8_t priorita) {
    if (c == nullptr || titolo == nullptr || c->len >= MAX_ARTICOLI) { return false; }
    size_t tlen = strlen(titolo);
    if (tlen > MAX_LEN_TITOLO) { return false; }
    if (c->len == c->cap) {
        size_t nuova = (c->cap == 0) ? 4 : c->cap * 2;
        articolo_t *tmp = realloc(c->dati, nuova * sizeof(*tmp));
        if (tmp == nullptr) { return false; }
        c->dati = tmp; c->cap = nuova;
    }
    char *copia = malloc(tlen + 1);
    if (copia == nullptr) { return false; }
    memcpy(copia, titolo, tlen + 1);
    c->dati[c->len++] = (articolo_t){.codice = codice, .titolo = copia, .prezzo_cent = prezzo_cent, .giacenza = giacenza, .priorita = priorita};
    return true;
}

cat_esito_t cat_salva(const catalogo_t *c, const char *path, uint16_t versione, size_t *byte_scritti) {
    if (c == nullptr || path == nullptr || (versione != 1 && versione != 2)) { return CAT_ERR_VERSIONE; }
    FILE *fp = fopen(path, "wb");
    if (fp == nullptr) { return CAT_ERR_IO; }
    uint8_t hdr[16] = {};
    if (fwrite(hdr, 1, 16, fp) != 16) { fclose(fp); return CAT_ERR_IO; }
    uint32_t h = 2166136261U;
    size_t tot = 16;
    for (size_t i = 0; i < c->len; ++i) {
        const articolo_t *a = &c->dati[i];
        uint16_t tlen = (uint16_t)strlen(a->titolo);
        uint8_t rec[13]; size_t rlen = 0;
        scrivi_u32_le(rec + 0, a->codice); scrivi_u32_le(rec + 4, (uint32_t)a->prezzo_cent); scrivi_u16_le(rec + 8, a->giacenza);
        rlen = 10;
        if (versione == 2) { rec[rlen++] = a->priorita; }
        scrivi_u16_le(rec + rlen, tlen); rlen += 2;
        h = fnv1a_aggiorna(h, rec, rlen);
        h = fnv1a_aggiorna(h, (const uint8_t *)a->titolo, tlen);
        if (fwrite(rec, 1, rlen, fp) != rlen || (tlen > 0 && fwrite(a->titolo, 1, tlen, fp) != tlen)) {
            fclose(fp); return CAT_ERR_IO;
        }
        tot += rlen + tlen;
    }
    memcpy(hdr, MAGIC, 4); scrivi_u16_le(hdr + 4, versione); scrivi_u16_le(hdr + 6, 0);
    scrivi_u32_le(hdr + 8, (uint32_t)c->len); scrivi_u32_le(hdr + 12, h);
    if (fseek(fp, 0L, SEEK_SET) != 0 || fwrite(hdr, 1, 16, fp) != 16 || fclose(fp) != 0) { return CAT_ERR_IO; }
    if (byte_scritti != nullptr) { *byte_scritti = tot; }
    return CAT_OK;
}

cat_esito_t cat_carica(catalogo_t *c, const char *path, uint16_t *ver_letta) {
    if (c == nullptr || path == nullptr) { return CAT_ERR_IO; }
    FILE *fp = fopen(path, "rb");
    if (fp == nullptr) { return CAT_ERR_IO; }
    uint8_t hdr[16];
    if (fread(hdr, 1, 16, fp) != 16) { bool e = (ferror(fp) != 0); fclose(fp); return e ? CAT_ERR_IO : CAT_ERR_TRONCATO; }
    if (memcmp(hdr, MAGIC, 4) != 0) { fclose(fp); return CAT_ERR_MAGIC; }
    uint16_t ver = leggi_u16_le(hdr + 4);
    if (ver != 1 && ver != 2) { fclose(fp); return CAT_ERR_VERSIONE; }
    uint32_t n = leggi_u32_le(hdr + 8), csum = leggi_u32_le(hdr + 12);
    if (n > MAX_ARTICOLI) { fclose(fp); return CAT_ERR_LIMITE; }
    catalogo_t tmp = {};
    uint32_t h = 2166136261U;
    size_t fissa = (ver == 2) ? 13 : 12;
    for (uint32_t i = 0; i < n; ++i) {
        uint8_t rec[13];
        if (fread(rec, 1, fissa, fp) != fissa) { cat_libera(&tmp); fclose(fp); return CAT_ERR_TRONCATO; }
        uint32_t cod = leggi_u32_le(rec + 0); int32_t prezzo = (int32_t)leggi_u32_le(rec + 4); uint16_t giac = leggi_u16_le(rec + 8);
        uint8_t prio = (ver == 2) ? rec[10] : 1;
        uint16_t tlen = leggi_u16_le(rec + ((ver == 2) ? 11 : 10));
        if (tlen > MAX_LEN_TITOLO) { cat_libera(&tmp); fclose(fp); return CAT_ERR_LIMITE; }
        char titolo[MAX_LEN_TITOLO + 1];
        if (tlen > 0 && fread(titolo, 1, tlen, fp) != tlen) { cat_libera(&tmp); fclose(fp); return CAT_ERR_TRONCATO; }
        titolo[tlen] = '\0';
        h = fnv1a_aggiorna(h, rec, fissa); h = fnv1a_aggiorna(h, (const uint8_t *)titolo, tlen);
        if (!cat_aggiungi(&tmp, cod, titolo, prezzo, giac, prio)) { cat_libera(&tmp); fclose(fp); return CAT_ERR_MEM; }
    }
    bool extra = (fgetc(fp) != EOF); fclose(fp);
    if (extra || h != csum) { cat_libera(&tmp); return CAT_ERR_CHECKSUM; }
    cat_libera(c); *c = tmp;
    if (ver_letta != nullptr) { *ver_letta = ver; }
    return CAT_OK;
}

const char *cat_esito_nome(cat_esito_t e) {
    switch (e) {
        case CAT_OK: return "OK"; case CAT_ERR_IO: return "IO"; case CAT_ERR_MAGIC: return "MAGIC";
        case CAT_ERR_VERSIONE: return "VERSIONE"; case CAT_ERR_CHECKSUM: return "CHECKSUM";
        case CAT_ERR_TRONCATO: return "TRONCATO"; case CAT_ERR_LIMITE: return "LIMITE";
        case CAT_ERR_MEM: return "MEM"; default: return "SCONOSCIUTO";
    }
}
```

**catalogo_bin.h**

```c
#ifndef CATALOGO_BIN_H
#define CATALOGO_BIN_H

#include <stddef.h>
#include <stdint.h>

typedef enum cat_esito {
    CAT_OK = 0,
    CAT_ERR_IO,
    CAT_ERR_MAGIC,
    CAT_ERR_VERSIONE,
    CAT_ERR_CHECKSUM,
    CAT_ERR_TRONCATO,
    CAT_ERR_LIMITE,
    CAT_ERR_MEM
} cat_esito_t;

typedef struct articolo {
    uint32_t codice;
    char *titolo;
    int32_t prezzo_cent;
    uint16_t giacenza;
    uint8_t priorita;
} articolo_t;

typedef struct catalogo {
    articolo_t *dati;
    size_t len;
    size_t cap;
} catalogo_t;

void cat_libera(catalogo_t *c);
bool cat_aggiungi(catalogo_t *c, uint32_t codice, const char *titolo, int32_t prezzo_cent, uint16_t giacenza, uint8_t priorita);
cat_esito_t cat_salva(const catalogo_t *c, const char *path, uint16_t versione, size_t *byte_scritti);
cat_esito_t cat_carica(catalogo_t *c, const char *path, uint16_t *ver_letta);
const char *cat_esito_nome(cat_esito_t e);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "catalogo_bin.h"

static bool corrompi_byte(const char *path, long off, uint8_t val) {
    FILE *fp = fopen(path, "r+b");
    if (fp == nullptr) { return false; }
    bool ok = (fseek(fp, off, SEEK_SET) == 0 && fwrite(&val, 1, 1, fp) == 1);
    if (fclose(fp) != 0) { ok = false; }
    return ok;
}

static bool tronca_file(const char *path, size_t nuova_len) {
    const char *tmp = "catalogo_20_5.tmp";
    FILE *fin = fopen(path, "rb"), *fout = fopen(tmp, "wb");
    if (fin == nullptr || fout == nullptr) {
        if (fin != nullptr) { fclose(fin); }
        if (fout != nullptr) { fclose(fout); }
        return false;
    }
    bool ok = true;
    for (size_t i = 0; i < nuova_len && ok; ++i) {
        int c = fgetc(fin);
        if (c == EOF) { break; }
        ok = (fputc(c, fout) != EOF);
    }
    if (fclose(fin) != 0) { ok = false; }
    if (fclose(fout) != 0) { ok = false; }
    if (!ok || rename(tmp, path) != 0) { remove(tmp); return false; }
    return true;
}

int main(void) {
    const char *path = "catalogo_20_5.bin";
    catalogo_t cat = {};
    char riga[256], cmd[16], titolo[129], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned long cod = 0; long long prezzo = 0; unsigned int giac = 0, prio = 0, ver = 0, hexv = 0;
        long off = 0; size_t nlen = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %lu %lld %u %u %128s %c", &cod, &prezzo, &giac, &prio, titolo, &extra) == 5) {
            if (!cat_aggiungi(&cat, (uint32_t)cod, titolo, (int32_t)prezzo, (uint16_t)giac, (uint8_t)prio)) { cat_libera(&cat); remove(path); return EXIT_FAILURE; }
            printf("ADD %lu: OK\n", cod);
        } else if (strcmp(cmd, "SAVE") == 0 && sscanf(riga, "SAVE %u %c", &ver, &extra) == 1) {
            size_t scritti = 0;
            cat_esito_t es = cat_salva(&cat, path, (uint16_t)ver, &scritti);
            if (es != CAT_OK) { printf("SAVE ERRORE: %s\n", cat_esito_nome(es)); }
            else { printf("SAVE v%u: OK (%zu articoli, %zu byte)\n", ver, cat.len, scritti); }
        } else if (strcmp(cmd, "LOAD") == 0 && sscanf(riga, "LOAD %c", &extra) != 1) {
            uint16_t vl = 0;
            cat_esito_t es = cat_carica(&cat, path, &vl);
            if (es != CAT_OK) { printf("LOAD ERRORE: %s\n", cat_esito_nome(es)); }
            else { printf("LOAD v%" PRIu16 ": OK (%zu articoli)\n", vl, cat.len); }
        } else if (strcmp(cmd, "LIST") == 0 && sscanf(riga, "LIST %c", &extra) != 1) {
            if (cat.len == 0) { printf("(vuoto)\n"); }
            for (size_t i = 0; i < cat.len; ++i) {
                const articolo_t *a = &cat.dati[i];
                printf("#%zu cod=%" PRIu32 " prezzo=%" PRId32 " giac=%" PRIu16 " prio=%" PRIu8 " titolo=%s\n", i, a->codice, a->prezzo_cent, a->giacenza, a->priorita, a->titolo);
            }
        } else if (strcmp(cmd, "CORROMPI") == 0 && sscanf(riga, "CORROMPI %ld %x %c", &off, &hexv, &extra) == 2 && off >= 0 && hexv <= 0xFFU) {
            if (!corrompi_byte(path, off, (uint8_t)hexv)) { cat_libera(&cat); remove(path); return EXIT_FAILURE; }
            printf("CORROMPI[%ld]: OK\n", off);
        } else if (strcmp(cmd, "TRONCA") == 0 && sscanf(riga, "TRONCA %zu %c", &nlen, &extra) == 1) {
            if (!tronca_file(path, nlen)) { cat_libera(&cat); remove(path); return EXIT_FAILURE; }
            printf("TRONCA %zu: OK\n", nlen);
        } else { cat_libera(&cat); remove(path); return EXIT_FAILURE; }
    }
    cat_libera(&cat);
    remove(path);
    return EXIT_SUCCESS;
}
```

La soluzione implementa una serializzazione binaria portabile e versionata in little-endian su tre file (`catalogo_bin.h`, `catalogo_bin.c`, `main.c`). `cat_salva` riserva 16 byte iniziali, serializza ogni articolo campo per campo (scrivendo `priorita` solo in `versione == 2`) mentre aggiorna la checksum FNV-1a a 32 bit, poi torna all'inizio con `fseek` per scrivere numero magico `"CATB"`, versione, conteggio e checksum. `cat_carica` verifica in sequenza intestazione, versione (`1` o `2`), limite su `num_articoli`, record e `len_titolo <= 128` prima di allocare, imposta `priorita = 1` per la `v1`, carica in un `catalogo_t` temporaneo `tmp` e controlla sia l'assenza di byte extra (`fgetc(fp) != EOF`) sia la checksum: su errore chiama `cat_libera(&tmp)` lasciando intatto `c`. Gli errori tipici sono salvare `articolo_t` grezzo con il puntatore `titolo`, allocare prima di validare `num_articoli` o `len_titolo`, dimenticare di liberare `tmp` su file corrotto/troncato o corrompere `c` prima della verifica finale. Varianti che costruiscono il payload in un buffer dinamico sono valide se rispettano controlli e formati.

## Capitolo 21 - Robustezza e qualità

### 21.1 - Calcolatrice controllata a 64 bit con <stdckdint.h>, errno e propagazione di codici di errore

```c
#include <ctype.h>
#include <errno.h>
#include <inttypes.h>
#include <math.h>
#include <stdckdint.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef enum esito_calc {
    CALC_OK = 0,
    CALC_ERR_SINTASSI,
    CALC_ERR_OVERFLOW,
    CALC_ERR_DIV_ZERO,
    CALC_ERR_DOMINIO,
    CALC_ERR_RANGE
} esito_calc_t;

static esito_calc_t parsa_i64(const char *s, int64_t *out) {
    if (s == nullptr || *s == '\0' || isspace((unsigned char)*s)) { return CALC_ERR_SINTASSI; }
    char *end = nullptr;
    errno = 0;
    long long v = strtoll(s, &end, 10);
    if (errno == ERANGE) { return CALC_ERR_RANGE; }
    if (end == s || *end != '\0') { return CALC_ERR_SINTASSI; }
    *out = (int64_t)v;
    return CALC_OK;
}

static esito_calc_t esegui_op(const char *op, int64_t a, int64_t b, int64_t *out) {
    errno = 0;
    if (strcmp(op, "ADD") == 0) {
        return ckd_add(out, a, b) ? CALC_ERR_OVERFLOW : CALC_OK;
    } else if (strcmp(op, "SUB") == 0) {
        return ckd_sub(out, a, b) ? CALC_ERR_OVERFLOW : CALC_OK;
    } else if (strcmp(op, "MUL") == 0) {
        return ckd_mul(out, a, b) ? CALC_ERR_OVERFLOW : CALC_OK;
    } else if (strcmp(op, "DIV") == 0) {
        if (b == 0) { return CALC_ERR_DIV_ZERO; }
        if (a == INT64_MIN && b == -1) { return CALC_ERR_OVERFLOW; }
        *out = a / b;
        return CALC_OK;
    } else if (strcmp(op, "AREA") == 0) {
        if (a < 0 || b < 0) {
            errno = EDOM;
            const char *msg = strerror(errno);
            if (msg == nullptr || msg[0] == '\0') { return CALC_ERR_SINTASSI; }
            return CALC_ERR_DOMINIO;
        }
        return ckd_mul(out, a, b) ? CALC_ERR_OVERFLOW : CALC_OK;
    }
    return CALC_ERR_SINTASSI;
}

static esito_calc_t calcola_radice(const char *s, double *out) {
    if (s == nullptr || *s == '\0' || isspace((unsigned char)*s)) { return CALC_ERR_SINTASSI; }
    char *end = nullptr;
    errno = 0;
    double x = strtod(s, &end);
    if (errno == ERANGE || x == HUGE_VAL || x == -HUGE_VAL) {
        errno = ERANGE;
        return CALC_ERR_RANGE;
    }
    if (end == s || *end != '\0') { return CALC_ERR_SINTASSI; }
    if (x < 0.0) {
        errno = EDOM;
        return CALC_ERR_DOMINIO;
    }
    errno = 0;
    *out = sqrt(x);
    return CALC_OK;
}

static void stampa_errore(esito_calc_t es, int err_salvato) {
    const char *nome = "SINTASSI";
    if (es == CALC_ERR_OVERFLOW) { nome = "OVERFLOW"; }
    else if (es == CALC_ERR_DIV_ZERO) { nome = "DIV_ZERO"; }
    else if (es == CALC_ERR_DOMINIO) { nome = "DOMINIO"; }
    else if (es == CALC_ERR_RANGE) { nome = "RANGE"; }
    const char *enome = "0";
    if (err_salvato == EDOM) { enome = "EDOM"; }
    else if (err_salvato == ERANGE) { enome = "ERANGE"; }
    printf("ERRORE: %s (errno=%s)\n", nome, enome);
}

int main(void) {
    char riga[256], op[16], tok1[64], tok2[64], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", op) != 1) { continue; }
        if (strcmp(op, "SQRT") == 0) {
            if (sscanf(riga, "SQRT %63s %c", tok1, &extra) != 1) {
                stampa_errore(CALC_ERR_SINTASSI, 0);
                continue;
            }
            double r = 0.0;
            esito_calc_t es = calcola_radice(tok1, &r);
            int err_s = errno;
            if (es == CALC_OK) { printf("OK: %.2f\n", r); }
            else { stampa_errore(es, err_s); }
        } else {
            if (sscanf(riga, "%*15s %63s %63s %c", tok1, tok2, &extra) != 2) {
                stampa_errore(CALC_ERR_SINTASSI, 0);
                continue;
            }
            int64_t a = 0, b = 0, r = 0;
            esito_calc_t es = parsa_i64(tok1, &a);
            if (es == CALC_OK) { es = parsa_i64(tok2, &b); }
            if (es == CALC_OK) { es = esegui_op(op, a, b, &r); }
            int err_s = errno;
            if (es == CALC_OK) { printf("OK: %" PRId64 "\n", r); }
            else { stampa_errore(es, err_s); }
        }
    }
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento propaga ogni guasto con l'enumerazione `esito_calc_t` e parametri di uscita dedicati: `parsa_i64` azzera `errno`, invoca `strtoll` e verifica `ERANGE` oltre a caratteri residui o spazi iniziali; `esegui_op` delega le operazioni aritmetiche alle macro C23 `ckd_add`, `ckd_sub` e `ckd_mul` per evitare comportamento indefinito sull'overflow con segno, controlla esplicitamente il divisore nullo e la divisione di `INT64_MIN` per -1, e nell'area imposta `errno` a `EDOM` su lati negativi verificando `strerror`. La funzione `calcola_radice` valida `strtod` controllando `ERANGE` e `HUGE_VAL` prima di `sqrt`, mentre `main` salva subito `errno` in `err_s` prima di stampare. Gli errori più frequenti degli studenti sono dimenticare di azzerare `errno`, leggerlo dopo `printf`, trascurare il caso limite della divisione o tentare di modificare la stringa restituita da `strerror`. È ugualmente valida una soluzione che usi uno `switch` sulle operazioni o restituisca il codice d'errore salvato tramite un parametro di uscita.

### 21.2 - Pipeline multi-risorsa con rilascio deterministico tramite goto cleanup e iniezione di guasti

```c
#include <errno.h>
#include <inttypes.h>
#include <stdckdint.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef enum esito_pipe {
    PIPE_OK = 0,
    PIPE_ERR_APERTURA_IN,
    PIPE_ERR_MEM_BUF,
    PIPE_ERR_MEM_ARRAY,
    PIPE_ERR_APERTURA_OUT,
    PIPE_ERR_SCRITTURA
} esito_pipe_t;

typedef struct stats_risorse {
    size_t file_aperti;
    size_t file_chiusi;
    size_t blocchi_allocati;
    size_t blocchi_liberati;
} stats_risorse_t;

static bool somma_riga(const char *riga, int64_t *out) {
    const char *p = riga;
    int64_t acc = 0;
    while (*p != '\0') {
        char *end = nullptr;
        errno = 0;
        long long v = strtoll(p, &end, 10);
        if (end == p) { break; }
        if (errno == ERANGE || ckd_add(&acc, acc, (int64_t)v)) { return false; }
        p = end;
    }
    *out = acc;
    return true;
}

static esito_pipe_t elabora_pipeline(const char *file_in, const char *file_out, size_t n_righe, int guasto, stats_risorse_t *st) {
    esito_pipe_t esito = PIPE_ERR_SCRITTURA;
    FILE *fin = nullptr;
    char *buf = nullptr;
    int64_t *somme = nullptr;
    FILE *fout = nullptr;
    bool fout_creato = false;
    *st = (stats_risorse_t){};

    if (guasto == 1 || (fin = fopen(file_in, "r")) == nullptr) {
        esito = PIPE_ERR_APERTURA_IN;
        goto cleanup;
    }
    ++st->file_aperti;

    if (guasto == 2 || (buf = malloc(256)) == nullptr) {
        esito = PIPE_ERR_MEM_BUF;
        goto cleanup;
    }
    ++st->blocchi_allocati;

    size_t byte_arr = 0;
    if (guasto == 3 || ckd_mul(&byte_arr, n_righe, sizeof(*somme)) || (somme = malloc(byte_arr)) == nullptr) {
        esito = PIPE_ERR_MEM_ARRAY;
        goto cleanup;
    }
    ++st->blocchi_allocati;

    if (guasto == 4 || (fout = fopen(file_out, "w")) == nullptr) {
        esito = PIPE_ERR_APERTURA_OUT;
        goto cleanup;
    }
    ++st->file_aperti;
    fout_creato = true;

    for (size_t i = 0; i < n_righe; ++i) {
        if (fgets(buf, 256, fin) == nullptr || !somma_riga(buf, &somme[i])) {
            esito = PIPE_ERR_SCRITTURA;
            goto cleanup;
        }
    }
    if (guasto == 5) {
        esito = PIPE_ERR_SCRITTURA;
        goto cleanup;
    }
    for (size_t i = 0; i < n_righe; ++i) {
        if (fprintf(fout, "Riga %zu: %" PRId64 "\n", i, somme[i]) < 0) {
            esito = PIPE_ERR_SCRITTURA;
            goto cleanup;
        }
    }
    int rc_out = fclose(fout);
    fout = nullptr;
    ++st->file_chiusi;
    if (rc_out != 0) {
        esito = PIPE_ERR_SCRITTURA;
        goto cleanup;
    }
    esito = PIPE_OK;

cleanup:
    if (fout != nullptr) {
        fclose(fout);
        ++st->file_chiusi;
    }
    if (esito != PIPE_OK && fout_creato) {
        remove(file_out);
    }
    if (somme != nullptr) {
        free(somme);
        ++st->blocchi_liberati;
    }
    if (buf != nullptr) {
        free(buf);
        ++st->blocchi_liberati;
    }
    if (fin != nullptr) {
        fclose(fin);
        ++st->file_chiusi;
    }
    return esito;
}

static const char *nome_esito(esito_pipe_t e) {
    switch (e) {
        case PIPE_OK: return "OK";
        case PIPE_ERR_APERTURA_IN: return "ERR_APERTURA_IN";
        case PIPE_ERR_MEM_BUF: return "ERR_MEM_BUF";
        case PIPE_ERR_MEM_ARRAY: return "ERR_MEM_ARRAY";
        case PIPE_ERR_APERTURA_OUT: return "ERR_APERTURA_OUT";
        default: return "ERR_SCRITTURA";
    }
}

int main(void) {
    const char *f_in = "pipe_in_21_2.txt", *f_out = "pipe_out_21_2.txt";
    char riga[256], extra = '\0';
    int n_in = 0;
    if (fgets(riga, (int)sizeof(riga), stdin) == nullptr || sscanf(riga, "%d %c", &n_in, &extra) != 1 || n_in < 1 || n_in > 16) {
        return EXIT_FAILURE;
    }
    FILE *fp = fopen(f_in, "w");
    if (fp == nullptr) { return EXIT_FAILURE; }
    for (int i = 0; i < n_in; ++i) {
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr || fputs(riga, fp) == EOF) {
            fclose(fp); remove(f_in); return EXIT_FAILURE;
        }
    }
    if (fclose(fp) != 0) { remove(f_in); return EXIT_FAILURE; }

    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        int g = 0;
        if (sscanf(riga, " %c", &extra) != 1) { continue; }
        if (sscanf(riga, "RUN %d %c", &g, &extra) != 1 || g < 0 || g > 5) { remove(f_in); return EXIT_FAILURE; }
        stats_risorse_t st = {};
        esito_pipe_t es = elabora_pipeline(f_in, f_out, (size_t)n_in, g, &st);
        printf("RUN %d: %s (file=%zu/%zu mem=%zu/%zu)\n", g, nome_esito(es), st.file_aperti, st.file_chiusi, st.blocchi_allocati, st.blocchi_liberati);
        if (es == PIPE_OK) {
            FILE *fo = fopen(f_out, "r");
            if (fo == nullptr) { remove(f_in); remove(f_out); return EXIT_FAILURE; }
            while (fgets(riga, (int)sizeof(riga), fo) != nullptr) { printf("  %s", riga); }
            fclose(fo);
            remove(f_out);
        }
    }
    remove(f_in);
    return EXIT_SUCCESS;
}
```

Il programma struttura `elabora_pipeline` secondo il modello a rilascio centralizzato con `goto`: tutte le risorse (`fin`, `buf`, `somme`, `fout`) sono inizializzate al puntatore nullo `nullptr` prima di qualsiasi salto, acquisite in sequenza controllando l'overflow dimensionale con `ckd_mul`, e liberate in ordine inverso sotto l'unica etichetta `cleanup`. Sul percorso regolare `fout` viene chiuso, verificato e azzerato subito a `nullptr` per impedire una doppia liberazione o chiusura nel blocco finale; in caso di errore dopo la creazione di `file_out`, il blocco finale chiude prima `fout` e poi rimuove il file parziale con `remove`. Gli studenti sbagliano spesso saltando oltre una dichiarazione non inizializzata, dimenticando di azzerare `fout` dopo `fclose` o invocando `remove` a stream ancora aperto. Soluzioni alternative valide possono variare la funzione ausiliaria `somma_riga` o la lettura in `main`, purché mantengano l'ordine inverso di rilascio, un solo punto di uscita e la coerenza dei contatori in `stats_risorse_t`.

### 21.3 - Coda circolare dinamica con verifica di invarianti tramite assert su più file

**coda_inv.c**

```c
#include "coda_inv.h"
#include <assert.h>
#include <stdckdint.h>
#include <stdlib.h>

struct coda_inv {
    int32_t *dati;
    size_t cap;
    size_t testa;
    size_t coda;
    size_t len;
};

#ifndef NDEBUG
static bool coda_invariante_ok(const coda_inv_t *q) {
    if (q == nullptr || q->dati == nullptr) { return false; }
    if (q->cap < 2 || (q->cap & (q->cap - 1)) != 0) { return false; }
    if (q->len > q->cap || q->testa >= q->cap || q->coda >= q->cap) { return false; }
    return ((q->testa + q->len) % q->cap) == q->coda;
}
#endif

static bool coda_espandi(coda_inv_t *q) {
    assert(coda_invariante_ok(q));
    size_t nuova_cap = 0, byte_tot = 0;
    if (ckd_mul(&nuova_cap, q->cap, (size_t)2) || ckd_mul(&byte_tot, nuova_cap, sizeof(*q->dati))) {
        return false;
    }
    int32_t *nuovi = malloc(byte_tot);
    if (nuovi == nullptr) { return false; }
    for (size_t i = 0; i < q->len; ++i) {
        nuovi[i] = q->dati[(q->testa + i) % q->cap];
    }
    free(q->dati);
    q->dati = nuovi;
    q->cap = nuova_cap;
    q->testa = 0;
    q->coda = q->len;
    assert(coda_invariante_ok(q));
    return true;
}

coda_inv_t *coda_crea(void) {
    coda_inv_t *q = malloc(sizeof(*q));
    if (q == nullptr) { return nullptr; }
    q->dati = malloc(2 * sizeof(*q->dati));
    if (q->dati == nullptr) { free(q); return nullptr; }
    q->cap = 2; q->testa = 0; q->coda = 0; q->len = 0;
    assert(coda_invariante_ok(q));
    return q;
}

void coda_distruggi(coda_inv_t *q) {
    if (q == nullptr) { return; }
    assert(coda_invariante_ok(q));
    free(q->dati);
    free(q);
}

bool coda_accoda(coda_inv_t *q, int32_t val) {
    if (q == nullptr) { return false; }
    assert(coda_invariante_ok(q));
    if (q->len == q->cap && !coda_espandi(q)) { return false; }
    q->dati[q->coda] = val;
    q->coda = (q->coda + 1) % q->cap;
    ++q->len;
    assert(coda_invariante_ok(q));
    return true;
}

bool coda_estrai(coda_inv_t *q, int32_t *out) {
    if (q == nullptr || q->len == 0) { return false; }
    assert(coda_invariante_ok(q));
    if (out != nullptr) { *out = q->dati[q->testa]; }
    q->testa = (q->testa + 1) % q->cap;
    --q->len;
    assert(coda_invariante_ok(q));
    return true;
}

bool coda_testa(const coda_inv_t *q, int32_t *out) {
    if (q == nullptr || out == nullptr || q->len == 0) { return false; }
    assert(coda_invariante_ok(q));
    *out = q->dati[q->testa];
    return true;
}

size_t coda_len(const coda_inv_t *q) { return (q != nullptr) ? q->len : 0; }
size_t coda_cap(const coda_inv_t *q) { return (q != nullptr) ? q->cap : 0; }

bool coda_elemento_i(const coda_inv_t *q, size_t idx, int32_t *out) {
    if (q == nullptr || out == nullptr || idx >= q->len) { return false; }
    assert(coda_invariante_ok(q));
    *out = q->dati[(q->testa + idx) % q->cap];
    return true;
}
```

**coda_inv.h**

```c
#ifndef CODA_INV_H
#define CODA_INV_H

#include <stddef.h>
#include <stdint.h>

typedef struct coda_inv coda_inv_t;

coda_inv_t *coda_crea(void);
void coda_distruggi(coda_inv_t *q);
bool coda_accoda(coda_inv_t *q, int32_t val);
bool coda_estrai(coda_inv_t *q, int32_t *out);
bool coda_testa(const coda_inv_t *q, int32_t *out);
size_t coda_len(const coda_inv_t *q);
size_t coda_cap(const coda_inv_t *q);
bool coda_elemento_i(const coda_inv_t *q, size_t idx, int32_t *out);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "coda_inv.h"

int main(void) {
    coda_inv_t *q = coda_crea();
    if (q == nullptr) { return EXIT_FAILURE; }
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long v = 0;
        if (strcmp(cmd, "ENQ") == 0 && sscanf(riga, "ENQ %lld %c", &v, &extra) == 1 && v >= INT32_MIN && v <= INT32_MAX) {
            if (!coda_accoda(q, (int32_t)v)) { coda_distruggi(q); return EXIT_FAILURE; }
            printf("ENQ %" PRId32 " (len=%zu, cap=%zu)\n", (int32_t)v, coda_len(q), coda_cap(q));
        } else if (strcmp(cmd, "DEQ") == 0 && sscanf(riga, "DEQ %c", &extra) != 1) {
            int32_t x = 0;
            if (coda_estrai(q, &x)) { printf("DEQ: %" PRId32 "\n", x); }
            else { printf("DEQ: VUOTA\n"); }
        } else if (strcmp(cmd, "PEEK") == 0 && sscanf(riga, "PEEK %c", &extra) != 1) {
            int32_t x = 0;
            if (coda_testa(q, &x)) { printf("PEEK: %" PRId32 "\n", x); }
            else { printf("PEEK: VUOTA\n"); }
        } else if (strcmp(cmd, "STAT") == 0 && sscanf(riga, "STAT %c", &extra) != 1) {
            printf("STAT len=%zu cap=%zu\n", coda_len(q), coda_cap(q));
        } else if (strcmp(cmd, "DUMP") == 0 && sscanf(riga, "DUMP %c", &extra) != 1) {
            printf("DUMP:");
            if (coda_len(q) == 0) { printf(" (vuota)\n"); }
            else {
                for (size_t i = 0; i < coda_len(q); ++i) {
                    int32_t x = 0; coda_elemento_i(q, i, &x); printf(" %" PRId32, x);
                }
                printf("\n");
            }
        } else { coda_distruggi(q); return EXIT_FAILURE; }
    }
    coda_distruggi(q);
    return EXIT_SUCCESS;
}
```

La coda circolare è incapsulata come tipo opaco in `coda_inv.h` e `coda_inv.c`, separando nettamente la validazione degli errori operativi (puntatori nulli, coda vuota o fallimento di allocazione dinamica gestiti restituendo `false`) dalle asserzioni sugli invarianti interni. La funzione `coda_invariante_ok`, protetta dalla direttiva condizionale su `NDEBUG` per evitare avvisi di funzione inutilizzata nelle build di rilascio, verifica senza effetti collaterali che `cap` sia almeno 2 e potenza di due e che `testa`, `len`, `cap` e `coda` rispettino la relazione circolare. Quando `len` raggiunge `cap`, `coda_espandi` linearizza gli elementi in un nuovo buffer di capacità doppia reimpostando `testa` a zero e `coda` a `len`. Gli errori tipici sono inserire `coda_accoda` o altre chiamate con effetti collaterali dentro `assert`, usare un'asserzione su coda vuota anziché restituire `false`, o dimenticare la guardia su `NDEBUG`. Sono corrette anche varianti che riallocano e riallineano il buffer con `memmove` invece di allocarne uno nuovo.

### 21.4 - Formattatore dinamico e aggregatore variadico con <stdarg.h>, va_copy e vsnprintf su più file

**fmt_variadico.c**

```c
#include "fmt_variadico.h"
#include <stdarg.h>
#include <stdint.h>
#include <stdlib.h>

char *formatta_alloc(const char *fmt, ...) {
    if (fmt == nullptr) { return nullptr; }
    va_list ap, copia;
    va_start(ap, fmt);
    va_copy(copia, ap);
    int len = vsnprintf(nullptr, 0, fmt, copia);
    va_end(copia);
    if (len < 0) {
        va_end(ap);
        return nullptr;
    }
    char *buf = malloc((size_t)len + 1);
    if (buf == nullptr) {
        va_end(ap);
        return nullptr;
    }
    int scritti = vsnprintf(buf, (size_t)len + 1, fmt, ap);
    va_end(ap);
    if (scritti < 0) {
        free(buf);
        return nullptr;
    }
    return buf;
}

void log_su_stream(FILE *out, const char *tag, const char *fmt, ...) {
    if (out == nullptr || tag == nullptr || fmt == nullptr) { return; }
    fprintf(out, "[%s] ", tag);
    va_list ap;
    va_start(ap, fmt);
    vfprintf(out, fmt, ap);
    va_end(ap);
    fputc('\n', out);
}

bool riepilogo_tipato(const char *spec, double *somma_out, size_t *cont_out, ...) {
    if (spec == nullptr || somma_out == nullptr || cont_out == nullptr) { return false; }
    va_list ap;
    va_start(ap, cont_out);
    double somma = 0.0;
    size_t cont = 0;
    bool ok = true;
    for (const char *p = spec; *p != '\0'; ++p) {
        if (*p == 'i') {
            somma += (double)va_arg(ap, int);
        } else if (*p == 'l') {
            somma += (double)va_arg(ap, int64_t);
        } else if (*p == 'd') {
            somma += va_arg(ap, double);
        } else if (*p == 'b') {
            somma += (va_arg(ap, int) != 0) ? 1.0 : 0.0;
        } else {
            ok = false;
            break;
        }
        ++cont;
    }
    va_end(ap);
    if (ok) {
        *somma_out = somma;
        *cont_out = cont;
    }
    return ok;
}
```

**fmt_variadico.h**

```c
#ifndef FMT_VARIADICO_H
#define FMT_VARIADICO_H

#include <stddef.h>
#include <stdio.h>

char *formatta_alloc(const char *fmt, ...);
void log_su_stream(FILE *out, const char *tag, const char *fmt, ...);
bool riepilogo_tipato(const char *spec, double *somma_out, size_t *cont_out, ...);

#endif
```

**main.c**

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "fmt_variadico.h"

int main(void) {
    char riga[256], cmd[16], a[48], b[48], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        int iv = 0, bv = 0;
        double dv = 0.0;
        long long l1 = 0, l2 = 0;
        if (strcmp(cmd, "FMT") == 0 && sscanf(riga, "FMT %47s %d %lf %c", a, &iv, &dv, &extra) == 3) {
            char *s = formatta_alloc("Prodotto=%s qty=%d tot=%.2f", a, iv, (double)iv * dv);
            if (s == nullptr) { return EXIT_FAILURE; }
            printf("FMT (len=%zu): %s\n", strlen(s), s);
            free(s);
        } else if (strcmp(cmd, "LOG") == 0 && sscanf(riga, "LOG %47s %d %47s %c", a, &iv, b, &extra) == 3) {
            log_su_stream(stdout, a, "cod=%d msg=%s", iv, b);
        } else if (strcmp(cmd, "AGG") == 0 && sscanf(riga, "AGG %47s", a) == 1) {
            double sum = 0.0;
            size_t cnt = 0;
            if (strcmp(a, "idb") == 0 && sscanf(riga, "AGG idb %d %lf %d %c", &iv, &dv, &bv, &extra) == 3) {
                riepilogo_tipato("idb", &sum, &cnt, iv, dv, (bool)(bv != 0));
                printf("AGG idb: n=%zu somma=%.2f\n", cnt, sum);
            } else if (strcmp(a, "ll") == 0 && sscanf(riga, "AGG ll %lld %lld %c", &l1, &l2, &extra) == 2) {
                riepilogo_tipato("ll", &sum, &cnt, (int64_t)l1, (int64_t)l2);
                printf("AGG ll: n=%zu somma=%.2f\n", cnt, sum);
            } else if (strcmp(a, "VUOTO") == 0 && sscanf(riga, "AGG VUOTO %c", &extra) != 1) {
                riepilogo_tipato("", &sum, &cnt);
                printf("AGG VUOTO: n=%zu somma=%.2f\n", cnt, sum);
            } else if (strcmp(a, "ERR") == 0 && sscanf(riga, "AGG ERR %c", &extra) != 1) {
                if (!riepilogo_tipato("ix", &sum, &cnt, 10, 20)) { printf("AGG: SPECIFICA NON VALIDA\n"); }
            } else { return EXIT_FAILURE; }
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

Il modulo applica il ciclo completo di gestione degli argomenti variabili in tre funzioni variadiche. `formatta_alloc` duplica `ap` in `copia` tramite `va_copy` per eseguire la prima chiamata a `vsnprintf` su puntatore nullo e calcolare la lunghezza esatta senza consumare `ap`, chiude `copia` con `va_end`, alloca `len` più un byte per il terminatore nullo e riesegue `vsnprintf` prima di chiudere `ap`. `log_su_stream` inoltra la lista degli argomenti a `vfprintf` aggiungendo prefisso e a capo. `riepilogo_tipato` scorre `spec` rispettando le promozioni predefinite, in particolare estraendo il tipo booleano come `int` tramite `va_arg`, e garantisce la chiamata a `va_end` anche quando un carattere non valido interrompe il ciclo. Gli studenti tendono a riutilizzare lo stesso `va_list` senza `va_copy`, passare un tipo non promosso a `va_arg`, omettere il byte del terminatore nullo o uscire prematuramente senza `va_end`. Risultano valide anche implementazioni che adottano uno `switch` sul carattere di specifica o il modello a salto finale in `formatta_alloc`.

### 21.5 - Sistema diagnostico con macro con argomenti (__FILE__, __LINE__, __func__), static inline e attributi C23

**diagnostica.c**

```c
#include "diagnostica.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static const char *nome_base(const char *path) {
    if (path == nullptr) { return "sconosciuto"; }
    const char *s1 = strrchr(path, '/');
    const char *s2 = strrchr(path, '\\');
    const char *sep = (s1 > s2) ? s1 : s2;
    return (sep != nullptr) ? (sep + 1) : path;
}

static void copia_troncata(char *dst, size_t cap, const char *src) {
    if (src == nullptr) { src = ""; }
    size_t len = strlen(src);
    if (len >= cap) { len = cap - 1; }
    memcpy(dst, src, len);
    dst[len] = '\0';
}

[[nodiscard]] bool diag_registra(registro_diag_t *reg, bool cond, int codice, const char *file, int riga, const char *func) {
    if (reg == nullptr) { return false; }
    if (cond) {
        ++reg->ok;
        return true;
    }
    if (reg->falliti == 0) {
        reg->primo_codice_err = codice;
        reg->prima_riga_err = riga;
        copia_troncata(reg->primo_file, sizeof(reg->primo_file), nome_base(file));
        copia_troncata(reg->prima_func, sizeof(reg->prima_func), func);
    }
    ++reg->falliti;
    return false;
}

[[nodiscard]] bool diag_stampa_riepilogo(const registro_diag_t *reg, [[maybe_unused]] const char *etichetta_debug) {
    if (reg == nullptr) { return false; }
    const char *f = (reg->falliti > 0) ? reg->primo_file : "nessuno";
    const char *fn = (reg->falliti > 0) ? reg->prima_func : "nessuna";
    const char *rv = (reg->prima_riga_err > 0) ? "SI" : "NO";
    return printf("REPORT: ok=%zu falliti=%zu primo_err=%d file=%s func=%s riga_valida=%s\n",
                  reg->ok, reg->falliti, reg->primo_codice_err, f, fn, rv) >= 0;
}

[[noreturn]] void diag_errore_fatale(const char *motivo, const char *file, int riga) {
    fprintf(stderr, "ERRORE FATALE (%s:%d): %s\n", nome_base(file), riga, (motivo != nullptr) ? motivo : "");
    exit(EXIT_FAILURE);
}
```

**diagnostica.h**

```c
#ifndef DIAGNOSTICA_H
#define DIAGNOSTICA_H

#include <stddef.h>
#include <stdint.h>

#define ARRAY_LEN(arr) (sizeof(arr) / sizeof((arr)[0]))
#define VERIFICA_PASSO(reg, cond, codice) \
    diag_registra((reg), (cond), (codice), __FILE__, __LINE__, __func__)

static inline int32_t satura_i32(int32_t x, int32_t lo, int32_t hi) {
    if (x < lo) { return lo; }
    if (x > hi) { return hi; }
    return x;
}

typedef struct registro_diag {
    size_t ok;
    size_t falliti;
    int primo_codice_err;
    int prima_riga_err;
    char primo_file[32];
    char prima_func[32];
} registro_diag_t;

[[nodiscard]] bool diag_registra(registro_diag_t *reg, bool cond, int codice, const char *file, int riga, const char *func);
[[nodiscard]] bool diag_stampa_riepilogo(const registro_diag_t *reg, [[maybe_unused]] const char *etichetta_debug);
[[noreturn]] void diag_errore_fatale(const char *motivo, const char *file, int riga);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "diagnostica.h"

static bool esegui_verifica(registro_diag_t *reg, int32_t val, int32_t lo, int32_t hi) {
    return VERIFICA_PASSO(reg, val >= lo && val <= hi, 101);
}

int main(void) {
    const int32_t soglie[] = {10, 20, 30, 40, 50};
    registro_diag_t reg = {};
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long v = 0, lo = 0, hi = 0;
        if (strcmp(cmd, "ARRAY") == 0 && sscanf(riga, "ARRAY %c", &extra) != 1) {
            printf("ARRAY_LEN: %zu\n", ARRAY_LEN(soglie));
        } else if (strcmp(cmd, "CHECK") == 0 && sscanf(riga, "CHECK %lld %lld %lld %c", &v, &lo, &hi, &extra) == 3) {
            bool ok = esegui_verifica(&reg, (int32_t)v, (int32_t)lo, (int32_t)hi);
            printf("CHECK %" PRId32 " [%" PRId32 "..%" PRId32 "]: %s\n", (int32_t)v, (int32_t)lo, (int32_t)hi, ok ? "OK" : "FALLITO");
        } else if (strcmp(cmd, "CLAMP") == 0 && sscanf(riga, "CLAMP %lld %lld %lld %c", &v, &lo, &hi, &extra) == 3 && lo <= hi) {
            int32_t c = (int32_t)v;
            int32_t r = satura_i32(++c, (int32_t)lo, (int32_t)hi);
            if (v < 0) {
                printf("CLAMP(++(%lld), %" PRId32 ", %" PRId32 ") -> %" PRId32 " (c=%" PRId32 ")\n", v, (int32_t)lo, (int32_t)hi, r, c);
            } else {
                printf("CLAMP(++%lld, %" PRId32 ", %" PRId32 ") -> %" PRId32 " (c=%" PRId32 ")\n", v, (int32_t)lo, (int32_t)hi, r, c);
            }
        } else if (strcmp(cmd, "REPORT") == 0 && sscanf(riga, "REPORT %c", &extra) != 1) {
            if (!diag_stampa_riepilogo(&reg, "debug_main")) {
                diag_errore_fatale("errore di stampa", __FILE__, __LINE__);
            }
        } else {
            diag_errore_fatale("comando non valido", __FILE__, __LINE__);
        }
    }
    return EXIT_SUCCESS;
}
```

Il modulo diagnostico combina preprocessore e attributi C23: `diagnostica.h` definisce `ARRAY_LEN` e `VERIFICA_PASSO` come macro con argomenti pienamente parentesizzate affinché `__FILE__`, `__LINE__` e `__func__` vengano espansi nel punto di chiamata dentro `esegui_verifica`, mentre `satura_i32` è una funzione `static` e `inline` che valuta l'argomento incrementato `c` una volta sola. I prototipi usano gli attributi per imporre il controllo dell'esito, silenziare parametri diagnostici e segnalare funzioni che non ritornano come `diag_errore_fatale`, che stampa su `stderr` e termina con `exit`. In `diagnostica.c`, `diag_registra` salva solo i dettagli del primo errore estraendo il nome base del file con `strrchr`. Errori frequenti sono trasformare `VERIFICA_PASSO` in una funzione normale (perdendo riga e funzione chiamante), scrivere `satura_i32` come macro causando doppio incremento, o ignorare gli esiti marcati come non scartabili. Sono accettabili varianti che usano `snprintf` in `copia_troncata` o una logica equivalente per estrarre il nome base.

### 21.6 - Elaboratore batch con arresto controllato via <signal.h> (volatile sig_atomic_t, signal, raise) e difesa da UB

```c
#include <inttypes.h>
#include <signal.h>
#include <stdckdint.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static volatile sig_atomic_t stato_segnale = 0;

static void gestore_arresto(int sig) {
    stato_segnale = (sig == SIGINT) ? 1 : 2;
    (void)signal(sig, gestore_arresto);
}

static bool aggiungi_risultato(int32_t **arr, size_t *len, size_t *cap, int32_t val) {
    if (*len == *cap) {
        size_t nuova = (*cap == 0) ? 4 : (*cap * 2);
        size_t byte_tot = 0;
        if (ckd_mul(&byte_tot, nuova, sizeof(**arr))) { return false; }
        int32_t *tmp = realloc(*arr, byte_tot);
        if (tmp == nullptr) { return false; }
        *arr = tmp;
        *cap = nuova;
    }
    (*arr)[(*len)++] = val;
    return true;
}

int main(void) {
    if (signal(SIGINT, gestore_arresto) == SIG_ERR || signal(SIGTERM, gestore_arresto) == SIG_ERR) {
        fprintf(stderr, "Errore nella registrazione dei gestori di segnale.\n");
        return EXIT_FAILURE;
    }
    int32_t *risultati = nullptr;
    size_t len = 0, cap = 0;
    char riga[128], cmd[24], extra = '\0';

    while (stato_segnale == 0 && fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        int id = 0;
        long long a = 0, b = 0;
        if (strcmp(cmd, "WORK") == 0 && sscanf(riga, "WORK %d %lld %lld %c", &id, &a, &b, &extra) == 3 &&
            a >= INT32_MIN && a <= INT32_MAX && b >= INT32_MIN && b <= INT32_MAX) {
            int32_t somma = 0;
            if (ckd_add(&somma, (int32_t)a, (int32_t)b)) {
                printf("WORK %d: OVERFLOW EVITATO\n", id);
            } else {
                if (!aggiungi_risultato(&risultati, &len, &cap, somma)) {
                    free(risultati);
                    return EXIT_FAILURE;
                }
                printf("WORK %d: %" PRId32 "\n", id, somma);
            }
        } else if (strcmp(cmd, "IGNORA_TERM") == 0 && sscanf(riga, "IGNORA_TERM %c", &extra) != 1) {
            if (signal(SIGTERM, SIG_IGN) == SIG_ERR) { free(risultati); return EXIT_FAILURE; }
            printf("SIGTERM: IGNORATO\n");
        } else if (strcmp(cmd, "RIATTIVA_TERM") == 0 && sscanf(riga, "RIATTIVA_TERM %c", &extra) != 1) {
            if (signal(SIGTERM, gestore_arresto) == SIG_ERR) { free(risultati); return EXIT_FAILURE; }
            printf("SIGTERM: GESTITO\n");
        } else if (strcmp(cmd, "RAISE_INT") == 0 && sscanf(riga, "RAISE_INT %c", &extra) != 1) {
            if (raise(SIGINT) != 0) { free(risultati); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "RAISE_TERM") == 0 && sscanf(riga, "RAISE_TERM %c", &extra) != 1) {
            if (raise(SIGTERM) != 0) { free(risultati); return EXIT_FAILURE; }
            if (stato_segnale == 0) { printf("Dopo RAISE_TERM: ancora attivo\n"); }
        } else {
            free(risultati);
            return EXIT_FAILURE;
        }
    }
    (void)signal(SIGINT, SIG_DFL);
    (void)signal(SIGTERM, SIG_DFL);
    int64_t somma_tot = 0;
    for (size_t i = 0; i < len; ++i) {
        somma_tot += risultati[i];
    }
    const char *causa = "EOF";
    if (stato_segnale == 1) { causa = "SIGINT"; }
    else if (stato_segnale == 2) { causa = "SIGTERM"; }
    printf("Arresto: %s (completati=%zu, somma=%" PRId64 ")\n", causa, len, somma_tot);
    free(risultati);
    return EXIT_SUCCESS;
}
```

La soluzione gestisce i segnali rispettando i vincoli dello standard: `stato_segnale` è dichiarato statico, `volatile` e di tipo `sig_atomic_t`, e `gestore_arresto` si limita ad aggiornarlo e a reinstallarsi con `signal`, evitando funzioni non sicure come `printf`, `malloc` o `free`. In `main`, i gestori per `SIGINT` e `SIGTERM` sono registrati verificando `SIG_ERR`; l'array dinamico dei risultati cresce con `realloc` protetto da `ckd_mul` e ogni operazione usa `ckd_add` per prevenire l'overflow con segno. I comandi di controllo mostrano l'effetto di `SIG_IGN` e `raise`, mentre all'uscita del ciclo il programma ripristina `SIG_DFL`, somma i risultati in `int64_t` e libera la memoria. Errori tipici degli studenti sono stampare o liberare memoria dentro il gestore, omettere `volatile` o `sig_atomic_t`, oppure non controllare `SIG_ERR`. È valida anche un'implementazione che usi `strtoll` per il parsing o incapsuli l'array dinamico in una `struct`.

## Capitolo 22 - Gestione avanzata della memoria

### 22.1 - Pianificatore di allineamento e layout di struct con alignas, max_align_t e ckd_add

```c
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct blocco_32 {
    alignas(32) uint8_t dati[20];
} blocco_32_t;

static alignas(max_align_t) unsigned char buf_max[128];
static blocco_32_t arr_32[3];

static bool e_potenza_di_due(size_t a) {
    return a != 0 && (a & (a - 1)) == 0;
}

static bool arrotonda_allineamento(size_t n, size_t allin, size_t *out) {
    if (!e_potenza_di_due(allin) || out == nullptr) {
        return false;
    }
    size_t somma = 0;
    if (ckd_add(&somma, n, allin - 1)) {
        return false;
    }
    *out = somma & ~(allin - 1);
    return true;
}

static bool puntatore_allineato(const void *p, size_t allin) {
    if (p == nullptr || !e_potenza_di_due(allin)) {
        return false;
    }
    return ((uintptr_t)p & (uintptr_t)(allin - 1)) == 0;
}

static bool gestisci_layout(size_t k) {
    size_t offset = 0, pad_interno = 0, max_allin = 1;
    char riga[128], extra = '\0';
    for (size_t i = 0; i < k; ++i) {
        size_t dim = 0, allin = 0;
        if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
            sscanf(riga, "%zu %zu %c", &dim, &allin, &extra) != 2 ||
            dim == 0 || !e_potenza_di_due(allin)) {
            return false;
        }
        size_t off_allin = 0, nuovo_off = 0;
        if (!arrotonda_allineamento(offset, allin, &off_allin) ||
            ckd_add(&nuovo_off, off_allin, dim)) {
            return false;
        }
        size_t pad = off_allin - offset;
        pad_interno += pad;
        printf("  campo %zu: offset=%zu dim=%zu allin=%zu pad=%zu\n",
               i, off_allin, dim, allin, pad);
        offset = nuovo_off;
        if (allin > max_allin) {
            max_allin = allin;
        }
    }
    size_t dim_tot = 0;
    if (!arrotonda_allineamento(offset, max_allin, &dim_tot)) {
        return false;
    }
    printf("LAYOUT(%zu): dim=%zu allin=%zu pad_interno=%zu pad_coda=%zu\n",
           k, dim_tot, max_allin, pad_interno, dim_tot - offset);
    return true;
}

int main(void) {
    char riga[128], cmd[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        size_t dim = 0, allin = 0, ris = 0;
        if (strcmp(cmd, "ALIGN") == 0 && sscanf(riga, "ALIGN %zu %zu %c", &dim, &allin, &extra) == 2) {
            if (arrotonda_allineamento(dim, allin, &ris)) {
                printf("ALIGN(%zu, %zu) = %zu\n", dim, allin, ris);
            } else {
                printf("ALIGN(%zu, %zu) = ERRORE\n", dim, allin);
            }
        } else if (strcmp(cmd, "ALIGN_MAX") == 0 && sscanf(riga, "ALIGN_MAX %zu %c", &allin, &extra) == 1) {
            bool ok = arrotonda_allineamento(SIZE_MAX, allin, &ris);
            printf("ALIGN(SIZE_MAX, %zu) = %s\n", allin, ok ? "OK" : "ERRORE");
        } else if (strcmp(cmd, "LAYOUT") == 0 && sscanf(riga, "LAYOUT %zu %c", &dim, &extra) == 1 && dim <= 16) {
            if (!gestisci_layout(dim)) { return EXIT_FAILURE; }
        } else if (strcmp(cmd, "CHECK_STATIC") == 0 && sscanf(riga, "CHECK_STATIC %c", &extra) != 1) {
            bool max_ok = puntatore_allineato(buf_max, alignof(max_align_t));
            bool arr_ok = true;
            for (size_t i = 0; i < 3; ++i) {
                if (!puntatore_allineato(&arr_32[i], 32)) { arr_ok = false; }
            }
            printf("CHECK_STATIC: max_align_ok=%d align32=%zu sizeof32=%zu array_ok=%d\n",
                   max_ok ? 1 : 0, alignof(blocco_32_t), sizeof(blocco_32_t), arr_ok ? 1 : 0);
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento verifica le potenze di due con `e_potenza_di_due` escludendo lo zero e implementa `arrotonda_allineamento` sommando `n` e il passo ridotto di uno tramite `ckd_add` per intercettare l'overflow vicino a `SIZE_MAX` prima del mascheramento bit a bit. La funzione `puntatore_allineato` converte l'indirizzo in `uintptr_t` per controllarne i bit meno significativi. La struttura `blocco_32_t` impone `alignas` a 32 byte sul campo `dati`, portando la dimensione complessiva a 32 byte affinché ogni elemento di `arr_32` resti allineato. In `gestisci_layout`, `offset` avanza allineando ciascun campo e sommando padding interno e padding di coda. Gli errori più frequenti degli studenti sono accettare zero come potenza di due, trascurare l'overflow con `SIZE_MAX` o confondere il padding interno con quello finale della struttura. È valida anche una soluzione che raccolga i campi in un array prima di calcolare e stampare il layout.

### 22.2 - Allocatore ad arena su buffer statico con allineamento esplicito e marche di ripristino

**arena_st.c**

```c
#include "arena_st.h"
#include <stdckdint.h>
#include <stdint.h>

static bool potenza_di_due(size_t a) {
    return a != 0 && (a & (a - 1)) == 0;
}

bool arena_init(arena_t *a, void *buffer, size_t cap) {
    if (a == nullptr || buffer == nullptr || cap == 0) {
        return false;
    }
    if (((uintptr_t)buffer & (uintptr_t)(alignof(max_align_t) - 1)) != 0) {
        return false;
    }
    a->base = buffer;
    a->cap = cap;
    a->usati = 0;
    a->picco = 0;
    return true;
}

void *arena_alloca_allineato(arena_t *a, size_t dim, size_t allin) {
    if (a == nullptr || a->base == nullptr || dim == 0 || !potenza_di_due(allin)) {
        return nullptr;
    }
    uintptr_t curr = (uintptr_t)(a->base + a->usati);
    size_t resto = (size_t)(curr & (uintptr_t)(allin - 1));
    size_t pad = (resto == 0) ? 0 : (allin - resto);
    size_t inizio = 0, fine = 0;
    if (ckd_add(&inizio, a->usati, pad) || ckd_add(&fine, inizio, dim) || fine > a->cap) {
        return nullptr;
    }
    a->usati = fine;
    if (a->usati > a->picco) {
        a->picco = a->usati;
    }
    return a->base + inizio;
}

void *arena_alloca(arena_t *a, size_t dim) {
    return arena_alloca_allineato(a, dim, alignof(max_align_t));
}

size_t arena_marca(const arena_t *a) {
    return (a != nullptr) ? a->usati : 0;
}

bool arena_ripristina(arena_t *a, size_t marca) {
    if (a == nullptr || marca > a->usati) {
        return false;
    }
    a->usati = marca;
    return true;
}

void arena_reset(arena_t *a) {
    if (a != nullptr) {
        a->usati = 0;
    }
}
```

**arena_st.h**

```c
#ifndef ARENA_ST_H
#define ARENA_ST_H

#include <stddef.h>

typedef struct arena {
    unsigned char *base;
    size_t cap;
    size_t usati;
    size_t picco;
} arena_t;

bool arena_init(arena_t *a, void *buffer, size_t cap);
void *arena_alloca_allineato(arena_t *a, size_t dim, size_t allin);
void *arena_alloca(arena_t *a, size_t dim);
size_t arena_marca(const arena_t *a);
bool arena_ripristina(arena_t *a, size_t marca);
void arena_reset(arena_t *a);

#endif
```

**main.c**

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "arena_st.h"

static_assert(64 >= alignof(max_align_t));
static alignas(64) unsigned char mem_arena[256];

int main(void) {
    arena_t arena = {};
    if (!arena_init(&arena, mem_arena, sizeof(mem_arena))) {
        return EXIT_FAILURE;
    }
    size_t marche[8] = {};
    size_t n_marche = 0;
    char riga[128], cmd[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        size_t dim = 0, allin = 0;
        if (strcmp(cmd, "ALLOC") == 0 && sscanf(riga, "ALLOC %zu %zu %c", &dim, &allin, &extra) == 2) {
            void *p = arena_alloca_allineato(&arena, dim, allin);
            if (p != nullptr) {
                bool ok = ((uintptr_t)p & (uintptr_t)(allin - 1)) == 0;
                memset(p, 0x5A, dim);
                printf("ALLOC(%zu, %zu): OK usati=%zu allin_ok=%d\n", dim, allin, arena.usati, ok ? 1 : 0);
            } else {
                printf("ALLOC(%zu, %zu): OOM\n", dim, allin);
            }
        } else if (strcmp(cmd, "ALLOC_DEF") == 0 && sscanf(riga, "ALLOC_DEF %zu %c", &dim, &extra) == 1) {
            void *p = arena_alloca(&arena, dim);
            if (p != nullptr) {
                bool ok = ((uintptr_t)p & (uintptr_t)(alignof(max_align_t) - 1)) == 0;
                memset(p, 0x3C, dim);
                printf("ALLOC_DEF(%zu): OK allin_ok=%d\n", dim, ok ? 1 : 0);
            } else {
                printf("ALLOC_DEF(%zu): OOM\n", dim);
            }
        } else if (strcmp(cmd, "MARK") == 0 && sscanf(riga, "MARK %c", &extra) != 1) {
            if (n_marche >= 8) { return EXIT_FAILURE; }
            marche[n_marche++] = arena_marca(&arena);
            printf("MARK #%zu: pos=%zu\n", n_marche, marche[n_marche - 1]);
        } else if (strcmp(cmd, "RESTORE") == 0 && sscanf(riga, "RESTORE %c", &extra) != 1) {
            if (n_marche == 0) {
                printf("RESTORE: VUOTA\n");
            } else {
                arena_ripristina(&arena, marche[--n_marche]);
                printf("RESTORE: OK usati=%zu\n", arena.usati);
            }
        } else if (strcmp(cmd, "RESET") == 0 && sscanf(riga, "RESET %c", &extra) != 1) {
            arena_reset(&arena);
            n_marche = 0;
            printf("RESET: usati=%zu\n", arena.usati);
        } else if (strcmp(cmd, "STATS") == 0 && sscanf(riga, "STATS %c", &extra) != 1) {
            printf("STATS: usati=%zu picco=%zu cap=%zu\n", arena.usati, arena.picco, arena.cap);
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

Il modulo realizza un allocatore ad arena su tre file senza alcuna chiamata a `malloc`, appoggiandosi al buffer statico `mem_arena` allineato a 64 byte con `alignas` e verificato con `static_assert`. `arena_init` controlla che il buffer rispetti `alignof` su `max_align_t`. In `arena_alloca_allineato`, il padding viene calcolato sull'indirizzo effettivo corrente convertito in `uintptr_t`, controllando poi entrambi i sommandi con `ckd_add` prima di verificare la capacità e aggiornare `usati` e `picco`. Le funzioni `arena_marca`, `arena_ripristina` e `arena_reset` offrono rilasci parziali annidati e azzeramento in tempo costante preservando sempre il picco storico. Gli studenti sbagliano spesso calcolando il resto solo su `usati` anziché sull'indirizzo reale, dimenticando i controlli di overflow o azzerando `picco` durante `arena_reset`. Risultano valide anche varianti che gestiscono la pila delle marche dentro una struttura di contesto separata mantenendo invariata l'interfaccia pubblica.

### 22.3 - Allocatore a pool generico opaco con rilevamento di doppia liberazione e puntatori estranei

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "pool_blocchi.h"

typedef struct sessione {
    uint32_t id;
    int64_t punti;
    char tag[12];
} sessione_t;

static const char *nome_esito(pool_esito_t e) {
    switch (e) {
        case POOL_OK: return "OK";
        case POOL_ERR_NULLO: return "NULLO";
        case POOL_ERR_FUORI_POOL: return "FUORI_POOL";
        case POOL_ERR_DOPPIA_FREE: return "DOPPIA_FREE";
        default: return "ERRORE";
    }
}

int main(void) {
    pool_t *pool = nullptr;
    sessione_t *slots[16] = {};
    char riga[128], cmd[24], tag[12], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        size_t n = 0, idx = 0;
        unsigned long id = 0;
        long long punti = 0;
        if (strcmp(cmd, "INIT") == 0 && sscanf(riga, "INIT %zu %c", &n, &extra) == 1 && n >= 1 && n <= 16) {
            pool_distruggi(pool);
            memset(slots, 0, sizeof(slots));
            pool = pool_crea(sizeof(sessione_t), n);
            if (pool == nullptr) { return EXIT_FAILURE; }
            printf("INIT: cap=%zu\n", pool_capacita(pool));
        } else if (strcmp(cmd, "NEW") == 0 && pool != nullptr &&
                   sscanf(riga, "NEW %zu %lu %lld %11s %c", &idx, &id, &punti, tag, &extra) == 4 && idx < 16) {
            sessione_t *s = pool_alloca(pool);
            if (s == nullptr) {
                printf("NEW[%zu]: PIENO\n", idx);
            } else {
                s->id = (uint32_t)id;
                s->punti = (int64_t)punti;
                snprintf(s->tag, sizeof(s->tag), "%s", tag);
                slots[idx] = s;
                bool ok = ((uintptr_t)s & (uintptr_t)(alignof(sessione_t) - 1)) == 0;
                printf("NEW[%zu]: OK allin_ok=%d\n", idx, ok ? 1 : 0);
            }
        } else if (strcmp(cmd, "SHOW") == 0 && sscanf(riga, "SHOW %zu %c", &idx, &extra) == 1 && idx < 16 && slots[idx] != nullptr) {
            printf("SHOW[%zu]: id=%" PRIu32 " punti=%" PRId64 " tag=%s\n", idx, slots[idx]->id, slots[idx]->punti, slots[idx]->tag);
        } else if (strcmp(cmd, "FREE") == 0 && pool != nullptr && sscanf(riga, "FREE %zu %c", &idx, &extra) == 1 && idx < 16) {
            printf("FREE[%zu]: %s\n", idx, nome_esito(pool_libera(pool, slots[idx])));
        } else if (strcmp(cmd, "FREE_BAD") == 0 && pool != nullptr && sscanf(riga, "FREE_BAD %c", &extra) != 1) {
            int locale = 42;
            pool_esito_t e1 = pool_libera(pool, nullptr);
            pool_esito_t e2 = pool_libera(pool, &locale);
            const char *s3 = "SALTATO";
            if (slots[0] != nullptr) {
                s3 = nome_esito(pool_libera(pool, (unsigned char *)slots[0] + 1));
            }
            printf("FREE_BAD: null=%s stack=%s disallin=%s\n", nome_esito(e1), nome_esito(e2), s3);
        } else if (strcmp(cmd, "STATS") == 0 && pool != nullptr && sscanf(riga, "STATS %c", &extra) != 1) {
            printf("STATS: liberi=%zu occupati=%zu tot=%zu picco=%zu\n",
                   pool_liberi(pool), pool_occupati(pool), pool_capacita(pool), pool_picco(pool));
        } else {
            pool_distruggi(pool);
            return EXIT_FAILURE;
        }
    }
    pool_distruggi(pool);
    return EXIT_SUCCESS;
}
```

**pool_blocchi.c**

```c
#include "pool_blocchi.h"
#include <stdckdint.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

struct pool {
    unsigned char *memoria;
    uint8_t *occupato;
    void *testa_libera;
    size_t passo;
    size_t n_blocchi;
    size_t n_occupati;
    size_t picco;
};

pool_t *pool_crea(size_t dim_blocco, size_t n_blocchi) {
    if (dim_blocco == 0 || n_blocchi == 0) { return nullptr; }
    size_t min_dim = (dim_blocco < sizeof(void *)) ? sizeof(void *) : dim_blocco;
    size_t allin = alignof(max_align_t);
    size_t somma = 0, tot_byte = 0;
    if (ckd_add(&somma, min_dim, allin - 1)) { return nullptr; }
    size_t passo = somma & ~(allin - 1);
    if (ckd_mul(&tot_byte, n_blocchi, passo)) { return nullptr; }
    pool_t *p = calloc(1, sizeof(*p));
    if (p == nullptr) { return nullptr; }
    p->memoria = malloc(tot_byte);
    p->occupato = calloc(n_blocchi, sizeof(*p->occupato));
    if (p->memoria == nullptr || p->occupato == nullptr) {
        free(p->memoria); free(p->occupato); free(p);
        return nullptr;
    }
    p->passo = passo;
    p->n_blocchi = n_blocchi;
    for (size_t i = 0; i < n_blocchi; ++i) {
        void *prox = (i + 1 < n_blocchi) ? (void *)(p->memoria + (i + 1) * passo) : nullptr;
        memcpy(p->memoria + i * passo, &prox, sizeof(prox));
    }
    p->testa_libera = p->memoria;
    return p;
}

void pool_distruggi(pool_t *p) {
    if (p == nullptr) { return; }
    free(p->memoria);
    free(p->occupato);
    free(p);
}

void *pool_alloca(pool_t *p) {
    if (p == nullptr || p->testa_libera == nullptr) { return nullptr; }
    void *blocco = p->testa_libera;
    void *prox = nullptr;
    memcpy(&prox, blocco, sizeof(prox));
    p->testa_libera = prox;
    size_t idx = (size_t)((unsigned char *)blocco - p->memoria) / p->passo;
    p->occupato[idx] = 1;
    ++p->n_occupati;
    if (p->n_occupati > p->picco) { p->picco = p->n_occupati; }
    return blocco;
}

pool_esito_t pool_libera(pool_t *p, void *ptr) {
    if (p == nullptr || ptr == nullptr) { return POOL_ERR_NULLO; }
    uintptr_t addr = (uintptr_t)ptr;
    uintptr_t base = (uintptr_t)p->memoria;
    uintptr_t fine = base + p->n_blocchi * p->passo;
    if (addr < base || addr >= fine || ((addr - base) % p->passo) != 0) {
        return POOL_ERR_FUORI_POOL;
    }
    size_t idx = (size_t)(addr - base) / p->passo;
    if (p->occupato[idx] == 0) { return POOL_ERR_DOPPIA_FREE; }
    p->occupato[idx] = 0;
    memcpy(ptr, &p->testa_libera, sizeof(p->testa_libera));
    p->testa_libera = ptr;
    --p->n_occupati;
    return POOL_OK;
}

size_t pool_liberi(const pool_t *p) { return (p != nullptr) ? (p->n_blocchi - p->n_occupati) : 0; }
size_t pool_occupati(const pool_t *p) { return (p != nullptr) ? p->n_occupati : 0; }
size_t pool_picco(const pool_t *p) { return (p != nullptr) ? p->picco : 0; }
size_t pool_capacita(const pool_t *p) { return (p != nullptr) ? p->n_blocchi : 0; }
```

**pool_blocchi.h**

```c
#ifndef POOL_BLOCCHI_H
#define POOL_BLOCCHI_H

#include <stddef.h>

typedef struct pool pool_t;

typedef enum pool_esito {
    POOL_OK = 0,
    POOL_ERR_NULLO,
    POOL_ERR_FUORI_POOL,
    POOL_ERR_DOPPIA_FREE
} pool_esito_t;

pool_t *pool_crea(size_t dim_blocco, size_t n_blocchi);
void pool_distruggi(pool_t *p);
void *pool_alloca(pool_t *p);
pool_esito_t pool_libera(pool_t *p, void *ptr);
size_t pool_liberi(const pool_t *p);
size_t pool_occupati(const pool_t *p);
size_t pool_picco(const pool_t *p);
size_t pool_capacita(const pool_t *p);

#endif
```

L'allocatore a pool è progettato come tipo opaco in `pool_blocchi.h` e `pool_blocchi.c`: `pool_crea` calcola lo stride `passo` arrotondando il massimo tra `dim_blocco` e la dimensione di un puntatore al multiplo di `alignof` su `max_align_t` con `ckd_add` e `ckd_mul`. La memoria grezza è ottenuta con `malloc` affinché il riciclo dei blocchi per `sessione_t` rispetti il tipo effettivo C23, mentre i collegamenti `prox` della lista libera intrusiva vengono letti e scritti esclusivamente con `memcpy` per evitare violazioni di strict aliasing. In `pool_libera`, gli indirizzi vengono confrontati tramite `uintptr_t` per respingere puntatori estranei o disallineati senza confronto diretto tra puntatori non correlati, e la tabella `occupato` intercetta ogni doppia liberazione. Errori tipici sono accedere al blocco libero con cast a doppio puntatore, dimenticare il controllo sul disallineamento o non proteggersi dalla doppia liberazione. È accettabile sostituire `occupato` con un campo di bit compatto o memorizzare indici al posto di puntatori tramite `memcpy`.

### 22.4 - Allocatore con lista libera (first-fit, splitting, coalescing) per serie con campo array flessibile

**alloc_libera.c**

```c
#include "alloc_libera.h"
#include <stdckdint.h>
#include <stdlib.h>

static constexpr size_t ALLIN_FL = (alignof(max_align_t) > 16) ? alignof(max_align_t) : 16;
static constexpr uint32_t MAGICO_FL = 0x464C4F4BU;

typedef struct blocco_fl {
    alignas(ALLIN_FL) size_t dim;
    struct blocco_fl *prox;
    uint32_t magico;
    bool libero;
} blocco_fl_t;

static_assert(sizeof(blocco_fl_t) % ALLIN_FL == 0);

struct alloc_fl {
    unsigned char *memoria;
    size_t cap;
    blocco_fl_t *testa;
};

alloc_fl_t *fl_crea(size_t cap_byte) {
    size_t cap = cap_byte & ~(ALLIN_FL - 1);
    if (cap < sizeof(blocco_fl_t) + ALLIN_FL) { return nullptr; }
    alloc_fl_t *a = calloc(1, sizeof(*a));
    if (a == nullptr) { return nullptr; }
    a->memoria = malloc(cap);
    if (a->memoria == nullptr) { free(a); return nullptr; }
    a->cap = cap;
    a->testa = (blocco_fl_t *)(void *)a->memoria;
    a->testa->dim = cap - sizeof(blocco_fl_t);
    a->testa->prox = nullptr;
    a->testa->magico = MAGICO_FL;
    a->testa->libero = true;
    return a;
}

void fl_distruggi(alloc_fl_t *a) {
    if (a == nullptr) { return; }
    free(a->memoria);
    free(a);
}

void *fl_alloca(alloc_fl_t *a, size_t dim) {
    if (a == nullptr || dim == 0) { return nullptr; }
    size_t somma = 0;
    if (ckd_add(&somma, dim, ALLIN_FL - 1)) { return nullptr; }
    size_t req = somma & ~(ALLIN_FL - 1);
    for (blocco_fl_t *cur = a->testa; cur != nullptr; cur = cur->prox) {
        if (!cur->libero || cur->dim < req) { continue; }
        unsigned char *payload = (unsigned char *)cur + sizeof(blocco_fl_t);
        if (cur->dim >= req + sizeof(blocco_fl_t) + ALLIN_FL) {
            blocco_fl_t *resto = (blocco_fl_t *)(void *)(payload + req);
            resto->dim = cur->dim - req - sizeof(blocco_fl_t);
            resto->prox = cur->prox;
            resto->magico = MAGICO_FL;
            resto->libero = true;
            cur->dim = req;
            cur->prox = resto;
        }
        cur->libero = false;
        return payload;
    }
    return nullptr;
}

bool fl_libera(alloc_fl_t *a, void *ptr) {
    if (a == nullptr || ptr == nullptr) { return false; }
    blocco_fl_t *trovato = nullptr;
    for (blocco_fl_t *cur = a->testa; cur != nullptr; cur = cur->prox) {
        if ((void *)((unsigned char *)cur + sizeof(blocco_fl_t)) == ptr) {
            trovato = cur;
            break;
        }
    }
    if (trovato == nullptr || trovato->magico != MAGICO_FL || trovato->libero) { return false; }
    trovato->libero = true;
    blocco_fl_t *b = a->testa;
    while (b != nullptr && b->prox != nullptr) {
        if (b->libero && b->prox->libero) {
            b->dim += sizeof(blocco_fl_t) + b->prox->dim;
            b->prox = b->prox->prox;
        } else {
            b = b->prox;
        }
    }
    return true;
}

void fl_statistiche(const alloc_fl_t *a, fl_stats_t *st) {
    if (st == nullptr) { return; }
    *st = (fl_stats_t){};
    if (a == nullptr) { return; }
    for (const blocco_fl_t *c = a->testa; c != nullptr; c = c->prox) {
        ++st->blocchi_tot;
        if (c->libero) {
            ++st->blocchi_lib;
            st->byte_lib += c->dim;
            if (c->dim > st->max_blocco_lib) { st->max_blocco_lib = c->dim; }
        } else {
            ++st->blocchi_occ;
            st->byte_occ += c->dim;
        }
    }
}
```

**alloc_libera.h**

```c
#ifndef ALLOC_LIBERA_H
#define ALLOC_LIBERA_H

#include <stddef.h>
#include <stdint.h>

typedef struct alloc_fl alloc_fl_t;

typedef struct fl_stats {
    size_t blocchi_tot;
    size_t blocchi_occ;
    size_t blocchi_lib;
    size_t byte_occ;
    size_t byte_lib;
    size_t max_blocco_lib;
} fl_stats_t;

typedef struct serie_dati {
    uint32_t id;
    size_t len;
    int32_t valori[];
} serie_dati_t;

alloc_fl_t *fl_crea(size_t cap_byte);
void fl_distruggi(alloc_fl_t *a);
void *fl_alloca(alloc_fl_t *a, size_t dim);
bool fl_libera(alloc_fl_t *a, void *ptr);
void fl_statistiche(const alloc_fl_t *a, fl_stats_t *st);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "alloc_libera.h"

static bool gestisci_new(alloc_fl_t *al, serie_dati_t **handle, const char *riga) {
    size_t slot = 0, k = 0;
    unsigned long id = 0;
    int pos = 0;
    if (sscanf(riga, "NEW %zu %lu %zu%n", &slot, &id, &k, &pos) != 3 || slot >= 16 || k > 32) {
        return false;
    }
    size_t byte_arr = 0, byte_tot = 0;
    if (ckd_mul(&byte_arr, k, sizeof(int32_t)) || ckd_add(&byte_tot, offsetof(serie_dati_t, valori), byte_arr)) {
        return false;
    }
    int32_t tmp[32] = {};
    const char *p = riga + pos;
    for (size_t i = 0; i < k; ++i) {
        long v = 0;
        int avanz = 0;
        if (sscanf(p, "%ld%n", &v, &avanz) != 1 || v < INT32_MIN || v > INT32_MAX) { return false; }
        tmp[i] = (int32_t)v;
        p += avanz;
    }
    serie_dati_t *s = fl_alloca(al, byte_tot);
    if (s == nullptr) {
        printf("NEW[%zu]: OOM\n", slot);
        return true;
    }
    s->id = (uint32_t)id;
    s->len = k;
    if (k > 0) { memcpy(s->valori, tmp, k * sizeof(int32_t)); }
    handle[slot] = s;
    bool ok = ((uintptr_t)s & (uintptr_t)(alignof(serie_dati_t) - 1)) == 0;
    printf("NEW[%zu]: OK id=%" PRIu32 " len=%zu allin_ok=%d\n", slot, s->id, s->len, ok ? 1 : 0);
    return true;
}

int main(void) {
    alloc_fl_t *al = nullptr;
    serie_dati_t *handle[16] = {};
    char riga[256], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t n = 0;
        if (strcmp(cmd, "INIT") == 0 && sscanf(riga, "INIT %zu %c", &n, &extra) == 1) {
            fl_distruggi(al);
            memset(handle, 0, sizeof(handle));
            al = fl_crea(n);
            if (al == nullptr) { return EXIT_FAILURE; }
            printf("INIT: cap=%zu\n", n);
        } else if (strcmp(cmd, "NEW") == 0 && al != nullptr) {
            if (!gestisci_new(al, handle, riga)) { fl_distruggi(al); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "SUM") == 0 && sscanf(riga, "SUM %zu %c", &n, &extra) == 1 && n < 16 && handle[n] != nullptr) {
            int64_t somma = 0;
            for (size_t i = 0; i < handle[n]->len; ++i) { somma += handle[n]->valori[i]; }
            printf("SUM[%zu]: id=%" PRIu32 " somma=%" PRId64 "\n", n, handle[n]->id, somma);
        } else if (strcmp(cmd, "FREE") == 0 && al != nullptr && sscanf(riga, "FREE %zu %c", &n, &extra) == 1 && n < 16) {
            printf("FREE[%zu]: %s\n", n, fl_libera(al, handle[n]) ? "OK" : "ERRORE");
        } else if (strcmp(cmd, "MAP") == 0 && al != nullptr && sscanf(riga, "MAP %c", &extra) != 1) {
            fl_stats_t st = {};
            fl_statistiche(al, &st);
            printf("MAP: blocchi=%zu occ=%zu lib=%zu byte_occ=%zu byte_lib=%zu max_lib=%zu\n",
                   st.blocchi_tot, st.blocchi_occ, st.blocchi_lib, st.byte_occ, st.byte_lib, st.max_blocco_lib);
        } else {
            fl_distruggi(al); return EXIT_FAILURE;
        }
    }
    fl_distruggi(al);
    return EXIT_SUCCESS;
}
```

L'esercizio unisce una struttura con campo array flessibile (`serie_dati_t`) a un allocatore generico con lista libera. In `alloc_libera.c`, l'intestazione `blocco_fl_t` usa `alignas` su `ALLIN_FL` e `static_assert` per garantire che il payload successivo sia sempre allineato. `fl_alloca` arrotonda la richiesta con `ckd_add`, cerca il primo blocco libero adatto (first-fit) ed esegue lo splitting quando il residuo ospita una nuova intestazione e almeno `ALLIN_FL` byte. `fl_libera` verifica la validità del blocco tramite il valore `magico`, respinge doppie liberazioni e fonde i blocchi liberi adiacenti (coalescing) per recuperare la frammentazione esterna. In `main.c`, `gestisci_new` calcola la dimensione tramite `offsetof` su `valori`, `ckd_mul` e `ckd_add`. Gli errori più comuni riguardano il calcolo errato dello spazio nello splitting, l'omissione del coalescing completo o l'uso di `sizeof` senza considerare l'array flessibile. Una variante valida può impiegare una lista doppiamente concatenata per fondere i blocchi adiacenti in tempo costante.

### 22.5 - Allocatore diagnostico con canarini di confine, poisoning, ispezione bit via memcpy e kernel restrict

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "mem_diag.h"

static bool gestisci_axpy(diag_ctx_t *ctx, const char *riga) {
    float k = 0.0f;
    size_t n = 0;
    int pos = 0;
    if (sscanf(riga, "AXPY %f %zu%n", &k, &n, &pos) != 2 || n == 0 || n > 16) { return false; }
    float *a = diag_alloca(ctx, n * sizeof(float));
    float *b = diag_alloca(ctx, n * sizeof(float));
    float *d = diag_alloca(ctx, n * sizeof(float));
    if (a == nullptr || b == nullptr || d == nullptr) { return false; }
    const char *p = riga + pos;
    for (size_t i = 0; i < n; ++i) { int av = 0; if (sscanf(p, "%f%n", &a[i], &av) != 1) { return false; } p += av; }
    for (size_t i = 0; i < n; ++i) { int av = 0; if (sscanf(p, "%f%n", &b[i], &av) != 1) { return false; } p += av; }
    combina_disgiunti(n, d, a, b, k);
    printf("AXPY:");
    for (size_t i = 0; i < n; ++i) { printf(" %.2f", (double)d[i]); }
    bool ok = (diag_libera(ctx, d) == DIAG_OK && diag_libera(ctx, b) == DIAG_OK && diag_libera(ctx, a) == DIAG_OK);
    printf(" (guardie=%s)\n", ok ? "OK" : "ERRORE");
    return true;
}

int main(void) {
    diag_ctx_t *ctx = diag_crea();
    if (ctx == nullptr) { return EXIT_FAILURE; }
    unsigned char *ptr[16] = {};
    size_t dim[16] = {};
    char riga[256], cmd[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        size_t id = 0, sz = 0;
        float fv = 0.0f;
        if (strcmp(cmd, "ALLOC") == 0 && sscanf(riga, "ALLOC %zu %zu %c", &id, &sz, &extra) == 2 && id < 16) {
            ptr[id] = diag_alloca(ctx, sz);
            dim[id] = sz;
            printf("ALLOC[%zu]: %s dim=%zu\n", id, (ptr[id] != nullptr) ? "OK" : "OOM", sz);
        } else if (strcmp(cmd, "CORROMPI_SX") == 0 && sscanf(riga, "CORROMPI_SX %zu %c", &id, &extra) == 1 && id < 16 && ptr[id] != nullptr) {
            ptr[id][-1] = 0xFFU;
            printf("CORROMPI_SX[%zu]: OK\n", id);
        } else if (strcmp(cmd, "CORROMPI_DX") == 0 && sscanf(riga, "CORROMPI_DX %zu %c", &id, &extra) == 1 && id < 16 && ptr[id] != nullptr) {
            ptr[id][dim[id]] = 0xFFU;
            printf("CORROMPI_DX[%zu]: OK\n", id);
        } else if (strcmp(cmd, "CHECK") == 0 && sscanf(riga, "CHECK %zu %c", &id, &extra) == 1 && id < 16) {
            printf("CHECK[%zu]: %s\n", id, diag_esito_nome(diag_verifica(ctx, ptr[id])));
        } else if (strcmp(cmd, "FREE") == 0 && sscanf(riga, "FREE %zu %c", &id, &extra) == 1 && id < 16) {
            printf("FREE[%zu]: %s\n", id, diag_esito_nome(diag_libera(ctx, ptr[id])));
        } else if (strcmp(cmd, "FBITS") == 0 && sscanf(riga, "FBITS %f %c", &fv, &extra) == 1) {
            uint32_t bits = float_a_bit(fv);
            uint32_t segno = (bits >> 31) & 1U, esp = (bits >> 23) & 0xFFU, mant = bits & 0x7FFFFFU;
            bool rt = (float_a_bit(bit_a_float(bits)) == bits);
            printf("FBITS %.2f: hex=0x%08" PRIx32 " segno=%" PRIu32 " esp=%" PRIu32 " mant=0x%06" PRIx32 " roundtrip=%s\n",
                   (double)fv, bits, segno, esp, mant, rt ? "OK" : "NO");
        } else if (strcmp(cmd, "AXPY") == 0) {
            if (!gestisci_axpy(ctx, riga)) { diag_distruggi(ctx); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "LEAKS") == 0 && sscanf(riga, "LEAKS %c", &extra) != 1) {
            size_t bl = 0, by = 0;
            diag_report_leak(ctx, &bl, &by);
            printf("LEAKS: blocchi=%zu byte=%zu\n", bl, by);
        } else {
            diag_distruggi(ctx); return EXIT_FAILURE;
        }
    }
    diag_distruggi(ctx);
    return EXIT_SUCCESS;
}
```

**mem_diag.c**

```c
#include "mem_diag.h"
#include <stdckdint.h>
#include <stdlib.h>
#include <string.h>

static constexpr size_t ALLIN_GUARD = (alignof(max_align_t) > 16) ? alignof(max_align_t) : 16;
static constexpr size_t MAX_RECORD = 64;
static constexpr unsigned char CAN_SX = 0xA5U, CAN_DX = 0x5AU, VEL_A = 0xAAU, VEL_F = 0xDDU;

static_assert(sizeof(float) == sizeof(uint32_t));

typedef struct rec_blocco {
    uintptr_t chiave;
    unsigned char *grezzo;
    size_t dim;
    bool attivo;
} rec_blocco_t;

struct diag_ctx {
    rec_blocco_t rec[MAX_RECORD];
    size_t n_rec;
};

diag_ctx_t *diag_crea(void) { return calloc(1, sizeof(diag_ctx_t)); }

void diag_distruggi(diag_ctx_t *ctx) {
    if (ctx == nullptr) { return; }
    for (size_t i = 0; i < ctx->n_rec; ++i) {
        if (ctx->rec[i].attivo) { free(ctx->rec[i].grezzo); }
    }
    free(ctx);
}

void *diag_alloca(diag_ctx_t *ctx, size_t dim) {
    if (ctx == nullptr || dim == 0 || ctx->n_rec >= MAX_RECORD) { return nullptr; }
    size_t tmp = 0, tot = 0;
    if (ckd_add(&tmp, dim, ALLIN_GUARD) || ckd_add(&tot, tmp, ALLIN_GUARD)) { return nullptr; }
    unsigned char *grezzo = malloc(tot);
    if (grezzo == nullptr) { return nullptr; }
    memset(grezzo, CAN_SX, ALLIN_GUARD);
    memset(grezzo + ALLIN_GUARD, VEL_A, dim);
    memset(grezzo + ALLIN_GUARD + dim, CAN_DX, ALLIN_GUARD);
    unsigned char *payload = grezzo + ALLIN_GUARD;
    ctx->rec[ctx->n_rec++] = (rec_blocco_t){.chiave = (uintptr_t)payload, .grezzo = grezzo, .dim = dim, .attivo = true};
    return payload;
}

static diag_esito_t controlla_rec(const rec_blocco_t *r) {
    if (!r->attivo) { return DIAG_ERR_GIA_LIBERATO; }
    bool sx_err = false, dx_err = false;
    for (size_t i = 0; i < ALLIN_GUARD; ++i) {
        if (r->grezzo[i] != CAN_SX) { sx_err = true; }
        if (r->grezzo[ALLIN_GUARD + r->dim + i] != CAN_DX) { dx_err = true; }
    }
    if (sx_err && dx_err) { return DIAG_ERR_ENTRAMBI; }
    if (sx_err) { return DIAG_ERR_UNDERFLOW; }
    if (dx_err) { return DIAG_ERR_OVERFLOW; }
    return DIAG_OK;
}

diag_esito_t diag_verifica(const diag_ctx_t *ctx, const void *ptr) {
    if (ctx == nullptr || ptr == nullptr) { return DIAG_ERR_SCONOSCIUTO; }
    uintptr_t k = (uintptr_t)ptr;
    for (size_t i = ctx->n_rec; i > 0; --i) {
        if (ctx->rec[i - 1].chiave == k) { return controlla_rec(&ctx->rec[i - 1]); }
    }
    return DIAG_ERR_SCONOSCIUTO;
}

diag_esito_t diag_libera(diag_ctx_t *ctx, void *ptr) {
    if (ctx == nullptr || ptr == nullptr) { return DIAG_ERR_SCONOSCIUTO; }
    uintptr_t k = (uintptr_t)ptr;
    for (size_t i = ctx->n_rec; i > 0; --i) {
        rec_blocco_t *r = &ctx->rec[i - 1];
        if (r->chiave == k) {
            diag_esito_t es = controlla_rec(r);
            if (r->attivo) {
                memset(r->grezzo + ALLIN_GUARD, VEL_F, r->dim);
                free(r->grezzo);
                r->grezzo = nullptr;
                r->attivo = false;
            }
            return es;
        }
    }
    return DIAG_ERR_SCONOSCIUTO;
}

void diag_report_leak(const diag_ctx_t *ctx, size_t *blocchi_attivi, size_t *byte_attivi) {
    size_t bl = 0, by = 0;
    if (ctx != nullptr) {
        for (size_t i = 0; i < ctx->n_rec; ++i) {
            if (ctx->rec[i].attivo) { ++bl; by += ctx->rec[i].dim; }
        }
    }
    if (blocchi_attivi != nullptr) { *blocchi_attivi = bl; }
    if (byte_attivi != nullptr) { *byte_attivi = by; }
}

const char *diag_esito_nome(diag_esito_t e) {
    switch (e) {
        case DIAG_OK: return "OK";
        case DIAG_ERR_SCONOSCIUTO: return "SCONOSCIUTO";
        case DIAG_ERR_GIA_LIBERATO: return "GIA_LIBERATO";
        case DIAG_ERR_UNDERFLOW: return "UNDERFLOW";
        case DIAG_ERR_OVERFLOW: return "OVERFLOW";
        case DIAG_ERR_ENTRAMBI: return "ENTRAMBI";
        default: return "ERRORE";
    }
}

uint32_t float_a_bit(float x) {
    uint32_t b = 0;
    memcpy(&b, &x, sizeof(b));
    return b;
}

float bit_a_float(uint32_t b) {
    float x = 0.0f;
    memcpy(&x, &b, sizeof(x));
    return x;
}

void combina_disgiunti(size_t n, float *restrict dst, const float *restrict a, const float *restrict b, float k) {
    for (size_t i = 0; i < n; ++i) {
        dst[i] = a[i] + k * b[i];
    }
}
```

**mem_diag.h**

```c
#ifndef MEM_DIAG_H
#define MEM_DIAG_H

#include <stddef.h>
#include <stdint.h>

typedef struct diag_ctx diag_ctx_t;

typedef enum diag_esito {
    DIAG_OK = 0,
    DIAG_ERR_SCONOSCIUTO,
    DIAG_ERR_GIA_LIBERATO,
    DIAG_ERR_UNDERFLOW,
    DIAG_ERR_OVERFLOW,
    DIAG_ERR_ENTRAMBI
} diag_esito_t;

diag_ctx_t *diag_crea(void);
void diag_distruggi(diag_ctx_t *ctx);
void *diag_alloca(diag_ctx_t *ctx, size_t dim);
diag_esito_t diag_verifica(const diag_ctx_t *ctx, const void *ptr);
diag_esito_t diag_libera(diag_ctx_t *ctx, void *ptr);
void diag_report_leak(const diag_ctx_t *ctx, size_t *blocchi_attivi, size_t *byte_attivi);
const char *diag_esito_nome(diag_esito_t e);
uint32_t float_a_bit(float x);
float bit_a_float(uint32_t b);
void combina_disgiunti(size_t n, float *restrict dst, const float *restrict a, const float *restrict b, float k);

#endif
```

Il modulo integra quattro tecniche di sicurezza e diagnosi della memoria. `diag_alloca` riserva davanti e dietro al payload due guardie di dimensione `ALLIN_GUARD` (multipla di `alignof` su `max_align_t` per preservare l'allineamento del payload) inizializzate con `memset` a `CAN_SX` e `CAN_DX`, avvelenando i byte utente con `VEL_A`. `diag_verifica` e `diag_libera` ispezionano le guardie distinguendo underflow, overflow ed entrambi; al rilascio, `diag_libera` avvelena il payload con `VEL_F` prima di `free` e conserva la chiave `uintptr_t` per diagnosticare una successiva doppia liberazione senza uso dopo la liberazione. `float_a_bit` e `bit_a_float` usano `memcpy` e `static_assert` nel pieno rispetto dello strict aliasing, mentre `combina_disgiunti` sfrutta `restrict` sui puntatori. Gli errori tipici degli studenti sono scegliere guardie non allineate, eseguire cast di puntatore anziché `memcpy` o liberare due volte `grezzo`. È altrettanto corretta un'implementazione con tabella dinamica dei record invece del limite fisso `MAX_RECORD`.

## Capitolo 23 - Strutture dati e algoritmi avanzati

### 23.1 - Banco di analisi asintotica tramite conteggio esatto dei confronti (Selection Sort, Merge Sort e Two-Sum)

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void ordina_selezione(int32_t *a, size_t n, uint64_t *cmp) {
    *cmp = 0;
    for (size_t i = 0; i + 1 < n; ++i) {
        size_t min_idx = i;
        for (size_t j = i + 1; j < n; ++j) {
            ++(*cmp);
            if (a[j] < a[min_idx]) { min_idx = j; }
        }
        if (min_idx != i) {
            int32_t t = a[i]; a[i] = a[min_idx]; a[min_idx] = t;
        }
    }
}

static void merge_ric(int32_t *a, int32_t *tmp, size_t sx, size_t dx, uint64_t *cmp) {
    if (dx - sx <= 1) { return; }
    size_t mid = sx + (dx - sx) / 2;
    merge_ric(a, tmp, sx, mid, cmp);
    merge_ric(a, tmp, mid, dx, cmp);
    size_t i = sx, j = mid, k = sx;
    while (i < mid && j < dx) {
        ++(*cmp);
        if (a[i] <= a[j]) { tmp[k++] = a[i++]; } else { tmp[k++] = a[j++]; }
    }
    while (i < mid) { tmp[k++] = a[i++]; }
    while (j < dx) { tmp[k++] = a[j++]; }
    memcpy(a + sx, tmp + sx, (dx - sx) * sizeof(*a));
}

static bool ordina_merge(int32_t *a, size_t n, uint64_t *cmp) {
    *cmp = 0;
    if (n <= 1) { return true; }
    int32_t *tmp = malloc(n * sizeof(*tmp));
    if (tmp == nullptr) { return false; }
    merge_ric(a, tmp, 0, n, cmp);
    free(tmp);
    return true;
}

static bool coppia_forza_bruta(const int32_t *a, size_t n, int64_t target, uint64_t *cmp) {
    *cmp = 0;
    for (size_t i = 0; i < n; ++i) {
        for (size_t j = i + 1; j < n; ++j) {
            ++(*cmp);
            if ((int64_t)a[i] + a[j] == target) { return true; }
        }
    }
    return false;
}

static bool coppia_due_indici(const int32_t *a, size_t n, int64_t target, uint64_t *cmp) {
    *cmp = 0;
    if (n < 2) { return false; }
    size_t sx = 0, dx = n - 1;
    while (sx < dx) {
        ++(*cmp);
        int64_t s = (int64_t)a[sx] + a[dx];
        if (s == target) { return true; }
        if (s < target) { ++sx; } else { --dx; }
    }
    return false;
}

static bool leggi_array(const char *p, size_t n, int32_t *out) {
    for (size_t i = 0; i < n; ++i) {
        long v = 0;
        int av = 0;
        if (sscanf(p, "%ld%n", &v, &av) != 1 || v < INT32_MIN || v > INT32_MAX) { return false; }
        out[i] = (int32_t)v;
        p += av;
    }
    return true;
}

int main(void) {
    char riga[1024], cmd[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        size_t n = 0;
        int pos = 0;
        long long target = 0;
        int32_t a[128] = {}, b[128] = {};
        uint64_t c1 = 0, c2 = 0;
        if (strcmp(cmd, "SORT") == 0 && sscanf(riga, "SORT %zu%n", &n, &pos) == 1 && n <= 128) {
            if (!leggi_array(riga + pos, n, a)) { return EXIT_FAILURE; }
            if (n > 0) { memcpy(b, a, n * sizeof(int32_t)); }
            ordina_selezione(a, n, &c1);
            if (!ordina_merge(b, n, &c2)) { return EXIT_FAILURE; }
            bool ok = (n == 0 || memcmp(a, b, n * sizeof(int32_t)) == 0);
            printf("SORT(%zu):", n);
            if (n == 0) { printf(" (vuoto)"); }
            for (size_t i = 0; i < n; ++i) { printf(" %" PRId32, b[i]); }
            printf(" | sel_cmp=%" PRIu64 " merge_cmp=%" PRIu64 " ok=%d\n", c1, c2, ok ? 1 : 0);
        } else if (strcmp(cmd, "TWOSUM") == 0 && sscanf(riga, "TWOSUM %lld %zu%n", &target, &n, &pos) == 2 && n <= 128) {
            if (!leggi_array(riga + pos, n, a)) { return EXIT_FAILURE; }
            bool r1 = coppia_forza_bruta(a, n, (int64_t)target, &c1);
            bool r2 = coppia_due_indici(a, n, (int64_t)target, &c2);
            if (r1 != r2) { return EXIT_FAILURE; }
            printf("TWOSUM(%lld): %s | bruta_cmp=%" PRIu64 " lineare_cmp=%" PRIu64 "\n",
                   target, r1 ? "TROVATA" : "ASSENTE", c1, c2);
        } else if (strcmp(cmd, "SCALA") == 0 && sscanf(riga, "SCALA %zu %c", &n, &extra) == 1 && n >= 1 && n <= 128) {
            for (size_t i = 0; i < n; ++i) { a[i] = (int32_t)(n - i); b[i] = a[i]; }
            ordina_selezione(a, n, &c1);
            if (!ordina_merge(b, n, &c2)) { return EXIT_FAILURE; }
            bool ok = (memcmp(a, b, n * sizeof(int32_t)) == 0);
            printf("SCALA(%zu): sel_cmp=%" PRIu64 " merge_cmp=%" PRIu64 " ok=%d\n", n, c1, c2, ok ? 1 : 0);
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento confronta algoritmi di complessità asintotica diversa contando ogni confronto sui dati in contatori `uint64_t`. `ordina_selezione` esegue sempre il doppio ciclo quadratico, mentre `ordina_merge` alloca un solo buffer ausiliario `tmp` prima di invocare `merge_ric`, dimezzando l'intervallo senza overflow sull'indice centrale e ricopiando con `memcpy`. Per la ricerca della coppia, `coppia_due_indici` sfrutta l'ordinamento avanzando `sx` o arretrando `dx` in tempo lineare e calcolando le somme in `int64_t` per evitare l'overflow sui valori `int32_t`; in `main`, `memcmp` verifica che i due ordinamenti producano sequenze identiche gestendo i casi limite vuoti o unitari. Gli errori tipici degli studenti sono allocare `tmp` a ogni chiamata ricorsiva, sommare gli operandi in `int32_t` o dimenticare i casi base. È valida anche una variante iterativa bottom-up di `ordina_merge`, purché mantenga la stessa regola di conteggio dei confronti.

### 23.2 - Coda di priorità generica opaca su heap binario (con heapify O(n)) per uno schedulatore di task

**heap_gen.c**

```c
#include "heap_gen.h"
#include <stdckdint.h>
#include <stdlib.h>
#include <string.h>

struct heap_gen {
    unsigned char *dati;
    unsigned char *tmp;
    size_t dim_elem;
    size_t len;
    size_t cap;
    heap_cmp_fn cmp;
};

static unsigned char *slot(const heap_gen_t *h, size_t idx) { return h->dati + idx * h->dim_elem; }

static void scambia(heap_gen_t *h, size_t i, size_t j) {
    if (i == j) { return; }
    memcpy(h->tmp, slot(h, i), h->dim_elem);
    memcpy(slot(h, i), slot(h, j), h->dim_elem);
    memcpy(slot(h, j), h->tmp, h->dim_elem);
}

static void risali(heap_gen_t *h, size_t i) {
    while (i > 0) {
        size_t p = (i - 1) / 2;
        if (h->cmp(slot(h, i), slot(h, p)) >= 0) { break; }
        scambia(h, i, p);
        i = p;
    }
}

static void scendi(heap_gen_t *h, size_t i) {
    while (true) {
        size_t sx = 2 * i + 1, dx = sx + 1, migliore = i;
        if (sx < h->len && h->cmp(slot(h, sx), slot(h, migliore)) < 0) { migliore = sx; }
        if (dx < h->len && h->cmp(slot(h, dx), slot(h, migliore)) < 0) { migliore = dx; }
        if (migliore == i) { break; }
        scambia(h, i, migliore);
        i = migliore;
    }
}

static bool assicura_cap(heap_gen_t *h, size_t min_cap) {
    if (min_cap <= h->cap) { return true; }
    size_t nuova = (h->cap == 0) ? 4 : h->cap;
    while (nuova < min_cap) {
        if (ckd_mul(&nuova, nuova, 2)) { return false; }
    }
    size_t byte_tot = 0;
    if (ckd_mul(&byte_tot, nuova, h->dim_elem)) { return false; }
    unsigned char *nb = realloc(h->dati, byte_tot);
    if (nb == nullptr) { return false; }
    h->dati = nb;
    h->cap = nuova;
    return true;
}

heap_gen_t *heap_crea(size_t dim_elem, size_t cap_iniziale, heap_cmp_fn cmp) {
    if (dim_elem == 0 || cmp == nullptr) { return nullptr; }
    heap_gen_t *h = calloc(1, sizeof(*h));
    if (h == nullptr) { return nullptr; }
    h->tmp = malloc(dim_elem);
    if (h->tmp == nullptr) { free(h); return nullptr; }
    h->dim_elem = dim_elem;
    h->cmp = cmp;
    if (cap_iniziale > 0 && !assicura_cap(h, cap_iniziale)) {
        heap_distruggi(h); return nullptr;
    }
    return h;
}

void heap_distruggi(heap_gen_t *h) {
    if (h == nullptr) { return; }
    free(h->dati); free(h->tmp); free(h);
}

bool heap_inserisci(heap_gen_t *h, const void *elem) {
    if (h == nullptr || elem == nullptr || !assicura_cap(h, h->len + 1)) { return false; }
    memcpy(slot(h, h->len), elem, h->dim_elem);
    ++h->len;
    risali(h, h->len - 1);
    return true;
}

bool heap_estrai(heap_gen_t *h, void *out) {
    if (h == nullptr || h->len == 0) { return false; }
    if (out != nullptr) { memcpy(out, slot(h, 0), h->dim_elem); }
    --h->len;
    if (h->len > 0) {
        memcpy(slot(h, 0), slot(h, h->len), h->dim_elem);
        scendi(h, 0);
    }
    return true;
}

bool heap_cima(const heap_gen_t *h, void *out) {
    if (h == nullptr || h->len == 0 || out == nullptr) { return false; }
    memcpy(out, slot(h, 0), h->dim_elem);
    return true;
}

bool heap_costruisci(heap_gen_t *h, const void *dati, size_t n) {
    if (h == nullptr || (n > 0 && dati == nullptr)) { return false; }
    if (n > 0 && !assicura_cap(h, n)) { return false; }
    h->len = n;
    if (n > 0) { memcpy(h->dati, dati, n * h->dim_elem); }
    for (size_t i = n / 2; i > 0; --i) { scendi(h, i - 1); }
    return true;
}

size_t heap_len(const heap_gen_t *h) { return (h != nullptr) ? h->len : 0; }
```

**heap_gen.h**

```c
#ifndef HEAP_GEN_H
#define HEAP_GEN_H

#include <stddef.h>

typedef struct heap_gen heap_gen_t;
typedef int (*heap_cmp_fn)(const void *a, const void *b);

heap_gen_t *heap_crea(size_t dim_elem, size_t cap_iniziale, heap_cmp_fn cmp);
void heap_distruggi(heap_gen_t *h);
bool heap_inserisci(heap_gen_t *h, const void *elem);
bool heap_estrai(heap_gen_t *h, void *out);
bool heap_cima(const heap_gen_t *h, void *out);
bool heap_costruisci(heap_gen_t *h, const void *dati, size_t n);
size_t heap_len(const heap_gen_t *h);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "heap_gen.h"

typedef struct task {
    int32_t priorita;
    uint32_t ordine;
    char nome[20];
} task_t;

static int cmp_task(const void *a, const void *b) {
    const task_t *ta = a, *tb = b;
    if (ta->priorita != tb->priorita) { return (ta->priorita > tb->priorita) - (ta->priorita < tb->priorita); }
    return (ta->ordine > tb->ordine) - (ta->ordine < tb->ordine);
}

int main(void) {
    heap_gen_t *h = heap_crea(sizeof(task_t), 4, cmp_task);
    if (h == nullptr) { return EXIT_FAILURE; }
    uint32_t seq = 0;
    char riga[128], cmd[16], nome[20], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long prio = 0;
        size_t k = 0;
        if (strcmp(cmd, "PUSH") == 0 && sscanf(riga, "PUSH %ld %19s %c", &prio, nome, &extra) == 2 &&
            prio >= INT32_MIN && prio <= INT32_MAX) {
            task_t t = {.priorita = (int32_t)prio, .ordine = seq++};
            snprintf(t.nome, sizeof(t.nome), "%s", nome);
            if (!heap_inserisci(h, &t)) { heap_distruggi(h); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "PEEK") == 0 && sscanf(riga, "PEEK %c", &extra) != 1) {
            task_t t = {};
            if (heap_cima(h, &t)) { printf("PEEK: %s (prio=%" PRId32 ", ord=%" PRIu32 ")\n", t.nome, t.priorita, t.ordine); }
            else { printf("PEEK: VUOTA\n"); }
        } else if (strcmp(cmd, "POP") == 0 && sscanf(riga, "POP %c", &extra) != 1) {
            task_t t = {};
            if (heap_estrai(h, &t)) { printf("POP: %s (prio=%" PRId32 ", ord=%" PRIu32 ")\n", t.nome, t.priorita, t.ordine); }
            else { printf("POP: VUOTA\n"); }
        } else if (strcmp(cmd, "BUILD") == 0 && sscanf(riga, "BUILD %zu %c", &k, &extra) == 1 && k <= 64) {
            task_t buf[64] = {};
            seq = 0;
            for (size_t i = 0; i < k; ++i) {
                if (fgets(riga, (int)sizeof(riga), stdin) == nullptr ||
                    sscanf(riga, "%ld %19s %c", &prio, nome, &extra) != 2 ||
                    prio < INT32_MIN || prio > INT32_MAX) { heap_distruggi(h); return EXIT_FAILURE; }
                buf[i] = (task_t){.priorita = (int32_t)prio, .ordine = seq++};
                snprintf(buf[i].nome, sizeof(buf[i].nome), "%s", nome);
            }
            if (!heap_costruisci(h, buf, k)) { heap_distruggi(h); return EXIT_FAILURE; }
            printf("BUILD: n=%zu\n", heap_len(h));
        } else if (strcmp(cmd, "DRAIN") == 0 && sscanf(riga, "DRAIN %c", &extra) != 1) {
            printf("DRAIN:");
            if (heap_len(h) == 0) { printf(" (vuota)\n"); }
            else {
                task_t t = {};
                while (heap_estrai(h, &t)) {
                    printf(" %s(%" PRId32 ",%" PRIu32 ")", t.nome, t.priorita, t.ordine);
                }
                printf("\n");
            }
        } else { heap_distruggi(h); return EXIT_FAILURE; }
    }
    heap_distruggi(h);
    return EXIT_SUCCESS;
}
```

Il modulo implementa una coda di priorità generica su heap binario come tipo opaco in `heap_gen.h` e `heap_gen.c`, usando un array contiguo di byte `dati`, `memcpy` e un singolo buffer `tmp` preallocato in `heap_crea` per gli scambi. La funzione `assicura_cap` raddoppia la capacità controllando l'overflow con `ckd_mul`; `risali` controlla che l'indice sia positivo prima di calcolare l'indice del genitore, evitando l'avvolgimento su `size_t`, mentre `heap_costruisci` applica l'algoritmo bottom-up di Floyd partendo dalla metà inferiore dell'array con `scendi`. In `main.c`, il comparatore `cmp_task` affianca a `priorita` il contatore monotono `ordine` per rendere deterministico e FIFO il comportamento a parità di priorità. Gli studenti sbagliano spesso accedendo al genitore quando l'indice vale zero, allocando buffer temporanei dentro `scambia` o trascurando la stabilità tramite `ordine`. Risulta corretta anche una variante che sposti gli elementi lungo il cammino invece di eseguire scambi completi a ogni livello.

### 23.3 - Albero AVL completo con rotazioni singole (LL/RR) e doppie (LR/RL), rimozione e verifica dell'invariante

**avl.c**

```c
#include "avl.h"
#include <stdlib.h>

typedef struct nodo_avl {
    int32_t chiave;
    int32_t valore;
    int altezza;
    struct nodo_avl *sx;
    struct nodo_avl *dx;
} nodo_avl_t;

struct avl {
    nodo_avl_t *radice;
    avl_stats_t st;
};

static int h_nodo(const nodo_avl_t *n) { return (n != nullptr) ? n->altezza : 0; }
static int max_int(int a, int b) { return (a > b) ? a : b; }
static void aggiorna_h(nodo_avl_t *n) { n->altezza = 1 + max_int(h_nodo(n->sx), h_nodo(n->dx)); }
static int fattore_bil(const nodo_avl_t *n) { return (n != nullptr) ? (h_nodo(n->sx) - h_nodo(n->dx)) : 0; }

static nodo_avl_t *ruota_dx(nodo_avl_t *y) {
    nodo_avl_t *x = y->sx;
    y->sx = x->dx;
    x->dx = y;
    aggiorna_h(y);
    aggiorna_h(x);
    return x;
}

static nodo_avl_t *ruota_sx(nodo_avl_t *x) {
    nodo_avl_t *y = x->dx;
    x->dx = y->sx;
    y->sx = x;
    aggiorna_h(x);
    aggiorna_h(y);
    return y;
}

static nodo_avl_t *bilancia(avl_t *t, nodo_avl_t *n) {
    aggiorna_h(n);
    int fb = fattore_bil(n);
    if (fb > 1) {
        if (fattore_bil(n->sx) < 0) {
            ++t->st.rot_lr;
            n->sx = ruota_sx(n->sx);
            return ruota_dx(n);
        }
        ++t->st.rot_ll;
        return ruota_dx(n);
    }
    if (fb < -1) {
        if (fattore_bil(n->dx) > 0) {
            ++t->st.rot_rl;
            n->dx = ruota_dx(n->dx);
            return ruota_sx(n);
        }
        ++t->st.rot_rr;
        return ruota_sx(n);
    }
    return n;
}

static nodo_avl_t *ins_ric(avl_t *t, nodo_avl_t *n, int32_t k, int32_t v, bool *ok) {
    if (n == nullptr) {
        nodo_avl_t *nuovo = malloc(sizeof(*nuovo));
        if (nuovo == nullptr) { *ok = false; return nullptr; }
        *nuovo = (nodo_avl_t){.chiave = k, .valore = v, .altezza = 1};
        ++t->st.n;
        return nuovo;
    }
    if (k < n->chiave) { n->sx = ins_ric(t, n->sx, k, v, ok); }
    else if (k > n->chiave) { n->dx = ins_ric(t, n->dx, k, v, ok); }
    else { n->valore = v; return n; }
    return bilancia(t, n);
}

static nodo_avl_t *minimo(nodo_avl_t *n) {
    while (n->sx != nullptr) { n = n->sx; }
    return n;
}

static nodo_avl_t *del_ric(avl_t *t, nodo_avl_t *n, int32_t k, bool *rimosso) {
    if (n == nullptr) { return nullptr; }
    if (k < n->chiave) { n->sx = del_ric(t, n->sx, k, rimosso); }
    else if (k > n->chiave) { n->dx = del_ric(t, n->dx, k, rimosso); }
    else {
        *rimosso = true;
        if (n->sx == nullptr || n->dx == nullptr) {
            nodo_avl_t *figlio = (n->sx != nullptr) ? n->sx : n->dx;
            free(n);
            --t->st.n;
            return figlio;
        }
        nodo_avl_t *succ = minimo(n->dx);
        n->chiave = succ->chiave;
        n->valore = succ->valore;
        bool dummy = false;
        n->dx = del_ric(t, n->dx, succ->chiave, &dummy);
    }
    return bilancia(t, n);
}

static void distruggi_ric(nodo_avl_t *n) {
    if (n == nullptr) { return; }
    distruggi_ric(n->sx); distruggi_ric(n->dx); free(n);
}

static void inordine_ric(const nodo_avl_t *n, avl_visita_fn fn, void *ctx) {
    if (n == nullptr) { return; }
    inordine_ric(n->sx, fn, ctx); fn(n->chiave, n->valore, ctx); inordine_ric(n->dx, fn, ctx);
}

static bool inv_ric(const nodo_avl_t *n, int64_t lo, int64_t hi, int *h_out) {
    if (n == nullptr) { *h_out = 0; return true; }
    if ((int64_t)n->chiave <= lo || (int64_t)n->chiave >= hi) { return false; }
    int hs = 0, hd = 0;
    if (!inv_ric(n->sx, lo, n->chiave, &hs) || !inv_ric(n->dx, n->chiave, hi, &hd)) { return false; }
    if (n->altezza != 1 + max_int(hs, hd)) { return false; }
    int fb = hs - hd;
    if (fb < -1 || fb > 1) { return false; }
    *h_out = n->altezza;
    return true;
}

avl_t *avl_crea(void) { return calloc(1, sizeof(avl_t)); }
void avl_distruggi(avl_t *t) { if (t != nullptr) { distruggi_ric(t->radice); free(t); } }

bool avl_inserisci(avl_t *t, int32_t chiave, int32_t valore) {
    if (t == nullptr) { return false; }
    bool ok = true;
    t->radice = ins_ric(t, t->radice, chiave, valore, &ok);
    return ok;
}

bool avl_rimuovi(avl_t *t, int32_t chiave) {
    if (t == nullptr) { return false; }
    bool rimosso = false;
    t->radice = del_ric(t, t->radice, chiave, &rimosso);
    return rimosso;
}

bool avl_cerca(const avl_t *t, int32_t chiave, int32_t *valore_out) {
    const nodo_avl_t *c = (t != nullptr) ? t->radice : nullptr;
    while (c != nullptr) {
        if (chiave < c->chiave) { c = c->sx; }
        else if (chiave > c->chiave) { c = c->dx; }
        else { if (valore_out != nullptr) { *valore_out = c->valore; } return true; }
    }
    return false;
}

void avl_inordine(const avl_t *t, avl_visita_fn fn, void *ctx) {
    if (t != nullptr && fn != nullptr) { inordine_ric(t->radice, fn, ctx); }
}

bool avl_verifica_invariante(const avl_t *t) {
    if (t == nullptr) { return false; }
    int h = 0;
    return inv_ric(t->radice, (int64_t)INT32_MIN - 1, (int64_t)INT32_MAX + 1, &h);
}

void avl_statistiche(const avl_t *t, avl_stats_t *st) {
    if (st == nullptr) { return; }
    if (t == nullptr) { *st = (avl_stats_t){}; return; }
    *st = t->st;
    st->altezza = h_nodo(t->radice);
}
```

**avl.h**

```c
#ifndef AVL_H
#define AVL_H

#include <stddef.h>
#include <stdint.h>

typedef struct avl avl_t;

typedef struct avl_stats {
    size_t n;
    int altezza;
    size_t rot_ll;
    size_t rot_rr;
    size_t rot_lr;
    size_t rot_rl;
} avl_stats_t;

typedef void (*avl_visita_fn)(int32_t chiave, int32_t valore, void *ctx);

avl_t *avl_crea(void);
void avl_distruggi(avl_t *t);
bool avl_inserisci(avl_t *t, int32_t chiave, int32_t valore);
bool avl_rimuovi(avl_t *t, int32_t chiave);
bool avl_cerca(const avl_t *t, int32_t chiave, int32_t *valore_out);
void avl_inordine(const avl_t *t, avl_visita_fn fn, void *ctx);
bool avl_verifica_invariante(const avl_t *t);
void avl_statistiche(const avl_t *t, avl_stats_t *st);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "avl.h"

static void stampa_coppia(int32_t k, int32_t v, void *ctx) {
    size_t *cnt = ctx;
    printf(" %" PRId32 "=%" PRId32, k, v);
    ++(*cnt);
}

int main(void) {
    avl_t *t = avl_crea();
    if (t == nullptr) { return EXIT_FAILURE; }
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long k = 0, v = 0;
        if (strcmp(cmd, "INS") == 0 && sscanf(riga, "INS %ld %ld %c", &k, &v, &extra) == 2 &&
            k >= INT32_MIN && k <= INT32_MAX && v >= INT32_MIN && v <= INT32_MAX) {
            if (!avl_inserisci(t, (int32_t)k, (int32_t)v)) { avl_distruggi(t); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %ld %c", &k, &extra) == 1 &&
                   k >= INT32_MIN && k <= INT32_MAX) {
            printf("DEL %ld: %s\n", k, avl_rimuovi(t, (int32_t)k) ? "OK" : "NON TROVATO");
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %ld %c", &k, &extra) == 1 &&
                   k >= INT32_MIN && k <= INT32_MAX) {
            int32_t val = 0;
            if (avl_cerca(t, (int32_t)k, &val)) { printf("GET %ld: %" PRId32 "\n", k, val); }
            else { printf("GET %ld: NON TROVATO\n", k); }
        } else if (strcmp(cmd, "INORDER") == 0 && sscanf(riga, "INORDER %c", &extra) != 1) {
            size_t cnt = 0;
            printf("INORDER:");
            avl_inordine(t, stampa_coppia, &cnt);
            if (cnt == 0) { printf(" (vuoto)"); }
            printf("\n");
        } else if (strcmp(cmd, "STATS") == 0 && sscanf(riga, "STATS %c", &extra) != 1) {
            avl_stats_t st = {};
            avl_statistiche(t, &st);
            printf("STATS: n=%zu h=%d inv=%d rot(LL=%zu RR=%zu LR=%zu RL=%zu)\n",
                   st.n, st.altezza, avl_verifica_invariante(t) ? 1 : 0,
                   st.rot_ll, st.rot_rr, st.rot_lr, st.rot_rl);
        } else { avl_distruggi(t); return EXIT_FAILURE; }
    }
    avl_distruggi(t);
    return EXIT_SUCCESS;
}
```

L'albero AVL è incapsulato come tipo opaco in `avl.h` e `avl.c`, con una funzione comune `bilancia` richiamata risalendo sia da `ins_ric` sia da `del_ric`. Le rotazioni `ruota_dx` e `ruota_sx` aggiornano l'altezza prima sul nodo sceso e poi sulla nuova radice del sottoalbero, mentre `bilancia` distingue i casi `LL`, `LR`, `RR` ed `RL` dal segno del fattore di bilanciamento del figlio, aggiornando i contatori statistici. La rimozione gestisce fino a due figli sostituendo il nodo con il successore in-ordine trovato da `minimo` e ribilancia lungo l'intero cammino di ritorno; `inv_ric` verifica l'ordine BST su estremi `int64_t`, le altezze esatte e il vincolo di bilanciamento. Errori frequenti sono aggiornare le altezze nell'ordine inverso, usare estremi `int32_t` nella verifica o dimenticare la distruzione dei nodi in post-ordine. È ugualmente valida un'implementazione iterativa della ricerca `avl_cerca` o una scomposizione diversa dei contatori di rotazione.

### 23.4 - Motore di autocompletamento su trie con conteggio prefissi O(L) e rimozione potata

**main.c**

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "trie.h"

static void stampa_sugg(const char *parola, uint32_t peso, void *ctx) {
    (void)ctx;
    printf(" %s(%" PRIu32 ")", parola, peso);
}

int main(void) {
    trie_t *t = trie_crea();
    if (t == nullptr) { return EXIT_FAILURE; }
    char riga[128], cmd[16], parola[48], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned long peso = 0;
        size_t k = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %47s %lu %c", parola, &peso, &extra) == 2 && peso <= UINT32_MAX) {
            printf("ADD %s: %s\n", parola, trie_inserisci(t, parola, (uint32_t)peso) ? "OK" : "INVALIDA");
        } else if (strcmp(cmd, "FIND") == 0 && sscanf(riga, "FIND %47s %c", parola, &extra) == 1) {
            uint32_t p = 0;
            if (trie_cerca(t, parola, &p)) { printf("FIND %s: peso=%" PRIu32 "\n", parola, p); }
            else { printf("FIND %s: ASSENTE\n", parola); }
        } else if (strcmp(cmd, "COUNT") == 0 && sscanf(riga, "COUNT %47s %c", parola, &extra) == 1) {
            const char *pref = (strcmp(parola, "*") == 0) ? "" : parola;
            printf("COUNT %s: %zu\n", parola, trie_conta_prefisso(t, pref));
        } else if (strcmp(cmd, "SUGG") == 0) {
            int campi = sscanf(riga, "SUGG %47s %zu %c", parola, &k, &extra);
            if (campi == 1) { k = 32; }
            else if (campi != 2 || k < 1 || k > 32) { trie_distruggi(t); return EXIT_FAILURE; }
            const char *pref = (strcmp(parola, "*") == 0) ? "" : parola;
            printf("SUGG %s:", parola);
            if (trie_suggerisci(t, pref, k, stampa_sugg, nullptr) == 0) { printf(" (nessuno)"); }
            printf("\n");
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %47s %c", parola, &extra) == 1) {
            printf("DEL %s: %s\n", parola, trie_rimuovi(t, parola) ? "OK" : "ASSENTE");
        } else if (strcmp(cmd, "NODES") == 0 && sscanf(riga, "NODES %c", &extra) != 1) {
            printf("NODES: parole=%zu nodi=%zu\n", trie_num_parole(t), trie_num_nodi(t));
        } else { trie_distruggi(t); return EXIT_FAILURE; }
    }
    trie_distruggi(t);
    return EXIT_SUCCESS;
}
```

**trie.c**

```c
#include "trie.h"
#include <stdlib.h>
#include <string.h>

static constexpr size_t ALFABETO = 26;
static constexpr size_t MAX_LEN = 31;

typedef struct nodo_trie {
    struct nodo_trie *figli[ALFABETO];
    size_t parole_sottoalbero;
    uint32_t peso;
    bool fine_parola;
} nodo_trie_t;

struct trie {
    nodo_trie_t *radice;
    size_t n_nodi;
};

static bool parola_valida(const char *s, bool consenti_vuota) {
    if (s == nullptr) { return false; }
    size_t len = strlen(s);
    if ((!consenti_vuota && len == 0) || len > MAX_LEN) { return false; }
    for (size_t i = 0; i < len; ++i) {
        if (s[i] < 'a' || s[i] > 'z') { return false; }
    }
    return true;
}

static bool ha_figli(const nodo_trie_t *n) {
    for (size_t i = 0; i < ALFABETO; ++i) {
        if (n->figli[i] != nullptr) { return true; }
    }
    return false;
}

static void distruggi_ric(nodo_trie_t *n) {
    if (n == nullptr) { return; }
    for (size_t i = 0; i < ALFABETO; ++i) { distruggi_ric(n->figli[i]); }
    free(n);
}

trie_t *trie_crea(void) {
    trie_t *t = calloc(1, sizeof(*t));
    if (t == nullptr) { return nullptr; }
    t->radice = calloc(1, sizeof(*t->radice));
    if (t->radice == nullptr) { free(t); return nullptr; }
    t->n_nodi = 1;
    return t;
}

void trie_distruggi(trie_t *t) {
    if (t == nullptr) { return; }
    distruggi_ric(t->radice); free(t);
}

static const nodo_trie_t *trova_nodo(const trie_t *t, const char *s) {
    const nodo_trie_t *c = t->radice;
    for (size_t i = 0; s[i] != '\0'; ++i) {
        c = c->figli[(size_t)(s[i] - 'a')];
        if (c == nullptr) { return nullptr; }
    }
    return c;
}

bool trie_cerca(const trie_t *t, const char *parola, uint32_t *peso_out) {
    if (t == nullptr || !parola_valida(parola, false)) { return false; }
    const nodo_trie_t *n = trova_nodo(t, parola);
    if (n == nullptr || !n->fine_parola) { return false; }
    if (peso_out != nullptr) { *peso_out = n->peso; }
    return true;
}

bool trie_inserisci(trie_t *t, const char *parola, uint32_t peso) {
    if (t == nullptr || !parola_valida(parola, false)) { return false; }
    bool esiste = trie_cerca(t, parola, nullptr);
    nodo_trie_t *c = t->radice;
    if (!esiste) { ++c->parole_sottoalbero; }
    for (size_t i = 0; parola[i] != '\0'; ++i) {
        size_t idx = (size_t)(parola[i] - 'a');
        if (c->figli[idx] == nullptr) {
            c->figli[idx] = calloc(1, sizeof(*c->figli[idx]));
            if (c->figli[idx] == nullptr) { return false; }
            ++t->n_nodi;
        }
        c = c->figli[idx];
        if (!esiste) { ++c->parole_sottoalbero; }
    }
    c->fine_parola = true;
    c->peso = peso;
    return true;
}

size_t trie_conta_prefisso(const trie_t *t, const char *prefisso) {
    if (t == nullptr || !parola_valida(prefisso, true)) { return 0; }
    const nodo_trie_t *n = trova_nodo(t, prefisso);
    return (n != nullptr) ? n->parole_sottoalbero : 0;
}

static void sugg_ric(const nodo_trie_t *n, char *buf, size_t prof, size_t max_ris, size_t *trovati, trie_sugg_fn fn, void *ctx) {
    if (n == nullptr || *trovati >= max_ris) { return; }
    if (n->fine_parola) {
        buf[prof] = '\0';
        fn(buf, n->peso, ctx);
        ++(*trovati);
        if (*trovati >= max_ris) { return; }
    }
    for (size_t i = 0; i < ALFABETO && *trovati < max_ris; ++i) {
        if (n->figli[i] != nullptr) {
            buf[prof] = (char)('a' + i);
            sugg_ric(n->figli[i], buf, prof + 1, max_ris, trovati, fn, ctx);
        }
    }
}

size_t trie_suggerisci(const trie_t *t, const char *prefisso, size_t max_ris, trie_sugg_fn fn, void *ctx) {
    if (t == nullptr || fn == nullptr || max_ris == 0 || !parola_valida(prefisso, true)) { return 0; }
    const nodo_trie_t *n = trova_nodo(t, prefisso);
    if (n == nullptr) { return 0; }
    char buf[MAX_LEN + 1] = {};
    size_t len = strlen(prefisso), trovati = 0;
    memcpy(buf, prefisso, len);
    sugg_ric(n, buf, len, max_ris, &trovati, fn, ctx);
    return trovati;
}

static bool rimuovi_ric(trie_t *t, nodo_trie_t *n, const char *s, size_t prof) {
    if (s[prof] == '\0') {
        n->fine_parola = false;
        n->peso = 0;
        --n->parole_sottoalbero;
        return !ha_figli(n);
    }
    size_t idx = (size_t)(s[prof] - 'a');
    bool pota_figlio = rimuovi_ric(t, n->figli[idx], s, prof + 1);
    --n->parole_sottoalbero;
    if (pota_figlio) {
        free(n->figli[idx]);
        n->figli[idx] = nullptr;
        --t->n_nodi;
    }
    return !n->fine_parola && !ha_figli(n);
}

bool trie_rimuovi(trie_t *t, const char *parola) {
    if (t == nullptr || !trie_cerca(t, parola, nullptr)) { return false; }
    (void)rimuovi_ric(t, t->radice, parola, 0);
    return true;
}

size_t trie_num_parole(const trie_t *t) { return (t != nullptr) ? t->radice->parole_sottoalbero : 0; }
size_t trie_num_nodi(const trie_t *t) { return (t != nullptr) ? t->n_nodi : 0; }
```

**trie.h**

```c
#ifndef TRIE_H
#define TRIE_H

#include <stddef.h>
#include <stdint.h>

typedef struct trie trie_t;
typedef void (*trie_sugg_fn)(const char *parola, uint32_t peso, void *ctx);

trie_t *trie_crea(void);
void trie_distruggi(trie_t *t);
bool trie_inserisci(trie_t *t, const char *parola, uint32_t peso);
bool trie_cerca(const trie_t *t, const char *parola, uint32_t *peso_out);
size_t trie_conta_prefisso(const trie_t *t, const char *prefisso);
size_t trie_suggerisci(const trie_t *t, const char *prefisso, size_t max_ris, trie_sugg_fn fn, void *ctx);
bool trie_rimuovi(trie_t *t, const char *parola);
size_t trie_num_parole(const trie_t *t);
size_t trie_num_nodi(const trie_t *t);

#endif
```

Il trie su `trie.h` e `trie.c` mantiene il tipo opaco `trie_t` con nodo radice persistente e valida ogni stringa con `parola_valida` prima di indicizzare `figli`, evitando accessi fuori dai limiti su caratteri maiuscoli o fuori intervallo. Per aggiornare il peso di parole già presenti senza alterare i contatori `parole_sottoalbero`, `trie_inserisci` verifica prima l'esistenza con `trie_cerca`; `trie_conta_prefisso` scende lungo il prefisso e legge il contatore del nodo raggiunto in tempo lineare nella lunghezza della chiave. `trie_suggerisci` esplora i figli dalla lettera iniziale alla finale garantendo l'ordine lessicografico entro `max_ris`, mentre `rimuovi_ric` decrementa i contatori al ritorno dalla ricorsione e pota con `free` i nodi non terminali privi di figli senza mai liberare la radice. Errori tipici sono indicizzare prima di validare, incrementare i contatori sui duplicati o liberare la radice. È valida una variante che restituisca lo stato di nuovo inserimento durante la discesa evitando il doppio attraversamento iniziale.

### 23.5 - Grafo orientato con liste di adiacenza: BFS, DFS, rilevamento cicli e ordinamento topologico

**grafo.c**

```c
#include "grafo.h"
#include <stdlib.h>

typedef struct arco {
    size_t dest;
    struct arco *prox;
} arco_t;

struct grafo {
    size_t v;
    arco_t **adj;
};

grafo_t *grafo_crea(size_t n_vertici) {
    if (n_vertici == 0) { return nullptr; }
    grafo_t *g = calloc(1, sizeof(*g));
    if (g == nullptr) { return nullptr; }
    g->adj = calloc(n_vertici, sizeof(*g->adj));
    if (g->adj == nullptr) { free(g); return nullptr; }
    g->v = n_vertici;
    return g;
}

void grafo_distruggi(grafo_t *g) {
    if (g == nullptr) { return; }
    for (size_t i = 0; i < g->v; ++i) {
        arco_t *c = g->adj[i];
        while (c != nullptr) {
            arco_t *p = c->prox;
            free(c);
            c = p;
        }
    }
    free(g->adj);
    free(g);
}

size_t grafo_num_vertici(const grafo_t *g) { return (g != nullptr) ? g->v : 0; }

bool grafo_aggiungi_arco(grafo_t *g, size_t u, size_t v) {
    if (g == nullptr || u >= g->v || v >= g->v) { return false; }
    arco_t **cur = &g->adj[u];
    while (*cur != nullptr && (*cur)->dest < v) { cur = &(*cur)->prox; }
    if (*cur != nullptr && (*cur)->dest == v) { return true; }
    arco_t *nuovo = malloc(sizeof(*nuovo));
    if (nuovo == nullptr) { return false; }
    nuovo->dest = v;
    nuovo->prox = *cur;
    *cur = nuovo;
    return true;
}

bool grafo_bfs(const grafo_t *g, size_t sorgente, int32_t *dist_out, size_t *ordine_out, size_t *n_visitati) {
    if (g == nullptr || sorgente >= g->v || dist_out == nullptr || ordine_out == nullptr || n_visitati == nullptr) { return false; }
    size_t *coda = malloc(g->v * sizeof(*coda));
    if (coda == nullptr) { return false; }
    for (size_t i = 0; i < g->v; ++i) { dist_out[i] = -1; }
    size_t testa = 0, fondo = 0, vis = 0;
    dist_out[sorgente] = 0;
    coda[fondo++] = sorgente;
    while (testa < fondo) {
        size_t u = coda[testa++];
        ordine_out[vis++] = u;
        for (const arco_t *a = g->adj[u]; a != nullptr; a = a->prox) {
            if (dist_out[a->dest] == -1) {
                dist_out[a->dest] = dist_out[u] + 1;
                coda[fondo++] = a->dest;
            }
        }
    }
    free(coda);
    *n_visitati = vis;
    return true;
}

static void dfs_ric(const grafo_t *g, size_t u, uint8_t *vis, size_t *ord, size_t *n) {
    vis[u] = 1;
    ord[(*n)++] = u;
    for (const arco_t *a = g->adj[u]; a != nullptr; a = a->prox) {
        if (vis[a->dest] == 0) { dfs_ric(g, a->dest, vis, ord, n); }
    }
}

bool grafo_dfs(const grafo_t *g, size_t sorgente, size_t *ordine_out, size_t *n_visitati) {
    if (g == nullptr || sorgente >= g->v || ordine_out == nullptr || n_visitati == nullptr) { return false; }
    uint8_t *vis = calloc(g->v, 1);
    if (vis == nullptr) { return false; }
    *n_visitati = 0;
    dfs_ric(g, sorgente, vis, ordine_out, n_visitati);
    free(vis);
    return true;
}

static bool topo_ric(const grafo_t *g, size_t u, uint8_t *colore, size_t *post, size_t *n_post) {
    colore[u] = 1;
    for (const arco_t *a = g->adj[u]; a != nullptr; a = a->prox) {
        if (colore[a->dest] == 1) { return false; }
        if (colore[a->dest] == 0 && !topo_ric(g, a->dest, colore, post, n_post)) { return false; }
    }
    colore[u] = 2;
    post[(*n_post)++] = u;
    return true;
}

bool grafo_ordina_topologico(const grafo_t *g, size_t *ordine_out) {
    if (g == nullptr || ordine_out == nullptr) { return false; }
    uint8_t *colore = calloc(g->v, 1);
    size_t *post = malloc(g->v * sizeof(*post));
    if (colore == nullptr || post == nullptr) { free(colore); free(post); return false; }
    size_t n_post = 0;
    bool ok = true;
    for (size_t i = 0; i < g->v && ok; ++i) {
        if (colore[i] == 0) { ok = topo_ric(g, i, colore, post, &n_post); }
    }
    if (ok) {
        for (size_t i = 0; i < g->v; ++i) { ordine_out[i] = post[g->v - 1 - i]; }
    }
    free(colore); free(post);
    return ok;
}
```

**grafo.h**

```c
#ifndef GRAFO_H
#define GRAFO_H

#include <stddef.h>
#include <stdint.h>

typedef struct grafo grafo_t;

grafo_t *grafo_crea(size_t n_vertici);
void grafo_distruggi(grafo_t *g);
size_t grafo_num_vertici(const grafo_t *g);
bool grafo_aggiungi_arco(grafo_t *g, size_t u, size_t v);
bool grafo_bfs(const grafo_t *g, size_t sorgente, int32_t *dist_out, size_t *ordine_out, size_t *n_visitati);
bool grafo_dfs(const grafo_t *g, size_t sorgente, size_t *ordine_out, size_t *n_visitati);
bool grafo_ordina_topologico(const grafo_t *g, size_t *ordine_out);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "grafo.h"

int main(void) {
    grafo_t *g = nullptr;
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t u = 0, v = 0;
        if (strcmp(cmd, "INIT") == 0 && sscanf(riga, "INIT %zu %c", &v, &extra) == 1 && v >= 1 && v <= 64) {
            grafo_distruggi(g);
            g = grafo_crea(v);
            if (g == nullptr) { return EXIT_FAILURE; }
            printf("INIT: V=%zu\n", v);
        } else if (strcmp(cmd, "EDGE") == 0 && g != nullptr && sscanf(riga, "EDGE %zu %zu %c", &u, &v, &extra) == 2) {
            if (!grafo_aggiungi_arco(g, u, v)) { grafo_distruggi(g); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "BFS") == 0 && g != nullptr && sscanf(riga, "BFS %zu %c", &u, &extra) == 1) {
            int32_t dist[64] = {}; size_t ord[64] = {}, n_vis = 0;
            if (!grafo_bfs(g, u, dist, ord, &n_vis)) { grafo_distruggi(g); return EXIT_FAILURE; }
            printf("BFS(%zu): ordine=[", u);
            for (size_t i = 0; i < n_vis; ++i) { printf("%s%zu", (i == 0) ? "" : " ", ord[i]); }
            printf("] dist=[");
            for (size_t i = 0; i < grafo_num_vertici(g); ++i) { printf("%s%zu:%" PRId32, (i == 0) ? "" : " ", i, dist[i]); }
            printf("]\n");
        } else if (strcmp(cmd, "DFS") == 0 && g != nullptr && sscanf(riga, "DFS %zu %c", &u, &extra) == 1) {
            size_t ord[64] = {}, n_vis = 0;
            if (!grafo_dfs(g, u, ord, &n_vis)) { grafo_distruggi(g); return EXIT_FAILURE; }
            printf("DFS(%zu): ordine=[", u);
            for (size_t i = 0; i < n_vis; ++i) { printf("%s%zu", (i == 0) ? "" : " ", ord[i]); }
            printf("]\n");
        } else if (strcmp(cmd, "TOPO") == 0 && g != nullptr && sscanf(riga, "TOPO %c", &extra) != 1) {
            size_t ord[64] = {};
            if (grafo_ordina_topologico(g, ord)) {
                printf("TOPO:");
                for (size_t i = 0; i < grafo_num_vertici(g); ++i) { printf(" %zu", ord[i]); }
                printf("\n");
            } else { printf("TOPO: CICLO RILEVATO\n"); }
        } else { grafo_distruggi(g); return EXIT_FAILURE; }
    }
    grafo_distruggi(g);
    return EXIT_SUCCESS;
}
```

Il grafo orientato opaco in `grafo.h` e `grafo.c` utilizza liste di adiacenza mantenute ordinate senza duplicati tramite inserimento su puntatore a puntatore in `grafo_aggiungi_arco`, garantendo visite deterministiche. `grafo_bfs` impiega una coda FIFO dinamica per calcolare ordine di scoperta e distanze minime in numero di archi in tempo lineare rispetto a vertici e archi; `grafo_dfs` esegue la visita ricorsiva su array `vis`. Per `grafo_ordina_topologico`, `topo_ric` adotta la colorazione a tre stati su tutti i vertici non ancora visitati: incontrare un vertice in stato attivo segnala un ciclo orientato, mentre completare tutte le componenti e invertire l'array `post` produce l'ordinamento topologico. Gli studenti sbagliano spesso usando un solo flag booleano per i cicli, inserendo gli archi in testa senza ordinamento o avviando la visita topologica da un solo vertice. È valida anche una visita `grafo_dfs` iterativa con pila esplicita purché segua lo stesso ordine dei vicini.

### 23.6 - Algoritmo di Dijkstra O((V + E) log V) integrato con la coda di priorità generica e ricostruzione dei cammini

**coda_prio.c**

```c
#include "coda_prio.h"
#include <stdckdint.h>
#include <stdlib.h>
#include <string.h>

struct coda_prio {
    unsigned char *dati;
    unsigned char *tmp;
    size_t dim;
    size_t len;
    size_t cap;
    cp_cmp_fn cmp;
};

static unsigned char *el(const coda_prio_t *cp, size_t i) { return cp->dati + i * cp->dim; }

static void scambia(coda_prio_t *cp, size_t i, size_t j) {
    memcpy(cp->tmp, el(cp, i), cp->dim);
    memcpy(el(cp, i), el(cp, j), cp->dim);
    memcpy(el(cp, j), cp->tmp, cp->dim);
}

coda_prio_t *cp_crea(size_t dim_elem, cp_cmp_fn cmp) {
    if (dim_elem == 0 || cmp == nullptr) { return nullptr; }
    coda_prio_t *cp = calloc(1, sizeof(*cp));
    if (cp == nullptr) { return nullptr; }
    cp->tmp = malloc(dim_elem);
    if (cp->tmp == nullptr) { free(cp); return nullptr; }
    cp->dim = dim_elem; cp->cmp = cmp;
    return cp;
}

void cp_distruggi(coda_prio_t *cp) {
    if (cp == nullptr) { return; }
    free(cp->dati); free(cp->tmp); free(cp);
}

bool cp_inserisci(coda_prio_t *cp, const void *elem) {
    if (cp == nullptr || elem == nullptr) { return false; }
    if (cp->len == cp->cap) {
        size_t nuova = (cp->cap == 0) ? 8 : 0;
        if (cp->cap > 0 && ckd_mul(&nuova, cp->cap, 2)) { return false; }
        size_t tot = 0;
        if (ckd_mul(&tot, nuova, cp->dim)) { return false; }
        unsigned char *nb = realloc(cp->dati, tot);
        if (nb == nullptr) { return false; }
        cp->dati = nb; cp->cap = nuova;
    }
    size_t i = cp->len++;
    memcpy(el(cp, i), elem, cp->dim);
    while (i > 0) {
        size_t p = (i - 1) / 2;
        if (cp->cmp(el(cp, i), el(cp, p)) >= 0) { break; }
        scambia(cp, i, p); i = p;
    }
    return true;
}

bool cp_estrai(coda_prio_t *cp, void *out) {
    if (cp == nullptr || cp->len == 0) { return false; }
    if (out != nullptr) { memcpy(out, el(cp, 0), cp->dim); }
    --cp->len;
    if (cp->len > 0) {
        memcpy(el(cp, 0), el(cp, cp->len), cp->dim);
        size_t i = 0;
        while (true) {
            size_t sx = 2 * i + 1, dx = sx + 1, m = i;
            if (sx < cp->len && cp->cmp(el(cp, sx), el(cp, m)) < 0) { m = sx; }
            if (dx < cp->len && cp->cmp(el(cp, dx), el(cp, m)) < 0) { m = dx; }
            if (m == i) { break; }
            scambia(cp, i, m); i = m;
        }
    }
    return true;
}

bool cp_vuota(const coda_prio_t *cp) { return cp == nullptr || cp->len == 0; }
```

**coda_prio.h**

```c
#ifndef CODA_PRIO_H
#define CODA_PRIO_H

#include <stddef.h>

typedef struct coda_prio coda_prio_t;
typedef int (*cp_cmp_fn)(const void *a, const void *b);

coda_prio_t *cp_crea(size_t dim_elem, cp_cmp_fn cmp);
void cp_distruggi(coda_prio_t *cp);
bool cp_inserisci(coda_prio_t *cp, const void *elem);
bool cp_estrai(coda_prio_t *cp, void *out);
bool cp_vuota(const coda_prio_t *cp);

#endif
```

**dijkstra.c**

```c
#include "dijkstra.h"
#include "coda_prio.h"
#include <stdckdint.h>
#include <stdlib.h>

typedef struct arco_p {
    size_t dest;
    uint64_t peso;
    struct arco_p *prox;
} arco_p_t;

struct grafo_pesato {
    size_t v;
    arco_p_t **adj;
};

typedef struct voce_dijk {
    uint64_t dist;
    size_t v;
} voce_dijk_t;

static int cmp_voce(const void *a, const void *b) {
    const voce_dijk_t *va = a, *vb = b;
    if (va->dist != vb->dist) { return (va->dist > vb->dist) - (va->dist < vb->dist); }
    return (va->v > vb->v) - (va->v < vb->v);
}

grafo_pesato_t *gp_crea(size_t n_vertici) {
    if (n_vertici == 0) { return nullptr; }
    grafo_pesato_t *g = calloc(1, sizeof(*g));
    if (g == nullptr) { return nullptr; }
    g->adj = calloc(n_vertici, sizeof(*g->adj));
    if (g->adj == nullptr) { free(g); return nullptr; }
    g->v = n_vertici;
    return g;
}

void gp_distruggi(grafo_pesato_t *g) {
    if (g == nullptr) { return; }
    for (size_t i = 0; i < g->v; ++i) {
        arco_p_t *c = g->adj[i];
        while (c != nullptr) { arco_p_t *p = c->prox; free(c); c = p; }
    }
    free(g->adj); free(g);
}

size_t gp_num_vertici(const grafo_pesato_t *g) { return (g != nullptr) ? g->v : 0; }

bool gp_aggiungi_arco(grafo_pesato_t *g, size_t u, size_t v, int64_t peso) {
    if (g == nullptr || u >= g->v || v >= g->v || peso < 0) { return false; }
    arco_p_t *a = malloc(sizeof(*a));
    if (a == nullptr) { return false; }
    a->dest = v; a->peso = (uint64_t)peso; a->prox = g->adj[u];
    g->adj[u] = a;
    return true;
}

bool gp_dijkstra(const grafo_pesato_t *g, size_t sorgente, uint64_t *dist_out, int32_t *prec_out) {
    if (g == nullptr || sorgente >= g->v || dist_out == nullptr || prec_out == nullptr) { return false; }
    for (size_t i = 0; i < g->v; ++i) { dist_out[i] = UINT64_MAX; prec_out[i] = -1; }
    coda_prio_t *cp = cp_crea(sizeof(voce_dijk_t), cmp_voce);
    if (cp == nullptr) { return false; }
    dist_out[sorgente] = 0;
    voce_dijk_t ini = {.dist = 0, .v = sorgente};
    if (!cp_inserisci(cp, &ini)) { cp_distruggi(cp); return false; }
    voce_dijk_t cur = {};
    while (cp_estrai(cp, &cur)) {
        if (cur.dist > dist_out[cur.v]) { continue; }
        for (const arco_p_t *a = g->adj[cur.v]; a != nullptr; a = a->prox) {
            uint64_t nd = 0;
            if (ckd_add(&nd, cur.dist, a->peso)) { continue; }
            if (nd < dist_out[a->dest]) {
                dist_out[a->dest] = nd;
                prec_out[a->dest] = (int32_t)cur.v;
                voce_dijk_t nv = {.dist = nd, .v = a->dest};
                if (!cp_inserisci(cp, &nv)) { cp_distruggi(cp); return false; }
            }
        }
    }
    cp_distruggi(cp);
    return true;
}

bool gp_ricostruisci_cammino(const int32_t *prec, size_t sorgente, size_t dest, size_t *cammino_out, size_t *len_out) {
    if (prec == nullptr || cammino_out == nullptr || len_out == nullptr) { return false; }
    size_t k = 0, cur = dest;
    while (true) {
        cammino_out[k++] = cur;
        if (cur == sorgente) { break; }
        if (prec[cur] < 0) { return false; }
        cur = (size_t)prec[cur];
    }
    for (size_t i = 0; i < k / 2; ++i) {
        size_t t = cammino_out[i]; cammino_out[i] = cammino_out[k - 1 - i]; cammino_out[k - 1 - i] = t;
    }
    *len_out = k;
    return true;
}
```

**dijkstra.h**

```c
#ifndef DIJKSTRA_H
#define DIJKSTRA_H

#include <stddef.h>
#include <stdint.h>

typedef struct grafo_pesato grafo_pesato_t;

grafo_pesato_t *gp_crea(size_t n_vertici);
void gp_distruggi(grafo_pesato_t *g);
size_t gp_num_vertici(const grafo_pesato_t *g);
bool gp_aggiungi_arco(grafo_pesato_t *g, size_t u, size_t v, int64_t peso);
bool gp_dijkstra(const grafo_pesato_t *g, size_t sorgente, uint64_t *dist_out, int32_t *prec_out);
bool gp_ricostruisci_cammino(const int32_t *prec, size_t sorgente, size_t dest, size_t *cammino_out, size_t *len_out);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "dijkstra.h"

static void stampa_cammino(const size_t *cam, size_t len) {
    for (size_t i = 0; i < len; ++i) {
        printf("%s%zu", (i == 0) ? "" : "->", cam[i]);
    }
}

int main(void) {
    grafo_pesato_t *g = nullptr;
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t u = 0, v = 0;
        long long peso = 0;
        if (strcmp(cmd, "INIT") == 0 && sscanf(riga, "INIT %zu %c", &v, &extra) == 1 && v >= 1 && v <= 64) {
            gp_distruggi(g);
            g = gp_crea(v);
            if (g == nullptr) { return EXIT_FAILURE; }
            printf("INIT: V=%zu\n", v);
        } else if (strcmp(cmd, "EDGE") == 0 && g != nullptr && sscanf(riga, "EDGE %zu %zu %lld %c", &u, &v, &peso, &extra) == 3) {
            if (peso < 0) { printf("EDGE: PESO NEGATIVO RIFIUTATO\n"); }
            else if (!gp_aggiungi_arco(g, u, v, (int64_t)peso)) { gp_distruggi(g); return EXIT_FAILURE; }
        } else if (strcmp(cmd, "DIJKSTRA") == 0 && g != nullptr && sscanf(riga, "DIJKSTRA %zu %c", &u, &extra) == 1) {
            uint64_t dist[64] = {}; int32_t prec[64] = {}; size_t cam[64] = {}, len = 0;
            if (!gp_dijkstra(g, u, dist, prec)) { gp_distruggi(g); return EXIT_FAILURE; }
            printf("DIJKSTRA(%zu):\n", u);
            for (size_t i = 0; i < gp_num_vertici(g); ++i) {
                if (dist[i] == UINT64_MAX) {
                    printf("  v=%zu dist=INF cammino=IRRAGGIUNGIBILE\n", i);
                } else {
                    gp_ricostruisci_cammino(prec, u, i, cam, &len);
                    printf("  v=%zu dist=%" PRIu64 " cammino=", i, dist[i]);
                    stampa_cammino(cam, len);
                    printf("\n");
                }
            }
        } else if (strcmp(cmd, "PATH") == 0 && g != nullptr && sscanf(riga, "PATH %zu %zu %c", &u, &v, &extra) == 2 && v < gp_num_vertici(g)) {
            uint64_t dist[64] = {}; int32_t prec[64] = {}; size_t cam[64] = {}, len = 0;
            if (!gp_dijkstra(g, u, dist, prec)) { gp_distruggi(g); return EXIT_FAILURE; }
            if (dist[v] == UINT64_MAX) {
                printf("PATH(%zu->%zu): IRRAGGIUNGIBILE\n", u, v);
            } else {
                gp_ricostruisci_cammino(prec, u, v, cam, &len);
                printf("PATH(%zu->%zu): dist=%" PRIu64 " cammino=", u, v, dist[v]);
                stampa_cammino(cam, len);
                printf("\n");
            }
        } else { gp_distruggi(g); return EXIT_FAILURE; }
    }
    gp_distruggi(g);
    return EXIT_SUCCESS;
}
```

Il programma integra cinque file separando la coda di priorità generica (`coda_prio_t`) dal grafo pesato (`grafo_pesato_t`) e dall'algoritmo di Dijkstra. `gp_aggiungi_arco` rifiuta pesi negativi e indici fuori dai limiti; `gp_dijkstra` inizializza `dist_out` a `UINT64_MAX` e `prec_out` a -1, inserisce nella coda di priorità le coppie distanza-vertice e applica la rimozione pigra scartando le voci estratte la cui distanza supera il valore già registrato in `dist_out`. Durante il rilassamento degli archi, `ckd_add` previene ogni overflow della somma rispetto a `UINT64_MAX`, mentre `gp_ricostruisci_cammino` risale `prec` dalla destinazione alla sorgente invertendo poi l'array sul posto. Gli errori più comuni sono dimenticare il controllo sulle voci obsolete estratte dallo heap, non proteggere la somma dall'overflow, accettare pesi negativi o stampare il cammino al contrario. È valida anche un'implementazione che inserisca i nuovi archi ordinati o ricavi la coda di priorità dal modulo `heap_gen` dell'esercizio precedente.

## Capitolo 24 - Tecniche avanzate del linguaggio

### 24.1 - Registro diagnostico generato con X-macro, do-while(0), #/## e __VA_OPT__

**codici_x.h**

```c
#ifndef CODICI_X_H
#define CODICI_X_H

#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

#define LISTA_CODICI(X) \
    X(OK, 0, "INFO", 0) \
    X(DISCO_PIENO, 101, "ERR", 5) \
    X(IO_TIMEOUT, 102, "WARN", 3) \
    X(CHECKSUM_KO, 201, "CRIT", 10) \
    X(PERM_NEGATO, 202, "ERR", 4)

#define GEN_ENUM(nome, num, liv, peso) COD_##nome,
typedef enum codice_diag {
    LISTA_CODICI(GEN_ENUM)
    COD_CONTEGGIO
} codice_diag_t;
#undef GEN_ENUM

typedef struct info_codice {
    const char *simbolo;
    uint32_t numero;
    const char *livello;
    uint32_t peso;
} info_codice_t;

typedef struct stats_diag {
    uint32_t conteggi[COD_CONTEGGIO];
    uint32_t totale;
    uint32_t gravita_tot;
} stats_diag_t;

#define STR_IMPL(x) #x
#define STR(x) STR_IMPL(x)

#define DEF_PRED_CODICE(nome, num, liv, peso) \
    [[maybe_unused]] static bool e_codice_##nome(codice_diag_t c) { return c == COD_##nome; }

#define AGGIORNA_STAT(st, idx, molt) \
    do { \
        size_t _i = (idx); \
        uint32_t _m = (molt); \
        ++((st)->conteggi[_i]); \
        ++((st)->totale); \
        (st)->gravita_tot += TABELLA_CODICI[_i].peso * _m; \
    } while (0)

#define FORMATTA_DIAG(buf, cap, tag, fmt, ...) \
    snprintf((buf), (cap), "[%s] " fmt, (tag) __VA_OPT__(,) __VA_ARGS__)

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "codici_x.h"

#define GEN_RIGA(nome, num, liv, peso) {STR(nome), (num), (liv), (peso)},
static const info_codice_t TABELLA_CODICI[] = {
    LISTA_CODICI(GEN_RIGA)
};
#undef GEN_RIGA

static_assert(sizeof(TABELLA_CODICI) / sizeof(TABELLA_CODICI[0]) == COD_CONTEGGIO);

LISTA_CODICI(DEF_PRED_CODICE)

static bool trova_per_numero(uint32_t num, size_t *idx_out) {
    for (size_t i = 0; i < COD_CONTEGGIO; ++i) {
        if (TABELLA_CODICI[i].numero == num) {
            *idx_out = i;
            return true;
        }
    }
    return false;
}

int main(void) {
    stats_diag_t st = {};
    char riga[128], cmd[16], tag[24], msg[128], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned int num = 0, molt = 0;
        if (strcmp(cmd, "REG") == 0 && sscanf(riga, "REG %u %u %c", &num, &molt, &extra) == 2 &&
            molt >= 1 && molt <= 10) {
            size_t idx = 0;
            if (!trova_per_numero((uint32_t)num, &idx)) {
                printf("CODICE_IGNOTO: %u\n", num);
            } else {
                AGGIORNA_STAT(&st, idx, (uint32_t)molt);
                FORMATTA_DIAG(msg, sizeof(msg), TABELLA_CODICI[idx].livello,
                              "%s(#%" PRIu32 ") x%u", TABELLA_CODICI[idx].simbolo,
                              TABELLA_CODICI[idx].numero, molt);
                printf("%s\n", msg);
            }
        } else if (strcmp(cmd, "PING") == 0 && sscanf(riga, "PING %23s %c", tag, &extra) == 1) {
            FORMATTA_DIAG(msg, sizeof(msg), tag, "battito regolare");
            printf("%s\n", msg);
        } else if (strcmp(cmd, "IS_CRIT") == 0 && sscanf(riga, "IS_CRIT %u %c", &num, &extra) == 1) {
            size_t idx = 0;
            if (!trova_per_numero((uint32_t)num, &idx)) {
                printf("IS_CRIT(%u): IGNOTO\n", num);
            } else {
                bool crit = e_codice_CHECKSUM_KO((codice_diag_t)idx);
                printf("IS_CRIT(%u): %d\n", num, crit ? 1 : 0);
            }
        } else if (strcmp(cmd, "TAB") == 0 && sscanf(riga, "TAB %c", &extra) != 1) {
            for (size_t i = 0; i < COD_CONTEGGIO; ++i) {
                printf("%zu: %s num=%" PRIu32 " liv=%s peso=%" PRIu32 "\n",
                       i, TABELLA_CODICI[i].simbolo, TABELLA_CODICI[i].numero,
                       TABELLA_CODICI[i].livello, TABELLA_CODICI[i].peso);
            }
        } else if (strcmp(cmd, "STATS") == 0 && sscanf(riga, "STATS %c", &extra) != 1) {
            printf("STATS: tot=%" PRIu32 " gravita=%" PRIu32 " [", st.totale, st.gravita_tot);
            for (size_t i = 0; i < COD_CONTEGGIO; ++i) {
                printf("%s%s=%" PRIu32, (i > 0) ? " " : "", TABELLA_CODICI[i].simbolo, st.conteggi[i]);
            }
            printf("]\n");
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento pilota l'intero registro tramite l'X-macro `LISTA_CODICI` in `codici_x.h`, espandendola in tre punti distinti con `#undef` intermedio per generare in sincronia l'enumerazione `codice_diag_t`, la tabella costante `TABELLA_CODICI` in `main.c` e i cinque predicati creati con `##` tramite `DEF_PRED_CODICE`. La macro `STR` adotta il doppio livello tramite `STR_IMPL` affinché l'argomento venga espanso prima della stringificazione `#`; `static_assert` verifica a tempo di compilazione l'allineamento tra tabella ed enumerazione. `AGGIORNA_STAT` racchiude più istruzioni nel costrutto `do ... while (0)` senza punto e virgola finale e salva gli argomenti in variabili locali per evitarne la valutazione multipla, mentre `FORMATTA_DIAG` usa `__VA_OPT__` per gestire in modo standard sia zero sia più argomenti variadici. Gli errori tipici degli studenti sono chiudere una macro con semplici graffe o punto e virgola extra, dimenticare `#undef` o omettere `__VA_OPT__` rompendo il caso senza argomenti. È valida anche una variante che generi `trova_per_numero` tramite X-macro.

### 24.2 - Libreria numerica sovraccaricata su più file con _Generic, inline/extern inline e const-preservation

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "num_gen.h"

static int32_t traccia_eval(int *c, int32_t v) {
    ++(*c);
    return v;
}

#define NOME_PTR(p) _Generic((p), int32_t *: "int32_t*", const int32_t *: "const int32_t*", default: "altro")

int main(void) {
    int32_t dati[5] = {10, 20, 30, 40, 50};
    const int32_t *vista = dati;
    char riga[256], cmd[16], b1[48], b2[48], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long a64 = 0, b64 = 0, lo64 = 0, hi64 = 0;
        double ad = 0.0, bd = 0.0, lod = 0.0, hid = 0.0;
        vec2_t va = {}, vb = {}, vlo = {}, vhi = {};
        if (strcmp(cmd, "I32") == 0 && sscanf(riga, "I32 %lld %lld %lld %lld %c", &a64, &b64, &lo64, &hi64, &extra) == 4 &&
            a64 >= INT32_MIN && a64 <= INT32_MAX && b64 >= INT32_MIN && b64 <= INT32_MAX &&
            lo64 >= INT32_MIN && hi64 <= INT32_MAX && lo64 <= hi64) {
            int32_t s = SOMMA((int32_t)a64, (int32_t)b64);
            int evals = 0;
            int32_t c = LIMITA(traccia_eval(&evals, s), (int32_t)lo64, (int32_t)hi64);
            FORMATTA(s, b1, sizeof(b1));
            FORMATTA(c, b2, sizeof(b2));
            printf("I32: somma=%s clamp=%s evals=%d\n", b1, b2, evals);
        } else if (strcmp(cmd, "I64") == 0 && sscanf(riga, "I64 %lld %lld %lld %lld %c", &a64, &b64, &lo64, &hi64, &extra) == 4 &&
                   lo64 <= hi64) {
            int64_t s = SOMMA((int64_t)a64, (int64_t)b64);
            int64_t c = LIMITA(s, (int64_t)lo64, (int64_t)hi64);
            FORMATTA(s, b1, sizeof(b1));
            FORMATTA(c, b2, sizeof(b2));
            printf("I64: somma=%s clamp=%s\n", b1, b2);
        } else if (strcmp(cmd, "DBL") == 0 && sscanf(riga, "DBL %lf %lf %lf %lf %c", &ad, &bd, &lod, &hid, &extra) == 4 &&
                   lod <= hid) {
            double s = SOMMA(ad, bd);
            double c = LIMITA(s, lod, hid);
            FORMATTA(s, b1, sizeof(b1));
            FORMATTA(c, b2, sizeof(b2));
            printf("DBL: somma=%s clamp=%s\n", b1, b2);
        } else if (strcmp(cmd, "VEC") == 0 &&
                   sscanf(riga, "VEC %lf %lf %lf %lf %lf %lf %lf %lf %c",
                          &va.x, &va.y, &vb.x, &vb.y, &vlo.x, &vlo.y, &vhi.x, &vhi.y, &extra) == 8 &&
                   vlo.x <= vhi.x && vlo.y <= vhi.y) {
            vec2_t s = SOMMA(va, vb);
            vec2_t c = LIMITA(s, vlo, vhi);
            FORMATTA(s, b1, sizeof(b1));
            FORMATTA(c, b2, sizeof(b2));
            printf("VEC: somma=%s clamp=%s\n", b1, b2);
        } else if (strcmp(cmd, "FIND") == 0 && sscanf(riga, "FIND %lld %c", &a64, &extra) == 1 &&
                   a64 >= INT32_MIN && a64 <= INT32_MAX) {
            int32_t *pm = CERCA_I32(dati, 5, (int32_t)a64);
            const int32_t *pc = CERCA_I32(vista, 5, (int32_t)a64);
            if (pm != nullptr && pc != nullptr) {
                printf("FIND(%" PRId32 "): idx=%td mut=%s cst=%s\n",
                       (int32_t)a64, pm - dati, NOME_PTR(pm), NOME_PTR(pc));
            } else {
                printf("FIND(%" PRId32 "): ASSENTE mut=%s cst=%s\n",
                       (int32_t)a64, NOME_PTR(pm), NOME_PTR(pc));
            }
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

**num_gen.c**

```c
#include "num_gen.h"

extern inline int32_t limita_i32(int32_t x, int32_t lo, int32_t hi);
extern inline int64_t limita_i64(int64_t x, int64_t lo, int64_t hi);
extern inline double limita_dbl(double x, double lo, double hi);
extern inline vec2_t limita_vec2(vec2_t v, vec2_t lo, vec2_t hi);
extern inline int32_t somma_sat_i32(int32_t a, int32_t b);
extern inline int64_t somma_sat_i64(int64_t a, int64_t b);
extern inline double somma_dbl(double a, double b);
extern inline vec2_t somma_vec2(vec2_t a, vec2_t b);
```

**num_gen.h**

```c
#ifndef NUM_GEN_H
#define NUM_GEN_H

#include <inttypes.h>
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

typedef struct vec2 { double x; double y; } vec2_t;

inline int32_t limita_i32(int32_t x, int32_t lo, int32_t hi) {
    return (x < lo) ? lo : ((x > hi) ? hi : x);
}
inline int64_t limita_i64(int64_t x, int64_t lo, int64_t hi) {
    return (x < lo) ? lo : ((x > hi) ? hi : x);
}
inline double limita_dbl(double x, double lo, double hi) {
    return (x < lo) ? lo : ((x > hi) ? hi : x);
}
inline vec2_t limita_vec2(vec2_t v, vec2_t lo, vec2_t hi) {
    return (vec2_t){limita_dbl(v.x, lo.x, hi.x), limita_dbl(v.y, lo.y, hi.y)};
}
inline int32_t somma_sat_i32(int32_t a, int32_t b) {
    int32_t r = 0;
    if (ckd_add(&r, a, b)) { return (b > 0) ? INT32_MAX : INT32_MIN; }
    return r;
}
inline int64_t somma_sat_i64(int64_t a, int64_t b) {
    int64_t r = 0;
    if (ckd_add(&r, a, b)) { return (b > 0) ? INT64_MAX : INT64_MIN; }
    return r;
}
inline double somma_dbl(double a, double b) { return a + b; }
inline vec2_t somma_vec2(vec2_t a, vec2_t b) { return (vec2_t){a.x + b.x, a.y + b.y}; }

static inline int fmt_i32(int32_t x, char *b, size_t n) { return snprintf(b, n, "%" PRId32, x); }
static inline int fmt_i64(int64_t x, char *b, size_t n) { return snprintf(b, n, "%" PRId64, x); }
static inline int fmt_dbl(double x, char *b, size_t n) { return snprintf(b, n, "%.2f", x); }
static inline int fmt_vec2(vec2_t v, char *b, size_t n) { return snprintf(b, n, "(%.2f,%.2f)", v.x, v.y); }

static inline const int32_t *cerca_i32_const(const int32_t *a, size_t n, int32_t v) {
    for (size_t i = 0; i < n; ++i) { if (a[i] == v) { return &a[i]; } }
    return nullptr;
}
static inline int32_t *cerca_i32_mut(int32_t *a, size_t n, int32_t v) {
    for (size_t i = 0; i < n; ++i) { if (a[i] == v) { return &a[i]; } }
    return nullptr;
}

#define LIMITA(x, lo, hi) \
    _Generic((x), int32_t: limita_i32, int64_t: limita_i64, double: limita_dbl, vec2_t: limita_vec2)((x), (lo), (hi))
#define SOMMA(a, b) \
    _Generic((a), int32_t: somma_sat_i32, int64_t: somma_sat_i64, double: somma_dbl, vec2_t: somma_vec2)((a), (b))
#define FORMATTA(x, b, n) \
    _Generic((x), int32_t: fmt_i32, int64_t: fmt_i64, double: fmt_dbl, vec2_t: fmt_vec2)((x), (b), (n))
#define CERCA_I32(arr, n, v) \
    _Generic((arr), const int32_t *: cerca_i32_const, int32_t *: cerca_i32_mut)((arr), (n), (v))

#endif
```

Il modulo realizza il sovraccarico statico su tipi diversi combinando `_Generic` e funzioni `inline` in `num_gen.h`, affiancate dalle definizioni `extern inline` in `num_gen.c` affinché il collegatore disponga dei simboli esterni anche senza espansione inline. Ogni macro seleziona il puntatore a funzione dentro `_Generic` passando gli argomenti all'esterno: poiché l'espressione di controllo di `_Generic` non viene valutata a tempo di esecuzione, `traccia_eval` in `LIMITA` viene invocata una sola volta. Le somme intere `somma_sat_i32` e `somma_sat_i64` rilevano l'overflow con `ckd_add` prima di saturare agli estremi, evitando comportamento indefinito; `CERCA_I32` distingue i rami mutabile e costante preservando la qualificazione `const`. Errori frequenti sono omettere `extern inline` nel file sorgente, applicare gli argomenti dentro i rami di `_Generic` o non distinguere il puntatore costante. Risulta valida anche un'implementazione che verifichi il segno di `a` anziché di `b` per scegliere il limite di saturazione dopo l'overflow.

### 24.3 - Valutatore ricorsivo di espressioni con frame annidati setjmp/longjmp, volatile e pulizia risorse

**errore_jmp.c**

```c
#include "errore_jmp.h"
#include <stdlib.h>

static frame_err_t *corrente = nullptr;

void err_push(frame_err_t *f) {
    f->prec = corrente;
    f->codice = ERR_NESSUNO;
    f->pos = 0;
    f->n_risorse = 0;
    corrente = f;
}

void err_pop(frame_err_t *f) {
    if (corrente == f) { corrente = f->prec; }
}

bool err_traccia(void *ptr) {
    if (ptr == nullptr || corrente == nullptr || corrente->n_risorse >= 8) { return false; }
    corrente->risorse[corrente->n_risorse++] = ptr;
    return true;
}

void err_rilascia_risorse(frame_err_t *f) {
    if (f == nullptr) { return; }
    for (size_t i = f->n_risorse; i > 0; --i) { free(f->risorse[i - 1]); }
    f->n_risorse = 0;
}

[[noreturn]] void err_lancia(cod_errore_t cod, size_t pos) {
    if (corrente == nullptr) { abort(); }
    corrente->codice = cod;
    corrente->pos = pos;
    longjmp(corrente->env, 1);
}

const char *err_nome(cod_errore_t cod) {
    switch (cod) {
        case ERR_SINTASSI: return "SINTASSI";
        case ERR_PARENTESI: return "PARENTESI";
        case ERR_DIV_ZERO: return "DIV_ZERO";
        case ERR_OVERFLOW: return "OVERFLOW";
        case ERR_PROFONDITA: return "PROFONDITA";
        case ERR_MEMORIA: return "MEMORIA";
        default: return "NESSUNO";
    }
}
```

**errore_jmp.h**

```c
#ifndef ERRORE_JMP_H
#define ERRORE_JMP_H

#include <setjmp.h>
#include <stddef.h>

typedef enum cod_errore {
    ERR_NESSUNO = 0, ERR_SINTASSI, ERR_PARENTESI,
    ERR_DIV_ZERO, ERR_OVERFLOW, ERR_PROFONDITA, ERR_MEMORIA
} cod_errore_t;

typedef struct frame_err {
    jmp_buf env;
    struct frame_err *prec;
    cod_errore_t codice;
    size_t pos;
    void *risorse[8];
    size_t n_risorse;
} frame_err_t;

void err_push(frame_err_t *f);
void err_pop(frame_err_t *f);
bool err_traccia(void *ptr);
void err_rilascia_risorse(frame_err_t *f);
[[noreturn]] void err_lancia(cod_errore_t cod, size_t pos);
const char *err_nome(cod_errore_t cod);

#endif
```

**main.c**

```c
#include <ctype.h>
#include <inttypes.h>
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "errore_jmp.h"

typedef struct parser { const char *s; size_t pos; int prof; } parser_t;

static void salta_spazi(parser_t *p) {
    while (isspace((unsigned char)p->s[p->pos])) { ++p->pos; }
}
static int64_t parse_expr(parser_t *p);

static int64_t parse_fattore(parser_t *p) {
    salta_spazi(p);
    if (p->s[p->pos] == '-') {
        size_t pos_m = p->pos++;
        int64_t v = parse_fattore(p), r = 0;
        if (ckd_sub(&r, (int64_t)0, v)) { err_lancia(ERR_OVERFLOW, pos_m); }
        return r;
    }
    if (p->s[p->pos] == '(') {
        if (p->prof >= 8) { err_lancia(ERR_PROFONDITA, p->pos); }
        ++p->pos; ++p->prof;
        int64_t v = parse_expr(p);
        salta_spazi(p);
        if (p->s[p->pos] != ')') { err_lancia(ERR_PARENTESI, p->pos); }
        ++p->pos; --p->prof;
        return v;
    }
    if (!isdigit((unsigned char)p->s[p->pos])) { err_lancia(ERR_SINTASSI, p->pos); }
    int64_t acc = 0;
    while (isdigit((unsigned char)p->s[p->pos])) {
        int64_t d = p->s[p->pos] - '0';
        if (ckd_mul(&acc, acc, (int64_t)10) || ckd_add(&acc, acc, d)) { err_lancia(ERR_OVERFLOW, p->pos); }
        ++p->pos;
    }
    return acc;
}

static int64_t parse_termine(parser_t *p) {
    int64_t sx = parse_fattore(p);
    while (true) {
        salta_spazi(p);
        char op = p->s[p->pos];
        if (op != '*' && op != '/') { break; }
        size_t pos_op = p->pos++;
        int64_t dx = parse_fattore(p), r = 0;
        if (op == '*') {
            if (ckd_mul(&r, sx, dx)) { err_lancia(ERR_OVERFLOW, pos_op); }
        } else {
            if (dx == 0) { err_lancia(ERR_DIV_ZERO, pos_op); }
            if (sx == INT64_MIN && dx == -1) { err_lancia(ERR_OVERFLOW, pos_op); }
            r = sx / dx;
        }
        sx = r;
    }
    return sx;
}

static int64_t parse_expr(parser_t *p) {
    int64_t sx = parse_termine(p);
    while (true) {
        salta_spazi(p);
        char op = p->s[p->pos];
        if (op != '+' && op != '-') { break; }
        size_t pos_op = p->pos++;
        int64_t dx = parse_termine(p), r = 0;
        if ((op == '+' && ckd_add(&r, sx, dx)) || (op == '-' && ckd_sub(&r, sx, dx))) {
            err_lancia(ERR_OVERFLOW, pos_op);
        }
        sx = r;
    }
    return sx;
}

static int64_t valuta_copia(const char *testo, size_t len) {
    char *copia = malloc(len + 1);
    if (copia == nullptr || !err_traccia(copia)) { free(copia); err_lancia(ERR_MEMORIA, 0); }
    memcpy(copia, testo, len);
    copia[len] = '\0';
    parser_t p = {.s = copia, .pos = 0, .prof = 0};
    int64_t ris = parse_expr(&p);
    salta_spazi(&p);
    if (p.s[p.pos] != '\0') { err_lancia(ERR_SINTASSI, p.pos); }
    return ris;
}

static void gestisci_try(const char *e1, size_t l1, const char *e2, size_t l2,
                         size_t *ok, size_t *fb, size_t *err) {
    frame_err_t ext = {};
    volatile int fase = 0;
    volatile cod_errore_t causa_fb = ERR_NESSUNO;
    err_push(&ext);
    if (setjmp(ext.env) == 0) {
        frame_err_t inn = {};
        err_push(&inn);
        if (setjmp(inn.env) == 0) {
            fase = 1;
            int64_t v = valuta_copia(e1, l1);
            err_rilascia_risorse(&inn); err_pop(&inn);
            err_rilascia_risorse(&ext); err_pop(&ext);
            printf("TRY -> OK %" PRId64 "\n", v);
            ++(*ok);
        } else {
            cod_errore_t c = inn.codice; size_t pos = inn.pos;
            err_rilascia_risorse(&inn); err_pop(&inn);
            if (c != ERR_DIV_ZERO && c != ERR_OVERFLOW) { err_lancia(c, pos); }
            causa_fb = c;
            fase = 2;
            int64_t v2 = valuta_copia(e2, l2);
            err_rilascia_risorse(&ext); err_pop(&ext);
            printf("TRY -> FALLBACK(%s) OK %" PRId64 "\n", err_nome(causa_fb), v2);
            ++(*fb);
        }
    } else {
        cod_errore_t c = ext.codice; size_t pos = ext.pos;
        err_rilascia_risorse(&ext); err_pop(&ext);
        printf("TRY -> %s %s pos=%zu\n", (fase == 2) ? "ERRORE_FALLBACK" : "ERRORE", err_nome(c), pos);
        ++(*err);
    }
}

int main(void) {
    char riga[256];
    size_t tot_ok = 0, tot_fb = 0, tot_err = 0;
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        size_t len = strlen(riga);
        while (len > 0 && (riga[len - 1] == '\n' || riga[len - 1] == '\r')) { riga[--len] = '\0'; }
        if (len == 0) { continue; }
        if (strncmp(riga, "EVAL ", 5) == 0) {
            frame_err_t f = {};
            err_push(&f);
            if (setjmp(f.env) == 0) {
                int64_t v = valuta_copia(riga + 5, len - 5);
                err_rilascia_risorse(&f); err_pop(&f);
                printf("EVAL -> OK %" PRId64 "\n", v); ++tot_ok;
            } else {
                cod_errore_t c = f.codice; size_t pos = f.pos;
                err_rilascia_risorse(&f); err_pop(&f);
                printf("EVAL -> ERRORE %s pos=%zu\n", err_nome(c), pos); ++tot_err;
            }
        } else if (strncmp(riga, "TRY ", 4) == 0) {
            const char *sep = strchr(riga + 4, '|');
            if (sep == nullptr) { return EXIT_FAILURE; }
            const char *e1 = riga + 4, *e2 = sep + 1;
            size_t l1 = (size_t)(sep - e1), l2 = strlen(e2);
            while (l1 > 0 && isspace((unsigned char)e1[l1 - 1])) { --l1; }
            while (l2 > 0 && isspace((unsigned char)*e2)) { ++e2; --l2; }
            gestisci_try(e1, l1, e2, l2, &tot_ok, &tot_fb, &tot_err);
        } else {
            return EXIT_FAILURE;
        }
    }
    printf("RIEPILOGO: ok=%zu fallback=%zu err=%zu\n", tot_ok, tot_fb, tot_err);
    return EXIT_SUCCESS;
}
```

Il modulo implementa salti non locali annidati mediante una pila collegata di `frame_err_t` gestita in `errore_jmp.c`. Nel rispetto dello standard C23, `setjmp` compare solo come condizione di controllo e il codice e la posizione dell'errore sono salvati nel frame corrente da `err_lancia` prima di chiamare `longjmp`. Poiché `longjmp` attraversa i frame dello stack senza liberare risorse, `valuta_copia` registra la stringa allocata tramite `err_traccia` affinché `err_rilascia_risorse` la liberi su qualunque percorso di uscita; in `gestisci_try`, `fase` e `causa_fb` sono qualificate `volatile` perché modificate dopo `setjmp` e lette dopo il salto. Il parser usa `ckd_add`, `ckd_sub` e `ckd_mul` per intercettare ogni overflow prima del calcolo. Gli errori più comuni degli studenti sono assegnare il risultato di `setjmp` a una variabile, dimenticare `volatile`, rilanciare dal frame interno senza `err_pop` o perdere memoria dinamica. È valida anche una variante che gestisca la memoria temporanea del parser tramite un allocatore ad arena associato al frame.

### 24.4 - Schedulatore di lavori con doppia lista intrusiva circolare basata su offsetof

**lista_intr.c**

```c
#include "lista_intr.h"

void lista_init(nodo_intrusivo_t *n) {
    n->prev = n;
    n->next = n;
}

bool lista_vuota(const nodo_intrusivo_t *testa) { return testa->next == testa; }
bool lista_collegato(const nodo_intrusivo_t *n) { return n->next != n; }

static void inserisci_tra(nodo_intrusivo_t *a, nodo_intrusivo_t *b, nodo_intrusivo_t *n) {
    n->prev = a; n->next = b;
    a->next = n; b->prev = n;
}

void lista_inserisci_testa(nodo_intrusivo_t *testa, nodo_intrusivo_t *n) {
    inserisci_tra(testa, testa->next, n);
}

void lista_inserisci_coda(nodo_intrusivo_t *testa, nodo_intrusivo_t *n) {
    inserisci_tra(testa->prev, testa, n);
}

void lista_rimuovi(nodo_intrusivo_t *n) {
    if (!lista_collegato(n)) { return; }
    n->prev->next = n->next;
    n->next->prev = n->prev;
    lista_init(n);
}

size_t lista_conta(const nodo_intrusivo_t *testa) {
    size_t c = 0;
    LISTA_PER_OGNI_CONST(pos, testa) { (void)pos; ++c; }
    return c;
}
```

**lista_intr.h**

```c
#ifndef LISTA_INTR_H
#define LISTA_INTR_H

#include <stddef.h>

typedef struct nodo_intrusivo {
    struct nodo_intrusivo *prev;
    struct nodo_intrusivo *next;
} nodo_intrusivo_t;

#define CONTENITORE_DI(ptr, tipo, campo) \
    ((tipo *)((unsigned char *)(ptr) - offsetof(tipo, campo)))
#define CONTENITORE_DI_CONST(ptr, tipo, campo) \
    ((const tipo *)((const unsigned char *)(ptr) - offsetof(tipo, campo)))

#define LISTA_PER_OGNI(pos, testa) \
    for (nodo_intrusivo_t *(pos) = (testa)->next; (pos) != (testa); (pos) = (pos)->next)
#define LISTA_PER_OGNI_CONST(pos, testa) \
    for (const nodo_intrusivo_t *(pos) = (testa)->next; (pos) != (testa); (pos) = (pos)->next)
#define LISTA_PER_OGNI_SICURO(pos, tmp, testa) \
    for (nodo_intrusivo_t *(pos) = (testa)->next, *(tmp) = (pos)->next; \
         (pos) != (testa); (pos) = (tmp), (tmp) = (pos)->next)

void lista_init(nodo_intrusivo_t *n);
bool lista_vuota(const nodo_intrusivo_t *testa);
bool lista_collegato(const nodo_intrusivo_t *n);
void lista_inserisci_testa(nodo_intrusivo_t *testa, nodo_intrusivo_t *n);
void lista_inserisci_coda(nodo_intrusivo_t *testa, nodo_intrusivo_t *n);
void lista_rimuovi(nodo_intrusivo_t *n);
size_t lista_conta(const nodo_intrusivo_t *testa);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "lista_intr.h"

typedef struct lavoro {
    uint32_t id;
    char nome[16];
    int prio;
    bool pronto;
    nodo_intrusivo_t link_tutti;
    nodo_intrusivo_t link_pronti;
} lavoro_t;

static lavoro_t *cerca_lavoro(nodo_intrusivo_t *tutti, uint32_t id) {
    LISTA_PER_OGNI(pos, tutti) {
        lavoro_t *l = CONTENITORE_DI(pos, lavoro_t, link_tutti);
        if (l->id == id) { return l; }
    }
    return nullptr;
}

static void accoda_pronto(nodo_intrusivo_t *pronti, lavoro_t *l) {
    if (l->prio >= 10) { lista_inserisci_testa(pronti, &l->link_pronti); }
    else { lista_inserisci_coda(pronti, &l->link_pronti); }
    l->pronto = true;
}

static void stampa_liste(const nodo_intrusivo_t *tutti, const nodo_intrusivo_t *pronti) {
    printf("TUTTI(%zu):", lista_conta(tutti));
    if (lista_vuota(tutti)) { printf(" (vuota)\n"); }
    else {
        LISTA_PER_OGNI_CONST(pos, tutti) {
            const lavoro_t *l = CONTENITORE_DI_CONST(pos, lavoro_t, link_tutti);
            printf(" #%" PRIu32 ":%s(%c)", l->id, l->nome, l->pronto ? 'P' : 'S');
        }
        printf("\n");
    }
    printf("PRONTI(%zu):", lista_conta(pronti));
    if (lista_vuota(pronti)) { printf(" (vuota)\n"); }
    else {
        LISTA_PER_OGNI_CONST(pos, pronti) {
            const lavoro_t *l = CONTENITORE_DI_CONST(pos, lavoro_t, link_pronti);
            printf(" #%" PRIu32 ":%s", l->id, l->nome);
        }
        printf("\n");
    }
}

int main(void) {
    nodo_intrusivo_t tutti, pronti;
    lista_init(&tutti); lista_init(&pronti);
    char riga[128], cmd[16], nome[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned int id = 0; int prio = 0;
        if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %u %15s %d %c", &id, nome, &prio, &extra) == 3) {
            lavoro_t *l = calloc(1, sizeof(*l));
            if (l == nullptr) { return EXIT_FAILURE; }
            l->id = (uint32_t)id; l->prio = prio;
            snprintf(l->nome, sizeof(l->nome), "%s", nome);
            lista_init(&l->link_tutti); lista_init(&l->link_pronti);
            lista_inserisci_coda(&tutti, &l->link_tutti);
            accoda_pronto(&pronti, l);
        } else if (strcmp(cmd, "PAUSE") == 0 && sscanf(riga, "PAUSE %u %c", &id, &extra) == 1) {
            lavoro_t *l = cerca_lavoro(&tutti, (uint32_t)id);
            if (l == nullptr) { printf("PAUSE #%u: ASSENTE\n", id); }
            else { lista_rimuovi(&l->link_pronti); l->pronto = false; }
        } else if (strcmp(cmd, "RESUME") == 0 && sscanf(riga, "RESUME %u %c", &id, &extra) == 1) {
            lavoro_t *l = cerca_lavoro(&tutti, (uint32_t)id);
            if (l == nullptr) { printf("RESUME #%u: ASSENTE\n", id); }
            else if (!l->pronto) { accoda_pronto(&pronti, l); }
        } else if (strcmp(cmd, "DEL") == 0 && sscanf(riga, "DEL %u %c", &id, &extra) == 1) {
            lavoro_t *l = cerca_lavoro(&tutti, (uint32_t)id);
            if (l == nullptr) { printf("DEL #%u: ASSENTE\n", id); }
            else { lista_rimuovi(&l->link_pronti); lista_rimuovi(&l->link_tutti); free(l); printf("DEL #%u: OK\n", id); }
        } else if (strcmp(cmd, "PURGE_PAUSED") == 0 && sscanf(riga, "PURGE_PAUSED %c", &extra) != 1) {
            size_t rim = 0;
            LISTA_PER_OGNI_SICURO(pos, tmp, &tutti) {
                lavoro_t *l = CONTENITORE_DI(pos, lavoro_t, link_tutti);
                if (!l->pronto) { lista_rimuovi(&l->link_tutti); free(l); ++rim; }
            }
            printf("PURGE_PAUSED: rimossi=%zu\n", rim);
        } else if (strcmp(cmd, "SHOW") == 0 && sscanf(riga, "SHOW %c", &extra) != 1) {
            stampa_liste(&tutti, &pronti);
        } else { return EXIT_FAILURE; }
    }
    LISTA_PER_OGNI_SICURO(pos, tmp, &tutti) {
        lavoro_t *l = CONTENITORE_DI(pos, lavoro_t, link_tutti);
        lista_rimuovi(&l->link_pronti); lista_rimuovi(&l->link_tutti); free(l);
    }
    return EXIT_SUCCESS;
}
```

La lista intrusiva circolare con testa sentinella in `lista_intr.h` e `lista_intr.c` permette a ogni `lavoro_t` di appartenere simultaneamente a `tutti` e `pronti` con una sola allocazione dinamica grazie ai due campi `link_tutti` e `link_pronti`. Le macro `CONTENITORE_DI` e `CONTENITORE_DI_CONST` recuperano l'indirizzo della struttura ospitante sottraendo `offsetof` al puntatore al campo convertito in puntatore a byte. La rimozione `lista_rimuovi` opera in tempo costante e reimposta il nodo scollegato su se stesso con `lista_init`, rendendo innocuo un eventuale `PAUSE` ripetuto. In `PURGE_PAUSED` e nella pulizia finale, `LISTA_PER_OGNI_SICURO` salva in `tmp` il nodo successivo prima di scollegare e liberare `l` con `free`, prevenendo uso dopo la liberazione. Errori tipici sono usare `LISTA_PER_OGNI` durante la liberazione, applicare `CONTENITORE_DI` alla sentinella o dimenticare di scollegare il lavoro da entrambe le liste in `DEL`. Sono ammesse varianti con funzioni helper per l'estrazione del contenitore mantenendo l'interfaccia di `lista_intr.h`.

### 24.5 - Macchina a stati finiti opaca per sessioni di rete con tabella 2D di puntatori a funzione e guardie

**fsm_sess.c**

```c
#include "fsm_sess.h"
#include <inttypes.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

struct fsm_sess {
    stato_sess_t stato;
    uint32_t err_auth, sessioni_ok, blocchi, pacchetti, rifiutati;
    uint64_t byte_tx;
};

typedef stato_sess_t (*azione_fn)(fsm_sess_t *f, int32_t payload, stato_sess_t def_st, bool *ok);
typedef void (*enter_fn)(fsm_sess_t *f);
typedef struct transizione { bool valida; stato_sess_t prossimo; azione_fn azione; } transizione_t;

static const char *const NOMI_STATO[] = {"CHIUSA", "HANDSHAKE", "AUTH", "ATTIVA", "BLOCCATA"};
static_assert(sizeof(NOMI_STATO) / sizeof(NOMI_STATO[0]) == ST_CONTEGGIO);

static void enter_attiva(fsm_sess_t *f) { ++f->sessioni_ok; }
static void enter_bloccata(fsm_sess_t *f) { ++f->blocchi; }
static const enter_fn ON_ENTER[] = {nullptr, nullptr, nullptr, enter_attiva, enter_bloccata};
static_assert(sizeof(ON_ENTER) / sizeof(ON_ENTER[0]) == ST_CONTEGGIO);

static stato_sess_t az_azzera_err(fsm_sess_t *f, int32_t p, stato_sess_t d, bool *ok) {
    (void)p; (void)ok; f->err_auth = 0; return d;
}
static stato_sess_t az_auth_ko(fsm_sess_t *f, int32_t p, stato_sess_t d, bool *ok) {
    (void)p; (void)ok; ++f->err_auth;
    return (f->err_auth >= 3) ? ST_BLOCCATA : d;
}
static stato_sess_t az_dato(fsm_sess_t *f, int32_t p, stato_sess_t d, bool *ok) {
    if (p <= 0) { *ok = false; ++f->rifiutati; return f->stato; }
    ++f->pacchetti; f->byte_tx += (uint64_t)p; return d;
}

static const transizione_t TABELLA[ST_CONTEGGIO][EV_CONTEGGIO] = {
    [ST_CHIUSA]    = { [EV_APRI]    = {true, ST_HANDSHAKE, nullptr} },
    [ST_HANDSHAKE] = { [EV_ACK]     = {true, ST_AUTH, az_azzera_err},
                       [EV_CHIUDI]  = {true, ST_CHIUSA, nullptr} },
    [ST_AUTH]      = { [EV_AUTH_OK] = {true, ST_ATTIVA, az_azzera_err},
                       [EV_AUTH_KO] = {true, ST_AUTH, az_auth_ko},
                       [EV_CHIUDI]  = {true, ST_CHIUSA, nullptr} },
    [ST_ATTIVA]    = { [EV_DATO]    = {true, ST_ATTIVA, az_dato},
                       [EV_CHIUDI]  = {true, ST_CHIUSA, nullptr} },
    [ST_BLOCCATA]  = { [EV_RESET]   = {true, ST_CHIUSA, az_azzera_err} }
};

fsm_sess_t *fsm_crea(void) { return calloc(1, sizeof(fsm_sess_t)); }
void fsm_distruggi(fsm_sess_t *f) { free(f); }
stato_sess_t fsm_stato(const fsm_sess_t *f) { return (f != nullptr) ? f->stato : ST_CHIUSA; }
const char *fsm_nome_stato(stato_sess_t s) { return (s < ST_CONTEGGIO) ? NOMI_STATO[s] : "IGNOTO"; }

bool fsm_invia(fsm_sess_t *f, evento_sess_t ev, int32_t payload) {
    if (f == nullptr || f->stato >= ST_CONTEGGIO || ev >= EV_CONTEGGIO) { return false; }
    const transizione_t *t = &TABELLA[f->stato][ev];
    if (!t->valida) { ++f->rifiutati; return false; }
    stato_sess_t vecchio = f->stato;
    bool ok = true;
    stato_sess_t nuovo = (t->azione != nullptr) ? t->azione(f, payload, t->prossimo, &ok) : t->prossimo;
    if (!ok) { return false; }
    f->stato = nuovo;
    if (nuovo != vecchio && ON_ENTER[nuovo] != nullptr) { ON_ENTER[nuovo](f); }
    return true;
}

void fsm_stampa_stats(const fsm_sess_t *f) {
    printf("STATS: stato=%s sess_ok=%" PRIu32 " blocchi=%" PRIu32 " pkt=%" PRIu32 " byte=%" PRIu64 " rifiutati=%" PRIu32 "\n",
           fsm_nome_stato(f->stato), f->sessioni_ok, f->blocchi, f->pacchetti, f->byte_tx, f->rifiutati);
}
```

**fsm_sess.h**

```c
#ifndef FSM_SESS_H
#define FSM_SESS_H

#include <stdint.h>

typedef enum stato_sess {
    ST_CHIUSA = 0, ST_HANDSHAKE, ST_AUTH, ST_ATTIVA, ST_BLOCCATA, ST_CONTEGGIO
} stato_sess_t;

typedef enum evento_sess {
    EV_APRI = 0, EV_ACK, EV_AUTH_OK, EV_AUTH_KO, EV_DATO, EV_CHIUDI, EV_RESET, EV_CONTEGGIO
} evento_sess_t;

typedef struct fsm_sess fsm_sess_t;

fsm_sess_t *fsm_crea(void);
void fsm_distruggi(fsm_sess_t *f);
bool fsm_invia(fsm_sess_t *f, evento_sess_t ev, int32_t payload);
stato_sess_t fsm_stato(const fsm_sess_t *f);
const char *fsm_nome_stato(stato_sess_t s);
void fsm_stampa_stats(const fsm_sess_t *f);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "fsm_sess.h"

static const char *const NOMI_EV[] = {"APRI", "ACK", "AUTH_OK", "AUTH_KO", "DATO", "CHIUDI", "RESET"};
static_assert(sizeof(NOMI_EV) / sizeof(NOMI_EV[0]) == EV_CONTEGGIO);

static bool risolvi_ev(const char *s, evento_sess_t *out) {
    for (size_t i = 0; i < EV_CONTEGGIO; ++i) {
        if (strcmp(s, NOMI_EV[i]) == 0) { *out = (evento_sess_t)i; return true; }
    }
    return false;
}

int main(void) {
    fsm_sess_t *f = fsm_crea();
    if (f == nullptr) { return EXIT_FAILURE; }
    char riga[128], cmd[16], ev_s[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        if (strcmp(cmd, "EV") == 0) {
            long long p = 0;
            int n = sscanf(riga, "EV %15s %lld %c", ev_s, &p, &extra);
            evento_sess_t ev = EV_CONTEGGIO;
            if ((n != 1 && n != 2) || !risolvi_ev(ev_s, &ev) || p < INT32_MIN || p > INT32_MAX) {
                fsm_distruggi(f); return EXIT_FAILURE;
            }
            stato_sess_t prima = fsm_stato(f);
            if (fsm_invia(f, ev, (n == 2) ? (int32_t)p : 0)) {
                printf("EV %s: %s -> %s\n", ev_s, fsm_nome_stato(prima), fsm_nome_stato(fsm_stato(f)));
            } else {
                printf("EV %s: RIFIUTATO (stato=%s)\n", ev_s, fsm_nome_stato(fsm_stato(f)));
            }
        } else if (strcmp(cmd, "STATO") == 0 && sscanf(riga, "STATO %c", &extra) != 1) {
            printf("STATO: %s\n", fsm_nome_stato(fsm_stato(f)));
        } else if (strcmp(cmd, "STATS") == 0 && sscanf(riga, "STATS %c", &extra) != 1) {
            fsm_stampa_stats(f);
        } else { fsm_distruggi(f); return EXIT_FAILURE; }
    }
    fsm_distruggi(f);
    return EXIT_SUCCESS;
}
```

La macchina a stati finiti opaca `fsm_sess_t` sostituisce qualsiasi `switch` di controllo con la matrice bidimensionale `TABELLA` indicizzata per stato ed evento. `fsm_sess.c` verifica a tempo di compilazione con `static_assert` l'allineamento dimensionale di `NOMI_STATO`, `ON_ENTER` e `NOMI_EV` rispetto ai valori sentinella delle enumerazioni. In `fsm_invia`, i controlli preventivi sugli indici evitano accessi fuori dai limiti e le celle non valide incrementano `rifiutati` restituendo `false`; le funzioni di azione implementano le guardie dinamiche, come `az_auth_ko` che devia verso `ST_BLOCCATA` al terzo errore consecutivo o `az_dato` che rifiuta carichi non positivi impostando `ok` a `false`. L'hook `ON_ENTER` scatta esclusivamente quando il nuovo stato differisce dal precedente, evitando conteggi doppi sulle transizioni riflessive. Errori ricorrenti sono dimenticare i controlli di limite, invocare `ON_ENTER` anche quando lo stato non cambia o non gestire il rifiuto condizionato dell'azione. È valida una scomposizione diversa delle funzioni di azione purché resti la tabella bidimensionale senza `switch`.

### 24.6 - Codec binario portabile per frame di telemetria con intestazione a campi di bit, unione etichettata e CRC-8

**frame_bin.c**

```c
#include "frame_bin.h"

static size_t len_attesa(unsigned int tipo) {
    if (tipo == FRM_PING) { return 0; }
    if (tipo == FRM_SENSORE) { return 4; }
    return 2;
}

static int16_t u16_a_i16(uint16_t u) {
    if ((u & 0x8000U) == 0U) { return (int16_t)u; }
    return (u == 0x8000U) ? INT16_MIN : (int16_t)(-(int32_t)(uint16_t)((uint16_t)(~u) + 1U));
}

uint8_t frame_crc8(const uint8_t *buf, size_t n) {
    uint8_t crc = 0;
    for (size_t i = 0; i < n; ++i) {
        crc ^= buf[i];
        for (int b = 0; b < 8; ++b) {
            crc = ((crc & 0x80U) != 0U) ? (uint8_t)((crc << 1) ^ 0x07U) : (uint8_t)(crc << 1);
        }
    }
    return crc;
}

size_t frame_codifica(const frame_t *f, uint8_t *out, size_t cap) {
    if (f == nullptr || out == nullptr) { return 0; }
    size_t plen = len_attesa(f->hdr.tipo);
    if (f->hdr.len != plen || cap < 5 + plen) { return 0; }
    uint32_t w = ((uint32_t)f->hdr.versione << 30) | ((uint32_t)f->hdr.tipo << 28) |
                 ((uint32_t)f->hdr.priorita << 26) | ((uint32_t)f->hdr.cifrato << 25) |
                 ((uint32_t)f->hdr.ack << 24) | ((uint32_t)f->hdr.src << 18) |
                 ((uint32_t)f->hdr.dst << 12) | ((uint32_t)f->hdr.len << 8) | (uint32_t)f->hdr.seq;
    out[0] = (uint8_t)(w >> 24); out[1] = (uint8_t)(w >> 16);
    out[2] = (uint8_t)(w >> 8);  out[3] = (uint8_t)w;
    if (f->hdr.tipo == FRM_SENSORE) {
        uint16_t tu = (uint16_t)f->dati.sensore.temp_d;
        out[4] = (uint8_t)(tu >> 8); out[5] = (uint8_t)tu;
        out[6] = (uint8_t)(f->dati.sensore.umid_d >> 8); out[7] = (uint8_t)f->dati.sensore.umid_d;
    } else if (f->hdr.tipo == FRM_COMANDO) {
        out[4] = f->dati.comando.op; out[5] = f->dati.comando.arg;
    } else if (f->hdr.tipo == FRM_ERRORE) {
        out[4] = (uint8_t)(f->dati.errore.cod >> 8); out[5] = (uint8_t)f->dati.errore.cod;
    }
    out[4 + plen] = frame_crc8(out, 4 + plen);
    return 5 + plen;
}

esito_frame_t frame_decodifica(const uint8_t *buf, size_t n, frame_t *out) {
    if (buf == nullptr || out == nullptr || n < 5 || n > 9) { return FRM_ERR_LEN; }
    if (frame_crc8(buf, n - 1) != buf[n - 1]) { return FRM_ERR_CRC; }
    uint32_t w = ((uint32_t)buf[0] << 24) | ((uint32_t)buf[1] << 16) |
                 ((uint32_t)buf[2] << 8) | (uint32_t)buf[3];
    *out = (frame_t){ .hdr = {
        .versione = (w >> 30) & 3U, .tipo = (w >> 28) & 3U, .priorita = (w >> 26) & 3U,
        .cifrato = (w >> 25) & 1U, .ack = (w >> 24) & 1U, .src = (w >> 18) & 0x3FU,
        .dst = (w >> 12) & 0x3FU, .len = (w >> 8) & 0x0FU, .seq = w & 0xFFU
    }};
    if (out->hdr.versione != 1U) { return FRM_ERR_VER; }
    size_t plen = len_attesa(out->hdr.tipo);
    if (out->hdr.len != plen) { return FRM_ERR_PAYLOAD; }
    if (n != 5 + plen) { return FRM_ERR_LEN; }
    if (out->hdr.tipo == FRM_SENSORE) {
        out->dati.sensore.temp_d = u16_a_i16((uint16_t)(((uint16_t)buf[4] << 8) | buf[5]));
        out->dati.sensore.umid_d = (uint16_t)(((uint16_t)buf[6] << 8) | buf[7]);
    } else if (out->hdr.tipo == FRM_COMANDO) {
        out->dati.comando.op = buf[4]; out->dati.comando.arg = buf[5];
    } else if (out->hdr.tipo == FRM_ERRORE) {
        out->dati.errore.cod = (uint16_t)(((uint16_t)buf[4] << 8) | buf[5]);
    }
    return FRM_OK;
}
```

**frame_bin.h**

```c
#ifndef FRAME_BIN_H
#define FRAME_BIN_H

#include <stddef.h>
#include <stdint.h>

typedef enum tipo_frame { FRM_PING = 0, FRM_SENSORE = 1, FRM_COMANDO = 2, FRM_ERRORE = 3 } tipo_frame_t;
typedef enum esito_frame { FRM_OK = 0, FRM_ERR_LEN, FRM_ERR_CRC, FRM_ERR_VER, FRM_ERR_PAYLOAD } esito_frame_t;

typedef struct intestazione_bf {
    unsigned int versione : 2;
    unsigned int tipo : 2;
    unsigned int priorita : 2;
    unsigned int cifrato : 1;
    unsigned int ack : 1;
    unsigned int src : 6;
    unsigned int dst : 6;
    unsigned int len : 4;
    unsigned int seq : 8;
} intestazione_bf_t;

static_assert(sizeof(intestazione_bf_t) == sizeof(unsigned int));

typedef union payload_frame {
    struct { int16_t temp_d; uint16_t umid_d; } sensore;
    struct { uint8_t op; uint8_t arg; } comando;
    struct { uint16_t cod; } errore;
} payload_frame_t;

typedef struct frame { intestazione_bf_t hdr; payload_frame_t dati; } frame_t;

uint8_t frame_crc8(const uint8_t *buf, size_t n);
size_t frame_codifica(const frame_t *f, uint8_t *out, size_t cap);
esito_frame_t frame_decodifica(const uint8_t *buf, size_t n, frame_t *out);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "frame_bin.h"

static void stampa_hex(const uint8_t *b, size_t n) {
    printf("ENC(%zu):", n);
    for (size_t i = 0; i < n; ++i) { printf(" %02" PRIx8, b[i]); }
    printf("\n");
}

static void stampa_frame(const frame_t *f) {
    static const char *const NT[] = {"PING", "SENS", "CMD", "ERR"};
    printf("DEC OK: v=%u %s prio=%u cif=%u ack=%u %u->%u seq=%u",
           f->hdr.versione, NT[f->hdr.tipo], f->hdr.priorita, f->hdr.cifrato,
           f->hdr.ack, f->hdr.src, f->hdr.dst, f->hdr.seq);
    if (f->hdr.tipo == FRM_SENSORE) {
        printf(" temp=%" PRId16 " umid=%" PRIu16, f->dati.sensore.temp_d, f->dati.sensore.umid_d);
    } else if (f->hdr.tipo == FRM_COMANDO) {
        printf(" op=%" PRIu8 " arg=%" PRIu8, f->dati.comando.op, f->dati.comando.arg);
    } else if (f->hdr.tipo == FRM_ERRORE) {
        printf(" cod=%" PRIu16, f->dati.errore.cod);
    }
    printf("\n");
}

int main(void) {
    char riga[256], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned int pr = 0, ci = 0, ak = 0, sr = 0, ds = 0, sq = 0, u1 = 0, u2 = 0;
        int s1 = 0;
        uint8_t raw[16] = {};
        if (strcmp(cmd, "ENC_PING") == 0 && sscanf(riga, "ENC_PING %u %u %u %u %u %u %c", &pr, &ci, &ak, &sr, &ds, &sq, &extra) == 6) {
            frame_t f = {.hdr = {1, FRM_PING, pr, ci, ak, sr, ds, 0, sq}};
            stampa_hex(raw, frame_codifica(&f, raw, sizeof(raw)));
        } else if (strcmp(cmd, "ENC_SENS") == 0 && sscanf(riga, "ENC_SENS %u %u %u %u %u %u %d %u %c", &pr, &ci, &ak, &sr, &ds, &sq, &s1, &u2, &extra) == 8) {
            frame_t f = {.hdr = {1, FRM_SENSORE, pr, ci, ak, sr, ds, 4, sq}, .dati = {.sensore = {(int16_t)s1, (uint16_t)u2}}};
            stampa_hex(raw, frame_codifica(&f, raw, sizeof(raw)));
        } else if (strcmp(cmd, "ENC_CMD") == 0 && sscanf(riga, "ENC_CMD %u %u %u %u %u %u %u %u %c", &pr, &ci, &ak, &sr, &ds, &sq, &u1, &u2, &extra) == 8) {
            frame_t f = {.hdr = {1, FRM_COMANDO, pr, ci, ak, sr, ds, 2, sq}, .dati = {.comando = {(uint8_t)u1, (uint8_t)u2}}};
            stampa_hex(raw, frame_codifica(&f, raw, sizeof(raw)));
        } else if (strcmp(cmd, "ENC_ERR") == 0 && sscanf(riga, "ENC_ERR %u %u %u %u %u %u %u %c", &pr, &ci, &ak, &sr, &ds, &sq, &u1, &extra) == 7) {
            frame_t f = {.hdr = {1, FRM_ERRORE, pr, ci, ak, sr, ds, 2, sq}, .dati = {.errore = {(uint16_t)u1}}};
            stampa_hex(raw, frame_codifica(&f, raw, sizeof(raw)));
        } else if (strcmp(cmd, "DEC") == 0) {
            size_t n = 0; int pos = 0;
            if (sscanf(riga, "DEC %zu%n", &n, &pos) != 1 || n > 16) { return EXIT_FAILURE; }
            const char *p = riga + pos;
            for (size_t i = 0; i < n; ++i) {
                unsigned int v = 0; int av = 0;
                if (sscanf(p, "%x%n", &v, &av) != 1 || v > 255) { return EXIT_FAILURE; }
                raw[i] = (uint8_t)v; p += av;
            }
            frame_t f = {};
            esito_frame_t e = frame_decodifica(raw, n, &f);
            if (e == FRM_OK) { stampa_frame(&f); }
            else {
                static const char *const NE[] = {"OK", "LEN", "CRC", "VER", "PAYLOAD"};
                printf("DEC ERR: %s\n", NE[e]);
            }
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

Il codec separa il modello compatto in memoria dalla rappresentazione portabile su buffer di byte. In `frame_bin.h`, `intestazione_bf_t` utilizza esclusivamente campi di bit `unsigned int` di 32 bit complessivi (verificati con `static_assert`) abbinati all'unione etichettata `payload_frame_t`. `frame_codifica` e `frame_decodifica` non copiano mai i byte grezzi della struttura, evitando dipendenze da ordine dei byte e impacchettamento dei bit: impacchettano e spacchettano i campi in big-endian con spostamenti e maschere di bit, calcolando il `CRC-8` su polinomio `0x07`. In decodifica vengono controllati nell'ordine la lunghezza minima e massima, l'integrità del `CRC-8` prima di fidarsi dell'intestazione, la versione, la coerenza di `len` con il tipo e la lunghezza totale esatta, ricostruendo `temp_d` in complemento a due tramite `u16_a_i16`. Gli studenti sbagliano spesso serializzando direttamente la struttura con `memcpy`, usando `int` senza qualificatore nei campi di bit o verificando la versione prima del `CRC-8`. Sono valide anche varianti che usano una tabella precalcolata per `frame_crc8` o helper dedicati big-endian.

## Capitolo 25 - Qualità e prestazioni

### 25.1 - Profilatore deterministico di operazioni per algoritmi di ordinamento adattivi e verifica di clock

```c
#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef struct metriche_op { uint64_t cmp, mov, acc; } metriche_op_t;

static void ordina_inserzione(int32_t *a, size_t n, metriche_op_t *m) {
    *m = (metriche_op_t){};
    for (size_t i = 1; i < n; ++i) {
        int32_t chiave = a[i]; ++m->acc;
        size_t j = i;
        while (j > 0) {
            ++m->cmp; ++m->acc;
            if (a[j - 1] > chiave) { a[j] = a[j - 1]; ++m->mov; m->acc += 2; --j; }
            else { break; }
        }
        if (j != i) { a[j] = chiave; ++m->acc; }
    }
}

static void ordina_shell(int32_t *a, size_t n, metriche_op_t *m) {
    *m = (metriche_op_t){};
    for (size_t gap = n / 2; gap > 0; gap /= 2) {
        for (size_t i = gap; i < n; ++i) {
            int32_t chiave = a[i]; ++m->acc;
            size_t j = i;
            while (j >= gap) {
                ++m->cmp; ++m->acc;
                if (a[j - gap] > chiave) { a[j] = a[j - gap]; ++m->mov; m->acc += 2; j -= gap; }
                else { break; }
            }
            if (j != i) { a[j] = chiave; ++m->acc; }
        }
    }
}

static void heap_scendi(int32_t *a, size_t n, size_t i, metriche_op_t *m) {
    while (true) {
        size_t sx = 2 * i + 1, dx = sx + 1, mag = i;
        if (sx < n) { ++m->cmp; m->acc += 2; if (a[sx] > a[mag]) { mag = sx; } }
        if (dx < n) { ++m->cmp; m->acc += 2; if (a[dx] > a[mag]) { mag = dx; } }
        if (mag == i) { break; }
        int32_t t = a[i]; a[i] = a[mag]; a[mag] = t;
        m->mov += 3; m->acc += 4;
        i = mag;
    }
}

static void ordina_heap(int32_t *a, size_t n, metriche_op_t *m) {
    *m = (metriche_op_t){};
    if (n <= 1) { return; }
    for (size_t i = n / 2; i > 0; --i) { heap_scendi(a, n, i - 1, m); }
    for (size_t fine = n - 1; fine > 0; --fine) {
        int32_t t = a[0]; a[0] = a[fine]; a[fine] = t;
        m->mov += 3; m->acc += 4;
        heap_scendi(a, fine, 0, m);
    }
}

static void esegui_confronto(const char *etichetta, const int32_t *base, size_t n) {
    int32_t a1[256] = {}, a2[256] = {}, a3[256] = {};
    if (n > 0) {
        memcpy(a1, base, n * sizeof(int32_t));
        memcpy(a2, base, n * sizeof(int32_t));
        memcpy(a3, base, n * sizeof(int32_t));
    }
    metriche_op_t m1 = {}, m2 = {}, m3 = {};
    ordina_inserzione(a1, n, &m1);
    ordina_shell(a2, n, &m2);
    ordina_heap(a3, n, &m3);
    bool ok = (n == 0) || (memcmp(a1, a2, n * sizeof(int32_t)) == 0 && memcmp(a1, a3, n * sizeof(int32_t)) == 0);
    printf("%s(%zu) ok=%d:\n", etichetta, n, ok ? 1 : 0);
    printf("  INS:   cmp=%" PRIu64 " mov=%" PRIu64 " acc=%" PRIu64 "\n", m1.cmp, m1.mov, m1.acc);
    printf("  SHELL: cmp=%" PRIu64 " mov=%" PRIu64 " acc=%" PRIu64 "\n", m2.cmp, m2.mov, m2.acc);
    printf("  HEAP:  cmp=%" PRIu64 " mov=%" PRIu64 " acc=%" PRIu64 "\n", m3.cmp, m3.mov, m3.acc);
}

int main(void) {
    char riga[512], cmd[16], modo[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t n = 0;
        int32_t dati[256] = {};
        if (strcmp(cmd, "BENCH") == 0 && sscanf(riga, "BENCH %15s %zu %c", modo, &n, &extra) == 2 && n >= 1 && n <= 256) {
            if (strcmp(modo, "ORD") == 0) {
                for (size_t i = 0; i < n; ++i) { dati[i] = (int32_t)i; }
                esegui_confronto("BENCH ORD", dati, n);
            } else if (strcmp(modo, "REV") == 0) {
                for (size_t i = 0; i < n; ++i) { dati[i] = (int32_t)(n - 1 - i); }
                esegui_confronto("BENCH REV", dati, n);
            } else if (strcmp(modo, "QUASI") == 0) {
                for (size_t i = 0; i < n; ++i) { dati[i] = (int32_t)i; }
                for (size_t i = 0; i + 1 < n; i += 8) { int32_t t = dati[i]; dati[i] = dati[i + 1]; dati[i + 1] = t; }
                esegui_confronto("BENCH QUASI", dati, n);
            } else { return EXIT_FAILURE; }
        } else if (strcmp(cmd, "CUSTOM") == 0) {
            int pos = 0;
            if (sscanf(riga, "CUSTOM %zu%n", &n, &pos) != 1 || n > 64) { return EXIT_FAILURE; }
            const char *p = riga + pos;
            for (size_t i = 0; i < n; ++i) {
                long v = 0; int av = 0;
                if (sscanf(p, "%ld%n", &v, &av) != 1 || v < INT32_MIN || v > INT32_MAX) { return EXIT_FAILURE; }
                dati[i] = (int32_t)v; p += av;
            }
            esegui_confronto("CUSTOM", dati, n);
        } else if (strcmp(cmd, "CLOCK_CHECK") == 0 && sscanf(riga, "CLOCK_CHECK %c", &extra) != 1) {
            clock_t t0 = clock();
            volatile uint64_t pozzo = 0;
            for (uint64_t k = 0; k < 10000; ++k) { pozzo += k; }
            clock_t t1 = clock();
            bool ok = (CLOCKS_PER_SEC > 0 && t0 != (clock_t)-1 && t1 != (clock_t)-1 &&
                       (double)(t1 - t0) / (double)CLOCKS_PER_SEC >= 0.0 && pozzo > 0);
            printf("CLOCK_CHECK: valido=%d\n", ok ? 1 : 0);
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

La soluzione di riferimento confronta i tre algoritmi copiando i dati con `memcpy` in tre array distinti prima di invocare `ordina_inserzione`, `ordina_shell` e `ordina_heap`, poi controlla con `memcmp` (gestendo il caso con zero elementi) che gli esiti coincidano. Nelle prime due funzioni la chiave è letta una volta per iterazione e riscritta solo se spostata; in `ordina_heap` costruzione bottom-up ed estrazioni usano `heap_scendi` contando confronti, scambi e accessi a ogni discesa. In `CLOCK_CHECK` un accumulatore `volatile` impedisce l'eliminazione del ciclo da parte del compilatore e verifica `CLOCKS_PER_SEC` e il valore di errore di `clock` senza stampare tempi variabili. Gli studenti sbagliano spesso ordinando sullo stesso array senza copia, contando scritture inutili quando l'elemento non si muove o omettendo `volatile`. È ugualmente valida una soluzione con allocazione dinamica sullo heap, una funzione di scambio dedicata o parsing tramite `strtol`, purché rispetti i casi limite da zero o un elemento e restituisca esattamente gli stessi contatori.

### 25.2 - Confronto quantitativo AoS contro SoA e scansione di matrici tramite simulatore deterministico di cache

**cache_sim.c**

```c
#include "cache_sim.h"
#include <string.h>

void cache_reset(cache_sim_t *c) {
    if (c != nullptr) { memset(c, 0, sizeof(*c)); }
}

void cache_accedi(cache_sim_t *c, uint64_t offset_byte) {
    uint64_t blocco = offset_byte / CACHE_LINEA;
    ++c->tick;
    size_t vittima = 0;
    uint64_t min_tick = UINT64_MAX;
    for (size_t i = 0; i < CACHE_LINEE; ++i) {
        if (c->valida[i] && c->tag[i] == blocco) {
            ++c->hits;
            c->ultimo[i] = c->tick;
            return;
        }
        if (!c->valida[i]) { vittima = i; min_tick = 0; }
        else if (c->ultimo[i] < min_tick) { min_tick = c->ultimo[i]; vittima = i; }
    }
    ++c->misses;
    c->valida[vittima] = true;
    c->tag[vittima] = blocco;
    c->ultimo[vittima] = c->tick;
}
```

**cache_sim.h**

```c
#ifndef CACHE_SIM_H
#define CACHE_SIM_H

#include <stddef.h>
#include <stdint.h>

constexpr size_t CACHE_LINEA = 64;
constexpr size_t CACHE_LINEE = 16;

typedef struct cache_sim {
    uint64_t tag[CACHE_LINEE];
    uint64_t ultimo[CACHE_LINEE];
    bool valida[CACHE_LINEE];
    uint64_t tick;
    uint64_t hits;
    uint64_t misses;
} cache_sim_t;

void cache_reset(cache_sim_t *c);
void cache_accedi(cache_sim_t *c, uint64_t offset_byte);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <math.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "cache_sim.h"

typedef struct particella_aos {
    double x, y, vx, vy;
    uint64_t id;
    uint32_t stato, gruppo;
    char etichetta[16];
} particella_aos_t;

static_assert(sizeof(particella_aos_t) == 64);

typedef struct particelle_soa {
    double *x, *y, *vx, *vy;
    uint32_t *stato;
    size_t n;
} particelle_soa_t;

static uint64_t allinea64(uint64_t v) { return (v + 63U) & ~(uint64_t)63; }

static bool run_step(size_t n, double dt) {
    particella_aos_t *aos = calloc(n, sizeof(*aos));
    particelle_soa_t soa = {.x = calloc(n, sizeof(double)), .y = calloc(n, sizeof(double)),
                            .vx = calloc(n, sizeof(double)), .vy = calloc(n, sizeof(double)), .n = n};
    if (!aos || !soa.x || !soa.y || !soa.vx || !soa.vy) {
        free(aos); free(soa.x); free(soa.y); free(soa.vx); free(soa.vy); return false;
    }
    for (size_t i = 0; i < n; ++i) {
        aos[i] = (particella_aos_t){.x = (double)i, .y = 2.0 * (double)i, .vx = 1.5, .vy = -0.5, .id = i, .stato = (uint32_t)(i % 4)};
        soa.x[i] = aos[i].x; soa.y[i] = aos[i].y; soa.vx[i] = aos[i].vx; soa.vy[i] = aos[i].vy;
    }
    cache_sim_t ca = {}, cs = {};
    double sa = 0.0, ss = 0.0;
    for (size_t i = 0; i < n; ++i) {
        uint64_t b = (uint64_t)i * sizeof(particella_aos_t);
        cache_accedi(&ca, b + offsetof(particella_aos_t, x));
        cache_accedi(&ca, b + offsetof(particella_aos_t, vx));
        cache_accedi(&ca, b + offsetof(particella_aos_t, y));
        cache_accedi(&ca, b + offsetof(particella_aos_t, vy));
        aos[i].x += aos[i].vx * dt; aos[i].y += aos[i].vy * dt;
        sa += aos[i].x + aos[i].y;
    }
    uint64_t stride = allinea64((uint64_t)n * sizeof(double));
    for (size_t i = 0; i < n; ++i) {
        cache_accedi(&cs, 0 * stride + (uint64_t)i * sizeof(double));
        cache_accedi(&cs, 2 * stride + (uint64_t)i * sizeof(double));
        cache_accedi(&cs, 1 * stride + (uint64_t)i * sizeof(double));
        cache_accedi(&cs, 3 * stride + (uint64_t)i * sizeof(double));
        soa.x[i] += soa.vx[i] * dt; soa.y[i] += soa.vy[i] * dt;
        ss += soa.x[i] + soa.y[i];
    }
    printf("STEP(%zu) ok=%d:\n", n, (fabs(sa - ss) < 1e-9) ? 1 : 0);
    printf("  AoS: hits=%" PRIu64 " misses=%" PRIu64 " byte=%" PRIu64 "\n", ca.hits, ca.misses, ca.misses * CACHE_LINEA);
    printf("  SoA: hits=%" PRIu64 " misses=%" PRIu64 " byte=%" PRIu64 "\n", cs.hits, cs.misses, cs.misses * CACHE_LINEA);
    free(aos); free(soa.x); free(soa.y); free(soa.vx); free(soa.vy);
    return true;
}

static void run_filtra(size_t n, uint32_t req) {
    cache_sim_t ca = {}, cs = {};
    size_t c1 = 0, c2 = 0;
    for (size_t i = 0; i < n; ++i) {
        cache_accedi(&ca, (uint64_t)i * sizeof(particella_aos_t) + offsetof(particella_aos_t, stato));
        if ((uint32_t)(i % 4) == req) { ++c1; }
    }
    for (size_t i = 0; i < n; ++i) {
        cache_accedi(&cs, (uint64_t)i * sizeof(uint32_t));
        if ((uint32_t)(i % 4) == req) { ++c2; }
    }
    printf("FILTRA(%zu, %" PRIu32 ") cnt=%zu ok=%d:\n", n, req, c1, (c1 == c2) ? 1 : 0);
    printf("  AoS: hits=%" PRIu64 " misses=%" PRIu64 " byte=%" PRIu64 "\n", ca.hits, ca.misses, ca.misses * CACHE_LINEA);
    printf("  SoA: hits=%" PRIu64 " misses=%" PRIu64 " byte=%" PRIu64 "\n", cs.hits, cs.misses, cs.misses * CACHE_LINEA);
}

static void run_matrice(size_t r, size_t c) {
    cache_sim_t cr = {}, cc = {};
    uint64_t s1 = 0, s2 = 0;
    for (size_t i = 0; i < r; ++i) {
        for (size_t j = 0; j < c; ++j) {
            cache_accedi(&cr, ((uint64_t)i * c + j) * sizeof(double)); s1 += i + j;
        }
    }
    for (size_t j = 0; j < c; ++j) {
        for (size_t i = 0; i < r; ++i) {
            cache_accedi(&cc, ((uint64_t)i * c + j) * sizeof(double)); s2 += i + j;
        }
    }
    printf("MATRICE(%zux%zu) ok=%d:\n", r, c, (s1 == s2) ? 1 : 0);
    printf("  RIGHE:   hits=%" PRIu64 " misses=%" PRIu64 " byte=%" PRIu64 "\n", cr.hits, cr.misses, cr.misses * CACHE_LINEA);
    printf("  COLONNE: hits=%" PRIu64 " misses=%" PRIu64 " byte=%" PRIu64 "\n", cc.hits, cc.misses, cc.misses * CACHE_LINEA);
}

int main(void) {
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t n = 0, r = 0, c = 0; double dt = 0.0; unsigned int st = 0;
        if (strcmp(cmd, "STEP") == 0 && sscanf(riga, "STEP %zu %lf %c", &n, &dt, &extra) == 2 && n >= 1 && n <= 512) {
            if (!run_step(n, dt)) { return EXIT_FAILURE; }
        } else if (strcmp(cmd, "FILTRA") == 0 && sscanf(riga, "FILTRA %zu %u %c", &n, &st, &extra) == 2 && n >= 1 && n <= 512) {
            run_filtra(n, (uint32_t)st);
        } else if (strcmp(cmd, "MATRICE") == 0 && sscanf(riga, "MATRICE %zu %zu %c", &r, &c, &extra) == 2 && r >= 1 && r <= 64 && c >= 1 && c <= 64) {
            run_matrice(r, c);
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

La soluzione separa il simulatore LRU a 16 linee in `cache_sim.h` e `cache_sim.c` dagli esperimenti in `main.c`. In `cache_accedi` l'offset logico è diviso per 64 byte: su un hit aggiorna il contatore temporale della linea, mentre su un miss occupa una linea libera oppure rimpiazza quella usata meno di recente. In `main.c` un'asserzione statica garantisce che `particella_aos_t` occupi esattamente 64 byte; in `run_step` e `run_filtra` AoS calcola gli offset con `offsetof`, mentre SoA allinea gli array dinamici (allocati con `calloc` e tutti liberati) a 64 byte tramite `allinea64` per garantire il determinismo. In `run_matrice`, su 32 per 32 elementi, la scansione per colonne supera le 16 linee causando un miss a ogni accesso. Errori tipici sono usare indirizzi fisici al posto degli offset logici, dimenticare l'aggiornamento LRU sui hit o causare perdite di memoria negli array SoA. Sono corrette varianti che gestiscano LRU spostando gli indici o memorizzino `byte_trasferiti` nella struttura.

### 25.3 - Primitive numeriche e vettoriali sicure contro overflow, shift, strict aliasing e violazioni di restrict

```c
#include <inttypes.h>
#include <stdckdint.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static_assert(sizeof(float) == sizeof(uint32_t));

static bool somma_sicura_i32(int32_t a, int32_t b, int32_t *out) {
    return !ckd_add(out, a, b);
}

static bool prod_sicuro_i64(int64_t a, int64_t b, int64_t *out) {
    return !ckd_mul(out, a, b);
}

static bool shift_sicuro_u32(uint32_t x, int k, bool sinistra, uint32_t *out) {
    if (k < 0 || k >= 32 || out == nullptr) { return false; }
    *out = sinistra ? (x << k) : (x >> k);
    return true;
}

static uint32_t float_a_bit(float f) {
    uint32_t u = 0;
    memcpy(&u, &f, sizeof(u));
    return u;
}

static float bit_a_float(uint32_t u) {
    float f = 0.0f;
    memcpy(&f, &u, sizeof(f));
    return f;
}

static void combina_restrict(size_t n, double *restrict dst, const double *restrict a,
                             const double *restrict b, double alpha) {
    for (size_t i = 0; i < n; ++i) { dst[i] = alpha * a[i] + b[i]; }
}

static bool sovrapposti(const void *p1, const void *p2, size_t n_byte) {
    if (n_byte == 0) { return false; }
    uintptr_t a1 = (uintptr_t)p1, a2 = (uintptr_t)p2;
    return (a1 < a2 + n_byte) && (a2 < a1 + n_byte);
}

static bool combina_sicura(size_t n, double *dst, const double *a, const double *b,
                           double alpha, bool *usato_restrict) {
    if (n == 0) { *usato_restrict = true; return true; }
    size_t nb = n * sizeof(double);
    if (!sovrapposti(dst, a, nb) && !sovrapposti(dst, b, nb)) {
        *usato_restrict = true;
        combina_restrict(n, dst, a, b, alpha);
        return true;
    }
    *usato_restrict = false;
    double *tmp = malloc(nb);
    if (tmp == nullptr) { return false; }
    for (size_t i = 0; i < n; ++i) { tmp[i] = alpha * a[i] + b[i]; }
    memcpy(dst, tmp, nb);
    free(tmp);
    return true;
}

int main(void) {
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        long long a64 = 0, b64 = 0;
        unsigned int u = 0; int k = 0; double d = 0.0;
        if (strcmp(cmd, "ADD32") == 0 && sscanf(riga, "ADD32 %lld %lld %c", &a64, &b64, &extra) == 2 &&
            a64 >= INT32_MIN && a64 <= INT32_MAX && b64 >= INT32_MIN && b64 <= INT32_MAX) {
            int32_t r = 0;
            if (somma_sicura_i32((int32_t)a64, (int32_t)b64, &r)) { printf("ADD32: OK %" PRId32 "\n", r); }
            else { printf("ADD32: OVERFLOW\n"); }
        } else if (strcmp(cmd, "MUL64") == 0 && sscanf(riga, "MUL64 %lld %lld %c", &a64, &b64, &extra) == 2) {
            int64_t r = 0;
            if (prod_sicuro_i64((int64_t)a64, (int64_t)b64, &r)) { printf("MUL64: OK %" PRId64 "\n", r); }
            else { printf("MUL64: OVERFLOW\n"); }
        } else if ((strcmp(cmd, "SHL32") == 0 || strcmp(cmd, "SHR32") == 0) &&
                   sscanf(riga, "%*15s %u %d %c", &u, &k, &extra) == 2) {
            uint32_t r = 0;
            bool sx = (strcmp(cmd, "SHL32") == 0);
            if (shift_sicuro_u32((uint32_t)u, k, sx, &r)) { printf("%s: OK 0x%08" PRIx32 "\n", cmd, r); }
            else { printf("%s: ERR_SHIFT\n", cmd); }
        } else if (strcmp(cmd, "FBITS") == 0 && sscanf(riga, "FBITS %lf %c", &d, &extra) == 1) {
            uint32_t bits = float_a_bit((float)d);
            printf("FBITS: hex=0x%08" PRIx32 " rt=%.2f\n", bits, (double)bit_a_float(bits));
        } else if ((strcmp(cmd, "VEC_DISJ") == 0 || strcmp(cmd, "VEC_OVERLAP") == 0) &&
                   sscanf(riga, "%*15s %lf %c", &d, &extra) == 1) {
            double va[4] = {1.0, 2.0, 3.0, 4.0}, vb[4] = {10.0, 20.0, 30.0, 40.0}, vd[4] = {};
            double *dst = (strcmp(cmd, "VEC_DISJ") == 0) ? vd : va;
            bool ur = false;
            if (!combina_sicura(4, dst, va, vb, d, &ur)) { return EXIT_FAILURE; }
            printf("%s: restrict=%d [%.2f %.2f %.2f %.2f]\n", cmd, ur ? 1 : 0, dst[0], dst[1], dst[2], dst[3]);
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

La soluzione sostituisce gli idiomi a rischio di comportamento indefinito con primitive sicure anche sotto ottimizzazione aggressiva. `somma_sicura_i32` e `prod_sicuro_i64` negano il valore booleano di `ckd_add` e `ckd_mul`, evitando controlli postumi su overflow con segno eliminabili dal compilatore. `shift_sicuro_u32` valida l'intervallo di scorrimento prima di spostare i bit, bloccando anche il caso limite uguale alla larghezza del tipo e i puntatori nulli. `float_a_bit` e `bit_a_float` usano `memcpy` dopo un'asserzione statica sulle dimensioni, rispettando lo strict aliasing. Infine `combina_sicura` verifica tramite `uintptr_t` in `sovrapposti` se gli intervalli di memoria si intersecano: se disgiunti delega a `combina_restrict`, altrimenti calcola in un buffer temporaneo dinamico poi liberato. Gli errori tipici sono dimenticare la negazione davanti a `ckd_add`, ammettere uno shift di 32 bit, convertire puntatori tra `float` e interi o confrontare solo gli indirizzi iniziali anziché gli interi intervalli. Soluzioni con `strtoll` o un buffer locale per piccole dimensioni sono valide se evitano ogni comportamento indefinito.

### 25.4 - Mini framework di test automatici su più file applicato a un buffer circolare opaco

**main.c**

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "ring_buf.h"
#include "test_fw.h"

static void test_crea_inv(test_ctx_t *c) {
    T_VERO(c, ring_crea(0) == nullptr);
    T_VERO(c, !ring_push(nullptr, 1));
}
static void test_vuoto(test_ctx_t *c) {
    ring_t *r = ring_crea(3); int32_t v = 0;
    T_VERO(c, r != nullptr && ring_vuoto(r));
    T_EQ_ZU(c, 3, ring_cap(r));
    T_VERO(c, !ring_pop(r, &v));
    ring_distruggi(r);
}
static void test_fifo(test_ctx_t *c) {
    ring_t *r = ring_crea(3); int32_t v = 0;
    T_VERO(c, ring_push(r, 10) && ring_push(r, 20));
    T_EQ_ZU(c, 2, ring_len(r));
    T_VERO(c, ring_pop(r, &v)); T_EQ_I32(c, 10, v, "pop1");
    T_VERO(c, ring_pop(r, &v) && v == 20);
    ring_distruggi(r);
}
static void test_wrap(test_ctx_t *c) {
    ring_t *r = ring_crea(3); int32_t v = 0;
    ring_push(r, 1); ring_push(r, 2); ring_pop(r, &v);
    T_VERO(c, ring_push(r, 3) && ring_push(r, 4));
    T_VERO(c, ring_pieno(r));
    T_VERO(c, ring_pop(r, &v)); T_EQ_I32(c, 2, v, "wrap1");
    T_VERO(c, ring_pop(r, &v)); T_EQ_I32(c, 3, v, "wrap2");
    ring_distruggi(r);
}
static void test_pieno(test_ctx_t *c) {
    ring_t *r = ring_crea(2); int32_t v = 0;
    T_VERO(c, ring_push(r, 7) && ring_push(r, 8));
    T_VERO(c, !ring_push(r, 9));
    T_EQ_ZU(c, 2, ring_len(r));
    T_VERO(c, ring_pop(r, &v)); T_EQ_I32(c, 7, v, "p1");
    T_VERO(c, ring_pop(r, &v) && ring_vuoto(r));
    ring_distruggi(r);
}
static void test_demo_fail(test_ctx_t *c) {
    T_VERO(c, 2 + 2 == 4);
    T_EQ_I32(c, 3, 1 + 1, "1 + 1 == 3");
}

static void stampa_riepilogo(const test_ctx_t *c) {
    printf("RIEPILOGO: test=%zu/%zu falliti=%zu ass_ok=%zu ass_ko=%zu\n",
           c->superati, c->eseguiti, c->falliti, c->ass_ok, c->ass_ko);
}

int main(void) {
    static const caso_test_t SUITE[] = {
        {"crea_invalida", test_crea_inv}, {"vuoto_e_pop", test_vuoto},
        {"fifo_base", test_fifo}, {"wrap_around", test_wrap}, {"pieno_e_svuota", test_pieno}
    };
    constexpr size_t NS = sizeof(SUITE) / sizeof(SUITE[0]);
    char riga[128], cmd[24], nome[32], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        test_ctx_t ctx = {};
        if (strcmp(cmd, "RUN") == 0 && sscanf(riga, "RUN %31s %c", nome, &extra) == 1) {
            if (strcmp(nome, "ALL") == 0) {
                for (size_t i = 0; i < NS; ++i) { test_esegui(&ctx, &SUITE[i]); }
                stampa_riepilogo(&ctx);
            } else {
                bool trov = false;
                for (size_t i = 0; i < NS; ++i) {
                    if (strcmp(SUITE[i].nome, nome) == 0) { test_esegui(&ctx, &SUITE[i]); stampa_riepilogo(&ctx); trov = true; break; }
                }
                if (!trov) { printf("TEST IGNOTO: %s\n", nome); }
            }
        } else if (strcmp(cmd, "RUN_DEMO_FAIL") == 0 && sscanf(riga, "RUN_DEMO_FAIL %c", &extra) != 1) {
            caso_test_t demo = {"demo_fallimento", test_demo_fail};
            test_esegui(&ctx, &demo); stampa_riepilogo(&ctx);
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

**ring_buf.c**

```c
#include "ring_buf.h"
#include <stdlib.h>

struct ring { int32_t *dati; size_t cap, testa, coda, len; };

ring_t *ring_crea(size_t cap) {
    if (cap == 0) { return nullptr; }
    ring_t *r = calloc(1, sizeof(*r));
    if (r == nullptr) { return nullptr; }
    r->dati = calloc(cap, sizeof(*r->dati));
    if (r->dati == nullptr) { free(r); return nullptr; }
    r->cap = cap;
    return r;
}

void ring_distruggi(ring_t *r) { if (r != nullptr) { free(r->dati); free(r); } }

bool ring_push(ring_t *r, int32_t val) {
    if (r == nullptr || r->len == r->cap) { return false; }
    r->dati[r->coda] = val;
    r->coda = (r->coda + 1) % r->cap;
    ++r->len;
    return true;
}

bool ring_pop(ring_t *r, int32_t *out) {
    if (r == nullptr || r->len == 0) { return false; }
    if (out != nullptr) { *out = r->dati[r->testa]; }
    r->testa = (r->testa + 1) % r->cap;
    --r->len;
    return true;
}

size_t ring_len(const ring_t *r) { return (r != nullptr) ? r->len : 0; }
size_t ring_cap(const ring_t *r) { return (r != nullptr) ? r->cap : 0; }
bool ring_vuoto(const ring_t *r) { return ring_len(r) == 0; }
bool ring_pieno(const ring_t *r) { return (r != nullptr) && (r->len == r->cap); }
```

**ring_buf.h**

```c
#ifndef RING_BUF_H
#define RING_BUF_H

#include <stddef.h>
#include <stdint.h>

typedef struct ring ring_t;

ring_t *ring_crea(size_t cap);
void ring_distruggi(ring_t *r);
bool ring_push(ring_t *r, int32_t val);
bool ring_pop(ring_t *r, int32_t *out);
size_t ring_len(const ring_t *r);
size_t ring_cap(const ring_t *r);
bool ring_vuoto(const ring_t *r);
bool ring_pieno(const ring_t *r);

#endif
```

**test_fw.h**

```c
#ifndef TEST_FW_H
#define TEST_FW_H

#include <inttypes.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

typedef struct test_ctx {
    size_t eseguiti, superati, falliti, ass_ok, ass_ko;
    bool corrente_ko;
} test_ctx_t;

typedef void (*test_fn)(test_ctx_t *ctx);
typedef struct caso_test { const char *nome; test_fn fn; } caso_test_t;

#define T_VERO(ctx, cond) do { \
    if (cond) { ++(ctx)->ass_ok; } \
    else { ++(ctx)->ass_ko; (ctx)->corrente_ko = true; printf("  [ASS_FAIL] %s: %s\n", __func__, #cond); } \
} while (0)

#define T_EQ_I32(ctx, att, ott, expr_txt) do { \
    int32_t _a = (att), _o = (ott); \
    if (_a == _o) { ++(ctx)->ass_ok; } \
    else { ++(ctx)->ass_ko; (ctx)->corrente_ko = true; \
           printf("  [ASS_FAIL] %s: %s (att=%" PRId32 " ott=%" PRId32 ")\n", __func__, (expr_txt), _a, _o); } \
} while (0)

#define T_EQ_ZU(ctx, att, ott) do { \
    size_t _a = (att), _o = (ott); \
    if (_a == _o) { ++(ctx)->ass_ok; } \
    else { ++(ctx)->ass_ko; (ctx)->corrente_ko = true; \
           printf("  [ASS_FAIL] %s: %s == %s (att=%zu ott=%zu)\n", __func__, #att, #ott, _a, _o); } \
} while (0)

static inline void test_esegui(test_ctx_t *ctx, const caso_test_t *c) {
    ctx->corrente_ko = false;
    c->fn(ctx);
    ++ctx->eseguiti;
    if (ctx->corrente_ko) { ++ctx->falliti; printf("[FAIL] %s\n", c->nome); }
    else { ++ctx->superati; printf("[PASS] %s\n", c->nome); }
}

#endif
```

La soluzione distribuisce il mini framework in `test_fw.h`, il tipo opaco `ring_t` tra `ring_buf.h` e `ring_buf.c` e la suite in `main.c`. Le macro `T_VERO`, `T_EQ_I32` e `T_EQ_ZU` usano un ciclo `do`-`while` a singola iterazione; le ultime due salvano gli argomenti in variabili locali prima del confronto, evitando doppie valutazioni e registrando `ass_ko`, `corrente_ko` e `__func__` senza interrompere i test successivi. `test_esegui` azzera `corrente_ko` prima di richiamare il puntatore a funzione del test e aggiorna il riepilogo. Il buffer circolare rifiuta capacità nulla, controlla i puntatori nulli, gestisce il rilascio se la seconda `calloc` fallisce e libera ogni istanza con `ring_distruggi`. Errori comuni sono omettere il costrutto `do`-`while`, valutare due volte gli argomenti nelle macro, esporre i campi di `ring_t` nel file di intestazione o dimenticare il reset di `corrente_ko`. Varianti con `test_esegui` in un file separato o test unitari scritti diversamente sono corrette se rispettano l'opacità e gli esiti attesi.

### 25.5 - Fuzzer differenziale a seme fisso (srand/rand) con oracolo e verifica di invarianti per una mappa ordinata

**main.c**

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "mappa_ord.h"

static_assert(RAND_MAX >= 32767);

static bool esegui_fuzz(unsigned int seme, size_t passi, size_t max_k) {
    mappa_ord_t *m = mappa_crea();
    if (m == nullptr) { return false; }
    bool pres[64] = {};
    int32_t val_or[64] = {};
    size_t len_or = 0, ok_passi = 0, errori = 0;
    bool inv_tutto = true;
    srand(seme);
    for (size_t p = 0; p < passi; ++p) {
        int op = rand() % 3;
        size_t k = (size_t)(rand() % (int)max_k);
        int32_t v = (int32_t)(rand() % 2001) - 1000;
        bool passo_ok = true;
        if (op == 0) {
            bool agg = false;
            if (!mappa_put(m, (int32_t)k, v, &agg) || agg != pres[k]) { passo_ok = false; }
            if (!pres[k]) { pres[k] = true; ++len_or; }
            val_or[k] = v;
        } else if (op == 1) {
            bool rim = mappa_del(m, (int32_t)k);
            if (rim != pres[k]) { passo_ok = false; }
            if (pres[k]) { pres[k] = false; --len_or; }
        } else {
            int32_t letto = 0;
            bool trov = mappa_get(m, (int32_t)k, &letto);
            if (trov != pres[k] || (trov && letto != val_or[k])) { passo_ok = false; }
        }
        bool inv = mappa_invariante_ok(m);
        if (!inv) { inv_tutto = false; }
        if (passo_ok && inv && mappa_len(m) == len_or) { ++ok_passi; } else { ++errori; }
    }
    for (size_t k = 0; k < max_k; ++k) {
        int32_t letto = 0;
        bool trov = mappa_get(m, (int32_t)k, &letto);
        if (trov != pres[k] || (trov && letto != val_or[k])) { ++errori; }
    }
    printf("FUZZ(seme=%u, passi=%zu, k=%zu): ok=%zu/%zu errori=%zu inv_ok=%d\n",
           seme, passi, max_k, ok_passi, passi, errori, inv_tutto ? 1 : 0);
    mappa_distruggi(m);
    return true;
}

int main(void) {
    char riga[128], cmd[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        unsigned int seme = 0; size_t passi = 0, max_k = 0;
        if (strcmp(cmd, "FUZZ") == 0 &&
            sscanf(riga, "FUZZ %u %zu %zu %c", &seme, &passi, &max_k, &extra) == 3 &&
            passi >= 1 && passi <= 5000 && max_k >= 1 && max_k <= 64) {
            if (!esegui_fuzz(seme, passi, max_k)) { return EXIT_FAILURE; }
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

**mappa_ord.c**

```c
#include "mappa_ord.h"
#include <stdckdint.h>
#include <stdlib.h>
#include <string.h>

typedef struct coppia { int32_t k, v; } coppia_t;
struct mappa_ord { coppia_t *voci; size_t len, cap; };

static size_t lower_bound(const mappa_ord_t *m, int32_t k) {
    size_t sx = 0, dx = m->len;
    while (sx < dx) {
        size_t mid = sx + (dx - sx) / 2;
        if (m->voci[mid].k < k) { sx = mid + 1; } else { dx = mid; }
    }
    return sx;
}

mappa_ord_t *mappa_crea(void) { return calloc(1, sizeof(mappa_ord_t)); }
void mappa_distruggi(mappa_ord_t *m) { if (m != nullptr) { free(m->voci); free(m); } }

bool mappa_put(mappa_ord_t *m, int32_t k, int32_t v, bool *agg) {
    if (m == nullptr) { return false; }
    size_t pos = lower_bound(m, k);
    if (pos < m->len && m->voci[pos].k == k) {
        m->voci[pos].v = v;
        if (agg != nullptr) { *agg = true; }
        return true;
    }
    if (m->len == m->cap) {
        size_t ncap = (m->cap == 0) ? 4 : 0;
        if (ncap == 0 && ckd_mul(&ncap, m->cap, 2)) { return false; }
        size_t nb = 0;
        if (ckd_mul(&nb, ncap, sizeof(*m->voci))) { return false; }
        coppia_t *nv = realloc(m->voci, nb);
        if (nv == nullptr) { return false; }
        m->voci = nv; m->cap = ncap;
    }
    if (pos < m->len) {
        memmove(&m->voci[pos + 1], &m->voci[pos], (m->len - pos) * sizeof(*m->voci));
    }
    m->voci[pos] = (coppia_t){.k = k, .v = v};
    ++m->len;
    if (agg != nullptr) { *agg = false; }
    return true;
}

bool mappa_get(const mappa_ord_t *m, int32_t k, int32_t *out) {
    if (m == nullptr) { return false; }
    size_t pos = lower_bound(m, k);
    if (pos >= m->len || m->voci[pos].k != k) { return false; }
    if (out != nullptr) { *out = m->voci[pos].v; }
    return true;
}

bool mappa_del(mappa_ord_t *m, int32_t k) {
    if (m == nullptr) { return false; }
    size_t pos = lower_bound(m, k);
    if (pos >= m->len || m->voci[pos].k != k) { return false; }
    if (pos + 1 < m->len) {
        memmove(&m->voci[pos], &m->voci[pos + 1], (m->len - pos - 1) * sizeof(*m->voci));
    }
    --m->len;
    return true;
}

size_t mappa_len(const mappa_ord_t *m) { return (m != nullptr) ? m->len : 0; }

bool mappa_invariante_ok(const mappa_ord_t *m) {
    if (m == nullptr || m->len > m->cap) { return false; }
    for (size_t i = 1; i < m->len; ++i) {
        if (m->voci[i - 1].k >= m->voci[i].k) { return false; }
    }
    return true;
}
```

**mappa_ord.h**

```c
#ifndef MAPPA_ORD_H
#define MAPPA_ORD_H

#include <stddef.h>
#include <stdint.h>

typedef struct mappa_ord mappa_ord_t;

mappa_ord_t *mappa_crea(void);
void mappa_distruggi(mappa_ord_t *m);
bool mappa_put(mappa_ord_t *m, int32_t chiave, int32_t valore, bool *aggiornato);
bool mappa_get(const mappa_ord_t *m, int32_t chiave, int32_t *val_out);
bool mappa_del(mappa_ord_t *m, int32_t chiave);
size_t mappa_len(const mappa_ord_t *m);
bool mappa_invariante_ok(const mappa_ord_t *m);

#endif
```

La soluzione implementa il tipo opaco `mappa_ord_t` in `mappa_ord.h` e `mappa_ord.c` sopra un array dinamico ordinato e lo verifica tramite fuzzing differenziale in `main.c`. `lower_bound` applica ricerca binaria evitando overflow nel punto medio; `mappa_put` aggiorna le chiavi presenti oppure raddoppia la capacità con `ckd_mul` e `realloc`, spostando le voci sovrapposte con `memmove` come avviene in `mappa_del`. `mappa_invariante_ok` controlla che la lunghezza non superi la capacità e che le chiavi siano strettamente crescenti. In `esegui_fuzz`, fissato il seme con `srand`, ogni iterazione esegue la stessa operazione casuale su mappa e oracolo verificando ritorno, lunghezza e invariante, fino al controllo finale su tutte le chiavi e al rilascio con `mappa_distruggi`. Gli errori più frequenti sono usare `memcpy` su aree sovrapposte, assegnare `realloc` senza controllare `nullptr`, chiamare `srand` nel ciclo o verificare l'invariante solo alla fine. Capacità iniziali diverse e sequenze `rand` differenti tra piattaforme restano corrette se superano le verifiche differenziali senza errori.

## Capitolo 26 - Progetto finale: un interprete per un piccolo linguaggio

### 26.1 - Costruttore di AST tipizzato su arena con unioni etichettate e verifica dei tipi

**arena_ast.c**

```c
#include "arena_ast.h"
#include <stdckdint.h>
#include <stdlib.h>

bool arena_ast_init(arena_ast_t *a, size_t cap) {
    if (a == nullptr || cap == 0 || cap > 65536) { return false; }
    a->buf = malloc(cap);
    if (a->buf == nullptr) { return false; }
    a->cap = cap;
    a->usati = 0;
    return true;
}

void arena_ast_distruggi(arena_ast_t *a) {
    if (a != nullptr) { free(a->buf); a->buf = nullptr; a->cap = 0; a->usati = 0; }
}

void *arena_ast_alloca(arena_ast_t *a, size_t dim) {
    if (a == nullptr || a->buf == nullptr || dim == 0) { return nullptr; }
    size_t allin = alignof(max_align_t), somma = 0, fine = 0;
    if (ckd_add(&somma, a->usati, allin - 1)) { return nullptr; }
    size_t inizio = somma & ~(allin - 1);
    if (ckd_add(&fine, inizio, dim) || fine > a->cap) { return nullptr; }
    a->usati = fine;
    return a->buf + inizio;
}

void arena_ast_reset(arena_ast_t *a) { if (a != nullptr) { a->usati = 0; } }

tipo_val_t nodo_verifica_tipo(const nodo_expr_t *n) {
    if (n == nullptr) { return TV_ERR; }
    switch (n->tipo) {
        case N_INT: return TV_INT;
        case N_BOOL: return TV_BOOL;
        case N_ADD: case N_MUL:
            return (nodo_verifica_tipo(n->dati.bin.sx) == TV_INT && nodo_verifica_tipo(n->dati.bin.dx) == TV_INT) ? TV_INT : TV_ERR;
        case N_EQ: {
            tipo_val_t ts = nodo_verifica_tipo(n->dati.bin.sx), td = nodo_verifica_tipo(n->dati.bin.dx);
            return (ts != TV_ERR && ts == td) ? TV_BOOL : TV_ERR;
        }
        case N_NOT:
            return (nodo_verifica_tipo(n->dati.unario) == TV_BOOL) ? TV_BOOL : TV_ERR;
        case N_TERN: {
            tipo_val_t tc = nodo_verifica_tipo(n->dati.tern.cond);
            tipo_val_t tv = nodo_verifica_tipo(n->dati.tern.ramo_v), tf = nodo_verifica_tipo(n->dati.tern.ramo_f);
            return (tc == TV_BOOL && tv != TV_ERR && tv == tf) ? tv : TV_ERR;
        }
    }
    return TV_ERR;
}

size_t nodo_conta(const nodo_expr_t *n) {
    if (n == nullptr) { return 0; }
    switch (n->tipo) {
        case N_INT: case N_BOOL: return 1;
        case N_ADD: case N_MUL: case N_EQ: return 1 + nodo_conta(n->dati.bin.sx) + nodo_conta(n->dati.bin.dx);
        case N_NOT: return 1 + nodo_conta(n->dati.unario);
        case N_TERN: return 1 + nodo_conta(n->dati.tern.cond) + nodo_conta(n->dati.tern.ramo_v) + nodo_conta(n->dati.tern.ramo_f);
    }
    return 0;
}

size_t nodo_profondita(const nodo_expr_t *n) {
    if (n == nullptr) { return 0; }
    switch (n->tipo) {
        case N_INT: case N_BOOL: return 1;
        case N_ADD: case N_MUL: case N_EQ: {
            size_t a = nodo_profondita(n->dati.bin.sx), b = nodo_profondita(n->dati.bin.dx);
            return 1 + (a > b ? a : b);
        }
        case N_NOT: return 1 + nodo_profondita(n->dati.unario);
        case N_TERN: {
            size_t a = nodo_profondita(n->dati.tern.cond), b = nodo_profondita(n->dati.tern.ramo_v), c = nodo_profondita(n->dati.tern.ramo_f);
            size_t m = a > b ? a : b; return 1 + (m > c ? m : c);
        }
    }
    return 0;
}
```

**arena_ast.h**

```c
#ifndef ARENA_AST_H
#define ARENA_AST_H

#include <stddef.h>
#include <stdint.h>

typedef struct arena_ast { unsigned char *buf; size_t cap, usati; } arena_ast_t;
typedef enum tipo_val { TV_INT, TV_BOOL, TV_ERR } tipo_val_t;
typedef enum tipo_nodo { N_INT, N_BOOL, N_ADD, N_MUL, N_EQ, N_NOT, N_TERN } tipo_nodo_t;
typedef struct nodo_expr nodo_expr_t;

struct nodo_expr {
    tipo_nodo_t tipo;
    union {
        int64_t val_int;
        bool val_bool;
        struct { const nodo_expr_t *sx, *dx; } bin;
        const nodo_expr_t *unario;
        struct { const nodo_expr_t *cond, *ramo_v, *ramo_f; } tern;
    } dati;
};

bool arena_ast_init(arena_ast_t *a, size_t cap);
void arena_ast_distruggi(arena_ast_t *a);
void *arena_ast_alloca(arena_ast_t *a, size_t dim);
void arena_ast_reset(arena_ast_t *a);
tipo_val_t nodo_verifica_tipo(const nodo_expr_t *n);
size_t nodo_conta(const nodo_expr_t *n);
size_t nodo_profondita(const nodo_expr_t *n);

#endif
```

**main.c**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "arena_ast.h"

static const char *nome_tipo(tipo_val_t t) {
    return (t == TV_INT) ? "INT" : ((t == TV_BOOL) ? "BOOL" : "ERRORE");
}

int main(void) {
    arena_ast_t arena = {};
    if (!arena_ast_init(&arena, 4096)) { return EXIT_FAILURE; }
    const nodo_expr_t *slot[32] = {};
    char riga[128], cmd[16], op[16], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%15s", cmd) != 1) { continue; }
        size_t id = 0, a = 0, b = 0, c = 0; long long v = 0;
        if (strcmp(cmd, "INT") == 0 && sscanf(riga, "INT %zu %lld %c", &id, &v, &extra) == 2 && id < 32) {
            nodo_expr_t *n = arena_ast_alloca(&arena, sizeof(*n));
            if (n == nullptr || ((uintptr_t)n % alignof(max_align_t)) != 0) { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
            *n = (nodo_expr_t){.tipo = N_INT, .dati.val_int = (int64_t)v}; slot[id] = n;
            printf("OK [%zu] INT\n", id);
        } else if (strcmp(cmd, "BOOL") == 0 && sscanf(riga, "BOOL %zu %lld %c", &id, &v, &extra) == 2 && id < 32 && (v == 0 || v == 1)) {
            nodo_expr_t *n = arena_ast_alloca(&arena, sizeof(*n));
            if (n == nullptr) { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
            *n = (nodo_expr_t){.tipo = N_BOOL, .dati.val_bool = (v != 0)}; slot[id] = n;
            printf("OK [%zu] BOOL\n", id);
        } else if (strcmp(cmd, "BIN") == 0 && sscanf(riga, "BIN %zu %15s %zu %zu %c", &id, op, &a, &b, &extra) == 4 && id < 32 && a < 32 && b < 32 && slot[a] && slot[b]) {
            tipo_nodo_t tn = (strcmp(op, "ADD") == 0) ? N_ADD : ((strcmp(op, "MUL") == 0) ? N_MUL : N_EQ);
            if (strcmp(op, "ADD") != 0 && strcmp(op, "MUL") != 0 && strcmp(op, "EQ") != 0) { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
            nodo_expr_t *n = arena_ast_alloca(&arena, sizeof(*n));
            if (n == nullptr) { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
            *n = (nodo_expr_t){.tipo = tn, .dati.bin = {slot[a], slot[b]}}; slot[id] = n;
            printf("OK [%zu] %s\n", id, op);
        } else if (strcmp(cmd, "NOT") == 0 && sscanf(riga, "NOT %zu %zu %c", &id, &a, &extra) == 2 && id < 32 && a < 32 && slot[a]) {
            nodo_expr_t *n = arena_ast_alloca(&arena, sizeof(*n));
            if (n == nullptr) { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
            *n = (nodo_expr_t){.tipo = N_NOT, .dati.unario = slot[a]}; slot[id] = n;
            printf("OK [%zu] NOT\n", id);
        } else if (strcmp(cmd, "TERN") == 0 && sscanf(riga, "TERN %zu %zu %zu %zu %c", &id, &a, &b, &c, &extra) == 4 && id < 32 && a < 32 && b < 32 && c < 32 && slot[a] && slot[b] && slot[c]) {
            nodo_expr_t *n = arena_ast_alloca(&arena, sizeof(*n));
            if (n == nullptr) { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
            *n = (nodo_expr_t){.tipo = N_TERN, .dati.tern = {slot[a], slot[b], slot[c]}}; slot[id] = n;
            printf("OK [%zu] TERN\n", id);
        } else if (strcmp(cmd, "INFO") == 0 && sscanf(riga, "INFO %zu %c", &id, &extra) == 1 && id < 32) {
            if (slot[id] == nullptr) { printf("INFO[%zu]: VUOTO\n", id); }
            else { printf("INFO[%zu]: nodi=%zu prof=%zu tipo=%s\n", id, nodo_conta(slot[id]), nodo_profondita(slot[id]), nome_tipo(nodo_verifica_tipo(slot[id]))); }
        } else if (strcmp(cmd, "RESET") == 0 && sscanf(riga, "RESET %c", &extra) != 1) {
            arena_ast_reset(&arena); memset(slot, 0, sizeof(slot));
            printf("RESET: usati=%zu\n", arena.usati);
        } else { arena_ast_distruggi(&arena); return EXIT_FAILURE; }
    }
    arena_ast_distruggi(&arena);
    return EXIT_SUCCESS;
}
```

La soluzione distribuisce l'allocatore ad arena e l'albero di sintassi astratta tra `arena_ast.h` e `arena_ast.c`, mentre `main.c` gestisce i comandi su 32 slot. `nodo_expr_t` è un'unione etichettata che seleziona la variante tramite `tipo` prima di accedere ai campi della `union`; tutti i nodi vivono in un unico buffer gestito da `arena_ast_alloca`, che allinea l'offset a `max_align_t` tramite `alignof` usando `ckd_add` contro gli overflow. Le visite ricorsive `nodo_verifica_tipo`, `nodo_conta` e `nodo_profondita` gestiscono il puntatore nullo e, nei casi `N_EQ` e `N_TERN`, escludono esplicitamente `TV_ERR` prima di confrontare i tipi dei rami. Nel comando `RESET`, azzerare sia l'arena sia `slot` evita puntatori pendenti, e `arena_ast_distruggi` libera il buffer prima dell'uscita. Errori comuni sono dimenticare il controllo contro `TV_ERR` in `N_EQ`, omettere l'allineamento nell'arena o lasciare puntatori attivi dopo `RESET`. Varianti che salvino il tipo inferito nei nodi o usino catene di selezioni al posto dello `switch` sono valide se rispettano allineamento e rilascio unico.

### 26.2 - Analizzatore lessicale completo per MiniL con coordinate, commenti e controllo di overflow

**lexer_minil.c**

```c
#include "lexer_minil.h"
#include <ctype.h>
#include <stdckdint.h>
#include <string.h>

void lexer_init(lexer_t *lx, const char *src) {
    *lx = (lexer_t){.src = src, .pos = 0, .riga = 1, .col = 1};
}

static char avanza(lexer_t *lx) {
    char c = lx->src[lx->pos++];
    if (c == '\n') { ++lx->riga; lx->col = 1; } else { ++lx->col; }
    return c;
}

static void salta_spazi(lexer_t *lx) {
    while (true) {
        char c = lx->src[lx->pos];
        if (c != '\0' && isspace((unsigned char)c)) { avanza(lx); }
        else if (c == '/' && lx->src[lx->pos + 1] == '/') {
            while (lx->src[lx->pos] != '\0' && lx->src[lx->pos] != '\n') { avanza(lx); }
        } else { break; }
    }
}

static tok_tipo_t cerca_kw(const char *s, size_t n) {
    static const struct { const char *kw; tok_tipo_t t; } KW[] = {
        {"var", TOK_VAR}, {"if", TOK_IF}, {"else", TOK_ELSE}, {"while", TOK_WHILE},
        {"fn", TOK_FN}, {"return", TOK_RETURN}, {"stampa", TOK_STAMPA}, {"true", TOK_TRUE}, {"false", TOK_FALSE}
    };
    for (size_t i = 0; i < sizeof(KW) / sizeof(KW[0]); ++i) {
        if (strlen(KW[i].kw) == n && strncmp(s, KW[i].kw, n) == 0) { return KW[i].t; }
    }
    return TOK_IDENT;
}

token_t lexer_prossimo(lexer_t *lx) {
    salta_spazi(lx);
    size_t r = lx->riga, col = lx->col, start = lx->pos;
    char c = lx->src[lx->pos];
    if (c == '\0') { return (token_t){.tipo = TOK_EOF, .riga = r, .col = col}; }
    if (isalpha((unsigned char)c) || c == '_') {
        while (isalnum((unsigned char)lx->src[lx->pos]) || lx->src[lx->pos] == '_') { avanza(lx); }
        size_t n = lx->pos - start;
        return (token_t){.tipo = cerca_kw(lx->src + start, n), .inizio = lx->src + start, .len = n, .riga = r, .col = col};
    }
    if (isdigit((unsigned char)c)) {
        int64_t val = 0; bool ovf = false;
        while (isdigit((unsigned char)lx->src[lx->pos])) {
            int64_t d = (int64_t)(avanza(lx) - '0');
            if (!ovf && (ckd_mul(&val, val, 10) || ckd_add(&val, val, d))) { ovf = true; }
        }
        if (ovf) { return (token_t){.tipo = TOK_ERR, .inizio = "overflow intero", .riga = r, .col = col}; }
        return (token_t){.tipo = TOK_INT, .inizio = lx->src + start, .len = lx->pos - start, .val_int = val, .riga = r, .col = col};
    }
    avanza(lx);
    char p = lx->src[lx->pos];
    if (c == '=' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_EQ, .riga = r, .col = col}; }
    if (c == '!' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_NEQ, .riga = r, .col = col}; }
    if (c == '<' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_LE, .riga = r, .col = col}; }
    if (c == '>' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_GE, .riga = r, .col = col}; }
    if (c == '&' && p == '&') { avanza(lx); return (token_t){.tipo = TOK_AND, .riga = r, .col = col}; }
    if (c == '|' && p == '|') { avanza(lx); return (token_t){.tipo = TOK_OR, .riga = r, .col = col}; }
    tok_tipo_t st = TOK_ERR;
    switch (c) {
        case '+': st = TOK_PIU; break; case '-': st = TOK_MENO; break; case '*': st = TOK_PER; break;
        case '/': st = TOK_DIV; break; case '%': st = TOK_MOD; break; case '!': st = TOK_BANG; break;
        case '=': st = TOK_ASS; break; case '<': st = TOK_LT; break; case '>': st = TOK_GT; break;
        case '(': st = TOK_TONDA_A; break; case ')': st = TOK_TONDA_C; break;
        case '{': st = TOK_GRAFFA_A; break; case '}': st = TOK_GRAFFA_C; break;
        case ',': st = TOK_VIRG; break; case ';': st = TOK_PV; break;
        default: return (token_t){.tipo = TOK_ERR, .inizio = "carattere non valido", .riga = r, .col = col};
    }
    return (token_t){.tipo = st, .riga = r, .col = col};
}

const char *tok_nome(tok_tipo_t t) {
    static const char *NOMI[] = {
        "EOF","ERR","INT","IDENT","VAR","IF","ELSE","WHILE","FN","RETURN","STAMPA","TRUE","FALSE",
        "PIU","MENO","PER","DIV","MOD","BANG","ASS","EQ","NEQ","LT","LE","GT","GE","AND","OR",
        "TONDA_A","TONDA_C","GRAFFA_A","GRAFFA_C","VIRG","PV"
    };
    return NOMI[t];
}
```

**lexer_minil.h**

```c
#ifndef LEXER_MINIL_H
#define LEXER_MINIL_H

#include <stddef.h>
#include <stdint.h>

typedef enum tok_tipo {
    TOK_EOF, TOK_ERR, TOK_INT, TOK_IDENT,
    TOK_VAR, TOK_IF, TOK_ELSE, TOK_WHILE, TOK_FN, TOK_RETURN, TOK_STAMPA, TOK_TRUE, TOK_FALSE,
    TOK_PIU, TOK_MENO, TOK_PER, TOK_DIV, TOK_MOD, TOK_BANG,
    TOK_ASS, TOK_EQ, TOK_NEQ, TOK_LT, TOK_LE, TOK_GT, TOK_GE, TOK_AND, TOK_OR,
    TOK_TONDA_A, TOK_TONDA_C, TOK_GRAFFA_A, TOK_GRAFFA_C, TOK_VIRG, TOK_PV
} tok_tipo_t;

typedef struct token {
    tok_tipo_t tipo;
    const char *inizio;
    size_t len;
    int64_t val_int;
    size_t riga, col;
} token_t;

typedef struct lexer { const char *src; size_t pos, riga, col; } lexer_t;

void lexer_init(lexer_t *lx, const char *src);
token_t lexer_prossimo(lexer_t *lx);
const char *tok_nome(tok_tipo_t t);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "lexer_minil.h"

int main(void) {
    char src[4096] = {};
    size_t tot = 0;
    char riga[256];
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        size_t n = strlen(riga);
        if (tot + n >= sizeof(src)) { return EXIT_FAILURE; }
        memcpy(src + tot, riga, n);
        tot += n;
    }
    src[tot] = '\0';
    lexer_t lx = {};
    lexer_init(&lx, src);
    while (true) {
        token_t t = lexer_prossimo(&lx);
        if (t.tipo == TOK_ERR) {
            printf("ERRORE %zu:%zu: %s\n", t.riga, t.col, t.inizio);
            break;
        }
        if (t.tipo == TOK_INT) { printf("%zu:%zu INT=%" PRId64 "\n", t.riga, t.col, t.val_int); }
        else if (t.tipo == TOK_IDENT) { printf("%zu:%zu IDENT=%.*s\n", t.riga, t.col, (int)t.len, t.inizio); }
        else { printf("%zu:%zu %s\n", t.riga, t.col, tok_nome(t.tipo)); }
        if (t.tipo == TOK_EOF) { break; }
    }
    return EXIT_SUCCESS;
}
```

La soluzione implementa l'analizzatore lessicale senza allocazioni dinamiche tra `lexer_minil.h`, `lexer_minil.c` e `main.c`: ogni `token_t` conserva puntatore e lunghezza direttamente nel sorgente. La funzione `avanza` aggiorna `riga` e `col` a ogni carattere, azzerando la colonna sugli a capo mentre `salta_spazi` salta spaziature e commenti fino a fine riga. Tutti i caratteri vengono convertiti a `unsigned char` prima di chiamare `<ctype.h>`. Per distinguere una parola chiave da un identificatore più lungo, `cerca_kw` controlla sia la lunghezza esatta sia i caratteri con `strncmp`. I numeri usano `ckd_mul` e `ckd_add` consumando tutte le cifre prima di segnalare `TOK_ERR`, mentre gli operatori doppi ispezionano il carattere successivo prima di avanzare. Errori tipici sono omettere il cast a `unsigned char`, verificare solo il prefisso delle parole chiave, causare overflow con segno sui numeri o sbagliare la colonna dopo commenti. Varianti con una funzione di sbirciata dedicata o buffer dinamico in `main` sono valide se rispettano coordinate ed errori.

### 26.3 - Analizzatore sintattico a discesa ricorsiva per espressioni complete e chiamate su arena

**expr_parser.c**

```c
#include "expr_parser.h"
#include <ctype.h>
#include <inttypes.h>
#include <stdckdint.h>
#include <stdio.h>
#include <string.h>

typedef struct parser { expr_arena_t *a; const char *s; size_t pos, prof, err_col; char *err_msg; size_t err_cap; bool err; } parser_t;

static void *a_alloca(expr_arena_t *a, size_t dim) {
    size_t al = alignof(max_align_t), s = 0, f = 0;
    if (ckd_add(&s, a->usati, al - 1)) { return nullptr; }
    size_t ini = s & ~(al - 1);
    if (ckd_add(&f, ini, dim) || f > a->cap) { return nullptr; }
    a->usati = f; return a->buf + ini;
}
static void imp_err(parser_t *p, size_t col, const char *m) {
    if (!p->err) { p->err = true; p->err_col = col; snprintf(p->err_msg, p->err_cap, "%s", m); }
}
static void salta(parser_t *p) { while (p->s[p->pos] != '\0' && isspace((unsigned char)p->s[p->pos])) { ++p->pos; } }
static bool match2(parser_t *p, char a, char b) {
    salta(p); if (p->s[p->pos] == a && p->s[p->pos + 1] == b) { p->pos += 2; return true; } return false;
}
static bool match1_noeq(parser_t *p, char a) {
    salta(p); if (p->s[p->pos] == a && p->s[p->pos + 1] != '=') { ++p->pos; return true; } return false;
}
static enodo_t *mk_bin(parser_t *p, const char *op, enodo_t *sx, enodo_t *dx) {
    enodo_t *n = a_alloca(p->a, sizeof(*n)); if (n == nullptr) { imp_err(p, p->pos + 1, "arena piena"); return nullptr; }
    *n = (enodo_t){.tipo = EN_BIN, .sx = sx, .dx = dx}; snprintf(n->op, sizeof(n->op), "%s", op); return n;
}

static enodo_t *p_or(parser_t *p);

static enodo_t *p_prim(parser_t *p) {
    salta(p); size_t col = p->pos + 1; char c = p->s[p->pos];
    if (c == '(') {
        ++p->pos; if (++p->prof > 16) { imp_err(p, col, "profondita eccessiva"); return nullptr; }
        enodo_t *e = p_or(p); --p->prof; if (p->err) { return nullptr; }
        salta(p); if (p->s[p->pos] != ')') { imp_err(p, p->pos + 1, "attesa ')'"); return nullptr; }
        ++p->pos; return e;
    }
    if (isdigit((unsigned char)c)) {
        int64_t v = 0;
        while (isdigit((unsigned char)p->s[p->pos])) {
            int64_t d = (int64_t)(p->s[p->pos++] - '0');
            if (ckd_mul(&v, v, 10) || ckd_add(&v, v, d)) { imp_err(p, col, "overflow intero"); return nullptr; }
        }
        enodo_t *n = a_alloca(p->a, sizeof(*n)); if (!n) { imp_err(p, col, "arena piena"); return nullptr; }
        *n = (enodo_t){.tipo = EN_INT, .val_int = v}; return n;
    }
    if (isalpha((unsigned char)c) || c == '_') {
        size_t ini = p->pos; while (isalnum((unsigned char)p->s[p->pos]) || p->s[p->pos] == '_') { ++p->pos; }
        size_t len = p->pos - ini;
        if ((len == 4 && strncmp(p->s + ini, "true", 4) == 0) || (len == 5 && strncmp(p->s + ini, "false", 5) == 0)) {
            enodo_t *n = a_alloca(p->a, sizeof(*n)); if (!n) { imp_err(p, col, "arena piena"); return nullptr; }
            *n = (enodo_t){.tipo = EN_BOOL, .val_bool = (len == 4)}; return n;
        }
        salta(p);
        if (p->s[p->pos] == '(') {
            ++p->pos; enodo_arg_t *testa = nullptr, **coda = &testa;
            salta(p);
            if (p->s[p->pos] != ')') {
                while (true) {
                    enodo_t *arg = p_or(p); if (p->err) { return nullptr; }
                    enodo_arg_t *el = a_alloca(p->a, sizeof(*el)); if (!el) { imp_err(p, p->pos + 1, "arena piena"); return nullptr; }
                    *el = (enodo_arg_t){.expr = arg, .prox = nullptr}; *coda = el; coda = &el->prox;
                    salta(p); if (p->s[p->pos] == ',') { ++p->pos; continue; } break;
                }
            }
            if (p->s[p->pos] != ')') { imp_err(p, p->pos + 1, "attesa ')'"); return nullptr; }
            ++p->pos;
            enodo_t *n = a_alloca(p->a, sizeof(*n)); if (!n) { imp_err(p, col, "arena piena"); return nullptr; }
            *n = (enodo_t){.tipo = EN_CALL, .nome = p->s + ini, .nome_len = len, .args = testa}; return n;
        }
        enodo_t *n = a_alloca(p->a, sizeof(*n)); if (!n) { imp_err(p, col, "arena piena"); return nullptr; }
        *n = (enodo_t){.tipo = EN_VAR, .nome = p->s + ini, .nome_len = len}; return n;
    }
    imp_err(p, col, "espressione inattesa"); return nullptr;
}
static enodo_t *p_un(parser_t *p) {
    salta(p); char c = p->s[p->pos];
    if ((c == '-' || (c == '!' && p->s[p->pos + 1] != '='))) {
        size_t col = p->pos + 1; ++p->pos;
        if (++p->prof > 16) { imp_err(p, col, "profondita eccessiva"); return nullptr; }
        enodo_t *x = p_un(p); --p->prof; if (p->err) { return nullptr; }
        enodo_t *n = a_alloca(p->a, sizeof(*n)); if (!n) { imp_err(p, col, "arena piena"); return nullptr; }
        *n = (enodo_t){.tipo = EN_UN, .sx = x}; n->op[0] = c; n->op[1] = '\0'; return n;
    }
    return p_prim(p);
}
static enodo_t *p_mul(parser_t *p) {
    enodo_t *e = p_un(p);
    while (!p->err) {
        salta(p); char c = p->s[p->pos];
        if (c == '*' || c == '/' || c == '%') { char op[2] = {c, '\0'}; ++p->pos; e = mk_bin(p, op, e, p_un(p)); }
        else { break; }
    }
    return e;
}
static enodo_t *p_add(parser_t *p) {
    enodo_t *e = p_mul(p);
    while (!p->err) {
        salta(p); char c = p->s[p->pos];
        if (c == '+' || c == '-') { char op[2] = {c, '\0'}; ++p->pos; e = mk_bin(p, op, e, p_mul(p)); }
        else { break; }
    }
    return e;
}
static enodo_t *p_cmp(parser_t *p) {
    enodo_t *e = p_add(p);
    while (!p->err) {
        if (match2(p, '<', '=')) { e = mk_bin(p, "<=", e, p_add(p)); }
        else if (match2(p, '>', '=')) { e = mk_bin(p, ">=", e, p_add(p)); }
        else if (match1_noeq(p, '<')) { e = mk_bin(p, "<", e, p_add(p)); }
        else if (match1_noeq(p, '>')) { e = mk_bin(p, ">", e, p_add(p)); }
        else { break; }
    }
    return e;
}
static enodo_t *p_eq(parser_t *p) {
    enodo_t *e = p_cmp(p);
    while (!p->err) {
        if (match2(p, '=', '=')) { e = mk_bin(p, "==", e, p_cmp(p)); }
        else if (match2(p, '!', '=')) { e = mk_bin(p, "!=", e, p_cmp(p)); }
        else { break; }
    }
    return e;
}
static enodo_t *p_and(parser_t *p) { enodo_t *e = p_eq(p); while (!p->err && match2(p, '&', '&')) { e = mk_bin(p, "&&", e, p_eq(p)); } return e; }
static enodo_t *p_or(parser_t *p) { enodo_t *e = p_and(p); while (!p->err && match2(p, '|', '|')) { e = mk_bin(p, "||", e, p_and(p)); } return e; }

enodo_t *parse_espressione_riga(expr_arena_t *a, const char *src, size_t *err_col, char *err_msg, size_t err_cap) {
    parser_t p = {.a = a, .s = src, .err_msg = err_msg, .err_cap = err_cap};
    enodo_t *rad = p_or(&p);
    if (!p.err) { salta(&p); if (p.s[p.pos] != '\0') { imp_err(&p, p.pos + 1, "token inatteso"); } }
    if (p.err) { *err_col = p.err_col; return nullptr; }
    return rad;
}

void stampa_sexpr(const enodo_t *n) {
    if (n->tipo == EN_INT) { printf("%" PRId64, n->val_int); }
    else if (n->tipo == EN_BOOL) { printf("%s", n->val_bool ? "true" : "false"); }
    else if (n->tipo == EN_VAR) { printf("%.*s", (int)n->nome_len, n->nome); }
    else if (n->tipo == EN_UN) { printf("(%s ", n->op); stampa_sexpr(n->sx); printf(")"); }
    else if (n->tipo == EN_BIN) { printf("(%s ", n->op); stampa_sexpr(n->sx); printf(" "); stampa_sexpr(n->dx); printf(")"); }
    else { printf("(call %.*s", (int)n->nome_len, n->nome); for (const enodo_arg_t *g = n->args; g; g = g->prox) { printf(" "); stampa_sexpr(g->expr); } printf(")"); }
}
```

**expr_parser.h**

```c
#ifndef EXPR_PARSER_H
#define EXPR_PARSER_H

#include <stddef.h>
#include <stdint.h>

typedef struct expr_arena { unsigned char *buf; size_t cap, usati; } expr_arena_t;
typedef enum enodo_tipo { EN_INT, EN_BOOL, EN_VAR, EN_UN, EN_BIN, EN_CALL } enodo_tipo_t;
typedef struct enodo enodo_t;
typedef struct enodo_arg { enodo_t *expr; struct enodo_arg *prox; } enodo_arg_t;

struct enodo {
    enodo_tipo_t tipo;
    char op[4];
    int64_t val_int;
    bool val_bool;
    const char *nome;
    size_t nome_len;
    enodo_t *sx, *dx;
    enodo_arg_t *args;
};

enodo_t *parse_espressione_riga(expr_arena_t *a, const char *src, size_t *err_col, char *err_msg, size_t err_cap);
void stampa_sexpr(const enodo_t *n);

#endif
```

**main.c**

```c
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "expr_parser.h"

static alignas(max_align_t) unsigned char mem[8192];

int main(void) {
    expr_arena_t arena = {.buf = mem, .cap = sizeof(mem), .usati = 0};
    char riga[256];
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        size_t n = strlen(riga);
        while (n > 0 && (riga[n - 1] == '\n' || riga[n - 1] == '\r')) { riga[--n] = '\0'; }
        const char *p = riga;
        while (*p == ' ' || *p == '\t') { ++p; }
        if (*p == '\0') { continue; }
        arena.usati = 0;
        size_t err_col = 0;
        char err_msg[64] = {};
        enodo_t *rad = parse_espressione_riga(&arena, riga, &err_col, err_msg, sizeof(err_msg));
        if (rad != nullptr) { stampa_sexpr(rad); printf("\n"); }
        else { printf("ERRORE %zu: %s\n", err_col, err_msg); }
    }
    return EXIT_SUCCESS;
}
```

La soluzione implementa il parser a discesa ricorsiva in `expr_parser.h` ed `expr_parser.c`, appoggiandosi in `main.c` a un buffer statico allineato a `max_align_t` azzerato a ogni riga. La precedenza è codificata dalla catena da `p_or` fino a `p_prim`: i livelli binari usano cicli `while` per assicurare l'associatività a sinistra senza ricorsione sinistra, mentre `p_un` applica la ricorsione destra per i prefissi unari evitando che il punto esclamativo interferisca con l'operatore di disuguaglianza. In `p_prim`, parentesi e operatori unari controllano la profondità massima di 16 livelli, e gli identificatori distinguono booleani, variabili e chiamate con lista concatenata di argomenti allocata nell'arena. La funzione `imp_err` conserva soltanto il primo errore rilevato, e `parse_espressione_riga` verifica l'assenza di token residui dopo l'espressione. Errori frequenti sono invertire l'associatività usando ricorsione destra su sottrazioni e divisioni, accettare token finali superflui o dimenticare di allocare nell'arena anche i nodi argomento. È valida anche una variante basata su un lexer separato o array di argomenti nell'arena, purché mantenga precedenze, controllo di profondità e ripristino.

### 26.4 - Ambiente lessicale a catena su tabella hash opaca e valutatore sicuro con corto circuito

**main.c**

```c
#include <inttypes.h>
#include <stdckdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "tabella_hash.h"

typedef enum val_tipo { V_INT, V_BOOL } val_tipo_t;
typedef struct val { val_tipo_t tipo; union { int64_t i; bool b; } d; } val_t;
typedef struct env { tabella_hash_t *tab; struct env *genitore; size_t prof; } env_t;

static env_t *env_crea(env_t *gen) {
    env_t *e = malloc(sizeof(*e)); if (!e) { return nullptr; }
    e->tab = ht_crea(&(ht_config_t){.cap_iniziale = 4, .hash = ht_hash_stringa, .uguali = ht_uguali_stringa, .d_chiave = free, .d_valore = free});
    if (!e->tab) { free(e); return nullptr; }
    e->genitore = gen; e->prof = gen ? (gen->prof + 1) : 0; return e;
}
static void env_distruggi_catena(env_t *e) { while (e) { env_t *g = e->genitore; ht_distruggi(e->tab); free(e); e = g; } }
static val_t *env_get(const env_t *e, const char *nome) {
    for (; e; e = e->genitore) { val_t *v = ht_cerca(e->tab, nome); if (v) { return v; } }
    return nullptr;
}
static bool parsa_val(const char *s, val_t *out) {
    if (strcmp(s, "true") == 0) { *out = (val_t){.tipo = V_BOOL, .d.b = true}; return true; }
    if (strcmp(s, "false") == 0) { *out = (val_t){.tipo = V_BOOL, .d.b = false}; return true; }
    long long x = 0; char ex = '\0';
    if (sscanf(s, "%lld %c", &x, &ex) == 1) { *out = (val_t){.tipo = V_INT, .d.i = (int64_t)x}; return true; }
    return false;
}

int main(void) {
    env_t *cur = env_crea(nullptr); if (!cur) { return EXIT_FAILURE; }
    char riga[256], cmd[24], nome[48], tok[48], ex = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        long long a = 0, b = 0; val_t v = {};
        if (strcmp(cmd, "ENTER") == 0) {
            env_t *figlio = env_crea(cur); if (!figlio) { env_distruggi_catena(cur); return EXIT_FAILURE; }
            cur = figlio; printf("ENTER prof=%zu\n", cur->prof);
        } else if (strcmp(cmd, "LEAVE") == 0) {
            if (!cur->genitore) { printf("LEAVE: ERRORE_GLOBALE\n"); }
            else { env_t *g = cur->genitore; ht_distruggi(cur->tab); free(cur); cur = g; printf("LEAVE prof=%zu\n", cur->prof); }
        } else if (strcmp(cmd, "DEF") == 0 && sscanf(riga, "DEF %47s %47s %c", nome, tok, &ex) == 2 && parsa_val(tok, &v)) {
            if (ht_cerca(cur->tab, nome)) { printf("DEF %s: GIA_DEFINITA\n", nome); }
            else {
                char *k = strdup(nome); val_t *vp = malloc(sizeof(*vp));
                if (!k || !vp) { free(k); free(vp); env_distruggi_catena(cur); return EXIT_FAILURE; }
                *vp = v; if (ht_inserisci(cur->tab, k, vp) < 0) { free(k); free(vp); env_distruggi_catena(cur); return EXIT_FAILURE; }
                printf("DEF %s: OK\n", nome);
            }
        } else if (strcmp(cmd, "SET") == 0 && sscanf(riga, "SET %47s %47s %c", nome, tok, &ex) == 2 && parsa_val(tok, &v)) {
            val_t *es = env_get(cur, nome);
            if (!es) { printf("SET %s: NON_DICHIARATA\n", nome); } else { *es = v; printf("SET %s: OK\n", nome); }
        } else if (strcmp(cmd, "GET") == 0 && sscanf(riga, "GET %47s %c", nome, &ex) == 1) {
            val_t *es = env_get(cur, nome);
            if (!es) { printf("GET %s: NON_DICHIARATA\n", nome); }
            else if (es->tipo == V_INT) { printf("GET %s: %" PRId64 "\n", nome, es->d.i); }
            else { printf("GET %s: %s\n", nome, es->d.b ? "true" : "false"); }
        } else if (strcmp(cmd, "ADD") == 0 && sscanf(riga, "ADD %lld %lld %c", &a, &b, &ex) == 2) {
            int64_t r = 0; if (ckd_add(&r, (int64_t)a, (int64_t)b)) { printf("ADD: OVERFLOW\n"); } else { printf("ADD: %" PRId64 "\n", r); }
        } else if (strcmp(cmd, "DIV") == 0 && sscanf(riga, "DIV %lld %lld %c", &a, &b, &ex) == 2) {
            if (b == 0) { printf("DIV: DIV_ZERO\n"); } else if ((int64_t)a == INT64_MIN && b == -1) { printf("DIV: OVERFLOW\n"); }
            else { printf("DIV: %" PRId64 "\n", (int64_t)a / (int64_t)b); }
        } else if (strcmp(cmd, "SHORT_AND") == 0 && sscanf(riga, "SHORT_AND %47s %lld %lld %c", nome, &a, &b, &ex) == 3) {
            val_t *es = env_get(cur, nome);
            if (!es || es->tipo != V_BOOL) { printf("SHORT_AND: ERR_TIPO\n"); }
            else if (!es->d.b) { printf("SHORT_AND: false (corto_circuito)\n"); }
            else if (b == 0) { printf("SHORT_AND: DIV_ZERO\n"); }
            else if ((int64_t)a == INT64_MIN && b == -1) { printf("SHORT_AND: OVERFLOW\n"); }
            else { printf("SHORT_AND: %s\n", ((int64_t)a / (int64_t)b > 0) ? "true" : "false"); }
        } else { env_distruggi_catena(cur); return EXIT_FAILURE; }
    }
    env_distruggi_catena(cur);
    return EXIT_SUCCESS;
}
```

**tabella_hash.c**

```c
#include "tabella_hash.h"
#include <stdlib.h>
#include <string.h>

typedef struct nodo_ht { void *chiave, *valore; uint64_t hash; struct nodo_ht *prox; } nodo_ht_t;
struct tabella_hash { nodo_ht_t **secchi; size_t cap, len; ht_hash_fn hash; ht_uguali_fn uguali; ht_distruggi_fn dc, dv; };

static bool ht_rehash(tabella_hash_t *t, size_t ncap) {
    if (ncap == 0 || ncap > SIZE_MAX / sizeof(*t->secchi)) { return false; }
    nodo_ht_t **ns = malloc(ncap * sizeof(*ns)); if (!ns) { return false; }
    for (size_t i = 0; i < ncap; ++i) { ns[i] = nullptr; }
    for (size_t i = 0; i < t->cap; ++i) {
        for (nodo_ht_t *c = t->secchi[i], *p; c; c = p) { p = c->prox; size_t k = (size_t)(c->hash % ncap); c->prox = ns[k]; ns[k] = c; }
    }
    free(t->secchi); t->secchi = ns; t->cap = ncap; return true;
}
tabella_hash_t *ht_crea(const ht_config_t *cfg) {
    if (!cfg || !cfg->hash || !cfg->uguali) { return nullptr; }
    size_t cap = cfg->cap_iniziale ? cfg->cap_iniziale : 8;
    tabella_hash_t *t = malloc(sizeof(*t)); if (!t) { return nullptr; }
    t->secchi = malloc(cap * sizeof(*t->secchi)); if (!t->secchi) { free(t); return nullptr; }
    for (size_t i = 0; i < cap; ++i) { t->secchi[i] = nullptr; }
    t->cap = cap; t->len = 0; t->hash = cfg->hash; t->uguali = cfg->uguali; t->dc = cfg->d_chiave; t->dv = cfg->d_valore;
    return t;
}
void ht_distruggi(tabella_hash_t *t) {
    if (!t) { return; }
    for (size_t i = 0; i < t->cap; ++i) {
        for (nodo_ht_t *c = t->secchi[i], *p; c; c = p) { p = c->prox; if (t->dc) { t->dc(c->chiave); } if (t->dv) { t->dv(c->valore); } free(c); }
    }
    free(t->secchi); free(t);
}
int ht_inserisci(tabella_hash_t *t, void *chiave, void *valore) {
    if (!t || !chiave) { return -1; }
    uint64_t h = t->hash(chiave); size_t k = (size_t)(h % t->cap);
    for (nodo_ht_t *c = t->secchi[k]; c; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) {
            if (t->dv && c->valore != valore) { t->dv(c->valore); }
            c->valore = valore;
            if (t->dc && c->chiave != chiave) { t->dc(chiave); }
            return 0;
        }
    }
    if ((t->len + 1) * 4 > t->cap * 3) { if (!ht_rehash(t, t->cap * 2)) { return -1; } k = (size_t)(h % t->cap); }
    nodo_ht_t *n = malloc(sizeof(*n)); if (!n) { return -1; }
    *n = (nodo_ht_t){.chiave = chiave, .valore = valore, .hash = h, .prox = t->secchi[k]};
    t->secchi[k] = n; ++t->len; return 1;
}
void *ht_cerca(const tabella_hash_t *t, const void *chiave) {
    if (!t || !chiave) { return nullptr; }
    uint64_t h = t->hash(chiave); size_t k = (size_t)(h % t->cap);
    for (const nodo_ht_t *c = t->secchi[k]; c; c = c->prox) { if (c->hash == h && t->uguali(c->chiave, chiave)) { return c->valore; } }
    return nullptr;
}
uint64_t ht_hash_stringa(const void *chiave) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *p = chiave; *p != '\0'; ++p) { h ^= (uint64_t)(*p); h *= 1099511628211ULL; }
    return h;
}
bool ht_uguali_stringa(const void *a, const void *b) { return strcmp(a, b) == 0; }
```

**tabella_hash.h**

```c
#ifndef TABELLA_HASH_H
#define TABELLA_HASH_H

#include <stddef.h>
#include <stdint.h>

typedef struct tabella_hash tabella_hash_t;
typedef uint64_t (*ht_hash_fn)(const void *chiave);
typedef bool (*ht_uguali_fn)(const void *a, const void *b);
typedef void (*ht_distruggi_fn)(void *ptr);
typedef struct ht_config { size_t cap_iniziale; ht_hash_fn hash; ht_uguali_fn uguali; ht_distruggi_fn d_chiave; ht_distruggi_fn d_valore; } ht_config_t;

tabella_hash_t *ht_crea(const ht_config_t *cfg);
void ht_distruggi(tabella_hash_t *t);
int ht_inserisci(tabella_hash_t *t, void *chiave, void *valore);
void *ht_cerca(const tabella_hash_t *t, const void *chiave);
uint64_t ht_hash_stringa(const void *chiave);
bool ht_uguali_stringa(const void *a, const void *b);

#endif
```

La soluzione abbina il tipo opaco `tabella_hash_t` (`tabella_hash.h` e `tabella_hash.c`, con ridimensionamento al fattore di carico 0.75 e distruttori dedicati) alla catena di ambienti `env_t` in `main.c`. Ogni ambiente possiede chiavi testuali allocate con `strdup` e valori `val_t` sullo heap, liberati da `free` dentro `ht_distruggi`. Il comando `DEF` controlla i duplicati soltanto nella tabella locale consentendo l'oscuramento, mentre `SET` e `GET` risalgono la catena tramite `env_get`; `LEAVE` protegge l'ambito globale e `env_distruggi_catena` rilascia tutti gli ambiti ancora aperti a fine esecuzione. `ADD`, `DIV` e `SHORT_AND` evitano comportamenti indefiniti usando `ckd_add`, bloccando divisore zero e il caso limite con `INT64_MIN` e `-1`, e applicando la valutazione a corto circuito prima della divisione. Errori comuni sono cercare nella catena durante `DEF`, passare indirizzi sullo stack alla tabella, dimenticare il controllo su `INT64_MIN` o non liberare gli ambiti residui. Funzioni helper separate per `DEF` e `SET` o un'altra funzione di hash restano pienamente valide.

### 26.5 - Tabella di funzioni predefinite tramite puntatori a funzione e gestione sicura di chiamate ricorsive e cicli

**builtin.c**

```c
#include "builtin.h"
#include <stdckdint.h>
#include <stdio.h>
#include <string.h>

static bool err_fmt(char *err, size_t cap, const char *m) { snprintf(err, cap, "%s", m); return false; }

static bool fn_abs(const val_t *a, size_t n, val_t *out, char *err, size_t cap) {
    (void)n;
    if (a[0].tipo != VT_INT) { return err_fmt(err, cap, "tipo errato"); }
    if (a[0].d.i == INT64_MIN) { return err_fmt(err, cap, "overflow abs"); }
    *out = (val_t){.tipo = VT_INT, .d.i = (a[0].d.i < 0) ? -a[0].d.i : a[0].d.i};
    return true;
}
static bool fn_min(const val_t *a, size_t n, val_t *out, char *err, size_t cap) {
    (void)n;
    if (a[0].tipo != VT_INT || a[1].tipo != VT_INT) { return err_fmt(err, cap, "tipo errato"); }
    *out = (val_t){.tipo = VT_INT, .d.i = (a[0].d.i < a[1].d.i) ? a[0].d.i : a[1].d.i};
    return true;
}
static bool fn_max(const val_t *a, size_t n, val_t *out, char *err, size_t cap) {
    (void)n;
    if (a[0].tipo != VT_INT || a[1].tipo != VT_INT) { return err_fmt(err, cap, "tipo errato"); }
    *out = (val_t){.tipo = VT_INT, .d.i = (a[0].d.i > a[1].d.i) ? a[0].d.i : a[1].d.i};
    return true;
}
static bool fn_pot(const val_t *a, size_t n, val_t *out, char *err, size_t cap) {
    (void)n;
    if (a[0].tipo != VT_INT || a[1].tipo != VT_INT) { return err_fmt(err, cap, "tipo errato"); }
    if (a[1].d.i < 0) { return err_fmt(err, cap, "esponente negativo"); }
    int64_t ris = 1, base = a[0].d.i, esp = a[1].d.i;
    for (int64_t i = 0; i < esp; ++i) {
        if (ckd_mul(&ris, ris, base)) { return err_fmt(err, cap, "overflow pot"); }
    }
    *out = (val_t){.tipo = VT_INT, .d.i = ris};
    return true;
}
static bool fn_pari(const val_t *a, size_t n, val_t *out, char *err, size_t cap) {
    (void)n;
    if (a[0].tipo != VT_INT) { return err_fmt(err, cap, "tipo errato"); }
    *out = (val_t){.tipo = VT_BOOL, .d.b = (a[0].d.i % 2 == 0)};
    return true;
}

bool builtin_chiama(const char *nome, const val_t *args, size_t n, val_t *out, char *err, size_t cap) {
    static const builtin_voce_t TAB[] = {
        {"abs", 1, fn_abs}, {"min", 2, fn_min}, {"max", 2, fn_max}, {"pot", 2, fn_pot}, {"pari", 1, fn_pari}
    };
    for (size_t i = 0; i < sizeof(TAB) / sizeof(TAB[0]); ++i) {
        if (strcmp(TAB[i].nome, nome) == 0) {
            if (n != TAB[i].arita) { return err_fmt(err, cap, "arita errata"); }
            return TAB[i].fn(args, n, out, err, cap);
        }
    }
    return err_fmt(err, cap, "funzione sconosciuta");
}
```

**builtin.h**

```c
#ifndef BUILTIN_H
#define BUILTIN_H

#include <stddef.h>
#include <stdint.h>

typedef enum vtipo { VT_INT, VT_BOOL } vtipo_t;
typedef struct val { vtipo_t tipo; union { int64_t i; bool b; } d; } val_t;
typedef bool (*builtin_fn)(const val_t *args, size_t n, val_t *out, char *err, size_t err_cap);
typedef struct builtin_voce { const char *nome; size_t arita; builtin_fn fn; } builtin_voce_t;

bool builtin_chiama(const char *nome, const val_t *args, size_t n, val_t *out, char *err, size_t err_cap);

#endif
```

**main.c**

```c
#include <inttypes.h>
#include <stdckdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "builtin.h"

typedef struct cornice { int64_t arg; size_t prof; } cornice_t;
typedef struct stats_ric { size_t create, liberate, max_prof; } stats_ric_t;

static int fact_ric(int64_t n, size_t prof, stats_ric_t *st, int64_t *out) {
    cornice_t *c = malloc(sizeof(*c));
    if (!c) { return -3; }
    *c = (cornice_t){.arg = n, .prof = prof}; ++st->create;
    int esito = 0;
    if (prof > st->max_prof) { esito = -1; }
    else if (n <= 1) { *out = 1; }
    else {
        int64_t sub = 0;
        esito = fact_ric(n - 1, prof + 1, st, &sub);
        if (esito == 0 && ckd_mul(out, c->arg, sub)) { esito = -2; }
    }
    free(c); ++st->liberate;
    return esito;
}

static bool parsa_arg(const char *s, val_t *out) {
    if (strcmp(s, "true") == 0) { *out = (val_t){.tipo = VT_BOOL, .d.b = true}; return true; }
    if (strcmp(s, "false") == 0) { *out = (val_t){.tipo = VT_BOOL, .d.b = false}; return true; }
    long long v = 0; char ex = '\0';
    if (sscanf(s, "%lld %c", &v, &ex) == 1) { *out = (val_t){.tipo = VT_INT, .d.i = (int64_t)v}; return true; }
    return false;
}

int main(void) {
    char riga[256], cmd[24], nome[32];
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        if (strcmp(cmd, "CALL") == 0) {
            size_t na = 0; int pos = 0;
            if (sscanf(riga, "CALL %31s %zu%n", nome, &na, &pos) != 2 || na > 4) { return EXIT_FAILURE; }
            val_t args[4] = {}; const char *p = riga + pos;
            for (size_t i = 0; i < na; ++i) {
                char tok[48]; int av = 0;
                if (sscanf(p, "%47s%n", tok, &av) != 1 || !parsa_arg(tok, &args[i])) { return EXIT_FAILURE; }
                p += av;
            }
            val_t ris = {}; char err[64] = {};
            if (builtin_chiama(nome, args, na, &ris, err, sizeof(err))) {
                if (ris.tipo == VT_INT) { printf("CALL %s: %" PRId64 "\n", nome, ris.d.i); }
                else { printf("CALL %s: %s\n", nome, ris.d.b ? "true" : "false"); }
            } else { printf("CALL %s: ERRORE (%s)\n", nome, err); }
        } else if (strcmp(cmd, "FACT") == 0) {
            long long n = 0; size_t mp = 0; char ex = '\0';
            if (sscanf(riga, "FACT %lld %zu %c", &n, &mp, &ex) != 2) { return EXIT_FAILURE; }
            if (n < 0) { printf("FACT(%lld): ERR_ARG (cornici=0/0)\n", n); continue; }
            stats_ric_t st = {.max_prof = mp}; int64_t ris = 0;
            int e = fact_ric((int64_t)n, 1, &st, &ris);
            if (e == 0) { printf("FACT(%lld): %" PRId64 " (cornici=%zu/%zu)\n", n, ris, st.liberate, st.create); }
            else if (e == -1) { printf("FACT(%lld): ERR_PROFONDITA (cornici=%zu/%zu)\n", n, st.liberate, st.create); }
            else { printf("FACT(%lld): ERR_OVERFLOW (cornici=%zu/%zu)\n", n, st.liberate, st.create); }
        } else if (strcmp(cmd, "WHILE_SUM") == 0) {
            long long n = 0; size_t mp = 0; char ex = '\0';
            if (sscanf(riga, "WHILE_SUM %lld %zu %c", &n, &mp, &ex) != 2 || n < 0) { return EXIT_FAILURE; }
            int64_t i = 1, somma = 0; size_t passi = 0; int err = 0;
            while (i <= (int64_t)n) {
                if (passi >= mp) { err = 1; break; }
                ++passi;
                if (ckd_add(&somma, somma, i)) { err = 2; break; }
                ++i;
            }
            if (err == 0) { printf("WHILE_SUM(%lld): %" PRId64 " (passi=%zu)\n", n, somma, passi); }
            else if (err == 1) { printf("WHILE_SUM(%lld): ERR_PASSI (passi=%zu)\n", n, passi); }
            else { printf("WHILE_SUM(%lld): ERR_OVERFLOW (passi=%zu)\n", n, passi); }
        } else { return EXIT_FAILURE; }
    }
    return EXIT_SUCCESS;
}
```

La soluzione usa in `builtin.h` e `builtin.c` una tabella statica di `builtin_voce_t` che associa nomi, arità e puntatori a funzione di tipo `builtin_fn`. `builtin_chiama` centralizza la ricerca del nome e il controllo dell'arità prima di invocare la funzione, la quale verifica il tipo dei valori nell'unione etichettata e i casi limite (`INT64_MIN` in `fn_abs`, esponente negativo e `ckd_mul` in `fn_pot`, con esponente nullo che restituisce uno). In `main.c`, `fact_ric` alloca una `cornice_t` per chiamata, controlla `max_prof` e applica `ckd_mul` al ritorno, convergendo sempre verso l'unico `free` finale così da bilanciare `create` e `liberate` anche su errore; `WHILE_SUM` verifica il limite dei passi prima di ogni addizione controllata. Errori frequenti sono negare `INT64_MIN` senza controllo, omettere la verifica di tipo, uscire in anticipo da `fact_ric` lasciando perdite di memoria o eseguire un passo in più nel ciclo. Varianti con elevamento a potenza binario o ricerca binaria nella tabella sono valide se rispettano vincoli e contatori.

### 26.6 - Interprete completo per il linguaggio MiniL su più file con suite di test automatici

**arena.c**

```c
#include "arena.h"
#include <stdckdint.h>
#include <stdlib.h>
#include <string.h>

bool arena_crea(arena_t *a, size_t cap) {
    if (a == nullptr || cap == 0) {
        return false;
    }
    a->buf = malloc(cap);
    if (a->buf == nullptr) {
        return false;
    }
    a->cap = cap;
    a->usati = 0;
    return true;
}

void arena_distruggi(arena_t *a) {
    if (a != nullptr) {
        free(a->buf);
        a->buf = nullptr;
        a->cap = 0;
        a->usati = 0;
    }
}

void *arena_alloca(arena_t *a, size_t dim) {
    if (a == nullptr || a->buf == nullptr || dim == 0) {
        return nullptr;
    }
    size_t allin = alignof(max_align_t);
    size_t somma = 0, fine = 0;
    if (ckd_add(&somma, a->usati, allin - 1)) {
        return nullptr;
    }
    size_t ini = somma & ~(allin - 1);
    if (ckd_add(&fine, ini, dim) || fine > a->cap) {
        return nullptr;
    }
    a->usati = fine;
    return a->buf + ini;
}

char *arena_copia_str(arena_t *a, const char *s, size_t len) {
    size_t tot = 0;
    if (ckd_add(&tot, len, 1)) {
        return nullptr;
    }
    char *dst = arena_alloca(a, tot);
    if (dst == nullptr) {
        return nullptr;
    }
    if (len > 0) {
        memcpy(dst, s, len);
    }
    dst[len] = '\0';
    return dst;
}
```

**arena.h**

```c
#ifndef ARENA_H
#define ARENA_H

#include <stddef.h>

typedef struct arena {
    unsigned char *buf;
    size_t cap;
    size_t usati;
} arena_t;

bool arena_crea(arena_t *a, size_t cap);
void arena_distruggi(arena_t *a);
void *arena_alloca(arena_t *a, size_t dim);
char *arena_copia_str(arena_t *a, const char *s, size_t len);

#endif
```

**eval.c**

```c
#include "eval.h"
#include <stdckdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "arena.h"
#include "parser.h"
#include "tabella_hash.h"

static constexpr size_t MAX_PROF_CHIAMATE = 64;
static constexpr size_t MAX_PASSI = 10000;

typedef struct ambiente {
    tabella_hash_t *var;
    struct ambiente *genitore;
} ambiente_t;

typedef valore_t (*builtin_fn)(const valore_t *args, size_t n, size_t r, size_t c, errore_t *err);

typedef struct funzione {
    bool predefinita;
    size_t arita;
    union {
        const nodo_t *decl;
        builtin_fn fn;
    } d;
} funzione_t;

typedef struct stato_eval {
    ambiente_t *globale;
    tabella_hash_t *funzioni;
    out_buf_t *out;
    errore_t *err;
    size_t prof;
    size_t passi;
    bool in_ritorno;
    valore_t val_ritorno;
} stato_eval_t;

static ambiente_t *env_crea(ambiente_t *gen) {
    ambiente_t *e = malloc(sizeof(*e));
    if (e == nullptr) { return nullptr; }
    e->var = ht_crea(&(ht_config_t){.cap_iniziale = 8, .hash = ht_hash_stringa, .uguali = ht_uguali_stringa, .distruggi_chiave = free, .distruggi_valore = free});
    if (e->var == nullptr) { free(e); return nullptr; }
    e->genitore = gen;
    return e;
}

static void env_distruggi(ambiente_t *e) {
    if (e != nullptr) { ht_distruggi(e->var); free(e); }
}

static valore_t *env_cerca(const ambiente_t *e, const char *nome) {
    for (; e != nullptr; e = e->genitore) {
        valore_t *v = ht_cerca(e->var, nome);
        if (v != nullptr) { return v; }
    }
    return nullptr;
}

static bool env_def(ambiente_t *e, const char *nome, valore_t v, size_t r, size_t c, errore_t *err) {
    if (ht_cerca(e->var, nome) != nullptr) {
        errore_imposta(err, r, c, "variabile gia definita");
        return false;
    }
    char *k = strdup(nome);
    valore_t *vp = malloc(sizeof(*vp));
    if (k == nullptr || vp == nullptr) {
        free(k); free(vp);
        errore_imposta(err, r, c, "memoria esaurita");
        return false;
    }
    *vp = v;
    if (ht_inserisci(e->var, k, vp) < 0) {
        free(k); free(vp);
        errore_imposta(err, r, c, "memoria esaurita");
        return false;
    }
    return true;
}

static void out_appendi(out_buf_t *o, const char *s) {
    size_t n = strlen(s);
    if (o->len + n + 2 < sizeof(o->dati)) {
        memcpy(o->dati + o->len, s, n);
        o->len += n;
        o->dati[o->len++] = '\n';
        o->dati[o->len] = '\0';
    }
}

static valore_t bi_abs(const valore_t *a, size_t n, size_t r, size_t c, errore_t *err) {
    (void)n;
    if (a[0].tipo != VAL_INT) { errore_imposta(err, r, c, "abs richiede intero"); return val_nullo(); }
    if (a[0].d.i == INT64_MIN) { errore_imposta(err, r, c, "overflow intero"); return val_nullo(); }
    return val_int((a[0].d.i < 0) ? -a[0].d.i : a[0].d.i);
}

static valore_t bi_min(const valore_t *a, size_t n, size_t r, size_t c, errore_t *err) {
    (void)n;
    if (a[0].tipo != VAL_INT || a[1].tipo != VAL_INT) { errore_imposta(err, r, c, "min richiede interi"); return val_nullo(); }
    return val_int((a[0].d.i < a[1].d.i) ? a[0].d.i : a[1].d.i);
}

static valore_t bi_max(const valore_t *a, size_t n, size_t r, size_t c, errore_t *err) {
    (void)n;
    if (a[0].tipo != VAL_INT || a[1].tipo != VAL_INT) { errore_imposta(err, r, c, "max richiede interi"); return val_nullo(); }
    return val_int((a[0].d.i > a[1].d.i) ? a[0].d.i : a[1].d.i);
}

static valore_t bi_pot(const valore_t *a, size_t n, size_t r, size_t c, errore_t *err) {
    (void)n;
    if (a[0].tipo != VAL_INT || a[1].tipo != VAL_INT) { errore_imposta(err, r, c, "pot richiede interi"); return val_nullo(); }
    if (a[1].d.i < 0) { errore_imposta(err, r, c, "esponente negativo"); return val_nullo(); }
    int64_t ris = 1;
    for (int64_t i = 0; i < a[1].d.i; ++i) {
        if (ckd_mul(&ris, ris, a[0].d.i)) { errore_imposta(err, r, c, "overflow intero"); return val_nullo(); }
    }
    return val_int(ris);
}

static bool registra_builtin(tabella_hash_t *ft, const char *nome, size_t arita, builtin_fn fn) {
    char *k = strdup(nome);
    funzione_t *f = malloc(sizeof(*f));
    if (k == nullptr || f == nullptr) { free(k); free(f); return false; }
    *f = (funzione_t){.predefinita = true, .arita = arita, .d.fn = fn};
    if (ht_inserisci(ft, k, f) < 0) { free(k); free(f); return false; }
    return true;
}

static void esegui_blocco(stato_eval_t *st, const nodo_t *blocco, ambiente_t *env);

static valore_t valuta_expr(stato_eval_t *st, const nodo_t *n, ambiente_t *env) {
    if (st->err->attivo) { return val_nullo(); }
    switch (n->tipo) {
        case AST_INT: return val_int(n->d.val_int);
        case AST_BOOL: return val_bool(n->d.val_bool);
        case AST_VAR: {
            valore_t *v = env_cerca(env, n->d.nome);
            if (v == nullptr) { errore_imposta(st->err, n->riga, n->col, "variabile non dichiarata"); return val_nullo(); }
            return *v;
        }
        case AST_UNARIO: {
            valore_t x = valuta_expr(st, n->d.unario.x, env);
            if (st->err->attivo) { return val_nullo(); }
            if (n->d.unario.op == OP_NEG) {
                if (x.tipo != VAL_INT) { errore_imposta(st->err, n->riga, n->col, "tipo errato per '-'"); return val_nullo(); }
                if (x.d.i == INT64_MIN) { errore_imposta(st->err, n->riga, n->col, "overflow intero"); return val_nullo(); }
                return val_int(-x.d.i);
            }
            if (x.tipo != VAL_BOOL) { errore_imposta(st->err, n->riga, n->col, "tipo errato per '!'"); return val_nullo(); }
            return val_bool(!x.d.b);
        }
        case AST_BINARIO: {
            op_tipo_t op = n->d.binario.op;
            valore_t a = valuta_expr(st, n->d.binario.sx, env);
            if (st->err->attivo) { return val_nullo(); }
            if (op == OP_AND || op == OP_OR) {
                if (a.tipo != VAL_BOOL) { errore_imposta(st->err, n->riga, n->col, "operatore logico richiede bool"); return val_nullo(); }
                if (op == OP_AND && !a.d.b) { return val_bool(false); }
                if (op == OP_OR && a.d.b) { return val_bool(true); }
                valore_t b = valuta_expr(st, n->d.binario.dx, env);
                if (st->err->attivo) { return val_nullo(); }
                if (b.tipo != VAL_BOOL) { errore_imposta(st->err, n->riga, n->col, "operatore logico richiede bool"); return val_nullo(); }
                return val_bool(b.d.b);
            }
            valore_t b = valuta_expr(st, n->d.binario.dx, env);
            if (st->err->attivo) { return val_nullo(); }
            if (op == OP_EQ || op == OP_NEQ) {
                if (a.tipo != b.tipo) { errore_imposta(st->err, n->riga, n->col, "confronto tra tipi diversi"); return val_nullo(); }
                bool eq = (a.tipo == VAL_INT) ? (a.d.i == b.d.i) : ((a.tipo == VAL_BOOL) ? (a.d.b == b.d.b) : true);
                return val_bool((op == OP_EQ) ? eq : !eq);
            }
            if (a.tipo != VAL_INT || b.tipo != VAL_INT) { errore_imposta(st->err, n->riga, n->col, "operazione richiede interi"); return val_nullo(); }
            int64_t r = 0;
            if (op == OP_PIU) { if (ckd_add(&r, a.d.i, b.d.i)) { errore_imposta(st->err, n->riga, n->col, "overflow intero"); } return val_int(r); }
            if (op == OP_MENO) { if (ckd_sub(&r, a.d.i, b.d.i)) { errore_imposta(st->err, n->riga, n->col, "overflow intero"); } return val_int(r); }
            if (op == OP_PER) { if (ckd_mul(&r, a.d.i, b.d.i)) { errore_imposta(st->err, n->riga, n->col, "overflow intero"); } return val_int(r); }
            if (op == OP_DIV || op == OP_MOD) {
                if (b.d.i == 0) { errore_imposta(st->err, n->riga, n->col, "divisione per zero"); return val_nullo(); }
                if (a.d.i == INT64_MIN && b.d.i == -1) { errore_imposta(st->err, n->riga, n->col, "overflow intero"); return val_nullo(); }
                return val_int((op == OP_DIV) ? (a.d.i / b.d.i) : (a.d.i % b.d.i));
            }
            if (op == OP_LT) { return val_bool(a.d.i < b.d.i); }
            if (op == OP_LE) { return val_bool(a.d.i <= b.d.i); }
            if (op == OP_GT) { return val_bool(a.d.i > b.d.i); }
            return val_bool(a.d.i >= b.d.i);
        }
        case AST_CHIAMATA: {
            funzione_t *fn = ht_cerca(st->funzioni, n->d.chiamata.nome);
            if (fn == nullptr) { errore_imposta(st->err, n->riga, n->col, "funzione non definita"); return val_nullo(); }
            if (n->d.chiamata.n_args != fn->arita) { errore_imposta(st->err, n->riga, n->col, "numero di argomenti errato"); return val_nullo(); }
            valore_t args[8] = {};
            if (fn->arita > 8) { errore_imposta(st->err, n->riga, n->col, "troppi argomenti"); return val_nullo(); }
            size_t idx = 0;
            for (const arg_t *g = n->d.chiamata.args; g != nullptr; g = g->prox) {
                args[idx++] = valuta_expr(st, g->expr, env);
                if (st->err->attivo) { return val_nullo(); }
            }
            if (fn->predefinita) {
                return fn->d.fn(args, fn->arita, n->riga, n->col, st->err);
            }
            if (st->prof >= MAX_PROF_CHIAMATE) { errore_imposta(st->err, n->riga, n->col, "profondita chiamate eccessiva"); return val_nullo(); }
            ambiente_t *locale = env_crea(st->globale);
            if (locale == nullptr) { errore_imposta(st->err, n->riga, n->col, "memoria esaurita"); return val_nullo(); }
            idx = 0;
            for (const param_t *pm = fn->d.decl->d.fn.params; pm != nullptr; pm = pm->prox) {
                if (!env_def(locale, pm->nome, args[idx++], n->riga, n->col, st->err)) { env_distruggi(locale); return val_nullo(); }
            }
            ++st->prof;
            esegui_blocco(st, fn->d.decl->d.fn.corpo, locale);
            --st->prof;
            valore_t ris = st->in_ritorno ? st->val_ritorno : val_nullo();
            st->in_ritorno = false;
            st->val_ritorno = val_nullo();
            env_distruggi(locale);
            return ris;
        }
        default: return val_nullo();
    }
}

static void esegui_stmt(stato_eval_t *st, const nodo_t *n, ambiente_t *env) {
    if (st->err->attivo || st->in_ritorno) { return; }
    if (++st->passi > MAX_PASSI) { errore_imposta(st->err, n->riga, n->col, "limite passi superato"); return; }
    switch (n->tipo) {
        case AST_DECL_VAR: {
            valore_t v = valuta_expr(st, n->d.var_stmt.expr, env);
            if (!st->err->attivo) { env_def(env, n->d.var_stmt.nome, v, n->riga, n->col, st->err); }
            break;
        }
        case AST_ASS: {
            valore_t v = valuta_expr(st, n->d.var_stmt.expr, env);
            if (st->err->attivo) { break; }
            valore_t *es = env_cerca(env, n->d.var_stmt.nome);
            if (es == nullptr) { errore_imposta(st->err, n->riga, n->col, "variabile non dichiarata"); }
            else { *es = v; }
            break;
        }
        case AST_STAMPA: {
            valore_t v = valuta_expr(st, n->d.expr, env);
            if (!st->err->attivo) { char buf[64]; val_formatta(v, buf, sizeof(buf)); out_appendi(st->out, buf); }
            break;
        }
        case AST_IF: {
            valore_t c = valuta_expr(st, n->d.sel.cond, env);
            if (st->err->attivo) { break; }
            if (c.tipo != VAL_BOOL) { errore_imposta(st->err, n->riga, n->col, "condizione if richiede bool"); break; }
            const nodo_t *ramo = c.d.b ? n->d.sel.ramo_v : n->d.sel.ramo_f;
            if (ramo != nullptr) {
                if (ramo->tipo == AST_BLOCCO) {
                    ambiente_t *sub = env_crea(env);
                    if (sub == nullptr) { errore_imposta(st->err, n->riga, n->col, "memoria esaurita"); break; }
                    esegui_blocco(st, ramo, sub);
                    env_distruggi(sub);
                } else {
                    esegui_stmt(st, ramo, env);
                }
            }
            break;
        }
        case AST_WHILE: {
            while (!st->err->attivo && !st->in_ritorno) {
                valore_t c = valuta_expr(st, n->d.ciclo.cond, env);
                if (st->err->attivo) { break; }
                if (c.tipo != VAL_BOOL) { errore_imposta(st->err, n->riga, n->col, "condizione while richiede bool"); break; }
                if (!c.d.b) { break; }
                ambiente_t *sub = env_crea(env);
                if (sub == nullptr) { errore_imposta(st->err, n->riga, n->col, "memoria esaurita"); break; }
                esegui_blocco(st, n->d.ciclo.corpo, sub);
                env_distruggi(sub);
            }
            break;
        }
        case AST_FN: {
            char *k = strdup(n->d.fn.nome);
            funzione_t *f = malloc(sizeof(*f));
            if (k == nullptr || f == nullptr) { free(k); free(f); errore_imposta(st->err, n->riga, n->col, "memoria esaurita"); break; }
            *f = (funzione_t){.predefinita = false, .arita = n->d.fn.n_params, .d.decl = n};
            if (ht_inserisci(st->funzioni, k, f) < 0) { free(k); free(f); errore_imposta(st->err, n->riga, n->col, "memoria esaurita"); }
            break;
        }
        case AST_RETURN: {
            if (st->prof == 0) { errore_imposta(st->err, n->riga, n->col, "return fuori da funzione"); break; }
            valore_t v = (n->d.expr != nullptr) ? valuta_expr(st, n->d.expr, env) : val_nullo();
            if (!st->err->attivo) { st->in_ritorno = true; st->val_ritorno = v; }
            break;
        }
        case AST_EXPR_STMT: (void)valuta_expr(st, n->d.expr, env); break;
        default: break;
    }
}

static void esegui_blocco(stato_eval_t *st, const nodo_t *blocco, ambiente_t *env) {
    for (const nodo_t *s = blocco->d.lista; s != nullptr && !st->err->attivo && !st->in_ritorno; s = s->prox) {
        esegui_stmt(st, s, env);
    }
}

bool minil_esegui(const char *sorgente, out_buf_t *out, errore_t *err) {
    *out = (out_buf_t){};
    *err = (errore_t){};
    arena_t arena = {};
    ambiente_t *globale = nullptr;
    tabella_hash_t *funzioni = nullptr;
    bool ok = false;
    if (!arena_crea(&arena, 65536)) { errore_imposta(err, 1, 1, "memoria arena esaurita"); goto cleanup; }
    nodo_t *prog = parse_programma(&arena, sorgente, err);
    if (prog == nullptr) { goto cleanup; }
    globale = env_crea(nullptr);
    funzioni = ht_crea(&(ht_config_t){.cap_iniziale = 16, .hash = ht_hash_stringa, .uguali = ht_uguali_stringa, .distruggi_chiave = free, .distruggi_valore = free});
    if (globale == nullptr || funzioni == nullptr) { errore_imposta(err, 1, 1, "memoria esaurita"); goto cleanup; }
    if (!registra_builtin(funzioni, "abs", 1, bi_abs) || !registra_builtin(funzioni, "min", 2, bi_min) ||
        !registra_builtin(funzioni, "max", 2, bi_max) || !registra_builtin(funzioni, "pot", 2, bi_pot)) {
        errore_imposta(err, 1, 1, "memoria esaurita");
        goto cleanup;
    }
    stato_eval_t st = {.globale = globale, .funzioni = funzioni, .out = out, .err = err};
    esegui_blocco(&st, prog, globale);
    ok = !err->attivo;
cleanup:
    ht_distruggi(funzioni);
    env_distruggi(globale);
    arena_distruggi(&arena);
    return ok;
}
```

**eval.h**

```c
#ifndef EVAL_H
#define EVAL_H

#include <stddef.h>
#include "valore.h"

typedef struct out_buf {
    char dati[2048];
    size_t len;
} out_buf_t;

bool minil_esegui(const char *sorgente, out_buf_t *out, errore_t *err);

#endif
```

**lexer.c**

```c
#include "lexer.h"
#include <ctype.h>
#include <stdckdint.h>
#include <string.h>

void lexer_init(lexer_t *lx, const char *src) {
    *lx = (lexer_t){.src = src, .pos = 0, .riga = 1, .col = 1};
}

static char avanza(lexer_t *lx) {
    char c = lx->src[lx->pos++];
    if (c == '\n') { ++lx->riga; lx->col = 1; } else { ++lx->col; }
    return c;
}

static void salta_spazi(lexer_t *lx) {
    while (true) {
        char c = lx->src[lx->pos];
        if (c != '\0' && isspace((unsigned char)c)) {
            avanza(lx);
        } else if (c == '/' && lx->src[lx->pos + 1] == '/') {
            while (lx->src[lx->pos] != '\0' && lx->src[lx->pos] != '\n') { avanza(lx); }
        } else {
            break;
        }
    }
}

static tok_tipo_t cerca_kw(const char *s, size_t n) {
    static const struct { const char *kw; tok_tipo_t t; } KW[] = {
        {"var", TOK_VAR}, {"if", TOK_IF}, {"else", TOK_ELSE}, {"while", TOK_WHILE},
        {"fn", TOK_FN}, {"return", TOK_RETURN}, {"stampa", TOK_STAMPA}, {"true", TOK_TRUE}, {"false", TOK_FALSE}
    };
    for (size_t i = 0; i < sizeof(KW) / sizeof(KW[0]); ++i) {
        if (strlen(KW[i].kw) == n && strncmp(s, KW[i].kw, n) == 0) { return KW[i].t; }
    }
    return TOK_IDENT;
}

token_t lexer_prossimo(lexer_t *lx) {
    salta_spazi(lx);
    size_t r = lx->riga, col = lx->col, start = lx->pos;
    char c = lx->src[lx->pos];
    if (c == '\0') { return (token_t){.tipo = TOK_EOF, .riga = r, .col = col}; }
    if (isalpha((unsigned char)c) || c == '_') {
        while (isalnum((unsigned char)lx->src[lx->pos]) || lx->src[lx->pos] == '_') { avanza(lx); }
        size_t n = lx->pos - start;
        return (token_t){.tipo = cerca_kw(lx->src + start, n), .inizio = lx->src + start, .len = n, .riga = r, .col = col};
    }
    if (isdigit((unsigned char)c)) {
        int64_t val = 0; bool ovf = false;
        while (isdigit((unsigned char)lx->src[lx->pos])) {
            int64_t d = (int64_t)(avanza(lx) - '0');
            if (!ovf && (ckd_mul(&val, val, 10) || ckd_add(&val, val, d))) { ovf = true; }
        }
        if (ovf) { return (token_t){.tipo = TOK_ERR, .inizio = "overflow intero", .riga = r, .col = col}; }
        return (token_t){.tipo = TOK_INT, .inizio = lx->src + start, .len = lx->pos - start, .val_int = val, .riga = r, .col = col};
    }
    avanza(lx);
    char p = lx->src[lx->pos];
    if (c == '=' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_EQ, .riga = r, .col = col}; }
    if (c == '!' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_NEQ, .riga = r, .col = col}; }
    if (c == '<' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_LE, .riga = r, .col = col}; }
    if (c == '>' && p == '=') { avanza(lx); return (token_t){.tipo = TOK_GE, .riga = r, .col = col}; }
    if (c == '&' && p == '&') { avanza(lx); return (token_t){.tipo = TOK_AND, .riga = r, .col = col}; }
    if (c == '|' && p == '|') { avanza(lx); return (token_t){.tipo = TOK_OR, .riga = r, .col = col}; }
    tok_tipo_t st = TOK_ERR;
    switch (c) {
        case '+': st = TOK_PIU; break; case '-': st = TOK_MENO; break; case '*': st = TOK_PER; break;
        case '/': st = TOK_DIV; break; case '%': st = TOK_MOD; break; case '!': st = TOK_BANG; break;
        case '=': st = TOK_ASS; break; case '<': st = TOK_LT; break; case '>': st = TOK_GT; break;
        case '(': st = TOK_TONDA_A; break; case ')': st = TOK_TONDA_C; break;
        case '{': st = TOK_GRAFFA_A; break; case '}': st = TOK_GRAFFA_C; break;
        case ',': st = TOK_VIRG; break; case ';': st = TOK_PV; break;
        default: return (token_t){.tipo = TOK_ERR, .inizio = "carattere non valido", .riga = r, .col = col};
    }
    return (token_t){.tipo = st, .riga = r, .col = col};
}
```

**lexer.h**

```c
#ifndef LEXER_H
#define LEXER_H

#include <stddef.h>
#include <stdint.h>

typedef enum tok_tipo {
    TOK_EOF, TOK_ERR, TOK_INT, TOK_IDENT,
    TOK_VAR, TOK_IF, TOK_ELSE, TOK_WHILE, TOK_FN, TOK_RETURN, TOK_STAMPA, TOK_TRUE, TOK_FALSE,
    TOK_PIU, TOK_MENO, TOK_PER, TOK_DIV, TOK_MOD, TOK_BANG,
    TOK_ASS, TOK_EQ, TOK_NEQ, TOK_LT, TOK_LE, TOK_GT, TOK_GE, TOK_AND, TOK_OR,
    TOK_TONDA_A, TOK_TONDA_C, TOK_GRAFFA_A, TOK_GRAFFA_C, TOK_VIRG, TOK_PV
} tok_tipo_t;

typedef struct token {
    tok_tipo_t tipo;
    const char *inizio;
    size_t len;
    int64_t val_int;
    size_t riga, col;
} token_t;

typedef struct lexer { const char *src; size_t pos, riga, col; } lexer_t;

void lexer_init(lexer_t *lx, const char *src);
token_t lexer_prossimo(lexer_t *lx);

#endif
```

**main.c**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "eval.h"
#include "test_fw.h"

static void t_aritmetica(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    T_VERO(c, minil_esegui("stampa 10 - 3 - 2; stampa 2 + 3 * 4; stampa -(1 + 2) * 3;", &o, &e));
    T_EQ_STR(c, "5\n14\n-9\n", o.dati);
}
static void t_variabili(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    const char *s = "var x = 10; var y = 1; if (true) { var x = 99; y = 2; stampa x; } stampa x; stampa y;";
    T_VERO(c, minil_esegui(s, &o, &e));
    T_EQ_STR(c, "99\n10\n2\n", o.dati);
}
static void t_booleani(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    const char *s = "var x = 0; stampa (x != 0 && 10 / x > 1); stampa (x == 0 || 10 / x > 1); stampa !false;";
    T_VERO(c, minil_esegui(s, &o, &e));
    T_EQ_STR(c, "false\ntrue\ntrue\n", o.dati);
}
static void t_flusso(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    const char *s = "var a = 54; var b = 24; while (b != 0) { var r = a % b; a = b; b = r; } if (a == 6) { stampa a; } else { stampa 0; }";
    T_VERO(c, minil_esegui(s, &o, &e));
    T_EQ_STR(c, "6\n", o.dati);
}
static void t_ricorsione(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    const char *s = "fn fib(n) { if (n <= 1) { return n; } return fib(n - 1) + fib(n - 2); } stampa fib(7); stampa fib(10);";
    T_VERO(c, minil_esegui(s, &o, &e));
    T_EQ_STR(c, "13\n55\n", o.dati);
}
static void t_builtin(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    const char *s = "stampa abs(-15); stampa min(4, 9); stampa max(4, 9); stampa pot(3, 4);";
    T_VERO(c, minil_esegui(s, &o, &e));
    T_EQ_STR(c, "15\n4\n9\n81\n", o.dati);
}
static void t_err_sintassi(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    T_VERO(c, !minil_esegui("var x = @;", &o, &e));
    T_VERO(c, !minil_esegui("var x = (1 + 2;", &o, &e));
    T_VERO(c, !minil_esegui("var x = 99999999999999999999;", &o, &e));
}
static void t_err_runtime(test_ctx_t *c) {
    out_buf_t o; errore_t e;
    T_VERO(c, !minil_esegui("stampa 5 / 0;", &o, &e));
    T_VERO(c, !minil_esegui("stampa 9223372036854775807 + 1;", &o, &e));
    T_VERO(c, !minil_esegui("if (1) { stampa 0; }", &o, &e));
    T_VERO(c, !minil_esegui("stampa ignota;", &o, &e));
    T_VERO(c, !minil_esegui("stampa abs(1, 2);", &o, &e));
    T_VERO(c, !minil_esegui("while (true) { var k = 1; }", &o, &e));
}

static void esegui_suite(void) {
    static const caso_test_t SUITE[] = {
        {"aritmetica_precedenza", t_aritmetica}, {"variabili_ambiti", t_variabili},
        {"booleani_corto_circuito", t_booleani}, {"if_else_while_mcd", t_flusso},
        {"funzioni_ricorsive", t_ricorsione}, {"funzioni_predefinite", t_builtin},
        {"errori_lessicali_sintattici", t_err_sintassi}, {"errori_esecuzione", t_err_runtime}
    };
    test_ctx_t ctx = {};
    for (size_t i = 0; i < sizeof(SUITE) / sizeof(SUITE[0]); ++i) { test_esegui(&ctx, &SUITE[i]); }
    printf("RIEPILOGO: test=%zu/%zu falliti=%zu\n", ctx.superati, ctx.eseguiti, ctx.falliti);
}

int main(void) {
    char riga[256], cmd[24], extra = '\0';
    while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
        if (sscanf(riga, "%23s", cmd) != 1) { continue; }
        if (strcmp(cmd, "RUN_TESTS") == 0 && sscanf(riga, "RUN_TESTS %c", &extra) != 1) {
            esegui_suite();
        } else if (strcmp(cmd, "EXEC") == 0 && sscanf(riga, "EXEC %c", &extra) != 1) {
            char src[4096] = {}; size_t tot = 0;
            while (fgets(riga, (int)sizeof(riga), stdin) != nullptr) {
                if (sscanf(riga, "%23s %c", cmd, &extra) == 1 && strcmp(cmd, "END") == 0) { break; }
                size_t n = strlen(riga);
                if (tot + n >= sizeof(src)) { return EXIT_FAILURE; }
                memcpy(src + tot, riga, n); tot += n;
            }
            src[tot] = '\0';
            out_buf_t out = {}; errore_t err = {};
            if (minil_esegui(src, &out, &err)) {
                printf("--- OUTPUT ---\n%s--- OK ---\n", out.dati);
            } else {
                printf("--- ERRORE %zu:%zu: %s ---\n", err.riga, err.col, err.msg);
            }
        } else {
            fprintf(stderr, "Errore: comando non valido.\n");
            return EXIT_FAILURE;
        }
    }
    return EXIT_SUCCESS;
}
```

**parser.c**

```c
#include "parser.h"
#include "lexer.h"

static constexpr size_t MAX_PROF_PARSE = 32;

typedef struct parser {
    arena_t *a;
    lexer_t lx;
    token_t cur;
    token_t prox;
    size_t prof;
    errore_t *err;
} parser_t;

static void avanza(parser_t *p) {
    p->cur = p->prox;
    if (p->cur.tipo == TOK_ERR) {
        errore_imposta(p->err, p->cur.riga, p->cur.col, p->cur.inizio);
    }
    p->prox = lexer_prossimo(&p->lx);
}

static bool accetta(parser_t *p, tok_tipo_t t) {
    if (p->cur.tipo == t) { avanza(p); return true; }
    return false;
}

static bool attendi(parser_t *p, tok_tipo_t t, const char *msg) {
    if (p->cur.tipo == t) { avanza(p); return true; }
    errore_imposta(p->err, p->cur.riga, p->cur.col, msg);
    return false;
}

static nodo_t *nuovo_nodo(parser_t *p, ast_tipo_t tipo, size_t r, size_t c) {
    nodo_t *n = arena_alloca(p->a, sizeof(*n));
    if (n == nullptr) {
        errore_imposta(p->err, r, c, "arena AST esaurita");
        return nullptr;
    }
    *n = (nodo_t){.tipo = tipo, .riga = r, .col = c};
    return n;
}

static nodo_t *p_expr(parser_t *p);
static nodo_t *p_stmt(parser_t *p);

static nodo_t *p_blocco(parser_t *p) {
    size_t r = p->cur.riga, c = p->cur.col;
    if (!attendi(p, TOK_GRAFFA_A, "attesa '{'")) { return nullptr; }
    nodo_t *b = nuovo_nodo(p, AST_BLOCCO, r, c);
    if (b == nullptr) { return nullptr; }
    nodo_t **coda = &b->d.lista;
    while (!p->err->attivo && p->cur.tipo != TOK_GRAFFA_C && p->cur.tipo != TOK_EOF) {
        nodo_t *st = p_stmt(p);
        if (st == nullptr) { return nullptr; }
        *coda = st;
        coda = &st->prox;
    }
    if (!attendi(p, TOK_GRAFFA_C, "attesa '}'")) { return nullptr; }
    return b;
}

static nodo_t *p_prim(parser_t *p) {
    token_t t = p->cur;
    if (t.tipo == TOK_INT) {
        avanza(p);
        nodo_t *n = nuovo_nodo(p, AST_INT, t.riga, t.col);
        if (n != nullptr) { n->d.val_int = t.val_int; }
        return n;
    }
    if (t.tipo == TOK_TRUE || t.tipo == TOK_FALSE) {
        avanza(p);
        nodo_t *n = nuovo_nodo(p, AST_BOOL, t.riga, t.col);
        if (n != nullptr) { n->d.val_bool = (t.tipo == TOK_TRUE); }
        return n;
    }
    if (t.tipo == TOK_IDENT) {
        avanza(p);
        char *nome = arena_copia_str(p->a, t.inizio, t.len);
        if (nome == nullptr) { errore_imposta(p->err, t.riga, t.col, "arena AST esaurita"); return nullptr; }
        if (accetta(p, TOK_TONDA_A)) {
            nodo_t *n = nuovo_nodo(p, AST_CHIAMATA, t.riga, t.col);
            if (n == nullptr) { return nullptr; }
            n->d.chiamata.nome = nome;
            arg_t **coda = &n->d.chiamata.args;
            if (p->cur.tipo != TOK_TONDA_C) {
                do {
                    nodo_t *e = p_expr(p);
                    if (e == nullptr) { return nullptr; }
                    arg_t *ag = arena_alloca(p->a, sizeof(*ag));
                    if (ag == nullptr) { errore_imposta(p->err, t.riga, t.col, "arena AST esaurita"); return nullptr; }
                    *ag = (arg_t){.expr = e, .prox = nullptr};
                    *coda = ag;
                    coda = &ag->prox;
                    ++n->d.chiamata.n_args;
                } while (accetta(p, TOK_VIRG));
            }
            if (!attendi(p, TOK_TONDA_C, "attesa ')'")) { return nullptr; }
            return n;
        }
        nodo_t *n = nuovo_nodo(p, AST_VAR, t.riga, t.col);
        if (n != nullptr) { n->d.nome = nome; }
        return n;
    }
    if (accetta(p, TOK_TONDA_A)) {
        if (++p->prof > MAX_PROF_PARSE) { errore_imposta(p->err, t.riga, t.col, "profondita parser eccessiva"); return nullptr; }
        nodo_t *e = p_expr(p);
        --p->prof;
        if (e == nullptr || !attendi(p, TOK_TONDA_C, "attesa ')'")) { return nullptr; }
        return e;
    }
    errore_imposta(p->err, t.riga, t.col, "espressione inattesa");
    return nullptr;
}

static nodo_t *p_un(parser_t *p) {
    token_t t = p->cur;
    if (t.tipo == TOK_MENO || t.tipo == TOK_BANG) {
        avanza(p);
        if (++p->prof > MAX_PROF_PARSE) { errore_imposta(p->err, t.riga, t.col, "profondita parser eccessiva"); return nullptr; }
        nodo_t *x = p_un(p);
        --p->prof;
        if (x == nullptr) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_UNARIO, t.riga, t.col);
        if (n != nullptr) { n->d.unario.op = (t.tipo == TOK_MENO) ? OP_NEG : OP_NOT; n->d.unario.x = x; }
        return n;
    }
    return p_prim(p);
}

static nodo_t *mk_bin(parser_t *p, op_tipo_t op, size_t r, size_t c, nodo_t *sx, nodo_t *dx) {
    if (sx == nullptr || dx == nullptr) { return nullptr; }
    nodo_t *n = nuovo_nodo(p, AST_BINARIO, r, c);
    if (n != nullptr) { n->d.binario.op = op; n->d.binario.sx = sx; n->d.binario.dx = dx; }
    return n;
}

static nodo_t *p_mul(parser_t *p) {
    nodo_t *e = p_un(p);
    while (!p->err->attivo && (p->cur.tipo == TOK_PER || p->cur.tipo == TOK_DIV || p->cur.tipo == TOK_MOD)) {
        token_t t = p->cur; avanza(p);
        op_tipo_t op = (t.tipo == TOK_PER) ? OP_PER : ((t.tipo == TOK_DIV) ? OP_DIV : OP_MOD);
        e = mk_bin(p, op, t.riga, t.col, e, p_un(p));
    }
    return e;
}

static nodo_t *p_add(parser_t *p) {
    nodo_t *e = p_mul(p);
    while (!p->err->attivo && (p->cur.tipo == TOK_PIU || p->cur.tipo == TOK_MENO)) {
        token_t t = p->cur; avanza(p);
        e = mk_bin(p, (t.tipo == TOK_PIU) ? OP_PIU : OP_MENO, t.riga, t.col, e, p_mul(p));
    }
    return e;
}

static nodo_t *p_cmp(parser_t *p) {
    nodo_t *e = p_add(p);
    while (!p->err->attivo && (p->cur.tipo == TOK_LT || p->cur.tipo == TOK_LE || p->cur.tipo == TOK_GT || p->cur.tipo == TOK_GE)) {
        token_t t = p->cur; avanza(p);
        op_tipo_t op = (t.tipo == TOK_LT) ? OP_LT : ((t.tipo == TOK_LE) ? OP_LE : ((t.tipo == TOK_GT) ? OP_GT : OP_GE));
        e = mk_bin(p, op, t.riga, t.col, e, p_add(p));
    }
    return e;
}

static nodo_t *p_eq(parser_t *p) {
    nodo_t *e = p_cmp(p);
    while (!p->err->attivo && (p->cur.tipo == TOK_EQ || p->cur.tipo == TOK_NEQ)) {
        token_t t = p->cur; avanza(p);
        e = mk_bin(p, (t.tipo == TOK_EQ) ? OP_EQ : OP_NEQ, t.riga, t.col, e, p_cmp(p));
    }
    return e;
}

static nodo_t *p_and(parser_t *p) {
    nodo_t *e = p_eq(p);
    while (!p->err->attivo && p->cur.tipo == TOK_AND) {
        token_t t = p->cur; avanza(p);
        e = mk_bin(p, OP_AND, t.riga, t.col, e, p_eq(p));
    }
    return e;
}

static nodo_t *p_expr(parser_t *p) {
    nodo_t *e = p_and(p);
    while (!p->err->attivo && p->cur.tipo == TOK_OR) {
        token_t t = p->cur; avanza(p);
        e = mk_bin(p, OP_OR, t.riga, t.col, e, p_and(p));
    }
    return e;
}

static nodo_t *p_stmt(parser_t *p) {
    token_t t = p->cur;
    if (accetta(p, TOK_VAR)) {
        token_t id = p->cur;
        if (!attendi(p, TOK_IDENT, "atteso nome variabile")) { return nullptr; }
        if (!attendi(p, TOK_ASS, "atteso '='")) { return nullptr; }
        nodo_t *e = p_expr(p);
        if (e == nullptr || !attendi(p, TOK_PV, "atteso ';'")) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_DECL_VAR, t.riga, t.col);
        char *nm = arena_copia_str(p->a, id.inizio, id.len);
        if (n == nullptr || nm == nullptr) { errore_imposta(p->err, t.riga, t.col, "arena AST esaurita"); return nullptr; }
        n->d.var_stmt.nome = nm; n->d.var_stmt.expr = e;
        return n;
    }
    if (accetta(p, TOK_STAMPA)) {
        nodo_t *e = p_expr(p);
        if (e == nullptr || !attendi(p, TOK_PV, "atteso ';'")) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_STAMPA, t.riga, t.col);
        if (n != nullptr) { n->d.expr = e; }
        return n;
    }
    if (accetta(p, TOK_IF)) {
        if (!attendi(p, TOK_TONDA_A, "attesa '('")) { return nullptr; }
        nodo_t *cond = p_expr(p);
        if (cond == nullptr || !attendi(p, TOK_TONDA_C, "attesa ')'")) { return nullptr; }
        nodo_t *rv = p_blocco(p);
        if (rv == nullptr) { return nullptr; }
        nodo_t *rf = nullptr;
        if (accetta(p, TOK_ELSE)) {
            rf = (p->cur.tipo == TOK_IF) ? p_stmt(p) : p_blocco(p);
            if (rf == nullptr) { return nullptr; }
        }
        nodo_t *n = nuovo_nodo(p, AST_IF, t.riga, t.col);
        if (n != nullptr) { n->d.sel.cond = cond; n->d.sel.ramo_v = rv; n->d.sel.ramo_f = rf; }
        return n;
    }
    if (accetta(p, TOK_WHILE)) {
        if (!attendi(p, TOK_TONDA_A, "attesa '('")) { return nullptr; }
        nodo_t *cond = p_expr(p);
        if (cond == nullptr || !attendi(p, TOK_TONDA_C, "attesa ')'")) { return nullptr; }
        nodo_t *corpo = p_blocco(p);
        if (corpo == nullptr) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_WHILE, t.riga, t.col);
        if (n != nullptr) { n->d.ciclo.cond = cond; n->d.ciclo.corpo = corpo; }
        return n;
    }
    if (accetta(p, TOK_FN)) {
        token_t id = p->cur;
        if (!attendi(p, TOK_IDENT, "atteso nome funzione")) { return nullptr; }
        if (!attendi(p, TOK_TONDA_A, "attesa '('")) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_FN, t.riga, t.col);
        char *nm = arena_copia_str(p->a, id.inizio, id.len);
        if (n == nullptr || nm == nullptr) { errore_imposta(p->err, t.riga, t.col, "arena AST esaurita"); return nullptr; }
        n->d.fn.nome = nm;
        param_t **coda = &n->d.fn.params;
        if (p->cur.tipo != TOK_TONDA_C) {
            do {
                token_t pid = p->cur;
                if (!attendi(p, TOK_IDENT, "atteso parametro")) { return nullptr; }
                param_t *pm = arena_alloca(p->a, sizeof(*pm));
                char *pnm = arena_copia_str(p->a, pid.inizio, pid.len);
                if (pm == nullptr || pnm == nullptr) { errore_imposta(p->err, pid.riga, pid.col, "arena AST esaurita"); return nullptr; }
                *pm = (param_t){.nome = pnm, .prox = nullptr};
                *coda = pm; coda = &pm->prox; ++n->d.fn.n_params;
            } while (accetta(p, TOK_VIRG));
        }
        if (!attendi(p, TOK_TONDA_C, "attesa ')'")) { return nullptr; }
        n->d.fn.corpo = p_blocco(p);
        return (n->d.fn.corpo != nullptr) ? n : nullptr;
    }
    if (accetta(p, TOK_RETURN)) {
        nodo_t *e = nullptr;
        if (p->cur.tipo != TOK_PV) {
            e = p_expr(p);
            if (e == nullptr) { return nullptr; }
        }
        if (!attendi(p, TOK_PV, "atteso ';'")) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_RETURN, t.riga, t.col);
        if (n != nullptr) { n->d.expr = e; }
        return n;
    }
    if (t.tipo == TOK_IDENT && p->prox.tipo == TOK_ASS) {
        avanza(p); avanza(p);
        nodo_t *e = p_expr(p);
        if (e == nullptr || !attendi(p, TOK_PV, "atteso ';'")) { return nullptr; }
        nodo_t *n = nuovo_nodo(p, AST_ASS, t.riga, t.col);
        char *nm = arena_copia_str(p->a, t.inizio, t.len);
        if (n == nullptr || nm == nullptr) { errore_imposta(p->err, t.riga, t.col, "arena AST esaurita"); return nullptr; }
        n->d.var_stmt.nome = nm; n->d.var_stmt.expr = e;
        return n;
    }
    nodo_t *e = p_expr(p);
    if (e == nullptr || !attendi(p, TOK_PV, "atteso ';'")) { return nullptr; }
    nodo_t *n = nuovo_nodo(p, AST_EXPR_STMT, t.riga, t.col);
    if (n != nullptr) { n->d.expr = e; }
    return n;
}

nodo_t *parse_programma(arena_t *arena, const char *sorgente, errore_t *err) {
    parser_t p = {.a = arena, .err = err};
    lexer_init(&p.lx, sorgente);
    p.prox = lexer_prossimo(&p.lx);
    avanza(&p);
    nodo_t *prog = nuovo_nodo(&p, AST_BLOCCO, 1, 1);
    if (prog == nullptr) { return nullptr; }
    nodo_t **coda = &prog->d.lista;
    while (!err->attivo && p.cur.tipo != TOK_EOF) {
        nodo_t *st = p_stmt(&p);
        if (st == nullptr) { return nullptr; }
        *coda = st;
        coda = &st->prox;
    }
    return err->attivo ? nullptr : prog;
}
```

**parser.h**

```c
#ifndef PARSER_H
#define PARSER_H

#include "arena.h"
#include "valore.h"

nodo_t *parse_programma(arena_t *arena, const char *sorgente, errore_t *err);

#endif
```

**tabella_hash.c**

```c
#include "tabella_hash.h"
#include <stdlib.h>
#include <string.h>

typedef struct nodo_ht {
    void *chiave;
    void *valore;
    uint64_t hash;
    struct nodo_ht *prox;
} nodo_ht_t;

struct tabella_hash {
    nodo_ht_t **secchi;
    size_t cap, len;
    ht_hash_fn hash;
    ht_uguali_fn uguali;
    ht_distruggi_fn dc, dv;
};

static bool ht_rehash(tabella_hash_t *t, size_t ncap) {
    if (ncap == 0 || ncap > SIZE_MAX / sizeof(*t->secchi)) {
        return false;
    }
    nodo_ht_t **ns = malloc(ncap * sizeof(*ns));
    if (ns == nullptr) {
        return false;
    }
    for (size_t i = 0; i < ncap; ++i) {
        ns[i] = nullptr;
    }
    for (size_t i = 0; i < t->cap; ++i) {
        for (nodo_ht_t *c = t->secchi[i], *p; c != nullptr; c = p) {
            p = c->prox;
            size_t k = (size_t)(c->hash % ncap);
            c->prox = ns[k];
            ns[k] = c;
        }
    }
    free(t->secchi);
    t->secchi = ns;
    t->cap = ncap;
    return true;
}

tabella_hash_t *ht_crea(const ht_config_t *cfg) {
    if (cfg == nullptr || cfg->hash == nullptr || cfg->uguali == nullptr) {
        return nullptr;
    }
    size_t cap = (cfg->cap_iniziale > 0) ? cfg->cap_iniziale : 8;
    tabella_hash_t *t = malloc(sizeof(*t));
    if (t == nullptr) {
        return nullptr;
    }
    t->secchi = malloc(cap * sizeof(*t->secchi));
    if (t->secchi == nullptr) {
        free(t);
        return nullptr;
    }
    for (size_t i = 0; i < cap; ++i) {
        t->secchi[i] = nullptr;
    }
    t->cap = cap;
    t->len = 0;
    t->hash = cfg->hash;
    t->uguali = cfg->uguali;
    t->dc = cfg->distruggi_chiave;
    t->dv = cfg->distruggi_valore;
    return t;
}

void ht_distruggi(tabella_hash_t *t) {
    if (t == nullptr) {
        return;
    }
    for (size_t i = 0; i < t->cap; ++i) {
        for (nodo_ht_t *c = t->secchi[i], *p; c != nullptr; c = p) {
            p = c->prox;
            if (t->dc != nullptr) { t->dc(c->chiave); }
            if (t->dv != nullptr) { t->dv(c->valore); }
            free(c);
        }
    }
    free(t->secchi);
    free(t);
}

int ht_inserisci(tabella_hash_t *t, void *chiave, void *valore) {
    if (t == nullptr || chiave == nullptr) {
        return -1;
    }
    uint64_t h = t->hash(chiave);
    size_t k = (size_t)(h % t->cap);
    for (nodo_ht_t *c = t->secchi[k]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) {
            if (t->dv != nullptr && c->valore != valore) { t->dv(c->valore); }
            c->valore = valore;
            if (t->dc != nullptr && c->chiave != chiave) { t->dc(chiave); }
            return 0;
        }
    }
    if ((t->len + 1) * 4 > t->cap * 3) {
        if (!ht_rehash(t, t->cap * 2)) {
            return -1;
        }
        k = (size_t)(h % t->cap);
    }
    nodo_ht_t *n = malloc(sizeof(*n));
    if (n == nullptr) {
        return -1;
    }
    *n = (nodo_ht_t){.chiave = chiave, .valore = valore, .hash = h, .prox = t->secchi[k]};
    t->secchi[k] = n;
    ++t->len;
    return 1;
}

void *ht_cerca(const tabella_hash_t *t, const void *chiave) {
    if (t == nullptr || chiave == nullptr) {
        return nullptr;
    }
    uint64_t h = t->hash(chiave);
    size_t k = (size_t)(h % t->cap);
    for (const nodo_ht_t *c = t->secchi[k]; c != nullptr; c = c->prox) {
        if (c->hash == h && t->uguali(c->chiave, chiave)) {
            return c->valore;
        }
    }
    return nullptr;
}

uint64_t ht_hash_stringa(const void *chiave) {
    uint64_t h = 14695981039346656037ULL;
    for (const unsigned char *p = chiave; *p != '\0'; ++p) {
        h ^= (uint64_t)(*p);
        h *= 1099511628211ULL;
    }
    return h;
}

bool ht_uguali_stringa(const void *a, const void *b) {
    return strcmp(a, b) == 0;
}
```

**tabella_hash.h**

```c
#ifndef TABELLA_HASH_H
#define TABELLA_HASH_H

#include <stddef.h>
#include <stdint.h>

typedef struct tabella_hash tabella_hash_t;
typedef uint64_t (*ht_hash_fn)(const void *chiave);
typedef bool (*ht_uguali_fn)(const void *a, const void *b);
typedef void (*ht_distruggi_fn)(void *ptr);

typedef struct ht_config {
    size_t cap_iniziale;
    ht_hash_fn hash;
    ht_uguali_fn uguali;
    ht_distruggi_fn distruggi_chiave;
    ht_distruggi_fn distruggi_valore;
} ht_config_t;

tabella_hash_t *ht_crea(const ht_config_t *cfg);
void ht_distruggi(tabella_hash_t *t);
int ht_inserisci(tabella_hash_t *t, void *chiave, void *valore);
void *ht_cerca(const tabella_hash_t *t, const void *chiave);
uint64_t ht_hash_stringa(const void *chiave);
bool ht_uguali_stringa(const void *a, const void *b);

#endif
```

**test_fw.h**

```c
#ifndef TEST_FW_H
#define TEST_FW_H

#include <stddef.h>
#include <stdio.h>
#include <string.h>

typedef struct test_ctx {
    size_t eseguiti, superati, falliti;
    bool corrente_ko;
} test_ctx_t;

typedef void (*test_fn)(test_ctx_t *ctx);
typedef struct caso_test { const char *nome; test_fn fn; } caso_test_t;

#define T_VERO(ctx, cond) do { \
    if (!(cond)) { (ctx)->corrente_ko = true; printf("  [ASS_FAIL] %s: %s\n", __func__, #cond); } \
} while (0)

#define T_EQ_STR(ctx, att, ott) do { \
    const char *_a = (att), *_o = (ott); \
    if (strcmp(_a, _o) != 0) { (ctx)->corrente_ko = true; printf("  [ASS_FAIL] %s: att='%s' ott='%s'\n", __func__, _a, _o); } \
} while (0)

static inline void test_esegui(test_ctx_t *ctx, const caso_test_t *c) {
    ctx->corrente_ko = false;
    c->fn(ctx);
    ++ctx->eseguiti;
    if (ctx->corrente_ko) { ++ctx->falliti; printf("[FAIL] %s\n", c->nome); }
    else { ++ctx->superati; printf("[PASS] %s\n", c->nome); }
}

#endif
```

**valore.c**

```c
#include "valore.h"
#include <inttypes.h>
#include <stdio.h>

valore_t val_nullo(void) { return (valore_t){.tipo = VAL_NULLO}; }
valore_t val_int(int64_t x) { return (valore_t){.tipo = VAL_INT, .d.i = x}; }
valore_t val_bool(bool b) { return (valore_t){.tipo = VAL_BOOL, .d.b = b}; }

void val_formatta(valore_t v, char *buf, size_t cap) {
    if (v.tipo == VAL_INT) {
        snprintf(buf, cap, "%" PRId64, v.d.i);
    } else if (v.tipo == VAL_BOOL) {
        snprintf(buf, cap, "%s", v.d.b ? "true" : "false");
    } else {
        snprintf(buf, cap, "nullo");
    }
}

void errore_imposta(errore_t *e, size_t riga, size_t col, const char *msg) {
    if (e != nullptr && !e->attivo) {
        e->attivo = true;
        e->riga = riga;
        e->col = col;
        snprintf(e->msg, sizeof(e->msg), "%s", msg);
    }
}
```

**valore.h**

```c
#ifndef VALORE_H
#define VALORE_H

#include <stddef.h>
#include <stdint.h>

typedef enum val_tipo { VAL_NULLO, VAL_INT, VAL_BOOL } val_tipo_t;

typedef struct valore {
    val_tipo_t tipo;
    union {
        int64_t i;
        bool b;
    } d;
} valore_t;

typedef struct errore {
    bool attivo;
    size_t riga;
    size_t col;
    char msg[96];
} errore_t;

typedef enum op_tipo {
    OP_PIU, OP_MENO, OP_PER, OP_DIV, OP_MOD,
    OP_EQ, OP_NEQ, OP_LT, OP_LE, OP_GT, OP_GE,
    OP_AND, OP_OR, OP_NEG, OP_NOT
} op_tipo_t;

typedef enum ast_tipo {
    AST_INT, AST_BOOL, AST_VAR, AST_UNARIO, AST_BINARIO, AST_CHIAMATA,
    AST_DECL_VAR, AST_ASS, AST_STAMPA, AST_IF, AST_WHILE, AST_FN, AST_RETURN, AST_BLOCCO, AST_EXPR_STMT
} ast_tipo_t;

typedef struct nodo nodo_t;
typedef struct param { const char *nome; struct param *prox; } param_t;
typedef struct arg { nodo_t *expr; struct arg *prox; } arg_t;

struct nodo {
    ast_tipo_t tipo;
    size_t riga, col;
    nodo_t *prox;
    union {
        int64_t val_int;
        bool val_bool;
        const char *nome;
        struct { op_tipo_t op; nodo_t *x; } unario;
        struct { op_tipo_t op; nodo_t *sx, *dx; } binario;
        struct { const char *nome; arg_t *args; size_t n_args; } chiamata;
        struct { const char *nome; nodo_t *expr; } var_stmt;
        nodo_t *expr;
        struct { nodo_t *cond, *ramo_v, *ramo_f; } sel;
        struct { nodo_t *cond, *corpo; } ciclo;
        struct { const char *nome; param_t *params; size_t n_params; nodo_t *corpo; } fn;
        nodo_t *lista;
    } d;
};

valore_t val_nullo(void);
valore_t val_int(int64_t x);
valore_t val_bool(bool b);
void val_formatta(valore_t v, char *buf, size_t cap);
void errore_imposta(errore_t *e, size_t riga, size_t col, const char *msg);

#endif
```

Il progetto integra i quattordici file separando i cicli di vita della memoria: nodi AST, parametri, argomenti e identificatori vivono in `arena_t`, mentre ambienti di variabili e tabella delle funzioni usano `tabella_hash_t` con possesso completo tramite `strdup` e `free`. In `parser.c`, la coppia `cur` e `prox` distingue gli assegnamenti dalle espressioni e supporta rami `else` annidati entro il limite di profondità 32. In `eval.c`, ogni chiamata utente crea un ambiente locale collegato a `globale` (ambito lessicale), verifica arità e limite di 64 chiamate, e distrugge sempre l'ambiente locale azzerando `in_ritorno` prima di restituire il valore; anche i blocchi di `if` e `while` distruggono il proprio sotto-ambiente su errore o `return`, con guardia `MAX_PASSI` e aritmetica controllata. `minil_esegui` rilascia funzioni, ambiente globale e arena tramite `goto cleanup`. Errori frequenti sono collegare la cornice della chiamata all'ambiente chiamante, non azzerare `in_ritorno`, causare perdite di memoria su `return` anticipato o trascurare i casi `INT64_MIN`. Un buffer dinamico per l'uscita o stati di controllo dedicati restano validi se superano i test senza perdite.
