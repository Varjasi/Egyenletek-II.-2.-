# 03 – Logaritmus: számolás és azonosságok – részletes megoldások

A logaritmus definíciója: $\log_a b=c\iff a^c=b$, ahol $a>0$, $a\ne1$, $b>0$.

# 1. Egész kitevőre visszavezethető logaritmusok

## Mit kell észrevennünk?

A logaritmus argumentumát az alap hatványaként írjuk fel.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_2 8=\log_2 2^3=3$ | $3$ |
| b | $\log_2 32=\log_2 2^5=5$ | $5$ |
| c | $\log_5 25=\log_5 5^2=2$ | $2$ |
| d | $\log_4 16=\log_4 4^2=2$ | $2$ |
| e | $\log_3 9=2$ | $2$ |
| f | $\log_2 128=\log_2 2^7=7$ | $7$ |
| g | $\log_9 81=2$ | $2$ |
| h | $\log_7 49=2$ | $2$ |
| i | $\log_4 64=3$ | $3$ |
| j | $\log_{11}121=2$ | $2$ |
| k | $\log_6 36=2$ | $2$ |
| l | $\log_8 64=2$ | $2$ |
| m | $\log_5 625=\log_5 5^4=4$ | $4$ |
| n | $\log_5 5=1$ | $1$ |
| o | $\log_{23}23=1$ | $1$ |
| p | $\log_{37}1=0$ | $0$ |
| q | $\log_2 4=2$ | $2$ |
| r | $\log_3 27=3$ | $3$ |
| s | $\log_5 125=3$ | $3$ |
| t | $\log_2 1024=10$ | $10$ |
| u | $\log_6 216=3$ | $3$ |
| v | $\log_3 81=4$ | $4$ |
| w | $\log_7 343=3$ | $3$ |
| x | $\lg100=2$ | $2$ |

## Ellenőrzés

Minden sorban az alap válaszként kapott kitevőjű hatványa pontosan az argumentum.

# 2. Törtek és gyökök logaritmusa

## Mit kell észrevennünk?

A reciprok negatív, az $n$-edik gyök pedig $1/n$ kitevőt ad.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_{12}144=\log_{12}12^2$ | $2$ |
| b | $\log_{13}169$ | $2$ |
| c | $\log_2 256$ | $8$ |
| d | $\log_3\frac13=\log_3 3^{-1}$ | $-1$ |
| e | $\log_6\frac16$ | $-1$ |
| f | $\log_9\frac19$ | $-1$ |
| g | $\log_2\frac14$ | $-2$ |
| h | $\log_2\frac1{32}$ | $-5$ |
| i | $\log_5\frac1{25}$ | $-2$ |
| j | $\log_3\frac1{81}$ | $-4$ |
| k | $\log_8\frac18$ | $-1$ |
| l | $\log_2\frac1{16}$ | $-4$ |
| m | $\log_3\frac19$ | $-2$ |
| n | $\log_9\frac1{81}$ | $-2$ |
| o | $\log_2\frac1{128}$ | $-7$ |
| p | $\log_2\frac1{512}$ | $-9$ |
| q | $\log_3\sqrt[5]{9}=\log_3 3^{2/5}$ | $\frac25$ |
| r | $\log_3\sqrt[3]{81}=\log_3 3^{4/3}$ | $\frac43$ |
| s | $\log_2\sqrt[6]{32}=\frac56$ | $\frac56$ |
| t | $\log_2\sqrt[7]{64}=\frac67$ | $\frac67$ |
| u | $\log_7\sqrt7$ | $\frac12$ |
| v | $\log_3\frac1{\sqrt[5]9}$ | $-\frac25$ |
| w | $\log_3\frac1{\sqrt[3]{81}}$ | $-\frac43$ |
| x | $\log_2\frac1{\sqrt[6]{32}}$ | $-\frac56$ |
| y | $\log_2\frac1{\sqrt[7]{64}}$ | $-\frac67$ |

## Ellenőrzés

A válaszokkal az alapot hatványozva minden esetben visszakapjuk az argumentumot.

# 3. Összetett számértékek

## Mit kell észrevennünk?

