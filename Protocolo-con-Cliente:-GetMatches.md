El cliente envía uri: /getmatches
El cliente envía como dato: {"email":"lucas@gmail.com"}

El server responde con un Json que contiene todos los matches (que no se enviaron aún) con sus datos (tal cual son recibidos de shared): 

{"matches": [{ "name" : "nombre",
               "alias": "alias",
               "photo_profile": "base64photo",
               ......
             },
             { "name" : "nombre",
               "alias": "alias",
               ......
             }]
}

PD: Si no hay matches para mandar, responder con:
{"matches": []
}

 