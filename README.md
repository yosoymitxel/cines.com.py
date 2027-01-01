# Cines PY

Cartelera de Paraguay: qué película dan, en qué salas y a qué hora.

**[Abrir la web](https://yosoymitxel.github.io/cines.com.py/)** · [APK para Android](https://github.com/yosoymitxel/cines.com.py/releases/latest/download/cines.apk)

![Portada de la cartelera](https://raw.githubusercontent.com/yosoymitxel/yosoymitxel/main/capturas/cines.webp)

Cada película y cada sala tiene su propia página en HTML, así que se lee sin JavaScript y los buscadores la encuentran. GitHub Actions rehace el sitio cada seis horas con la cartelera que publica [Mbovypa](https://github.com/yosoymitxel/Web-scrapping). Si un dato no está en la fuente, la página no lo muestra.

## Correrlo en tu máquina

Necesita Node.js 22 o superior. No tiene dependencias.

```bash
git clone https://github.com/yosoymitxel/cines.com.py
cd cines.com.py
npm run build
npm run preview
```

Queda en http://127.0.0.1:4173. `OFFLINE=1 npm run build` usa la copia guardada en `data/`, y `npm test` revisa las páginas generadas.

El diseño está en [DESIGN.md](DESIGN.md) y el resto en [docs/desarrollo.md](docs/desarrollo.md).