A műveleti sorrendet követjük: zárójel, logaritmus, gyök vagy hatvány, majd összeadás-kivonás.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_2 8-4=3-4$ | $-1$ |
| b | $\log_2(8-4)=\log_2 4$ | $2$ |
| c | $\frac{\log_2 8+\log_3 9}{\lg100+\log_5 25}=\frac{3+2}{2+2}$ | $\frac54$ |
| d | $\log_2\sqrt{7\cdot9+1}=\log_2\sqrt{64}=\log_2 8$ | $3$ |
| e | $2\log_3 9+9+9=2\cdot2+18$ | $22$ |
| f | $2\log_3(9+9+9)=2\log_3 27$ | $6$ |
| g | $\sqrt[3]{\log_3 81-3}=\sqrt[3]{4-3}$ | $1$ |
| h | $\sqrt{\log_2(32-16)}=\sqrt4$ | $2$ |
| i | $\log_4 8^2=\log_4 64$ | $3$ |
| j | $\log_8 4^3=\log_8 64$ | $2$ |
| k | $(\log_8 64)^3=2^3$ | $8$ |
| l | $2-|\log_3(1/27)|=2-|-3|$ | $-1$ |
| m | $\log_7(\sin\frac\pi2)=\log_7 1$ | $0$ |
| n | $\cos^2(\log_2 1)=\cos^2 0$ | $1$ |

> Megjegyzés: a forrás megoldókulcsa a 3.a alpontnál 1-et közöl, de a nyomtatott kifejezés $\log_2 8-4$, amelynek matematikailag helyes értéke $-1$.

# 4. Összegből szorzat

## Mit kell észrevennünk?

$\log_a x+\log_a y=\log_a(xy)$.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\lg4+\lg25=\lg100$ | $2$ |
| b | $\lg8+\lg125=\lg1000$ | $3$ |
| c | $\log_6 3+\log_6 12=\log_6 36$ | $2$ |
| d | $\log_4 2+\log_4 32=\log_4 64$ | $3$ |
| e | $\log_6 24+\log_6 1{,}5=\log_6 36$ | $2$ |

## Ellenőrzés

Az eredmény az alkalmazott logaritmusazonosság visszafelé használatával ellenőrizhető.

# 5. Különbségből hányados

## Mit kell észrevennünk?

$\log_a x-\log_a y=\log_a(x/y)$.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\lg(200/20)=\lg10$ | $1$ |
| b | $\log_7(98/2)=\log_7 49$ | $2$ |
| c | $\log_3(135/5)=\log_3 27$ | $3$ |
| d | $\log_5(8/40)=\log_5(1/5)$ | $-1$ |
| e | $\log_{12}(720/5)=\log_{12}144$ | $2$ |

## Ellenőrzés

Az eredmény az alkalmazott logaritmusazonosság visszafelé használatával ellenőrizhető.

# 6. Összeg és különbség együtt

## Mit kell észrevennünk?

Az összegek szorzattá, a kivonások osztássá alakíthatók.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_5(15\cdot35/21)=\log_5 25$ | $2$ |
| b | $\log_6(4\cdot27/3)=\log_6 36$ | $2$ |
| c | $\log_4(3/(2\cdot6))=\log_4(1/4)$ | $-1$ |
| d | $\lg(6\cdot50/3)=\lg100$ | $2$ |
| e | $\log_{12}(4\cdot\frac34/36)=\log_{12}(1/12)$ | $-1$ |
| f | $\lg(30\cdot45/135)=\lg10$ | $1$ |

## Ellenőrzés

Az eredmény az alkalmazott logaritmusazonosság visszafelé használatával ellenőrizhető.

# 7. Együttható bevitele a kitevőbe

## Mit kell észrevennünk?

$k\log_a x=\log_a x^k$.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $2\log_4 8=\log_4 8^2=\log_4 64$ | $3$ |
| b | $2\log_2 12-\log_2 18=\log_2(144/18)$ | $3$ |
| c | $\log_3 5+\log_3 45-2\log_3 5=\log_3 9$ | $2$ |
| d | $\log_6 9+2\log_6 2=\log_6 36$ | $2$ |
| e | $2\lg2+3\lg5-\lg50=\lg10$ | $1$ |

## Ellenőrzés

Az eredmény az alkalmazott logaritmusazonosság visszafelé használatával ellenőrizhető.

# 8. Alapcsere

## Mit kell észrevennünk?

