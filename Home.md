Welcome to the lego-wedo-java wiki!

This Wiki documents the use of the lego-wedo-java library. this library allows you to control you LEGO contraptions using a computer and the Java programming language.

# Documentation

We support USB LEGO WeDo hubs and Vengit Ltd. SBrick and SBrick Plus.

# Terminology

**System**: a type of hub, for example LEGO WeDo or Vengit SBrick. Each system typically supplies a hub with capabilities that are specific for that system.

**Hub**: The central connector for LEGO bricks. Each hub has a number of ports for LEGO Power Functions(?) (PF) connections. Some hubs also provide additional functionality that are not standard LEGO PF bricks. For example, the Vengit SBrick has an internal temperature sensor and a voltage sensor. Such extensions are modeled as bricks, to keep the code concise.

**Port**: A connection point on the hub, typically for a LEGO PF connector. Some functions of the hibs are modeled as specialised bricks on ports for simplicity.

**Brick**: Typically a LEGO PF brick. Alternatively a specialty function on one of the hubs, modeled as though it were a regular brick.
