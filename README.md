# KUIPER OS 26.04.3 (GNOME)

ISO instalable de KUIPER OS, basado en Ubuntu 26.04 LTS y con el escritorio GNOME.

## Descarga e instalación

1. Descarga las 105 partes `KUIPER-OS-26.04-amd64.part000` a `part104`, además de `SHA256SUMS`, desde la release.
2. Ponlas en una misma carpeta y reconstruye la ISO.

En Linux:

   ```sh
   cat KUIPER-OS-26.04-amd64.part* > KUIPER-OS-26.04-amd64.iso
   ```

En Windows, abre PowerShell en esa carpeta y ejecuta:

   ```powershell
   $parts = Get-ChildItem KUIPER-OS-26.04-amd64.part* | Sort-Object Name
   $out = [System.IO.File]::Create("KUIPER-OS-26.04-amd64.iso")
   try {
     foreach ($part in $parts) {
       $input = [System.IO.File]::OpenRead($part.FullName)
       try { $input.CopyTo($out) } finally { $input.Dispose() }
     }
   } finally { $out.Dispose() }
   ```

3. Comprueba que la descarga está completa. En Linux:

   ```sh
   sha256sum -c SHA256SUMS
   ```

   En Windows, ejecuta `Get-FileHash .\KUIPER-OS-26.04-amd64.iso -Algorithm SHA256` y compara el resultado con el hash que aparece en `SHA256SUMS`.

4. Graba la ISO en una memoria USB e inicia el equipo desde ella. El instalador permite elegir el usuario y la contraseña del sistema instalado.

Las partes se publican separadas para facilitar la descarga; juntas reconstruyen una ISO de aproximadamente 1,7 GB. Creador: Leo Minaya.
