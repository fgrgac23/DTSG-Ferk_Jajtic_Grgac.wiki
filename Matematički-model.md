# 1. Reprezentacija Git repozitorija grafom
Git repozitorij modeliramo kao usmjereni graf: G = (V,E) pri čemu je V skup svih commitova u repozitoriju, a E je skup svih usmjerenih bridova koji su u odnosima roditelja i djeteta između commitova.

Svaki commit je snimka projekta u određenom trenutku razvoja.  

## 1.1 Roditelji
Za svaki commit a ∈ V definaramo skup njegovih roditelja: **P(a) = { u ∈ V | (u,a) ∈ E}**. Bridovi su usmjereni od djeteta prema roditelju, pa (a, u) ∈ E znači da je u roditelj od a. Takva orijentacija odgovara načinu na koji Git sprema podatke, svaki commit sadrži identifikatore svojih roditelja, dok roditelj ne zna za svoju djecu.

Ukoliko commit ima **0** roditelja onda je on **korijenski** commit. Commit s **1** roditeljem je standardni, odnosno **obični** commit. Commit s **2 ili više** roditelja se naziva **merge** commit.

## 1.2 Vrsta grafa
Graf mora biti **aciklički**, odnosno ne smije sadržavati usmjereni ciklus. To znači da ne postoji put koji iz nekog commita vodi natrag do njega samoga.

**∀v∈V:(v,v)∉E+**

pri čemu je E+ tranzitivno zatvorenje relacije bridova.

Razlog je način nastanka commitova. Identifikator commita računa se iz sadržaja koji uključuje identifikatore roditelja, pa roditelji moraju postojati prije djeteta. Svaki brid zato vodi od kasnije nastalog prema ranije nastalom commitu i prateći bridove ne možemo se vratiti na početak.
Zato Git povijest možemo modelirati kao **DAG** **(Directed Acyclic Graph)**.

# 2. Relacija predaka

Na grafu definiramo relaciju predaka. Kažemo da je commit x predak commita y ako **postoji usmjereni put** od x do y. Relaciju označavamo s **x⪯y**, što znači da je x predak ili jednak commitu y.

## 2.1 Svojstva relacije
1) Refleksivnost
Svaki commit je sam sebi predak: **x⪯x**

2) Antisimetričnost
Ako je x predak od y, a y predak od x onda vrijedi **x = y**. Razlog tome je da graf nema cikluse.

3) Tranzitivnost
Ako je x predak od y,  y predak od  z, onda je x predak od z. 
**(a⪯b)∧(b⪯c)⇒a⪯c**
 
Relacija predaka zadovoljava refleksivnost, antisimetričnost i tranzitivnost pa je stoga to **relacija parcijalnog uređaja**.

 # 3. Skup predaka
Za svaki commit v definiramo skup predaka: **Anc(v) = {u∈V∣u⪯v}**

Ako imamo sljedeće povezanosti: A -> B -> C i B -> D, prema prethodno definiranoj relaciji predaka vrijedi da je skup predaka Anc(D)= {A,B,D}

Ova definicija nam je važna za operacije poput mergea. Razlog tome je što nam omogućuje pronalazak zajedničkih predaka dviju grana.

# 4. Zajednički preci i merge-base
Za dva commita x i y definiramo skup zajedničkih predaka:
**CA(x,y)=Anc(x) ∩ Anc(y)**

**CA(x,y)=Anc(x) ∩ Anc(y)**

Međutim, Git ne koristi bilo kojeg zajedničkog pretka, nego traži najbolje zajedničke pretke, odnosno one koji nisu preci nekog drugog zajedničkog pretka.

Definiramo skup najboljih zajedničkih predaka:
**MB(x,y)={v∈CA(x,y)∣∄w∈CA(x,y):v≺w}**
gdje v≺w znači da je v strogi predak od w.
 
To su maksimalni elementi skupa zajedničkih predaka s obzirom na relaciju ⪯. U prethodnom primjeru je{CA}(C, D) = {A, B} i i MB(C, D) ={B}.

