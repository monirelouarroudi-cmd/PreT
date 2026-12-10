# Séance 7 — Préparation au contrôle‑bilan de mardi (TG‑E‑04)

**Niveau :** Terminale spécialité maths
**Support :** TG‑E‑04 « Préparation au contrôle‑bilan n° 4 » (1 h 45, calculatrice autorisée, 20 points)

**Compétences visées par la feuille :**

1. Limites de suites : formes indéterminées, quantité conjuguée, suites géométriques (Ex 1)
2. Suites $u_{n+1}=au_n+b$ + algorithmique (Python, `while`) (Ex 2)
3. Géométrie dans l'espace : sphère, plan, projeté orthogonal, distance (Ex 3, 4)
4. Problème de synthèse : suite géométrique, somme, limite, script (Ex 5)

> Cette séance est construite à partir de la feuille TG‑E‑04, qui précise que le contrôle porte sur « les mêmes compétences, sous d'autres formes ». Si d'autres chapitres sont au programme du contrôle, ajoute‑les en fin de séance.

---

## 0. Déroulé conseillé

| Durée | Contenu |
|---|---|
| 35 min | Cours : les 4 blocs à connaître (partie 1) |
| 20 min | Exercices faciles |
| 30 min | Exercices moyens |
| 25 min | Exercices difficiles |
| 10 min | Très difficile (si le rythme le permet) |
| Autonomie | TG‑E‑04 à faire **en temps limité** (1 h 45) sans le cours, puis corrigé en partie 3 |

---

# 1. Cours : les points à connaître

## 1.1 Limites de suites

### Limites de référence

$$\lim_{n\to+\infty} n=+\infty\qquad \lim_{n\to+\infty} n^2=+\infty\qquad \lim_{n\to+\infty}\sqrt n=+\infty\qquad \lim_{n\to+\infty}\frac1n=0$$

### Suite géométrique $q^n$

$$q>1:\ q^n\to+\infty\qquad -1<q<1:\ q^n\to0\qquad q\le-1:\ \text{pas de limite}$$

### Opérations

Somme, produit, quotient : on applique les règles, **sauf** dans les 4 formes indéterminées :

$$+\infty-\infty\qquad 0\times\infty\qquad \frac{\infty}{\infty}\qquad \frac00$$

### Méthodes pour lever une indétermination

| Situation | Méthode | Exemple |
|---|---|---|
| Polynôme ou fraction rationnelle en $n$ | **Factoriser par le terme dominant** | $n^2-10n=n^2\left(1-\frac{10}{n}\right)\to+\infty$ |
| Quotient de suites exponentielles | **Diviser par la plus grande base** | $\frac{2^n+3^n}{3^n}=\left(\frac23\right)^n+1\to1$ |
| Différence de racines | **Quantité conjuguée** | $\sqrt{n^2+n}-n=\frac{n}{\sqrt{n^2+n}+n}$ |

### Comparaison

- **Théorème des gendarmes :** si $u_n\le v_n\le w_n$ à partir d'un certain rang et $u_n$, $w_n$ tendent vers la même limite $\ell$, alors $v_n\to\ell$.
- **Comparaison :** si $u_n\le v_n$ et $u_n\to+\infty$, alors $v_n\to+\infty$.

### ⚠️ Erreurs classiques (celles de « Tégéhun », Ex 1)

- On ne peut **pas** écrire « $+\infty-\infty=0$ » : c'est une forme indéterminée.
- « En haut $2n$, en bas $n^2$, donc 2 » : on compare les **degrés**, ici la limite vaut $0$.
- « Le numérateur tend vers $+\infty$, donc le quotient aussi » : faux, le dénominateur compte aussi.
- « $\sqrt{n^2+n}$ ressemble à $n$ donc la limite est 0 » : l'écart $\sqrt{n^2+n}-n$ **n'est pas négligeable** ; il faut la quantité conjuguée.

## 1.2 Suites $u_{n+1}=au_n+b$ (arithmético‑géométriques)

Soit $u_{n+1}=au_n+b$ avec $a\ne1$.

**1. Point fixe :** $\ell=a\ell+b$ donc

$$\ell=\frac{b}{1-a}$$

**2. Suite auxiliaire :** $v_n=u_n-\ell$. Alors $v_{n+1}=a\,v_n$ : c'est une suite géométrique de raison $a$.

**3. Formule explicite :**

