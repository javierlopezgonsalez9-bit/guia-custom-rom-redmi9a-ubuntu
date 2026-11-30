# Despliegue de LineageOS 20.0 (Android 13) en Xiaomi Redmi 9A / 9AT (`dandelion` / `blossom`) desde Ubuntu Linux

Documentación técnica del procedimiento completo de acceso a bajo nivel mediante interfaz BROM/Preloader, desbloqueo del gestor de arranque (`seccfg`), saneamiento de particiones de seguridad (`frp` y `persist`), instalación de entorno de recuperación personalizado (TWRP / OrangeFox) y despliegue de **LineageOS 20.0 (Android 13)** desde un entorno anfitrión **Ubuntu Linux**.

---

## 1. Especificaciones del Entorno y Requisitos

### Sistema Anfitrión
* **Sistema operativo:** Ubuntu Linux (24.04 / 26.04 LTS)
* **Dependencias de sistema:** `android-tools-adb`, `android-tools-fastboot`, `python3`, `python3-venv`, `libusb-1.0-0`
* **Herramienta de interfaz MediaTek:** `mtkclient` ejecutado bajo entorno virtual aislado (`venv`)

### Dispositivo Objetivo
* **Modelo:** Xiaomi Redmi 9A / 9AT (`dandelion` / `blossom`)
* **Arquitectura / SoC:** MediaTek Helio G25 (MT6765, ARM64)
* **Esquema de particiones:** A-only con partición `recovery` dedicada

### Artefactos de Software Requeridos
1. **Firmware Base (Vendor Android 11):** `miui_DANDELIONGlobal_V12.5.5.0.RCDMIXM_...zip` (~1,9 GB)
2. **Imagen del Sistema (Android 13):** `lineage-20.0-20231105-UNOFFICIAL-blossom.zip` (~933 MB | MD5: `3b7a9398eaaef04b9e05015258abeb41`)
3. **Imagen de Recuperación:** `recovery.img` (TWRP u OrangeFox compilado para `blossom` / `dandelion`)
4. **Paquete de Servicios Google (Opcional):** `NikGApps-core-arm64-13-...zip`

---

## 2. Configuración de Permisos USB en el Sistema Anfitrión

Para permitir el acceso directo de lectura/escritura sobre dispositivos MediaTek en modo BROM sin escalada de privilegios ni bloqueos por parte de servicios de módem del sistema:

```bash
# Definir regla udev para el identificador de fabricante MediaTek (0e8d)
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", MODE="0666"' | sudo tee /etc/udev/rules.d/51-mtk.rules
sudo udevadm control --reload-rules && sudo udevadm trigger

# Detener el servicio ModemManager para evitar colisiones en el puerto serie VCOM
sudo systemctl stop ModemManager
```

---

## 3. Interfaz BROM y Operativa con `mtkclient`

El SoC MT6765 permite la ejecución de carga útil (*payload*) en modo BROM (`mt6765_payload.bin`) para omitir las comprobaciones SLA/DAA y operar directamente sobre la tabla de particiones GPT.

### Secuencia de Conexión Física
1. Inicializar la escucha en el terminal antes de conectar el hardware:

```bash
cd ~/mtkclient && source venv/bin/activate
python3 mtk.py printgpt
```

2. Asegurar el apagado completo del terminal (mantener pulsado **Encendido** durante 12–15 segundos en caso de reinicio).
3. Mantener pulsados simultáneamente **Volumen Arriba + Volumen Abajo** y conectar el cable USB. Liberar los botones una vez detectado el dispositivo en consola.

### Ejecución de Operaciones de Bajo Nivel
*(Nota: Si la interfaz BROM cierra la sesión al finalizar una instrucción, repetir el ciclo de conexión física antes de lanzar el siguiente comando).*

