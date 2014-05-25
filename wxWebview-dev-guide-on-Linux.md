##wxWebview building steps:

1. You need to install webkitgtk library through `sudo apt-get install libwebkitgtk-dev` (On ubuntu).
2. Run configure command: `<wxwidgets_src_dir>: ./configure --enable-webview --enable-webview-webkit`
3. Building wxWidgets: `<wxwidgets_src_dir>: make`
4. Building webview sample: `wxwidgets_src_dir/samples/webview: make`

##CEF3 binary building steps:

1. Install required lib: `libgtkglext1-dev`.
2. Download cef linux binary 3.1650.1562 from [1] based on your OS verision.(cef_binary_3.1650.1562_linux64.7z).
3. Unzip and chang to directory in terminal.
4. Run building command: `<cef_dir>: ./build.sh Release/Debug`
5. The `cefclient` will be generated in `<cef_dir>/out/Release` or `<cef_dir>/out/Debug`.

[1]: http://www.magpcss.net/cef_downloads/
[1]: cef_binary_3.1650.1562_linux64.7z