$$v_n=v_0\,a^n\qquad\Longrightarrow\qquad u_n=\ell+(u_0-\ell)\,a^n$$

**4. Limite :** si $-1<a<1$, alors $a^n\to0$ et $u_n\to\ell$.

### Somme d'une suite géométrique

$$1+q+q^2+\dots+q^n=\frac{1-q^{n+1}}{1-q}\quad(q\ne1)$$

Si $|q|<1$, cette somme tend vers $\dfrac1{1-q}$.

### Algorithme de seuil (Python)

On cherche le premier rang où $u_n$ dépasse un seuil $S$ :

```python
def seuil(S):
    u = 0
    n = 0
    while u <= S:
        u = 0.5 * u + 4
        n = n + 1
    return n
```

La boucle `while` continue **tant que** la condition d'arrêt n'est pas atteinte. On retourne `n` à la fin.

## 1.3 Géométrie dans l'espace : sphère

Dans un repère orthonormé, la sphère $\mathcal S$ de centre $\Omega(a;b;c)$ et de rayon $r$ a pour équation :

$$(x-a)^2+(y-b)^2+(z-c)^2=r^2$$

- **Sphère de diamètre $[AB]$ :** centre $\Omega$ = milieu de $[AB]$, rayon $r=\dfrac{AB}2$.
- **Appartenance :** $M\in\mathcal S\iff\Omega M=r$.

### Sphère et plan

On compare la distance $d=d(\Omega,\mathcal P)$ au rayon $r$ :

| Cas | Intersection |
|---|---|
| $d>r$ | vide |
| $d=r$ | **un point** : le plan est **tangent** ; le point de contact est le **projeté orthogonal** de $\Omega$ sur le plan |
| $d<r$ | un **cercle** de centre $H$ (projeté orthogonal de $\Omega$) et de rayon $\sqrt{r^2-d^2}$ |

Pour un plan donné par sa trace $z=k$ (plan « horizontal »), on remplace $z$ par $k$ dans l'équation de la sphère.

## 1.4 Plan, projeté orthogonal, distance

Plan $\mathcal P:\ ax+by+cz+d=0$, de vecteur normal $\vec n(a;b;c)$.

- **Traces sur les axes :** on pose deux coordonnées nulles. Axe $(Ox)$ : $y=z=0$ donc $x=-\frac da$.
- **Projeté orthogonal de $M$ :** $H=M+t\,\vec n$ avec $H\in\mathcal P$ (on résout en $t$).
- **Distance :**

$$d(M,\mathcal P)=MH=\frac{|ax_M+by_M+cz_M+d|}{\sqrt{a^2+b^2+c^2}}$$

- **Plans parallèles :** même vecteur normal. Pour trouver l'équation du plan parallèle passant par $A$ : on garde $(a;b;c)$ et on recalcule $d$ avec $A$.
- **Distance entre deux plans parallèles :** distance d'un point de l'un à l'autre.
- **Plans de coordonnées :** la distance de $(a;b;c)$ au plan $x=0$ est $|a|$ (idem pour $y$, $z$).

---

# 2. Exercices

## 🟢 Niveau facile

**F1 (limites).** Déterminer les limites :

- a) $\dfrac{3n^2+1}{n^2+5}$
- b) $-2n+7$
- c) $\left(\dfrac12\right)^n$
- d) $\dfrac{4^n}{3^n}$

**F2 (suite).** $u_0=0$ et $u_{n+1}=0{,}5u_n+3$. Calculer $u_1$, $u_2$ puis la limite éventuelle $\ell$.

**F3 (sphère).** Écrire l'équation de la sphère de centre $\Omega(1;-2;3)$ et de rayon $2$. Les points $A(1;-2;5)$ et $B(2;-2;3)$ lui appartiennent‑ils ?

**F4 (plan).** Plan $\mathcal P:\ x+2y+2z-6=0$. Donner ses points d'intersection avec les axes, puis $d(O,\mathcal P)$.

<details>
<summary><b>Corrections faciles</b></summary>

**F1.**

- a) Termes dominants : $\dfrac{3n^2}{n^2}$, donc la limite est $3$.
- b) $-2n\to-\infty$, donc la limite est $-\infty$.
- c) $-1<\frac12<1$, donc la limite est $0$.
- d) $\dfrac{4^n}{3^n}=\left(\dfrac43\right)^n$ et $\dfrac43>1$, donc la limite est $+\infty$.

