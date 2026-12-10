# Sistemas Informáticos Industriales

![UPM](https://img.shields.io/badge/UPM-ETSIDI-red)
![Curso](https://img.shields.io/badge/Curso-2026--2027-blue)
![Lenguaje](https://img.shields.io/badge/C-Programming-00599C?logo=c)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?logo=git)

Material docente de la asignatura **Sistemas Informáticos Industriales** de la **Escuela Técnica Superior de Ingeniería y Diseño Industrial (ETSIDI)** de la **Universidad Politécnica de Madrid (UPM)**.

---

## 📖 Descripción

Este repositorio contiene el material utilizado en las prácticas de la asignatura **Sistemas Informáticos Industriales**, incluyendo los guiones y el código de inicio.

El objetivo de la asignatura es introducir en el desarrollo de aplicaciones para sistemas informáticos industriales, haciendo especial énfasis en el uso del lenguaje C y del sistema operativo Linux.

---

## 📚 Wiki

La documentación detallada de cada una de las prácticas se encuentra en la Wiki del repositorio.

➡️ **Acceso a la Wiki:**  
https://github.com/raquelcedazo/sistemas-informaticos-industriales/wiki

---

## 🎓 Profesorado

Asignatura impartida por el **Departamento de Ingeniería Eléctrica, Electrónica, Automática y Física Aplicada** de la **Universidad Politécnica de Madrid**:

- **Raquel Cedazo** *(coordinadora de las prácticas)*
- **David Álvarez**
- **Imanol Izcara**

---

## 🤝 Contribuciones

Este repositorio tiene finalidad exclusivamente docente.

Si detectas algún error o tienes alguna sugerencia de mejora, puedes comunicarlo al profesorado de la asignatura.

## 🔥 Avances

Práctica 1.

En esta práctica se ha logrado realizar el juego del Tenis con dos jugadores.
Para ello se ha empleado el entorno de wsl y Visual Studio Code para la programación del juego. 
Además se empleo CMake junto a Make para la compilación de todos los archivos.

Ene este caso se ha aumentado la velocidad del primer punto de partido. En los siguientes, la pelota se moverá más lenta.

Práctica 2.

En esta práctica se ha creado una nueva rama del repositorio para incorporar el logger, un programa independiente que se comunica con el juego mediante una tubería con nombre (FIFO) y registra por pantalla cada punto marcado, indicando qué jugador ha anotado y cuál es su puntuación total. 

Además, se ha modificado la lógica del juego para que el partido termine automáticamente cuando uno de los dos jugadores alcanza los 3 puntos, finalizando así la ejecución de la partida.

Práctica 3.

En esta práctica se ha creado una nueva rama del repositorio para incorporar el bot, un programa independiente que se comunica con el juego mediante un fichero proyectado en memoria y elige qué acción realizar para evitar que le marquen un punto. 

Práctica 4.

En esta práctica se ha separado la ejecución del juego del tenis en cliente y servidor. La comunicación entre ambos se realizará por medio de dos tuberías fifos. La conexión con el logger y el control del juego lo realizará el servidor, mientras que la detección de las teclas del jugador la gestionará el cliente, así como la comunicación con los bots.

Práctica 5.

En esta práctica se ha separado la ejecución del juego del tenis en cliente y servidor mediante sockets. La conexión es la misma que en la práctica 4, solo cambia el método. Se ha implementado una función que lanza hilos concurrentes para que el servidor sea capaz de atender a varios clientes a la vez.