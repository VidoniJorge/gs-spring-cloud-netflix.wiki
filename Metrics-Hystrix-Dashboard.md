# Dashboard

Enlaces utiles:
* [circuit-breaker-hystrix-dashboard](https://cloud.spring.io/spring-cloud-static/spring-cloud-netflix/2.2.2.RELEASE/reference/html/#circuit-breaker-hystrix-dashboard)

**Prerrequisitos:**
* Saber cómo crear un servicio con spring-cloud-netflix
* Saber cómo configurar [Hystrix](https://gitlab-art.globallogic.com.ar/service-integration/microservices/-/wikis/Patterns/Circuit-Breaker) en un servicio.
* Saber configurar la librería [Actuator](https://gitlab-art.globallogic.com.ar/service-integration/microservices/-/wikis/Spring/Metrics)
* Tener en funcionamiento un Servicio con Hystrix y Actuator configurados.

## Hystrix Dashboard

Es una librería que nos proporciona Spring para monitorear los circuitos de nuestros servicios.

## Dependencia de librerías
     
     Group: 'org.springframework.cloud' ; artifact: 'spring-cloud-starter-netflix-hystrix-dashboard'

#### Config Dashobort pero bien esctito

#### Config Hystrix-Dashobort
Esta configuración se tiene que realizar en nuestro archivo application.properties o application.yml.

_Habilitamos las métricas stream_

> management.endpoints.web.exposure.include = hystrix.stream

Con esto exponemos las Hystrix metrics Steam en el path /actuator/hystrix.stream

### Habilitar Hystrix-Dashobort

Para esto lo que tenemos que hacer es agregar la annotation @EnableHystrixDashboard en nuestra clase Application.

Ejemplo:

>     import org.springframework.boot.SpringApplication;
>     import org.springframework.boot.autoconfigure.SpringBootApplication;
>     import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;
>     import org.springframework.cloud.netflix.hystrix.dashboard.EnableHystrixDashboard;
>
>     @SpringBootApplication
>     @EnableCircuitBreaker
>     @EnableHystrixDashboard
>     public class HystrixApplication {
>
>          public static void main(String[] args) {
>               SpringApplication.run(HystrixApplication.class, args);
>          }
>
>     }

### Acceder a Hystrix-Dashboard

http://localhost:9091/actuator/hystrix.stream

http://localhost:9091/hystrix

Para acceder a Hystrix, lo que tenemos que hacer es acceder a la siguiente url [url del proyecto]/hystrix. Luego de entrar veremos la siguiente ventana.

![Hystrix_Dashboard](uploads/c44cc3d709207635dccc1c535b3abdf5/Hystrix_Dashboard.png)

Solo nos queda completar los datos que nos pide Hystrix y presionar el botón **Monitor Stream**.

Sí está todo bien, se nos cargara la siguiente ventana

![](https://raw.githubusercontent.com/spring-cloud/spring-cloud-netflix/master/docs/src/main/asciidoc/images/Hystrix.png)

