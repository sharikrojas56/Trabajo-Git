# INFORME SOBRE GIT Y GIT HUB 

## ¿Que es GIT?

Git es una herramienta que permite llevar un control de versiones de los archivos de un proyecto, especialmente en programación. Esto significa que guarda los cambios realizados en el código y permite volver a versiones anteriores si algo sale mal. Además, facilita el trabajo en equipo, ya que varios desarrolladores pueden trabajar en el mismo proyecto sin interferir entre sí. En pocas palabras, Git funciona como una máquina del tiempo para el código, ayudando a mantener organizado y seguro todo el proceso de desarrollo.

## ¿ Que es GIT HUB?

GitHub es una plataforma en línea donde se pueden guardar y compartir proyectos que usan Git. Funciona como una “nube” para los repositorios de Git, permitiendo que los programadores suban su código, colaboren con otros y trabajen en equipo desde cualquier lugar. Además, GitHub ofrece herramientas para revisar cambios, reportar errores y mejorar proyectos de forma conjunta. En pocas palabras, Git es la herramienta que controla versiones, y GitHub es el sitio web donde se almacenan y comparten esos proyectos.

--- 

## ¿ Que es un Repositorio?

Un repositorio es un espacio donde se guarda un proyecto junto con todo su historial de cambios. Es como una carpeta especial que no solo contiene los archivos del proyecto, sino también información sobre cada modificación que se ha hecho: quién la realizó, cuándo y por qué. Gracias a esto, puedes revisar versiones anteriores, recuperar archivos antiguos o trabajar en equipo sin perder nada. Los repositorios pueden ser locales, cuando están en tu computador, o remotos, cuando están en plataformas como GitHub, lo que permite compartir el proyecto con otras personas. En resumen, el repositorio es el lugar donde vive tu proyecto y donde Git guarda todos sus registros.

## ¿ Que es una rama?

Una rama en Git es una línea de trabajo independiente dentro de un proyecto. Sirve para que puedas hacer cambios, probar ideas o desarrollar nuevas funciones sin afectar la versión principal del código.

*Imagina un Arbol*

- El tronco es la rama principal (por ejemplo, master o main).

- Cada rama nueva que creas es como una rama lateral, donde puedes trabajar sin dañar el tronco.

Cuando terminas los cambios y todo funciona bien, puedes unir (fusionar) esa rama con la principal.


En resumen, Una rama permite trabajar en paralelo, experimentar y mejorar el proyecto sin poner en riesgo la versión estable.

## ¿ Que es Master? 

Master es el nombre que Git usa por defecto para la rama principal de un proyecto. En Git, una rama es como una línea de trabajo donde se pueden hacer cambios sin alterar otras partes del código. La rama master (o main, en versiones más recientes) representa la versión principal y más estable del proyecto, aquella que normalmente se usa para publicar o entregar el producto final.

Por ejemplo, si un programador quiere probar una nueva función, puede crear otra rama para hacer los cambios sin afectar la rama master. Una vez que todo funciona bien, esos cambios se pueden unir a la rama principal.

En resumen, la rama master es el punto central del proyecto, donde se guarda la versión oficial y completa del trabajo.

## COMANDOS DE GIT

## *Git Config*

![CONFIG](img/git%20config.png)

~~~
git config 
~~~

Este comando sirve para configurar tu identidad y opciones básicas en Git. Se usa la primera vez que instalas Git para que tus **commits** (cambios guardados) tengan tu nombre y correo electrónico. 

Con esto, Git sabrá quién realiza los cambios en los proyectos. La opción `--global` significa que se aplica a todos los repositorios de tu computador.

## *Git Init*



![INIT](img/git%20init%20.png)

~~~
git init
~~~

El comando `git init` se usa para iniciar un nuevo repositorio de Git en una carpeta. Esto significa que a partir de ese momento, Git empezará a llevar un registro de los cambios que hagas en los archivos dentro de esa carpeta. Al usarlo, se crea una carpeta oculta llamada .git, donde se guarda toda la información del proyecto, como las versiones y configuraciones. En pocas palabras, git init es el primer paso para empezar a usar Git en un proyecto y poder guardar el historial de tus cambios.

---

