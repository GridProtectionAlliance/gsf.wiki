GSF.PhasorProtocols.UI: Updated InputWizardDevices with improved phase guess operation (like that found in web device wizard).
PhasorWebUI: Improved phase guess operation in device wizard.
PhasorWebUI: Updated synchrophasor wizard to allow for either disabled or deleted phasors with better visual feedback on selected options (attempt 2).
PhasorWebUI: Updated synchrophasor wizard to allow for either disabled or deleted phasors with better visual feedback on selected options.
NoInetFixUtil: Added Flag to (--checkall) to run all fixes and complete without user interaction
PhasorWebUI: Updated device wizard to delete un-enabled phasors on save.
GSF.TimeSeries: Updated independent adapter managers to allow for minute control of output measurement metadata.
GSF.PhasorProtocols.UI: Updated static constructor of Device model to only attempt retrieval of company acronym setting without adding one.
PhasorWebUI: Fixed Wizard to point to PPA by default
PowerCalculations: Added CurrentOutputIndex to allow for custom tag naming.
PowerCalculations: Updated sequence calculator enumeration and variable names for clarity and consistency.
GSF.TimeSeries: Update SignalTypes comments for all independent adapter manager implementations.
GSF.TimeSeries: Updated input measurement index used for name to default to zero for BulkSequenceCalculator.
GSF.TimeSeries: Fixed status message for independent adapter collections where config reload timeout and attempt values were swapped.
GSF.TimeSeries: Fixed shutdown issue in Iaon session with filter adapters collection being null.
GSF.PhasorProtocols.UI: Filtered group devices from graph measurements screen.
PowerCalculations: Updated 'default literal' to old style to it will compile on BuildBot
PowerCalculations: Updated documentation comments for BulkSequenceCalculator.
PowerCalculations: Simplified BulkSequenceCalculator initialization.
PowerCalculations: Added initial implementation of the BulkSequenceCalculator adapter that will automatically calculate sequence values for all matched A/B/C phasors including automatic creation of output measurements.
PowerCalculations: Updated SequenceCalculator adapter to support operation as either a standalone adapter or as part of an independently managed bulk collection adapter.
GSF.TimeSeries: Updated independent adapter management handler for initialization to fail when SignalTypes is defined and length does not support per adapter output length.
GSF.TimeSeries: Updated independent adapter manager handlers to support custom per output signal types and per adapter custom connection strings.
GSF.Core: Updated char extensions for ToUpper/ToLower to use standard .NET functions
PhasorWebUI: Synchronized guess code updates and checks for null device connection string from openHistorian.
GSF.TimeSeries: Updated initial data scripts to change Entergy acronym to ESI for Entergy Services Inc
GSF.PhasorProtocols.UI: Updated AccessID to default a value of 1.
GSF.PhasorProtocols.UI: Updated Device model to return globally configured company acronym when no company is assigned to a device.
GSF.TimeSeries: Fixed Missmatch of indices in publisher status and enumerate Client
Disabled checking for CAS publisher policy for all application config files to speed start time.
GSF.PhasorProtocols.UI: Updated InputDeviceWizard to properly update device acronym when updating configuration instead of adding a new device and leaving old one.
GSF.PhasorProtocols.UI: Updated InputWizardDevices to guess phase for VSPM to be zero and added 161kV to voltage level guesses (plus general code cleanup).
GSF.PhasorProtocols.UI.WPF: Synchronized output stream phase option to those now allowed as inputs.
GSF: Updated deployed tools to use SIGNTOOL.
GSF: Added CreateOutputStream tool that will create an output stream based on CSV inputs.
GSF.Core: Added GetRow in addition to GetColumn for two-dimensional arrays - and updated Row context to be first index since I'm in the minority that Column should be first.
GSF.Core: Fixed GetColumn extension function to properly validate dimension zero length.
PhasorWebUI: Updated protocol enum parse to ignore case.
PhasorWebUI: Corrected case-sensitive issues with SQLite for wizard screen and hid elements that are not currently fully functional.
GSF.PhasorProtocols.UI/WPF: Added original values from config as tool-tips on wizard screen and improved operation for PDC-based inputs.
GSF.PhasorProtocols.UI/WPF: Added base KV to synchrophasor wizard and improved recovery of existing data during configuration updates.
PhasorWebUI: Added 345 as common base kV level to guess.
GSF.PhasorProtocols.UI: Added BaseKV field to InputWizardDevicePhasor.
GSF.Phasors.UI.WPF: Added "Neutral" with identifier "N" to possible phase list.
GSF.Core: Added configuration flag to WindowsUserInfo to allow for legacy group lookups to speed use authentication when using local accounts.
GSF.Core: Fixed region section alignments.
UpdateTagNames: Added sign build operation to project file.
UpdateTagNames: Changed all setting scopes to application since app is admin only and updated build location.
UpdateTagNames: Corrected manager config file save operation.
UpdateTagNames: Corrected default values and XML encoding.
UpdateTagNames: Updated tool to auto-reference SQLite and target a 64-bit executable.
GSF: Added tool to allow easier updates of point tag name expressions.
GSF.TimeSeries: Updated ServiceHostBase to allow implementations to intercept data source propagation to IaonSession for customization purposes.
PhasorWebUI: Updated LoadConfigurationFrame PhasorHub function to support returning a configuration frame a provided a connection string.
PhasorWebUI: Added better handling to gateway connection updates and handling of empty connection strings.
Added Special case for processing Difference Function from Grafana to avoid issues when applying SLICE
Added Grafana Endpoint to Get Device Groups
Updated DeviceAlarm View to include Device ID
Added Grafana Endpoint to get all available Device Alarm States and initial code for Device Groups
ModbusAdapters: Updated Status.cshtml page to target first body element for knockout bindings
GSF.Web: Fixed leaflet to be marked as embedded resources.
GSF.Web: Restored post functionality to WebPageController.
ModbudAdapters: Updated rendering related to record count sequence.
GSF.TimeSeries: Updated input / output settings parse in OnSecondDataWindowAdapterBase to use "nameof" for settings.
GSF.TimeSeries: Updated OneSecondDataWindowAdapterBase to allow to custom source measurement table defintion.
GSF.Web: Fixed OpenEmbeddedResourceStream for manually added resources.
ModbusAdapters: Updated Nuget references
ModbusAdapters: Minor updates.
PhasorWebUI: Minor updates.
GSF.Web: Added leaflet.js to shared web scripts.
GrafanaAdapters: Added cancellation token check for time slice operations.
GrafanaAdapters: Improved operation of unique label validation.
GrafanaAdapters: Updated series label uniqueness check to only start after 2 or more items.
GrafanaAdapters: Added code to verify that series labels are unique for Grafana trends - even if forced to be the same by user.
GSF.TimeSeries: Added independent adapter collection manager base classes.
Merge branch 'master' of https://github.com/GridProtectionAlliance/gsf
Fixed Slicefxn functionality in Grafana Controller
Removed special label for Grafana SetMode() function since mode can appear in multiple series
GSF.Core: Added GetColumn extension for two-dimensional arrays to CollectionExtensions.
Added XML Comment in ConfigFrame1
Disabled Compiler Warnings  for missing XML comments in GrafanaAlarm Class
GSF.Web: Added a parse query string function that will return a json object representation of said query string to gsf.web.client.js.
GSF.PhasorProtocols: Added frequency and dF/dt to attributes that are displayed via PMU Connection Tester protocol specific hierarchy.
GSF.Web: Added polyfill script for use of ES6 functionality within IE.
GSF.TimeSeries; Updated ServiceHostBase to properly show system uptime as elapsed time when list adapter collections.
Added "RenameAllPointTags" invokable method to CommonPhasorServices in PhasorProtocolAdapters.
PhasorProtocolAdapters: Updated calculated measurement base to better handle null values associated with input and output measurements.
Fixed Exception in LocationData due to paralell loop accessing dataTable
GSF.InstallerActions: Tweaked paths and conditions in csproj so project works with just the WiX NuGet package.
Added  Config 3 frame header
Fixed Issue in Grafana Alarm query when PointTag is not trimmed
Added Function to get status of individual Alarm
Added GetAlarms to Grafana Controller
updated Location Request and query Request to include information for Alarms
Fixed issues in AlarmAdapter
Changed AlarmAdapter to include static functions to get Raised Alarms
Added Location request to Grafana OH v1.0 API
Moved default Alarmstates to GSF
PhasorMeasurementMapper: Reordered initialization of frame parser to follow any forwarding configuration for proper order of operations
GSF.Core: In FileBackedLookupTable, fixed the setter on the indexer to properly check whether the hashtable needs to grow before adding a new item.
GSF.Communication: Fixed issue with serialization of IdentifyClientsBy setting in UdpServer. Fixes #57
PhasorWebUI: Updated CompanyAcronym to read from implementation defined app model.
PhasorWebUI: Removed openPDC TODO comment for handling instance names
GSF.Communication: Improved SerialClient status details.
GSF.ServiceProcess: Updated ServiceProcess to report total run-time as elapsed time instead of seconds.
PhasorProtocolAdapters: Updated PhasorMeasurementMapper to properly load specified or cached configuration frames at the appropriate time.
Fixed Reference to CSVExcludeFieldAttribute
Fixed Formating of CSVExcludeFieldAttribute
GSF.PhasorProtocols: Updated MPFP to include DisableRealTimeDataOnStop setting to allow for handling primary / secondary split serial connections where the data stream needs to stay running for secondary connection when primary connection is shutdown.
GrafanaAdaptes: Exposed GetShortElapsedTimeString as public with comments.
GrafanaAdapters: Cleared warnings and removed GSF prefix from DeviceAlarmStateAdapter.
GSF.InstallerActions: Applied a saftey check to GetPropertyValue function.
GSF.InstallerActions: Added action to load existing company info (plus code cleanup)
GSF.Parsing: Fixed stream initialization error in MultiSourceFrameImageParserBase
GSF.Parsing: Updated default steam initialization state for multi-source frame image parser base class (plus general code cleanup in namespace)
GSF.Communication: Added SerialException class to handle serial-type errors related to the SerialClient.
PhasorWebUI: Added assembly info to project.
PhasorProtocolAdapters: Fixed issue with reporting "No data mapped" for devices with bad timestamps in GetShortStatus (plus code cleanup)
GSF.Parsing: Added improved error message for protocol byte based frame re-alignments in BinaryImageParserBase (plus code cleanup).
GSF.Communication: Added ability to specify ReceivedBytesThreshold for serial clients in the connection string along with improved numeric parameter validation.
GSF.Communication: General code update and clean-up.
GSF.Communication: General code clean-up of SerialClient
GSF.PhasorProtocols: General code update and clean-up.
PhasorMeasurementMapper: General code update and clean-up.
ModBusAdapters: Updated applyBindings to include target DOM element
GSF.TimeSeries: Udated process spawn for primary remote console functions from main service to be independent, non-child, processs on Windows
GSF.TimeSeries. Restored common class to internal status to prevent ambigous references to common in GSF.Core.
GSF.TimeSeries: Updated RazorEngine handling of dyanmic assemblies with automated cleanup.
PhasorWebUI: Updated device wizard screen to allow config export when user is not an editor.
GrafanaAdapters: Updated documentation comments.
GrafanaAdapters: Added optimized location meta-data functions with ability to radially distribute duplicated coordinates,
PhasorWebUI: Operational updates to new device wizard screen.
GSF.Web: Added mising semicolons to updates in select2-bootstrap CSS.
GSF.Web: Adjusted select2 bootstrap CSS to include matching border radius settings.
PhasorWebUI: Added observable connection string and forward only options.
PhasorProtocolAdapters: Updated common phasor services data operation for phasor source validation to skip automatically adding a device quality measurement when device is configured to only forward data.
Moved Alarm Panel Tables to GSF Schema
PhasorWebUI: Added "forward only" option to synchrophasor wizard screen.
Added Grafana Alarm Panel Functionality to Grafana Statistic Data Sources
PhasorWebUI: Added import / export config, serialized section and inital connection builder to wizard screen
PhasorMeasurementMapper: Relabled proxy options as data fowarding options to better reflect intended purpose.
Added data forwarding options to phasor measurement mapper.
Fixxed XML Comments in DeviceAlarmStateAdapter
Fixed issue with Action Adapter not showing up in OpenPDC
Merge branch 'master' into CLDev
Moved DeviceAlarmStateAdapter and associated models from OpenPDC into GSF
GSF: Suppressed release-level code analysis warnings from recent code additions.
GSF.Core: Added more resharper message suppression for TableOperations.
GSF.Security: Updated Node model to properly match database schema.
Added Base KV field to Phasor UI
Merge branch 'Config3'
Added Function to check if close Timestamp exists in Distribution
Added Command To request CFG3 frame
GSF.Web: Updated embedded shared Angular script to v1.7.9
Bump angular from 1.6.8 to 1.7.9 in /Source
Added Command To request CFG3 frame
GSF.Core: In FileProcessor, implemented logic to skip subfolders during file enumeration based on a list of wildcard patterns.
Added Optional Base Line to Rounding TS to avoid issues when using less than 1 sample/sec
Added Option to round to distribution TS for sampling with less tahn 1/sec
Merge pull request #53 from zobo/mono-fix
NuGet on Mono/Linux cannot handle backslashes. Changing to forward slash, please validate on windows.
Case sensitive filename issue on Linux.
In MONO the stack is sometimes missing data, prevent logging exceptions.
Fix outdated MONO code in TcpClient.cs and TlsClient.cs.
GSF.TimeSeries.Transport.UI.WPF: Updated subscription creation screens to allow for STTP or GEP and added option to use source prefix names. Includes various UI feedback improvements.
GSF.Communication: Exposed SslStream property from TlsClient class.
GSF.TimeSeries: Added "init" alias for "initialize" and "auth" for "authorize"
Fixed errors in CSV adapters and Metadata adapters which caused base-class connection string parameters to be overwritten by their defaults.
Merge branch 'PQDiffupdate'
PhasorWebUI: Improved layout and operation of long/lat fields
GSF.Web: Improved operation of replaceAll function in gsf.web.client.js
GSF.Web: Updated replaceAll function in gsf.web.client to ensure parameters are strings before executing string operations.
PhasorWebUI: Added longitude/latitude fields for device definition
GSF.Web: Added "delayedPromise" function to gsf.web.client
GSF.Web: Cleaned up gsf.web.client code (removed ESLint errors, etc)
GSF.InstallerActions: Modified project to depend on the WiX NuGet package instead of the WiX Toolset.
Added Option to Load dll from Path in InstallerActions.DatabaseQueryAction
PhasorWebUI: Added select2 library implementation for custom associated voltages that include original phasor label.
GSF.Web: Added Select2 library for HTML select customizations with associated bootstrap theme and knockout bindings.
PhasorWebUI: Fixed PDC main acronym load during edit mode.
PhasorWebUI: Fixed PDC device name acronym value accessor.
GSF.Parsing: Simplified reserved symbol initialization in TemplatedExpressionParser.
GSF.Parsing: Updated templated expression parser to auto-escape reserved symbols in substitution values to prevent unintended expression evaluation errors.
PhaosrWebUI: Added IsConcentrator flag to primary device connection which gets set when more than one device is defined in the connection.
PhasorWebUI: Improved operation of PDC vs direct connect modes in device wizard operation.
GrafanaAdapters: Added ability to execute SELECT based metadata target searches without an expression to return all records.
GSF.Core: Added additional overload to Common functions IsNumericType that takes explicit Type parameter.
GSF.Core: Improved numeric type operations in Common functions class.
PhasorWebUI: Updated add device screen to include device name, automatic display of what tag names will be and original tag name.
GSF.Web; Updated GraphMeasurements to display point tag
GSF.Core: Updated templated expression parser to properly handle multiple eval expressions.
PhasorWebUI: Restore default with types.
PhasorWebUI: Changed C# target language for project.
GSF.Core: Minor updates to component model value expression parser.
PhaosrWebUI: Updated PhasorHub to include missing functions and improved operation of system frequency calculation creation.
Added Check fro CSVExclude Attribute when exporting CSV
Added CSVExcludeField Attribute to mark data model fields that should not be included in CSV files
GSF.ServiceProcess: Fixed authorization logic in ServiceHelper for remote console commands with aliases.
GPAVSExtension: Made superficial changes to support Visual Studio 2019.
GrafanaAdapters: Cleared PVS Studio warnings.
GSF.Core: Minor clean-up / warning suppression of GSF.Text imported Diff Match and Patch code.
GrafanaAdapters: Added ability to specify table name for label field lookup and direct tag lookup for measurement key and Guid based signal IDs.
GSF.Communications: Removed unused code from latest updates.
GSF.Communications: Added multiple server connections to TlsClient.
GSF.Communication: Updated TlsClient on Mono builds to default to Tls1.2 since newer builds of Mono support this.
GSF.Communication: Cleaned up TlsClient code.
GSF.Communication: Removed automatic adjustment on MaxConnectionAttempts when used with multiple servers.
GSF.Communication: Added multiple server capability to TCP clients allowing automatic fail-over.
GSF.Communication: TcpClient general code cleanup.
AzureEventHubAdapters: Updated order of operations in adapter initialization to ensure proper loading of inputs.
AzureEventHubAdapters: Added configuration flag to control if meta-data push should be allowed to be posted in parallel with data.
GSF.Web: Added default polyfill javascript file that will polyfill modern browser function into IE.
Added diff-match-path source code to GSF.Core in the GSF.Text namespace.
GSF.Web: Updated ko.applyBindings function to use the page body because other node was not present in all applications.
GSF.Web: Moved binding to pageContentWrapper to include count field.
GSF.Web: Added DOM Node paramater to ko.applyBindings function call because now it is required.
GSF.Web: Updated embedded Bootstrap 3.4.1
GSF.Web: Updated embedded jQuery to 3.4.1
GSF.Web: Updated embedded knockout version to 3.5.0
GSF.Web: Added PagedViewModelDivTable.cshtml to be used if table issues arise in ie11.
DeviceStatAdapters: Minor formatting updates.
Added tags and Guid for DisturbanceCategory
Added Owner and Lcoation tag per 2019 standard
CSVDataManager: Added iconography to new tool.
ModbusAdapters: Removed reference to app.config from library project
ModbusAdapters: Synchronized references to SignalR and dependencies with GSF.Web
DeviceStatAdapters: Updated to include latency calculations.
GSF.SELEventParser:  Added a multiplier of SQRT(2) to the voltage readings to account for SEL dividing by a SQRT(2).
GSF.Core: Added precompiler directives to enable WindowsUserInfo.cs to compile for Mono builds on Linux.
GSF.SELEventParser: Various fixes for SEL CEV parser. (FRR)
GSF.Core: Added optional startIndex field to StringParser.ExpectedFieldNamesMatch() method. (FRR)
GSF.Web: Added Flot Plugin for dashed Lines
DeviceStatAdapters: Updated adapter comments.
DeviceStatAdapters: Improved status feedback and error handling.
DeviceStats: Added new adapter that will create minute statistic counts for input devices.
PhasorWebUI: Updated embedded resource operation of primary view.
PhaosrWebUI: Fixed access to global settings object view type registry.
GSF.Web: Updated cache-control to better interact with Google chrome caching so that updates to Javascript are always picked-up.
StatHistorianReportGenerator: Updated NuGet reference to Report.NET
GSF.Web: Updated reference to Microsoft.AspNet.SignalR.Core NuGet package to match the newly added project.
PhasorWebUI: Added new assembly to hold web-based operations for synchrophasor user interfaces.
PhasorProtocolAdapters: Added after-build signing to protocol adapters project.
ModbusAdapters: Updated project to auto-deploy "bin" folder for improved cshtml development.
GrafanaAdapters: Improved operation of "dropEmptySeries" command
GrafanaAdapters: Added series command parameter to hide series with no data called "DropEmptySeries" to be added to filter expression.
GrafanaAdapters: Updated GrafanaDataSourceBase to allow template target search queries based on expressions with SQL SELECT syntax, e.g.: SELECT Acronym FROM InputStreamDevices WHERE Name LIKE '%DFR%'. Any derived Grafana data source will automatically inherit this functionality.
GSF.PhasorProtocols.UI: Fixed SQLite operations with input device wizard in WPF Manager tools (BaseKV loads from SQLite needed cast from long to int)
GSF.TimeSeries: DataSubscriber general code cleanup.
GSF.TimeSeries: Improved boolean logic for DataPublisher (and general clean up)
GSF.Communication: Improved null checks in RadiusPacket.
PIAdapters: Suppressed debug messages in PI real-time reader unless a debug build is targeted.
GSF.Core: Simplified boolean logic in CopyPermissions function.
GSF.Net: Added logging for swallowed exception in FtpFileWatcher.
GSF.Historian: Added additional null checks to TimeSortedArchiveFileScanner
GSF.TimeSeries.UI: Added additional null checks to the Node data model.
GSF.TimeSeries.UI: Added additional null checks in the ApplicationRole data model.
GSF.SELEventParser: Added additional null checks fro CommaSeparatedEventReport parser.
GSF.SELEventParser: Added addition null checks to AnalogSection parser.
GSF.TimeSeries.UI: Removed dead code expression.
GSF.Core: Updated SignalReference parsing to use int.TryParse for more reliable parsing when signal reference inputs are malformed.
GSF.Web: Added an upside down triangle to the flot symbols package.
GSF.TimeSeries: Added additional timestamp validation checks for temporal measurements and adapter usages.
GSF.TimeSeries: Handled dispose exception due to a race condition in statistics engine.
GSF.TimeSeries: Improved error response message when PING command fails.
GSF.ServiceProcess: Added error suppression for badly formatted status messages - errors get logged to event publisher.
GSF.Web: Fixed table scroll issue with primeui.js.
