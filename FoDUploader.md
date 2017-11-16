<span class="_HPc_Basic_Variables_HP_Product_Name" data-mc-conditions="White_label.HPVersion">Fortify on Demand</span> provides a build server integration (BSI) tool called FoDUploader to help you upload applications from a build server. FoDUploader runs from the command-line on all major operating systems and thus can easily be integrated into a build script.

The benefits of using FoDUploader include:

*   sending files to <span class="_HPc_Basic_Variables_HP_Product_Name" data-mc-conditions="White_label.HPVersion">Fortify on Demand</span> without a size limitation
*   transmitting files securely from a client workstation to <span class="_HPc_Basic_Variables_HP_Product_Name" data-mc-conditions="White_label.HPVersion">Fortify on Demand</span> using a specific BSI URL
*   transmitting through a proxy, if required
*   API Key and API Key secret authentication

FoDUploader Versions

Two versions of the FoDUploader tool are available:

*   Java application called `FoDUpload.jar`

    Java must be installed on your system. Java 8 is required.

*   <code>FoDUpload.jar</code> wrapped in a Windows native executable called <code>FoDUpload.win.exe</code>

    **Note**: The .NET version of the FoDUploader is no longer supported by  and is marked as obsolete.

Recommended FoDUploader Usage

*   If you are uploading an application from a build server on a non-Windows operating system, <span class="_HPc_Basic_Variables_HP_Product_Name" data-mc-conditions="White_label.HPVersion">Fortify on Demand</span> recommends using <code>FoDUpload.jar</code>.
*   If you are uploading an application from a build server on a Windows operating system, <span class="_HPc_Basic_Variables_HP_Product_Name" data-mc-conditions="White_label.HPVersion">Fortify on Demand</span> recommends using <code>FoDUpload.win.exe</code>.

    **Note**: If you are building a .NET application entirely within the Visual Studio or Eclipse IDEs, alternatively you can use the IDE plugins to upload the application and start a static scan.</div>