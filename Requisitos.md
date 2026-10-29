| ID | Módulo / Característica | Descripción Funcional |
|---|---|---|
| RF01 | Gestión de Jugador | El sistema registrará al Jugador (nombre y saldo) y permitirá consultar sus fondos mediante getSaldo(). |
| RF02 | Sistema de Apuestas | El jugador podrá usar apostar(cantidad), lo cual verificará el saldo disponible, lo descontará y retornará un booleano confirmando la transacción. |
| RF03 | Giro de Rodillos | El sistema manejará una colección de Rodillos (interfaz Giratorio). Al ejecutar girar(), cada rodillo establecerá su simboloVisible. |
| RF04 | Valoración de Símbolos | Se definirán símbolos abstractos (SimboloNormal, SimboloComodin) con nombre y multiplicadorBase, calculando premios de forma polimórfica vía calcularPremio(apuesta). |
| RF05 | Control de Juego | La MaquinaTragamonedas orquestará el ciclo mediante jugar(apuesta), validará resultados con evaluarCombinacion() y pagará con recibirPremio(cantidad). |
| RF06 | Persistencia de Datos | El sistema permitirá almacenar y recuperar el estado actual de la partida usando los métodos guardarPartida() y cargarPartida(). |
