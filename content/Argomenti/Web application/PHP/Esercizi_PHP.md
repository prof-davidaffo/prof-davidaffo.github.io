# Esercizi PHP

Una raccolta di esercizi su form HTML, validazione dei dati e strutture di controllo in PHP. Gli esempi richiedono un server con PHP: il file HTML e il relativo file PHP vanno salvati nella stessa cartella e aperti tramite il server, non direttamente come file locali.

Per una prova in locale, dalla cartella degli esercizi esegui `php -S localhost:8000` e apri `http://localhost:8000/form1.html` nel browser. I form inviano i dati tramite POST. Le immagini mostrano possibili aspetti dei form: i listati rivisti possono apparire diversi a seconda del browser.

## Esercizio 1 — Minimo di cinque numeri

Scrivere un'applicazione che riceva cinque numeri A, B, C, D ed E tramite un form e ne calcoli il minimo.

Salvare il seguente form come `form1.html`:

```html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <title>Minimo di cinque numeri</title>
</head>
<body>
  <h1>Minimo di cinque numeri</h1>
  <form action="risp1.php" method="post">
    <label>A <input type="number" name="A" step="any" required></label>
    <label>B <input type="number" name="B" step="any" required></label>
    <label>C <input type="number" name="C" step="any" required></label>
    <label>D <input type="number" name="D" step="any" required></label>
    <label>E <input type="number" name="E" step="any" required></label>
    <button type="submit">Calcola il minimo</button>
  </form>
</body>
</html>
```

Possibili presentazioni del form originale:

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 1" viewBox="0 0 459 112" width="459" height="112">
<rect x="0" y="0" width="458" height="111" fill="#e7f6f6" stroke="#00aeef" />
<text x="14" y="30" font-family="serif" font-size="16" fill="black">A</text>
<rect x="30" y="14" width="40" height="21" fill="white" stroke="#999" />
<text x="90" y="30" font-family="serif" font-size="16" fill="black">B</text>
<rect x="106" y="14" width="40" height="21" fill="white" stroke="#999" />
<text x="166" y="30" font-family="serif" font-size="16" fill="black">C</text>
<rect x="182" y="14" width="40" height="21" fill="white" stroke="#999" />
<text x="242" y="30" font-family="serif" font-size="16" fill="black">D</text>
<rect x="258" y="14" width="40" height="21" fill="white" stroke="#999" />
<text x="318" y="30" font-family="serif" font-size="16" fill="black">E</text>
<rect x="334" y="14" width="40" height="21" fill="white" stroke="#999" />
<rect x="26" y="54" width="205" height="22" fill="#eee" stroke="#999" rx="3"/><text x="32" y="69" font-family="sans-serif" font-size="12" fill="black">Calcola il minimo di: A, B, C, D, E.</text>
</svg>

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 2" viewBox="0 0 459 132" width="459" height="132">
<rect x="0" y="0" width="458" height="131" fill="#e7f6f6" stroke="#00aeef" />
<rect x="14" y="15" width="430" height="104" fill="#ffb0b0" stroke="none" />
<text x="29" y="46" font-family="serif" font-size="16" fill="black">A</text>
<rect x="45" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="109" y="46" font-family="serif" font-size="16" fill="black">B</text>
<rect x="125" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="189" y="46" font-family="serif" font-size="16" fill="black">C</text>
<rect x="205" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="269" y="46" font-family="serif" font-size="16" fill="black">D</text>
<rect x="285" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="349" y="46" font-family="serif" font-size="16" fill="black">E</text>
<rect x="365" y="30" width="40" height="21" fill="white" stroke="#999" />
<rect x="127" y="66" width="205" height="22" fill="#eee" stroke="#999" rx="3"/><text x="133" y="81" font-family="sans-serif" font-size="12" fill="black">Calcola il minimo di: A, B, C, D, E.</text>
</svg>

Salvare il seguente codice come `risp1.php`:

