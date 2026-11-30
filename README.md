# MediCase Clínico

> **Cuidando tu insulina, estés donde estés.**

App Android que **vigila en tiempo real un estuche refrigerado de insulina** con IoT: lee su temperatura, ubicación y cierre; avisa si la insulina sale del rango seguro (15 °C – 30 °C); permite compartir el estuche con cuidadores; y trae a **LIVI**, un asistente con IA (Gemini) que aconseja según el estado del estuche, tu agenda y el clima.

Proyecto final del curso de desarrollo de aplicaciones móviles — Tecsup.

| | |
|---|---|
| 🎬 Video demostrativo (YouTube) | **PENDIENTE: pegar el enlace aquí** |
| 🏛️ Ficha en Vitrina | **PENDIENTE: pegar el enlace aquí** (vitrina.xrlabs.lat) |
| 📊 Presentación (Google Slides) | **PENDIENTE: pegar el enlace aquí** |

---

## Capturas

| Inicio | Historial térmico | Mapa |
|---|---|---|
| ![Inicio](capturas/app-01-inicio.png) | ![Historial](capturas/app-02-historial-termico.png) | ![Mapa](capturas/app-03-mapa.png) |

| Alertas | Seguridad |
|---|---|
| ![Alertas](capturas/app-04-alertas.png) | ![Seguridad](capturas/app-05-seguridad.png) |

---

## Qué hace

- **Temperatura en vivo** del estuche (sensor DS18B20 en un ESP32) con estado *Seguro / Precaución / Crítico*.
- **Historial térmico** de 24 h, 7 y 30 días con gráfica interactiva, resumen del periodo y una **estimación orientativa** de si la insulina pudo perder efectividad. Exporta un **reporte médico en PDF**.
- **Alertas** de temperatura, desconexión, salida de geocerca y accesos no autorizados, como notificaciones y dentro de la app.
- **Mapa y geocercas:** posición GPS del estuche (y la del teléfono) con zonas seguras; **Modo Pérdida / Robo** con alarma sonora y GPS rápido.
- **Seguridad:** contraseña de 4 dígitos del estuche, **cada administrador controla solo su estuche**, e invitados (cuidadores) con permisos individuales.
- **Recordatorios de insulina** con alarmas del sistema.
- **Widgets** de pantalla de inicio (estado de la insulina y últimas alertas).
- **4 idiomas** (español, inglés, francés y portugués), tema claro/oscuro y tamaño de letra ajustable.

## Componente de IA — LIVI

LIVI es un asistente conversacional integrado en el flujo principal (botón flotante en toda la app) con **Gemini a través de Firebase AI Logic** (`gemini-flash-lite-latest`, plan Spark, sin ninguna clave dentro de la app).

**Cómo funciona (datos reales, nada simulado):**
1. Al enviar una pregunta, `BuildAssistantContextUseCase` arma un resumen en texto con los **datos reales del momento**: temperatura y estado, cierre, conexión, ubicación del estuche, alertas recientes.
2. Se le suman la **agenda** del teléfono (`CalendarContract`, solo lectura y con permiso) y el **clima y recorrido** (Open-Meteo, con la posición del teléfono y del estuche).
3. `FirebaseAssistantRepository` envía ese contexto, las instrucciones de LIVI (rol, tono, reglas de honestidad, idioma de la app) y el historial reciente a Gemini.
4. La respuesta se muestra con estados de **carga, vacío, error con reintentar y éxito**, y puede **leerse en voz alta** (TextToSpeech del sistema) o **dictarse** (reconocimiento de voz del sistema), sin gastar tokens extra.

Guardas: respuestas cortas, máximo de tokens, historial limitado, "no soy médico" y nunca inventa datos (`"sin dato"` cuando falta algo). Un invitado solo recibe lo que sus permisos le dejan ver.

## Arquitectura

**MVVM + flujo de datos unidireccional (UDF)** con inyección manual (`AppContainer`):

