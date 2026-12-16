# Reprezentacija Git repozitorija grafom
Git repozitorij modeliramo kao usmjereni graf: G = (V,E) pri čemu je V skup svih commitova u repozitoriju, a E je skup svih usmjerenih bridova koji su u odnosima roditelja i djeteta između commitova.

Svaki commit je snimka projekta u određenom trenutku razvoja.  

## Roditelji
Za svaki commit a ∈ V definaramo skup njegovih roditelja: P(a) = { u ∈ V | (u,a) ∈ E}. Bridovi su usmjereni od roditelja prema djetetu, zbog toga u prethodnoj definiciji imamo (u,a) ∈ E, u je dijete od a. Ovakva orijentacija olakšava prikaz razvoja projekta jer bridovi pokazuju smjer napredovanja povijesti.

Ukoliko commit ima 0 roditelja onda je on korijenski commit. Commit s 1 roditeljem je standardni (obični) commit. Commit s 2 ili više roditelja se naziva merge commit.

## Vrsta grafa
Graf mora biti **aciklički**, odnosno ne smije sadržavati usmjereni ciklus. To znači da ne postoji put koji iz nekog commita vodi natrag do njega samoga.

∀v∈V:(v,v)∉E+

∀v∈V:(v,v)∈/E+

pri čemu je E+ tranzitivno zatvorenje relacije bridova.

Zato Git povijest možemo modelirati kao **DAG** **(Directed Acyclic Graph)**.