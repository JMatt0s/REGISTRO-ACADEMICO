import random

# ---------------------------------------------------------
# Listas globales
# ---------------------------------------------------------
codigos = []
nombres = []
edades = []
generos = []
cod_facultades = []
semestres = []

# Datos de apoyo para generar aleatoriedad
NOMBRES_BASE = [
    "Juan", "María", "Carlos", "Ana", "Luis", "Sofía", "Pedro", "Laura",
    "Diego", "Valentina", "Andrés", "Camila", "Jorge", "Isabella", "Miguel",
    "Daniela", "Sergio", "Paula", "Fernando", "Lucía"
]

FACULTADES = ["ING", "MED", "DER", "ADM", "EDU"]  # 5 facultades


def llenar_listas():
    """Opción 1: Llena las listas de forma aleatoria."""
    codigos.clear()
    nombres.clear()
    edades.clear()
    generos.clear()
    cod_facultades.clear()
    semestres.clear()

    try:
        cantidad = int(input("¿Cuántos registros deseas generar?: "))
    except ValueError:
        print("Debes ingresar un número entero.")
        return

    codigos_usados = set()

    for _ in range(cantidad):
        # Código único de 4 dígitos (1000-9999)
        while True:
            codigo = random.randint(1000, 9999)
            if codigo not in codigos_usados:
                codigos_usados.add(codigo)
                break

        nombre = random.choice(NOMBRES_BASE)
        edad = random.randint(12, 75)
        genero = random.choice(["M", "F"])
        facultad = random.choice(FACULTADES)
        semestre = random.randint(1, 10)  # cambia a (1, 8) si lo necesitas

        codigos.append(codigo)
        nombres.append(nombre)
        edades.append(edad)
        generos.append(genero)
        cod_facultades.append(facultad)
        semestres.append(semestre)

    print(f"\nSe generaron {cantidad} registros aleatorios correctamente.\n")


def mostrar_todos():
    """Opción 2: Muestra todos los registros."""
    if not codigos:
        print("\nNo hay datos cargados. Usa la opción 1 primero.\n")
        return

    print("\n{:<8}{:<12}{:<8}{:<8}{:<12}{:<10}".format(
        "Código", "Nombre", "Edad", "Género", "Facultad", "Semestre"))
    print("-" * 58)
    for i in range(len(codigos)):
        print("{:<8}{:<12}{:<8}{:<8}{:<12}{:<10}".format(
            codigos[i], nombres[i], edades[i], generos[i],
            cod_facultades[i], semestres[i]))
    print()


def buscar_por_codigo():
    """Opción 3: Busca un estudiante por código."""
    if not codigos:
        print("\nNo hay datos cargados. Usa la opción 1 primero.\n")
        return

    try:
        codigo_buscado = int(input("Ingresa el código a buscar: "))
    except ValueError:
        print("Código inválido.")
        return

    if codigo_buscado in codigos:
        i = codigos.index(codigo_buscado)
        print(f"\nCódigo: {codigos[i]}")
        print(f"Nombre: {nombres[i]}")
        print(f"Edad: {edades[i]}")
        print(f"Género: {generos[i]}")
        print(f"Facultad: {cod_facultades[i]}")
        print(f"Semestre: {semestres[i]}\n")
    else:
        print("\nNo se encontró un estudiante con ese código.\n")


def promedio_edad():
    """Opción 4: Calcula el promedio de edad."""
    if not edades:
        print("\nNo hay datos cargados. Usa la opción 1 primero.\n")
        return

    promedio = sum(edades) / len(edades)
    print(f"\nPromedio de edad: {promedio:.2f} años\n")


def contar_por_genero():
    """Opción 5: Cuenta estudiantes por género."""
    if not generos:
        print("\nNo hay datos cargados. Usa la opción 1 primero.\n")
        return

    total_m = generos.count("M")
    total_f = generos.count("F")
    print(f"\nHombres: {total_m}")
    print(f"Mujeres: {total_f}\n")


def contar_por_facultad():
    """Opción 6: Cuenta estudiantes por facultad."""
    if not cod_facultades:
        print("\nNo hay datos cargados. Usa la opción 1 primero.\n")
        return

    print()
    for fac in FACULTADES:
        cantidad = cod_facultades.count(fac)
        print(f"{fac}: {cantidad} estudiante(s)")
    print()


def mayor_menor_edad():
    """Opción 7: Muestra el estudiante de mayor y menor edad."""
    if not edades:
        print("\nNo hay datos cargados. Usa la opción 1 primero.\n")
        return

    i_max = edades.index(max(edades))
    i_min = edades.index(min(edades))

    print(f"\nMayor edad: {nombres[i_max]} ({edades[i_max]} años) - Código {codigos[i_max]}")
    print(f"Menor edad: {nombres[i_min]} ({edades[i_min]} años) - Código {codigos[i_min]}\n")


def mostrar_menu():
    print("=" * 40)
    print("      SISTEMA DE GESTIÓN DE ESTUDIANTES")
    print("=" * 40)
    print("1. Llenar listas de forma aleatoria")
    print("2. Mostrar todos los registros")
    print("3. Buscar estudiante por código")
    print("4. Calcular promedio de edad")
    print("5. Contar estudiantes por género")
    print("6. Contar estudiantes por facultad")
    print("7. Mostrar estudiante de mayor y menor edad")
    print("8. Salir")
    print("=" * 40)


def main():
    while True:
        mostrar_menu()
        opcion = input("Selecciona una opción (1-8): ").strip()

        match opcion:
            case "1":
                llenar_listas()
            case "2":
                mostrar_todos()
            case "3":
                buscar_por_codigo()
            case "4":
                promedio_edad()
            case "5":
                contar_por_genero()
            case "6":
                contar_por_facultad()
            case "7":
                mayor_menor_edad()
            case "8":
                print("\n¡Hasta luego!")
                break
            case _:
                print("\nOpción inválida. Intenta de nuevo.\n")


if __name__ == "__main__":
    main()
