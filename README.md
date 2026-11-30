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
