# Guía rápida de Git

Si es la primera vez que usas Git tendrás que realizar un paso adicional: decirle a `git` quién sos.

Para hacer esto, corré el siguiente comando, reemplazando los argumentos por tu nombre y el mail con el que te registraste en Github:

```bash
cd multipepita # podés omitir esto si ya estás adentro de la carpeta de tu proyecto
git config user.name "Juan Pérez"
git config user.email "jperex@wollok.org"
```

### Comenzando a trabajar, con un repositorio existente

Lo primero que debemos hacer es averiguar la URL del repositorio, esto en Github se logra entrando y copiando el link que aparece en la pantalla principal del repositorio:

[[https://github.com/obj1-unahur-2018s2/docs/blob/master/assets/clone-url.png|alt=octocat]]

Una vez obtenido ese link , abriremos una consola y utilizaremos el comando `git clone` para bajar el repositorio a nuestra compu. Por ejemplo, para bajar este repositorio haríamos lo siguiente:

```bash
git clone https://github.com/wollok/multipepita.git
```

Finalizado este comando, tendremos el repositorio completo en una carpeta con su nombre, en este caso `multipepita`.

### Registrando los cambios

Cada vez que "termines algo", es buena idea registrar esos cambios, haciendo lo que en git se denomina _commit_. Un _commit_ es básicamente una serie de cambios acompañado por un mensaje que explica qué fue lo que se hizo. Algunos ejemplos:

* Terminada vista de estudiantes.
* Creado modelo de artistas.
* Corregido error al guardar una nueva yerba.

Para hacer un commit, hay que indicarle a git qué cambios vamos a incluir y luego hacer el commit, especificando el mensaje. Esto se logra con los siguientes comandos:

```bash
git add .
git commit -m "Acá, haciendo mi primer commit"
```

Con eso, los cambios quedarán registrados y el repositorio listo para seguir trabajando.

### Subiendo los cambios al servidor

De vez en cuando (típicamente antes de irte o de dejar de trabajar) tenés que subir tus cambios al servidor. Esto tiene dos objetivos: por un lado, tener un respaldo de tu trabajo y por otro ponerlo a disposición para que tus compañerxs de trabajo puedan verlo.

Esto se consigue con un comando muy sencillo:

```bash
git push origin master
```

A continuación, te pedirá que ingreses tu usuario y luego tu password (ojo, que el password no aparece mientras lo escribís). Si pusiste todo bien, deberías ver algo como esto:

```
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 460 bytes | 0 bytes/s, done.
Total 3 (delta 2), reused 0 (delta 0)
To git@github.com:wollok/multipepita.git
   c037f15..8d218e2  master -> master
```

---

![](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)    
Material elaborado por Federico Aloi y Darío Hruszecki, distribuido bajo los términos de la [Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional](http://creativecommons.org/licenses/by-sa/4.0/).
