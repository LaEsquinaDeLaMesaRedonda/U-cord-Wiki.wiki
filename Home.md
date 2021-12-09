<h1>U-Cord <img width="30" height="30" src="https://image.flaticon.com/icons/png/512/2232/2232688.png"></h1>

***
<div align="center">
   <img width="200" height="200" src="https://image.flaticon.com/icons/png/512/2620/2620993.png">
   <img width="150" height="150" src="https://image.flaticon.com/icons/png/512/892/892662.png">
   <img width="200" height="200" src="https://image.flaticon.com/icons/png/512/1043/1043701.png">
</div>

***
<div>
   <h2> Resumen</h2>
<p align="justify"> La idea del proyecto es crear una plataforma web que permita la comunicación entre usuarios en tiempo real.
Al tener un objetivo netamente educativo un requisito principal para poder registrarse es el poseer un correo válido con un dominio terminado en edu.co (Para esta primera etapa del proyecto solo se aceptará @mail.escuelaing.edu.co y @escuelaing.edu.co).

Preguntando en un primer momento si el usuario es profesor o estudiante, se creará un perfil con diferentes caracteristicas según sea el caso. Teniendo una comunicación principalmente basada en texto se agrupará a los usuarios en diversas salas de estudio, a las cuales únicamente se podrá acceder si la materia correspondiente a la sala de estudio está siendo cursada actualmente o ha sido aprobada previamente.
</p>

   <h2>Descripción</h2>
<p align="justify"> U-Cord será una plataforma de comunicación entre usuarios en tiempo real en el que puedes hacer parte de grupos de estudio, tanto como tutor o aprendíz.
Facilitando la comunicación incluso con aquellas personas con las que tu horario no es del todo compatible, aprovechando las nuevas formas de conectarse que se han adoptado últimamente.

En la vida de los estudiantes muy seguramente se han generado dudas acerca de los temas vistos justo después de las clases o en horarios fuera de lo común, pero que no son capaces de preguntar ya sea por pena o que no se sepa a quien acudir, pues U-Cord es la solución a ese tipo de dudas, pues tanto profesores como otros estudiantes pueden aportar libremente al debate generado.

Posicionando a U-Cord como una valiosa fuente de conocimiento universitario al alcance de aquellos que lo necesiten, en corto plazo destinada a ser una plataforma de uso exclusivo de la Escuela Colombiana de Ingeniería Julio Garavito, en unos años estar disponibles para cualquier universidad colombiana interesada.
</p>


<h2> ¿Qué ofrece U-Cord? </h2>

1. 📚 Entrar a canales de materias que estés viendo.
2. 🗣 Apoyar a compañeros de materias que ya hayas aprobado.
3. 📚 Obtener reconocimientos entre tus compañeros.
4. 🗣 Aportar con tus apuntes o soluciones a problemas de los demás.
5. 🎉Personalizar tu perfil.

<h2>Sistema de integración continua</h2>

