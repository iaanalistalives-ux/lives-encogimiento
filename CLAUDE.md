# CLAUDE.md — Sistema de Encogimiento

Las reglas generales están en el repo `lives-instrucciones` (CLAUDE.md). Aquí solo lo propio de esta herramienta.

## Qué hace
Registra el recorrido de cada prueba de encogimiento de Desarrollo (Planta Barranco): llega la tela de producción, la modelista libera, Corte corta, Costura cose y queda entregado. Pedido de José Palacios, aprobado por la señora Yvonne. Reemplaza al Google Sheet + Apps Script.

## Pantalla
Un solo archivo: `index.html` (GitHub Pages). Un solo enlace para todos: el menú lo decide el rol de la persona, que responde la base en la acción `inicio`. `?area=corte|costura|modelista` solo le sirve a quien tiene el sistema completo, para mirar la pantalla de un área.

| Rol | Qué ve y qué guarda |
|---|---|
| COMPLETO | Todo: Telas de producción, Ingresar encogimientos, Programa, Búsqueda (con Excel), Gráficos, Generar prueba |
| MODELISTA | Generar prueba de encogimiento (libera o manda a residual); Seguimiento y Búsqueda solo para ver |
| CORTE | Registrar corte; Programa solo para ver |
| COSTURA | Registrar costura; Programa solo para ver |
| VER (quien no está en la lista) | Programa y Búsqueda solo para ver |
| SUPERVISION (rcamogliano) | Ve todo, la base no le guarda nada |

Llegada de tela (desde el 11/11/2026): «Registrar llegada de tela» abre una ventana encima de Telas de producción (dos columnas en PC, pantalla completa en celular; ✕ Cerrar, Escape o toque en el fondo; con datos escritos pregunta «¿Salir sin guardar?»). «Lo último registrado» (20 telas más nuevas) va dentro de la ventana, plegado, y se abre solo tras grabar. Los campos de elegir usan una lista corta propia (hasta 12 opciones, se filtra al escribir), no el desplegable del navegador.

Fuera del portal (link sin `?usuario=`) sale el botón «Identificarme»: se escribe el usuario del portal.

## Base (Supabase, prefijo `encog_`)
- Puerta única: `encog_api(p_accion, p)`. Las funciones `encog_a_*` están cerradas a la web. Las tablas no se leen directo.
- Tablas: `encog_encogimientos`, `encog_telas`, `encog_movimientos`, `encog_prioridad`, `encog_costureras`, `encog_costura_personas`, `encog_cortadores`, `encog_modelistas`, `encog_estados`, `encog_parametros`, `encog_tokens`, `encog_accesos`, `encog_nuevos` (lo nuevo de Desarrollo por confirmar).
- Accesos (desde el 11/11/2026): `encog_accesos` (usuario de Sistemas → rol), `encog_rol`, `encog_puede`, `encog_puede_accion`. Cada guardado se valida por rol. Corte firma con su código de cortador (campo `usuario`) y manda además `quien` (usuario del portal), que es con lo que se revisa el permiso.
- Selección desde la base (desde el 11/11/2026): en Llegada de tela, Editar tela y Editar datos, cliente, grupo, código de tela, estilo, partida y color se ELIGEN de la lista (acción `getCatalogo`: `ops` + `partidas` + lo ya registrado); no se escriben. `encog_api` lo valida al guardar (`encog_valida_base`, `encog_en_base`). Al editar, lo que no se toca no se revisa. «Ingresar encogimientos» (pegar del Excel), decisión de Christian del 27/11/2026 (registro `Ds07`; reemplaza el bloqueo de la fase 5): Desarrollo trabaja antes que Producción, así que lo que no está en la base ENTRA como nuevo, con aviso. Servicio, cliente, grupo, estilo, código de tela, color y modelista nuevos se marcan en ámbar en REVISAR («Nuevo: …» o «… se parece a …») y se registran igual. Solo frena la fila que le falta cliente, estilo, color o la entrega de tela. La partida nueva entra sin aviso (en muestras casi nunca está en la base y era ruido; decisión de Christian, 27/11/2026). Una vez registrado, el valor ya sale en las listas para elegir.
  - Cliente nuevo: recibe código interno del diccionario (`CLI-`, `cod_obtener`), no entra a `cat_clientes`; por eso `encog_telas`, `encog_encogimientos` y `encog_prioridad` ya no tienen llave foránea a `cat_clientes`. Las funciones usan `encog_cli_cod` (catálogo, o el `CLI-` que ya tiene registros aquí) y `encog_cli_nombre`.
  - Modelista nueva: entra a `encog_modelistas` con `por_confirmar = true`; no tiene acceso para liberar hasta que Christian le dé el rol.
  - «Se parece a»: en códigos (grupo, estilo, código de tela) solo si cambia un guion, un espacio o una O por un cero (`encog_parecido_cod`); THY-1080 y THY-1081 no se parecen. En nombres (cliente, modelista, servicio) por letras cambiadas o nombre incompleto (`encog_parecido`).
  - Lista por confirmar: tabla `encog_nuevos` (qué entró, a qué se parece, con qué TEL, quién y cuándo) y función `encog_por_confirmar()`. Claude se la muestra a Christian con «actualiza» y «actualiza reportes»; si un cliente nuevo coincide con uno existente, se pasan sus registros a ese y el nombre queda como alias (`cod_cliente_alias`).
  - «Registrar llegada de tela» y «Corregir datos» siguen exigiendo elegir de la lista.
  - Respaldo para la marcha atrás: tabla `encog_respaldo_ds07` (versión anterior de las 8 funciones).
