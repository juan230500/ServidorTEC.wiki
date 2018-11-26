### Floyd-Warshall:

Este algoritmo es usado por grafos para determinar el camino mínimo entre grafos dirigidos ponderados. Compara todos los pares de nodos para encontrar el camino mínimo. La ventaja que representa es que obtiene el camino en una sola ejecución, lo que facilita verificar el camino en una sola ejecución. Independientemente de cuál sea la preferencia del usuario a la hora de viajar siempre se utilizará este algoritmo para definir la ruta a seguir. Se escogio hacer Floyd en vez de un dijsktra hacia el TEC ya que también hay que calcular mejores rutas hacia amigos en cualquier lado, en cambio Floyd se ejecuta una sola vez y se guarda en un xml para saber las mejores rutas y las distancias.

### Algoritmo del vecino más cercano:

Este algoritmo como dice su nombre es usado para verificar en un grafo cual vecino tiene un menor peso de ruta con respecto al nodo actual. En el proyecto este algoritmo es usado en la funcionalidad de viaje con amigos, para identificar cual amigo está mas cerca y así establecer la mejor ruta. Se escogió porque es mas simple ya que con la matriz de distancias que deja Floyd es fácil saber cual es el mejor candidato para recoger primero, claramente es un algoritmo voraz y por eso se agiliza la respuesta del servidor.
