# i puntatori

📺 [il video su YouTube](https://www.youtube.com/watch?v=4KH0KN9DXHw) · 📝 [l'articolo su www.thelinuxnerd.it](https://www.thelinuxnerd.it/c-i-puntatori-in-c-spiegati-semplici/)

## installazione

```
sudo apt install build-essential
```
installa g++ e make.

Valore e indirizzo di una variabile, un puntatore a una variabile dello stack e un valore creato nello heap con `new`.

## compilare ed eseguire

```
make
./main
```

oppure senza make:

```
g++ -g -o main main.cpp
```

## cosa stampa

```
a: 7
&a: 0x7fff88a85820
ptr: 0x7fff88a85820
*ptr: 7
b: 7
c: 0x5a32171812c0
*c: 5
```

gli indirizzi cambiano a ogni esecuzione: `a`, `ptr` e `b` stanno nello stack, il `5` puntato da `c` sta nello heap.

## gli operatori

- `&a` — l'indirizzo della variabile `a`
- `int *ptr = &a;` — un puntatore che contiene l'indirizzo di `a`
- `*ptr` — il valore a cui punta `ptr`
- `int *c = new int(5);` — un intero creato nello heap
- `delete c;` — libera il valore nello heap: senza, quando `c` sparisce resta un memory leak