**F2.** $u_1=0{,}5\times0+3=3$ ; $u_2=0{,}5\times3+3=4{,}5$.

$$\ell=0{,}5\ell+3\iff0{,}5\ell=3\iff\ell=6$$

**F3.**

$$(x-1)^2+(y+2)^2+(z-3)^2=4$$

- $A$ : $0+0+(5-3)^2=4$ ✔ donc $A\in\mathcal S$.
- $B$ : $(2-1)^2+0+0=1\ne4$ donc $B\notin\mathcal S$.

**F4.** Axe $(Ox)$ : $x=6$, point $(6;0;0)$. Axe $(Oy)$ : $2y=6$, point $(0;3;0)$. Axe $(Oz)$ : $2z=6$, point $(0;0;3)$.

$$d(O,\mathcal P)=\frac{|-6|}{\sqrt{1+4+4}}=\frac63=2$$
</details>

---

## 🟡 Niveau moyen

**M1 (limites avec conjugué).** Déterminer :

- a) $\sqrt{n^2+3n}-n$
- b) $n^2-5n$
- c) $\dfrac{3^n-2^n}{3^n+2^n}$

**M2 (suite + seuil).** $u_0=2$ et $u_{n+1}=0{,}8u_n+1$.

1. Calculer la limite $\ell$ de la suite si elle existe, puis poser $v_n=u_n-\ell$ et montrer que $(v_n)$ est géométrique.
2. En déduire $u_n$ en fonction de $n$ et sa limite.
3. À partir de quel rang a‑t‑on $u_n>4{,}99$ ?

**M3 (sphère et plans).** Sphère $\mathcal S$ de centre $\Omega(1;0;-2)$ et de rayon $3$.

1. Déterminer l'intersection de $\mathcal S$ avec le plan $z=0$.
2. Montrer que le plan $y=3$ est tangent à $\mathcal S$ et donner le point de contact.

**M4 (plan).** $\mathcal P:\ x-2y+2z-9=0$.

1. Déterminer le projeté orthogonal $H$ de $O$ sur $\mathcal P$ et $d(O,\mathcal P)$.
2. Donner l'équation du plan $\mathcal P'$ parallèle à $\mathcal P$ passant par $A(1;1;1)$, puis la distance entre $\mathcal P$ et $\mathcal P'$.

<details>
<summary><b>Corrections moyennes</b></summary>

**M1.**

a)

$$\sqrt{n^2+3n}-n=\frac{(n^2+3n)-n^2}{\sqrt{n^2+3n}+n}=\frac{3n}{\sqrt{n^2+3n}+n}=\frac{3}{\sqrt{1+\frac3n}+1}\longrightarrow\frac32$$

b) $n^2-5n=n^2\left(1-\dfrac5n\right)\to+\infty$ car $n^2\to+\infty$ et $1-\frac5n\to1$.

c) On divise par $3^n$ :

$$\frac{3^n-2^n}{3^n+2^n}=\frac{1-\left(\frac23\right)^n}{1+\left(\frac23\right)^n}\longrightarrow1$$

**M2.**

1. $\ell=0{,}8\ell+1\iff0{,}2\ell=1\iff\ell=5$. Puis

$$v_{n+1}=u_{n+1}-5=0{,}8u_n+1-5=0{,}8(u_n-5)=0{,}8\,v_n$$

Donc $(v_n)$ est géométrique de raison $0{,}8$ et $v_0=2-5=-3$.

2. $v_n=-3\times0{,}8^n$ donc

$$u_n=5-3\times0{,}8^n$$

Comme $-1<0{,}8<1$, $0{,}8^n\to0$ donc $u_n\to5$.

3. $u_n>4{,}99\iff3\times0{,}8^n<0{,}01\iff0{,}8^n<\frac1{300}\iff n>\frac{\ln300}{\ln1{,}25}\approx25{,}56$.

Donc **$n=26$**. (Vérification : $u_{25}\approx4{,}9887<4{,}99$ et $u_{26}\approx4{,}9909>4{,}99$.)

**M3.**

1. $z=0$ : $(x-1)^2+y^2+4=9\iff(x-1)^2+y^2=5$. C'est le cercle de centre $(1;0;0)$ et de rayon $\sqrt5$, dans le plan $z=0$.

