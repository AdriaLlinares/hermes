# HERMES

**Del dominio al fallo demostrado.** Una plataforma para hacer pentests autorizados con ayuda de IA: la IA hace el trabajo pesado y tú decides qué sale.

**[Ver la web](https://adriallinares.github.io/hermes/)** · **[Tocar la maqueta](https://adriallinares.github.io/hermes/maqueta.html)**

> **En desarrollo.** HERMES está diseñado, pero todavía no se puede usar. Aquí están la web, la maqueta y la explicación de lo que hará. Las capturas son de la maqueta y llevan datos inventados.

## Qué puedes hacer

- **Ver todo lo que hay en un dominio:** subdominios por niveles, tecnologías, direcciones antiguas y lo nuevo desde la última vez.
- **Leer el JavaScript sin leerlo tú:** rutas de la API, parámetros y funciones ocultas.
- **Saber por dónde empezar:** pistas ordenadas por impacto, probabilidad y esfuerzo.
- **Separar los CVE que importan** de los que no encajan con esa versión o esa configuración.
- **Demostrar un fallo sin romper nada,** con la prueba mínima y cuentas de prueba tuyas.
- **Terminar con el informe escrito,** con las evidencias de cada hallazgo.
- **Seguir programas de Bug Bounty** y parar si cambian sus reglas.
- **Trabajar en equipo,** compartiendo solo las auditorías que quieras.

## Cómo funciona

```mermaid
flowchart LR
  A[Alcance] --> B[Recon] --> C[Priorizar] --> D[Buscar fallos] --> E[Demostrar] --> F[Informe]
```

### 1. Recon: qué hay

Un mapa de todo lo que cuelga del dominio, con lo que está dentro y fuera del alcance.

![Mapa de subdominios de una tienda inventada](img/recon.png)

### 2. Priorizar: qué merece la pena

Cada pista se convierte en una hipótesis con su nota: impacto × probabilidad ÷ esfuerzo.

![Lista de hipótesis ordenadas por puntuación](img/priorizar.png)

### 3. Buscar fallos: comprobar cada pista

Un agente por hipótesis. Antes de enviar nada enseña las peticiones exactas y cuántas serán como máximo.

![Un agente pide permiso para una prueba de 12 peticiones como máximo](img/buscar-fallos.png)

### 4. Demostrar: confirmar que es real

Otro agente repite la prueba tres veces, sin saber cómo se encontró, e intenta desmontarla.

![Un fallo validado 3 de 3 veces, con su prueba y su gravedad](img/demostrar.png)

## Tú pones los límites

La IA no ejecuta nada. Pide una acción de una lista cerrada, y un programa sin IA comprueba, en este orden:

1. La acción está en la lista permitida.
2. La auditoría está activa.
3. El objetivo está dentro del alcance. Lo excluido siempre gana.
4. Las reglas permiten esa actividad.
5. Tiene el permiso que necesita. Escanear o probar un fallo lo aprueba una persona.
6. Queda margen de ritmo y de gasto.
7. La conexión va a donde dijo. Si redirige fuera del alcance, se corta.

## Uso responsable

HERMES es solo para sistemas propios o con autorización explícita y alcance claro. No incluye denegación de servicio, fuerza bruta de contraseñas, extracción de datos, persistencia, movimiento lateral ni evasión de defensas.

## Quién lo hace

[Adrià](https://adriallinares.github.io/) y [Alex](https://ednsqqor.github.io/) deciden qué se construye y con qué límites. El código lo escriben dos agentes de Claude, y cada uno revisa lo que hace el otro.
