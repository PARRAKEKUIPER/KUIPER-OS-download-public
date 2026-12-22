# KUIPER OS 26.04.3 (GNOME)

ISO instalable de KUIPER OS, basado en Ubuntu 26.04 LTS y con el escritorio GNOME.

## Descarga e instalación

1. Descarga todas las partes `KUIPER-OS-26.04-amd64.part*` de la release.
2. Ponlas en una misma carpeta y reconstruye la ISO:

   ```sh
   cat KUIPER-OS-26.04-amd64.part* > KUIPER-OS-26.04-amd64.iso
   ```

3. Comprueba que la descarga está completa:

   ```sh
   sha256sum -c SHA256SUMS
   ```

4. Graba la ISO en una memoria USB e inicia el equipo desde ella. El instalador permite elegir el usuario y la contraseña del sistema instalado.

Las partes se publican separadas para facilitar la descarga; juntas reconstruyen una ISO de aproximadamente 1,7 GB. Creador: Leo Minaya.