```php
<?php
declare(strict_types=1);
header('Content-Type: text/html; charset=utf-8');

// Anche i dati provenienti da un form devono essere verificati sul server.
$numeri = [];
foreach (['A', 'B', 'C', 'D', 'E'] as $nome) {
    $valore = $_POST[$nome] ?? null;
    if (!is_string($valore) || !is_numeric($valore) || !is_finite((float) $valore)) {
        http_response_code(400);
        exit('Errore: inserire cinque numeri validi e finiti.');
    }
    $numeri[$nome] = (float) $valore;
}

// Codifica i valori prima di inserirli nell'HTML.
function html(string $valore): string
{
    return htmlspecialchars($valore, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

echo '<h1>Risultato</h1>';
echo '<p>Il valore minimo è: ' . html((string) min($numeri)) . '.</p>';
```

Gli input numerici accettano anche valori decimali. Il controllo nel browser aiuta la compilazione; il controllo PHP resta necessario perché una richiesta può essere inviata anche senza usare il form.

## Esercizio 2 — Appartenenza a intervalli

Modificare l'esercizio 1 per verificare se A appartiene agli intervalli chiusi [B, C] e [D, E]. Gli estremi sono inclusi; se A appartiene a entrambi, devono essere segnalati entrambi. Se un estremo è maggiore dell'altro, il programma riordina la coppia.

Copiare `form1.html` in `form2.html`, sostituire l'azione con `risp2.php` e il testo del pulsante con «Verifica intervalli». Un possibile aspetto del form originale:

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 3" viewBox="0 0 459 132" width="459" height="132">
<rect x="0" y="0" width="458" height="131" fill="#e7f6f6" stroke="#00aeef" />
<rect x="14" y="15" width="430" height="104" fill="#ffb0b0" stroke="none" />
<text x="29" y="46" font-family="serif" font-size="16" fill="black">A</text>
<rect x="45" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="109" y="46" font-family="serif" font-size="16" fill="black">B</text>
<rect x="125" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="189" y="46" font-family="serif" font-size="16" fill="black">C</text>
<rect x="205" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="269" y="46" font-family="serif" font-size="16" fill="black">D</text>
<rect x="285" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="349" y="46" font-family="serif" font-size="16" fill="black">E</text>
<rect x="365" y="30" width="40" height="21" fill="white" stroke="#999" />
<rect x="127" y="66" width="205" height="22" fill="#eee" stroke="#999" rx="3"/><text x="133" y="81" font-family="sans-serif" font-size="12" fill="black">A è in [B,C], in [D,E], o esterno ?</text>
</svg>

Salvare come `risp2.php`:

```php
<?php
declare(strict_types=1);
header('Content-Type: text/html; charset=utf-8');

// Anche i dati provenienti da un form devono essere verificati sul server.
$numeri = [];
foreach (['A', 'B', 'C', 'D', 'E'] as $nome) {
    $valore = $_POST[$nome] ?? null;
    if (!is_string($valore) || !is_numeric($valore) || !is_finite((float) $valore)) {
        http_response_code(400);
        exit('Errore: inserire cinque numeri validi e finiti.');
    }
    $numeri[$nome] = (float) $valore;
}

// Codifica i valori prima di inserirli nell'HTML.
function html(string $valore): string
{
    return htmlspecialchars($valore, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

$a = $numeri['A'];
$inBC = $a >= min($numeri['B'], $numeri['C']) && $a <= max($numeri['B'], $numeri['C']);
$inDE = $a >= min($numeri['D'], $numeri['E']) && $a <= max($numeri['D'], $numeri['E']);

if ($inBC && $inDE) {
    $risultato = 'A appartiene a entrambi gli intervalli.';
} elseif ($inBC) {
    $risultato = 'A appartiene all’intervallo B–C.';
} elseif ($inDE) {
    $risultato = 'A appartiene all’intervallo D–E.';
} else {
    $risultato = 'A non appartiene a nessuno dei due intervalli.';
}
echo '<p>' . html($risultato) . '</p>';
```

## Esercizio 3 — Ordinamento crescente

