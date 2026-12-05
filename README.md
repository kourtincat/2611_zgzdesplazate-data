# ZGZ Desplázate · datos abiertos

*by* **kourtin.** — medir, no suponer: lo que tarda de verdad el bus en Zaragoza, en abierto.

Datos abiertos y analítica **anónima** de [ZGZ Desplázate](https://desplazate.kourtin.com), la app de bus, tranvía y Bizi de Zaragoza.

**Visor público:** https://kourtincat.github.io/2611_zgzdesplazate-data/

**Código en GitHub:** [datos (este repositorio)](https://github.com/kourtincat/2611_zgzdesplazate-data) · [app ZGZ Desplázate](https://github.com/kourtincat/2611_zgzdesplazate)

Se actualiza cada noche desde el servidor de la app. Proyecto de investigación y desarrollo profesional personal de [Fleur Courtin (kourtin)](https://www.linkedin.com/in/kourtin/). No oficial: sin relación con Avanza Zaragoza ni con el Ayuntamiento de Zaragoza.

## Qué hay

| Fichero | Qué contiene |
|---|---|
| `resumen/puntualidad_lineas.csv` | Por línea, últimos 28 días: cuánto se desvía el tiempo que anuncia Avanza del paso real del bus (mediana, percentiles, % a tiempo ±2 min) |
| `resumen/puntualidad_postes.csv` | Lo mismo por línea, poste y tramo anunciado (0-2, 3-5, 6-10, 11-20, 21+ min) |
| `resumen/frecuencias.csv` | Minutos reales entre buses de una misma línea, por tipo de día y hora |
| `resumen/uso.csv` | Visitas a la app, postes y líneas más consultados, subidas («He subido») y bajadas más comunes |
| `resumen/incidencias.csv` | Alteraciones del servicio publicadas por Avanza |
| `dias/AAAA-MM-DD/*.csv` | Los mismos datos, día a día |
| `indice.json` | Días disponibles y fecha de la última actualización |

*Error* = minutos reales − minutos anunciados: positivo, el bus llegó más tarde de lo anunciado.

## Cómo se obtienen

- **Puntualidad y frecuencias:** las mide el propio servidor (no los usuarios). Consulta los tiempos públicos de Avanza de todos los postes de bus cada 15 minutos (y cada 30 s los que alguien está mirando), detecta cuándo pasa cada bus y lo compara con lo que se había anunciado.
- **Uso:** contadores anónimos de la app. Sólo se suman totales por día («el poste 236 se consultó 40 veces»).
  - **Sin** cookies, cuentas, identificadores, IPs ni ubicaciones.
  - Las subidas y bajadas se publican **sólo agregadas**, nunca registros sueltos con hora, para que no puedan delatar la rutina de nadie.
  - Las subidas marcadas lejos de la parada (dato de poco rigor) no se cuentan.
- **Incidencias:** el RSS público de «Alteraciones del servicio» de Avanza.

## Privacidad

Ningún fichero contiene datos personales: son estadísticas agregadas que no permiten identificar a nadie. Forma parte de la [política de privacidad de la app](https://desplazate.kourtin.com/info/privacidad).

## Licencia

Datos bajo [Creative Commons Atribución 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es): puedes usarlos y compartirlos citando «Desplázate Zaragoza (kourtin)».

Los tiempos de paso de origen son de Avanza Zaragoza; aquí sólo se publican estadísticas derivadas.

---

---

**ZGZ Desplázate** · *by* [**kourtin.**](https://kourtin.com)
