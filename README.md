# Seguridad y alta disponibilidad · evidencias de laboratorio

![ASIR · Copias de seguridad · Metadatos · Auditoría](docs/images/tecnologias.svg)

Quince memorias de prácticas permiten estudiar la exposición de información, la protección de accesos y la recuperación de datos. El índice propone una lectura defensiva de los resultados y evita reproducir datos sensibles del laboratorio.

## Guía de los documentos

| Documento | Qué conviene observar |
|:---|:---|
| [Información publicada](practica2metadatos-RafaelOsunaVentura.pdf) | Los metadatos sirven para revisar qué detalles del autor o del entorno acompañan a los documentos distribuidos. |
| [Acceso](GestorDeContrase%C3%B1as-RafaelOsunaVentura.pdf) | La memoria describe el gestor y su panel de seguridad. Para presentar el caso basta identificar qué control ofrece y cómo se comprobaría con una cuenta ficticia. |
| [Continuidad](CopiasdeSeguridad-RafaelOsunaVentura.pdf) | La práctica incluye la programación de tareas. Distinguir entre una tarea terminada y un archivo restaurable permite definir un criterio de aceptación. |
| [Contexto](CFGfinalTema1-RafaelOsunaVentura.pdf) | El material del tema y las demás memorias ayudan a clasificar evidencias de laboratorio por activo afectado, alcance y consecuencia. |

## Recorrido de lectura

```mermaid
flowchart LR
    A["Activo"] --> B["Exposición observada"]
    B --> C["Control preventivo"]
    C --> D["Comprobación de recuperación"]
```

## Cómo explorar la entrega

Abre las memorias localmente con un lector PDF. Para cada caso, registra el activo, el indicio observado y la medida que permitiría comprobar una mejora. Usa documentos ficticios para cualquier ensayo de recuperación.

### Caso de análisis

Para evaluar una copia, conserva un archivo de prueba, restaura la copia en una ubicación distinta y compara el contenido y los permisos. Registra el tiempo empleado y la fecha de la copia recuperada. Son criterios propuestos para una repetición.

## Ensayo independiente de restauración

Como complemento a las 91 páginas de memorias se hizo una prueba local con un CSV ficticio de una fila. El ejercicio permite separar tres preguntas sobre una copia de seguridad.

| Pregunta | Procedimiento | Resultado |
|:---|:---|:---|
| ¿Está íntegro el contenedor? | Se creó un ZIP con compresión DEFLATE y se comprobó el CRC. | Sin errores |
| ¿Se recupera la versión deseada? | Se cambió el CSV de trabajo y se extrajo la copia en otra carpeta. | El SHA-256 restaurado coincidió con el anterior al cambio. |
| ¿Se conserva el trabajo posterior? | Se comparó el fichero modificado con el restaurado. | Permanecieron distintos. |

Este ensayo comprueba contenido en un directorio temporal. Para evaluar el objetivo de punto de recuperación (RPO) habría que comparar la antigüedad de la última copia recuperable con la pérdida admisible. Para el objetivo de tiempo de recuperación (RTO) habría que cronometrar hasta la vuelta al servicio y verificar también permisos y acceso.

## Verificación y límites

Se revisaron quince memorias y se ensayó la recuperación de un CSV ficticio con ZIP, CRC y SHA-256 en un directorio temporal. La prueba es independiente de los sistemas originales.

**Próximo paso.** Revisar los identificadores antes de compartir copias y medir tiempos, antigüedad de las copias y permisos en un entorno representativo.

---

Rafael Osuna Ventura · [Licencia](LICENSE)