Modificare l'esercizio 1 affinché i cinque valori siano ordinati in modo crescente. Copiare `form1.html` in `form3.html`, impostare l'azione su `risp3.php` e cambiare il testo del pulsante in «Ordina in modo crescente».

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 4" viewBox="0 0 459 132" width="459" height="132">
<rect x="0" y="0" width="458" height="131" fill="#e7f6f6" stroke="#00aeef" />
<rect x="14" y="15" width="430" height="104" fill="#ffb0b0" stroke="none" />
<text x="29" y="46" font-family="serif" font-size="16" fill="black">A</text>
<rect x="45" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="109" y="46" font-family="serif" font-size="16" fill="black">B</text>
<rect x="125" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="189" y="46" font-family="serif" font-size="16" fill="black">C</text>
<rect x="205" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="269" y="46" font-family="serif" font-size="16" fill="black">D</text>
<rect x="285" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="349" y="46" font-family="serif" font-size="16" fill="black">E</text>
<rect x="365" y="30" width="40" height="21" fill="white" stroke="#999" />
<rect x="150" y="66" width="158" height="22" fill="#eee" stroke="#999" rx="3"/><text x="156" y="81" font-family="sans-serif" font-size="12" fill="black">Ordina in modo crescente</text>
</svg>

Salvare come `risp3.php`:

```php
<?php
declare(strict_types=1);
header('Content-Type: text/html; charset=utf-8');

// Anche i dati provenienti da un form devono essere verificati sul server.
$numeri = [];
foreach (['A', 'B', 'C', 'D', 'E'] as $nome) {
    $valore = $_POST[$nome] ?? null;
    if (!is_string($valore) || !is_numeric($valore) || !is_finite((float) $valore)) {
        http_response_code(400);
        exit('Errore: inserire cinque numeri validi e finiti.');
    }
    $numeri[$nome] = (float) $valore;
}

// Codifica i valori prima di inserirli nell'HTML.
function html(string $valore): string
{
    return htmlspecialchars($valore, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

sort($numeri, SORT_NUMERIC);
$valori = array_map(fn ($numero) => html((string) $numero), $numeri);
echo '<p>Ordinati in modo crescente: ' . implode(', ', $valori) . '.</p>';
```

`sort` riordina l'array e sostituisce le chiavi originali con indici numerici.

## Esercizio 4 — Punto e circonferenza

Dati un punto (A, B), un centro (C, D) e un raggio E, stabilire se il punto è interno, esterno o sulla circonferenza. Il raggio deve essere non negativo. Copiare `form1.html` in `form4.html`, impostare l'azione su `risp4.php` e cambiare il testo del pulsante in «Verifica».

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 5" viewBox="0 0 459 132" width="459" height="132">
<rect x="0" y="0" width="458" height="131" fill="#e7f6f6" stroke="#00aeef" />
<rect x="14" y="15" width="430" height="104" fill="#ffb0b0" stroke="none" />
<text x="29" y="46" font-family="serif" font-size="16" fill="black">A</text>
<rect x="45" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="109" y="46" font-family="serif" font-size="16" fill="black">B</text>
<rect x="125" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="189" y="46" font-family="serif" font-size="16" fill="black">C</text>
<rect x="205" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="269" y="46" font-family="serif" font-size="16" fill="black">D</text>
<rect x="285" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="349" y="46" font-family="serif" font-size="16" fill="black">E</text>
<rect x="365" y="30" width="40" height="21" fill="white" stroke="#999" />
<rect x="202" y="66" width="54" height="22" fill="#eee" stroke="#999" rx="3"/><text x="208" y="81" font-family="sans-serif" font-size="12" fill="black">Verifica</text>
</svg>

Salvare come `risp4.php`:

