
# Documentación del Sistema de Automatización para un controlador de liquidos en un laboratorio


## Índice
1. [Introducción y Objetivos](#introducción-y-objetivos)
2. [Diseño del Sistema](#diseño-del-sistema)
   - [Requisitos del Sistema](#requisitos-del-sistema)
 

3. [Programacion](#desarrollo-e-implementación)
   - [Partes de programación ](#implementación-en-CODESYS)
   - [Sensor LM35](#programación-ladder)
   - [Receptor de Temperatura](#interfaz-hmi)
   - [Comunicación entre sesiones y api](#implementación-en-OpenPLC)
4. [Validación del Sistema](#validación-del-sistema)
   - [Pruebas de Simulación](#pruebas-de-simulación)
6. [Conclusiones](#conclusiones)
7. [Referencias](#referencias)

## Introducción y Objetivos

Se busca crear un sistema de comunicación entre un medidor de temperatura, una api web (thingspeak) y un receptor  



### Objetivos específicos
- Automatizar el proceso de el envió de información a la api.
- Implementar una alarma visible al superar cierto margen pre establecido.
- Generar un sistema que envie la temperatura enviada.

## Diseño del Sistema

### Requisitos del Sistema

Los principales requisitos del sistema son:

- **Conexion con Thingspeak:** Control de nivel del liquido actual.
- **Alerta al superar el umbral:** Botones para simular la detección del liquido, .
- **Deteccion rapida de los cambios:** Visualización de estados, y salidas del sistema.

### Restricciones de Diseño

### Requisitos del tanque

## Requisitos Funcionales

| ID | Descripción | Prioridad | Viabilidad Técnica | Impacto |
|----|-------------|-----------|-------------------|---------|
| RF-01 | Control de temperatura| Alta | Alta | Alto - Funcionalidad inicial del sistema |
| RF-02 | El sistema debe indicar visualmente cuando supera el umbral. | Alta | Alta | Alta - indicar visualmente un estado superior al umbral |
| RF-03 | comunicacion efectiva con thing speak | Alta | Alta | Alto - eel sistema debe poder comunircarse con el api de thingspeak |


## Requisitos No Funcionales

| ID | Descripción | Prioridad | Viabilidad Técnica | Impacto |
|----|-------------|-----------|-------------------|---------|
| RNF-01 | Tiempos de operación | Alta | Alta | Alto - Afecta calidad del producto |


## Desarrollo e Implementación

### Implementación 


Entradas digitales (Inputs):

```plaintext
Input0 (int): Temperatura tomada por el LM35.
```

Salidas digitales (Outputs):

```plaintext
Output0 (Bool): Superacion del umbral.

```



### Partes de programación 

La programación del sistema está organizada en las siguientes secciones principales:

1. Secciones del código
* Sensor LM35
* Receptor de temperatura
* Comunicación entre sesiones y api



### Sensor LM35
<img width="554" alt="image" src="https://github.com/user-attachments/assets/7f5ac671-72cc-4386-a75b-9baa9484c1ad" />

configuracion standar del LM35


### Receptor de Temperatura

<img width="554" alt="image" src="https://github.com/user-attachments/assets/c8a7a74a-39ce-4b18-a00e-3deb11679859" />

Instrucciones para el funcionamiento del led

### Comunicación entre sesiones y api
<img width="1034" alt="image" src="https://github.com/user-attachments/assets/91517a91-984e-4642-949b-302f050c974a" />
<img width="759" alt="image" src="https://github.com/user-attachments/assets/eab2e31f-6b8d-42dd-9591-5a751e620d18" />
<img width="764" alt="image" src="https://github.com/user-attachments/assets/7c86267d-9bb5-4cd8-9999-c1024eae102f" />
<img width="896" alt="image" src="https://github.com/user-attachments/assets/4e2e6c74-837b-4e38-b6cd-4b034599c262" />





- **Visualización:** Indicadores de proceso y sensores.


## Validación del Sistema

Durante las pruebas de simulación se validaron los siguientes aspectos:

* Respuesta efectiva: comunicación efectiva con el api
* Sistema de la lógica efectiva: El sistema responde correctamente a los estados dados

### Prototipo en tinkercad

<img width="773" alt="image" src="https://github.com/user-attachments/assets/0a1d25f5-505b-453c-9847-ed187e6fe52b" />


---



## Conclusiones

El sistema de automatización cumple con los requisitos establecidos, proporcionando:

1. comunicacion con thingspeak.
2. Detección de temperatura .
3. activacion tras el superar el umbral.


## Referencias


## Recursos sobre LM35 y Automatización

### LM35 datasheet
[Datasheet](https://www.alldatasheet.es/html-pdf/8866/NSC/LM35/74/2/LM35.html) - Recursos oficiales sobre funcionamiento del integrado

### Thingspeak
[Thingspeak](https://thingspeak-mathworks-com.translate.goog/?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc) - guías del funcionamiento de thingspeak

### Chatgpt
[Chatgpt](https://chatgpt.com) - Ayuda para el planteamiento del codigo

### AutomationDirect Technical Library
[AutomationDirect Technical Library](https://library.automationdirect.com/) - Tutoriales y guías sobre programación de PLCs y automatización industrial.

### All About Circuits
[All About Circuits](https://www.allaboutcircuits.com/technical-articles/) - Artículos técnicos sobre control industrial y circuitos.




