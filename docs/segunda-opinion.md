# Segunda opinión con modelos gratis

En cada pull request, el workflow `.github/workflows/segunda-opinion.yml` envía los cambios a `openrouter/free` y publica un comentario que empieza con «🔎 Segunda opinión». Ese modelo elige al azar uno de los modelos gratis de OpenRouter.

- **Cuándo corre:** al abrir el PR, también si es borrador; en cada push; al reabrirlo; y al marcarlo como listo para revisión.
- **Qué hace:** solo comenta. No aprueba, no bloquea y no fusiona. El paso usa `continue-on-error` y siempre termina con éxito, así que si OpenRouter falla o se agota el límite de uso, el PR no queda en rojo. En ese caso el aviso aparece en el resumen del run.
- **Costo:** usa solo `openrouter/free`, sin modelos de pago de respaldo. Mientras la cuenta de OpenRouter no tenga saldo, no hay cobros. Como seguro adicional, al crear la clave en OpenRouter ponle un límite de crédito de 0. Los modelos gratis tienen un límite diario de peticiones: con muchos pushes seguidos, algún comentario puede no llegar.
- **Reglas del proyecto que tiene en cuenta:** `.github/revisor-reglas.md`. Se leen siempre de la rama base, para que un PR no pueda cambiar las reglas con las que lo revisan.
- **Qué envía:** solo el diff del PR (hasta 30000 caracteres; si es más largo se avisa que está truncado). Nunca envía `secrets.json`, `*.env`, `*.pem`, `*.key` ni los archivos `.lock`.
- **Activarlo (una sola vez):** en GitHub, Settings → Secrets and variables → Actions → New repository secret, con el nombre `OPENROUTER_API_KEY` y tu clave de OpenRouter. Sin ese secreto el paso se omite y no pasa nada.
- **Avisos:** GitHub avisa del comentario por correo y en su app. Además, cuando Claude trabaja en un PR, lee ese comentario después de cada push y resume lo importante en el chat. Esto lo hace Claude al trabajar, siguiendo su habilidad «segunda-opinion»; no hay ningún proceso en el repositorio que lo haga.
- **Límites:** la calidad varía según el modelo que toque, y los comentarios son texto generado por una IA: las menciones `@` se neutralizan para que no avisen a nadie. Algunos proveedores gratis pueden usar lo que reciben para entrenar (el repositorio ya es público). `secrets.json` está en `.gitignore` y además se excluye del diff.
