# 01_Setup_Entorno

1. Instala Node y NPM
2. Inicializa un nuevo proyecto de node e instala jest
```bash
npm init -y
npm install --save-dev jest
```
3. Modifica `package.json` para que incluya este comando `test`:
```json
"scripts": {
  "test": "jest"
}
```
4. Crea un archivo `sumar.test.ts` y agrega este contenido
```typescript
test('prueba falsa', () => {
  expect(true).toBe(true);
});
```
5. Ejecuta la prueba con teste comando
```bash
npm test
```

## Entrega de Checkpoint 1 — 18 de diciembre de 2026

Este proyecto corresponde al Checkpoint 1 de Pruebas Unitarias y Funcionales de Software, actividad «Setup del entorno».

Se clonó el repositorio base indicado por la materia:
[joscor34/pruebas_unitarias_software_01_setup](https://github.com/joscor34/pruebas_unitarias_software_01_setup),
commit de origen `cbf0c6615c8b3c135de03695803230e41db330b3`.

Repositorio de entrega, creado como fork del anterior:
[FakerDroiid/pruebas_unitarias_software_01_setup](https://github.com/FakerDroiid/pruebas_unitarias_software_01_setup).

En la copia local, `origin` corresponde a este fork y `upstream` conserva el repositorio del docente.

### Archivos preparados

- `package.json`: proyecto Node con `scripts.test = "jest"` y Jest como dependencia de desarrollo.
- `package-lock.json`: versiones fijadas para reproducir la instalación.
- `sumar.test.ts`: contiene exactamente la prueba falsa solicitada por la actividad.
- `resultado_npm_test.txt`: salida real de la última ejecución local; es texto, no una captura de pantalla.

### Reproducir la comprobación

Desde esta carpeta:

```powershell
npm ci
npm test
```

Entorno comprobado: Node `v24.16.0`, npm `11.13.0`, dependencia directa Jest `30.4.2`.

El comando `npm test` terminó con código de salida `0`:

```text
Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
```

La prueba falsa verifica que Jest se instala, descubre el archivo y ejecuta una aserción. Todavía no prueba una función de suma, porque eso no se solicita en este checkpoint.

### Entrega completada en Hybridge

La publicación de este proyecto fue aprobada por Manuel. El fork, el commit y el push de los archivos del proyecto están completos. El registro `resultado_npm_test.txt` corresponde a la ejecución real usada como evidencia.

La actividad [«Checkpoint 1: Setup del entorno»](https://hub.hybridge.education/doc/checkpoint-1-nN2JF5DURp) quedó entregada con **10/10**. Hybridge mostró «Archivos enviados» el **18 de diciembre de 2026 a las 03:31 a.m.**, con estos dos archivos:

- `evidencia_npm_test.png`: informe visual elaborado a partir de la salida real registrada.
- `resultado_npm_test.txt`: registro textual original de la ejecución.

La consigna menciona una captura de terminal. La imagen entregada está identificada expresamente como **informe visual, no como captura literal de pantalla ni simulación de una terminal**; se adjuntó junto con el TXT para conservar la fuente verificable. La imagen se entregó en Hybridge y no forma parte de los archivos publicados en este repositorio.

### Nota de dependencias

Durante la preparación, npm reportó 18 alertas moderadas en dependencias de desarrollo transitivas. No hubo alertas altas ni críticas en la salida revisada. La prueba local pasa; esta comprobación no equivale a una auditoría de seguridad del proyecto. No se aplicaron actualizaciones forzadas.
