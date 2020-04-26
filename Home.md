Welcome to the OpenDataMescoda wiki!


Tenim les següents crides:

* /vivendes
* /vivendes/show
* /vivendes/show/edit


# index

[Veure codi controllerAPI](https://github.com/mescoda97/OpenDataMescoda/blob/2520bac4415731b7fb8cd44612ce325e092f78db/app/Http/Controllers/controllerAPI.php#L16)

Al ser una crida GET, els paràmetres han d'anar a la URL. Si fos POST, anirien afegits en el cos de la request:

| Request |
| ------------- |
| GET /vivendes |

| Description |
| ------------- |
| Llista de les vivendes amb tota la seva informació |


Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text):

| Response : JSON |
| ------------- |
| GET /vivendes |

| Description |
| ------------- |
| Retorna tot el llistat de les vivendes amb la seva informació corresponent |


# show

Al ser una crida GET, els paràmetres han d'anar a la URL. Si fos POST, anirien afegits en el cos de la request:

| Request |
| ------------- |
| GET /vivendes/show/{id} |

| Param | Values | Description |
| ------------- | ------------- | ------------- |
| id  | integer  | ID del barri del que volem saber les seves dades |


Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text):

| Response : JSON |
| ------------- |
| GET /vivendes/show/{id} |

| Param | Values | Description |
| ------------- | ------------- | ------------- |
| status | "OK" / "ERROR"  | Estat intern de la consulta/acció |
| vivendes  | integer  | Llistat de vivendes d'un barri en concret |
| id  | integer  | ID del barri del que volem saber les seves dades |



# edit

| Request |
| ------------- |
| GET /vivendes/show/edit/{id} |

| Param | Values | Description |
| ------------- | ------------- | ------------- |
| id  | integer  | ID del barri del que volem saber les seves dades |



| Response : JSON |
| ------------- |
| GET /vivendes/show/edit/{id} |

| Param | Values | Description |
| ------------- | ------------- | ------------- |
| status | "OK" / "ERROR"  | Estat intern de la consulta/acció |
| vivendes  | integer  | Llistat de vivendes amb el preu del sòl per un barri i any concret |
| id  | integer  | ID del barri del que volem saber les seves dades |