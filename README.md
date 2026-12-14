# jamf-csv-lab

Laboratorio con DATOS FICTICIOS (seriales LAB...) para probar JAMF Desktop Management Tool.
Reproduce la estructura de myos-jamf-csv-names y sus casos especiales:

| Archivo | Caso |
|---|---|
| MAD, MIA, PHL | Formato estandar (max 0999); MIA con huecos |
| AAH | Max 1999 |
| EMP | Localizacion vacia (debe empezar en 0001) |
| FRA | Valor atipico FRALRND9999 (max 2999) |
| ATL, BCN | Sin cabecera ni marcadores Insert after/before |
| BLR | Dos rangos; el ultimo registro (1570) no es el mas alto (4045); sin 'Insert before'; un BLRDRND |
| NCE | Min 0322, rango 5101+, un NCEDRND |
| MUC | Rango 0000-0999 y 2001+ |
| ISR | Registro colocado despues del pie (anomalia) |

No contiene datos reales de ningun equipo.