2. $d(\Omega,\{y=3\})=|3-0|=3=r$ : le plan est **tangent**. Le point de contact est le projeté orthogonal de $\Omega$ :

$$(1;3;-2)$$

**M4.**

1. $\vec n(1;-2;2)$, $\|\vec n\|=3$. $H=(t;-2t;2t)$ :

$$t+4t+4t-9=0\iff t=1\quad\Rightarrow\quad H(1;-2;2)$$

$$d(O,\mathcal P)=OH=3\quad\left(\text{ou }\frac{|-9|}{3}=3\right)$$

2. $\mathcal P':\ x-2y+2z+d=0$ avec $A$ : $1-2+2+d=0$, donc $d=-1$ :

$$\mathcal P':\ x-2y+2z-1=0$$

Distance entre $\mathcal P$ et $\mathcal P'$ : distance de $A\in\mathcal P'$ à $\mathcal P$ :

$$\frac{|1-2+2-9|}{3}=\frac83$$
</details>

---

## 🟠 Niveau difficile

**D1 (suite complète).** $u_0=6$ et $u_{n+1}=\dfrac13u_n+2$.

1. Déterminer $\ell$ puis exprimer $u_n$ en fonction de $n$.
2. Calculer $S_n=u_0+u_1+\dots+u_n$ en fonction de $n$.
3. Écrire une fonction Python `seuil()` qui renvoie le plus petit $n$ tel que $|u_n-3|<10^{-4}$, puis donner sa valeur.

**D2 (sphère, plans tangents, cercle).** $A(0;1;2)$ et $B(4;-3;0)$, $\mathcal S$ la sphère de diamètre $[AB]$.

1. Donner le centre, le rayon et l'équation de $\mathcal S$.
2. Déterminer les plans tangents à $\mathcal S$ de vecteur normal $\vec n(2;-1;2)$ et leurs points de contact.
3. Montrer que le plan $\mathcal Q:\ 2x-y+2z-2=0$ coupe $\mathcal S$ selon un cercle : donner son centre et son rayon.

<details>
<summary><b>Corrections difficiles</b></summary>

**D1.**

1. $\ell=\frac13\ell+2\iff\frac23\ell=2\iff\ell=3$. Posons $v_n=u_n-3$ : $v_{n+1}=\frac13u_n+2-3=\frac13(u_n-3)=\frac13v_n$ et $v_0=3$.

$$v_n=3\left(\frac13\right)^n\qquad u_n=3+3\left(\frac13\right)^n=3+3^{1-n}$$

2.

$$S_n=3(n+1)+3\sum_{k=0}^{n}\left(\frac13\right)^k=3(n+1)+3\times\frac{1-\left(\frac13\right)^{n+1}}{1-\frac13}=3(n+1)+\frac92\left(1-\frac1{3^{n+1}}\right)$$

(Contrôle pour $n=5$ : $S_5\approx22{,}494$ avec les deux formes.)

3.

```python
def seuil():
    n = 0
    u = 6
    while abs(u - 3) >= 1e-4:
        u = u / 3 + 2
        n = n + 1
    return n
```

$|u_n-3|=3^{1-n}<10^{-4}\iff3^{n-1}>10^4$. Comme $3^8=6561<10^4<19683=3^9$, il faut $n-1\ge9$ : **$n=10$**.

**D2.**

1. Centre $\Omega$ = milieu de $[AB]$ : $\Omega(2;-1;1)$. $\overrightarrow{AB}(4;-4;-2)$, $AB=\sqrt{16+16+4}=6$, donc $r=3$.

$$(x-2)^2+(y+1)^2+(z-1)^2=9$$

2. $\|\vec n\|=3$. Un plan $2x-y+2z+d=0$ est tangent si $\dfrac{|4+1+2+d|}{3}=3$, soit $|7+d|=9$ : $d=2$ ou $d=-16$.

- Plan $2x-y+2z+2=0$ : point de contact $\Omega-\vec n=(0;0;-1)$. Contrôle : $0-0-2+2=0$ ✔.
- Plan $2x-y+2z-16=0$ : point de contact $\Omega+\vec n=(4;-2;3)$. Contrôle : $8+2+6-16=0$ ✔.

3. $d(\Omega,\mathcal Q)=\dfrac{|4+1+2-2|}{3}=\dfrac53<3$ : le plan coupe la sphère selon un cercle. Centre :

$$H=\Omega-\frac59\vec n=\left(\frac89;-\frac49;-\frac19\right)$$

