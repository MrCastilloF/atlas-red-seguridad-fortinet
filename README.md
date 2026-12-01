# Atlas · Red y seguridad Fortinet

Demo estática de una topología de red y ciberseguridad Fortinet: **4 zonas, 13 nodos, 13 enlaces y 5 riesgos**, más el BOM completo del proyecto (16 líneas). El mapa es interactivo: cada equipo se abre en un panel con su función, su ficha y sus conexiones; cada enlace indica qué transporta.

Sin backend, sin dependencias externas y sin build: HTML, CSS y JavaScript servidos tal cual desde GitHub Pages.

**Demo en vivo:** https://mrcastillof.github.io/atlas-red-seguridad-fortinet/

---

## Qué incluye

| Sección | Contenido |
|---|---|
| Portada | Cifras del proyecto calculadas desde los datos: zonas, nodos, enlaces, líneas de BOM, unidades y riesgos |
| Mapa interactivo | Zonas (Internet, Perímetro, Núcleo, LAN y Wi-Fi), nodos con icono, enlaces animados, filtros por capa, interruptores de flujos, etiquetas y panel |
| Leyenda | Colores de zona, tipos de enlace (WAN, salida a Internet, troncal/FortiLink, servicio en nube, acceso/PoE) y marca de riesgo |
| BOM | Las 16 líneas con SKU, descripción y cantidad, filtrables por equipos, suscripciones y óptica. Sin precios |
| Riesgos | Los cinco riesgos declarados (R1–R5); al pulsarlos se abre el equipo relacionado en el mapa |
| Acerca de | Propósito, alcance, fuentes y límites de la demo |
| Versión móvil | El mapa SVG se sustituye por una lista por zonas; el panel aparece al seleccionar un equipo |

## Fuentes

La demo se construyó **solo** con dos archivos de referencia del proyecto:

1. **BOM del proyecto** — 16 líneas: FortiGate 120G en bundle de 3 años, 2 FortiSwitch 1024E, 4 FortiSwitch 124G-FPOE, 6 FortiSwitch 124F, 34 transceptores SFP+SR, 9 FortiAP 243K, 2 FortiAP 231K, inyectores PoE y cables DAC, con sus suscripciones FortiCare.
2. **Diagrama de topología `.drawio`** — 4 zonas, 13 nodos, 13 enlaces y 5 riesgos declarados.

> **Nota de trazabilidad:** estos dos archivos no venían adjuntos al prompt de construcción; se tomaron del proyecto local donde están registrados. Los archivos originales **no se publican** en este repositorio: contienen información del proyecto y del cliente. En el repositorio solo está la representación de la topología, sin nombres de cliente ni direcciones IP.

Todo dato que no está en esas fuentes se omitió. No hay métricas de desempeño, precios, SLAs, certificaciones ni casos de uso inventados.

## Estructura

```
.
├─ index.html            estructura y símbolos SVG de los iconos
├─ assets/
│  ├─ styles.css         diseño completo (tema oscuro, responsive, accesibilidad)
│  ├─ data.js            modelo: zonas, nodos, enlaces, riesgos y BOM
│  └─ app.js             render del mapa, panel, filtros, tooltips y tabla
├─ README.md
├─ LICENSE               MIT
└─ .gitignore
```

## Ejecutar en local

No requiere instalación. Dos opciones:

```bash
# 1) abrir directamente
#    doble clic en index.html

# 2) servir por HTTP (recomendado)
python -m http.server 8000
# http://127.0.0.1:8000/
```

Los scripts son clásicos (no módulos ES), así que la demo funciona también con `file://`.

## Publicar en GitHub Pages

El repositorio se publica en la rama `main`, en la raíz. Pasos:

1. Sube el proyecto (comandos más abajo).
2. En GitHub entra a **Settings → Pages**.
3. En *Build and deployment* elige **Source: Deploy from a branch**.
4. Selecciona **Branch: `main`** y carpeta **`/ (root)`**. Guarda.
5. Espera el primer build (1–2 minutos). La URL queda:
   **https://mrcastillof.github.io/atlas-red-seguridad-fortinet/**

El archivo `.nojekyll` ya está incluido para que GitHub Pages no procese el sitio con Jekyll.

## Comandos git

```bash
# desde la carpeta del proyecto
git init -b main
git add .
git commit -m "Atlas: mapa interactivo de red y seguridad Fortinet"

# crear el repositorio remoto (una vez) y publicar
gh repo create atlas-red-seguridad-fortinet --public --source=. --remote=origin --push

# alternativa sin gh: crear el repo vacío en github.com y luego
git remote add origin https://github.com/MrCastilloF/atlas-red-seguridad-fortinet.git
git push -u origin main
```

Para actualizaciones posteriores:

```bash
git add .
git commit -m "Ajuste del mapa"
git push
```

## Verificación hecha

- Renderizado en navegador real (Chrome headless) a 1440 px y a ancho móvil (500 px, reglas de ≤760 px): sin desbordamiento horizontal (`scrollWidth` 485 < viewport 500).
- Sin errores de consola, sin peticiones externas: los iconos son SVG en línea y no hay fuentes ni CDN.
- Interacciones comprobadas: filtros por capa, interruptores, selección de nodo con panel, tooltips, tabla filtrable y atajos (Esc cierra el panel).
- Contadores y tablas se calculan desde `data.js`: no hay cifras escritas a mano.

## Licencia

MIT. Ver [LICENSE](LICENSE).
