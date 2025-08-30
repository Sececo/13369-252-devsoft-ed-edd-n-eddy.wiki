# Escenarios de Calidad – Proyecto FotoAlpes

## 1) Atributo de Calidad: **Disponibilidad**

| **Elemento**          | **Descripción** |
|------------------------|------------------|
| **Fuente del estímulo** | Cliente que usa la plataforma FotoAlpes. |
| **Estímulo**           | El cliente intenta acceder al sistema para subir fotos a su álbum personal. |
| **Entorno**            | El sistema está en producción y con tráfico normal. |
| **Artefacto**          | Servidor principal y base de datos de FotoAlpes. |
| **Respuesta**          | El sistema debe estar disponible y permitir el acceso sin interrupciones. |
| **Medida de respuesta**| La plataforma debe tener una **disponibilidad mínima del 99,5%** mensual, con un tiempo máximo de caída permitido de **3 horas al mes**. |

---

## 2) Atributo de Calidad: **Latencia**

| **Elemento**          | **Descripción** |
|------------------------|------------------|
| **Fuente del estímulo** | Usuario registrado en FotoAlpes. |
| **Estímulo**           | El usuario solicita ver una galería con 100 fotos de alta resolución. |
| **Entorno**            | Servidor en producción con **200 usuarios concurrentes**. |
| **Artefacto**          | Servidor de imágenes y CDN (Content Delivery Network). |
| **Respuesta**          | El sistema debe cargar la galería y mostrar las imágenes solicitadas. |
| **Medida de respuesta**| El **tiempo de carga** no debe superar **2 segundos** para mostrar la galería completa. |
