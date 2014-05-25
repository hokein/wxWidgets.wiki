##wxWebview building steps:

1. You need to install webkitgtk library through `sudo apt-get install libwebkitgtk-dev` (On ubuntu).
2. Run configure command: `<wxwidgets_src_dir>: ./configure --enable-webview --enable-webview-webkit`
3. Building wxWidgets: `<wxwidgets_src_dir>: make`
4. Building webview sample: `wxwidgets_src_dir/samples/webview: make`

Optional:

Run the following command to build webview_sample maunally:

```
g++ webview.cpp `wx-config --libs` `wx-config --cxxflags` -lwx_gtk2u_stc-3.1 -o webview
```

##Set `webview_sample` project in [Code::Block][1] IDE:

1. Create a `Frame` wxWidgets project in Code::Block.
2. Add `webview.cpp` file to the project.
3. Set building options: 
right click project -> `Properties` -> `Project Settings` -> `Project's build options` -> `Linker Settings` -> `Link libraries` -> Add `wx_gtk2u_stc-3.1` -> `OK`
4. Build the project, and get `webview_sample` binary.


##CEF3 binary building steps:

1. Install required lib: `libgtkglext1-dev`.
2. Download cef linux binary 3.1650.1562 from [here][2] based on your OS verision.(cef_binary_3.1650.1562_linux64.7z).
3. Unzip and chang to directory in terminal.
4. Run building command: `<cef_dir>: ./build.sh Release/Debug`
5. The `cefclient` will be generated in `<cef_dir>/out/Release` or `<cef_dir>/out/Debug`.

[1]: http://www.codeblocks.org/
[2]: http://www.magpcss.net/cef_downloads/

