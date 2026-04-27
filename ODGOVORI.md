ZADATAK 1

Green – svi shardovi su dodijeljeni i klaster radi potpuno ispravno bez ikakvih problema.
Yellow – svi primarni shardovi su dostupni, ali neke replike nisu dodijeljene pa klaster radi ali nema punu redundanciju.
Red – neki primarni shardovi nisu dodijeljeni, što znači da dio podataka nije dostupan i klaster ne radi ispravno.

ZADATAK 2
Zašto je naslov tipa text - polje naslov je tipa text jer se koristi za pretraživanje po sadržaju. Elasticsearch ga analizira (razbija na riječi), što omogućuje fleksibilno pretraživanje i pronalaženje djelomičnih podudaranja.

Zašto postoji dodatno polje naslov.keyword - polje naslov.keyword služi za točno podudaranje cijelog naslova bez analize. Koristi se za sortiranje, agregacije i precizne upite gdje je bitno da se tekst ne mijenja.

Zašto su autor i žanr tipa keyword - polja autor i žanr su tipa keyword jer predstavljaju točne vrijednosti koje se ne trebaju analizirati. Najčešće se koriste za filtriranje i grupiranje (npr. svi zapisi istog autora ili žanra).

Zašto se opis ne bi trebao spremati kao keyword - polje opis sadrži duži tekst koji treba biti pretraživ po riječima, pa je bolje koristiti tip text. Ako bi bio keyword, mogao bi se pretraživati samo kao cijela vrijednost, što nije praktično.

ZADATAK 3


Elasticsearch koristi full-text pretragu i analizator teksta,tekst se razbija na tokene vrši se normalizacija odnosno analiza riječi
dijakritika i varijacije riječi se tretiraju kao slične.
Zbog toga se pojam "cuprija" podudara s riječju "ćuprija" u dokumentu, pa se dokument vraća kao rezultat pretrage.

Score predstavlja relevantnost dokumenta u odnosu na upit.  Razlikuje se jer dokumenti koji više puta sadrže traženi pojam imaju veći _score,važnija polja daju veći score i rjeđi pojmovi imaju veću težinu

ZADATAK 5

Zadatak 5 - taj zadatak nisam uspio odraditi do kraja pokušao sam mnogo puta ali nece analyzer iz nekog razloga da prihvati. 
Lowercase pretvara sva slova u mala slova, a asciifolding uklanja kvacice cilj je da bude pretraga bez znakova.
Bitan je i razloga da pretraga bude potpuna i da koristi tehnologije kako bi se izbjegle sporne situacije npr velika mala slova i kvacice. Bez njega pretraga bi bila netočna i ograničena.

ZADNJI ZADATAK

Elasticsearch ima značajnu prednost u odnosu na SQL upite tipa LIKE '%tekst%' zbog načina na koji indeksira i pretražuje podatke. Dok SQL mora prolaziti kroz cijeli tekst (što je sporo), Elasticsearch koristi inverted index koji omogućuje vrlo brzu pretragu. Također, Elasticsearch podržava naprednu jezičnu analizu poput tokenizacije, stemminga i ignoriranja velikih/malih slova, što daje relevantnije rezultate. Kod SQL LIKE upita nema razumijevanja jezika, već se radi samo o jednostavnom podudaranju stringova. Elasticsearch dodatno omogućuje rangiranje rezultata po relevantnosti (score), dok SQL vraća rezultate bez takvog rangiranja. Još jedna prednost je skalabilnost, jer Elasticsearch lako radi u distribuiranom okruženju s velikim količinama podataka. Zbog toga je posebno pogodan za aplikacije koje zahtijevaju brzu i pametnu pretragu, poput tražilica ili sustava preporuka.