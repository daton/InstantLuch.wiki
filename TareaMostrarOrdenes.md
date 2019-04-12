## El siguiente código es para la tarea de mostrar órdenes

```
import android.content.Context
import android.os.AsyncTask
import android.widget.TextView
import android.widget.Toast
import com.fasterxml.jackson.core.type.TypeReference
import com.fasterxml.jackson.databind.ObjectMapper
import org.springframework.http.*
import org.springframework.http.converter.json.MappingJackson2HttpMessageConverter
import org.springframework.web.client.RestTemplate
import java.util.*
import java.util.Collections.singletonList
import kotlin.collections.ArrayList


class TareaMostrarOrdenes(private var ctx: Context?,
                    private var activity: MapsActivity?)
    : AsyncTask<Void,Void,Void>() {

var respuesta="Nada"


    override fun onPostExecute(result: Void?) {

        //Invocamos nuestra vistaa del MainActivity
        //  activity?.findViewById<TextView>(R.id.txtActual)?.text=estacion?.temp_c
        Toast.makeText(ctx, "SE cargo con tama "+Constantes.usuarios?.size, Toast.LENGTH_LONG).show()


    }

    override fun onPreExecute() {
        super.onPreExecute()


    }

    override fun doInBackground(vararg p0: Void?): Void? {
        try {
            var url = "https://daton1903.herokuapp.com/api/usuario";


            val restTemplate = RestTemplate()
            restTemplate.messageConverters.add(MappingJackson2HttpMessageConverter())


            val maper = ObjectMapper()
            //  usuarios = maper.readValue(estring, object : TypeReference<ArrayList<Usuario>>() {})

            respuesta = restTemplate.getForObject(url ,String::class.java)

           Constantes.usuarios= maper.readValue(respuesta, Array<Usuario>::class.java)


            println("DESPUES DE REST"+respuesta);
        } catch (t: Throwable) {
            println("SI HAY EXCEPCION DE REST  $t");
        }
        return null

    }


}
```