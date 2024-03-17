**ID**

read/write as Long

This property is used for the ordering of records in a [[cDataTable]] object.  When a [[cRecord]] object is created it has an ID of -1 which indicates that it has not been assigned a value.  Once a value that is not -1 has been assigned it is impossible to assign a new ID and attempts to do so will be ignored.  This is done so that the ID's assigned in the [[cDataTable]] are reliably sequential.

ID is not stored in the XML created by the [cRecord.XML] property

See also: [[cDataTable]], [[cRecord]]



