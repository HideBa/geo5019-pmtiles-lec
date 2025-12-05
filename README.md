# pmtiles-example
## Getting started
### Install tippecanoe
```bash
brew install tippecanoe
```

## Examples to IO


save to parquet
```
COPY(select * from  read_parquet('s3://overturemaps-us-west-2/release/2025-11-19.0/theme=divisions/type=division_area/*', hive_partitioning=1) where country= 'NL') TO 'nl.parquet';
```

save buildings to parquet
```
COPY(
      SELECT
        *
      FROM
        read_parquet('az://overturemapswestus2.blob.core.windows.net/release/2025-11-19.0/theme=buildings/type=building/*', filename=true, hive_partitioning=1)
      WHERE
        names.primary IS NOT NULL
        AND bbox.xmin BETWEEN -84.36 AND -82.42
        AND bbox.ymin BETWEEN 41.71 AND 43.33
      LIMIT 10000
    ) TO 'detroit_buildings.parquet';
```

write to tippecanoe
```
duckdb -c "
load spatial;
COPY (
    SELECT 'Feature' AS type,
  ST_AsGeoJSON(ST_GeomFromWKB(geometry)) AS geometry,
  json_object(
    'id',
    id,
    'version',
    version,
    'sources',
    sources,
    'Level',
    Level,
    'subtype',
    subtype,
    'class',
    class,
    'height',
    height,
    'names',
    names,
    'has_parts',
    has_parts,
    'is_underground',
    is_underground,
    'num_floors',
    num_floors,
    'num_floors_underground',
    num_floors_underground,
    'min_height',
    min_height,
    'min_floor',
    min_floor,
    'facade_color',
    facade_color,
    'facade_material',
    facade_material,
    'roof_material',
    roof_material,
    'roof_shape',
    roof_shape,
    'roof_direction',
    roof_direction,
    'roof_orientation',
    roof_orientation,
    'roof_color',
    roof_color,
    'roof_height',
    roof_height,
    'filename',
    filename,
    'theme',
    theme,
    'type',
    type
  ) AS properties
FROM read_parquet('./data/detroit_buildings.parquet')) TO STDOUT (FORMAT json);
" | tippecanoe -o ./data/detroit_buildings.pmtiles --force -l buildings -rg -rg --drop-densest-as-needed --extend-zooms-if-still-dropping --maximum-tile-bytes=2500000 --progress-interval=10 -z 18