- Personas (fase 4 de Desarrollo, 27/11/2026): modelistas, costureras y cortadores salen de `encog_modelistas`, `encog_costureras` y `encog_cortadores`, que se llenan solas desde la maestra `des_personal` cuando Christian da un alta, cambia un nombre o desactiva a alguien en la pantalla Catálogos (pestaña «Personal de Desarrollo»). `encog_api` ya no acepta la acción `agregarcatalogo` (la función `encog_a_agregarcatalogo` se conserva sin uso). En «Corregir datos», el servicio solo acepta un valor ya registrado o vacío. Cortadores: 9714, A330 y A823.
- `encog_parametros.registro_libre`: `no`. Si se pone `si`, todos vuelven a poder guardar todo.
- Lee además `ops` y `partidas` (listas para elegir), `cat_clientes`, `nombres_sistemas` y `cod_cliente_alias`.

## Quién la usa
Armando Berrocal y José Palacios (completo), las modelistas, Robert Gutierrez (corte) y Lidia Candela (costura). Para dar o quitar un acceso (desde el 11/11/2026): Christian lo hace en el panel "Quién registra" (`lives-portal/admin.html`), con las cuatro opciones «Encogimiento · sistema completo / Modelista / Corte / Costura». El panel escribe en `encog_accesos`: un solo rol por persona (al dar uno se reemplaza el anterior); al apagar queda `activo = false` y la persona solo ve.

## Para Sistemas
`encog_accesos` + `encog_rol` + `encog_puede_accion` son la pieza que reemplazan con su seguridad. En SQL Server se exige usuario para abrir y leer.

Migración separada del WIP de Muestras (decisión de Christian, 30/11/2026): Encogimiento y el WIP van por separado al migrar, cada uno con su propio paquete para Sistemas; el WIP existe desde mucho antes. No se juntan ni se pone al WIP como origen de los datos de Encogimiento. Revisado ese día: en el portal de Sistemas, Desarrollo no tiene ninguna pantalla propia de Sistemas donde se vean estilos y grupos antes que Producción; por confirmar con José Palacios o Sistemas si existe en el sistema interno.

## Botones por persona (desde el 02/12/2026)
Bloque `lives-botones` (id `lsBotJs`) en `index.html`; cada pantalla declara sus botones en `window.LS_BOT`. Códigos `ECG-` en `registra_herramientas` (modo `boton`); quién los tiene, en `bot_permisos`; puerta `bot_api`. Se manejan en el Administrador de usuarios. Mientras `libre_hoy` sea verdadero solo anotan el uso, no bloquean. Es candado de pantalla: lo que guarda conserva además su permiso. Si se cambia el texto, id u `onclick` de un botón, revisar su selector.

## Menú con el formato del portal (desde el 03/12/2026)
Las tarjetas del menú copian el formato de las opciones del portal de Sistemas (color por posición, ícono, «Abrir» y círculo): bloque de solo aspecto `lsMenuCss` en `index.html` (reemplaza la franja amarilla del menú) y las piezas `lsmIco` y `lsmPie` dentro de cada tarjeta. No cambia textos, `onclick`, ids ni clases (los botones por persona siguen igual). Una tarjeta nueva lleva las dos piezas.

## Telas por revisar en el Excel de Búsqueda (desde el 03/12/2026, pedido de José Palacios)
Casilla «Incluir las telas por revisar» (`bqRevisar`, marcada por defecto): agrega al final de la hoja Encogimientos, en celeste, las telas `TEL_PORREVISAR` (acción `getTelas`). Respeta el buscador; con un status distinto de Todos no van. La que volvió por reproceso no se repite. Si no se pueden leer, no descarga y avisa. Solo afecta al Excel: no cambia tarjetas ni contadores. No sale en celular ni a quien no tiene el botón de Excel.
