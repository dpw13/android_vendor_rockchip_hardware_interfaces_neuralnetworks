https://source.android.com/devices/architecture/hidl

### File Descriptions

- Android.bp
The HAL declaration makefile. After writing the *.hal file, execute update-makefiles.sh in vendor/rockchip/hardware/interfaces/ to generate it.
- *.hal
The hidl source files. Modify these files to change the interface.
- default/Android.bp
Generate using the command: `hidl-gen -o vendor/rockchip/hardware/interfaces/neuralnetworks/1.0/default -Landroidbp-impl -rrockchip.hardware:vendor/rockchip/hardware/interfaces -randroid.hidl:system/libhidl/transport rockchip.hardware.neuralnetworks@1.0`
- default/*.cpp, *.h
Generate using the command: `hidl-gen -o vendor/rockchip/hardware/interfaces/neuralnetworks/1.0/default -Lc++-impl -rrockchip.hardware:vendor/rockchip/hardware/interfaces -randroid.hidl:system/libhidl/transport rockchip.hardware.neuralnetworks@1.0`
After generation, the implementation of the specific interfaces needs to be added to these source files. `HIDL_FETCH` is the service loading entry point and needs to be added manually.
- `default/service/*`
Service server registration. Generally, no modification is needed. If priority configuration is required, you can modify it yourself.
- `default/sepolicy/*`
SELinux configuration. Currently, no modification is needed. Modification of the corresponding configuration is required after adding logic.
- `librknnhal_bridge/*`
After compilation, it is generated in `system/lib/` and acts as a client for communication with the app. This library needs to be added to the linker namespace; otherwise, it will not be found: `echo "librknnhal_bridge.so nopreload" >> /system/etc/public.libraries.txt`
Details: https://android.googlesource.com/platform/ndk/+/master/docs/PlatformApis.md
- `nnapi_implementation/*`
A static library provided for app JNI linking, enabling calls to the interfaces exposed in `system/lib/librknnhal_bridge.so`.

### Modifying the Interface Process
It is recommended to define interfaces in request/response mode. This way, when modifying the interface, only the request/response structure definition needs to be changed, instead of modifying the entire definition.

1. HAL Declaration Files and Interface Definition Modification
- types.hal: Data type and structure definition
- IRKNeuralnetworks.hal: Interface definition
- ILoadModelCallback.hal: Allows for custom callback interfaces
- If a new .hal file is added, it needs to be added to Android.bp, or you can execute update-makefiles.sh to update (script updates may have some issues; check after updating).

2. Updating the HAL Server Implementation Code ——— Link to librknn_api.so here
- Adding or modifying interfaces can be done through the command update mentioned at the beginning of the document, or manually. Command updates will overwrite local files; please back them up.
- RKNeuralnetworks.cpp: Converts the HAL interface to the librknn_api interface.

3. Update system/lib/librknnhal_bridge.so
- This library is exposed to the app and needs to be used in conjunction with nnapi_implementation.
- HalInterfaces.h: Includes header files, namespaces, etc.
- RockchipNeuralnetworksBuilder.*: The entity class for the HAL Client. During initialization via the constructor, it obtains instances of the RKNN Service and allocator. The app will eventually call here to convert the nnapi_implementation interface into the HAL Client interface.
- librknnhal_bridge.map.txt: NDK libraries, the interface exposed to the app.
- rknnhal_bridge.*: Directly interfaces with nnapi_implementation, converting the virtual object "ARKNNHAL" into an RKNN HAL Client, allowing the app to hold the Client object without needing to include HAL-related header files and dynamic libraries.
- When modifying or adding interfaces, all three sets of files mentioned above need to be modified.

4. Update nnapi_implementation.a for the App to link and use.
- Implemented via dlopen librknnhal_bridge.so, with no dependencies.
- NeuralNetworksTypes.h: Mapping function definitions; "function_name_fn" is the actual function pointer obtained after dlopen.
- rknn_api.h: Provides the interface to the App. The App can directly link librknn_api_android.so and call the interface in this header file to use HAL.
- nnapi_implementation.cpp: Mapping implementation; all three files need to be modified after adding the interface.

### Workflow
```
|----------------------------------------------------|
| SystemApp/Bin -- Client | ==> | RKNN HAL -- Server |
|----------------------------------------------------|
```

#### C/C++ API (App acts directly as HAL Client)
```
|-------------------------------------------------------------------------------------------------------------------------------------|
|------------- Apk --------------------------------------|----------------------------------- System ---------------------------------|
|--------------------------------------------------------|----------------------------------------------------------------------------|
| App | ==> | JNI | == link ==> | librknn_api.so | == dlopen ==> | librknnhal_bridge.rockchip.so -- Client | ==> | RKNN HAL -- Server |
|-------------------------------------------------------------------------------------------------------------------------------------|
```
