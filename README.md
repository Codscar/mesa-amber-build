# mesa-amber-build

GitHub Actions workflow que compila [mesa-amber](https://salsa.debian.org/xorg-team/lib/mesa-amber) para **Debian 13 Trixie** con el driver clásico **i915** habilitado — pensado para GPUs Intel Gen 3 (GMA 900/945/950/3100) que Mesa 25 ya no soporta por hardware.

## Problema que resuelve

Mesa 25 (Debian 13) abandonó el soporte hardware para GPUs Intel Gen 3. El archivo `i915_dri.so` queda como stub apuntando a `libdril_dri.so` y OpenGL cae a `llvmpipe` (software, CPU). En un Intel Core 2 esto es muy lento.

`mesa-amber` (Mesa 21.3.9) todavía tiene el driver clásico i915, pero la receta de Debian lo excluye del build por defecto (sólo incluye `i965`, que sirve para Gen 4-6). Este workflow aplica un parche mínimo a `debian/rules` para agregar `i915` a `DRI_DRIVERS`.

## Uso

1. Ve a [Actions](../../actions) → **Build mesa-amber for Debian 13** → **Run workflow**
2. Espera ~10-15 min
3. Descarga el artifact `mesa-amber-debs`
4. Descomprime e instala en el orden correcto:

```bash
cd mesa-amber-debs
sudo dpkg -i --force-breaks libglapi-amber_*.deb
sudo dpkg -i --force-breaks --force-overwrite libgl1-amber-dri_*.deb
sudo dpkg -i libegl-amber0_*.deb libglx-amber0_*.deb
```

5. Activa el driver amber a nivel sistema:

```bash
echo "__GLX_VENDOR_LIBRARY_NAME=amber" | sudo tee -a /etc/environment
```

6. Cierra sesión y entra de nuevo. Verifica:

```bash
glxinfo | grep "OpenGL renderer"
# Debería mostrar: Mesa DRI Intel(R) <tu chip>, no llvmpipe
```

## Notas

- Los flags `--force-breaks` y `--force-overwrite` son necesarios porque `libglapi-amber` declara `Breaks:` contra `libglapi-mesa` (que Debian 13 necesita mantener), y `i915_dri.so` colisiona con el stub de `libgl1-mesa-dri`.
- Si en algún upgrade futuro de Debian se rompen estos paquetes, re-ejecuta el workflow y reinstala.
- El Xorg driver `xserver-xorg-video-intel` con UXA debe permanecer — el driver `modesetting` hace segfault en chips Gen 3.

## Hardware verificado

- HP 530 Notebook PC (Intel 945GSE, PCI ID 0x27AE) — reporta `Mesa DRI Intel(R) 945GME` con OpenGL 1.4 funcionando por hardware.
