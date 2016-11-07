[GSF Time-Series Library Updates](#gsf-time-series-library-updates)  
[GSF Core Updates](#gsf-core-updates)  
[GSF Web Updates](#gsf-web-updates)  
[GSF PQDIF / EMAX / SEL File Parser Updates](#gsf-pqdif--emax--sel-file-parser-updates)  
[Other GSF Project Updates](#other-gsf-project-updates)  

#### GSF Time-Series Library Updates
* GSF.TimeSeries: Added overloads to ServiceHostBase.DisplayStatusMessage so that messages being relayed to ServiceHelper can be bypassed when needed.
* GSF.TimeSeries: Fixed a race condition that could cause the system to become unresponsive when a GEP client disconnects.
* GSF.TimeSeries: Added MeasurementReportingInterval to data publisher primary configuration settings to control reporting interval of connected client subscribers.
* GSF.TimeSeries: Created a lookup cache for the main DataSet so dictionary based lookups can occur for metadata. Improved Load Times for input adapters and OGE from 160 seconds to less than 1 second. Also added some other optimizations to experiment with.
* GSF.TimeSeries: Fixed a bug in the HighLatencyLowCpu routing table.
* GSF.TimeSeries: Added a SystemSetting that allows the use of the new RouteMappingHighLatencyLowCpu routing method. You can consider this routing method if you have high CPU utilization and do not have many cascading dependencies. This method adds mandatory wait times in the routing table so multiple frames can be routed together intead of one frame at a time.

#### GSF Core Updates
* GSF.Core: Added some comments.
* GSF.Core: Added ShutdownHandler so ScheduledTask objects can be signaled and disposed of when the application shuts down. Also modified the WeakAction class to be more intuitive.
* GSF.Core: Added a per processing thread cancellation token that can be checked in user defined processing function, e.g., m_processQueue.CancellationToken.Iscancelled, so that when a timeout occurs, function can exit gracefully.
* GSF.Core: Fixed some issues with the logger causing a fatal crash if used within a COM module.
* Renamed GSF.Core.CLR.SharedProject to GSF.Core.Shared
* GSF.Core: Converted StringExtensions to a static partial class and renamed StringExtensionsOverload back to StringExtensions.
* Updated local paths, files names and references to GSF.Code.Shared
* GSF.Core: Moved the routing optimization to OptimizationOptions.cs. Fixed some minor bugs.
* GSF.Core: Updated release mode to include conditional code compilation symbol for DNF46.
PhasorProtocolAdapters: Fixed issue in concentrator output streams where phasors were being reordered if a cell had 10 or more phasors.
* GSF.Core: Moved classes and methods to GSF.Core.CLR.SharedProject so that they can be included in the GSF.Core.SqlClr library.
* GSF.Core.SqlClr: Updated GSF.Core.Register.sql to apply PERMISSION_SET = UNSAFE to the assembly.
* GSF.Core: Added a way to implement various optimizations through the SystemSettings config file.
* GSF.Core: Moved a substantial amount of code to the GSF.Core Shared Project so it could be included in the GSF.Core.SqlClr project and compile. This is to fix an issue with openHistorian SqlClr implementation.
* GSF.Core: Added a new logging method for GSF.ServiceProcess: ServiceHelper.cs This is a first attempt to improve the existing StatusLog.txt and ErrorLog.txt error logging method. The utitlity for viewing these logs is call 'Log Viewer.'
* GSF.Core: Removed factor of 3 from active and reactive power calculations in GSF.Units.EE.Phasor.

#### GSF Web Updates
* GSF.Net: Added a timeout parameter to the FtpClient class.
* GSF.Web: Changed GSF.StringExtenstions.ToSingular in the pagedviewmodel.cshtml to GSF.StringExtensionsOverload.ToSingular because GSF.StringExtensions.ToSingular no longer exists.
* GSF.Web: Added Search field to the Users.cshtml and the required code to the SecurityHub for the filterText.
* GSF.Net: Fixed FtpResponse.GetLine() to handle messages without carriage returns.

#### GSF PQDIF / EMAX / SEL File Parser Updates
* GSF.SELEventParser: Added ability to parse .cev files.
* GSF.Comtrade: Updated parser to accept SEL comtrade files from Southern Company's instrumentation.
* GSF.EMAX: Added logic to invalidate timestamps and event groups if there weren't enough bytes in the frame to get their actual values.
* GSF.EMAX: Fixed issues with parsing certain data formats.
* GSF.EMAX: Fixed time zone of corrected timestamps in the EMAX file parser.
* GSF.EMAX: Modified timestamp validation in the parser to flag time errors for binary-encoded decimal digits that are larger than 9.

#### Other GSF Project Updates
* Enabled release mode code analysis on most major projects in solution.
* Cleaned up analysis code, removed more warnings, removed x86 platform targets and parallel 4.5.2 projects.
* Globally applied "nameof" operations and proper ordering of keyword modifiers where applicable.
Removed remaining build warnings.
* GSF.ServiceProcess: Added overloads to ServiceHelper.UpdateStatus so that logger messages can be bypassed when needed, e.g., to remove duplicate log messages.
* GSF: Updated NOTICE file to include updates for portions of DotNetZip that were included for the GSF.Diagnostics logging classes.
* PowerCalculations: Updated impedance calculator validations.
* LogFileViewer: Fixed issue when a filter will still be added even though it was cancelled.
* LogFileViewer: Added some better filtering options.
* LogFileViewer: Cleaned up code for consistency, added icon and proper assembly info.
* GSF.PhasorProtocols\UI\WPF\UserControls: Add code to check if frequencyRangeMin > frequencyRangeMax.
* GSF.TimeSeries\Transport\UI\WPF\UserControls: Added code to check if frequencyRangeMin > frequencyRangeMax.
* GSF.PhasorProtocols.UI.WPF: Uncommented code I had commented out for testing purposes.
* GSF.PhasorProtocols.UI.WPF: Added Code to Validate settings before writing to IsolatedStorage.
* GSF.PhasorProtocols.UI.WPF: Added code to handle users entering negative values of m_numberOfDataPointsToPlot and m_frequencyRangeMin > m_frequencyRangeMax.
* PowerCalculations: (1) Fixed impedance calculations and added polar based outputs, (2) improved angle difference calculations.
* Log Viewer: Improved the ability to filter log messages.
* Moved 'Log Viewer' project to the Tools folder and modified its build location.
* GSF.Security: Added Searchable attribute to applicable model fields.
* PowerCalculators: Updated comments for Impedance Calculator.
* PowerCalculations: Added calculators for wrapping angle difference and line impedance with resistance, reactance, conductance and susceptance results.