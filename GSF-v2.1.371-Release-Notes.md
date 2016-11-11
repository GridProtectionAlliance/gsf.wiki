[Critical Fixes](#critical-fixes)  
[Power Calculations Updates](#power-calculations-updates)  
[GSF Time-Series Library Updates](#gsf-time-series-library-updates)  
[GSF Core Updates](#gsf-core-updates)  
[GSF PQDIF / EMAX / SEL File Parser Updates](#gsf-pqdif--emax--sel-file-parser-updates)  
[Other GSF Project Updates](#other-gsf-project-updates)  

#### Critical Fixes
* PhasorProtocolAdapters: Fixed issue in IEEE C37.118 concentrator output streams where phasors were being reordered if a cell had 10 or more phasors.
* PhasorProtocolAdapters: Updated IEEE C37.118 concentrator to allow an explicit config frame 1 to be returned when requested - this corrects issues with SEL RTAC devices connecting to openPDC.

#### Power Calculations Updates
* PowerCalculations: Added calculators for wrapping angle difference and line impedance with resistance, reactance, conductance and susceptance results.
* PowerCalculations: Fixed impedance calculations and added polar based outputs.
* PowerCalculations: Improved angle difference calculations.
* PowerCalculations: Updated impedance calculator validations.

#### GSF Time-Series Library Updates
* GSF.TimeSeries: Fixed a race condition that could cause the system to become unresponsive when a GEP client disconnects.
* GSF.TimeSeries: Added MeasurementReportingInterval to data publisher primary configuration settings to control reporting interval of connected client subscribers.
* GSF.TimeSeries: Created a lookup cache for the main DataSet so dictionary based lookups can occur for metadata. Improved Load Times for input adapters and OGE from 160 seconds to less than 1 second.
* GSF.TimeSeries: Fixed a bug in the HighLatencyLowCpu routing table.
* GSF.TimeSeries: Added a SystemSetting that allows the use of the new RouteMappingHighLatencyLowCpu routing method. You can consider this routing method if you have high CPU utilization and do not have many cascading dependencies. This method adds mandatory wait times in the routing table so multiple frames can be routed together instead of one frame at a time.
* GSF.TimeSeries: Added overloads to ServiceHostBase.DisplayStatusMessage so that messages being relayed to ServiceHelper can be bypassed when needed.
* GSF.TimeSeries: Added measurement reporting interval setting for GEP data publisher to allow control volume of data processed messaging updates.
* GSF.TimeSeries: Added user commands and responses to GEP to allow for additional extensibility.

#### GSF Core Updates
* GSF.Core: Added a per processing thread cancellation token that can be checked in user defined processing function, e.g., m_processQueue.CancellationToken.Iscancelled, so that when a timeout occurs, function can exit gracefully.
* GSF.Core: Added ShutdownHandler so ScheduledTask objects can be signaled and disposed of when the application shuts down. Also modified the WeakAction class to be more intuitive.
* GSF.Core: Added a way to implement various optimizations through the SystemSettings config file.
* GSF.Core: Added a new logging method for GSF.ServiceProcess: ServiceHelper.cs This is a first attempt to improve the existing StatusLog.txt and ErrorLog.txt error logging method. The utitlity for viewing these logs is call 'LogFileViewer'.
* GSF.Core: Removed factor of 3 from active and reactive power calculations in GSF.Units.EE.Phasor.

#### GSF PQDIF / EMAX / SEL File Parser Updates
* GSF.SELEventParser: Added ability to parse .cev files.
* GSF.EMAX: Added logic to invalidate timestamps and event groups if there weren't enough bytes in the frame to get their actual values.
* GSF.EMAX: Fixed issues with parsing certain data formats.
* GSF.EMAX: Fixed time zone of corrected timestamps in the EMAX file parser.
* GSF.EMAX: Modified timestamp validation in the parser to flag time errors for binary-encoded decimal digits that are larger than 9.

#### Other GSF Project Updates
* GSF.COMTRADE: Updated parser to accept SEL comtrade files from other instrumentation sources.
* GSF.ServiceProcess: Added overloads to ServiceHelper.UpdateStatus so that logger messages can be bypassed when needed, e.g., to remove duplicate log messages.
* GSF.Historian: Updated 1.0 historian archive writes to not report time-tag exceptions for historical writes that are out of range.
* GSF.PhasorProtocols: Fixed an error during IEEE C37.118 binary frame generation for Second of Century for frame of data received with an invalid timestamp.
* GSF.PhasorProtocols: Updated check for configuration changes to safely ignore any issues with configuration frame generation when comparing received versus cached binary images.
* GSF.TimeSeries.Transport.UI.WPF: [UserControls] Added code to check if frequencyRangeMin > frequencyRangeMax.
* GSF.PhasorProtocols.UI.WPF: [UserControls] Add code to check if frequencyRangeMin > frequencyRangeMax.
* GSF.PhasorProtocols.UI.WPF: Added Code to Validate settings before writing to IsolatedStorage.
* GSF.PhasorProtocols.UI.WPF: Added code to handle users entering negative values of m_numberOfDataPointsToPlot and m_frequencyRangeMin > m_frequencyRangeMax.
* GSF.Security: Added Searchable attribute to applicable model fields.
* GSF.Web: Added Search field to the Users.cshtml and the required code to the SecurityHub for the filterText.
* GSF.Net: Added a timeout parameter to the FtpClient class.
* GSF.Net: Fixed FtpResponse.GetLine() to handle messages without carriage returns.
* LogFileViewer: Improved the ability to filter log messages.
* LogFileViewer: Fixed issue when a filter will still be added even though it was cancelled.
* LogFileViewer: Added some better filtering options.
* LogFileViewer: Cleaned up code for consistency, added icon and proper assembly info.