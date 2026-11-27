# 07 – Kikötések és értékkészletek – részletes megoldások

# 1. Értelmezési tartományok

## Mit kell észrevennünk?

Nevező nem lehet nulla; páros gyök alatt nemnegatív kifejezés kell; logaritmus argumentuma pozitív, alapja pozitív és 1-től különböző; a tangensnél $\cos=0$ tiltott.

## Megoldás lépésről lépésre

| Alpont | Feltétel levezetése | Eredmény |
|---|---|---|
| a | $x-2\ne0$ | $x\ne2$ |
| b | $|x+3|\ne0$ | $x\ne-3$ |
| c | $x-6\ge0$ | $x\ge6$ |
| d | $x+1\ge0$ | $x\ge-1$ |
| e | $4x>0$ | $x>0$ |
| f | $4x+5>0$ | $x>-\frac54$ |
| g | $x>0,\ x\ne1,\ 2x+4>0$ | $x>0,\ x\ne1$ |
| h | $\cos x\ne0$ | $x\ne\frac\pi2+k\pi$ |
| i | $x^2-2x-15=(x-5)(x+3)\ne0$ | $x\ne5,-3$ |
| j | $5-3x\ge0$ | $x\le\frac53$ |
| k | $x+2\ne0$ | $x\ne-2$ |
| l | $x+7>0,\ x-3\ne0$ | $x>-7,\ x\ne3$ |
| m | $x-4>0,\ x+1>0$ | $x>4$ |
| n | $3^x-9\ge0$ | $x\ge2$ |
| o | $(x+6)^2\ge0$ | $x\in\mathbb R$ |
| p | $|x-1|>0$ | $x\in\mathbb R\setminus\{1\}$ |
| q | $x^2-9\ge0$ | $x\le-3\ \text{vagy}\ x\ge3$ |
| r | $2x+\frac\pi4\ne\frac\pi2+k\pi$ | $x\ne\frac\pi8+k\frac\pi2$ |
| s | $\sin x>0\ \text{és}\ \cos x>0$ | $x\in(2k\pi,\frac\pi2+2k\pi)$ |
| t | $1-x^2>0$ | $-1<x<1$ |
| u | $\lg(x-1)\ge0$ | $x\ge2$ |
| v | $2-x\ge0,\ x>0$ | $0<x\le2$ |
| w | $\tan x\ \text{értelmezett és}\ 1-\tan^2x\ge0$ | $x\in[-\frac\pi4+k\pi,\frac\pi4+k\pi]$ |

## Ellenőrzés

A határpontokat visszahelyettesítjük: ahol a nevező nulla vagy a logaritmus argumentuma nulla, a pontot kizárjuk; a gyök alatt a nulla megengedett.

# 2. Értékkészletek

## Mit kell észrevennünk?

Az alapfüggvények ismert értékkészletét transzformáljuk: $a^x>0$, $-1\le\sin x,\cos x\le1$, $0\le\sin^2x\le1$, a páros gyök nemnegatív.

## Megoldás lépésről lépésre

| Alpont | Feltétel levezetése | Eredmény |
|---|---|---|
| a | $2^x\in(0,\infty)\Rightarrow2^x-4$ | $(-4,\infty)$ |
| b | $5^x\in(0,\infty)\Rightarrow5^x+2$ | $(2,\infty)$ |
| c | $-2^x<0\Rightarrow-2^x+1$ | $(-\infty,1)$ |
| d | $3\sin x+1$ | $[-2,4]$ |
| e | $2\cos x+3$ | $[1,5]$ |
| f | $-5\sin x-1$ | $[-6,4]$ |
| g | $\sqrt[4]x+1$ | $[1,\infty)$ |
| h | $\sqrt[4]{x+1}$ | $[0,\infty)$ |
| i | $|x-7|+4$ | $[4,\infty)$ |
| j | $|\sqrt x+4|=\sqrt x+4$ | $[4,\infty)$ |
| k | $\cos x\in[-1,1]\Rightarrow2^{\cos x}$ | $[\frac12,2]$ |
| l | $\sin^2x$ | $[0,1]$ |

## Ellenőrzés

Minden zárt végpontot valamely konkrét bemeneti érték felvesz; a nyílt exponenciális végpontokat a függvény csak megközelíti.

> Megjegyzés: a forrás kulcsában az 1.p és 1.t sor hiányos/ellentmondásos; itt a nyomtatott kifejezésekből matematikailag következő tartomány szerepel.
