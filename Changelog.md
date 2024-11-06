# **Gawr Gura: Senpai Taxer**
# **Version 1.0.0**

## **Menu Principal**
* Agregado Botón de Selección de nivel (Texto, Arte, Animación de Highlight, lleva a la pantalla de Selección de nivel)
* Agregada Imagen de fondo (M_Wallpaper)

## **Menu de Opciones**
* Agregado Slider de Volumen Master (Modifica el nivel de sonido de todos los tipos de sonidos)
* Agregado Slider de Volumen SFX (Modifica el nivel de sonido de los SFX)
* Agregado Slider de Volumen Music (Modifica el nivel de sonido de la música)

## **Menu de Selección de Nivel**
* Agregada Pantalla de selección de nivel
* Agregado Botón de Nivel 1 (Imágen, Texto, Animación de Highlight, Inicia el nivel 1)
* Agregado Botón de Nivel 2 (Imágen, Texto, Animación de Highlight, Inicia el nivel 2, se pone monocrómatica la imágen y la función desactivada hasta que se complete el Nivel 1)
* Agregado Botón de volver atrás (Texto, Arte, Animación de Highlight, lleva al menú principal)

## Menu de Pausa
* Agregado Botón de Opciones (Texto, Arte, Animación de Highlight, lleva a la pantalla de Opciones)

## **Jugador**

## **HUD**
* Modificado posición de la Cuenta Atrás (Ahora aparece centrada en la pantalla)
* Agregado slots de armas (Muestra qué armas tiene el jugador)
* Agregado ícono de Coletazo (Se ilumina si el Coletazo está listo para usar, se pone monocromático si el Coletazo se encuentra en Cooldown)

## **Armas**

### Tridente Celeste
* Aumentada la velocidad de ataque en un 15%
* Agregado VFX de disparo
* Agregado animación de transición a Tridente Rojo
* Agregado animación de cambio de arma


### Tridente Rojo
* Agregado Tridente Rojo (Reemplaza al Tridente Celeste al estar transformado en la forma roja, Modelo: M_RedTrident, Textura: M_RedTx)
* Agregado Ataque primario (Realiza un corte en horizontal en cono delante del jugador con rango de 15 unidades, hace 2 de daño, cura +1 de vida por cada enemigo alcanzado, delay 0.5 segundos)
* Agregado Animación de ataque primario
* Agregado Ataque Secundario (Realiza un estocada delante del jugador con rango de 45 unidades, hace 3 de daño, cura +2 de vida por cada enemigo, alcanzado, delay 0.75 segundos)
* Agregado Animación de ataque primario
* Agregado animación de transición a Tridente Celeste
* Agregado animación de cambio de arma

### Cetro Azul
* Agregado Cetro Azul (Modelo: M_BlueScepter, Textura: M_BlueSpTx)
* Agregado Limite de munición (Munición Azul: 8)
* Agregado Ataque Primario
* Agregado Ataque Secundario
* Agregado Animación de ataque primario
* Agregado Animación de Transición a Cetro Rojo
* Agregado animación de cambio de arma

### Cetro Rojo
* Agregado Cetro Rojo (Modelo: M_RedScepter, Textura: M_RedSpTx)
* Agregado Ataque Primario
* Agregado Ataque Secundario
* Agregado Animación de ataque primario
* Agregado Animación de Transición a Cetro Rojo
* Agregado animación de cambio de arma

### Coletazo
* Agregado Ataque especial Coletazo (Realiza daño en área con radio de 5 unidades alrededor del jugador, Modelo: M_SharkTail)
* Agregado Animación de ataque
* Agregado VFX de Área de daño
* Agregado Cooldown de reactivación de ataque (5 segundos)



## **Enemigos**

### **Reloj Azul**
* Reducido el tamaño de la explosión de muerte en un 50%
* Reducido el brillo de los VFX en un 35%
* Arreglado bug: La animación de movimiento ahora loopea de forma correcta
* Cambiado valor de vida 2 -> 4
* Cambiado Ataque a distancia (Ahora dispara 3 tiros en forma de cono)
* Cambiado Velocidad de ataque (Ahora dispara cada 2 segundos)
* Agregado Drop de Munición Azul (Ahora tiene chance de 15% de soltar un item de Munición Azul al ser matados con el Cetro Rojo)

### **Reloj Rojo**
* Reducido el tamaño de la explosión de muerte en un 50%
* Reducido el brillo de los VFX en un 35%
* Arreglado bug: La animación de movimiento ahora loopea de forma correcta
* Cambiado valor de vida 3 -> 5
* Agregado Drop de Munición Azul (Ahora tiene chance de 15% de soltar un item de Munición Azul al ser matados con el Cetro Rojo)

### **Reloj Dorado**
* Reducido el tamaño de la explosión de muerte en un 50%
* Reducido el brillo de los VFX en un 35%
* Arreglado bug: La animación de movimiento ahora loopea de forma correcta
* Cambiado valor de vida 2 -> 3
* Agregado Drop de Munición Azul (Ahora tiene chance de 15% de soltar un item de Munición Azul al ser matados con el Cetro Rojo)

### **Engranaje**

### **Aguja**

### **Kronii**
*Agregado animación de movimiento
*Agregado animación de ataque