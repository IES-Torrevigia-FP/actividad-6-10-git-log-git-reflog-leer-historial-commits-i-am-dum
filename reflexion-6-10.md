git log muestra el historial de commits de la rama actual
y el reflog muestra todos los movimientos de head

si borras una rama por error o haces un reset --hard y pierdes
todo, git reflog te permitiria recuperar todos los commits
perdidos ya que muestra el historial completo de cambios

aunque git reflog ayuda a recuperar cambios no es infalible
ya que si se realizan demasiados cambios o el repositorio se
limpia los registros de reflog pueden expirar
