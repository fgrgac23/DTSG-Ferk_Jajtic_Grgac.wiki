Odabrani algoritam računa **merge-base**, tj. najbolje zajedničke pretke dvaju commitova. Oznake su uvedene na stranici [[Matematički model|Matematicki-model]].

Odabrali smo ga jer se na njega oslanja većina složenijih operacija: `merge` treba zajedničkog pretka, provjera za fast-forward i `rebase` koriste skupove predaka koje algoritam usput računa, a vizualizator ih prikazuje.

## Zadatak

- **Ulaz:** graf commitova $G = (V, E)$ i commitovi $a, b \in V$
- **Izlaz:** skup $\mathrm{MB}(a, b)$ maksimalnih elemenata skupa $\mathrm{CA}(a, b) = \mathrm{Anc}(a) \cap \mathrm{Anc}(b)$