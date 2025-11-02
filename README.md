# Ball Roll — README

Descripción
-----------
Juego de ejemplo en Unity donde controlas una bola que recoge objetos, puede saltar y debe evitar enemigos que la persiguen. Proyecto creado a partir de la plantilla de Unity que incluye el _Input System_ y _TextMeshPro_.

Requisitos
---------
- Unity 2019.4 / 2020.x / 2021.x (la plantilla del proyecto que estés usando)
- Paquetes:
  - `Input System`
  - `TextMeshPro`
- Escena con NavMesh si usas `EnemyMovement` (requiere `NavMeshAgent`)

Instalación / Cómo ejecutar
---------------------------
1. Abre el proyecto en Unity.
2. Confirma que el paquete `Input System` está instalado. Si Unity solicita reiniciar para activar el nuevo sistema de entrada, acepta y reinicia el editor.
3. Abre la escena principal (ej. `SampleScene`) y pulsa __Play__.

Controles
--------
- Movimiento: eje del `Input System` asignado a `OnMove` (teclado / gamepad).
- Salto: `Space` (hay un fallback por teclado si no usas un asset `.inputactions`) o la acción `Jump` del asset `InputSystem_Actions` si la has configurado.
- Gamepad: botón sur si lo enlazas en el asset de Input.

Estructura principal del proyecto
-------------------------------
- `Assets/Scripts/PlayerController.cs` — movimiento del jugador, salto, recolectables y lógica de fin/derrota.
- `Assets/Scripts/EnemyMovement.cs` — enemigo que sigue al jugador usando `NavMeshAgent`.
- `Assets/Scripts/Rotator.cs` — rotación simple de objetos `PickUp`.
- `Assets/Scripts/CameraController.cs` — cámara que sigue al jugador.

Configuración importante
-----------------------
En el `GameObject` del jugador revisa en el Inspector:
- `speed` (float) — fuerza aplicada para movimiento.
- `jumpForce` (float) — impulso del salto.
- `groundCheckDistance` (float) y `groundLayers` (LayerMask) — para detectar el suelo correctamente.
- `Rigidbody` — `Use Gravity` activado y `Is Kinematic` desactivado.

Input System
------------
Si quieres usar el asset `InputSystem_Actions` generado por la plantilla:
1. Abre `InputSystem_Actions.inputactions`.
2. Crea/asegura la acción `Jump` (tipo Button) y bindings `Keyboard/space` y `Gamepad/buttonSouth`.
3. Selecciona el asset y, si no está generado, pulsa _Generate C# Class_ para obtener la clase wrapper.
4. En el jugador añade `PlayerInput` y asigna el asset en `Actions`. Pon __Behavior__ en __Send Messages__ (o __Invoke Unity Events__ y conecta `performed` a `OnJump`).

Consejos de ajuste
-----------------
- Si el salto se siente raro, incrementa o reduce `jumpForce`.
- Si no detecta el suelo: incrementa `groundCheckDistance` o ajusta `groundLayers`.
- Para saltos más consistentes el script resetea la componente vertical de `rb.velocity` antes del impulso.

Resolución de problemas
-----------------------
- Bola no se mueve: asegúrate de que `speed > 0` y que el `Rigidbody` no sea cinemático.
- No se reciben entradas: confirma que el `PlayerInput` usa el asset correcto o que el proyecto está usando el `Input System` en __Project Settings__ > __Player__.
- Enemigo no desaparece al ganar: verifica que el enemigo tiene la etiqueta `Enemy`.