## *git branch -m main*

![MAIN](img/git%20branch%20main.png)

~~~
git branch -m main
~~~

El comando `git branch -m main` se usa para renombrar la rama actual de un repositorio de Git, normalmente cambiando el nombre de master a main.

Antes, Git usaba master como nombre por defecto para la rama principal, pero hoy en día se prefiere el nombre main, ya que es más claro y neutral. Al escribir este comando, le estás diciendo a Git que la rama en la que estás trabajando cambie su nombre a main, manteniendo todos los archivos, versiones y el historial tal como estaban.

---


## *Git status*

![STATUS](img/git%20status.png)


~~~
git status
~~~

El comando `git status` sirve para ver el estado actual del repositorio, es decir, qué archivos han cambiado, cuáles están listos para guardarse y en qué rama estás trabajando.

*En la imagen podemos observar otros conceptos:*

`On branch main`
- Significa que estás trabajando en la rama llamada main.

`No commits yet`
- Quiere decir que aún no has guardado ningún cambio (no hay versiones creadas del proyecto todavía).

`Untracked files:`
- Indica que hay archivos que Git detecta en la carpeta, pero no los está siguiendo todavía (no los tiene en su control de versiones).

*En este caso, el archivo git.java aparece como no rastreado.*

`(use "git add <file>..." to include in what will be committed)`
- Git te sugiere que uses el comando git add para empezar a seguir ese archivo.

---

## Git add 

![ADD](img/git%20add.png)

~~~
git add
~~~

El comando `git add` se utiliza para preparar los archivos que serán guardados en el historial de un proyecto. Cuando haces cambios o creas nuevos archivos, Git no los guarda automáticamente, sino que espera a que tú le indiques cuáles quieres incluir. Al usar git add, le estás diciendo a Git que esos archivos están listos para guardarse en el próximo **commit**. En otras palabras, este comando mueve los cambios al área de preparación, donde se agrupan antes de ser confirmados. Por ejemplo, si escribes `git add git.java`, Git marcará ese archivo para guardarlo en la siguiente versión.

Después de ejecutar los comandos `git add git.java y git status`, Git muestra el estado actual del repositorio. El comando git add git.java se usa para indicar que el archivo git.java debe ser rastreado y preparado para guardarse en el próximo commit. Al ejecutar luego git status, Git informa que estás en la rama principal (main), que aún no has hecho ningún commit (es decir, no hay versiones guardadas del proyecto) y que el archivo git.java está listo para ser incluido en el primer guardado. Además, Git muestra una sugerencia para quitar el archivo del área de preparación si cambias de opinión, usando el comando `git rm --cached git.java.` 

---
## Git commit

![COMMIT](img/git%20commit.png)

~~~
git commit -m "mensaje"
~~~

El comando `git commit` se usa para guardar oficialmente los cambios que estaban en el área de preparación dentro del historial del proyecto.

La opción `-m` permite añadir un mensaje que describe los cambios, en este caso:

*“Este es mi primer commit”.*

Así, Git crea una nueva versión del proyecto con los archivos que habías agregado con git add.

---

## Git Log


![LOG](img/git%20log.png)


Sirve para consultar todas las veces que has guardado cambios, junto con información importante como quién lo hizo, cuándo y qué mensaje se escribió al hacer el commit.

`commit 235332e3aae5e07b7d2b091cc561d65532703399` 
- Es el identificador único (ID) del commit.
Git le da a cada commit un código distinto para poder reconocerlo y volver a él si lo necesitas.

`(HEAD -> main)`
- Indica que estás en la rama main, y HEAD apunta al último commit (el más reciente).

`Author`
- Muestra el nombre y correo de la persona que hizo el commit.

`Date`
- Indica la fecha y hora exacta en que se realizó el commit.

El texto debajo **"Este es mi primer commit"**
- Es el mensaje que se escribió al crear el commit con la opción -m.

-------

>*Como siguiente paso en el proceso, se procede a crear un nuevo archivo denominado git2.java, con el propósito de continuar la práctica y ampliar la explicación del uso de los comandos en Git.*

----

![GIT2](img/git%20status2.png)

