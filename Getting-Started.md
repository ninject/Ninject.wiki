To get the bits, you can 

* Install it from [Nuget](http://nuget.org/packages?q=Ninject&sortOrder=package-download-count)
* Download last release from the [build server](https://teamcity.bbv.ch/viewLog.html?buildTypeId=bt7&buildId=lastPinned&tab=artifacts)
* [fork it from GitHub](https://github.com/ninject/ninject)
* take a [pre-built version from the TeamCity build farm](https://teamcity.bbv.ch/viewLog.html?buildTypeId=bt7&buildId=lastSuccessful&tab=artifacts)

## Vista and Windows 7 Users Please take Note!
The later Microsoft OS security model implements a "blocking" feature on .zip files downloaded from the internet. If you download a zip file from the Ninject site unblock it **before **you unzip it. You can do this by right clicking on the .zip file and selecting Properties. In the resulting dialog box near the bottom you will find an "Unblock" button you can click. Failing to unblock has delayed consequences. When using the .dll with XAML files, if the .XAML file tries to resolve a Ninject dependency a "Type universe cannot resolve assembly: Ninject" exception can be thrown and you will see only the exception dialog in your XAML preview pane instead of your beautiful interface. You can [see more details](http://syncor.blogspot.com/2011/06/wpf-and-ninject.html) about this exception and the workaround.

Continue reading: [[Dependency Injection By Hand]]