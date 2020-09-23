# IMPORTANT
This Wiki is not for the PUBLIC, more for my self to "remember" how to update this projects cocoapods

## Update Proto file
1. Download the new one [here](https://api.igdb.com/v4/igdbapi.proto)
2. Convert the file into a GIANT file of Swift structs using the [swift-protobuf](https://github.com/apple/swift-protobuf) library.  
```bash
# Go to the directory where the .proto file lies and run this command:
$ protoc --swift_opt=Visibility=Public --swift_out=. IGDBProtoFile.proto
```
3. Copy the new file "IGDBProtoFile.pb.swift" to the APIStructs folder, now the structs for the wrapper are updated.
4. Update the podspec file with a new version number
5. Test the project using pod lint. Run these commands from where the podspec file is located.    
```bash
$ pod spec lint
$ pod lib lint
```
6. Push to Github and create a new Release with the same version as the podspec!
7. Test the wrapper in a test project.