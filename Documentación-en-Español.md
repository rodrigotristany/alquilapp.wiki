### ¿Una necesidad?
Consultar departamentos/casas/oficinas en alquiler sin despegarte de tu celular.

Después de vivir 11 años en una ciudad de más de un millón de habitantes, donde lo común era el pago con tarjeta de débito y si necesitabas cualquier info te la proveía Google, volví a mi ciudad natal de veinte mil habitantes. Volví al pagar con billetes. Volví a recorrer negocios para encontrar lo que necesitaba.

La primera aventura (y la que dió lugar a este proyecto) fue buscar una casa para alquilar. Google? No, Google no sabía que responderme, fueron las inmobiliarias las encargadas de darme respuesta. Y así empezó todo, visitas a casa, departamentos, no teníamos ni idea con qué nos íbamos a encontrar, no había fotos, nada... solo una dirección, un horario y sorpresa.

### Tecnologías y magia
¿Cómo lo voy a hacer? 
Espero que bien.

La primera versión a generar va a ser solamente para Android, a la espera de que Kotlin Multiplatform sea estable. En caso de demora, se creará la app de iOS con Flutter.

La idea es aplicar todo lo nuevo de Android Jetpack: MVVM, LiveData, Room, Navigation, App bundle, etc. y Corrutinas de Kotlin.

El backend va a ser un conjunto de funciones firebase realizando consultas a las base de datos firestore.

El office va a ser una app angular muy simple, alojada en el hosting de firebase.