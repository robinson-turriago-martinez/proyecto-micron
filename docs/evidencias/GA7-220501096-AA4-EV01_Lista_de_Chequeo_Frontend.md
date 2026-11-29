# Lista de chequeo — Desarrollo de componentes frontend

**Proyecto:** Micron · **Aprendiz:** Robinson Turriago · **Evidencia:** GA7-220501096-AA4-EV01 · **RAP:** 220501096-04

Primera pasada: 23/11/2026 (código antes del PR #38). Segunda pasada: 29/11/2026. Documento entregable: versión Word sobre la plantilla del SENA.

## 1. Componentes reutilizables

| N° | Cumple | Evidencia u observación |
|---|---|---|
| A-01 | 1.ª Sí / 2.ª Sí | src/components/ui (Boton, CampoTexto, Tabla, Modal, MapaPlaceholder, MarcaMicron) está separado de features/*/components. |
| A-02 | 1.ª No / 2.ª Sí | 1.ª: Modal se usaba solo en GestionUsuariosPage (hallazgo H-07). Hoy: Boton en 10 archivos, CampoTexto 5, Tabla 3, Modal 2, MapaPlaceholder 2, MarcaMicron 3. |
| A-03 | 1.ª Sí / 2.ª Sí | Las reglas (cédula y correo únicos, reporte cerrado inmutable) están en DatosContext y en los hooks; ui/ solo presenta. |
| A-04 | 1.ª Sí / 2.ª Sí | Tabla recibe columnas y filas; Modal recibe abierto y onCerrar. Ningún componente de ui/ usa useDatos. |
| A-05 | 1.ª Sí / 2.ª Sí | Cada componente de ui/ y layout/ hace una sola cosa: botón, campo, tabla, ventana, mapa o marca. |
| A-06 | 1.ª Sí / 2.ª Sí | Revisado archivo por archivo: Boton.jsx exporta Boton, LoginPage.jsx exporta LoginPage, etc. |
| A-07 | 1.ª Sí / 2.ª Sí | Ejemplos: anchoCompleto, mensajeVacio, onCerrar, onAlternarEstado. |
| A-08 | 1.ª No / 2.ª No | 1.ª: menú lateral repetido en 7 páginas y logo en 3 (H-06, corregido). 2.ª: el mapa estado → clase del badge se repite en InfoReporte, DashboardCiudadanoPage y ListaReportesPage (H-17). |

## 2. Separación de responsabilidades

| N° | Cumple | Evidencia u observación |
|---|---|---|
| B-01 | 1.ª No / 2.ª Sí | 1.ª: LoginPage y RegistroPage validaban dentro de la página (H-10). Hoy las páginas solo componen. |
| B-02 | 1.ª No / 2.ª Sí | Hooks: useLogin, useRegistro, useCrearReporte, useDetalleReporte, useUsuarios. |
| B-03 | N.A. | N.A.: aún no hay llamadas al servidor; el backend es la siguiente fase. Los datos vienen de DatosContext y pasarán a src/api/ (plan técnico 2.3). |
| B-04 | 1.ª Sí / 2.ª Sí | Los componentes de ui/ y features/*/components reciben los datos por props; solo los hooks leen el contexto. |
| B-05 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada (en la 1.ª se pasó por alto): 16 archivos usan style={{}} en línea, 16 veces solo en MapaMonitoreoPage (H-18). |
| B-06 | 1.ª No / 2.ª Sí | 1.ª: GestionUsuariosPage tenía 159 líneas (H-09). Hoy el archivo más largo es TablaUsuarios.jsx con 118. |
| B-07 | 1.ª No / 2.ª Sí | 1.ª: páginas en src/pages y rutas en App.jsx (H-03, H-04). Hoy coincide con el árbol del plan técnico v1.1, sección 2.3. |

## 3. Formularios y validaciones

| N° | Cumple | Evidencia u observación |
|---|---|---|
| C-01 | 1.ª No / 2.ª Sí | 1.ª: sin marca (H-08). Hoy CampoTexto con la prop obligatorio muestra * y agrega aria-required. |
| C-02 | 1.ª Sí / 2.ª Sí | CampoTexto enlaza label con htmlFor={id}. Los filtros de búsqueda usan aria-label y las casillas del mapa una label que las envuelve. |
| C-03 | 1.ª Sí / 2.ª Sí | Cada formulario valida en enviar() antes de guardar; noValidate evita la validación nativa del navegador. |
| C-04 | 1.ª Sí / 2.ª Sí | Cédula solo dígitos, correo con patrón, contraseña con longitud mínima, latitud -90 a 90, longitud -180 a 180, descripción con mínimo de caracteres. Pruebas en validarReporte.test.js y useRegistro.test.jsx. |
| C-05 | 1.ª Sí / 2.ª Sí | CampoTexto muestra el error debajo del campo con role=alert y aria-describedby. |
| C-06 | 1.ª No / 2.ª Sí | 1.ª: «Campo obligatorio», «Solo números» (H-13). Hoy, por ejemplo: «Escribe solo números, sin puntos ni espacios». |
| C-07 | 1.ª No / 2.ª No | El envío es síncrono (sin servidor) y el botón no tiene estado de envío (H-16). |
| C-08 | 1.ª Sí / 2.ª Sí | Tras el primer envío el formulario se cierra o se desmonta (modal, navegación o pantalla de confirmación). Un segundo registro con la misma cédula lo rechaza la regla de unicidad. |
| C-09 | 1.ª No / 2.ª No | 1.ª: el registro confirmaba con alert() (H-12, corregido). 2.ª: crear o editar usuario y cambiar el estado de un reporte no muestran mensaje de éxito (H-19). |
| C-10 | 1.ª Sí / 2.ª Sí | Pruebas «no registra una cédula existente y conserva lo escrito» y «cancelar la confirmación conserva el formulario». |
| C-11 | 1.ª No / 2.ª Sí | 1.ª: el registro no validaba cédula y correo únicos (H-11). Hoy: unicidad en registro y en usuarios, reporte cerrado inmutable y confirmación antes de cerrarlo. |

## 4. Navegación entre módulos

| N° | Cumple | Evidencia u observación |
|---|---|---|
| D-01 | 1.ª No / 2.ª Sí | 1.ª: rutas en App.jsx (H-03). Hoy en src/routes/AppRouter.jsx. |
| D-02 | 1.ª Sí / 2.ª Sí | Cada perfil de config/perfiles.js enlaza sus módulos. Observación: sin sesión real, el menú cambia de perfil al pasar, por ejemplo, de Reportes a Mapa; se resuelve con el login del backend. |
| D-03 | 1.ª Sí / 2.ª Sí | Sidebar usa NavLink con la clase active. |
| D-04 | 1.ª Sí / 2.ª Sí | Ruta * → NoEncontradaPage (MIC-14). |
| D-05 | 1.ª Sí / 2.ª Sí | Rutas declarativas; la raíz redirige con replace para no atrapar el botón atrás. Se confirma en el navegador durante el video. |
| D-06 | 1.ª Sí / 2.ª Sí | Todos los destinos de to= y navigate existen en AppRouter: /login, /registro, /error, /dashboard, /crear-reporte, /reportes, /mapa, /supervision, /usuarios. |
| D-07 | 1.ª Sí / 2.ª Sí | /reporte/:id con un id inexistente muestra «Reporte no encontrado» y un botón para volver. |
| D-08 | 1.ª No / 2.ª No | No hay aviso al salir con un formulario sin guardar (H-20). |

## 5. Gestión de estados

| N° | Cumple | Evidencia u observación |
|---|---|---|
| E-01 | 1.ª Sí / 2.ª Sí | useState local solo para formularios, filtros y apertura de modales. |
| E-02 | 1.ª Sí / 2.ª Sí | Usuarios, reportes y notificaciones viven en DatosContext. |
| E-03 | 1.ª Sí / 2.ª Sí | Las listas solo están en DatosContext; los hooks derivan los filtros sin copiarlas. |
| E-04 | 1.ª No / 2.ª No | Los datos son síncronos en memoria y no hay estado de carga (H-16). |
| E-05 | 1.ª No / 2.ª No | No hay estado de error de carga por la misma razón; ErrorPage existe solo como pantalla general (H-16). |
| E-06 | 1.ª Sí / 2.ª Sí | Tabla muestra mensajeVacio («No se encontraron reportes», «No se encontraron usuarios», «Aún no has creado reportes»); Notificaciones muestra «No tienes notificaciones». |
| E-07 | 1.ª Sí / 2.ª Sí | El formulario del modal de usuarios se reinicia al abrir (prueba en useUsuarios.test.jsx); el detalle se monta de nuevo al entrar por la ruta. |
| E-08 | 1.ª No / 2.ª Sí | 1.ª: avisos de React Router v7 (H-14). Hoy npm test no muestra avisos; se confirma en la consola del navegador durante el video. |

## 6. Datos de prueba

| N° | Cumple | Evidencia u observación |
|---|---|---|
| F-01 | 1.ª Sí / 2.ª Sí | src/data/datosPrueba.js. |
| F-02 | 1.ª Sí / 2.ª Sí | Nombres, cédulas, correos @micron.gov.co, direcciones como «Calle 45 con Cra 7» y tipos de residuo del dominio. |
| F-03 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: los datos no traen casos límite (todos los usuarios activos, descripciones largas); los casos límite solo están en las pruebas (H-21). |
| F-04 | 1.ª Sí / 2.ª Sí | El reporte #9 está Resuelto: intentar cambiarlo produce el error de la regla 1 (prueba en DatosContext.test.jsx). |
| F-05 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: 36 pruebas en 5 archivos cubren contexto, usuarios, reportes, detalle y autenticación, pero Mapa y Supervisión no tienen prueba (H-22). |
| F-06 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: los marcadores están dentro de MapaMonitoreoPage y las zonas dentro de DashboardSupervisionPage (H-23). |
| F-07 | 1.ª Sí / 2.ª Sí | Comentario en datosPrueba.js y plan técnico 2.3: DatosContext se reemplaza por src/api/ sin tocar las páginas. |

## 7. Cumplimiento del plan técnico

| N° | Cumple | Evidencia u observación |
|---|---|---|
| G-01 | 1.ª No / 2.ª Sí | Ver B-07 (H-04). |
| G-02 | 1.ª No / 2.ª Sí | 1.ª: hojas de estilo en PascalCase (H-05). Hoy componentes en PascalCase, páginas *Page.jsx, hooks use*.js y CSS en kebab-case. |
| G-03 | 1.ª No / 2.ª Sí | 1.ª: ESLint no estaba instalado (H-01). El 29/11/26: npm run lint sin errores y npm run format:check sin diferencias. |
| G-04 | 1.ª Sí / 2.ª Sí | Búsqueda de «console.» en src: 0 resultados. ESLint lo prohíbe con la regla no-console. |
| G-05 | 1.ª Sí / 2.ª Sí | No hay bloques comentados ni código desactivado en src. |
| G-06 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: ListaReportesPage tiene «// Filtro funcional (sin backend)» y «// Definición declarativa de columnas…», que repiten lo que dice el código (H-24). |
| G-07 | 1.ª Sí / 2.ª Sí | No hay claves ni URL en src; VITE_API_URL va en .env y solo se versiona .env.example. |
| G-08 | N.A. | N.A.: no hay marcas TODO ni FIXME en src (búsqueda con 0 resultados). |

## 8. Repositorio y control de versiones

| N° | Cumple | Evidencia u observación |
|---|---|---|
| H-01 | 1.ª Sí / 2.ª Sí | Ramas feature/MIC-NN-…, docs/MIC-NN-… y fix/MIC-15-…. |
| H-02 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: 29 de 35 commits cumplen «tipo(alcance): descripción (MIC-NN)». Sin ID de tarea: 4281fe1, 59f0598, 286bb2f, a459375 y 8c35d70; el revert b6fbb23 conserva el mensaje que genera git (H-25). |
| H-03 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: el commit 34cb87a (26 archivos) mezcla reorganización de carpetas, perfiles, marcas de obligatorio y extracción de componentes (H-26). |
| H-04 | 1.ª Sí / 2.ª Sí | git log --oneline se lee como una lista de cambios, cada uno con su tarea. |
| H-05 | 1.ª Sí / 2.ª Sí | git ls-files: 0 archivos de node_modules (excluido en .gitignore). |
| H-06 | 1.ª No / 2.ª Sí | 1.ª: no existía .env.example (H-02). Hoy existe frontend/.env.example y .env está en .gitignore. |
| H-07 | 1.ª Sí / 2.ª No | Nuevo en la 2.ª pasada: 10 de 12 PR usan la plantilla; el #22 (README) y el #35 (develop → main) no (H-27). |
| H-08 | 1.ª No / 2.ª No | Proyecto individual: el autor integró los 12 PR sin revisión de otra persona (H-15). |

## 9. Hallazgos y corrección

| N° | Cumple | Evidencia u observación |
|---|---|---|
| I-01 | 2.ª Sí | Cada «No» de las dos pasadas tiene su hallazgo en la sección 11. |
| I-02 | 2.ª Sí | Cada hallazgo indica acción correctiva, responsable (Robinson Turriago) y fecha. |
| I-03 | 2.ª Sí | H-01 a H-14 se verificaron de nuevo el 29/11/26: lint sin errores, 36 pruebas aprobadas y build correcto. |
| I-04 | 2.ª Sí | 1.ª pasada el 23/11/26, antes del PR #38; 2.ª pasada el 29/11/26. |
| I-05 | 2.ª Sí | H-15 a H-28 quedan en estado Abierto, con su acción y fecha. |
| I-06 | 2.ª Sí | Fechas en la sección 12.2; la firma del aprendiz se agrega al imprimir. |

## 10. Entregables de la evidencia

| N° | Cumple | Evidencia u observación |
|---|---|---|
| J-01 | 2.ª Sí | Carpeta frontend/ en https://github.com/robinson-turriago-martinez/proyecto-micron |
| J-02 | 2.ª Sí | Los 77 ítems están marcados. |
| J-03 | 2.ª Sí | 28 hallazgos, cada uno con estado Cerrado o Abierto. |
| J-04 | 2.ª No | Video pendiente de grabación (MIC-13) (H-28). |
| J-05 | 2.ª No | Depende del video (H-28). |
| J-06 | 2.ª No | El enlace del repositorio es público; falta el enlace del video (H-28). |

## 11. Registro de hallazgos

| ID | Ítem | Descripción | Acción correctiva | Fecha | Estado |
|---|---|---|---|---|---|
| H-01 | [G-03] | ESLint y Prettier estaban declarados en el plan técnico pero no instalados; no existía script de lint. | Instalar y configurar ESLint y Prettier, agregar scripts lint y format, corregir el error reportado (import sin uso en ListaReportesPage). MIC-16, PR #38. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-02 | [H-06] | No existía .env.example. | Crear frontend/.env.example con VITE_API_URL. MIC-16, PR #38. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-03 | [D-01] | Las rutas estaban en App.jsx; el plan define src/routes/AppRouter.jsx. | Mover las rutas a AppRouter.jsx. MIC-17, PR #39. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-04 | [B-07] [G-01] | Login, Registro, Mapa y Supervisión estaban en src/pages; layout y ui mezclados; config, data y context no figuraban en el plan. | Mover las páginas a features/, separar components/layout y actualizar el árbol en el plan v1.1. MIC-17, PR #39 y #40. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-05 | [G-02] | Hojas de estilo en PascalCase (Header.css, Modal.css…), contra la convención kebab-case. | Renombrar las hojas a kebab-case. MIC-17, PR #39. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-06 | [A-08] | Menú lateral y datos de cabecera repetidos en 7 páginas; logo y título repetidos en Login, Registro y Error. | Centralizar en config/perfiles.js y crear MarcaMicron. MIC-17 y MIC-18, PR #39 y #43. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-07 | [A-02] | El componente Modal se usaba en un solo lugar. | Reutilizar Modal para confirmar el cierre de un reporte. MIC-17, PR #39. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-08 | [C-01] | Los campos obligatorios no tenían marca visual. | Agregar la prop obligatorio a CampoTexto (asterisco y aria-required). MIC-17, PR #39. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-09 | [B-06] | GestionUsuariosPage tenía 159 líneas. | Extraer TablaUsuarios y UsuarioForm; en Detalle, InfoReporte y CambioEstadoForm. MIC-17, PR #39. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-10 | [B-01] [B-02] | Login y Registro tenían el estado y la validación dentro de la página. | Crear useLogin, useRegistro y validarAuth.js. MIC-18, PR #43. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-11 | [C-11] | El registro no aplicaba la regla de cédula y correo únicos. | Registrar por medio de DatosContext.crearUsuario y agregar la prueba de cédula duplicada. MIC-18, PR #43. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-12 | [C-09] | El registro confirmaba con alert(). | Mostrar una pantalla de confirmación con role=status. MIC-18, PR #43. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-13 | [C-06] | Mensajes como «Campo obligatorio» o «Solo números» no decían cómo corregir. | Reescribir los mensajes de autenticación y usuarios. MIC-18, PR #43. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-14 | [E-08] | La consola mostraba avisos de React Router v7 (future flags). | Activar v7_startTransition y v7_relativeSplatPath en BrowserRouter. MIC-17, PR #39. Responsable: Robinson Turriago. | 23/11 | Cerrado |
| H-15 | [H-08] | Ningún PR fue revisado por otra persona: el proyecto es individual. | El plan v1.1 (sección 5) define autorrevisión, verificación automática y revisión del instructor; pedir revisión a un compañero cuando sea posible. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-16 | [C-07] [E-04] [E-05] | No hay estado de envío, carga ni error porque los datos son síncronos en memoria. | Implementar los tres estados al conectar src/api/ con el backend (MIC-01b en adelante). Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-17 | [A-08] | El mapa estado → clase del badge se repite en 3 archivos. | Crear un componente EstadoBadge en features/reportes/components. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-18 | [B-05] | Estilos en línea en 16 archivos. | Pasar los estilos a hojas kebab-case, empezando por MapaMonitoreoPage. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-19 | [C-09] | Crear o editar usuario y cambiar el estado de un reporte no muestran mensaje de éxito. | Mostrar un mensaje con role=status tras guardar. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-20 | [D-08] | No se avisa al salir con un formulario sin guardar. | Migrar a createBrowserRouter para usar useBlocker en los formularios. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-21 | [F-03] | Los datos de prueba no traen casos límite. | Agregar un usuario inactivo y un reporte con descripción de longitud mínima. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-22 | [F-05] | Mapa y Supervisión no tienen prueba registrada. | Agregar pruebas de renderizado de ambos módulos. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-23 | [F-06] | Los marcadores y las zonas están dentro de MapaMonitoreoPage y DashboardSupervisionPage. | Moverlos a data/datosPrueba.js. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-24 | [G-06] | Dos comentarios de ListaReportesPage repiten lo que dice el código. | Eliminarlos o reemplazarlos por el porqué. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-25 | [H-02] | 5 commits sin ID de tarea (4281fe1, 59f0598, 286bb2f, a459375, 8c35d70). | No se reescribe el historial publicado; desde el PR #28 todos los commits llevan ID. Responsable: Robinson Turriago. | 29/11 | Abierto (aceptado) |
| H-26 | [H-03] | El commit 34cb87a mezcla varios cambios lógicos en 26 archivos. | En adelante, un commit por cambio lógico; no se reescribe el historial publicado. Responsable: Robinson Turriago. | 29/11 | Abierto (aceptado) |
| H-27 | [H-07] | Los PR #22 y #35 no usan la plantilla. | Usar la plantilla también en los PR de documentación y de integración a main. Responsable: Robinson Turriago. | 29/11 | Abierto |
| H-28 | [J-04] [J-05] [J-06] | El video de demostración aún no está grabado. | Grabar el video (MIC-13) mostrando los módulos y el manejo de errores; publicar el enlace con acceso abierto. Responsable: Robinson Turriago. | 29/11 | Abierto |

## 12. Resumen (segunda pasada)

Sí: 57 · No: 18 · N.A.: 2 · Total: 77

## Conclusión

Al verificar encontré que el código no cumplía varias reglas de mi propio plan técnico: no había lint instalado, la estructura de carpetas y las rutas no coincidían con el plan, había menús y bloques repetidos y el registro no aplicaba la regla de cédula y correo únicos. Corregí 14 hallazgos en los PR #38, #39, #40 y #43 y los verifiqué de nuevo con lint, 36 pruebas automáticas y el build. En la segunda pasada aparecieron hallazgos que se me pasaron en la primera, como datos de prueba dentro de páginas, estilos en línea y commits sin ID; quedan abiertos junto con los que dependen del backend, como los estados de carga y error. Aprendí que revisar con una lista concreta encuentra errores que no veo mientras escribo el código, y que debo verificar antes de dar algo por terminado.
