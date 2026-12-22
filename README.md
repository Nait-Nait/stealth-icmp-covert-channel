# Canal encubierto sobre ICMP

Prueba de concepto en Python que oculta un mensaje cifrado dentro de paquetes ICMP (ping), un carácter por paquete, y luego lo recupera desde una captura de red. Sirve para entender cómo se puede exfiltrar información por un protocolo de uso común y qué rastros deja.

> Nota: proyecto con fines educativos. Ejecútalo solo en equipos y redes propias o con autorización.

## Cómo funciona

1. `caesar.py` cifra el texto con el cifrado César.
2. `stealth_icmp_send.py` envía cada carácter en un paquete ICMP *echo request*. La carga útil es de 56 bytes por defecto e incluye una marca de tiempo, el carácter y un relleno.
3. `recover_caesar.py` lee la captura, reconstruye el mensaje, prueba las 26 claves posibles y destaca en verde las que parecen español.

El cifrado César no ofrece seguridad real: aquí se usa solo con fines demostrativos.

## Requisitos

- Python 3
- Wireshark o tshark, para capturar el tráfico
- Permisos de administrador, para enviar los paquetes

```bash
pip install -r requirements.txt
```

## Uso

Prueba rápida con la captura incluida:

```bash
python3 recover_caesar.py caesar.pcapng
```

El mensaje aparece con la clave 9.

Proceso completo:

```bash
# 1. Cifrar el mensaje
python3 caesar.py --modo cifrar --clave 9 --texto "criptografia y seguridad en redes"

# 2. Iniciar la captura en Wireshark o tshark (interfaz lo) y enviar el mensaje
sudo python3 stealth_icmp_send.py --dst 127.0.0.1 --texto-cifrado "larycxpajorj h bnpdarmjm nw anmnb"

# 3. Detener la captura, guardarla y recuperar el mensaje
python3 recover_caesar.py captura.pcapng
```

## Contenido

| Archivo | Descripción |
|---|---|
| [`caesar.py`](caesar.py) | Cifrado y descifrado César |
| [`stealth_icmp_send.py`](stealth_icmp_send.py) | Envío del mensaje en paquetes ICMP |
| [`recover_caesar.py`](recover_caesar.py) | Recuperación del mensaje desde una captura |
| [`caesar.pcapng`](caesar.pcapng) | Captura de ejemplo, solo con tráfico ICMP local |

## Autor

Bastián Ortiz de Zárate Vergara
