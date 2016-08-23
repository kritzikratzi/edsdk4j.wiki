First of all we need a current 64 Bit library and therefore to refactor EDSDK4J for the latest version of the EDSDK.
Currently EDSDK4J does not check the library version. 
On Windows a check might be possible as outlined in
* http://stackoverflow.com/questions/3037008/assembly-version-from-command-line

This works:
```
c:\Users\wf\workspace\edsdk4j-2016-08-20\EDSDK\Dll>wmic datafile where name="c:\
\Users\\wf\\workspace\\edsdk4j-2016-08-20\\EDSDK\\Dll\\edsdk.dll" get version
Version
2.14.10.13
```
and this also:
```
c:\Users\wf\workspace\edsdk4j-2016-08-20\EDSDK\Dll>powershell (Get-Item edsdk.dl
l).VersionInfo

ProductVersion   FileVersion      FileName
--------------   -----------      --------
2, 14, 10, 13    2, 14, 10, 13    C:\Users\wf\workspace\edsdk4j-2016-08-20\E...
```

On MacOSX 
```
otool -L
```
should give that output. Unfortunately the current output of that tool is:
```
	@executable_path/../Frameworks/EDSDK.framework/Versions/A/EDSDK (compatibility version 1.0.0, current version 1.0.0)
	/System/Library/Frameworks/ImageCaptureCore.framework/Versions/A/ImageCaptureCore (compatibility version 1.0.0, current version 1.0.0)
	/System/Library/Frameworks/Cocoa.framework/Versions/A/Cocoa (compatibility version 1.0.0, current version 19.0.0)
	/usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
	/System/Library/Frameworks/AppKit.framework/Versions/C/AppKit (compatibility version 45.0.0, current version 1187.39.0)
	/System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
	/System/Library/Frameworks/Foundation.framework/Versions/C/Foundation (compatibility version 300.0.0, current version 945.18.0)
	/usr/lib/libobjc.A.dylib (compatibility version 1.0.0, current version 228.0.0)
/Volumes/HD2014-02/Users/wf/Library/Frameworks/EdSdk
```

which isn't of much help since it doesn't have the version number assigned by Canon.

The EDSDK included in EOS Utility 2 doesn't look much better:
```
/Applications/Canon Utilities/EOS Utility/EU2/EOS Utility 2.app/Contents/Frameworks/EDSDK.framework/Versions/A>ls -l EDSDK 
-rwxr-xr-x  1 root  admin  1353696  3 Feb  2015 EDSDK
otool -L EDSDK 
EDSDK:
	@executable_path/../Frameworks/EDSDK.framework/Versions/A/EDSDK (compatibility version 1.0.0, current version 1.0.0)
	/System/Library/Frameworks/ImageCaptureCore.framework/Versions/A/ImageCaptureCore (compatibility version 1.0.0, current version 1.0.0)
	/System/Library/Frameworks/Cocoa.framework/Versions/A/Cocoa (compatibility version 1.0.0, current version 19.0.0)
	/System/Library/Frameworks/Foundation.framework/Versions/C/Foundation (compatibility version 300.0.0, current version 945.18.0)
	/usr/lib/libobjc.A.dylib (compatibility version 1.0.0, current version 228.0.0)
	/usr/lib/libstdc++.6.dylib (compatibility version 7.0.0, current version 56.0.0)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
	/System/Library/Frameworks/AppKit.framework/Versions/C/AppKit (compatibility version 45.0.0, current version 1187.39.0)
	/System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (compatibility version 150.0.0, current version 744.19.0)
```