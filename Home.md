# Git repozitorij kao Merkle DAG

Projektni zadatak na temu **Distribuirani sustav za kontrolu programskog koda**.

**Mentor:** M. Maretić
**Tim:** Leonarda Ferk, Nikola Jajtić, Filip Grgac

## Ukratko o projektu

Git repozitorij možemo promatrati kao matematičku strukturu. Naime, git repozitorij je usmjereni aciklički graf (DAG) commitova u kojem se svaki čvor imenuje kriptografskim sažetkom svog sadržaja i sažetcima svojih roditelja. Takva se struktura naziva Merkle DAG.

U projektu izrađujemo:

- **mini-git**: vlastitu pojednostavljenu implementaciju Gita, kompatibilnu sa stvarnim Gitom
- **vizualizator**: alat koji crta graf repozitorija, ističe pretke i zajedničke pretke commitova te prikazuje složenije operacije kao transformacije grafa
