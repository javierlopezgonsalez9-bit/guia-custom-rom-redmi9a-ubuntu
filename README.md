# Despliegue de LineageOS 20.0 (Android 13) en Xiaomi Redmi 9A / 9AT (dandelion / blossom)

*Versión corregida — incluye salvaguardas de partición `persist`, corrección de rutas y ampliación de la comparativa con Motorola Moto G54*

## 1. Especificaciones del entorno y requisitos

**Sistema anfitrión**
- Sistema operativo: Ubuntu Linux (24.04 / 26.04 LTS)
- Dependencias: `android-tools-adb`, `android-tools-fastboot`, `python3`, `python3-venv`, `libusb-1.0-0`
- Herramienta de interfaz MediaTek: `mtkclient`, ejecutado en un entorno virtual aislado (venv)

**Dispositivo objetivo**
- Modelo: Xiaomi Redmi 9A / 9AT (dandelion / blossom)
- SoC: MediaTek Helio G25 (MT6765, ARM64)
- Esquema de particiones: A-only, con partición `recovery` dedicada

**Artefactos de software requeridos**
- Firmware base (Android 11): `miui_DANDELIONGlobal_V12.5.5.0.RCDMIXM_...zip` (~1,9 GB)
- Imagen del sistema (Android 13): `lineage-20.0-20231105-UNOFFICIAL-blossom.zip` (~933 MB | MD5: 3b7a9398eaaef04b9e05015258abeb41)
- Imagen de recuperación: `recovery.img` (TWRP u OrangeFox compilado para blossom/dandelion)
- GApps (opcional): `NikGApps-core-arm64-13-...zip`

## 2. Configuración de permisos USB en el sistema anfitrión

```bash
# Definir regla udev para el identificador de fabricante MediaTek (0e8d)
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", MODE="0666"' | sudo tee /etc/udev/rules.d/51-mtk.rules
sudo udevadm control --reload-rules && sudo udevadm trigger

# Detener el servicio ModemManager para evitar colisiones en el puerto serie VCOM
sudo systemctl stop ModemManager
```

## 3. Interfaz BROM y operativa con mtkclient

El MT6765 permite ejecutar un payload en modo BROM (`mt6765_payload.bin`) para omitir las comprobaciones SLA/DAA y operar directamente sobre la tabla GPT.

**Secuencia de conexión física**
1. Iniciar la escucha antes de conectar el hardware: `cd ~/mtkclient && source venv/bin/activate && python3 mtk.py printgpt`
2. Apagar completamente el terminal (mantener Encendido 12–15 s si estaba reiniciando).
3. Mantener pulsados Volumen Arriba + Volumen Abajo y conectar el cable USB; liberar al detectarse el dispositivo.

### ⚠️ Respaldo obligatorio antes de tocar `persist`, `nvram` o `nvdata`

La partición `persist` almacena datos **únicos por unidad y no regenerables por software**: calibración de acelerómetro/giroscopio/proximidad, direcciones MAC de Wi-Fi/Bluetooth y, en muchos modelos, los blobs de DRM Widevine L1. Borrarla con `mtk.py e persist` sin copia previa es una pérdida de datos **irreversible**.

```bash
# Volcado de particiones críticas de identidad y radiofrecuencia (ejecutar SIEMPRE antes de e/w en BROM)
python3 mtk.py r persist,nvram,nvdata,protect1,protect2 persist.bin,nvram.bin,nvdata.bin,protect1.bin,protect2.bin

# Verificación: tamaño > 0 bytes y checksum, no solo existencia del archivo
ls -la persist.bin nvram.bin nvdata.bin protect1.bin protect2.bin
md5sum persist.bin nvram.bin nvdata.bin protect1.bin protect2.bin
```

Un archivo truncado por desconexión USB puede tener tamaño no nulo pero estar corrupto; no te fíes solo de `ls`, compara el checksum si vas a repetir el volcado.

**`frp` no es lo mismo que `persist`:**
- `frp` (Factory Reset Protection) solo guarda el estado de vinculación de la cuenta de Google. Borrarla con `mtk.py e frp` es seguro y habitual.
- `persist` contiene datos de hardware irrecuperables. Si necesitas limpiar residuos ahí, móntala desde el recovery y edítala selectivamente, o restaura una imagen limpia — **nunca** la dejes en blanco con `mtk.py e persist`.

**Ejecución de operaciones de bajo nivel**

