# Industria Viva

Simulador industrial jugable en el navegador. Dirige una fábrica: produce y vende bienes, administra inventario y caja, contrata y organiza al equipo, compra insumos, mejora la planta y responde a cambios del mercado.

## Ejecutar

No requiere instalación ni servidor de aplicación: abre `index.html` en un navegador moderno. Para servir la carpeta localmente (útil para evitar restricciones del navegador al abrir archivos):

```sh
python3 -m http.server 8000
```

Luego visita `http://localhost:8000`.

## Cómo jugar

- Avanza el tiempo con **Avanzar 1 hora** o **Avanzar 1 día**; también puedes activar el control de tiempo real y ajustar su velocidad.
- Compra materiales y elige proveedor estándar, exprés o mayorista según costo y tiempo de entrega.
- Contrata personal, asigna roles y turnos; la productividad y la moral afectan la producción.
- Ajusta el precio, cambia el producto y mejora la fábrica para aumentar la capacidad.
- Investiga mejoras, cumple contratos y atiende eventos del equipo y del mercado.
- Observa caja, ventas, reputación, inventario, pedidos y el registro de eventos para decidir cuándo expandirte.
- **Guardar partida** conserva el estado en el almacenamiento local del navegador. El guardado pertenece a ese navegador y dispositivo; borra sus datos solo si aceptas perder esa copia.

## Pruebas y CI

GitHub Actions valida el HTML y la sintaxis JavaScript embebida, y hace una prueba HTTP sencilla del documento servido. Esto no sustituye pruebas manuales del balance, controles táctiles, guardado/recuperación ni compatibilidad entre navegadores.

## Alcance

El juego se ejecuta en el cliente y guarda la partida localmente; no hay cuenta ni sincronización entre dispositivos. Es un simulador, no una herramienta financiera ni una predicción económica real.
