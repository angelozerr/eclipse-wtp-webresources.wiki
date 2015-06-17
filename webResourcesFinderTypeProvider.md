# webResourcesFinderTypeProvider

By default, Eclipse WTP WebResources support web resources completion, hover, hyperlink for standard HTML elements : 

 * CSS#class completion, hover, hyperlink for */@class attribute.
 * CSS#ID completion, hover, hyperlink for */@id attribute.
 * JS resources files completion, hover for script/@src.
 * CSS resources files completion, hover for link/@href.
 * Images resources files completion, hover for img/@src. 
 
But it's possible to extends this behaviour for other elements like JSP taglib. Liferay provides for instance **aui** taglib for **cssClass** : 

```xml
<aui:button cssClass="btn-primary" />
```

![Alloy CSS class completion](images/AlloyClassCompletion.png)

To provide completion, hyperlink, hover for aui:button/@cssClass on CSS class names, you can use the 
**org.eclipse.a.wst.html.webresources.core.webResourcesFinderTypeProviders** extension point like this : 

```xml
<extension
      point="org.eclipse.a.wst.html.webresources.core.webResourcesFinderTypeProviders">
   <provider
         class="com.liferay.ide.alloy.core.webresources.AlloyWebResourcesFinderTypeProvider">
   </provider>
</extension>
```

And create com.liferay.ide.alloy.core.webresources.**AlloyWebResourcesFinderTypeProvider** class like this : 

```java
package com.liferay.ide.alloy.core.webresources;

import org.eclipse.wst.html.webresources.core.IWebResourcesFinderTypeProvider;
import org.eclipse.wst.html.webresources.core.WebResourcesFinderType;
import org.eclipse.wst.sse.core.internal.provisional.text.IStructuredDocumentRegion;

public class AlloyWebResourcesFinderTypeProvider implements
		IWebResourcesFinderTypeProvider {

	@Override
	public WebResourcesFinderType getWebResourcesFinderType(String elementName,
			String attrName, IStructuredDocumentRegion documentRegion,
			int documentPosition) {
		// <aui:button cssClass="btn-primary" ... />
		if ("aui:button".equals(elementName) && "cssClass".equals(attrName)) {
			// find CSS class name.
			return WebResourcesFinderType.CSS_CLASS_NAME;
		}
		return null;
	}

}
```