Contrôle : $\frac{16}9+\frac49-\frac29-2=0$ ✔. Rayon :

$$\sqrt{9-\frac{25}9}=\sqrt{\frac{56}9}=\frac{2\sqrt{14}}{3}\approx2{,}49$$
</details>

---

## 🔴 Niveau très difficile

**TD1 (limites).**

1. Déterminer $\lim\left(\sqrt{n^2+n+1}-\sqrt{n^2-n+1}\right)$.
2. Soit $u_n=\dfrac{2n+(-1)^n}{n+1}$. Encadrer $u_n$ et déterminer sa limite.

**TD2 (billes dans un coin, version plane).** Dans un coin formé par deux murs perpendiculaires (axes $Ox$ et $Oy$), on range des disques tangents aux deux murs, de centre sur la bissectrice. Le disque $n+1$ est tangent au disque $n$ ; le premier disque a pour centre $\Omega_0(1;1)$ et pour rayon $r_0=1$.

1. Montrer que le centre d'un disque de rayon $r$ est $(r;r)$ et que la distance entre les centres de rayons $r$ et $r'<r$ est $\sqrt2\,(r-r')$.
2. En déduire $r'=(3-2\sqrt2)\,r$ puis $r_n$.
3. Calculer la limite de $D_n=2(r_0+\dots+r_n)$ et la comparer à $O\Omega_0+1$.
4. À partir de quel rang $r_n<10^{-3}$ ?

<details>
<summary><b>Corrections très difficiles</b></summary>

**TD1.**

1. Quantité conjuguée : le numérateur vaut $(n^2+n+1)-(n^2-n+1)=2n$, donc

$$\sqrt{n^2+n+1}-\sqrt{n^2-n+1}=\frac{2n}{\sqrt{n^2+n+1}+\sqrt{n^2-n+1}}=\frac{2}{\sqrt{1+\frac1n+\frac1{n^2}}+\sqrt{1-\frac1n+\frac1{n^2}}}\longrightarrow\frac22=1$$

2. $-1\le(-1)^n\le1$ donne

$$\frac{2n-1}{n+1}\le u_n\le\frac{2n+1}{n+1}$$

Les deux bornes tendent vers $2$ (on divise par $n$). Par le théorème des gendarmes, $u_n\to2$.

**TD2.**

1. Le disque de rayon $r$ est tangent aux axes : son centre est à distance $r$ de chaque axe, donc $(r;r)$. Deux disques tangents extérieurement : $\Omega\Omega'=r+r'$, et aussi $\Omega\Omega'=\sqrt{(r-r')^2+(r-r')^2}=\sqrt2\,(r-r')$.

