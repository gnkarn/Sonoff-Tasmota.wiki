se envia un comando periodico solicitando el estado
topic : cmnd/sonoff/status
el input que sea un nodo inject con intervalo

la recepcion del estado sera
un input mqtt con topic : stat/sonoff/#    , por ejemplo 

y se agrega otro nodo input para recibir el estado , luego de un comando de cambio ,
stat/sonoff/POWER

asi se puede implementar una funcion para activar el mensaje vocal de estado 

if (msg.payload=="ON") msg.payload="power ON";
if (msg.payload=="OFF") msg.payload="power off";
return msg;

y por otro lado una funcion , para la creacion de un grafico de tiempo

``````var newMsg = { payload: msg.payload.length };
if (msg.topic.includes("POWER")) {
        if (msg.payload=="OFF") {
        node.status({fill:"red",shape:"ring",text:msg.payload});
        newMsg.payload ="0";
    }
    else {
        node.status({fill:"green",shape:"ring",text:msg.payload});    
        newMsg.payload = "1";
        }

}
else    
if (msg.topic.includes("STATUS")) {
    if (msg.payload.includes('"Power":0')) {
        node.status({fill:"red",shape:"ring",text:msg.payload});
        newMsg.payload ="0";
    }
    else {
        node.status({fill:"green",shape:"ring",text:msg.payload});    
        newMsg.payload = "1";
        }
}
return newMsg;``````