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