## Ariel Eduardo Borbon Izaguirre 252116

¿qué hace Ionic y qué hace Capacitor? ¿Por qué se necesitan los dos?
Ionic abarca solamente la UI, componentes y el comportamiento pero Capacitor es el que envuele la app de angular dentro del webView de android, y el que genera el proyecto android para compilar el APK, esto tambien mediante plugins


¿qué hace Preferences.set en el navegador y qué hace en Android?
en el navegador guarda clave-valor como texto(Aqui es la credencial) en android se pasa al SharedPreferences, que seria muy similar al localStorage de navegador, pero este es el que usa android para guardar datos localmente dentro de la app



¿en qué se diferencia de la app de React Native (Práctica 25)?
En react native lo que se hace es traducir los componentes como View a vistas del Sistema operativo real, usando JS como puente, pero aqui con angular ionic y capacitor, todo lo que es la UI sigue siendo HTML, css y JS dentro de un webView, solamente lo que es del telefono como la camara se llama con capacitor + plugins



¿qué hay en android/app/src/main/assets/public/ y de dónde salió?
aqui estan todos los archivos listos para la app angular, js, css y los recursos como el avatar o el icono, ademas de archivos generados por default por capacitor, estos archivos salieron de dist/credencial/browser, donde con npx cap sync android se copian hacia los assets de este proyecto android, para que se pasen despues al APK y se carguen en el webViews

¿por qué hay que correr npx cap sync después de cambiar el código?
porque cuando se cambia el codigo no se cambia nada de android, por lo que el src, ni dist ni el apk cambian, por eso despues de cada cambio se ocupa un build y cap sync para actualizar todo el proyecto android y crear el APK actualizado

