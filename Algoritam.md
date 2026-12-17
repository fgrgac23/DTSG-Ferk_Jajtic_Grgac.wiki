Odabrani algoritam računa **merge-base**, tj. najbolje zajedničke pretke dvaju commitova. Oznake su uvedene na stranici [[Matematički model|Matematicki-model]].

Odabrali smo ga jer se na njega oslanja većina složenijih operacija: `merge` treba zajedničkog pretka, provjera za fast-forward i `rebase` koriste skupove predaka koje algoritam usput računa, a vizualizator ih prikazuje.

## Zadatak

- **Ulaz:** graf commitova $G = (V, E)$ i commitovi $a, b \in V$
- **Izlaz:** skup $\mathrm{MB}(a, b)$ maksimalnih elemenata skupa $\mathrm{CA}(a, b) = \mathrm{Anc}(a) \cap \mathrm{Anc}(b)$

## Ideja

Izravno po definiciji trebalo bi usporediti svaki par zajedničkih predaka, što je na velikom grafu presporo. Sljedeća lema pokazuje da je dovoljno pogledati roditelje.

**Lema.** Zajednički predak $c \in \mathrm{CA}(a, b)$ nije maksimalan ako i samo ako je roditelj nekog elementa skupa $\mathrm{CA}(a, b)$.

*Dokaz.*

(⇐) Ako je $c$ roditelj nekog $d \in \mathrm{CA}(a, b)$, onda je $c \preceq d$ i $c \neq d$, pa $c$ nije maksimalan.

(⇒) Ako $c$ nije maksimalan, postoji $d \in \mathrm{CA}(a, b)$, $d \neq c$, takav da je $c \preceq d$. Zato postoji put od $d$ do $c$ duljine barem 1. Neka je $e$ predzadnji vrh tog puta. Tada je $c$ roditelj od $e$. Kako je $e \preceq d$, a $d$ je predak i od $a$ i od $b$, po tranzitivnosti je i $e \in \mathrm{CA}(a, b)$. ∎

Merge-base su dakle zajednički preci koji nisu roditelji nijednog drugog zajedničkog pretka.

## Koraci

1. Pretraživanjem u širinu (BFS) iz $a$ odrediti $\mathrm{Anc}(a)$.
2. Pretraživanjem u širinu iz $b$ odrediti $\mathrm{Anc}(b)$.
3. Izračunati presjek $\mathrm{CA} = \mathrm{Anc}(a) \cap \mathrm{Anc}(b)$.
4. Skupiti sve roditelje elemenata iz $\mathrm{CA}$ u skup $N$.
5. Vratiti $\mathrm{CA} \setminus N$.

## Pseudokod

```text
funkcija PRECI(G, x):
    posjećeni ← {x}
    red ← [x]
    dok red nije prazan:
        u ← ukloni prvi element iz reda
        za svakog roditelja v od u:
            ako v nije u posjećeni:
                dodaj v u posjećeni
                dodaj v na kraj reda
    vrati posjećeni

funkcija MERGE_BASE(G, a, b):
    CA ← PRECI(G, a) ∩ PRECI(G, b)
    N ← ∅
    za svaki c iz CA:
        za svakog roditelja p od c:
            dodaj p u N
    vrati CA \ N
```

## Primjer

Primjer `criss-cross`, tražimo $\mathrm{MB}(P, Q)$:

```mermaid
graph RL
    X --> K
    Y --> K
    P --> X
    P --> Y
    Q --> Y
    Q --> X
```

| Korak | Rezultat |
| --- | --- |
| 1. preci od P | {P, X, Y, K} |
| 2. preci od Q | {Q, Y, X, K} |
| 3. presjek CA | {X, Y, K} |
| 4. roditelji N | {K} (roditelj od X i od Y) |
| 5. CA \ N | **{X, Y}** |

Dobivamo dva merge-basea, što potvrđuje i naredba `git merge-base --all P Q`.

## Ispravnost

**Teorem.** Algoritam uvijek završava i vraća točno skup $\mathrm{MB}(a, b)$.

*Dokaz.* Svaki se vrh u red dodaje najviše jednom, a graf je konačan, pa BFS završava. BFS iz $x$ posjećuje točno vrhove do kojih postoji put iz $x$, a to je po definiciji skup $\mathrm{Anc}(x)$. Korak 3 zato daje $\mathrm{CA}(a, b)$. Po lemi se u koracima 4 i 5 uklanjaju točno elementi koji nisu maksimalni, pa ostaje $\mathrm{MB}(a, b)$. ∎