```php
<?php
declare(strict_types=1);
header('Content-Type: text/html; charset=utf-8');

// Anche i dati provenienti da un form devono essere verificati sul server.
$numeri = [];
foreach (['A', 'B', 'C', 'D', 'E'] as $nome) {
    $valore = $_POST[$nome] ?? null;
    if (!is_string($valore) || !is_numeric($valore) || !is_finite((float) $valore)) {
        http_response_code(400);
        exit('Errore: inserire cinque numeri validi e finiti.');
    }
    $numeri[$nome] = (float) $valore;
}

// Codifica i valori prima di inserirli nell'HTML.
function html(string $valore): string
{
    return htmlspecialchars($valore, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

$raggio = $numeri['E'];
if ($raggio < 0) {
    http_response_code(400);
    exit('Errore: il raggio deve essere non negativo.');
}
$distanza = hypot($numeri['A'] - $numeri['C'], $numeri['B'] - $numeri['D']);
if (!is_finite($distanza)) {
    http_response_code(400);
    exit('Errore: coordinate troppo grandi per il calcolo.');
}
// Tolleranza relativa per limitare gli effetti degli arrotondamenti floating-point.
$tolleranza = 1e-10 * max(1.0, $distanza, $raggio);
if (abs($distanza - $raggio) <= $tolleranza) {
    $posizione = 'sulla circonferenza';
} elseif ($distanza < $raggio) {
    $posizione = 'interno alla circonferenza';
} else {
    $posizione = 'esterno alla circonferenza';
}
echo '<p>Distanza dal centro: ' . html((string) $distanza) . '.</p>';
echo '<p>Il punto è ' . html($posizione) . '.</p>';
```

La tolleranza è una scelta pratica: punti molto vicini alla circonferenza vengono considerati su di essa.

## Esercizio 5 — Un form per quattro operazioni

Realizzare un'applicazione che riceva cinque numeri e permetta di scegliere una delle quattro operazioni precedenti con i radiopulsanti. Il quinto pulsante dell'esempio originale rappresenta una funzione non disponibile.

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 6" viewBox="0 0 459 284" width="459" height="284">
<rect x="0" y="0" width="458" height="283" fill="#e7f6f6" stroke="#00aeef" />
<rect x="14" y="14" width="430" height="236" fill="#b0ffb0" stroke="none" />
<text x="29" y="46" font-family="serif" font-size="16" fill="black">A</text>
<rect x="45" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="48" y="44" font-family="serif" font-size="12" fill="black">12</text>
<text x="109" y="46" font-family="serif" font-size="16" fill="black">B</text>
<rect x="125" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="128" y="44" font-family="serif" font-size="12" fill="black">65</text>
<text x="189" y="46" font-family="serif" font-size="16" fill="black">C</text>
<rect x="205" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="208" y="44" font-family="serif" font-size="12" fill="black">23</text>
<text x="269" y="46" font-family="serif" font-size="16" fill="black">D</text>
<rect x="285" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="288" y="44" font-family="serif" font-size="12" fill="black">102</text>
<text x="349" y="46" font-family="serif" font-size="16" fill="black">E</text>
<rect x="365" y="30" width="40" height="21" fill="white" stroke="#999" />
<text x="368" y="44" font-family="serif" font-size="12" fill="black">7</text>
<rect x="29" y="65" width="400" height="114" fill="#77ee77" stroke="#555" stroke-dasharray="4 3"/>
<circle cx="52" cy="86" r="6" fill="white" stroke="#0078d7" stroke-width="2"/>
<circle cx="52" cy="86" r="3" fill="#0078d7"/>
<text x="65" y="91" font-family="serif" font-size="14" fill="red">Calcolo del minimo</text>
<circle cx="52" cy="104" r="6" fill="white" stroke="#999" stroke-width="2"/>
<text x="65" y="109" font-family="serif" font-size="14" fill="red">Test intervallo BC o DE</text>
<circle cx="52" cy="122" r="6" fill="white" stroke="#999" stroke-width="2"/>
<text x="65" y="127" font-family="serif" font-size="14" fill="red">Ordinamento crescente</text>
<circle cx="52" cy="140" r="6" fill="white" stroke="#999" stroke-width="2"/>
<text x="65" y="145" font-family="serif" font-size="14" fill="red">Appartenenza alla circonferenza</text>
<circle cx="52" cy="158" r="6" fill="white" stroke="#999" stroke-width="2"/>
<text x="65" y="163" font-family="serif" font-size="14" fill="red">???</text>
<rect x="204" y="198" width="49" height="22" fill="#eee" stroke="#999" rx="3"/><text x="210" y="213" font-family="sans-serif" font-size="12" fill="black">Esegui</text>
</svg>

