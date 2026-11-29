# Opis problema
## Kontekst
Većina aplikacija razvija se u timovima, a za praćenje promjena u kodu koristi se sustav za kontrolu verzija. Najprihvatljivi je Git. Kada više ljudi radi na istom kodu u isto vrijeme, tada povijest projekta prestaje biti linearan niz verzija već postaje graf. Grane na kojima pojedini ljudi rade odvajaju se, razvijaju neovisno i na kraju ponovno spajaju.

## Problem
Programeri Git svakodnevno koriste, ali njegov unutarnji model često ne razumiju.

- operacije poput **merge**, **rebase** i **cherry-pick** mijenjaju povijest na načine koji nisu intuitivni, pa dolazi do izgubljenog rada i neočekivanih konflikata
- nije jasno zašto rebase "prepisuje povijest" i zašto commitovi nakon njega imaju nove identifikatore
- nije jasno kako Git odlučuje od koje točke spojiti dvije grane, i zašto to ponekad nije jednoznačno
- nije jasno kako Git jamči da povijest nije neprimjetno izmijenjena

U pozadini svih ovih pitanja nalazi se matematika: teorija grafova, relacije i kriptografija.

## Ciljevi
1. Formalno opisati Git repozitorij kao **usmjereni aciklički graf** i relaciju "biti predak" kao **parcijalni uređaj**.
2. Objasniti kako **kriptografske hash funkcije** i **Merkle struktura** jamče integritet povijesti.
3. Izraditi vlastitu pojednostavljenu implementaciju Gita (**mini-git**) u kojoj su operacije ostvarene kao operacije nad grafom, i provjeriti njezinu kompatibilnost sa stvarnim Gitom.
4. Izraditi **vizualizator** koji prikazuje graf repozitorija, skupove predaka i zajedničke pretke te složenije operacije kao transformacije grafa.
5. Primijeniti oba alata na **stvarne repozitorije** i interpretirati rezultate.

## Opseg
U dogovoru s mentorom projekt obuhvaća implementaciju i vizualizaciju. Koristi se jedan algoritam, uz teorijsko obrazloženje.