# 5. Kriptografski model
## 5.1 Hash funkcija

Git svakom objektu daje ime na temelju njegova kriptografskog sažetka, odnosno hasha. Hash funkcija preslikava niz bitova proizvoljne duljine u niz fiksne duljine n: H : {0,1}* -> {0,1}^n

Koristit ćemo SHA-1. Neka od važnih svojstava funkcije H su: 
1) Determinističnost (isti ulaz uvijek daje isti sažetak)
2) Jednosmjernost (iz sažetka nije moguće pronaći ulaz)
3) Otpornost na kolizije (nije moguće da dva različita ulaza daju isti sažetak)

5.2 Git objekti
Git objekti su blob, tree, commit i tag. Blob predstavlja sadržaj jedne datoteke. Tree je popis datoteka i poddirektorija. Sadrži ime, način pristupa i identifikator bloba ili treea. Commit sadrži identifikator treea, identifikatori roditelja, autora, committer i poruku. Sadržaj taga je identifikator označenog objekta (najčešće commita), autor oznake i poruka.

Identifikator objekta o je sažetak njegova zapisa koji osim sadržaja uključuje vrstu i duljinu objekta:

 id(o) = H(zapis(o))

## 5.2 Merkle DAG i integritet povijesti

Commit sadrži identifikator treea i identifikatore roditelja, a tree identifikatore datoteka i poddirektorija. Identifikator svakog objekta tako ovisi o svemu što se iz tog objekta može dosegnuti. Takav se graf naziva Merkle DAG.

Teorem 1. Ako dva commita imaju isti identifikator, a među promatranim objektima nema kolizija, tada su im jednaki i sadržaj i cijela povijest.

 Teorem, odnosno tvrdnju 1 možemo dokazati/objasniti na sljedeći način. Iz jednakih identifikatora i odsutnosti kolizija slijedi da su zapisi jednaki. Jednaki su stoga i identifikatori treea i roditelja koje ti zapisi sadrže. Isti zaključak primijenimo na te objekte, pa na njihove i tako dalje. Graf je konačan i acikličan, pa postupak završava. 

Postoje i dvije posljedice. Promjena bilo kojeg commita mijenja njegov identifikator, a time i identifikatore svih njegovih potomaka. Tko zna identifikator zadnjeg commita, može otkriti svaku izmjenu povijesti. Sažetak pritom ne sprječava izmjenu, nego je čini vidljivom.

Druga posljedica je da postojećem commitu ne možemo promijeniti roditelja. Roditelj je dio zapisa, pa s drugim roditeljem nastaje novi commit s novim identifikatorom.

# 6. Model repozitorija
Repozitorij modeliramo kao uređenu trojku Repozitorij = (O, R, HEAD). 

O je konačan skup svih objekata. Commitovi iz O čine skup vrhova V, a njihovi zapisi određuju bridove E. Zato je graf G određen skupom O.
R: N -> V je funkcija koja imenu reference iz skupa N pridružuje commit. Reference su grane, oznake i udaljene grane.
HEAD je ime trenutne grane (ili izravno neki commit).

Grana nije niz commitova već pokazivač na jedan commit. Npr., R(main) = C znači da grana main pokazuje na C, a njezina je povijest skup Anc(C).

# 7. Git operacije kao transformacije grafa

Neka je x commit na koji pokazuje trenutna grana. Oznaka V' (oznaka je ustvari crtica) predstavlja stanje nakon provedene operacije.

## 7.1 Osnovne operacije

Commit dodaje novi vrh c i brid prema dosadašnjem commitu. Trenutna se grana pomiče na c:

 V' = V U {c} , E' = E U {(c, x)}


**Branch** dodaje novu referencu, R'(feature) = x. Skupovi V i E se ne mijenjaju.

**Clone** kopira skup objekata udaljenog repozitorija, a njegove grane sprema kao udaljene grane. Dalje kreira lokalnu granu koja pokazuje na isti commit.

