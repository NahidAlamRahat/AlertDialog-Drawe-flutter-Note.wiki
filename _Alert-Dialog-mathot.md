![image error](https://www.tutlane.com/images/android/android_alertdialog_example_diagram.png)

````dart
MyAlertDialog (context ){

    return showDialog(
      context: context,
      builder: (BuildContext context) {
        return Expanded(
            child: AlertDialog(
              title: Row(
                children: [
                  Icon(Icons.add_alert), // বামপাশে আইকন
                  SizedBox(width: 8), // আইকন ও টেক্সটের মধ্যে স্পেস
                  Text('Exit Alert!'), // শিরোনাম
                ],
              ),
              content: Text('Are you sure you want to exit this app?'),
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