Per evitare di duplicare quattro algoritmi, questo esempio inoltra la richiesta allo script selezionato. Salvare come `form5.html`:

```html
<!doctype html>
<html lang="it">
<head><meta charset="utf-8"><title>Operazioni sui numeri</title></head>
<body>
  <h1>Operazioni su cinque numeri</h1>
  <form action="risp5.php" method="post">
    <label>A <input type="number" name="A" value="12" step="any" required></label>
    <label>B <input type="number" name="B" value="65" step="any" required></label>
    <label>C <input type="number" name="C" value="23" step="any" required></label>
    <label>D <input type="number" name="D" value="102" step="any" required></label>
    <label>E <input type="number" name="E" value="7" step="any" required></label>
    <fieldset>
      <legend>Operazione</legend>
      <label><input type="radio" name="sel" value="1" checked> Calcolo del minimo</label><br>
      <label><input type="radio" name="sel" value="2"> Test intervalli</label><br>
      <label><input type="radio" name="sel" value="3"> Ordinamento crescente</label><br>
      <label><input type="radio" name="sel" value="4"> Punto e circonferenza</label><br>
      <label><input type="radio" name="sel" value="5"> Funzione non disponibile</label>
    </fieldset>
    <button type="submit">Esegui</button>
    <button type="reset">Ripristina valori iniziali</button>
  </form>
</body>
</html>
```

Salvare come `risp5.php` nella stessa cartella degli script precedenti:

```php
<?php
declare(strict_types=1);
header('Content-Type: text/html; charset=utf-8');

switch ($_POST['sel'] ?? '') {
    case '1': require __DIR__ . '/risp1.php'; break;
    case '2': require __DIR__ . '/risp2.php'; break;
    case '3': require __DIR__ . '/risp3.php'; break;
    case '4': require __DIR__ . '/risp4.php'; break;
    default:
        http_response_code(400);
        echo '<p>Funzione non riconosciuta.</p>';
}
```

Il pulsante di ripristino riporta i campi ai valori iniziali, anziché svuotarli. Come variante, si possono raccogliere i quattro algoritmi in funzioni e selezionarle con `switch`.

## Esercizio 6 — Esito dello scrutinio

Scrivere un'applicazione che riceva il nominativo, il genere grammaticale e gli eventuali debiti nelle materie indicate. Secondo la regola semplificata dell'esercizio, con più di due debiti lo studente non è ammesso; con uno o due è ammesso con debito; senza debiti è ammesso. La regola è una convenzione dell'esercizio, non una descrizione generale delle norme scolastiche.

