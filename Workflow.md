After an EBICS request is received, the schema version is selected and the request will be processed.   
1. The first characters of the POST-data are read and checked for a version hint. All EBICS data store the XML-Namespace with the specific version (i.e. H004).   
2. The root node sets the final class.   
3. The XML will be deserialized to the data object.   
4. Via dependency injection the concrete EBICS handler is assigned and process the object.   
5. The EBICS handler validates the request and prepares the data storage for transaction data.   
6. The handler creates the response.