[![CircleCI](https://circleci.com/gh/LaEsquinaDeLaMesaRedonda/U-Cord/tree/main.svg?style=svg)](https://circleci.com/gh/LaEsquinaDeLaMesaRedonda/U-Cord/tree/main)

<h2>Calidad de codigo</h2>

[![Codacy Badge](https://app.codacy.com/project/badge/Grade/3794beef2b934b40a332481535937027)](https://www.codacy.com/gh/LaEsquinaDeLaMesaRedonda/U-Cord/dashboard?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=LaEsquinaDeLaMesaRedonda/U-Cord&amp;utm_campaign=Badge_Grade)

# Arquitectura y diseño

<h2>Historias de usuario.</h2>

<details>
  <summary>Caso de uso 1</summary>
  
<!--START_SECTION:-->
```
COMO Usuario del sistema de U-Cord.     
QUIERO Iniciar sesión en el sistema satisfactoriamente.     
PARA PODER aportar o recibir conocimiento de las diferentes materias de la universidad, dependiendo del rol con el que estoy registrado.
```

### Requisitos
* Así como puedo iniciar sesión, debe haber una opción de cierre de sesión.
<!--END_SECTION:-->

</details>

<details>
  <summary>Caso de uso 2</summary>
  
<!--START_SECTION:-->
```
COMO Usuario del sistema de U-Cord.       
QUIERO registrarme en el sistema satisfactoriamente.       
PARA PODER hacer parte de un entorno de aprendizaje en tiempo real.
```
Se debe usar una fuente de datos básica para la autenticación de los usuarios, donde se registre principalmente, el usuario, rol, correo, contraseña y demás información necesaria.

### Requisitos
* El correo a registrar debe ser un correo valido y debe pertenecer a un dominio de la Escuela Colombiana de ingeniería.
* Para la creación de un password en el SIGN IN debe de tener 5 caracteres como mínimo.
* Se debe realizar una verificación de contraseña al momento de crearla (input contraseña, input verificación de contraseña)
* La contraseña debe ser almacenada usando algún método que evite ser expuesta, incluso para un atacante con acceso a la base de datos.
<!--END_SECTION:-->

</details>

<details>
  <summary>Caso de uso 3</summary>
  
<!--START_SECTION:-->
```
COMO Usuario del sistema de U-Cord
QUIERO  Darme de baja
PARA PODER Indicar que ya no sehace parte de una sala de estudio.
```
### Requisitos
* Se debe mostrar una ventana de confirmación antes de realizar el cambio definitivo.
* Un estudiante solo se puede dar de baja a si mismo.

<!--END_SECTION:-->

</details>

<details>
  <summary>Caso de uso 4</summary>
  
<!--START_SECTION:-->
```
COMO  Administrador del sistema de U-Cord.        
QUIERO registrar una nueva sala de estudio         
PARA PODER Tener el control de que salas de estudios (materia) se encuentran en un plan de estudio.
```

### Requisitos
* El identificador de la sala de estudio (materia) es único y NO se debe de repetir.
<!--END_SECTION:-->

</details>

<details>
  <summary>Caso de uso 5</summary>
  
<!--START_SECTION:-->
```
COMO Usuario del sistema de U-Cord.        
QUIERO personalizar mi perfil de la plataforma.        
PARA PODER diferenciarme de los demás.
```
### Requisitos
* Se debe permitir unicamente la modificacion de la foto de perfil y la contraseña del usuario del sistema.

<!--END_SECTION:-->

</details>

<details>
  <summary>Caso de uso 6</summary>
  
<!--START_SECTION:-->
```
COMO Usuario del sistema de U-Cord.            
QUIERO  Compartir archivos  
PARA PODER compartir informacion de interes con mi equipo de trabajo
```
### Requisitos
* Todos los usuarios pertenencientes a un grupo deben recibir el archivo en tiempo real.
<!--END_SECTION:-->

</details>
</div>

## Diagrama entidad relación
[Diagrama entidad relación](https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaEntidadesExtendido.jpg)

<img src="https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaEntidadesExtendido.jpg" width="70%"> 

## Diagrama de clases
[Diagrama de clases](https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaDeClases.jpg)

<img src="https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaDeClases.jpg" width="70%"> 

## Diagrama de componentes
[Diagrama de componentes](https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaDeComponentes.jpg)

<img src="https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaDeComponentes.jpg" width="70%"> 

## Diagrama de despliegue
[Diagrama de despliegue](https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaDeDespliegue.jpg)

<img src="https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/DiagramaDeDespliegue.jpg" width="70%"> 

## Mockups

[Mockups](https://miro.com/app/board/o9J_lwdzg9k=/)

<img src="https://github.com/LaEsquinaDeLaMesaRedonda/U-cord-Wiki/blob/main/img/U-Cord.jpg" width="70%"> 

## Manual de Usuario 
[Manual de Usuario](https://anagabriela2700.gitbook.io/ucord-manual-de-usuario/)

## Integrantes.

- [Ana Gabriela Silva](https://github.com/gabrielaasilva).
- [Iván Camilo](https://github.com/Rincon10).
- [Leonardo Galeano](https://github.com/Ersocaut).