$\log_a b=\frac{\lg b}{\lg a}=\frac{\log_c b}{\log_c a}$.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_3 2=\frac{\lg2}{\lg3}$ | $\frac{\lg2}{\lg3}$ |
| b | $\log_9 11=\frac{\lg11}{\lg9}$ | $\frac{\lg11}{\lg9}$ |
| c | $\log_{x^2}2=\frac{\log_x2}{\log_xx^2}=\frac{\log_x2}{2}=\frac1{2\log_2x}$ | $\frac1{2\log_2x}$ |

# 9. Az ötödik azonosság alkalmazása

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_x2+\log_2x=\frac1{\log_2x}+\log_2x=y+\frac1y$ | $y+\frac1y$ |
| b | $\log_{x^2}5+\log_{25}x=\frac1{2\log_5x}+\frac{\log_5x}{2}=\frac1{2y}+\frac y2$ | $\frac1{2y}+\frac y2$ |

# 10. Azonosságok bizonyítása

## Mit kell észrevennünk?

Mindegyik állítást alapcserével vagy a logaritmus definíciójával vezetjük le.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\log_{a^n}b=\frac{\log_ab}{\log_a a^n}=\frac1n\log_ab$ | $\frac1n\log_ab$ |
| b | $\log_ab\cdot\log_bc\cdot\log_ca=\frac{\ln b}{\ln a}\frac{\ln c}{\ln b}\frac{\ln a}{\ln c}$ | $1$ |
| c | $\log_{a^k}a^n=\frac{n\log a}{k\log a}$ | $\frac nk$ |
| d | $\frac{\log_ax}{\log_ay}=\frac{\ln x/\ln a}{\ln y/\ln a}$ | $\log_yx$ |
| e | $a^{\lg x/\lg a}=a^{\log_ax}$ | $x$ |
| f | $\log_{b^n}a^n=\frac{n\log a}{n\log b}$ | $\log_ba$ |

# 11. Az $a\circ b=a^{\lg b}$ művelet

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $a>0,\ b>0\Rightarrow a^{\lg b}>0$ | $a\circ b>0$ |
| b | $\lg(a\circ b)=\lg(a^{\lg b})=\lg a\lg b=\lg b\lg a$ | $a\circ b=b\circ a$ |
| c | $\lg(a\circ(b\circ c))=\lg a\lg b\lg c=\lg((a\circ b)\circ c)$ | $\text{asszociatív}$ |
| d | $\lg(a\circ(bc))=\lg a(\lg b+\lg c)=\lg((a\circ b)(a\circ c))$ | $a\circ(bc)=(a\circ b)(a\circ c)$ |

# 12. Értelmezési tartományok

## Mit kell észrevennünk?

A logaritmus argumentuma pozitív, az alap pozitív és 1-től különböző; a nevező nem lehet 0.

## Megoldás lépésről lépésre

| Alpont | Megoldás lépései | Válasz |
|---|---|---|
| a | $\lg(2x)-4:\ 2x>0$ | $x\in(0,\infty)$ |
| b | $\lg(2x-4):\ 2x-4>0$ | $x\in(2,\infty)$ |
| c | $\lg x^2:\ x^2>0$ | $\mathbb R\setminus\{0\}$ |
| d | $2\lg x:\ x>0$ | $(0,\infty)$ |
| e | $\lg(x^2-1):\ x^2-1>0$ | $(-\infty,-1)\cup(1,\infty)$ |
| f | $\log_{3x-6}6:\ 3x-6>0,\ 3x-6\ne1$ | $(2,\infty)\setminus\{\frac73\}$ |
| g | $\log_{6-2x}(x+1):\ x+1>0,\ 6-2x>0,\ 6-2x\ne1$ | $(-1,3)\setminus\{\frac52\}$ |
| h | $\frac{\lg x}{x-4}:\ x>0,\ x\ne4$ | $(0,\infty)\setminus\{4\}$ |
| i | $\frac3{\lg x}:\ x>0,\ \lg x\ne0$ | $(0,\infty)\setminus\{1\}$ |
| j | $\frac{x+7}{\log_x(x+4)}:\ x>0,\ x\ne1,\ x+4>0,\ \log_x(x+4)\ne0$ | $(0,\infty)\setminus\{1\}$ |
