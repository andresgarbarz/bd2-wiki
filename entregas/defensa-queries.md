# Consultas para la defensa

Orden para levantar el entorno y ejecutar `q01` a `q15` en la máquina propia. No está en el repositorio que se entrega.

Las consultas 1 a 12 solo leen. La 13, la 14 y la 15 modifican la base: van al final. Para volver a los resultados del informe, repetir la carga.

## 1. Abrir Docker Desktop

Dejarlo abierto. No hace falta apretar Play en un contenedor suelto.

## 2. Levantar los dos motores

Desde la raíz del repositorio del TPO:

```bash
cd /Users/andresgarbarz/Documents/Github/bd2-wiki/entregas/tpo-farmared/TPO_BD2_FarmaRed
docker compose up -d --wait
```

Eso arranca `farmared-mongo` y `farmared-neo4j`, y espera a que MongoDB quede como primario. El puerto 27017 tiene que estar libre.

## 3. Activar el entorno

El `python3` del sistema no tiene las dependencias. En la misma raíz:

```bash
source .venv/bin/activate
```

## 4. Cargar los datos

En la misma raíz:

```bash
python3 scripts/cargar.py
```

Borra las ocho colecciones y las vuelve a llenar. También reconstruye el grafo.

## 5. Consultas 1 a 12

Desde `src/`:

```bash
cd src

ver() {
  python3 -c "import json,sys; from importlib import import_module; m=import_module('consultas.'+sys.argv[1]); print(json.dumps(m.ejecutar(*sys.argv[2:]), indent=2, ensure_ascii=False, default=str))" "$@"
}

ver q01
ver q02
ver q03 C006
ver q04
ver q05
ver q06
ver q07
ver q08
ver q09
ver q10 S006
ver q11
ver q12
```

`ver` imprime el resultado como JSON indentado. Las fechas salen como texto. La 3 usa el cliente `C006`. La 10 usa la sucursal `S006`. La 2, la 3 y la 10 leen Neo4j. El resto lee MongoDB.

## 6. Consultas 13 a 15

Seguir en `src/`. Estas tres escriben.

```bash
python3 -c "import json; from consultas.q13 import ejecutar; print(json.dumps(ejecutar('alta', nombre='Ana', apellido='Prueba', dni='30111222', email='ana@x.com', telefono='1100000000', ciudad='CABA', provincia='Buenos Aires', obra_social='OSDE', nro_afiliado='99'), indent=2, ensure_ascii=False, default=str))"
python3 -c "import json; from consultas.q14 import ejecutar; print(json.dumps(ejecutar('C006', 'F001', [{'id_producto': 'PRD003', 'cantidad': 50}], 'Obra social', 'RC003'), indent=2, ensure_ascii=False, default=str))"
python3 -c "import json; from consultas.q15 import ejecutar; print(json.dumps(ejecutar('V011'), indent=2, ensure_ascii=False, default=str))"
```

Con la carga recién hecha, la 13 crea `C019`, la 14 crea `V027` y la 15 completa `V011`.

## 7. Volver al estado del informe

Desde la raíz del repositorio, con el entorno activado:

```bash
cd /Users/andresgarbarz/Documents/Github/bd2-wiki/entregas/tpo-farmared/TPO_BD2_FarmaRed
source .venv/bin/activate
python3 scripts/cargar.py
```
