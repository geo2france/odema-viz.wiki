## API WFS

### Paramètres
`SERVICE=WFS` : Web Features Service

`REQUEST=GetFeature`

`TYPENAMES=odema:ind_matrice_dev` : table à interroger

`OUTPUTFORMAT=application/json` : format en sortie (voir https://docs.geoserver.org/stable/en/user/services/wfs/outputformats.html )

`CQL_FILTER=monchamps%3Dmavaleur` : filtrer avec une expression proche de la clause WHERE du SQL (https://docs.geoserver.org/2.22.x/en/user/services/wfs/vendor.html#cql-filters). Ici on filtrera le plus souvent sur les champs `guid_indicateur` et `id_territoire`. Idéalement, l'expression est encodée (_URL encoding_).

`PROPERTYNAME=col1,col2` : pour ne récupérer que certaines propriétés (pour alléger le résultat).

`COUNT=10` pour limiter le nombre de résultats (peut être utiliser avec `sortBy`)

### Résutlats

Les résultats sont fournis en [GeoJSON](https://geojson.org/).

### Endpoints
