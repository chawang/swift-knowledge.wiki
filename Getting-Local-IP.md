### The following instructions will save the IP address of the computer compiling the project to the Info.plist of the project.

Navigate to:
> Project > Target > Build Phases

Add a build script:
> `+` > New Run Script Phase

Script snippet:
> ```/usr/libexec/PlistBuddy -c "Set :MyLocalServerIP `ipconfig getifaddr en0`" "App/Info.plist"```

### This can be consumed by the project later as demonstrated below:
```    
func getLocalServerIP() -> String {
  let plist = Bundle.main.path(forResource: "Info", ofType: "plist")
  let data = NSDictionary(contentsOfFile: plist!)
  let serverIP = data!.object(forKey: "MyLocalServerIP") as! String
  return "http://\(serverIP):10000"
}
```