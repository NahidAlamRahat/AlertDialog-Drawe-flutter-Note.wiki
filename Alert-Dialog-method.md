![image error](https://www.tutlane.com/images/android/android_alertdialog_example_diagram.png)

````dart
  MyAlertDialog (context , {required String title, required String message}){

    return showDialog(
      context: context,
      builder: (BuildContext context) {
        return Expanded(
            child: AlertDialog(
              title: Row(
                children: [
                  Icon(Icons.add_alert), // বামপাশে আইকন
                  SizedBox(width: 8), // আইকন ও টেক্সটের মধ্যে স্পেস
                  Text(title), // শিরোনাম
                ],
              ),
              content: Text(message),
              actions: [
                TextButton(
                    onPressed: (){

                    },
                    child: Text('Yes')),

                TextButton(
                    onPressed: (){Navigator.of(context).pop();},
                    child: Text('No')),
              ],

            )

        );

      },
    );
  }
  //===============================end AlertDialog========================

````