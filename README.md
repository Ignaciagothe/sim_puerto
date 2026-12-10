# Simulación Logística Puerto Panul

Repo con el motor de simulación y las interfaces (Streamlit) desarrolladas por **ELOGIS** para modelar el proceso de descarga de buques en Puerto Panul.

La lógica principal (en `clases_sim.py`) utiliza **SimPy** para representar el muelle, los camiones, la bodega y la llegada de buques. El módulo `sim_puerto.py` envuelve la simulación y calcula los KPI que se muestran en la interfaz. Todos los parámetros son configurables desde la aplicación.
(Programacion Orientada a Objetos codigo python)




ejecutar en entorno virtual con python 3.11

   ```bash
   streamlit run ui_puertov2.py
   ```
  
luego cargar los archivos históricos de **camiones** y **buques** en la app, y ajustar los parámetros en la barra lateral.click Ejecutar Simulación

### Formato de datos

- **Camiones** (CSV/Excel) debe incluir las columnas `año`, `turno`, `min_entre_camiones` y `capacidad`.
- **Buques** (CSV/Excel) debe contener `tiempo_descarga`, `tiempo_entre_arribos`, `tiempo_de_espera`, `total_detenciones`, `total_falta_equipos` y `tonelaje`. Las columnas opcionales `inicio_descarga` y `primera_espia` mejoran la precisión.

Para un ejemplo de datos consulte `demo_data.py`.


Al finalizar la simulación se muestran los principales indicadores de desempeño, tablas de buques atendidos, evolución de colas y, si corresponde, movimientos de bodega. Todos los resultados pueden descargarse desde la interfaz.


