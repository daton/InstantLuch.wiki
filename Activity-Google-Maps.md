## Activity Google Maps
```
   // Este código va despues de mMap =googleMap
        
        Toast.makeText(this, "tam " + Constantes.usuarios?.size, Toast.LENGTH_LONG).show()
        var ecatepec =
            LatLng(Constantes.usuarios?.get(0)?.localizacion?.lat!!, Constantes.usuarios?.get(0)?.localizacion?.lon!!)
        //   var ecatepec=LatLng(19.5,-99.6)
        mMap.addMarker(MarkerOptions().position(ecatepec).title("sss"))
        mMap.moveCamera(CameraUpdateFactory.newLatLng(ecatepec))
        mMap.moveCamera(CameraUpdateFactory.zoomTo(18f))
      val  usus=Constantes.usuarios
        usus?.forEach {

            if(it.localizacion!=null){
                var ecatepec =
                   LatLng(it?.localizacion?.lat!!,it.localizacion?.lon!!)
                mMap.addMarker(MarkerOptions().position(ecatepec).title(it?.nombre))
            }

 
        }
```