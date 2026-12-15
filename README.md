# SUPREMACY — builds Web

Publicación estática de SUPREMACY (juego) y SUPREMACY Studio.

- Juego: [index.html](./index.html)
- Studio: [studio/index.html](./studio/index.html)

Los builds se generan con Godot 4.8, WebAssembly, un solo hilo (`GODOT_THREADS_ENABLED = false`). Incluyen las fases 0-13: mapa por provincias de 1914, economia, industria, militar, diplomacia, politica, investigacion, IA, interfaz tactil con es/en/ar, mods/DLC y multijugador Web por relevo WebSocket. El Studio permite crear proyectos, editar provincias, paises y escenario, y empaquetar `.spr`/`.dlc` validados con SHA-256.
