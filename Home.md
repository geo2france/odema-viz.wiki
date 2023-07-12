## API WFS


### Endpoint
https://www.geo2france.fr/geoserver/odema/ows

### Paramètres
`SERVICE=WFS` : Web Features Service

`REQUEST=GetFeature`

`TYPENAMES=odema:ind_matrice_dev` : table à interroger

`OUTPUTFORMAT=application/json` : format en sortie (voir https://docs.geoserver.org/stable/en/user/services/wfs/outputformats.html )

`CQL_FILTER=monchamps%3Dmavaleur` : filtrer avec une expression proche de la clause WHERE du SQL (https://docs.geoserver.org/2.22.x/en/user/services/wfs/vendor.html#cql-filters). Ici on filtrera le plus souvent sur les champs `guid_indicateur` et `id_territoire`. Idéalement, l'expression est encodée (_URL encoding_).

`PROPERTYNAME=col1,col2` : pour ne récupérer que certaines propriétés (pour alléger le résultat, surtout utile si la géométrie n'est pas nécessaire).

`COUNT=10` pour limiter le nombre de résultats (peut être utiliser avec `sortBy`)

### Résutlats

Les résultats sont retournés en [GeoJSON](https://geojson.org/).

### Tables à utiliser

`odema:ind_matrice_dev` les valeurs d'indicateurs (à filtrer par _code_indicateur_, _territoire_ et _annee_)

`odema:epci` les périmètres (géométries) des territoires.

