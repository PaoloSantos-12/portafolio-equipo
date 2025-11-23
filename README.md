# portafolio-equipo
# Crear rama develop 
git checkout -b develop 
git push origin develop 
 
# Proteger la rama main en GitHub 
# Settings > Branches > Add rule > Require pull request reviews
# Clonar el repositorio 
git clone https://github.com/usuario/portafolio-equipo.git 
cd portafolio-equipo 
 
# Configurar tu identidad 
git config user.name "Tu Nombre" 
git config user.email "tu@email.com" 
 
# Ver las ramas disponibles 
git branch -a
