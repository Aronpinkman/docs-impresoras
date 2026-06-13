# Configuración de Software

Para enviar comandos de impresión directos (ESC/POS) a la impresora térmica, puedes utilizar diferentes lenguajes dependiendo de tu backend.

## Ejemplos de Conexión

=== "Python"

    ```python
    import socket

    def imprimir_ticket(ip_impresora, texto):
        try:
            s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            s.connect((ip_impresora, 9100))
            s.sendall(texto.encode('utf-8'))
            s.close()
            print("Ticket enviado con éxito")
        except Exception as e:
            print(f"Error de conexión: {e}")
    ```

=== "JavaScript (Node.js)"

    ```javascript
    const net = require('net');

    function imprimirTicket(ipImpresora, texto) {
        const client = new net.Socket();
        client.connect(9100, ipImpresora, () => {
            client.write(texto);
            client.destroy();
            console.log("Ticket enviado con éxito");
        });
    }
    ```