```bash
# 1. Desbloqueo del gestor de arranque en la partición seccfg
python3 mtk.py da seccfg unlock

# 2. Borrado de particiones de control de cuenta (FRP y estado persistente)
python3 mtk.py e frp
python3 mtk.py e persist

# 3. Escritura del entorno de recuperación personalizado y reinicio de hardware
python3 mtk.py w recovery ~/Descargas/recovery.img
python3 mtk.py reset
```

> **Nota técnica sobre vinculación de fabricante:** Al reemplazar la capa MIUI por una distribución AOSP pura (LineageOS 20.0), se eliminan los servicios propietarios de sincronización y bloqueo remoto (`FindDevice`), evitando solicitudes de activación en el arranque.

---

## 4. Despliegue en Entorno de Recuperación (TWRP / OrangeFox)

### Arranque en Modo Recovery
1. Con el dispositivo apagado y desconectado, mantener pulsados **Volumen Arriba + Encendido**.
2. Al visualizar el logotipo del fabricante, liberar **Encendido** manteniendo **Volumen Arriba** hasta acceder a la interfaz táctil del recovery.

### Transferencia de Paquetes mediante ADB

```bash
adb push ~/Descargas/"manipulacion y frp de mabiles"/miui_DANDELIONGlobal*.zip /sdcard/
adb push ~/Descargas/"manipulacion y frp de mabiles"/lineage-20.0-20231105-UNOFFICIAL-blossom.zip /sdcard/
```

### Procedimiento de Instalación
Ejecutar las siguientes acciones de forma secuencial sin reiniciar el dispositivo entre pasos:

1. **Saneamiento de particiones (`Wipe -> Advanced Wipe`):**
   * Seleccionar exclusivamente: `Dalvik / ART Cache`, `Cache`, `System`, `Vendor` y `Data`.
   * Excluir `Internal Storage` y almacenamiento externo para preservar los paquetes transferidos.
2. **Instalación de firmware y sistema (`Install`):**
   * **Paso 1:** Flashear `miui_DANDELIONGlobal_V12.5.5.0.RCDMIXM_...zip` para actualizar el firmware base y la partición `vendor` a Android 11.
   * **Paso 2:** Flashear `lineage-20.0-20231105-UNOFFICIAL-blossom.zip` para desplegar el sistema Android 13.
   * **Paso 3 (Opcional):** Flashear `NikGApps-core-arm64-13-...zip`.
3. **Eliminación de cifrado previo (`Wipe -> Format Data`):**
   * Confirmar escribiendo `yes` para eliminar el cifrado heredado de MIUI en `/data` y prevenir bucles de arranque.
4. **Inicialización (`Reboot -> System`):**
   * El primer arranque requiere entre 3 y 5 minutos para completar la compilación inicial de caché (`ART`).

---

## 5. Comparativa Técnica: Xiaomi Redmi 9A vs. Motorola Moto G54 (`cancunf`)

Para extrapolar el despliegue de LineageOS a un terminal **Motorola Moto G54 (`cancunf` — MediaTek Dimensity 7020)** desde el mismo entorno Ubuntu, deben considerarse las diferencias arquitectónicas de particionado y desbloqueo:

| Parámetro Técnico | Xiaomi Redmi 9A / 9AT (`dandelion`) | Motorola Moto G54 (`cancunf`) |
| :--- | :--- | :--- |
| **Método de Desbloqueo** | Exploit de hardware BROM (`mtkclient`) | Token oficial vía Fastboot (`fastboot oem unlock`) |
| **Arquitectura de Particiones** | Solo `A` (`recovery` independiente) | Particiones dinámicas `A/B` (`boot`, `vendor_boot`, `dtbo`) |
| **Entorno de Recuperación** | TWRP / OrangeFox (`Install .zip`) | LineageOS Recovery (`adb sideload`) |

---

## 6. Descargo de Responsabilidad

La documentación contenida en este repositorio tiene fines estrictamente técnicos y educativos orientados a la administración de sistemas embebidos y dispositivos móviles. La alteración del gestor de arranque y la instalación de firmware de terceros conllevan riesgos inherentes y se ejecutan bajo entera responsabilidad del operador.
