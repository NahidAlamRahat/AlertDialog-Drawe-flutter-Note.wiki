````dart
        drawer: Drawer(child: ListView(
          children: [
            DrawerHeader( // user profile

              padding: EdgeInsets.all(0),
              child: UserAccountsDrawerHeader(
                decoration:
                BoxDecoration(color: Colors.green),
                accountName: Text('nahid alam rahat'),
                accountEmail: Text('nahidalam007@gmail.com'),
                currentAccountPicture: CircleAvatar(
                  backgroundImage: NetworkImage(
                      "https://images.pexels.com/photos/771742/pexels-photo-771742.jpeg"),
                ),
              ),
            ), //// user profile end

            ListTile(leading: Icon(Icons.call),
              title: Text('0164606799'),
              onTap: () {},),
            ListTile(leading: Icon(Icons.message), title: Text('text me'),),


          ],

        )
        ), 
//======================= Drawer end=============================

````
![image error](https://developine.com/wp-content/uploads/2018/10/flutter_left_right_navigation_drawer_code.png)