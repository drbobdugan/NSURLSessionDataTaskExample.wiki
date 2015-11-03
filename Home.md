## NSURLSessionDataTaskExample

A minimized project that demonstrates how use NSURLSessionUploadTask.  The project has two major pieces:
- a python webserver program run on a host accessible to your iOS device
- an xcode project that will be deployed and run on your iOS device

The webserver program `postserver.py` should be run on a machine accessible to your iOS device.  The program will accept upload requests from your iOS device.  **NOTE:** You must edit the postserver.py program and modify the `SERVERID` and `PORT` variables to configure them for the machine you are running the program on.  DO NOT USE `localhost` or `127.0.0.1` as the `SERVERID` instead use the name of the machine (e.g. `bowsprit`) or the IP address of the machine (e.g. `10.157.239.129`).  A run of the program looks like this (after receiving an upload request from your iOS device):
<pre>
bdugan$ python pushserver.py 
Fri Oct 30 12:15:06 2015 Server STARTS with id: bowsprit port: 42000.  Use <ctrl-c> to stop.
POST request received headers:
Host: 10.157.239.129:42000
Accept-Encoding: gzip, deflate
Content-Type: application/octet-stream
Content-Length: 11660088
Accept-Language: en-us
Accept: */*
Connection: keep-alive
User-Agent: NSURLSessionDataTaskExample/1 CFNetwork/711.5.6 Darwin/14.0.0
START read of: 11660088  bytes.
END read.
10.157.239.121 - - [30/Oct/2015 12:15:21] "POST / HTTP/1.1" 200 -
</pre>

The xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback) or standalone after deployed to an iOS device. After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionDataTaskExample/NSURLSessionDataTaskExampleScreenshot.png" height=500/>

- `Domain/IP`: enter the domain name or IP address of the web server you will upload the file to
- `Port`: the port that the web server is listening to
- `State`: Ready, Uploading
- `Upload%`: percent of file uploaded (0-100)
- `Time(s)`: time elapsed since `Start Data Task` button pressed
- `Start Data Task`: begins data task

Once the `Start Data Task` button is pressed an data task runs in the application's **foreground**.  The data task sends an HTTP POST request to the server to upload a large block of data (~11MB).  While the application is in foreground -> periodically updates upload status via `NSURLSessionTaskDelegate -> URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:`

To get feedback about the data task upload you can use a network proxy via OSX terminal window command `rvictl -s [your ios device UDID]` and Wireshark (on network device rvi0) to watch network traffic you can see the data task upload is occurring.  Tell Wireshark to filter only traffic between the phone, the ip address of the server you are uploading the document to, and the port the server is listening on:
<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionUploadTaskExample/Wireshark.png"/>

When you see the HTTP Response (200) and fin,ack (from the upload task running on the ios device) appear in the Wireshark capture the data task upload is complete.

### NSURLSessionDataTask as a background task

I **deliberately** created initialized `NSURLSessionConfiguration` for a background task.  According to the iOS documentation an `NSURLSessionDataTask` is not supported as a background task.  The application will upload the data correctly as long as it is not placed in the background.  If the application is placed in the background and suspended (e.g. press the home button and swipe to another application):
- iOS continues to send data to the server for a period of time
- iOS begins to send TCP RST packets to the server to close the socket connection between the application and the server
- iOS application waits in a suspended state

<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionUploadTaskExample/Wireshark.png"/>

When the application is brought to the foreground again, the data task upload is cancelled and the delegate method `NSURLSessionDelegate -> URLSession:task:didCompleteWithError:` is invoked:

<pre>
2015-11-02 17:40:16.647 NSURLSessionDataTaskExample[282:16007] -[ViewController URLSession:task:didCompleteWithError:] http://10.157.239.129:42001 failed: Error Domain=NSURLErrorDomain Code=-997 "Lost connection to background transfer service" UserInfo=0x176985e0 {NSErrorFailingURLKey=http://10.157.239.129:42001/, NSErrorFailingURLStringKey=http://10.157.239.129:42001/, NSLocalizedDescription=Lost connection to background transfer service}
</pre>