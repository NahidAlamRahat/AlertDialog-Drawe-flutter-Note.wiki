````dart 
DateTime ? lastBackPressTime;
  
  Future<bool> _onWillPop() async{
    DateTime currentTime = DateTime.now();
    bool backButton = lastBackPressTime == null ||
        currentTime.difference(lastBackPressTime!) > const Duration(seconds: 2);
    if(backButton){
      lastBackPressTime=currentTime;
      ShowSnackBarMessage('Double click to exit app', context);
      return false;
    }
    return true;
  }
````
![double click to exit app](https://miro.medium.com/v2/resize:fit:640/format:webp/1*-q3miWSt-7kebkW7lzVYQw.png)