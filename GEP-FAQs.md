* [How to Augment Available GEP Meta-data Fields Provided by the Publisher](#how-to-adjust-available-gep-meta-data-provided-by-the-publisher)
* [How to filter GEP meta-data provided by a Publisher from a Subscriber](#how-to-filter-gep-meta-data-provided-by-a-publisher-from-a-subscriber)
* [Moving openHistorian 1.0 archive or statistics data to another location](#moving-openhistorian-10-archive-or-statistics-data-to-another-location)

### How to Augment Available GEP Meta-data Fields Provided by the Publisher
This task is accomplished by adjusting the field set in the source openPDC. You can do this by specifying a custom `MetadataTables` parameter in the connection string for `INTERNAL!DATAPUBLISHER`.  You can find this adapter in the openPDC Manager under Actions / Manage Custom Actions. From the “Manage Custom Action Adapters” screen, select the `INTERNAL!DATAPUBLISHER` from the list of adapters at the bottom of the screen, then in the  `Connection String` list of `Parameters`, select `MetadataTables` and adjust the `SELECT` statements as follows:
<pre>
SELECT NodeID, UniqueID, OriginalSource, IsConcentrator, Acronym, Name, AccessID, ParentAcronym, ProtocolName, FramesPerSecond, CompanyAcronym, VendorAcronym, VendorDeviceName, Longitude, Latitude, InterconnectionName, ContactList, Enabled, UpdatedOn FROM DeviceDetail WHERE IsConcentrator = 0; SELECT DeviceAcronym, ID, SignalID, PointTag, <b>AlternateTag</b>, SignalReference, SignalAcronym, PhasorSourceIndex, Description, Internal, Enabled, UpdatedOn FROM MeasurementDetail; SELECT DeviceAcronym, Label, Type, Phase, SourceIndex, UpdatedOn FROM PhasorDetail; SELECT VersionNumber FROM SchemaVersion`
</pre>
Note that your consuming subscriber code should gracefully handle cases where this field does not exist in the XML data set since by default this field is not included in a standard install of the openPDC.

### How to Filter GEP Meta-data Provided by a Publisher from a Subscriber
Meta data filters can be applied to the Subscriber device connection string using filter syntax (see [https://github.com/GridProtectionAlliance/gsf/blob/master/Source/Documentation/FilterExpressions.md](https://github.com/GridProtectionAlliance/gsf/blob/master/Source/Documentation/FilterExpressions.md)) against any table available in the source meta-data.  
By default the publisher responds with the following meta-data – this can be overridden by the publisher, but it is normally this is only ever modified to include “more” metadata fields, not less:
 
<pre>
SELECT NodeID, UniqueID, OriginalSource, IsConcentrator, Acronym, Name, AccessID, ParentAcronym, ProtocolName, FramesPerSecond, CompanyAcronym, VendorAcronym, VendorDeviceName, Longitude, Latitude, InterconnectionName, ContactList, Enabled, UpdatedOn FROM <b>DeviceDetail</b> WHERE IsConcentrator = 0
</pre>
<pre>
SELECT DeviceAcronym, ID, SignalID, PointTag, SignalReference, SignalAcronym, PhasorSourceIndex, Description, Internal, Enabled, UpdatedOn FROM <b>MeasurementDetail</b>
</pre>
<pre>
SELECT DeviceAcronym, Label, Type, Phase, SourceIndex, UpdatedOn FROM <b>PhasorDetail</b>
</pre>
<pre>
SELECT VersionNumber FROM <b>SchemaVersion</b>
</pre>
 
In the subscriber connection string, you will need to add a “metadataFilters” key/value pair. For example, to filter PhasorDetail to only include positive sequence data, you could provide an expression like the following:
 
`; metadataFilters = { FILTER PhasorDetail WHERE Phase='+' }`
 
Multiple filter expressions can be provided, just separate with a semi-colon. Note that you can only filter down to the fields that the data publisher is providing.

### Moving openHistorian 1.0 Archive or Statistics Data to Another Location
Disabling the statistics archive is not recommended as you may want to turn daily data quality reports on in the future that will be built upon this data. You can, however, move the files to a different folder and/or drive. This is usually as simple as changing the paths to locations related to "stat" files in the openPDC.exe.config file, see XML snippets below.

It is generally safest to use the "XML Configuration Editor" for changes to the configuration file;  this tool will even automatically restart the service for you to apply changes. If you make changes to the XML manually, you must make sure the openPDC is not running before you save any updates to the file and backing up the file is recommended (note that using the XML Configuration Editor also makes a backup for you). 

*Important!* You should setup a new folder with needed rights on the E:\  _before_ you make changes to the configuration file (see notes below XML snippet).
```xml
    <statMetadataFile>
      <add name="FileName" value="e:\Archive\Statistics\stat_dbase.dat" description="Name of the statistics meta-data file including its path."
        encrypted="false" />
    </statMetadataFile>
    <statStateFile>
      <add name="FileName" value="e:\Archive\Statistics\stat_startup.dat" description="Name of the statistics state file including its path."
        encrypted="false" />
    </statStateFile>
    <statIntercomFile>
      <add name="FileName" value="e:\Archive\Statistics\scratch.dat" description="Name of the statistics intercom file including its path."
        encrypted="false" />
    </statIntercomFile>
    <statArchiveFile>
      <add name="FileName" value="e:\Archive\Statistics\stat_archive.d" description="Name of the statistics working archive file including its path."
        encrypted="false" />
    </statArchiveFile>
```
The openPDC, by default, runs as the "NT SERVICE\openPDC" user which has security rights to very little, so the service will certainly not be able to write files into a new folder on a different drive until explicitly granted rights to do so.

For example, if you created a new folder on the E:\ drive called "Archive", you would need to right click on the folder an select "Properties" then click on the "Security" tab. Click the "Edit" button" then click "Add". Type in "NT SERVICE\openPDC" (without quotes) and the click the "Locations..." button then select the root computer node and click the "OK" button. You show now be back on the "Select Users or Groups" screen and you can click "OK".

![image](https://cloud.githubusercontent.com/assets/9202752/19004845/ca21bf92-8725-11e6-8d3b-abc534a43509.png)

The user "openPDC" should now be in the list. Select the openPDC user and make sure rights for "Modify" is checked, then click "OK" and "OK" again. Now the openPDC should have the needed rights to write new files into this folder.

Before restarting the openPDC with updated configuration changes you will want to *move* all of the existing files statistic files into the new folder, i.e., move "C:\Program Files\openPDC\Statistics\\\*.\*" to "E:\Archive\Statistics\".
 