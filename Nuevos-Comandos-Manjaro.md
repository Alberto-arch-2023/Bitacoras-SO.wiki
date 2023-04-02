<html>
<body>
<!--StartFragment-->

Acción | Comando
-- | --
Crear directorio dirdos | mkdir dirdos
Crear directorio dir003 | mkdir dir003
Crear directorio dir004 | mkdir dir004
Crear archivo0 vacío | touch archivo0
Guardar la salida de ls /bin en archivo1 | ls /bin > archivo1
Guardar la salida de ls -la /etc/a* en archivo2 | ls -la /etc/a* > $HOME/dir003/dircuatro/archivo2
Guardar la salida de ls -l $HOME en archivo3 | ls -l $HOME 1> $HOME/dir003/dircuatro/archivo3
Copiar el archivo /etc/profile a dir003/dircuatro | cp /etc/profile $HOME/dir003/dircuatro/
Copiar todos los archivos de /etc que comienzan con "a" a dirdos | cp /etc/a* $HOME/dirdos/
Mover archivo0 a dir004 | mv archivo0 dir004/
Cambiar permisos de dirdos | chmod u+rw,o-rwx dirdos
Cambiar dueño de dirdos | chown goku dirdos
Cambiar permisos de dir003 | chmod u+rw,o-rwx dir003
Cambiar dueño de dir003 | chown vegeta dir003
Cambiar permisos de dir004 | chmod u+rwx,g+rw,o+rw dir004
Cambiar dueño de dir004 | chown gogeta dir004
Guardar historial de comandos en historial.txt | history > historial.txt

<!--EndFragment-->
</body>
</html>