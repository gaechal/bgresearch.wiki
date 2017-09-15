public class SystemInfo : MonoBehaviour {
 
     public static string graphicsDeviceName;
     public static int maxTextureSize;
     public static string graphicsDeviceVersion;
 
     void Info () {
         print (SystemInfo.graphicsDeviceName);
         print (SystemInfo.maxTextureSize);
         print (SystemInfo.graphicsDeviceVersion);
     }
 
     void Start(){
         Info ();
     }
 }
 