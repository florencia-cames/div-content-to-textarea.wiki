# contenido de un div a un textarea en submit
Como conseguir copiar codigo html dentro de un div y enviarlo en un submit como textarea 


'texarea' puede ser cambiado por el id ingresado para el textarea. Y el div esta indicado como id="htmlsource"


      jQuery('form').submit( function(e) {
        jQuery('textarea').val( jQuery('#htmlsource').html() );
      });


