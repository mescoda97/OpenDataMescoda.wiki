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
| Llista de tots el barris de Barcelona |


Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text):

| Response : JSON |
| ------------- |
| GET /vivendes |

| Description |
| ------------- |
| Retorna el llistat de tots el barris |


# show

Al ser una crida GET, els paràmetres han d'anar a la URL. Si fos POST, anirien afegits en el cos de la request:

| Request |
| ------------- |
| GET /vivendes/show|

| Description |
| ------------- |
| Totes les dades d'un barri en concret |


Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text):

| Response : JSON |
| ------------- |
| GET /vivendes/show|

| Description |
| ------------- |
| Retorna totes les dades d'un barri en concret |




# edit

| Request |
| ------------- |
| GET /vivendes/show/edit|

| Description |
| ------------- |
| Barri del que volem saber el preu del sòl i any |



| Response : JSON |
| ------------- |
| GET /vivendes/show/edit|

| Description |
| ------------- |
| Retorna un barri amb el seu preu del sòl i any corresponents |