In order to build tile viewer, you will need the following libraries:
* OculusSDK (https://developer.oculus.com/downloads/package/oculus-sdk-for-windows/)
* glew
* freeglut
* glm (this is currently configured to be installed via NuGet when you build the project)
* libcurl (https://curl.haxx.se/download.html)
* OpenSSL (http://wiki.overbyte.eu/wiki/index.php/ICS_Download)
* RapidJSON (https://github.com/Tencent/rapidjson)

You will need to link with these libs:
* opengl32.lib
* glew32.lib
* freeglut.lib
* libcurl.dll.a
* LibOVR.lib

And you will need these dlls:
* freeglut.dll
* glew32.dll
* libcurl.dll
* libssl-1_1.dll (required for libcurl)
* libcrypto-1_1.dll (required for libcurl)

To build with Kinect motion control support, you will need:
* Kinect V2 (Not tested with V1)
* Kinect V2.0 SDK

To build without Kinect motion control support or Oculus VR Headset support:
* Open Share.h, comment out `#define OCULUS` and `#define KINECT`