```
UI (Jetpack Compose, Material 3)      ← observa StateFlow, emite eventos
        │
ViewModel (viewModelScope)           ← estado inmutable: Loading / Empty / Error / Success
        │
Domain: casos de uso y modelos puros ← lógica de negocio testeable en JVM
        │
Repository (interfaces en domain, implementaciones en data)
   ├── Room (lecturas, alertas, ubicaciones, geocercas)  ·  DataStore (preferencias)
   ├── MQTT (HiveMQ, TLS)  /  BLE (respaldo)  ←  ESP32 del estuche
   ├── Firebase Auth + Firestore (cuentas, invitados, estuche por cuenta)
   └── Firebase AI Logic (Gemini) · Open-Meteo · CalendarContract
```

Todo flujo de datos maneja errores (`Result` / `.catch`); ninguna pantalla muestra datos inventados: sin dato se ve `--` o un estado vacío.

## Stack tecnológico

Kotlin 2.2 · Jetpack Compose + Material 3 · Navigation Compose · Coroutines / Flow · Room · DataStore · Firebase (Auth, Firestore, AI Logic) · MQTT (HiveMQ Client) · Bluetooth LE · MapLibre + OpenFreeMap · Glance (widgets) · Open-Meteo · AGP 9.3 / Gradle 9.6 · Firmware en Arduino (ESP32, DS18B20, GPS NEO-6M, teclado, servo, LCD).

## Estructura del repositorio

```
app/            App Android (data / domain / ui / di)
firmware/       Código del ESP32 (Arduino IDE) y sketches de diagnóstico
hardware/       Protocolos BLE y MQTT con el firmware
firebase/       Reglas de seguridad de Firestore
gradle/         Version Catalog y wrapper
capturas/       Capturas de la app
```

## Cómo compilar y ejecutar

Requisitos: Android Studio reciente (AGP 9.3), JDK 17, un teléfono Android 8.0+ (minSdk 26).

1. Clona el repositorio y ábrelo en Android Studio.
2. Copia `local.properties.example` a `local.properties` y completa tus datos (**este archivo nunca se sube**):
   - `sdk.dir` (lo pone Android Studio).
   - Opcional, para MQTT: `MQTT_HOST`, `MQTT_PORT`, `MQTT_USE_TLS`, `MQTT_TOPIC_PREFIX`, `MQTT_USERNAME`, `MQTT_PASSWORD`. Sin ellas la app usa Bluetooth LE.
3. Crea un proyecto en Firebase, activa **Authentication** (correo), **Firestore** y **Firebase AI Logic**, descarga `google-services.json` y colócalo en `app/` (**tampoco se sube**). Publica `firebase/firestore.rules` en Firestore.
4. Ejecuta `./gradlew assembleDebug` (o Run en Android Studio) en un **dispositivo físico**.
5. Pruebas: `./gradlew testDebugUnitTest` (más de 560 tests JVM) y `./gradlew connectedDebugAndroidTest` (pruebas de interfaz con Compose).

### Firmware del estuche
Abre `firmware/medicase_esp32/medicase_esp32.ino` en Arduino IDE 2, copia `secrets.example.h` a `secrets.h` con tu Wi-Fi y tu broker (**no se sube**) y carga la placa ESP32. El contrato con la app está en `hardware/mqtt-protocol.md` y `hardware/ble-protocol.md`.

## Seguridad

Credenciales y claves **fuera del repositorio** (`local.properties`, `google-services.json`, `secrets.h` están en `.gitignore`). El PIN del estuche nunca se guarda en la app y no viaja sin TLS. Reglas de Firestore: cada cuenta solo lee lo suyo y lo de su estuche.

## Equipo

| Integrante | GitHub |
|---|---|
| Gabriel | [@gabrielcuadros-cmyk](https://github.com/gabrielcuadros-cmyk) |
| Aileen | [@valeriaapazacu-maker](https://github.com/valeriaapazacu-maker) |
| Jahmpiero | PENDIENTE |
| Mauricio | [@mauriciogallegos-create](https://github.com/mauriciogallegos-create) |
| Frank | [@FRANK-0409](https://github.com/FRANK-0409) |
| Josefa | PENDIENTE |

Docente asesor: Benjamín Pareja.
