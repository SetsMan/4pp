# 4pp
from flask import Flask, request
import requests
from datetime import datetime

app = Flask(__name__)

def obtener_info_geolocalizacion(ip):
    try:
        respuesta = requests.get(f"http://ip-api.com/json/{ip}")
        datos = respuesta.json()
        if datos["status"] == "success":
            return {
                "pais": datos.get("country", "N/A"),
                "region": datos.get("regionName", "N/A"),
                "ciudad": datos.get("city", "N/A"),
                "isp": datos.get("isp", "N/A"),
                "latitud": datos.get("lat", "N/A"),
                "longitud": datos.get("lon", "N/A"),
            }
    except:
        pass
    return {
        "pais": "N/A", "region": "N/A", "ciudad": "N/A", "isp": "N/A",
        "latitud": "N/A", "longitud": "N/A"
    }

@app.route('/')
def index():
    ip = request.remote_addr
    if ip == "127.0.0.1":  # IP local, para pruebas desde la misma máquina
        ip = requests.get("https://api.ipify.org").text

    geo = obtener_info_geolocalizacion(ip)

    now = datetime.utcnow().strftime('%Y-%m-%d %H:%M:%S UTC')

    # Guardar acceso
    with open("accesos_log.txt", "a") as archivo:
        archivo.write(f"{now} - IP: {ip}, {geo['pais']}, {geo['ciudad']}, {geo['latitud']}, {geo['longitud']}\n")

    return f"""
    <h3>Ubicación aproximada detectada por el servidor:</h3>
    <ul>
        <li>País: {geo['pais']}</li>
        <li>Región: {geo['region']}</li>
        <li>Ciudad: {geo['ciudad']}</li>
        <li>ISP: {geo['isp']}</li>
        <li>Latitud: {geo['latitud']}, Longitud: {geo['longitud']}</li>
    </ul>
    <p>Hora del acceso: {now}</p>
    """

if __name__ == '__main__':
    print("Iniciando servidor en http://0.0.0.0:5000")
    app.run(debug=True, host='0.0.0.0', port=5000)
