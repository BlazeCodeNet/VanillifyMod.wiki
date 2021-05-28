If you're here, then you want to write some code utilizing the Vanillify library.
Please view the [Key Terms](https://github.com/BlazeCodeNet/VanillifyMod/wiki/Key-Terms) page, then check out 
our [Quick Start](https://github.com/BlazeCodeNet/VanillifyMod/wiki/Quick-Start-Guide) guide!

# Maven
Remember to include us in your build.gradle using the following information if necessary:

### Repository Additon:
```
repositories {
	maven {
		url "http://maven.blazecode.net"
		allowInsecureProtocol true
	}
}
```
### Actual dependency addition:
```
dependencies {
	// Leave all the stuff thats already in here in your build.gradle alone!
	// Add this to the end

	modImplementation "net.blazecode:VanillifyMod:1.0.1"
}
```