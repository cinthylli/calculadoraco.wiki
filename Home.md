exports.handler = async (event) => {
    console.log(event);
    let lambda_response = {     
   "sessionAttributes": {
      "carro":  event.currentIntent.slots.carro,
      "moto":  event.currentIntent.slots.moto,
      "bici":  event.currentIntent.slots.bici,
      "mediomasivo":  event.currentIntent.slots.mediomasivo,
      "tcarro":  event.currentIntent.slots.tcarro,
      "qavion":  event.currentIntent.slots.qavion,
      "qavioninternacional":  event.currentIntent.slots.qavioninternacional,
      "carne":  event.currentIntent.slots.carne,
      "snack":  event.currentIntent.slots.snack,
      "importados":  event.currentIntent.slots.importados,
      "pnomales":  event.currentIntent.slots.galonesgasolina,
      "personas":  event.currentIntent.slots.galonesgasolina,
      "prodAhorro":  event.currentIntent.slots.galonesgasolina
    },   
    "dialogAction": {     
        "type": "Close",
        "fulfillmentState": "Fulfilled",
        "message": {       
           "contentType": "PlainText",
           "content": "Gracias por compartir con nosotros tus habitos. De acuerdo al analisis en total has generado cerca de "
           
           + (event.currentIntent.slots.carro * 521 
           + event.currentIntent.slots.carne * 3000  
           + event.currentIntent.slots.qavion * 500  
           + event.currentIntent.slots.qavioninternacional * 1500  )
+
           "kgs de CO2 al año. Si deseas recibir recomendaciones sobre alternativas sostenibles para disminuir tu impacto ambiental y el de tu empresa, por favor escribe la frase: Tips Empresariales"
           
        },    
     } 
    }
    return lambda_response;
};