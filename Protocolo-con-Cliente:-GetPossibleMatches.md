El cliente envía uri: /getpossiblematches
El cliente envía como dato: 

{"email":"lucas@gmail.com",
 "count":"cantidad de possible matches"}

El server responde con un Json que contiene todos los possible matches (que no se enviaron aún) con sus datos (tal cual son recibidos de shared): 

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
