# Firewall: ya no dice "hecho" cuando no lo está

Al bloquear una IP tras demasiados intentos de acceso fallidos, el sistema avisaba de que el bloqueo se había aplicado aunque el cortafuegos no estuviera disponible o no tuviera permisos, y además llenaba el registro del servidor con mensajes de error.

Ahora la confirmación solo se da cuando la regla se ha añadido de verdad. Si el cortafuegos no responde, el sistema lo registra como no confirmado, el registro del servidor queda limpio y el inicio de sesión sigue bloqueando al intruso sin romperse. El desbloqueo sigue la misma lógica.

Se añadieron pruebas que simulan un cortafuegos ausente, fallido y correcto, sin tocar el cortafuegos real.
