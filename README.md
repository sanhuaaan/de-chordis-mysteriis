# De Chordis Mysteriis

*De los misterios del acorde.* El tomo de [Jangle](https://github.com/sanhuaaan/jangle), a la
manera del *De Vermis Mysteriis* de Ludvig Prinn y con la misma deuda que su fuente,
[Chordonomicon](https://huggingface.co/datasets/ailsntua/Chordonomicon): **385.664 canciones** con sus
progresiones de acordes separadas por partes, más los dos índices que hacen falta para buscarlas.
Son ficheros estáticos servidos por GitHub Pages: no hay servidor, ni API, ni nada que se caiga.

La app se baja el trozo que necesita y lo cachea. Una búsqueda por título son 20-100 KB; abrir una
canción, 40 KB.

## Qué hay

```
meta.json                 qué hay dentro y con qué topes se construyó
titulos.json              el manifiesto: qué prefijos existen y cuántas canciones tiene cada uno
titulos/<prefijo>.json    { a: [intérpretes], f: [[id, título, índice del intérprete]] }
canciones/<tramo>.json    { id: [[nombre de la parte, "C Am F G"], …] }, 250 canciones por fichero
progresiones/4/<hh>.json  { firma: [cuántas canciones, [[id, título, intérprete], …]] }
progresiones/3/<hh>.json  lo mismo con ventanas de tres acordes
```

La **firma** de una progresión no depende del tono ni del color: `Am F C G` y `Bm G D A` son la
misma, y `Am7 F C Gsus4` también. Guarda por acorde cuántos semitonos separan su fundamental de la
del primero y a qué familia pertenece (`M` mayor, `m` menor, `d` disminuido, `a` aumentado, `s`
suspendido, `5` sin tercera). El bajo no cuenta. Se indexan ventanas de cuatro y de tres acordes,
no progresiones enteras, para que una canción que lleva un trozo de la tuya también aparezca.

Nada de esto se edita a mano: sale de la tubería en
[`datos/`](https://github.com/sanhuaaan/jangle/tree/main/datos) del repo de la app, que explica
en su `LEEME.md` cómo se fabrica y qué decisiones lleva dentro.

## De dónde sale

- Las progresiones y las partes, de
  [**Chordonomicon**](https://huggingface.co/datasets/ailsntua/Chordonomicon) (Kantarelis et al.),
  bajo **CC BY-NC 4.0**.
- Los títulos e intérpretes, de un join contra
  [**spotify-huge-track-analysis-dataset**](https://huggingface.co/datasets/GildasLeDrogoff/spotify-huge-track-analysis-dataset),
  también **CC BY-NC 4.0**. De ahí se toma únicamente el hecho —cómo se llama la canción y quién la
  toca—: ningún campo propio de Spotify (popularidad, audio features).

Esto es una **obra derivada**, así que hereda la licencia: **CC BY-NC 4.0**. Atribución a las dos
fuentes y uso no comercial, que es el caso de Jangle.
