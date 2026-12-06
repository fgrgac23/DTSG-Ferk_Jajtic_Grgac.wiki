# Podaci

## Vrsta podataka

Podaci u projektu su **stvarni Git repozitoriji**. Svaki repozitorij je autentičan skup podataka koji opisuje razvoj stvarnog softvera: tko je, kada i što mijenjao, te kako su se grane razvoja odvajale i spajale.

Iz svakog repozitorija izdvajamo:

- **graf commitova**: vrhovi su commitovi, a bridovi veze commita s njegovim roditeljima
- **graf objekata**: veze commit -> tree -> blob, tj. struktura snimki projekta
- **reference**: grane i oznake (pokazivači na commitove)

## Odabrani repozitoriji

Odabrali smo tri repozitorija različite veličine, kako bismo alate provjerili
na malom, srednjem i velikom grafu.

| Repozitorij | Poveznica | Veličina | Zašto |
| --- | --- | --- | --- |
| Naš projektni repozitorij | https://github.com/fgrgac23/DTSG-Ferk_Jajtic_Grgac | mali | Poznajemo mu povijest, raste kroz semestar, prvi testni primjer |
| Flask | https://github.com/pallets/flask | srednji | Poznati Python web framework s mnogo suradnika i puno spajanja grana |
| Git | https://github.com/git/git | velik | Repozitorij samog Gita, velik graf s neobičnim slučajevima |

## Osnovna statistika

Stanje na dan 6. 12. 2026.

| Podatak | Naš repozitorij | Flask | Git |
| --- | --- | --- | --- |
| Broj commitova (vrhova) | 3 | 5.607 | 86.479 |
| Broj merge commitova | 0 | 1.738 (31 %) | 21.851 (25 %) |
| Broj grana | 1 | 4 | 8 |
| Broj oznaka (tagova) | 0 | 69 | 1.020 |
| Broj korijenskih commitova | 1 | 1 | 9 |
| Najveći broj roditelja jednog commita | 1 | 2 | 10 |
| Broj različitih autora | 1 | 875 | 2.762 |
| Razdoblje | od 11/2026. | 2010. - 2026. | 2005. - 2026. |

Naš repozitorij je zasad linearan. Kako budemo radili u granama i spajali ih, postat će pravi DAG, pa ćemo statistiku ažurirati.

### Zanimljivosti u podacima

- **Git ima 9 korijenskih commitova.** U repozitorij su s vremenom spojeni zasebni projekti s vlastitom poviješću (npr. alat gitk). Graf zato ima više vrhova bez roditelja, što pokazuje da DAG ne mora imati jedinstven početak.
- **Jedan commit u Gitu ima 10 roditelja.** To je takozvani *octopus merge*, kojim se odjednom spaja više grana. Izlazni stupanj vrha u grafu commitova dakle nije ograničen na 2.
- **Udio merge commitova** u oba open-source repozitorija iznosi 25–31 %. Povijest stvarnih projekata stoga je izrazito nelinearna, i nije stablo nego DAG.

## Način prikupljanja

Repozitoriji se preuzimaju u obliku koji sadrži samo commitove, bez datoteka, jer je za graf commitova to dovoljno, a preuzimanje je puno manje i brže:

```bash
git clone --bare --filter=tree:0 https://github.com/pallets/flask.git
git clone --bare --filter=tree:0 https://github.com/git/git.git
```

- `--bare`: preuzima samo repozitorij, bez radnog direktorija
- `--filter=tree:0`: preuzima samo commitove, treeovi i blobovi dohvaćaju se tek kad zatrebaju

Za prikaz objekata ispod commita (commit -> tree -> blob) koristi se običan `git clone` repozitorija Flask.

Statistika se računa standardnim Git naredbama:

```bash
git rev-list --all --count                        # broj commitova
git rev-list --all --merges --count               # broj merge commitova
git for-each-ref refs/heads | wc -l               # broj grana
git tag | wc -l                                   # broj oznaka
git rev-list --all --max-parents=0 | wc -l        # broj korijenskih commitova
git log --all --format="%ae" | sort -u | wc -l    # broj različitih autora
git log --all --format="%H %P"                    # popis bridova grafa
```

Zadnja naredba za svaki commit ispisuje njegov sažetak i sažetke roditelja, što je izravno popis bridova grafa. Taj ispis služi kao ulaz za vizualizator i kao kontrolni podatak za provjeru našeg mini-gita.

Preuzeti repozitoriji ne spremaju se u repozitorij projekta. Podaci se uvijek mogu ponovno dobiti gornjim naredbama. Brojevi se s vremenom mijenjaju jer su projekti i dalje aktivni.

## Ručno izrađeni primjeri

Za demonstraciju pojedinih pojmova izrađujemo male repozitorije s točno poznatom strukturom. Spremaju se u direktorij `examples/`.

| Primjer | Što pokazuje |
| --- | --- |
| `linearno` | Povijest bez grananja, graf je put |
| `fast-forward` | Grana spojena bez novog commita, samo pomicanjem pokazivača |
| `merge` | Grana spojena merge commitom s dva roditelja |
| `criss-cross` | Dva jednako dobra zajednička pretka, merge-base nije jedinstven |
| `rebase-cherry-pick` | Nastanak novih commitova s novim sažecima |