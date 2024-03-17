**XML**

gets and sets a MSXML2.IXMLDOMElement

This property allows the assigning of an XML data string to and from the [[cDataTable]].  It is possible to create a [[cDataTable]] from XML as well as present it as XML.

Format of the XML is

&lt;cDataTable&gt;

&lt;TableName&gt;name&lt;/TableName&gt;

&lt;Records&gt;cRecords in here....&lt;/Records&gt;

&lt;cDataTable&gt;

&lt;TableName&gt;name&lt;/TableName&gt;

        &lt;Records&gt;cRecords in here....&lt;/Records&gt;

    &lt;/cDataTable&gt;
    &lt;/cDataTable&gt;



If you want to save or load XML from a file use the [[cDataTable.SaveAsXML]] or [[cDataTable.LoadXML]] methods.

See also:  [[cDataTable.SaveAsXML]], [[cDataTable.LoadXML]]




    