En esta imagen se puede ver el resultado del comando `git status` después de haber creado un nuevo archivo llamado *git2.java*. Git nos indica que estamos trabajando en la rama principal (main) y que existe un archivo nuevo que aún no está siendo rastreado. Esto se muestra en la sección “Untracked files”, donde aparece el nombre del archivo git2.java en color rojo, lo que significa que todavía no forma parte del control de versiones.

 Además, Git sugiere usar el comando git add git2.java para comenzar a rastrearlo y prepararlo para el próximo commit. En la última línea, el mensaje `“nothing added to commit but untracked files present”` confirma que no hay nada listo para guardarse todavía, pero sí hay archivos nuevos que Git ha detectado. 


 ### Agregar el segundo archivo

![COMMIT2](img/commit2.png)



En este paso, se ejecutó el comando `git add git2.java`, el cual permite agregar el archivo git2.java al área de preparación de Git, es decir, se deja listo para ser guardado en el próximo commit. Posteriormente, se utilizó el comando `git commit -m "Este es mi segundo commit"`, que crea una nueva versión del proyecto con los cambios registrados en el archivo previamente agregado. El mensaje que acompaña al commit facilita identificar las modificaciones realizadas. Como resultado, Git muestra que se creó un nuevo commit en la rama main, con un identificador único af429ad, indicando que se modificó un archivo con una inserción nueva y que el archivo git2.java fue creado exitosamente.

![LOG](img/git%20log2.png)

Al ejecutar el comando `git log`, se obtiene un historial detallado de los commits realizados en el repositorio. En este caso, el resultado muestra dos registros: 

- el primero corresponde al commit más reciente, identificado con el código af429ad, cuyo mensaje es “Este es mi segundo commit”, realizado por el usuario Sharik el día sábado 18 de octubre de 2025. 

- El segundo registro corresponde al commit anterior, con el identificador 235332e, cuyo mensaje es “Este es mi primer commit”, efectuado el viernes 17 de octubre de 2025.

Este comando permite visualizar información importante de cada versión, como el autor, la fecha, el mensaje descriptivo y el identificador único (hash) de cada commit, facilitando así el seguimiento y control de los cambios dentro del proyecto.

----

>*Se realizó una modificación en los archivo git.java y git2.java con el propósito de observar y analizar la manera en que Git registra y gestiona los cambios efectuados en los archivos del proyecto.*

----

Al abrir el editor donde se encuentra el archivo **git2.java.**

Se puede observar que su contenido inicial contiene la instrucción `System.out.println("Hola, este es un ejemplo de Git.");.`

![JAVA](img/visual.png)

 Posteriormente, se realiza una modificación en el código, cambiando el mensaje a `System.out.println("Se modificó el archivo git.java");.`

![JAVA2](img/visual2.png)

Una vez guardados los cambios, se nota que en la terminal de Git el archivo aparece marcado con la letra M, la cual indica que ha sido modificado. 

Esta notificación confirma que Git ha detectado una alteración en el contenido del archivo, reflejando así la conexión y el seguimiento continuo que el sistema de control de versiones mantiene sobre los archivos del proyecto.


![STATUS3](img/git%20status3.png)

Al ejecutar el comando `git status`, el sistema muestra el estado actual del repositorio. En este caso, se indica que se está trabajando en la rama main y que existen cambios no preparados para el commit, específicamente en los archivos **git.java** y **git2.java**, el cual aparecen con el estado *modified*. Esto significa que los archivos fueron modificados, pero aún no ha sido agregado al área de preparación.

## Git Checkout

![CHECKOUT](img/git%20checkout.png)

~~~
git checkout
~~~

Al ejecutar el comando `git checkout git2.java`, se indica a Git que restaure el archivo **git2.java** a su última versión registrada en el área de preparación o en el último commit. 

Esto significa que cualquier cambio reciente realizado en dicho archivo, pero que no haya sido guardado mediante un commit, será descartado. En el mensaje de salida, Git confirma la acción mostrando `Updated 1 path from the index`, lo que indica que el archivo fue restaurado correctamente desde el índice y ha vuelto a su estado anterior. 

*Este comando es útil cuando se desea revertir modificaciones no deseadas en un archivo específico.*

## Git Reset

