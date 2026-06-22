import sqlite3

def inicializar_bd():
    """Crea la base de datos de Red Global si no existe."""
    conexion = sqlite3.connect('red_global.db')
    cursor = conexion.cursor()
    
    # Tabla de Usuarios
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS usuarios (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            usuario TEXT UNIQUE NOT NULL,
            contrasena TEXT NOT NULL,
            estado TEXT DEFAULT 'activo' -- 'activo' o 'bloqueado'
        )
    ''')
    
    # Tabla de Juegos Disponibles
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS juegos (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nombre TEXT NOT NULL,
            peso TEXT NOT NULL
        )
    ''')
    conexion.commit()
    conexion.close()

# --- FUNCIONES DE ADMINISTRADOR (TU PANEL) ---

def registrar_usuario(usuario, contrasena):
    """Registra un nuevo usuario en Red Global."""
    try:
        conexion = sqlite3.connect('red_global.db')
        cursor = conexion.cursor()
        cursor.execute("INSERT INTO usuarios (usuario, contrasena) VALUES (?, ?)", (usuario, contrasena))
        conexion.commit()
        print(sel_print(f"🎉 Usuario '{usuario}' registrado con éxito en Red Global."))
    except sqlite3.IntegrityError:
        print(f"❌ El usuario '{usuario}' ya existe.")
    finally:
        conexion.close()

def cambiar_estado_usuario(usuario, nuevo_estado):
    """Bloquea o desbloquea a un usuario (nuevo_estado: 'bloqueado' o 'activo')."""
    conexion = sqlite3.connect('red_global.db')
    cursor = conexion.cursor()
    cursor.execute("UPDATE usuarios SET estado = ? WHERE usuario = ?", (nuevo_estado, usuario))
    conexion.commit()
    if cursor.rowcount > 0:
        print(f"🔒 Estado de '{usuario}' cambiado a: {nuevo_estado.upper()}.")
    else:
        print(f"❌ No se encontró al usuario '{usuario}'.")
    conexion.close()

def ver_usuarios():
    """Muestra la lista de todos los usuarios y su estado."""
    conexion = sqlite3.connect('red_global.db')
    cursor = conexion.cursor()
    cursor.execute("SELECT id, usuario, estado FROM usuarios")
    usuarios = cursor.fetchall()
    print("\n--- USUARIOS EN RED GLOBAL ---")
    for u in usuarios:
        print(f"ID: {u[0]} | Usuario: {u[1]} | Estado: {u[2].upper()}")
    print("------------------------------")
    conexion.close()

def sel_print(texto): return texto # Auxiliar

# Inicializar al ejecutar
if __name__ == "__main__":
    inicializar_bd()
