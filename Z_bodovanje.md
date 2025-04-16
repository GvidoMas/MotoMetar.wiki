# Kriteriji ocjenjivanja projekta (80 bodova)

## 1. Funkcionalnost i ispravnost (24 boda)

* Implementacija svih **definiranih** osnovnih funkcionalnosti (prema specifikaciji projekta) (**12 bodova**)
* Pouzdanost i stabilnost (demonstrirano kroz adekvatno testiranje, uspješno rukovanje predviđenim rubnim slučajevima, stabilan rad tijekom demonstracije) (**8 bodova**)
* Optimizacija performansi **relevantna za domenu projekta** (npr. zadovoljavavanje zahtjeva za rad u realnom vremenu, brzina odziva, propusnost, obrada podataka) (**4 boda**)

## 2. Korištenje Gita i proces verzioniranja (12 bodova)

* Redoviti, atomički commitovi s jasnim, konzistentnim i informativnim porukama (**4 boda**)
* Strukturirana organizacija grana (npr. korištenje *feature* grana, održavanje stabilnosti `main`/`master` grane) (**4 boda**)
* Evidencija kvalitetne kolaboracije (ako je timski projekt: smisleni *merge/pull requestovi* s opisima, konstruktivne povratne informacije kroz *code review*) (**4 boda**)

## 3. Arhitektura koda, optimizacija i efikasnost (12 bodova)

* Modularnost, čitljivost i održivost koda (slijedeći principe dobrog dizajna, jasna struktura) (**4 boda**)
* **Komentiranje koda i kvaliteta koda:** **Obvezno komentiranje javnih sučelja (zaglavlja, funkcije, klase, metode) prema Doxygen formatu;** opća kvaliteta i stil koda (**4 boda**)
* Efikasnost iskorištenja resursa (demonstrirana optimizacija potrošnje memorije i/ili CPU vremena, gdje je to kritično ili relevantno) (**2 boda**)
* Energetska efikasnost (ako je primjenjivo i zahtijevano za projekt, npr. ugradbeni/mobilni/IoT sustavi; demonstrirane specifične tehnike za smanjenje potrošnje) (**2 boda**)

## 4. Dokumentacija (16 bodova)

* `README.md` datoteka / Wiki (npr. na GitHubu): Sveobuhvatne i jasne upute za postavljanje okoline, prevođenje (build), instalaciju, konfiguraciju i pokretanje projekta (**8 bodova**)
* Tehnička dokumentacija: Opis arhitekture sustava, dizajn komponenti (dijagrami itd.) (**4 boda**)
* **Generirana dokumentacija koda:** **Automatski generirana (Doxygen) i objavljena (npr. GitHub Pages putem GitHub Actions) dokumentacija koda/API-ja temeljena na komentarima u kodu.
* Korisnička dokumentacija: Jasne upute za krajnjeg korisnika o korištenju svih funkcionalnosti sustava (ako projekt ima korisničko sučelje ili direktnu interakciju s korisnikom) (**4 boda**)

## 5. Robusnost i sigurnost (8 bodova)

* Rukovanje greškama (robusnost): Adekvatna detekcija, obrada i izvještavanje o očekivanim greškama; graciozna degradacija ili oporavak kod neočekivanih/neispravnih ulaza/stanja (npr. validacija ulaza) (**4 boda**)
* Primjena **primjerenih** sigurnosnih mjera (ovisno o prirodi projekta: npr. zaštita osjetljivih podataka pri pohrani/prijenosu, prevencija osnovnih ranjivosti poput *injection* napada, sigurno rukovanje korisničkim ulazima, osnovna autentifikacija/autorizacija ako sustav to zahtijeva) (**4 boda**)

## 6. Prezentacija i demonstracija projekta (8 bodova)

* Jasnoća i struktura izlaganja: Logično i razumljivo objašnjenje problema koji se rješava, predloženog rješenja, ključnih tehničkih aspekata (arhitektura, algoritmi) i postignutih rezultata (**3 boda**)
* Kvaliteta demonstracije: Uspješna demonstracija ključnih funkcionalnosti sustava uživo, sposobnost odgovaranja na pitanja i diskusije o projektu (**3 boda**)
* **Dostupnost materijala:** Prezentacija (npr. `.ppt`, `.pptx`, `.pdf`) korištena tijekom izlaganja **predana/committana u Git repozitorij projekta** (**2 boda**)