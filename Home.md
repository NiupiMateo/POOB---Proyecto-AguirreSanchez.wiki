Caso 1 – accordingASShouldNotMoveIfRobotDoesNotExist

Descripción:
Si se intenta mover un robot que no existe en el simulador, la operación no debe alterar la ganancia ni lanzar excepciones.

Código:

```java
@Test
public void accordingASShouldNotMoveIfRobotDoesNotExist() {
    SilkRoadSimulator sim = new SilkRoadSimulator(30);
    sim.addStore(1, 5, 10, "red");

    sim.moveRobotToBestStore(99);

    assertEquals("La ganancia debe seguir en 0 si el robot no existe", 0, sim.getProfit());
}
```

---

Caso 2 – accordingASShouldChooseFirstStoreWhenProfitIsEqual

Descripción:
Cuando dos tiendas generan la misma rentabilidad, el robot debe elegir la primera tienda registrada (la de menor id).

Código:

```java
@Test
public void accordingASShouldChooseFirstStoreWhenProfitIsEqual() {
    SilkRoadSimulator sim = new SilkRoadSimulator(30);
    sim.addRobot(1, 0, "blue");

    // Ambas con rentabilidad = 5
    sim.addStore(1, 5, 10, "red");
    sim.addStore(2, 10, 15, "green");

    sim.moveRobotToBestStore(1);

    String info = sim.getRouteInfo();
    assertTrue("Debe elegir la tienda 1 en caso de empate", info.contains("id=1"));
}
```

---

Caso 3 – accordingASShouldHandleMultipleLinesInMarathonInput

Descripción:
Si se ingresan múltiples líneas de entrada estilo maratón, el simulador debe registrar todas las tiendas correspondientes.

Código sugerido:

```java
@Test
public void accordingASShouldHandleMultipleLinesInMarathonInput() {
    SilkRoadSimulator sim = new SilkRoadSimulator(50);

    List<String> lines = Arrays.asList(
        "2 5 10 10 20", // dos tiendas
        "1 15 30"       // una tienda
    );
    sim.createFromMarathonInput(lines);

    String info = sim.getRouteInfo();

    assertTrue("Debe existir tienda con id=1", info.contains("id=1"));
    assertTrue("Debe existir tienda con id=2", info.contains("id=2"));
    assertTrue("Debe existir tienda con id=3", info.contains("id=3"));
}
```