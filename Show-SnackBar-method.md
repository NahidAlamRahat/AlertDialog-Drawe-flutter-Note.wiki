 ![image error](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR32HQlVC-hzyn1B1nod3zLfnRdbu7EsWeDSQ&s)

````dart
  Mymessage(message,context) {

    ScaffoldMessenger.of(context,).showSnackBar(
        SnackBar(content: Text(message))
    );
  }

````