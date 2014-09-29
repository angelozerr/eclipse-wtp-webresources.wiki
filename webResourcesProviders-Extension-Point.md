# webResourcesProviders Extension Point

The webResourcesProviders  extension point gives you the capability to provide a list of web resources (css, js, images) with an extension point.

For instance, Liferay portal uses bootstrap.css which inside their portlet. Liferay IDE doesn't import this bootstrap.css in the workspace. The webResourcesProviders extension point is interesting in this case.

Here a declaration for web resources provider which works for CSS : 

```xml
<extension
   point="org.eclipse.a.wst.html.webresources.core.webResourcesProviders">
 <provider
     class="com.liferay.ide.webresources.BootstrapCSSProvider"
     types="css">
 </provider>
</extension>   
```

provider/@types can have css, or js, or img, or the three css,js,img.

The class com.liferay.ide.webresources.**BootstrapCSSProvider** must implement : 

 * IWebResourcesProvider if web resources comes from the workspcae (org.eclipse.core.resources.IResource)
 * IWebResourcesFileSystemProvider if web resources comes from the filesystem (java.io.File))

## IWebResourcesProvider

Here a sample of BootstrapCSSProvider implementation which search CSS from Eclipse project workspace : 

```java
package com.liferay.ide.webresources;

import org.eclipse.core.resources.IFile;
import org.eclipse.core.resources.IProject;
import org.eclipse.core.resources.IResource;
import org.eclipse.core.runtime.Path;
import org.eclipse.wst.html.webresources.core.WebResourceType;
import org.eclipse.wst.html.webresources.core.providers.IWebResourcesProvider;import org.eclipse.wst.html.webresources.core.providers.WebResourcesProviderContext;
import org.eclipse.wst.xml.core.internal.provisional.document.IDOMNode;

public class BootstrapCSSProvider implements IWebResourcesProvider {

	@Override
	public IResource[] getResources(IDOMNode htmlNode, IFile htmlFile,
			WebResourceType resourceType, WebResourcesProviderContext context) {
		IProject project = htmlFile.getProject();
		IFile f = project.getFile(new Path("bootstrap.css"));
		return new IResource[] { f };
	}

}
```

## IWebResourcesFileSystemProvider

Here a sample of BootstrapCSSProvider implementation which search CSS from filesystem : 

```java
package com.liferay.ide.webresources;

import java.io.File;

import org.eclipse.core.resources.IFile;
import org.eclipse.wst.html.webresources.core.WebResourceType;
import org.eclipse.wst.html.webresources.core.providers.IWebResourcesFileSystemProvider;
import org.eclipse.wst.html.webresources.core.providers.WebResourcesProviderContext;
import org.eclipse.wst.xml.core.internal.provisional.document.IDOMNode;

public class BootstrapCSSProvider implements IWebResourcesFileSystemProvider {

	@Override
	public File[] getResources(IDOMNode htmlNode, IFile htmlFile,
			WebResourceType resourceType, WebResourcesProviderContext context) {
		File f = new File("D:/bootstrap.css");
		return new File[] { f };
	}

}
```

# When webResourcesProviders is used ?

webResourcesProviders is used for completion, hyperlink, text hover for : 

 * script/@src
 * link/@href
 * img/@src

and for */@class only when : 

 * HTML doesn't contains link/@href CSS styles.