2. $\sqrt2(r-r')=r+r'$ donne $r'(\sqrt2+1)=r(\sqrt2-1)$, d'où

$$r'=\frac{\sqrt2-1}{\sqrt2+1}\,r=(\sqrt2-1)^2\,r=(3-2\sqrt2)\,r$$

Donc $r_n=(3-2\sqrt2)^n$, de raison $q=3-2\sqrt2\approx0{,}1716$.

3.

$$D_n=2\times\frac{1-q^{n+1}}{1-q}\longrightarrow\frac{2}{1-q}=\frac{2}{2\sqrt2-2}=\frac1{\sqrt2-1}=\sqrt2+1$$

Or $O\Omega_0=\sqrt2$ donc $O\Omega_0+1=\sqrt2+1$. La somme des diamètres tend vers la distance de $O$ au point de la bissectrice le plus éloigné du premier disque : les disques s'accumulent vers le coin $O$.

4. $r_n<10^{-3}\iff n>\dfrac{3\ln10}{-\ln q}\approx3{,}92$. Donc **$n=4$** (vérification : $q^3\approx5{,}05\times10^{-3}$ et $q^4\approx8{,}67\times10^{-4}$).
</details>

---

# 3. Corrigé complet de TG‑E‑04

## Exercice 1 — Les quatre erreurs de Tégéhun (3 points)

**a.** $\dfrac{2n+1}{n^2+1}$.

- *Erreur :* il compare les termes dominants mais oublie le dénominateur, qui est d'un degré supérieur.
- *Bonne limite :*

$$\frac{2n+1}{n^2+1}=\frac{n\left(2+\frac1n\right)}{n^2\left(1+\frac1{n^2}\right)}=\frac1n\times\frac{2+\frac1n}{1+\frac1{n^2}}\longrightarrow0$$

**b.** $n^2-10n$.

- *Erreur :* on n'a **pas** $+\infty-\infty=0$ : c'est une forme indéterminée.
- *Bonne limite :* $n^2-10n=n^2\left(1-\frac{10}{n}\right)\to+\infty$.

**c.** $\dfrac{2^n+3^n}{3^n}$.

- *Erreur :* le dénominateur tend aussi vers $+\infty$ : c'est une forme $\frac\infty\infty$.
- *Bonne limite :*

$$\frac{2^n+3^n}{3^n}=\left(\frac23\right)^n+1\longrightarrow0+1=1$$

**d.** $\sqrt{n^2+n}-n$.

- *Erreur :* « ça ressemble à $n$ » ne justifie rien : forme $+\infty-\infty$.
- *Bonne limite :*

$$\sqrt{n^2+n}-n=\frac{n}{\sqrt{n^2+n}+n}=\frac1{\sqrt{1+\frac1n}+1}\longrightarrow\frac12$$

## Exercice 2 — Un réservoir au soleil (5 points)

**a.** `volume(3)` : on part de $u=0$.

| Tour | Calcul | $u$ |
|---|---|---|
| 1 | $0{,}5\times0+4$ | $4$ |
| 2 | $0{,}5\times4+4$ | $6$ |
| 3 | $0{,}5\times6+4$ | $7$ |

Donc `volume(3)` renvoie $7$.

**b.** `volume(20)` renvoie $7{,}999992\ldots$ : conjecture, la suite $(u_n)$ **converge vers 8** (le volume se rapproche de 8 litres sans jamais le dépasser).

**c.** La relation est $u_{n+1}=0{,}5u_n+4$, avec $u_0=0$.

$$v_{n+1}=u_{n+1}-8=0{,}5u_n+4-8=0{,}5(u_n-8)=0{,}5\,v_n$$

$(v_n)$ est géométrique de raison $0{,}5$ et de premier terme $v_0=-8$. Donc $v_n=-8\times0{,}5^n$ et

$$u_n=8-8\times\left(\frac12\right)^n=8\left(1-\frac1{2^n}\right)$$

Comme $-1<0{,}5<1$, $0{,}5^n\to0$ donc $u_n\to8$, ce qui confirme la conjecture. (Contrôle : $u_{20}=8-\frac8{2^{20}}\approx7{,}9999924$ ✔.)

**d.** $u_n>7{,}99\iff8\times0{,}5^n<0{,}01\iff2^n>800$. Comme $2^9=512<800<1024=2^{10}$ :

$$n=10\quad\text{(}u_9\approx7{,}984<7{,}99\text{ et }u_{10}\approx7{,}992>7{,}99\text{)}$$

**e.**

```python
def jour():
    u = 0
    n = 0
    while u <= 7.99:
        u = 0.5 * u + 4
        n = n + 1
    return n
```

Cette fonction renvoie $10$.

## Exercice 3 — Une sphère de diamètre donné (3 points)

$A(1;2;-1)$ et $B(3;-2;3)$.

**a.** Centre = milieu de $[AB]$ : $\Omega(2;0;1)$. $\overrightarrow{AB}(2;-4;4)$ donc $AB=\sqrt{4+16+16}=6$ et $r=3$.

$$(x-2)^2+y^2+(z-1)^2=9$$

**b.** On remplace $z$ par $3$ : $(x-2)^2+y^2+4=9$, soit

$$(x-2)^2+y^2=5$$

Intersection : le cercle de centre $(2;0;3)$, de rayon $\sqrt5$, situé dans le plan $z=3$.

**c.** $d(\Omega,\{x=5\})=|5-2|=3=r$ : le plan est **tangent** à $\mathcal S$. Le point de contact est le projeté orthogonal de $\Omega$ sur ce plan :

$$(5;0;1)$$

(Contrôle : $(5-2)^2+0+0=9$ ✔.)

## Exercice 4 — Un plan et ses traces (3 points)

$\mathcal P:\ 2x-y+2z-6=0$, $\vec n(2;-1;2)$.

**a.** Intersection avec les axes :

- $(Ox)$ : $2x=6$, point $(3;0;0)$.
- $(Oy)$ : $-y=6$, point $(0;-6;0)$.
- $(Oz)$ : $2z=6$, point $(0;0;3)$.

**b.** $H=O+t\vec n=(2t;-t;2t)$ avec $H\in\mathcal P$ :

$$4t+t+4t-6=0\iff9t=6\iff t=\frac23\quad\Rightarrow\quad H\left(\frac43;-\frac23;\frac43\right)$$

Distance : $OH=|t|\times\|\vec n\|=\dfrac23\times3=2$ (ou $\dfrac{|-6|}{3}=2$).

**c.** $\mathcal P':\ 2x-y+2z+d=0$ avec $O$ : $d=0$, donc $\mathcal P':\ 2x-y+2z=0$. La distance entre les deux plans est

$$d(O,\mathcal P)=2$$

## Exercice 5 — Des billes dans un coin (6 points)

**Partie A — Deux billes**

**a.** Distance de $\Omega_0(1;1;1)$ aux plans $x=0$, $y=0$, $z=0$ : $1$, $1$, $1$. Elle est égale au rayon $1$, donc la sphère est tangente aux trois plans.

**b.** Une sphère de rayon $r$ tangente aux trois plans, dans le coin des coordonnées positives, a son centre à distance $r$ de chaque plan : $\Omega_1(r;r;r)$.

$$\Omega_0\Omega_1=\sqrt{3(1-r)^2}=\sqrt3\,(1-r)$$

**c.** Tangence extérieure : $\Omega_0\Omega_1=1+r$. Donc

$$\sqrt3(1-r)=1+r\iff\sqrt3-1=r(\sqrt3+1)\iff r=\frac{\sqrt3-1}{\sqrt3+1}$$

En multipliant par $\sqrt3-1$ :

$$r=\frac{(\sqrt3-1)^2}{2}=\frac{4-2\sqrt3}{2}=2-\sqrt3\approx0{,}268$$

**Partie B — Une infinité de billes**

**a.** $(r_n)$ est géométrique de raison $q=2-\sqrt3$ et de premier terme $r_0=1$ :

$$r_n=(2-\sqrt3)^n$$

Comme $0<2-\sqrt3<1$, $\lim r_n=0$.

**b.**

$$D_n=2\times\frac{1-q^{n+1}}{1-q}\longrightarrow\frac{2}{1-q}=\frac{2}{\sqrt3-1}=\sqrt3+1$$

Or $O\Omega_0=\sqrt3$ donc $O\Omega_0+1=\sqrt3+1$ : la somme des diamètres des billes tend vers la longueur de $O$ à l'extrémité de la première bille le long de la diagonale. Les billes s'empilent le long de la diagonale **sans la dépasser** et s'accumulent vers le coin $O$.

**c.** Le script multiplie $r$ par $q=2-\sqrt3$ à chaque tour (donc $r=r_k$ après $k$ tours) et s'arrête dès que $r<0{,}001$ :

- $r_5\approx1{,}38\times10^{-3}\ge10^{-3}$,
- $r_6\approx3{,}7\times10^{-4}<10^{-3}$.

Le nombre $6$ est donc le **premier rang $k$ tel que $r_k<0{,}001$**. Il représente aussi le nombre de billes $r_0,\dots,r_5$ dont le rayon est encore supérieur ou égal à $0{,}001$ : ce sont les billes « visibles ».

---

# 4. Fiche mémo express (à relire avant le contrôle)

$$u_{n+1}=au_n+b\ \Rightarrow\ \ell=\frac{b}{1-a},\quad u_n=\ell+(u_0-\ell)a^n$$

$$1+q+\dots+q^n=\frac{1-q^{n+1}}{1-q}$$

$$(x-a)^2+(y-b)^2+(z-c)^2=r^2$$

$$d(M,\mathcal P)=\frac{|ax_M+by_M+cz_M+d|}{\sqrt{a^2+b^2+c^2}}$$

Sphère et plan : $d>r$ vide, $d=r$ tangent (contact = projeté orthogonal), $d<r$ cercle de rayon $\sqrt{r^2-d^2}$.

**Réflexes du jour J :**

- Écrire la **forme indéterminée** avant de la lever.
- Une suite $u_{n+1}=au_n+b$ : calculer $\ell$, poser $v_n=u_n-\ell$, conclure.
- Sphère : toujours commencer par centre et rayon.
- Tester un point après avoir trouvé une équation de plan.
- Algo : vérifier la condition du `while` (strict ou large) avec un petit cas.
