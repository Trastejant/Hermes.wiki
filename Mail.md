## Configuración


    MAIL_SERVER : default ‘localhost’
    MAIL_PORT : default 25
    MAIL_USE_TLS : default False
    MAIL_USE_SSL : default False
    MAIL_DEBUG : default app.debug
    MAIL_USERNAME : default None
    MAIL_PASSWORD : default None
    MAIL_DEFAULT_SENDER : default None
    MAIL_MAX_EMAILS : default None
    MAIL_SUPPRESS_SEND : default app.testing
    MAIL_ASCII_ATTACHMENTS : default False


## Mandar un e-mail
```
{url_base}/senderMail/send
```

Petición:
```
{
	"destinatario":"email@prueba.com",
	"asunto":"PRUEBA",
	"mensaje":"HOLA"
}
```
Respuesta:
```
{
    "Status": true
}
```