![CHECKOUT](img/git%20reset.png)

~~~
git reset
~~~

Al ejecutar el comando `git reset`, Git elimina los archivos del área de preparación, devolviéndolos a un estado sin preparar. En este caso, el sistema muestra el mensaje `Unstaged changes after reset: M`, lo que indica que existen archivos modificados **(representados por la letra M)** que ya no están listos para ser confirmados en un commit. 

Es decir, los cambios siguen existiendo en el directorio de trabajo, pero han sido retirados del área de preparación. 

*Este comando resulta útil cuando se desea deshacer la acción del `git add`, para realizar nuevos ajustes o decidir más adelante qué archivos se incluirán en el siguiente commit.*

>* Imaginemos que existe un archivo en el proyecto que, por el momento, no es necesario, pero cada vez que ejecutamos el comando `git status`, Git continúa detectándolo. Para continuar con las pruebas y comprender mejor el funcionamiento de Git, procedemos a crear un nuevo archivo adicional que utilizaremos en los siguientes ejemplos.*

## Gitignore

![IGNORE](img/git%20ignore.png)

~~~
touch .gitignore
~~~

En este caso, al ejecutar el comando `git status`, Git muestra que existe un archivo llamado ignore.java que ha sido detectado, pero que aún no está siendo rastreado, ya que no se ha agregado al control de versiones. Este tipo de archivos pueden resultar innecesarios temporalmente, pero Git los sigue mostrando cada vez que se consulta el estado del repositorio. Para evitar que esto ocurra, se crea un archivo especial llamado `.gitignore` utilizando el comando `touch .gitignore`. Este archivo permite indicarle a Git qué archivos o carpetas debe ignorar, evitando que aparezcan en los resultados de `git status` y manteniendo el repositorio más limpio y organizado mientras se continúa con las pruebas y el aprendizaje del manejo de Git.



![IGNORE2](img/visual4.png)

Se puede observar el archivo `.gitignore`, el cual es un archivo especial que se utiliza en Git para especificar qué archivos o carpetas deben ser ignorados por el sistema de control de versiones. Esto significa que los elementos listados dentro de `.gitignore` no serán rastreados, ni aparecerán como cambios pendientes cuando se use git status. En este caso, el archivo aparece con la letra **“U”**, lo que indica que aún no ha sido agregado al área de preparación. Una vez agregado y configurado, Git dejará de mostrar los archivos que se indiquen dentro de él, como por ejemplo ignore.java, manteniendo el repositorio más limpio y ordenado.


![IGNORE3](img/visual5.png)

En la imagen se puede ver el contenido del archivo **.gitignore**, el cual contiene una sola línea con el texto `ignore.java.` Esto significa que se ha configurado Git para ignorar específicamente ese archivo dentro del proyecto.

Gracias a esta instrucción, Git dejará de rastrear o mostrar el archivo ignore.java cuando se ejecute el comando `git status`, evitando que aparezca como un cambio pendiente o un archivo no rastreado. En pocas palabras, esta configuración permite mantener el repositorio más limpio y centrado solo en los archivos realmente importantes para el control de versiones.


![IGNORE4](img/gitiignore2.png)


Ahora agregamos el archivo .gitignore al repositorio utilizando los comandos `git add y git commit.` Con `git add .gitignore` indicamos a Git que queremos incluir este archivo en el control de versiones, y con `git commit -m "Se agrega el archivo .gitignore"` guardamos el cambio en la rama principal. De esta forma, el archivo queda registrado oficialmente y Git comenzará a aplicar las reglas de exclusión que se hayan definido en él.


![IGNORE](img/gitiignore3.png)



-----

>Para continuar con la práctica, procederemos a modificar los archivos que ya han sido agregados al repositorio, con el fin de observar cómo Git detecta y registra los cambios realizados.


## Git diff


![DIFF](img/git%20diff.png)

~~~
git diff
~~~

En este punto utilizamos el comando `git diff`, el cual nos permite visualizar los cambios que se realizaron en los archivos antes de guardarlos definitivamente con un commit. 

En la imagen se puede observar que el archivo **git2.java** fue modificado: *la línea anterior fue reemplazada por una nueva.*

