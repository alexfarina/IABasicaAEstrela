# IABasicaAEstrela

Escena 3D en Unity cunlaberinto pequeno onde se visualiza o funcionamento do algoritmo **A\*** entre un
punto de inicio  e un punto de chegada , mostrando en cada paso como se actualizan os custos dos nodos ata atopar o camiño máis curto.

## Cambios feitos
- Tamaño do laberinto: reducido a (`10x10`) para visualizar mellor os nodos.
- Cámara: axustada a posición e rotación para ver todo o labirinto completo.

## Algoritmo A*
A* escolle en cada paso o nodo pendente co menor custo total (`f`) estimado segundo:

`f(n) = g(n) + h(n)`

- **g(n)**: custo real acumulado desde o inicio ata o nodo `n`.
- **h(n)**: estimación do que falta desde `n` ata a meta.
- **f(n)**: custo total estimado do camiño pasando por `n`.
