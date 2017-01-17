

Al iniciar el proyecto creamos una Basic Activity con un fragment, y después añadimos otra Basic Activty con otro fragment, esta vez desde dentro del proyecto.

A continuación modificamos los layouts, con editar los layouts de los fragments es suficiente, ya que los layouts superiores mostrarán éstos. En cada layout solamente hay un texto en la parte superior que nos indica en que fragment nos encontramos, y un botón en la parte central que nos indica que acción se va a realizar cuando se pulse.

Java: Creamos un TextView y un int estático llamado COD. En el fragment 1 creamos un inflate dentro del OnCreateView() que nos muestre el layout correspondiente, un Button y un TextView que recojan la ID de los componentes del layout. Con el botón de este fragment llamamos al metodo OnClickListener(), y que con el método onClick() cree un Intent que llame a la Main2Activity de java, pasándole los datos del propio intent. Después en el método onActivityResult() se realiza una comprobación de la variable COD; en caso de que el requestCode() del mensaje que llega de la otra actividad sea igual a COD, se sobreescribirá el texto.

En el fragment 2 todo va dentro del OnCreateView(); al igual que en el primero, creamos un inflate para mostrar el layout correspondiente, además de un Button y un TextView al que le asignamos los ID que tienen en su layout. Aquí además creamos un String en el que recogeremos por medio de un getIntent() el mensaje y se lo asignamos al texto de este layout. Por último en el botón de este fragment, a través del método OnClickListener() se crea un nuevo Intent que devolverá el mensaje por medio del método OnClick(), dentro con el putExtra() indicamos el texto que queremos que nos devuelva el intent y con el getActivity().setResult lo envía de vuelta al primer fragment

