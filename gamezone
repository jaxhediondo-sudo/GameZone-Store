import sqlite3
from datetime import datetime

# Conexion con la base de datos
conexion = sqlite3.connect("gamezone.db")
cursor = conexion.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS ventas (
    fecha TEXT,
    empleado TEXT,
    producto TEXT,
    cantidad INTEGER,
    total REAL
)
""")

conexion.commit()

inventario = 0
productos_vendidos = 0
precio = 850
total_venta = 0
empleado_actual = ""

# Registro de empleados
personal = {
    2040: "Carlos Mendoza",
    2042: "Laura Torres",
    2044: "Diego Ramirez"
}


def acceso_sistema():
    global empleado_actual

    while True:
        print("\n===== GAMEZONE STORE =====")
        print("1. Iniciar sesion")
        print("2. Cerrar programa")

        opcion = input("Seleccione una opcion: ")

        if opcion == "1":
            while True:
                codigo = int(input("Ingrese su codigo de empleado: "))

                if codigo in personal:
                    empleado_actual = personal[codigo]
                    print("\nAcceso autorizado.")
                    print("Bienvenido:", empleado_actual)
                    return True
                else:
                    print("Codigo incorrecto. Intente nuevamente.")

        elif opcion == "2":
            print("Gracias por utilizar GameZone Store.")
            conexion.close()
            return False

        else:
            print("Opcion no valida.")


def registrar_inventario():
    global inventario

    print("\n===== RECEPCION DE PRODUCTOS =====")

    while True:
        entrada = int(input("Cantidad de productos recibidos: "))

        if entrada < 0:
            print("No se permiten cantidades negativas.")
        else:
            inventario += entrada
            break

    print("\nInventario actualizado correctamente.")
    print("Productos disponibles:", inventario)
    print("Valor del inventario: $", precio * inventario)


def panel_ventas():
    global inventario, productos_vendidos, total_venta

    while True:
        print("\n===== PANEL DE OPERACIONES =====")
        print("1. Registrar venta")
        print("2. Revisar inventario")
        print("3. Consultar productos vendidos")
        print("4. Salir")

        opcion = input("Elija una opcion: ")

        if opcion == "1":
            cantidad = int(input("Cantidad de productos vendidos: "))

            if cantidad <= 0:
                print("Ingrese una cantidad mayor a cero.")

            elif cantidad > inventario:
                print("Inventario insuficiente para completar la venta.")

            else:
                productos_vendidos += cantidad
                inventario -= cantidad

                total_venta = precio * cantidad

                print("\n¡Venta realizada con exito!")
                print("Productos vendidos:", cantidad)
                print("Importe de la venta: $", total_venta)

                fecha = datetime.now().strftime("%Y-%m-%d")

                cursor.execute("""
                    INSERT INTO ventas
                    (fecha, empleado, producto, cantidad, total)
                    VALUES (?, ?, ?, ?, ?)
                """, (
                    fecha,
                    empleado_actual,
                    "Control Gamer",
                    cantidad,
                    total_venta
                ))

                conexion.commit()

                print("Registro almacenado en la base de datos.")

        elif opcion == "2":
            print("\n===== INVENTARIO ACTUAL =====")
            print("Productos disponibles:", inventario)
            print("Valor del inventario: $", precio * inventario)

        elif opcion == "3":
            print("\n===== RESUMEN DE VENTAS =====")
            print("Total de productos vendidos:", productos_vendidos)

        elif opcion == "4":
            print("Cerrando sesion. ¡Hasta pronto!")
            conexion.close()
            break

        else:
            print("Opcion incorrecta. Seleccione otra.")


if acceso_sistema():
    registrar_inventario()
    panel_ventas()
