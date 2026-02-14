### ExploratoryDataAnalisys

pierwszy z plików - próba analizy danych, znajomość danych była dla mnie niska i większość informacji z tamtąd się nie przydała

### DataCleaning

początki czyszczenia danych na ograniczonym datasecie. Z najważniejszych informacji które się przydały w przyszłości:

- Analiza typów w standard_type

- Analiza typów w target_organism

- Analiza typów w units pod konwersję

- Ręczna analiza przydatności danych i bazowe kolumny z których skorzystam w przyszłości

### ExportToCsv

dataset pobierałem jako paczkę z plikami .db, plik ten eksportuje te dane do csv

### FullClearing

Główny i najważniejszy plik, czyszczenie danych dla całego datasetu:

- Przetworzono pliku CSV w częściach
- - Tylko standard_type IC50
- - Tylko target_organism Homo sapiens, Rattus norvegicus, Mus musculus
- - Konwesja unitów na nM

- Usunięcie wierszy, w których brakowało kluczowych informacji: canonical_smiles lub standard_value
- Zweryfikowanie braków danych po czyszczeniu i obsługa wartości brakujących (wypełnienie standard_relation =)
- Pobranie 'MW', 'LogP', 'HBD', 'HBA', 'PSA', 'QED' za pomocą RDkita
- Ograniczenie kolumn do końcowej listy: 'canonical_smiles','target_organism','standard_value','MW','LogP','HBD','HBA','PSA','QED'
- Usunięcie standard_relation innych niż =
- One hot encoding organizmów: Homo sapiens, Rattus norvegicus, Mus musculus
- Konwersja IC50 na pIC50
- Wyświetlenie macieży korelacji i usunięcie PSA (duża korelacja)
- Usunięcie outlierów (bez pIC50)
- Podzielenie na dane treningowe i testowe - MurckoScaffoldSmiles
- (Pominięta ze względu na ogrom usunietych danych) Deduplikacja danych przez RDkit
