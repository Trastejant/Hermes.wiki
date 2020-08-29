## Conseguir el token para enviar mensajes con SLACK

En la documentación de Slack viene todo muy bien documentado. Concretamente la parte de creación de Tokens la puedes encontrar [aquí](https://slack.com/intl/es-es/help/articles/215770388-Crear-y-volver-a-generar-tokens-de-API)

## Configurar el módulo

Si estás ejecutando Hermes desde un docker ve al fichero docker-compose.yml y en la definición de las variables de entorno (environment) añade:

SLACK_TOKEN: _tuToken_

:warning:  Sustituye _tuToken_ por el token que tengas para tu aplicación de SLACK ([Aquí](https://slack.com/intl/es-es/help/articles/215770388-Crear-y-volver-a-generar-tokens-de-API) te explican como conseguirlo) 

## endpoints

### Enviar un mensaje en texto plano: 

{url_base}/slack/send

**Petición:**

```
{
	"channel":"#aleatorio",
	"message":"HOLA"
}
```

**Respuesta:**
```
{
    "Status": true
}
```

***

### Enviar un mensaje con botones: 
```
{url_base}/slack/ask
```
**Petición:**
```
{
	"channel":"#aleatorio",
	"message":"Pregunta",
	"url_return_btn1":"https://www.tuOtraUrl.com",
	"url_return_btn2":"https://www.tuUrl.com"
        "ask1":"Texto del botón izq"
        "ask2":"Texto del botón dch"
        "task_id":"25" 	
}
```

* Channel: Canal en el que se mostrará el mensaje (Obligatorio)
* message: cuerpo del mensaje (Obligatorio)
* url_return_btn1: Dirección a la que se accederá si se pulsa el botón izquierdo (Obligatorio)
* url_return_btn2: Dirección a la que se accederá si se pulsa el botón derecho (Obligatorio)
* ask1: Texto que contendrá el botón izquierdo (Sí por defecto)
* ask2: Texto que contendrá el botón derecho (No por defecto)
* task_id: Parámetro para poder relacionar el mensaje con su significado (opcional)

**Caso de uso**

Supongamos que queremos mandar en un canal de Slack varios planes para este fin de semana 
* "¿os apetece cine?" 
* "¿Unas cañas en el bar?"
* "¿Una partida en la bolera?"

Mandaríamos tres mensajes de la siguiente forma: 

```
{
	"channel":"#aleatorio",
	"message":"¿os apetece cine",
	"url_return_btn1":"https://www.tuOtraUrl.com",
	"url_return_btn2":"https://www.tuUrl.com"
}
```


Pero ahora nos gustaría saber si la gente ha dicho que sí o que no. Una forma sería crear en nuestro servidor 2 urls, una a la que atacaremos cuando digan si y otra que atacaremos a cuando digan no. Vamos a suponer estas URL:

* https:www.midominio.com/si
* https:www.midominio.com/no

La implementación por detrás de estos endpoint escapa a esta explicación, pero lo lógico sería tener un contador de las veces que se ha accedido a cada una. 

Pero solo con esto no tenemos forma de saber que plan ha resultado vencedor, ya que las tres preguntas atacarán a los mismos endpoint. Una forma de solucionarlo sería crear tantos endpoint como preguntas hagamos, pero esto resulta poco practico ya que habríamos tardado menos en llamar a todos los miembros del canal que en el crear toda esta estructura. Una forma más elegante es usar el task_id. 

Asociemos cada pregunta a un task_id. Por ejemplo: 

* cine:   task_id = 1
* cañas:  task_id = 2
* bolera: task_id = 3

De esta forma sería fácil de implementar un sistema en el que se contasen las veces que se a ha atacado a cada endpoint y con que task_id se ha hecho. 

De esta forma, las peticiones quedarían de la siguiente forma: 
```
{
	"channel":"#aleatorio",
	"message":"¿os apetece cine?",
	"url_return_btn1":"https://www.tuOtraUrl.com/si",
	"url_return_btn2":"https://www.tuUrl.com/no"
        "ask1":"Sí"
        "ask2":"No"
        "task_id":"1" 	
}

{
	"channel":"#aleatorio",
	"message":"¿Unas cañas en el bar?",
	"url_return_btn1":"https://www.tuOtraUrl.com/si",
	"url_return_btn2":"https://www.tuUrl.com/no",
        "ask1":"Sí",
        "ask2":"No",
        "task_id":"2" 	
}

{
	"channel":"#aleatorio",
	"message":"¿Una partida en la bolera?",
	"url_return_btn1":"https://www.tuOtraUrl.com/si",
	"url_return_btn2":"https://www.tuUrl.com/no",
        "ask1":"Sí",
        "ask2":"No",
        "task_id":"3" 	
}
```
Y se vería así: 

![botones](https://github.com/Trastejant/Hermes/blob/master/doc.jpeg)


Cuando alguien pulse que quiere ir al cine atacará al endpoint https://www.tuOtraUrl.com/si/1
Si no quieren ir a la bolera será el https://www.tuUrl.com/no/3, etc...

