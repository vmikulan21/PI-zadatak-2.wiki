|Rbr.|Naziv poglavlja|Upute
|----|---------------|-----
|2.  |Općeniti opis  | Software koji razvijamo treba omogućiti nastavnicima kolegija Programsko inžinjerstvo da unose,evidentiraju i ocjenjuju studente na tom kolegiju. Software je dio većeg sustava. Ovaj software će komunicirati sa ISVU sustavom i automatski unositi ocjene studenata u taj sustav.|
|2.1.|Prespektiva proizvoda| C#,.NET Framework 4.8,Microsoft SQL |
|2.2.|Funkcije proizvoda|Prijava nastavnika u sustav,unos elementa pracenja uz mogucnost prilagodbe u slucaju promjene modela praćenja i definiranje bodovne skale,unos studenata i mogucnost skupnog brzeg unosa studenata,mogucnost evidentiranja bodova studenata za svaki definirani element pracenja pri cemu se treba znati koji je nastavnik unio bodove,unos prijedloga ocjene za studenta,unos popisa studenata koji nisu ostvarili uvjete za potpis,prikaz detaljnih rezultata kontinuiranog pracenja za sve studente koji su ostvarili pravo na potpis.|
|2.3.|Karakterisitke korisnika|Korisnici koji će koristiti ovaj software su nastavnici i studenti. Nastavnici unose sve podatke, a studenti imaju mogućnost prikaza unesenih bodova i prijedlog ocjene.|
|2.4|Ograničenja|hardverska ograničenja,interakcija s postojećim i potencijalno zastarjelim sustavima|
|2.5|Pretpostavke i ovisnost|Software ovisi o trenutnim sustavima koji bi se u budućnosti mogli mijenjati. |


Funkcionalni zahtjevi


|Identifikator|1|
|----|---------------|
|Zahtjev |Software mora imati mogućnost prijave nastavnika u sustav za evidenciju| 
|Obrazloženje|Prijava nastavnika u sustav radimo kako bi se ograničio pristup, te da samo nastavnici mogu ući u sustav|
|Način provjere|Provjera unesenih podataka|
|Prioritet|1|
|Izvor/porijeklo|Korisnički zahtjev|

|Identifikator|2|
|----|---------------|
|Zahtjev |Software mora imati mogućnost unosa elemenata pracenja uz mogucnost prilagodbe u slucaju promjene modela praćenja i definiranje bodovne skale| 
|Obrazloženje|Nastavnik mora moći sam unjeti elemente pracenja te ih mijenjati u slucaju da se nešto promjeni oko modela praćenja, te mora moći definirati bodovne skale. To radimo zato što se model praćenja zna mijenjati iz godine u godinu.|
|Način provjere|Provjera unesenih elementa pracenja, Provjera unesene bodovne skale|
|Prioritet|2|
|Izvor/porijeklo|Korisnički zahtjev|

|Identifikator|3|
|----|---------------|
|Zahtjev |Software mora imati mogućnost unosa studenata i mogucnost skupnog brzeg unosa studenata| 
|Obrazloženje|Nastavnik mora moći unjeti sve studente koji polažu predmet te imati mogućnost skupnog brzeg unosa studenata|
|Način provjere|Provjera unesenih studenata|
|Prioritet|2|
|Izvor/porijeklo|Korisnički zahtjev|

|Identifikator|4|
|----|---------------|
|Zahtjev |Software mora imati mogućnost evidentiranja bodova studenata za svaki definirani element pracenja pri cemu se treba znati koji je nastavnik unio bodove| 
|Obrazloženje|Nastavnik mora moći evidentirati bodove studenata za svaki definirani element pracenja i treba se znati koji nastavnik je unio koje bodove za kojeg studenta. Na kolegiju su više nastavnika, stoga se mora znati tko,kada i za kojeg studenta su se unosili bodovi.|
|Način provjere|Provjera unesenih bodova, Provjera definiranog elementa pracenja, provjera studenta kojem su uneseni bodovi|
|Prioritet|2|
|Izvor/porijeklo|Korisnički zahtjev|

|Identifikator|5|
|----|---------------|
|Zahtjev |Software mora imati mogućnost unosa predložene ocjene za svakog studenta koji je ostvario uvjete za ocjenu| 
|Obrazloženje|Nastavnik mora moći unjeti predloženu ocjenu za svakog studenta koji je ostvario uvjete za ocjenu. Treba prikazati nastavnika koji je unosio predloženu ocjenu. Studenti su poredani po ocjeni od najviše ocjene do najmanje ocjene.|
|Način provjere|Provjera unesene ocjene, provjera ostvarenih uvjeta za ocjenu|
|Prioritet|3|
|Izvor/porijeklo|Korisnički zahtjev|

|Identifikator|6|
|----|---------------|
|Zahtjev |Software mora imati mogućnost unosa studenata koji nisu ostvarili uvjete za potpis| 
|Obrazloženje|Nastavnik mora moći unjeti sve studente koji nisu ostvarili uvjete za potpis.|
|Način provjere|Provjera unesenih studenata|
|Prioritet|4|
|Izvor/porijeklo|Korisnički zahtjev|


|Identifikator|7|
|----|---------------|
|Zahtjev |Software mora imati mogućnost prikaza detaljnih rezultata kontinuiranog pracenja za sve studente koji su ostvarili pravo na potpis| 
|Obrazloženje|Nastavnik mora moći unjeti sve studente koji su ostvarili pravo na potpis. Treba imati prikaz koji prikazuje koji studenti su prošli preko kontinuiranog pracenja, a koji izlaze na pismeni i usmeni ispit.|
|Način provjere|Provjera unesenih studenata|
|Prioritet|4|
|Izvor/porijeklo|Korisnički zahtjev|