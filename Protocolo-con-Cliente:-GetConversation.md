El cliente envía uri: /getconversation
El cliente envía como dato: 

{ "emailSrc" : "lucas@gmail.com",
  "emailDst": "eze@gmail.com"}   (Los mensajes nuevos que Eze le mandó a Lucas).

El server responde con un Json que contiene todos los mensajes de la conversación: 

{"conversation":  { "email" : "eze@gmail.com",
                    "messages": [{ "sendFrom" : "email",
                                   "msg": "Hola que tal",
                                   "time": "12:58"},
                                 { "sendFrom" : "email", 
                                   "msg": "Pregunté! Hola que tal!!",
                                   "time": "12:59"}]
                  }
}
