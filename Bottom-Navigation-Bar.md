![image error](https://user-images.githubusercontent.com/67046386/89377904-5f819d80-d710-11ea-9b0b-f82fa843d86d.png)
````dart
        bottomNavigationBar: BottomNavigationBar(
            items: [
              BottomNavigationBarItem(icon: Icon(Icons.home), label: 'home'),
              BottomNavigationBarItem(
                icon: Icon(Icons.email), label: 'message',),

              BottomNavigationBarItem(
                  icon: Icon(Icons.person), label: 'profile'),
            ],

            onTap: (int index) {
              if (index == 0) {
                Mymessage('this is a home index 0', context);
              }

              if (index == 1) {
                Mymessage('this is a message index 1', context);
              }

              if (index == 2) {
                Mymessage('this is a profile index 2', context);
              }
            }

        ),

````