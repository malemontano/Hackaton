# Proyecto Hackaton 2026
Proyecto del equipo **eciExploit** para la Hackatón de Hardware 2026, organizada por la Comisión de Estudiantes de Computación (ComCom) del Departamento de Computación de la Facultad de Ciencias Exactas y Naturales de la UBA. Quedó en **cuarto lugar** entre 20 equipos.
 
## ¿Qué es?
 
Diseñamos un dispositivo pensado para adultos mayores que viven con autonomía pero necesitan un poco de compañía a la distancia. Su función principal es recordarle a la persona qué medicamento tiene que tomar, y avisarle a quien la cuida si lo tomó o si necesita ayuda.

- **Recordatorio:** a la hora indicada, el dispositivo avisa con sonido y con un mensaje en la pantalla qué medicamento corresponde tomar.
- **Confirmación de la toma:** la persona confirma con un botón y el dispositivo le avisa a la persona cuidadora.
- **Botón de emergencia:** un botón dedicado alerta al instante al cuidador.
- **Configuración desde el celular:** el cuidador carga y modifica los eventos (medicamentos y horarios) desde una página web, sin instalar nada.


## El contexto: la hackatón
 
La Hackatón de Hardware 2026 reunió a 20 equipos de cuatro personas. Cada equipo recibió una placa de desarrollo y tuvo dos días para convertirla en un producto o una solución, y presentarla ante un jurado técnico.
 
La placa contaba con:
 
- Microcontrolador ESP32-S3 con WiFi y Bluetooth
- 8 MB de RAM y 16 MB de flash
- Pantalla
- Micrófono MEMS
- Amplificador de audio y conector para parlante
- Joystick de cuatro direcciones y cuatro botones
- Header que expone un puerto I2C, para conectar dos placas entre sí
- USB-C, con botones de RESET y BOOT
 
Más información sobre el evento: https://comcom.dc.uba.ar/hackaton/

## Cómo funciona
 
El sistema usa **dos placas** y un celular:
 
```
   ┌────────────────┐   WiFi / WebSocket   ┌────────────────┐   WiFi   ┌───────────┐
   │ Placa PRODUCTO │ ───────────────────► │  Placa SERVER  │ ◄─────── │  Celular  │
   │ (la persona)   │ ◄─────────────────── │  (SoftAP)      │          │ (cuidador)│
   └────────────────┘                      └────────────────┘          └───────────┘
```
 
- **Placa producto:** es el dispositivo que usa la persona mayor. Muestra el aviso en pantalla, reproduce el sonido y tiene los botones para confirmar la toma y para la emergencia. Se conecta a la red de la placa server y le consulta cuáles son los eventos pendientes.
- **Placa server:** levanta su propia red WiFi (punto de acceso, SSID `eciExploit`) y corre un servidor HTTP y un WebSocket (`/ws`). Sirve la página web desde la que el cuidador agrega eventos y desde donde se reciben las alertas, y se comunica en tiempo real con la placa producto.
- **Celular del cuidador:** se conecta a la red `eciExploit` y abre la página web del server. No necesita ninguna aplicación.
 

 
