El cliente envía uri: /getpossiblematches
El cliente envía como dato: 

{"email":"lucas@gmail.com",
 "count":"cantidad de possible matches"}

El server responde con un Json que contiene la cantidad de possible matches pedidos (que no se enviaron aún) o menos (en caso que no tenga esa cantidad), con sus datos (tal cual son recibidos de shared): 

{"possibleMatches": [{ "name" : "nombre",
                       "alias": "alias",
                       "photo_profile": "base64photo",
                       ......
                     },
                     { "name" : "nombre",
                       "alias": "alias",
                       ......
                     }]
}
