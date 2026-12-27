# mesa-amber-build

Workflow de GitHub Actions que compila [mesa-amber](https://salsa.debian.org/xorg-team/lib/mesa-amber) (Mesa 21.3.9) para **Debian 13 Trixie** con el driver clásico **i915**, para recuperar OpenGL por hardware en GPUs Intel Gen3.

> **Si seguiste la versión anterior de este README** (`dpkg -i --force-breaks --force-overwrite`), ese método deja las dependencias de apt rotas. Una reparación automática o manual (`apt-get -f install`) puede quitar muchos paquetes; en un equipo con Q4OS su tarea semanal quitó 41, incluido el navegador. Mira [Deshacer la instalación antigua](#deshacer-la-instalación-antigua).

## Probado en

| Equipo | GPU | Resultado |
|---|---|---|
| HP 530, Q4OS 6.6 (Debian 13), amd64 | Intel 945GME (PCI `0x27AE`) | `Mesa DRI Intel(R) 945GME`, OpenGL 1.4, GLX de 64 bits |

Otros chips Gen3 (GMA 900, 950, 3100) **no se han probado**.

## El problema

En ese equipo, con Debian 13 y el driver de X `intel` (UXA), OpenGL cae a `llvmpipe` (software, CPU).

Mesa 25 conserva un driver Gallium para Gen3 (`i915g`), así que no parece que falte el driver. La causa probable es que el GLX de Mesa 25 se compila por defecto sin DRI2 y el driver `intel` no ofrece DRI3 en Gen3. Se dedujo del código de Mesa, de su empaquetado en Ubuntu y del driver `intel`; no se ha confirmado en el paquete de Debian.

mesa-amber todavía usa DRI2 y tiene el driver clásico i915, pero la receta de Debian no lo compila. El workflow aplica un cambio mínimo a `debian/rules` para agregar `i915` a `DRI_DRIVERS`.

## Requisitos

- Debian 13, amd64.
- `xserver-xorg-video-intel` con UXA. En el HP 530 el driver `modesetting` falla con un segfault. Ejemplo de `/etc/X11/xorg.conf.d/20-intel.conf`:

```
Section "Device"
    Identifier "Intel"
    Driver     "intel"
    Option     "AccelMethod" "uxa"
EndSection
```

## Instalar (aparte, sin tocar apt)

Los paquetes se extraen en `/opt/mesa-amber`. No se instalan con `dpkg`, así que no chocan con el Mesa del sistema.

```bash
mkdir -p ~/amber-debs && cd ~/amber-debs
base=https://github.com/Codscar/mesa-amber-build/releases/download/amber-8
for f in SHA256SUMS libglapi-amber_21.3.9-2_amd64.deb libgl1-amber-dri_21.3.9-2_amd64.deb libegl-amber0_21.3.9-2_amd64.deb libglx-amber0_21.3.9-2_amd64.deb; do wget -nv "$base/$f"; done
sha256sum -c SHA256SUMS
```

Continúa solo si las cuatro sumas salen bien.

```bash
for f in *.deb; do sudo dpkg -x "$f" /opt/mesa-amber; done
```

Comprueba que no falten librerías (no debe imprimir nada):

```bash
A=/opt/mesa-amber/usr/lib/x86_64-linux-gnu
LD_LIBRARY_PATH=$A ldd $A/dri/i915_dri.so $A/libGLX_amber.so.0 | grep 'not found'
```

Crea el lanzador:

```bash
sudo tee /usr/local/bin/amber-run >/dev/null <<'SH'
#!/bin/sh
A=/opt/mesa-amber/usr/lib/x86_64-linux-gnu
exec env LD_LIBRARY_PATH="$A${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" LIBGL_DRIVERS_PATH="$A/dri" __GLX_VENDOR_LIBRARY_NAME=amber "$@"
SH
sudo chmod 755 /usr/local/bin/amber-run
```

## Usar

```bash
amber-run glxinfo -B
```

Debe mostrar tu GPU Intel y no `llvmpipe` (`glxinfo` viene en el paquete `mesa-utils`). Para acelerar un programa, ábrelo con `amber-run <programa>`. No pongas `LD_LIBRARY_PATH` de forma global.

## Límites

- Solo programas de **64 bits** que usen **GLX**. Las aplicaciones de 32 bits (por ejemplo, Wine de 32 bits) y las que usan EGL siguen con el Mesa del sistema.
- **OpenGL 1.4**. Lo que pida un contexto «core» o una versión mayor no funcionará. Ejemplo: en Mupen64Plus usa el plugin de vídeo `glide64mk2`, no `rice`.
- Estos paquetes no reciben actualizaciones de seguridad por apt.

## Desinstalar

```bash
sudo rm -rf /opt/mesa-amber /usr/local/bin/amber-run
```

Quita también `amber-run` de los lanzadores que hayas modificado.

## Deshacer la instalación antigua

**Este procedimiento no se ha probado tal cual.** Simula primero:

```bash
apt-get -s remove libegl-amber0 libglx-amber0 libgl1-amber-dri libglapi-amber
```

Si la lista de paquetes a quitar incluye algo más que esos cuatro, **no sigas**. Si solo están esos cuatro, repite con `sudo` y sin `-s`, y después:

```bash
sudo apt-get install --reinstall libgl1-mesa-dri
sudo sed -i.bak '/^__GLX_VENDOR_LIBRARY_NAME=amber$/d' /etc/environment
sudo apt-get check
```

## Compilar tus propios paquetes

1. Haz un fork de este repositorio.
2. En **Actions**, elige **Build mesa-amber for Debian 13** y pulsa **Run workflow**.
3. Al terminar, el workflow publica un release `amber-N` con los cuatro `.deb` y `SHA256SUMS`.

El workflow toma la última versión del código de mesa-amber en Debian, así que dos compilaciones pueden no ser idénticas.
