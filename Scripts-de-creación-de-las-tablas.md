### direcciones

```
CREATE TABLE "direcciones" (
  "direccion_id" serial,
  "edificio_id" int,
  "edificio_direccion_principal" boolean,
  "cod_calle" int,
  "calle" character varying(128),
  "altura" int,
  "comuna" character varying(128),
  "barrio" character varying(128),
  "distrito_escolar" character varying(128),
  "comisaria" character varying(128),
  "area_hospitalaria" character varying(128),
  "region_sanitaria" character varying(128),
  "codigo_postal" int,
  "codigo_postal_ar" character varying(128),
  "x_gkba" numeric(20,10),
  "y_gkba" numeric(20,10),
  "x_wgs84" numeric(10,6),
  "y_wgs84" numeric(10,6),
  "geom" geometry
);
```

### usos

```
CREATE TABLE "usos" (
  "uso_id" serial,
  "descripcion" character varying(64),
  PRIMARY KEY ("uso_id")
);
```

### estados

```
CREATE TABLE "estados" (
  "estado_id" serial,
  "descripcion" character varying(64),
  PRIMARY KEY ("estado_id")
);
```

### predios

```
CREATE TABLE "predios" (
  "predio_id" serial,
  "nombre" character varying(64),
  PRIMARY KEY ("predio_id")
);
```

### edificios

```
CREATE TABLE "edificios" (
  "edificio_id" serial,
  "predio_id" int,
  "estado_id" int,
  "uso_id" int,
  "direccion_principal_id" int,
  "cui" int,
  "ultima_edicion_fecha" date,
  "ultima_edicion_usuario" int,
  "geom" geometry,
  PRIMARY KEY ("edificio_id")
);
```