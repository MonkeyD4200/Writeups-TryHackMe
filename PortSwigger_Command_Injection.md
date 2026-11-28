# PortSwigger Web Security Academy: OS Command Injection

> **Autor:** MonkeyD4200
> **Herramientas:** Burp Suite (Proxy, HTTP history, Repeater), Firefox + FoxyProxy
> **Entorno:** Kali Linux (VirtualBox)
> **Laboratorios resueltos:** 2

---

## ¿Qué es OS Command Injection?

Es una vulnerabilidad que permite ejecutar comandos del sistema operativo en el servidor que aloja la aplicación. Ocurre cuando la app pasa input del usuario a una shell sin sanitizarlo.

**Metacaracteres útiles para encadenar comandos:**

| Carácter | Uso |
|----------|-----|
| `&` | Ejecuta ambos comandos |
| `&&` | Ejecuta el segundo si el primero tiene éxito |
| `\|` | Pasa la salida del primero al segundo |
| `\|\|` | Ejecuta el segundo si el primero falla |
| `;` | Separa comandos (Unix) |

---

## Lab 1: OS command injection, simple case

**Nivel:** Apprentice

### Descripción
La función de **comprobar stock** ejecuta un comando de shell con los parámetros `productId` y `storeId`, y devuelve la salida directamente en la respuesta. El objetivo es ejecutar `whoami` y obtener el nombre del usuario actual.

### Petición original
```http
POST /product/stock HTTP/2
Host: <ID-DEL-LAB>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

productId=1&storeId=1
```

### Payload
```
productId=1&storeId=1|whoami
```

### Pasos
1. Abrir un producto y pulsar **Check stock** con el proxy activo.
2. Localizar la petición `POST /product/stock` en **HTTP history** y enviarla a **Repeater**.
3. Modificar `storeId` agregando `|whoami`.
4. Enviar la petición.

### Resultado
La respuesta incluye el nombre del usuario que ejecuta la aplicación (por ejemplo `peter-XXXXXX`). Al ser un caso con salida visible, el resultado se ve directamente en la respuesta HTTP.

![captura](capturas/command-injection-lab1.png)

### Mitigación
- Evitar llamar a comandos del sistema desde la aplicación; usar APIs del lenguaje.
- Si es inevitable, usar listas de valores permitidos y pasar los argumentos sin shell (por ejemplo, listas de argumentos en vez de una cadena).
- Validar que el input sea solo numérico en este caso.

---

## Lab 2: Blind OS command injection with time delays

**Nivel:** Practitioner

### Descripción
La función de **feedback** ejecuta un comando de shell con los datos enviados, pero **no devuelve la salida** en la respuesta. Como no se ve el resultado, se confirma la inyección provocando un **retraso de tiempo**.

### Petición original
```http
POST /feedback/submit HTTP/2
Host: <ID-DEL-LAB>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

csrf=<TOKEN>&name=test&email=test@test.com&subject=test&message=test
```

### Payload (en el parámetro `email`)
```
email=x||ping+-c+10+127.0.0.1||
```

### Cómo funciona
- `x` es un valor que hace fallar el primer comando.
- `||` ejecuta el siguiente comando cuando el anterior falla.
- `ping -c 10 127.0.0.1` envía 10 paquetes a localhost y tarda unos **10 segundos**.
- El `||` final evita que el resto del comando original rompa la sintaxis.

### Pasos
1. Enviar el formulario de feedback con el proxy activo.
2. Mandar la petición `POST /feedback/submit` a **Repeater**.
3. Modificar el parámetro `email` con el payload.
4. Enviar y medir el tiempo de respuesta.

### Resultado
La respuesta tarda aproximadamente 10 segundos, lo que confirma que el comando se ejecutó en el servidor.

![captura](capturas/command-injection-lab2.png)

### Mitigación
- No construir comandos de shell con input del usuario.
- Usar bibliotecas nativas para enviar correos en lugar de invocar utilidades del sistema.
- Validar el formato del email con una lista de caracteres permitidos.

---

## Resumen

| # | Laboratorio | Tipo | Payload |
|---|-------------|------|---------|
| 1 | Simple case | Con salida visible | `storeId=1\|whoami` |
| 2 | Blind con retrasos | Ciega, basada en tiempo | `email=x\|\|ping+-c+10+127.0.0.1\|\|` |

## Aprendizajes

- Cuando la salida no se ve, se puede confirmar la inyección midiendo **tiempos de respuesta**.
- Probar varios separadores (`|`, `||`, `&`, `;`) porque el contexto del comando cambia cuál funciona.
- Burp Repeater permite iterar rápido sobre cada payload y comparar tiempos.

## Referencias

- [PortSwigger: OS Command Injection](https://portswigger.net/web-security/os-command-injection)
- [OWASP: Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
