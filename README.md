<img src="img/portada.webp" width="100%" alt="Leyva Fitness">

# Leyva Fitness

La página y el portal de un entrenador personal. Sus clientes ven su rutina, su dieta y su avance; el entrenador los atiende a todos desde un solo panel.

<a href="https://leyva.getkodiak.dev"><img src="img/b-probar.png" height="46" alt="Probarlo en vivo"></a> &nbsp; <a href="https://getkodiak.dev/proyectos/leyva"><img src="img/b-explicacion.png" height="46" alt="Ver pantalla por pantalla"></a>

<img src="img/en-uso.webp" width="100%" alt="Video corto de Leyva Fitness en uso">

## El problema

Cada cliente nuevo empezaba en un formulario de Google. El entrenador pasaba los datos a Excel y armaba las rutinas y las dietas una por una, cada una en su PDF.

## Lo que hicimos

El cuestionario vive en su página: al aceptar una solicitud, el cliente queda registrado con sus datos. La rutina y la dieta se arman en el panel, le llegan al cliente a su portal y el PDF sale solo.

## Pantalla por pantalla

### Para quien entrena

<table>
<tr>
<td valign="top" width="50%"><img src="img/rutina.webp" alt="Su rutina del día"><br><b>Su rutina del día</b><br>Cada ejercicio con sus series y el peso que levantó.</td>
<td valign="top" width="50%"><img src="img/dieta.webp" alt="Su dieta, plato por plato"><br><b>Su dieta, plato por plato</b><br>Qué comer, cuántos gramos y otra opción para cambiarle.</td>
</tr>
<tr>
<td valign="top" width="50%"><img src="img/avance.webp" alt="Su avance"><br><b>Su avance</b><br>Registra peso, medidas y fotos. Al avanzar sube de rango.</td>
<td width="50%"></td>
</tr>
</table>

### Para el entrenador

<table>
<tr>
<td valign="top" width="50%"><img src="img/panel.webp" alt="Todo su día en una pantalla"><br><b>Todo su día en una pantalla</b><br>Quién escribió, quién debe y a quién se le vence el plan.</td>
<td valign="top" width="50%"><img src="img/rutinas.webp" alt="Panel de rutinas"><br><b>Panel de rutinas</b><br>Arma el plan por días o parte de una plantilla.</td>
</tr>
<tr>
<td valign="top" width="50%"><img src="img/videos.webp" alt="Sus propios videos"><br><b>Sus propios videos</b><br>Sube uno por ejercicio y le sale a cada cliente.</td>
<td width="50%"></td>
</tr>
</table>

Los nombres y las cantidades de las imágenes son de ejemplo.

## Arquitectura "deny-all"

El navegador **no tiene acceso directo a la base de datos**. Todo pasa por Edge Functions que validan el rol antes de leer o escribir.

```mermaid
flowchart LR
    T["Entrenador"] --> EF["Edge Functions (Deno)"]
    C["Cliente"] --> EF
    EF -- "valida JWT y rol" --> DB[("PostgreSQL")]
    T -. "acceso directo bloqueado" .-> DB
    C -. "acceso directo bloqueado" .-> DB
    EF --> USDA["USDA FoodData API"]
    EF --> RS["Resend"]
```

## Tecnología

| Capa | Tecnología |
|---|---|
| Frontend | React, Vite, TypeScript |
| Backend | Supabase Edge Functions (Deno) |
| Datos | PostgreSQL (Supabase) |
| Integraciones | USDA FoodData Central API, Resend |
| Seguridad | JWT independientes por rol, bcrypt, deny-all |

## Código

El código es privado por acuerdo con el cliente. Puedo enseñarlo funcionando en una llamada.

<details>
<summary><b>In English</b></summary>

<br>

A personal trainer platform: a client portal for workouts, meals and progress, and one panel for the trainer. [Try it live](https://leyva.getkodiak.dev). The source code is private under client agreement.

</details>

---

Hecho por [Alfonso Méndez](https://github.com/meyern01) en [Kodiak](https://getkodiak.dev). ¿Quieres algo así para tu negocio? Escribe a [contacto@getkodiak.dev](mailto:contacto@getkodiak.dev).
