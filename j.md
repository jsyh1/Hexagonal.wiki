@startuml

skinparam classAttributeIconSize 0

package "domain.strategy" {

    class PuntoGeografico {
        - nombre : String
        - latitud : Double
        - longitud : Double
        + getNombre() : String
        + getLatitud() : Double
        + getLongitud() : Double
    }

    interface ConsumoStrategy {
        + execute(distanciaKm : double) : double
        + getNombre() : String
        + getFactor() : double
    }

    class AhorroStrategy {
        + execute(distanciaKm : double) : double
        + getNombre() : String
        + getFactor() : double
    }

    class NormalStrategy {
        + execute(distanciaKm : double) : double
        + getNombre() : String
        + getFactor() : double
    }

    class AltoRendimientoStrategy {
        + execute(distanciaKm : double) : double
        + getNombre() : String
        + getFactor() : double
    }

    AhorroStrategy ..|> ConsumoStrategy
    NormalStrategy ..|> ConsumoStrategy
    AltoRendimientoStrategy ..|> ConsumoStrategy
}

package "application.usecase" {

    class CalcularConsumoUseCase {
        - strategy : ConsumoStrategy
        + setStrategy(strategy : ConsumoStrategy) : void
        + calcularConsumo(distanciaKm : double) : double
    }
}

package "infrastructure.loader" {

    class JsonRutaLoader {
        - objectMapper : ObjectMapper
        + cargar(archivo : File) : List<PuntoGeografico>
        - leerPunto(nodo : JsonNode, campo : String) : PuntoGeografico
    }
}

package "infrastructure.util" {

    class HaversineUtil {
        - RADIO_TIERRA_KM : double
        + calcularDistanciaKm(origen : PuntoGeografico, destino : PuntoGeografico) : double
    }
}

package "infrastructure.ui" {

    class Controller {
        - estrategiaSeleccionada : ConsumoStrategy
        - calcularConsumoUseCase : CalcularConsumoUseCase
        - jsonRutaLoader : JsonRutaLoader
        - origenCargado : PuntoGeografico
        - destinoCargado : PuntoGeografico
        + cargarRutaJson() : void
        + seleccionarEstrategia() : void
        - crearEstrategia(nombre : String) : ConsumoStrategy
        - actualizarResultado() : void
    }
}

CalcularConsumoUseCase --> "1" ConsumoStrategy : estrategia activa

JsonRutaLoader ..> PuntoGeografico : crea y retorna
HaversineUtil ..> PuntoGeografico : recibe dos puntos

Controller ..> CalcularConsumoUseCase
Controller ..> JsonRutaLoader
Controller ..> HaversineUtil
Controller ..> AhorroStrategy : crea según selección
Controller ..> NormalStrategy : crea según selección
Controller ..> AltoRendimientoStrategy : crea según selección

@enduml