### osgi
> OSGi联盟现在将OSGi定义为一种技术：
> OSGi技术是指一系列用于定义Java动态化组件系统的标准。这些标准通过为大型分布式系统以及嵌入式系统提供一种模块化架构减少了软件的复杂度。

### 示例
* http://zhaozhiming.github.io/blog/2015/01/25/hello-osgi/

### concept
* Bundle, A "bundle" is a module in OSGi terminology. Or if you are an Eclipse developer, you may know them as plug-ins; bundles and plug-ins are basically the same things. 
* A bundle also needs a manifest file that declares various metadata about the bundle, e.g. its name, version, etc. 
* BundleActivator interface, allowing the framework to notify us of important lifecycle events. When the bundle is started, the framework calls the start method, and when the bundle is stopped, the framework calls the stop method.
* BundleContext is a magic ticket that the OSGi framework passes to our bundle. When code needs to interact with the framework in any way, you will use the BundleContext . In fact this is the only way to interact with the OSGi API, and the framework issues one of these tickets to each bundle through its BundleActivator when the bundle is started. 
* Dependencies between Bundles， ```Export-Package: osgitut.movies;version="1.0.0" ``` ```Import-Package: osgitut.movies;version="[1.0.0,2.0.0)" ```

### doc & jar
* https://osgi.org/download/r6/osgi.core-6.0.0.pdf
* https://www.osgi.org/developer/downloads/release-6/release-6-download/
* https://www.osgi.org/developer/resources/tutorials/
* http://download.eclipse.org/equinox/