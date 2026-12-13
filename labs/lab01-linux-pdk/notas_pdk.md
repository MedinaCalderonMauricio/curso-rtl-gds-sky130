# Notas del PDK · Lab01

**Nombre:Medina Calderon Mauricio** 
**PDK_ROOT que usé:/foss/pdks** 
**Versión del PDK (hash de `ciel ls`):1689ac3f2dc763876eaf967227c7dfe831b031ae** 

## 1. Tres celdas por dentro

Llena la tabla con `./pdk_info.sh <celda>` (o `make celda CELDA=<celda>`).
La tercera celda la eliges tú.

| Celda | Área (µm²) | Ancho × Alto (µm) | Sitios unithd | Pines de señal |
| --- | --- | --- | --- | --- |
| sky130_fd_sc_hd__nand2_1 | 3.7536 |1.38 x 2.72  | 3 |A,B,Y  |
| sky130_fd_sc_hd__dfrtp_1 |25.024  |9.2 x 2.72  |20  |CLK, D, RESET_B,Q  |
| sky130_fd_sc_hd__inv_1 | 3.7536 |1.38 x 2.72  |3  |A,Y  |

## 2. Corners disponibles


Uno por renglón, como aparecen en el nombre del `.lib` (por ejemplo `tt_025C_1v80`).

- `ff_100C_1v65`
- `ff_100C_1v95`
- `ff_n40C_1v56`
- `ff_n40C_1v65`
- `ff_n40C_1v76`
- `ff_n40C_1v95`
- `ss_100C_1v40`
- `ss_100C_1v60`
- `ss_n40C_1v28`
- `ss_n40C_1v35`
- `ss_n40C_1v40`
- `ss_n40C_1v44`
- `ss_n40C_1v60`
- `ss_n40C_1v76`
- `tt_025C_1v80`
- `tt_100C_1v80`

## 3. Preguntas

1. ¿Por qué todas las celdas tienen el mismo alto?
   -Porque en el diseño digital con celdas estándar (*standard cells*), todas se colocan alineadas en filas horizontales (*rows* o sitios `unithd` de $2.72\ \mu\text{m}$ de alto) para compartir de forma continua los rieles de alimentación (`VPWR` arriba y `VGND` abajo) y permitir que las herramientas de emplazamiento (*placement*) las acomoden automáticamente sin dejar huecos ni hacer cortocircuitos.
2. Para revisar **setup** (que el reloj alcance), ¿qué corner usarías? ¿Y para **hold**? ¿Por qué?
   - **Para setup:** Usaría un corner lento (**Slow-Slow**, como `ss_100C_1v60` o `ss_100C_1v40`), porque con transistores lentos, alta temperatura ($100\ ^\circ\text{C}$) y bajo voltaje ($1.60\ \text{V}$ / $1.40\ \text{V}$) los retardos de propagación de la lógica son máximos, creando el peor escenario para que la señal llegue a tiempo antes del siguiente flanco de reloj.
   - **Para hold:** Usaría un corner rápido (**Fast-Fast**, como `ff_n40C_1v95`), porque con transistores rápidos, baja temperatura ($-40\ ^\circ\text{C}$) y alto voltaje ($1.95\ \text{V}$) los retardos son mínimos, haciendo más probable que el dato nuevo cambie demasiado rápido y sobrescriba el dato anterior antes de que el flip-flop termine de capturarlo.
3. El `dfrtp_1` es el flip-flop que usará el semáforo. ¿Cuántas `nand2_1` caben en su área?
   - Caben **$6.\overline{6}$** (es decir, **6 celdas completas** de `nand2_1` y sobra espacio), ya que el área de `dfrtp_1` es $25.024\ \mu\text{m}^2$ ($20$ sitios `unithd`) y la de `nand2_1` es $3.7536\ \mu\text{m}^2$ ($3$ sitios `unithd`): $25.024 / 3.7536 = 6.666...$ ($20 / 3 = 6.\overline{6}$).