**Fetch** dodaje objekte udaljenog repozitorija koje fale i ažurira samo udaljene grane:

$$O' = O \cup O_u$$



gdje je $O_u$ skup objekata dostupnih iz preuzetih grana. Unija je dobro definirana zahvaljujući sažetcima jer isti identifikator u oba repozitorija znači isti objekt.

**Pull** je kompozicija fetcha i mergea.

Nijedna od tih operacija ne uklanja i ne mijenja postojeće vrhove i bridove. Isto vrijedi i za operacije u nastavku. Događa se to da graf samo raste, a reference se pomiču.

## 7.2 Trosmjerno spajanje

Snimku commita c shvaćamo kao funkciju $S_c$ koja putanji datoteke pridružuje njezin sadržaj ili $\bot$ ako datoteka ne postoji. Za jednu datoteku neka je z sadržaj u zajedničkom pretku, n sadržaj u našoj, a t u tuđoj verziji:

```math
\mathrm{spoj}(z, n, t) =
\begin{cases}
n, & n = t \\
t, & n = z \\
n, & t = z \\
\text{konflikt}, & \text{inače}
\end{cases}
```

Ako je datoteku mijenjala samo jedna strana, uzima se njezina verzija. Ako su je obje strane promijenile različito, nastaje konflikt. Git u tom slučaju isto načelo pokušava primijeniti i na dijelove datoteke.

Sa $\mathrm{spoj}(S_z, S_n, S_t)$ označavamo primjenu pravila na sve datoteke.

## 7.3 Merge

Spajamo commit y u trenutnu granu koja pokazuje na x:

1) Ako je y⪯x nema se što spojiti.
2) Ako je x⪯y grana se samo pomakne na y. Novi commit ne nastaje.
3. Inače odaberemo z  \mathrm{MB}(x, y)$ i stvorimo merge commit $m$ sa snimkom $S_m = \mathrm{spoj}(S_z, S_x, S_y)$:

V' = V U { m }, E' = E U {(m, x), (m, y)}


Ovdje se vidi zašto je merge-base važan: bez zajedničkog pretka $z$ ne bismo znali koja je strana mijenjala datoteku.

Ako skup $\mathrm{MB}(x, y)$ ima više elemenata, Git ih prvo međusobno spoji u privremeni zajednički predak. Mini-git pojednostavljeno uzima onaj s najmanjim identifikatorom, pa se tada rezultat može razlikovati od Gitova.

## 7.4 Cherry-pick

Commit c s roditeljem p prenosimo na trenutnu granu. Nastaje novi commit c' s roditeljem x:

```math
S_{c'} = \mathrm{spoj}(S_p, S_x, S_c), \qquad E' = E \cup \{ (c', x) \}
```

Ulogu zajedničkog pretka ima roditelj p. Zato se prenosi promjena koju je uveo c. Commit c ostaje gdje je bio dok između c' i c ne postoji brid.

## 7.5 Rebase

Granu koja pokazuje na y prenosimo na commit x. Prenose se commitovi koji su u povijesti od y, ali ne i u povijesti od x:

L = Anc(y) \ Anc(x)


Iz L izostavimo merge commitove dok ostale poredamo od najstarijeg prema najnovijem te trebamo na svaki redom primjenjivati cherry-pick. Počinjemo od od x. Na kraju se grana pomakne na zadnju kopiju.

Za primjer napravimo da granu s commitovima D i E prenosimo na C:

 
<img width="776" height="260" alt="image" src="https://github.com/user-attachments/assets/6b5760ac-e60c-4975-9ff9-d23766ad74cd" />


Commitovi D' i E' imaju različite roditelje od D i E. Stoga po drugoj posljedici (prethodno opisanoj) imaju i nove identifikatore. Stari commitovi ostaju u skupu O, ali na njih više ne pokazuje ta grana. Zato se kaže da rebase prepisuje povijest jer zapravo stvara novu, a staru ostavlja bez reference.