<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Esempio del modulo 7" viewBox="0 0 459 297" width="459" height="297">
<rect x="0" y="0" width="458" height="296" fill="#e7f6f6" stroke="#00aeef" />
<rect x="14" y="14" width="430" height="247" fill="#b0ffb0" stroke="none" />
<text x="44" y="56" font-family="serif" font-size="16" fill="black">Nominativo:</text>
<rect x="133" y="39" width="208" height="21" fill="white" stroke="#999" />
<text x="74" y="102" font-family="serif" font-size="16" fill="black">Genere:</text>
<circle cx="141" cy="97" r="6" fill="white" stroke="#0078d7" stroke-width="2"/>
<circle cx="141" cy="97" r="3" fill="#0078d7"/>
<text x="155" y="102" font-family="serif" font-size="16" fill="black">M</text>
<circle cx="141" cy="120" r="6" fill="white" stroke="#999" stroke-width="2"/>
<text x="155" y="125" font-family="serif" font-size="16" fill="black">F</text>
<text x="80" y="170" font-family="serif" font-size="16" fill="black">Debiti:</text>
<rect x="133" y="157" width="12" height="12" fill="white" stroke="#999" />
<text x="149" y="169" font-family="serif" font-size="16" fill="black">ITA</text>
<rect x="192" y="157" width="12" height="12" fill="white" stroke="#999" />
<text x="208" y="169" font-family="serif" font-size="16" fill="black">MAT</text>
<rect x="259" y="157" width="12" height="12" fill="white" stroke="#999" />
<text x="275" y="169" font-family="serif" font-size="16" fill="black">TEL</text>
<rect x="321" y="157" width="12" height="12" fill="white" stroke="#999" />
<text x="337" y="169" font-family="serif" font-size="16" fill="black">INF</text>
<rect x="184" y="214" width="91" height="22" fill="#eee" stroke="#999" rx="3"/><text x="190" y="229" font-family="sans-serif" font-size="12" fill="black">Esito scrutinio</text>
</svg>

Salvare come `form6.html`:

```html
<!doctype html>
<html lang="it">
<head><meta charset="utf-8"><title>Scrutinio</title></head>
<body>
  <h1>Scrutinio</h1>
  <form action="risp6.php" method="post">
    <label>Nominativo: <input name="nominativo" maxlength="100" required></label>
    <fieldset>
      <legend>Genere grammaticale</legend>
      <label><input type="radio" name="genere" value="M" checked> Maschile</label>
      <label><input type="radio" name="genere" value="F"> Femminile</label>
    </fieldset>
    <fieldset>
      <legend>Debiti</legend>
      <label><input type="checkbox" name="debiti[]" value="ITA"> Italiano</label>
      <label><input type="checkbox" name="debiti[]" value="MAT"> Matematica</label>
      <label><input type="checkbox" name="debiti[]" value="TEL"> Telecomunicazioni</label>
      <label><input type="checkbox" name="debiti[]" value="INF"> Informatica</label>
    </fieldset>
    <button type="submit">Esito scrutinio</button>
  </form>
</body>
</html>
```

Salvare come `risp6.php`:

```php
<?php
declare(strict_types=1);
header('Content-Type: text/html; charset=utf-8');

$nome = $_POST['nominativo'] ?? null;
$genere = $_POST['genere'] ?? null;
$debiti = $_POST['debiti'] ?? [];
$materie = ['ITA' => 'Italiano', 'MAT' => 'Matematica',
            'TEL' => 'Telecomunicazioni', 'INF' => 'Informatica'];
if (!is_string($nome) || trim($nome) === '' || !in_array($genere, ['M', 'F'], true)
    || !is_array($debiti)) {
    http_response_code(400);
    exit('Errore: dati non validi.');
}
foreach ($debiti as $debito) {
    if (!is_string($debito) || !array_key_exists($debito, $materie)) {
        http_response_code(400);
        exit('Errore: materia non valida.');
    }
}
$debiti = array_values(array_unique($debiti));
$numero = count($debiti);
$finale = $genere === 'M' ? 'o' : 'a';
$nome = htmlspecialchars(trim($nome), ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
if ($numero > 2) {
    $esito = "stat$finale non ammess$finale";
} elseif ($numero === 0) {
    $esito = "stat$finale ammess$finale";
} else {
    $elenco = array_map(fn ($codice) => $materie[$codice], $debiti);
    $parola = $numero === 1 ? 'debito' : 'debiti';
    $esito = "stat$finale ammess$finale con $parola in " . implode(', ', $elenco);
}
echo '<p>' . $nome . ' è ' . $esito . '.</p>';
```

L'operatore ternario `condizione ? valore_se_vero : valore_se_falso` sceglie la desinenza. Le variabili possono essere interpolate nelle stringhe tra doppi apici; `.` concatena invece stringhe separate. Il nominativo viene codificato prima della stampa, mentre le materie provengono da un elenco controllato sul server.
