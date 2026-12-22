# Banco

Aplicación bancaria en Java con arquitectura cliente-servidor. El servidor acepta conexiones por socket y atiende a cada cliente en un hilo; el cliente ofrece una interfaz gráfica Swing con pantallas de inicio de sesión, principal y transferencias. Los datos se persisten en una base de datos SQLite local mediante JDBC.

## Tecnologías

- Java (POO, sockets e hilos)
- Swing para la interfaz del cliente
- SQLite con JDBC para la persistencia

## Cómo ejecutarlo

Requisitos: un JDK instalado y el driver JDBC de SQLite en el classpath (el proyecto no incluye gestor de dependencias).

1. Compila el código fuente:

```bash
javac -d out $(find src -name "*.java")
```

2. Arranca primero el servidor, incluyendo el driver de SQLite en el classpath:

```bash
java -cp out:sqlite-jdbc.jar bancoservidor.ServidorBanco
```

3. En otra terminal, arranca el cliente:

```bash
java -cp out bancocliente.ClienteBanco
```

El servidor escucha en el puerto 5000 y el cliente se conecta a `localhost`. La base de datos SQLite se crea localmente al ejecutar el servidor; no se versiona en el repositorio.

## Estructura básica

```text
src/
├── bancocliente/    # ClienteBanco y pantallas Swing (login, principal, transferencias)
├── bancoservidor/   # ServidorBanco, manejador de clientes y persistencia SQLite
├── modelo/          # Entidades Usuario y Cuenta
└── util/            # Utilidades de seguridad
```

## Nota

Proyecto de aprendizaje desarrollado durante el ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM), orientado a practicar programación orientada a objetos, comunicación por sockets y acceso a datos con JDBC.











