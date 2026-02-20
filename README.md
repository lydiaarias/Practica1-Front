Instalación y ejecución: 
  1. npm install
  2. npm run dev

Breve explicación: 
  Cree los siguientes componentes: 
    - CharacterCard: en este componente he metido toda la información que quiero que salga en la API de los personajes. 
    - CharacterList: este componente se encarga de coger los datos del array y transformarlos para que aparezcan de manera visual. 
    - Loader: muestra el estado de carga. 
    - ErrorMessage: muestra un mensaje de error en caso de que este ocurra. 

  He utilizado axios dentro de useEffect para la carga inicial. 
  Cree el estado nextPage, para poder paginar, de tal manera que este estado almacena los datos de la siguiente URL. Al hacer click en "Siguiente Pagina", se cargan más personajes. Esto es gracias a la función fetchCharacters que hace que se muestren los nuevos personajes que existen dentro del array

  Uno de los problemas que encontré fue a la hora de hacer la paginación ya que no sabía muy bien como hacerla. Le pregunté a la IA y buqué en internet y gracias a esto conseguí implementarla en mi codigo. Investigando, me di cuenta que la SWAPI ya trae un array de 10 elementos. Por los que son los que se mostrarían en cada una de las páginas, por lo que yo no tenddría que definir el tamaño, cosa que facilitaba el trabajo. Me vi un par de videos y me di cuenta que tenia que usar .response, esto se lo pregunte a la IA y la conversación fue la siguiente: 

    Es una propiedad del objeto que devuelve la librería que estás usando para hacer peticiones (seguramente Axios o tu configuración en api.ts).

    Aquí te explico exactamente para qué sirve y qué contiene:

    1. El "Paquete" vs. El "Contenido"
    Cuando haces una petición a la API de Star Wars, el servidor no te envía solo la lista de personajes. Te envía un "paquete" completo llamado Response (Respuesta).

    Imagina que pides una pizza:

    La Respuesta (response): Es la caja, que tiene una etiqueta con la dirección, la hora de entrega y si el pago fue aceptado.

    La Data (response.data): Es la pizza que está adentro. Es lo que realmente quieres comer.

    2. ¿Qué hay dentro de response?
    Cuando haces esto en tu App.tsx:

    TypeScript
    const response = await api.get<ApiResponse>(url);
    El objeto response contiene varias cosas importantes que Axios maneja por ti:

    response.status: Un número (ej: 200 si todo va bien, 404 si no existe).

    response.headers: Información técnica (tipo de servidor, fecha).

    response.data: Aquí es donde vive el JSON de SWAPI.

    3. ¿Por qué en tu código pones response.data.results?
    Porque la API de Star Wars no te da los personajes directamente en la raíz. El JSON que llega dentro de .data tiene esta estructura:

    JSON
    {
      "count": 82,
      "next": "https://swapi.dev/api/people/?page=2",
      "previous": null,
      "results": [  <-- AQUÍ ESTÁN LOS PERSONAJES
        { "name": "Luke Skywalker", ... },
        { "name": "C-3PO", ... }
      ]
    }
    Por eso, para acceder a la lista, tienes que navegar por el objeto:

    Entras a la respuesta: response

    Entras al contenido: .data

    Entras a la lista de personajes: .results

    4. Diferencia con fetch nativo
    Si no usaras Axios y usaras el fetch que viene en el navegador, no tendrías un .data. Tendrías que hacer un paso extra:

    TypeScript
    const res = await fetch(url);
    const data = await res.json(); // Axios hace este paso automáticamente y lo guarda en .data
    En resumen: .response (o la variable donde guardas el resultado de la petición) es el objeto que contiene toda la información que el servidor te ha devuelto, tanto los datos solicitados como los códigos de estado del protocolo HTTP.
  
  Despues le pedí un ejemplo práctico y fue la siguiente conversación: 
    Aquí tienes un ejemplo de cómo se usa response cuando trabajas con Axios (la librería más común) para obtener una lista de tareas:Ejemplo: Consumiendo una API de tareas (To-Dos)TypeScriptimport axios from 'axios';

  // 1. Hacemos la petición
  const getTodos = async () => {
    try {
      // Guardamos todo el "paquete" que devuelve el servidor en la variable 'response'
      const response = await axios.get('https://jsonplaceholder.typicode.com/todos');

      // --- USOS PRÁCTICOS DE 'response' ---

      // A. ¿Vino la data vacía? 
      // Usamos response.data que es donde está el contenido real
      if (response.data.length === 0) {
        console.log("No hay tareas pendientes");
      }

      // B. ¿Fue la petición exitosa?
      // El status 200 significa "OK"
      if (response.status === 200) {
        console.log("Conexión establecida con éxito");
      }

      // C. ¿Qué tipo de archivo nos enviaron?
      // Los headers nos dan metadatos de la respuesta
      console.log("El servidor nos envió un: " + response.headers['content-type']);

      // D. Usar los datos
      return response.data;

    } catch (error) {
      // Si la respuesta falla (ej. error 404), Axios guarda la respuesta del error aquí
      console.error("El servidor respondió con error: " + error.response.status);
    }
  };

