# phyd

**phyd** es la forma corta de **Murphy Hydra**.

- **Murphy**, por la ley de Murphy: si algo puede salir mal, saldrá mal. La skill recorre un proceso buscando cómo.
- **Hydra**, por la Hidra de la mitología griega: al cortarle una cabeza, le crecían dos. Resolver un riesgo también puede crear otros.

Es una skill para Claude que analiza un proceso completo y entrega un informe con flujograma, hallazgos, matriz de riesgos y tratamientos. Se complementa con [Raptor Bull](https://github.com/jrdev-audit/raptor-bull): una pregunta qué puede salir mal y la otra, qué sobra.

## Ejemplo

![Mapas de calor del caso ficticio, antes y después](ejemplos/compras-mapas.png)

Un proceso de compras ficticio: [la descripción que recibe](ejemplos/compras-proceso.md) y [el informe que entrega](ejemplos/compras-informe.html). GitHub muestra el informe como código; descárgalo y ábrelo en el navegador.

Una planilla del caso parecía trabajo repetido. Era lo único que detectaba facturas duplicadas.

## Uso

```
Analiza con phyd este proceso: [pasos, quién hace cada uno, controles y volumen]
```

Entrega el diagnóstico y se detiene para que lo revises. Después propone los tratamientos. Para recibir todo de una vez, pide un «análisis completo».

## Instalación

**Claude Code:** copia la carpeta `skills/phyd` en `~/.claude/skills/`.

**App de Claude:** comprime la carpeta `skills/phyd` en un ZIP y súbela como skill, si tu plan u organización lo permite.

## Límites

- Sin datos, las probabilidades son estimaciones. El informe dice cuáles.
- Analiza lo que le describes, no lo que ocurre en la práctica.
- No reemplaza una auditoría formal ni a un especialista.

## Licencia

© 2026 jrdev-audit. Licencia [CC BY 4.0](LICENSE).
