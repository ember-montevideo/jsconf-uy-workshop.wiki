## Template de aplicación

1. Copiar el template a `app/templates/application.hbs`
1. Agregar una referencia a la hoja de estilos en `app/index.html`

```
curl https://s3-sa-east-1.amazonaws.com/ng-music/templates/ember-music.html -o app/templates/application.hbs

<link rel="stylesheet" href="http://ng-music.s3-sa-east-1.amazonaws.com/app.css">
```

### Resumen

* Describe la interfaz de usuario de la aplicación
* Utiliza el lenguaje de templates Handlebars
* `application.hbs` es la plantilla principal
