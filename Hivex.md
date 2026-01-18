Hivex is a web application managing deployment of containerized services.

# Container management
<img width="562" height="302" alt="hivex" src="https://github.com/user-attachments/assets/28a4846c-9008-45b1-9915-314c1933a875" />

The idea of the Hivex application is simple: simplify deployment of containers on a node (machine). Hivex defines an API based on which users can deploy containers on the node without direct access to the node -- they just need access to the API. User defines container parameters and reverse proxy settings, all is validated and if correct applied.

# Node management
<img width="522" height="492" alt="hivex_nodes" src="https://github.com/user-attachments/assets/bae8556e-99bb-415a-9207-49e77c8a41cf" />

Besides deploying containers, the application can form a hive system. The queen service is the main interface for users. Through it, users can pick any node (with worker bee) to deploy their container. The hive system is build on top of the Erlang platform. In more detail, worker bees connect to the queen as new nodes, allowing message exchange, connection monitoring and more. The only requirement of this connection is that all nodes reside in a LAN.