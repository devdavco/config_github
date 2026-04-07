1. Genera una clave SSH:

   Abre tu terminal.
   Ejecuta: ```bash ssh-keygen -t ed25519 -C "tu_correo@example.com" ``` y sigue las instrucciones para crear la clave.

2. Inicia el agente SSH:

    Ejecuta: ```bash eval "$(ssh-agent -s)". ```
    Luego, agrega tu clave privada: ```bash ssh-add ~/.ssh/id_ed25519.```

4. Copia la clave pública:

    Usa ```bash cat ~/.ssh/id_ed25519.pub``` para visualizarla y cópiala.

5. Añade la clave a GitHub:

    Ve a GitHub, en "Settings" > "SSH and GPG keys", y selecciona "New SSH key". Pega tu clave pública.

6. Prueba la conexión:

    Ejecuta: ```bash ssh -T git@github.com.``` Deberías ver un mensaje de éxito.

