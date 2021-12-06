```
import QtQuick 2.0
import QtQuick.Controls 2.0
//https://github.com/KDE/qmlweb
Rectangle {
    anchors.fill: parent

function setText(val)
{
txtResult.text=val
}
function loadDoc() {

         var http = new XMLHttpRequest()
        var url = "http://127.0.0.1:8000/";
        var params = "test=22&amin=333";
        http.open("POST", url, true);

        // Send the proper header information along with the request
        http.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
        http.setRequestHeader("Content-length", params.length);
        http.setRequestHeader("Connection", "close");

        http.onreadystatechange = function() { // Call a function when the state changes.
                    if (http.readyState == 4) {
                        if (http.status == 200) {
                            setText("server response received")
                        } else {
                            setText("server response error: " + http.status)
                        }
                    }
                }
        http.send(params);
}
  

    Text {
        id:txtResult
        anchors.centerIn: parent
        text: "Hello World!"
        font.pointSize: 12
        color: "black"
    }
    Button{
        id:btnTest
        text:"click me!"
        anchors.bottom: txtResult.top
        anchors.left: txtResult.left
        onClicked:{

           loadDoc()
        }
    }


}
```
get method:
```
function loadDoc() {



         var http = new XMLHttpRequest()
        var url = "http://127.0.0.1:8000/"
        var params = "?test=22"
        http.open("GET", url+params, true);

        // Send the proper header information along with the request
        // http.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
        // http.setRequestHeader("Content-length", params.length);
        // http.setRequestHeader("Connection", "close");

         http.onreadystatechange = function() { // Call a function when the state changes.
                    if (http.readyState == 4) {
                        if (http.status == 200) {
                            setText("server response received")
                        } else {
                            setText("server response error: " + http.status)
                        }
                    }
                }
        http.send();
}
```
in view.py 
```
def Login(request):
    print('my req')
    text = request.POST.get('test', 'empty')
    text = request.GET.get('test', 'empty')
    print('test=',text)
    if text == 'test':
        return HttpResponse("Test page?????")


    return render(request,"index.html",{})
```