Las líneas en rojo representan el contenido eliminado o cambiado, mientras que las líneas en verde muestran el nuevo contenido agregado. 

*Este comando es muy útil para revisar las modificaciones realizadas y asegurarse de que todo esté correcto antes de confirmar los cambios en el repositorio.*

---

## DESPLAZARSE A OTRA RAMA

![DESPLAZO](img/COMMIT%20ID%201.png)

Aquí podemos ver, con el comando **`git log`**, la información del **primer commit** que hicimos.
Además, aparece una especie de **identificador único** en este caso: `235332e3aae5e07b7d2b091cc561d65532703399`, que Git usa para reconocer cada commit de manera individual.


![CHECKOUTRAMA](img/dezplazo%20rama.png)

Cuando usamos el comando
**`git checkout 235332e3aae5e07b7d2b091cc561d65532703399`**,
le estamos diciendo a Git que queremos **volver a ese punto exacto del proyecto**, es decir, al estado en el que se encontraba cuando hicimos ese primer commit.


## Git reset --hard

![RESETHARD](img/git%20reset%20hard.png)

El comando **`git reset --hard af429ad`** se usa para regresar el proyecto exactamente al estado en el que estaba en el commit con ese identificador. 

Al usar la opción **`--hard`**, Git no solo mueve el historial al punto indicado, sino que también borra todos los cambios hechos después, tanto en los archivos como en el área de preparación. 

Esto significa que cualquier modificación realizada después del commit seleccionado se pierde y todo el proyecto vuelve a ser como estaba en ese momento. Es una forma rápida de deshacer cambios por completo y dejar el repositorio limpio, tal como estaba en esa versión anterior.


## Git reflog

![REFLOG](img/reflog.png)

El comando **`git reflog`** muestra un registro detallado de todos los movimientos que ha tenido el puntero **HEAD** dentro del repositorio, incluyendo acciones que no aparecen en el `git log`, como cambios de rama, `checkout`, `reset` o commits deshechos. 

En otras palabras, es como un historial interno que guarda cada paso que has dado en Git. En tu caso, el `git reflog` indica que primero hiciste el commit inicial, luego el segundo commit, agregaste el archivo `.gitignore`, realizaste varios cambios de rama y finalmente actualizaste el archivo `git.java`. 

Este registro te permite recuperar versiones anteriores o deshacer errores, ya que puedes ver a qué commit apuntaba HEAD en cada momento y volver a cualquiera de ellos si lo necesitas.


## Git tag

![GITAG](img/git%20tag.png)

El comando **`git tag clase1`** crea una **etiqueta** llamada *clase1* que marca el commit actual. Sirve para identificar versiones o puntos importantes del proyecto sin tener que recordar el código largo del commit.

## Git Branch

![BRANCH](img/branch%20login.png)

El comando **`git branch login`** crea una **nueva rama** llamada *login*. Una rama en Git es una línea de trabajo independiente donde puedes hacer cambios sin afectar la rama principal (*main*). En este caso, la rama *login* se creó a partir del commit actual <<etiquetado como *clase1*>>, por lo que ahora puedes trabajar en nuevas funciones o pruebas sin modificar el código principal.


## Git Switch 

![SWITCH](img/switch.png)

El comando **`git switch login`** se usa para **cambiarte a la rama** llamada *login*. Esto significa que ahora estás trabajando dentro de esa rama, y cualquier cambio o commit que hagas quedará guardado allí sin afectar la rama principal (*main*). 

## Git merge

![MERGE](img/git%20merge.png)

El comando **`git merge main`** se utiliza para **unir los cambios** de la rama *main* con la rama en la que estás actualmente (por ejemplo, *login*). Esto significa que Git toma todo lo que se ha hecho en *main* y lo combina con el trabajo de *login*, integrando ambas versiones. En pocas palabras, **fusiona el contenido de main en tu rama actual**, para mantener tu trabajo actualizado con los últimos cambios del proyecto.


## Git Stash

![STASH](img/stash%20git.png)
El comando **`git stash`** guarda temporalmente los cambios sin hacer commit, dejando el área de trabajo limpia. Sirve para guardar tu progreso y retomarlo después con `git stash pop`.


---
