## Configurar computadora con GitHub  

### Configuración SSH para Windows (WSL/Linux)

1.  Generar el par de llaves

Abre tu terminal y ejecuta:

```bash
ssh-keygen -t ed25519 -C "tu_email@ejemplo.com"
```
- Presiona Enter para aceptar la ubicación por defecto.
- Ingresa una contraseña (opcional, pero recomendada) y confírmala.

2. Iniciar el agente SSH

```bash
eval "$(ssh-agent -s)"
```

3. Agregar la llave al agente

```bash
ssh-add ~/.ssh/id_ed25519
```
(Ingresa la contraseña que definiste en el paso 1).

4. Copiar la llave pública

```bash
cat ~/.ssh/id_ed25519.pub
```
Copia todo el texto que aparece en pantalla (empieza por ssh-ed25519 y termina con tu correo).

5. Registrar en GitHub
* Ve a GitHub > Settings > SSH and GPG keys.
* Haz clic en New SSH key.
* Pega tu llave y dale un nombre identificativo (ej: "Mi PC Windows").

6. Verificar conexión

```bash
ssh -T git@github.com
```
