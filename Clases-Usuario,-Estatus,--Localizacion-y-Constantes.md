## Clase Usuario
```
import com.fasterxml.jackson.annotation.JsonIgnoreProperties

@JsonIgnoreProperties(ignoreUnknown = true)
class Usuario {

    var id:Int?=null
    var nombre:String?=null
    var localizacion:Localizacion?=null
}
```

## Clase Estatus
```
import com.fasterxml.jackson.annotation.JsonIgnoreProperties

@JsonIgnoreProperties(ignoreUnknown = true)
class Estatus {
    var success:Boolean?=false
    var mensaje:String?=null

}
```

## Clase Localizacion
```

import com.fasterxml.jackson.annotation.JsonIgnoreProperties

@JsonIgnoreProperties(ignoreUnknown = true)
class Localizacion {

    var lat:Double?=null
    var lon:Double?=null
}
```

## Clase Constantes
```

import com.fasterxml.jackson.annotation.JsonIgnoreProperties

@JsonIgnoreProperties(ignoreUnknown = true)
class Localizacion {

    var lat:Double?=null
    var lon:Double?=null
}
```

## Clase Orden

```

import com.fasterxml.jackson.annotation.JsonIgnoreProperties

@JsonIgnoreProperties(ignoreUnknown = true)
class Orden {

    var comida:String?=null
    var bebida:String?=null
}
```