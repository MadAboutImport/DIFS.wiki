DIFS will perform on the fly conversion of TIF's to PDF documents.

This feature can be useful when migrating large volumes of scanned images because PDF provides a better user experience for migrated documents than TIF does.

The feature is enabled via an additional source column which is called ConversionMethod.
 
<SourceColumns>
… other columns
<ConversionMethod>ConversionMethod</ConversionMethod>
</SourceColumns>
 
The date source should contain a column called ConversionMethod
 
Where PDF conversion is required for a document the ConversionMethod column should contain the literal value.
 
PDFSharpFromTiff
 
The date source will also contain the destination file name column.
 
<DestinationFileName>DestinationFileName</DestinationFileName>
 
Because you are asking DIFs to convert the file you should ensure that the filename provided here contains a filename with a PDF extension.  e.g. scanned01.pdf.  

In summary DIFs will perform TIF to PDF conversion but you will need to fill a column value to instruct DIFS to perform the conversion and similarly you must also specify a destination file name with a PDF extension.