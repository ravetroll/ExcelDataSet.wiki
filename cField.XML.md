**XML** Property

read/write an MSXML2.IXMLDOMElement

Setting this property reads the [[cField]] node out of the supplied MSXML2.IXMLDOMElement. 
 
Getting this property creates the XML by returning the XML property for each component and building the full XML structure from that.

The format of the XML would look like:

&lt;cField&gt;  
    &lt;Name&gt;name of field here&lt;/Name&gt;  
    &lt;Value&gt;value of field here&lt;/Value&gt;  
    &lt;Order&gt;order number of field here&lt;/Order&gt;  
&lt;/cField&gt;  

See Also: [[cRecord.XML]]