*(Si la sesión BROM se cierra al terminar una instrucción, repite el ciclo de conexión física antes del siguiente comando.)*

```bash
# 1. Desbloqueo del gestor de arranque en la partición seccfg
python3 mtk.py da seccfg unlock

# 2. Borrado de la partición de control de cuenta (FRP) — seguro, una vez respaldado persist aparte
python3 mtk.py e frp

# 3. Escritura del entorno de recuperación personalizado y reinicio
python3 mtk.py w recovery ~/Descargas/recovery.img
python3 mtk.py reset
```

**Nota técnica sobre la vinculación de fabricante (Mi Account / Find Device):** sustituir MIUI por LineageOS elimina los servicios en espacio de usuario que muestran el bloqueo en pantalla, pero **no borra el vínculo en los servidores de Xiaomi**, que queda asociado al identificador de hardware. Si en el futuro se reinstala MIUI oficial, el bloqueo de cuenta volverá a activarse. Esto es un *bypass*, no una eliminación del bloqueo.

## 4. Despliegue en entorno de recuperación (TWRP / OrangeFox)

**Arranque en modo recovery**
1. Con el dispositivo apagado y desconectado, mantener Volumen Arriba + Encendido.
2. Al ver el logotipo del fabricante, soltar Encendido y mantener Volumen Arriba hasta entrar en la interfaz táctil del recovery.

**Transferencia de paquetes mediante ADB**

```bash
adb push ~/Descargas/miui_DANDELIONGlobal*.zip /sdcard/
adb push ~/Descargas/lineage-20.0-20231105-UNOFFICIAL-blossom.zip /sdcard/
```

*(Se generaliza la ruta a `~/Descargas/`; la ruta original con el subdirectorio con errata tipográfica era específica de un entorno local y no es portable.)*

**Procedimiento de instalación** (sin reiniciar entre pasos)
1. Saneamiento de particiones (Wipe → Advanced Wipe): marcar solo Dalvik/ART Cache, Cache, System, Vendor y Data. Excluir Internal Storage para conservar los paquetes transferidos.
2. Instalación (Install):
   - Paso 1: `miui_DANDELIONGlobal_V12.5.5.0.RCDMIXM_...zip` (firmware base y vendor a Android 11).
   - Paso 2: `lineage-20.0-20231105-UNOFFICIAL-blossom.zip` (sistema Android 13).
   - Paso 3 (opcional): `NikGApps-core-arm64-13-...zip`.
3. Eliminación de cifrado previo (Wipe → Format Data): confirmar escribiendo `yes` para eliminar el cifrado heredado de MIUI en `/data` y prevenir bootloops.
4. Reboot → System: el primer arranque tarda 3–5 minutos (compilación inicial de caché ART).

## 5. Comparativa técnica: Xiaomi Redmi 9A vs. Motorola Moto G54 (cancunf)

| Parámetro técnico | Xiaomi Redmi 9A/9AT (dandelion) | Motorola Moto G54 (cancunf) |
|---|---|---|
| Método de desbloqueo | Exploit de hardware BROM (mtkclient) — no requiere autorización del fabricante | Token oficial vía fastboot: requiere obtener el identificador único con `fastboot oem get_unlock_data`, tramitarlo en el portal de soporte de Motorola (sujeto a elegibilidad de operador y anula la garantía) y haber activado antes "Desbloqueo OEM" en Opciones de desarrollador |
| SoC y protecciones de arranque | MediaTek Helio G25 (MT6765) — generación vulnerable al exploit BROM clásico | MediaTek Dimensity 7020 (MT6855) — implementa arranque seguro moderno; el exploit BROM usado en el MT6765 **no es aplicable** |
| Arquitectura de particiones | Solo A, con `recovery` independiente | Particiones dinámicas A/B (`boot`, `vendor_boot`, `dtbo`) |
| Entorno de recuperación | TWRP / OrangeFox (Install .zip) | LineageOS Recovery (`adb sideload`) |

## 6. Descargo de responsabilidad

Esta documentación tiene fines estrictamente técnicos y educativos orientados a la administración de sistemas embebidos y dispositivos móviles. La alteración del gestor de arranque y la instalación de firmware de terceros conllevan riesgos inherentes, incluida la pérdida irreversible de datos de `persist` si no se siguen las salvaguardas de respaldo indicadas, y se ejecutan bajo entera responsabilidad del operador.
