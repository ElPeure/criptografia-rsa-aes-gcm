# Descifrado de transacciones capturadas: RSA-OAEP, Scrypt y AES-GCM

Laboratorio 4 del curso de Criptografía (UDP).

Se entrega una captura de red (`transacciones_cifradas.pcap`) con transacciones bancarias simuladas, y el objetivo es recuperarlas.

## Cómo funciona `descifrar_transacciones.py`

1. Lee el archivo pcap directamente, sin librerías de captura: recorre los encabezados IPv4 y TCP y extrae el payload de cada paquete.
2. Busca el paquete `RSA_PIN`, que trae un salt de 16 bytes y un PIN cifrado con RSA.
3. Descifra el PIN con la clave privada usando **RSA-OAEP con SHA-256**.
4. Deriva una clave **AES-256** a partir del PIN y el salt con **Scrypt** (n=2^14, r=8, p=1).
5. Descifra cada paquete `AESGCM` (nonce de 12 bytes + texto cifrado + tag) con **AES-GCM**, verificando la autenticación de cada uno. Si el tag no coincide, lo informa en vez de mostrar datos alterados.

En `resultados.txt` está la salida: el PIN recuperado y las 40 transacciones descifradas.

## Servidor SSH con algoritmos fijos

El `Dockerfile` y `sshd_config` levantan un servidor OpenSSH de prueba configurado para negociar solo ciertos algoritmos: intercambio de claves `curve25519-sha256`, cifrado `aes256-ctr`, MAC `hmac-sha2-256` y clave de host `ssh-ed25519`.

## Uso

```bash
pip install cryptography
python3 descifrar_transacciones.py transacciones_cifradas.pcap clave_privada.pem
```

Las claves `.pem` y la contraseña del contenedor son parte del material del laboratorio.
