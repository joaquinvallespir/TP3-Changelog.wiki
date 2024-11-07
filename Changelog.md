# **Gawr Gura: Senpai Taxer**

# **Version 1.0.0**

## **Menu Principal**
* Agregado Botón de Selección de nivel (Texto, Arte, Animación de Highlight, lleva a la pantalla de Selección de nivel)
* Agregada Imagen de fondo (M_Wallpaper)

## **Menu de Opciones**
* Agregado Slider de Volumen Master (Modifica el nivel de sonido de todos los tipos de sonidos)
* Agregado Slider de Volumen SFX (Modifica el nivel de sonido de los SFX)
* Agregado Slider de Volumen Music (Modifica el nivel de sonido de la música)
* Agregado Botón de Controles (Texto, Arte, Animación de Highlight, lleva a la pantalla de Controles

## **Menu de Controles**
* Agregado Botón de Cancelar (Texto, Arte, Animación de Highlight, lleva al menú de opciones sin guardar cambios)
* Agregado Botón de Aplicar (Texto, Arte, Animación de Highlight, lleva al menú de opciones guardando cambios)
* Agregado Botón de Asignación Adelante (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Adelante (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Atrás (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Atrás (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Izquierda (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Izquierda (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Derecha (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Derecha (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Dash (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Dash (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Disparo Primario (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Disparo Primario (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Disparo Secundario (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Disparo Secundario (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Cetro (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Cetro (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Tridente (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Tridente (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Coletazo (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Coletazo (Texto, Muestra la tecla asignada a esa acción)
* Agregado Botón de Asignación Transformación (Permite modificar la tecla con la que se realiza esa acción)
* Agregado Tecla Asignada Transformación (Texto, Muestra la tecla asignada a esa acción)

## **Menu de Selección de Nivel**
* Agregada Pantalla de selección de nivel
* Agregado Botón de Nivel 1 (Imágen, Texto, Animación de Highlight, Inicia el nivel 1)
* Agregado Botón de Nivel 2 (Imágen, Texto, Animación de Highlight, Inicia el nivel 2, se pone monocrómatica la imágen y la función desactivada hasta que se complete el Nivel 1)
* Agregado Botón de volver atrás (Texto, Arte, Animación de Highlight, lleva al menú principal)

## Menu de Pausa
* Agregado Botón de Opciones (Texto, Arte, Animación de Highlight, lleva a la pantalla de Opciones)

## **HUD**
* Modificado posición de la Cuenta Atrás (Ahora aparece centrada en la pantalla)
* Agregado slots de armas (Muestra qué armas tiene el jugador)
* Agregado ícono de Coletazo (Se ilumina si el Coletazo está listo para usar, se pone monocromático si el Coletazo se encuentra en Cooldown)

## **Jugador**

### Dash
* 

## **Armas**

### Tridente Celeste
* Aumentada la velocidad de ataque en un 15%
* Agregado VFX de disparo
* Agregado animación de transición a Tridente Rojo
* Agregado animación de cambio de arma
* Cambiada la Textura del Disparo Básico (Tx_BlueShot)


### Tridente Rojo
* Agregado Tridente Rojo (Reemplaza al Tridente Celeste al estar transformado en la forma roja, Modelo: M_RedTrident, Textura: T_RedTx)
* Cambiado Ataque primario (Realiza un corte en horizontal en cono delante del jugador, rango de 15 unidades de largo por 40 de ancho, daño: 2, curación: +1 de vida por cada enemigo alcanzado, delay 0.5 segundos)
* Agregado Animación de ataque primario
* Agregado Ataque Secundario (Realiza un estocada delante del jugador, rango de 45 unidades de largo por 4 de ancho, daño: 3, curación: +2 de vida por cada enemigo, alcanzado, delay 0.75 segundos) 
* Agregado Animación de ataque primario
* Agregado animación de transición a Tridente Celeste
* Agregado animación de cambio de arma

### Cetro Azul
* Agregado Cetro Azul (Modelo: M_BlueScepter, Textura: T_BlueSpTx)
* Agregado Limite de munición (Munición Azul: 8)
* Agregado Ataque Primario (Dispara un Relámpago que Stunea a los enemigos y se encadena a 4 enemigos adyacentes en un rango de 8 unidades del último enemigo golpeado, Consume 3 de munición, Daño: 0.5, delay, 1.20 segundos, Modelo: M_Thunder, Textura: T_ThunTx)
* Agregado Ataque Secundario (Spawnea una nube directamente arriba del jugador de la que caen 5 disparos por segundo desde posiciones aleatorias de la nube, duración: 10 segundos, modelo: M_Cloud, daño: 1 por disparo)
* Agregado Animación de Ataque primario
* Agregado Animación de Ataque Secundario
* Agregado Animación de Aparición de Nube
* Agregado Animación de Nube
* Agregado Animación de Disipación de Nube
* Agregado Animación de Transición a Cetro Rojo
* Agregado animación de cambio de arma

### Cetro Rojo
* Agregado Cetro Rojo (Modelo: M_RedScepter, Textura: T_RedSpTx)
* Agregado Ataque Primario (Realiza un ataque delante del jugador que hace daño al enemigo más cercano al jugador que se encuentre dentro del rango, rango 3 unidades de largo por 3 de ancho, daño: 4, curación: +3 de vida, delay: 0.30 segundos)
* Agregado Ataque Secundario (Realiza un ataque delante del jugador que hace daño al enemigo más cercano al jugador que se encuentre dentro del rango, rango 6 unidades de largo por 6 de ancho, daño: 7, curación: +5 de vida, delay: 1.40 segundos)
* Agregado Animación de ataque primario
* Agregado Animación de ataque secundario
* Agregado Animación de Transición a Cetro Azul
* Agregado Animación de cambio de arma

### Coletazo
* Agregado Ataque especial Coletazo (Realiza daño en área con radio de 5 unidades alrededor del jugador, Daño: 1.5, Modelo: M_SharkTail)
* Agregado Animación de ataque
* Agregado VFX de Área de daño
* Agregado Cooldown de reactivación de ataque (5 segundos)



## **Enemigos**

### **Reloj Azul**
* Modificado Animación de muerte (Reducido el tamaño en un 50%, reducido el brillo en un 35%, Agregado instancia final de FadeOut)
* Arreglado bug: La animación de movimiento ahora loopea de forma correcta
* Cambiado valor de vida: 2 -> 4
* Cambiado Ataque a distancia (Ahora dispara 3 tiros en forma de cono)
* Cambiado Velocidad de ataque (Ahora dispara cada 2 segundos)
* Agregado Drop de Munición Azul (Ahora tiene chance de 15% de soltar un item de Munición Azul al ser matados con el Cetro Rojo)
* Agregado Animación de Stun (El enemigo se queda estático durante 2 segundos)
* Agregado Efecto de partículas de Stun (Textura: T_StunParticle)
* Reducida Velocidad de movimiento: 10 -> 6

### **Reloj Rojo**
* Modificado Animación de muerte (Reducido el tamaño en un 50%, reducido el brillo en un 35%, Agregado instancia final de FadeOut)
* Arreglado bug: La animación de movimiento ahora loopea de forma correcta
* Cambiado valor de vida: 3 -> 5
* Agregado Drop de Munición Azul (Ahora tiene chance de 15% de soltar un item de Munición Azul al ser matados con el Cetro Rojo)
* Agregado Animación de Stun (El enemigo se queda estático durante 2 segundos)
* Agregado Efecto de partículas de Stun (Textura: T_StunParticle)
* Reducida Velocidad de movimiento: 10 -> 6

### **Reloj Dorado**
* Modificado Animación de muerte (Reducido el tamaño en un 50%, reducido el brillo en un 35%, Agregado instancia final de FadeOut)
* Arreglado bug: La animación de movimiento ahora loopea de forma correcta
* Cambiado valor de vida: 2 -> 3
* Agregado Drop de Munición Azul (Ahora tiene chance de 15% de soltar un item de Munición Azul al ser matados con el Cetro Rojo)
* Agregado Animación de Stun (El enemigo se queda estático durante 2 segundos)
* Agregado Efecto de partículas de Stun (Textura: T_StunParticle)
* Reducida Velocidad de movimiento: 10 -> 6

### **Ataque de Reloj**
* Reducido el brillo en un 35%

### **Engranaje**
* Agregado Comportamiento (persigue al jugador, daña al jugador al colisionar con él)
* Agregado Velocidad de movimiento (10)
* Agregado Vida (2)
* Agregado Daño (5)
* Agregado Modelo (M_Gear)
* Agregado Textura (T_GearTx)
* Agregado Animación de Stun (El enemigo se queda estático durante 2 segundos)
* Agregado Efecto de partículas de Stun (Textura: T_StunParticle)
* Agregado Animación de Movimiento
* Agregado Animación de Muerte


### **Aguja**
* Agregado Comportamiento Stall (Se queda estático durante 0.5 segundos, registra la última posición del jugador)
* Agregado Comportamiento Flight (Vuela en dirección a la última posición registrada del jugador durante 2 segundos, daña al jugador al colisionar con él)
* Agregado Velocidad de movimiento (17)
* Agregado Vida (1)
* Agregado Daño (3)
* Agregado Modelo (M_Hand)
* Agregado Textura (T_HandTx)
* Agregado Animación de Stun (El enemigo se queda estático durante 2 segundos)
* Agregado Efecto de partículas de Stun (Textura: T_StunParticle)
* Agregado Animación de Movimiento
* Agregado Animación de Muerte

### **Kronii**
*Agregado animación de movimiento
*Agregado animación de ataque
*Agregado Propiedad: Inmunidad al Stun (Este enemigo no se queda estático tras recibir un Stun)