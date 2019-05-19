Después de tanto escribir código y correcciones para que quedara perfecto, te sientes satisfecho con ello y quieres compartirlo con los demás. Haz lo siguiente:

# Fusionar tu rama con la principal

1. Haz un ultimo commit en tu rama, para que puedas pasarte a la rama master sin problemas.

2. Pasate a la rama master. (Antes de esto, asegurate de hacer un `git pull` en esta rama)

`git checkout master`

3. Fusiona tu rama con la rama master.

`git merge <tu_rama>`

4. Es posible que surja algún conflicto, te daras cuenta de ellos cuando te aparezca `(master|MERGING)`. En el código deberás resolverlos, dejar el código correcto. En el caso de que no haya conflictos y te aparezca solo `(master)`, salta al paso 6.

5. Realiza un commit, donde explicaras lo que hiciste.

`git commit -m "Fusionando mi rama con la principal (Ejemplo de mensaje)"`

6. Sube tus cambios al repositorio remoto.

`git push`