Ako commitovi nemaju zajedničkog pretka, presjek je prazan i algoritam vraća prazan skup.

## Složenost

Neka je $n$ broj commitova, a $m$ broj bridova.

| Korak | Vrijeme |
| --- | --- |
| Dva BFS-a | O(n + m) |
| Presjek | O(n) |
| Skupljanje roditelja | O(n + m) |
| Razlika skupova | O(n) |
| **Ukupno** | **O(n + m)** |

Vrijeme za operacije nad skupovima je očekivano, uz hash tablice. Memorijska složenost je O(n), uz sam graf koji zauzima O(n + m).

Git koristi srodan postupak: iz oba commita obilazi graf istodobno, od novijih commitova prema starijima, i staje čim daljnji obilazak ne može promijeniti rezultat. Zato najčešće ne mora obići cijelu povijest. Naša je inačica jednostavnija i lakše ju je dokazati, a u najgorem slučaju obilazi sve pretke.

## Implementacija

Graf je rječnik koji sažetku commita pridružuje popis roditelja. Čita se iz ispisa naredbe opisane na stranici [[Podaci]].

```python
import subprocess
from collections import deque


def ucitaj_graf(repo):
    """Učitava graf commitova iz stvarnog repozitorija."""
    ispis = subprocess.run(
        ["git", "-C", repo, "log", "--all", "--format=%H %P"],
        capture_output=True, text=True, check=True).stdout
    graf = {}
    for redak in ispis.splitlines():
        commit, *roditelji = redak.split()
        graf[commit] = roditelji
    return graf


def preci(graf, x):
    """Skup Anc(x): svi preci commita x, uključujući x."""
    posjeceni = {x}
    red = deque([x])
    while red:
        u = red.popleft()
        for v in graf[u]:
            if v not in posjeceni:
                posjeceni.add(v)
                red.append(v)
    return posjeceni


def merge_base(graf, a, b):
    """Skup MB(a, b): maksimalni zajednički preci."""
    zajednicki = preci(graf, a) & preci(graf, b)
    roditelji = {p for c in zajednicki for p in graf[c]}
    return zajednicki - roditelji
```

## Primjena u operacijama

| Operacija | Kako koristi algoritam |
| --- | --- |
| `merge`, već spojeno | $\mathrm{MB}(a, b) = \lbrace b \rbrace$ |
| `merge`, fast-forward | $\mathrm{MB}(a, b) = \lbrace a \rbrace$ |
| `merge`, trosmjerni | element skupa $\mathrm{MB}(a, b)$ je zajednički predak $z$ u funkciji $\mathrm{spoj}$ |
| `rebase`, `log a..b` | commitovi iz $\mathrm{Anc}(b) \setminus \mathrm{Anc}(a)$ |
| `cherry-pick` | ne traži merge-base, ulogu pretka ima roditelj prenesenog commita |

Prva dva retka vrijede jer je $b \preceq a$ ako i samo ako je $b$ najveći element skupa $\mathrm{CA}(a, b)$, i obratno za $a$.

## Provjera na stvarnim podacima

Rezultat smo usporedili s naredbom `git merge-base --all a b` na slučajno odabranim parovima commitova (stanje 16. 12. 2026.).

| Repozitorij | Vrhova | Bridova | Parova | Razlika | Prosječno vrijeme |
| --- | --- | --- | --- | --- | --- |
| Flask | 5.607 | 7.344 | 2.000 | 0 | 1,6 ms |
| Git | 86.702 | 108.698 | 500 | 0 | 81,3 ms |

U repozitoriju Git za 41 od 500 parova zajednički predak ne postoji, što je moguće jer graf ima 9 korijenskih commitova.

Višestruki merge-base nije samo teorijski slučaj. Naredbom `git merge-base --all` provjerili smo sva povijesna spajanja dvaju roditelja:

| Repozitorij | Spajanja s dva roditelja | Više od jednog merge-basea |
| --- | --- | --- |
| Flask | 1.738 | 2 (0,1 %) |
| Git | 21.907 | 926 (4,2 %) |
