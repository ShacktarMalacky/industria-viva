# Industria Viva

Simulador de gestión industrial para navegador, en español. Dirige una fábrica, decide qué producir, desarrolla al equipo y compite por clientes dentro de una economía ficticia del juego.

**Jugar:** [Industria Viva en GitHub Pages](https://shacktarmalacky.github.io/industria-viva/) · **Guía:** [docs/GUIA-DE-JUEGO.md](docs/GUIA-DE-JUEGO.md)

## Empezar

Abre `index.html` en un navegador moderno o sirve el directorio con un servidor estático. No requiere cuenta, backend ni instalación. La partida y preferencias se guardan en el almacenamiento local del navegador. Si borras los datos del sitio o cambias de navegador/dispositivo, la partida local no se transfiere automáticamente: usa **⬇** para descargar una copia y **⬆** para importarla.

## Sistemas jugables

- Producción de cuatro productos, inventario y consumo de acero, componentes y madera.
- Ventas afectadas por precio, mercado y sucesos del juego; capital, reputación y cuota simulada.
- Contratación, roles, turnos, energía, hambre, ánimo, metas, relaciones y recuerdos del equipo.
- Investigación que desbloquea productos, mejoras de fábrica, contratos, logros y eventos con decisiones.
- Reloj pausable y velocidades 1×/2×/5×; el tiempo fuera de línea se limita a 12 horas de juego.
- Tema claro/oscuro, visibilidad de paneles, registro de sucesos y respaldo portable de la partida.

## Controles de la partida

- **Avanzar 1 hora / 1 día:** simula el tiempo manualmente. La fábrica también puede avanzar con el reloj real si no está pausado.
- **Comprar insumos:** compra 40 unidades de cada materia prima por $2,280 del juego.
- **Contratar:** agrega una persona por $2,200; máximo 10 integrantes.
- **Mejorar fábrica:** cuesta $12,000 por nivel de fábrica.
- **Investigar:** consume capital y desbloquea progresión, hasta nivel 3.
- **⬇ / ⬆:** exporta o importa el archivo JSON de la partida. Importar reemplaza la partida actual solo tras validación y confirmación.

Las cantidades, nombres de empresas, precios, subvenciones, eventos, dinero y porcentajes de mercado son **valores ficticios de la simulación**; no son estadísticas ni cotizaciones reales. Consulta [la guía](docs/GUIA-DE-JUEGO.md) para reglas y recuperación de partidas.

## Desarrollo y verificación

Es una página estática autocontenida en `index.html` (HTML, CSS y JavaScript inline), sin dependencias de instalación. Para validar localmente con Node.js:

```sh
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
import subprocess, tempfile, os
class Scripts(HTMLParser):
    def __init__(self): super().__init__(); self.inside=False; self.parts=[]; self.scripts=[]
    def handle_starttag(self,t,a):
        if t=='script' and not dict(a).get('src'): self.inside=True; self.parts=[]
    def handle_endtag(self,t):
        if t=='script' and self.inside: self.scripts.append(''.join(self.parts)); self.inside=False
    def handle_data(self,d):
        if self.inside: self.parts.append(d)
p=Scripts(); p.feed(Path('index.html').read_text(encoding='utf-8'))
assert p.scripts, 'No inline JavaScript found'
for script in p.scripts:
    with tempfile.NamedTemporaryFile('w', suffix='.js', delete=False) as f: f.write(script); name=f.name
    try: subprocess.run(['node','--check',name],check=True)
    finally: os.unlink(name)
print('Sintaxis JavaScript válida')
PY
```

GitHub Actions además comprueba el idioma/título del documento, sintaxis del script y que el servidor entregue la página. No hay servicio remoto ni sincronización entre dispositivos.

## Privacidad y limitaciones

La partida se almacena en `localStorage` en este navegador. El archivo exportado incluye el estado completo de la partida; no lo compartas si no quieres compartir ese progreso. No se envían telemetrías ni datos de una empresa real. La economía es un modelo de juego determinista/aleatorio, no asesoramiento financiero ni una simulación empresarial validada.
