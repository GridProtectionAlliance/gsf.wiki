[<img src ="https://gridprotectionalliance.org/images/gpa-smalllock.png" align="right">](https://gridprotectionalliance.org)
## Grid Solutions Framework (GSF) Time-Series Library (TSL) Adapter List

* [Adapter Overview](#adapter-overview)
* [Helpful Adapter Links](#helpful-adapter-links)
* [Computational Adapters](#computational-adapters)
* [Dynamic Calculator Adapters](#dynamic-calculator-adapters)
* [Phasor Protocol Adapters](#phasor-protocol-adapters)
* [Testing Adapters](#testing-adapters)
* [Database / Historian Adapters](#database--historian-adapters)
* [Data Quality Monitoring Adapters](#data-quality-monitoring-adapters)
* [File Operation Adapters](#file-operation-adapters)
* [Publish / Subscribe Adapters](#publish--subscribe-adapters)
* [Additional Adapters](#additional-adapters)

* * *

Adapter Overview
----------------

The [time-series data processing library](https://gridprotectionalliance.org/docs/products/gsf/tsl-components-2015.pdf) (TSL) in the [Grid Solutions Framework](https://github.com/GridProtectionAlliance/gsf/) is a core collection of classes used to manage, process and respond to dynamic changes in fast moving streaming time-series data in real-time. TSL components allow applications to be architected as measurement routing systems. Any application can host the library which will allow the application to become a "measurement router" that can host any of the TSL's pluggable adapters. More information about the time-series adapters that are available as part of the Grid Solutions Framework can be found in the [online adapter documentation](https://www.gridprotectionalliance.org/NightlyBuilds/GridSolutionsFramework/Help/Adapters/).

The [openPDC](https://gridprotectionalliance.org/phasor-PDC.html), [SIEGate](https://gridprotectionalliance.org/phasor-SIEGate.html), and [openHistorian](https://gridprotectionalliance.org/phasor-Historian.html) are examples of projects based on the [TSL](https://gridprotectionalliance.org/adapter-overview.html). To build a time-series application that can use any of these adapters, or other custom adapters built on the TSL, see the [Project Alpha](https://github.com/gridprotectionalliance/projectalpha) GitHub site and some simple steps on [building a time-series library project](https://sway.office.com/1k26ACsHhV97nLIG?ref=Link).

-----------------

The time-series adapter library can be molded to route measurements in any fashion, but the system defines three fundamental measurement processing categorizations to kick start most any time-series processing architecture; these are the **Input**, **Action** and **Output** interface adapters - plus, a recent addition called **Filter**. These base level adapters are called Iaon Adapters (pronounced "yo-wan" if you want to speak it). Each adapter type performs a basic time-series data operation:

_**Input Adapters**_: Used to "map" measurements from a data source, i.e., assign a timestamp and an ID to measured values parsed from a stream of data. New measurements are presented to the system by calling `void OnNewMeasurements(ICollection<IMeasurement> measurements)` method.  
  
_Interface_: `IInputAdapter`, _base class_: `InputAdapterBase`

_**Action Adapters**_: Commonly used to filter and sort measurements by time allowing adapter to take an action, e.g., a calculation, on a synchronized set of data provided in the abstract `void PublishFrame(IFrame frame, int index)` method. The `frame` parameter contains a collection of measurements with correlated timestamps. If the action causes the creation of new measurements, new measurements are presented to the system by calling `void OnNewMeasurements(ICollection<IMeasurement> measurements)` method.  
  
_Interface_: `IActionAdapter`, _base class_: `ActionAdapterBase`  
  
The common use case for an action adapter is to sort incoming measurements by time. However, for other use cases where the burden of sorting is unneeded, another type of _action_ adapter exists called a Facile Action Adapter which simply provides measurements as they arrive for any kind of unsorted type processing with a base class called the `FacileActionAdapterBase`.

_**Output Adapters**_: Used to queue measurements for processing, without sorting. Queued measurements are presented to the adapter for processing via the `void ProcessMeasurements(IMeasurement[] measurements)` method. If measurements continue to build up in memory and are not processed in a timely manner they will be removed from the queue as protective measure to prevent catastrophic out-of-memory failures. Since output adapters are used to archive data, this is often the slowest part in the system as disks tend to be a bottleneck. Outputs can optionally be set to filter based on a measurement's defined `Source` property which allows multiple outputs to be targeted to several different distributed outputs, helping large systems to stay ahead of the incoming data stream.  
  
_Interface_: `IOutputAdapter`, _base class_: `OutputAdapterBase`

_**Filter Adapters**_: Used to apply global pre-processing and filtering to all incoming measurements. All measurements arriving from _Input Adapters_ will be provided to each defined filter adapter, in the configured filter order. All measurement values, including timestamps, flags and data can be adjusted as appropriate - or the measurement can be excluded entirely from further processing. The modified measurements that should proceed with Iaon processing are presented to the adapter via the `void ProcessMeasurements(IEnumerable<IMeasurement> measurements)` method. For exlusion of measurements from further processing, filter adapters should override the `void HandleNewMeasurements(ICollection<IMeasurement> measurements)` method.  
  
_Interface_: `IFilterAdapter`, _base class_: `FilterAdapterBase`  
  
As this can be an invasive type of processing, its use should be very judicious, however, valid use cases include pre-processing of data value quality to assign a richer set of state flags for each measurement before proceeding with further, normal Iaon processing.

_**Collection Adapters**_: In addition to individual _input_, _action_, and _output_ adapters, there are also independent adapter collections acting as a containers for multiple adapters yet are exposed to the Iaon system as a single adapter from an input / output measurement perspective. These adapters request as input the set of desired input measurements for all the adapters in the collection and/or expose as output the set of possible cumulative output measurements for all the adapters in the collection. Normally these collection-based adapters will internally mange routing input measurements to each of the adapters in the collection, as appropriate. There are base classes for these types of collection-based adapters as follows:

* _**Input Collection Adapters**_: _Interface_: `IIndependentAdapterManager`, _base class_: `IndependentInputAdapterManagerBase`
* _**Action Collection Adapters**_: _Interface_: `IIndependentAdapterManager`, _base class_: `IndependentActionAdapterManagerBase`
* _**Output Collection Adapters**_: _Interface_: `IIndependentAdapterManager`, _base class_: `IndependentOutputAdapterManagerBase`

An example of this kind of adapter is the [Bulk Sequence Calculator](https://github.com/GridProtectionAlliance/gsf/blob/master/Source/Libraries/Adapters/PowerCalculations/BulkSequenceCalculator.cs). This collection-based adapter creates multiple instances of the single [Sequence Calculator](https://github.com/GridProtectionAlliance/gsf/blob/master/Source/Libraries/Adapters/PowerCalculations/SequenceCalculator.cs) adapter, one for each available set of configured inputs.

## Helpful Adapter Links

* [Time-Series Library Overview](https://gridprotectionalliance.org/docs/products/gsf/tsl-components-2015.pdf)
* [Common Adapter Connection String Parameters](https://github.com/GridProtectionAlliance/openPDC/blob/master/Source/Documentation/wiki/Connection_Strings.md)
* [Syntax for Input / Output Measurements](https://github.com/GridProtectionAlliance/openPDC/blob/master/Source/Documentation/wiki/Connection_Strings.md#syntax-for-inputmeasurementkeys-and-outputmeasurements)
* [Filter Expressions (per GSF docs)](https://github.com/GridProtectionAlliance/gsf/blob/master/Source/Documentation/FilterExpressions.md)
* [Filter Expressions (per STTP docs)](https://sttp.github.io/documentation/filter-expressions/#filter-expressions)
* [Creating a Custom Adapter](https://github.com/GridProtectionAlliance/openPDC/blob/master/Source/Documentation/wiki/Developers_Custom_Adapters.md)
* [Custom Adapter Creation Examples](https://github.com/GridProtectionAlliance/openPDC/blob/master/Source/Documentation/wiki/Developers_Two_Custom_Adapter_Examples.md)
* [TLS Adapter Coding Help Documentation](https://www.gridprotectionalliance.org/NightlyBuilds/GridSolutionsFramework/Help/)

* * *

Computational Adapters
----------------------

The following computational adapters have been developed over the years by GPA for processing real-time streaming synchrophasor data. All adapters are included with all GPA time-series products, e.g., openPDC and openHistorian.

Some recently added adapters, e.g., the Bulk Sequence Calculator, will auto-configure itself, creating output measurements as needed based on existing configuration.

* [**Angle Difference**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) calculates an angle difference from time-series inputs taking into account wrapping
* [**Average Frequency (area)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) calculates an average frequency from validated time-series inputs
* [**Average Frequency (one second)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/OneSecondFrequencyAverager) - (_**action**_) calculates average of the input frequencies over each full second
* [**Frequency Excursion**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations/EventDetection) - (_**action**_) detects a frequency excursion from a configured set of time-series inputs
* [**Impedance**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) calculates impedance outputs from a configured set of time-series inputs
* [**Loss-of-Field**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations/EventDetection) - (_**action**_) detects loss-of-field from a configured set of time-series inputs
* [**Power**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) calculates a single set of P/Q/S values from configured time-series inputs
* [**Power (bulk)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations/PowerMultiCalculator) - (_**action-collection**_) calculates bulk P/Q/S values based on configured phasor mappings from time-series inputs
* [**Power Stability**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) calculates a standard deviation of power useful simple oscillation detection from time-series inputs
* [**Reference Angle**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) creates a virtual angle from several time-series input angles that can be used as a reference angle
* [**Reference Magnitude**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) creates a virtual reference angle magnitude from several time-series input magnitudes
* [**Sequence Values**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action**_) calculates a single set of sequence values (+/-/0) from configured time-series inputs
* [**Sequence Values (bulk)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PowerCalculations) - (_**action-collection**_) uses to calculate bulk sequence values (+/-/0) based on system configuration

* * *

Dynamic Calculator Adapters
---------------------------

The dynamic calculation adapters are used to process expressions using the [Fast Lightweight Expression Evaluator (FLEE)](https://github.com/mparlak/Flee).

In the case of the database and e-mail notification adapters, the format will be to create a boolean expression based on incoming time-series measurements such that when the expression evaluates to `True`, the database operation will execute or the e-mail notification will be sent.

See the following documentation on FLEE expressions: [Flee wiki examples](https://github.com/mparlak/Flee/wiki/Examples)

* [**Email Notification**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DynamicCalculator) - (_**action**_) sends an e-mail when time-series values trigger a Boolean expression as `True`
* [**Dynamic Calculator**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DynamicCalculator) - (_**action**_) produces a new time-series value based on a user equation (expression) from time-series inputs
* [**Database Notification**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DynamicCalculator) - (_**action**_) executes a database operation when time-series values trigger a Boolean expression as `True`

* * *

Phasor Protocol Adapters
------------------------

The following phasor protocol adapters form the foundation of allowing a time-series application to consume, produce and operate on streaming synchorphasor data from a measurement perspective. Mapping of frames of synchrophasor data to and from measurements happens in the Phasor Measurement Mapper and the Base Concentration Adapter, both of which operate on most any synchorphasor protocol, e.g., IEEE C37.118.

* [**Base Calculation Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters) - (_**action**_) used as a base adapter to maps phasor signal types for any common phasor-based action adapter
* [**Base Concentration Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters) - (_**action**_) used as a base adapter for any common phasor protocol to create a concentrated output stream
* [**BPA PDC Output Stream**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters/BpaPdcStream) - (_**action**_) takes time-series values and create a BPA PDC based output stream
* [**IEEE C37.118 Output Stream**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters/IeeeC37_118) - (_**action**_) takes time-series values and create an IEEE C37.118 based output stream
* [**IEEE C37.118 Services**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters) - (_**facile-action**_) handles common phasor operations, such as requesting a config frame
* [**IEC 61850 Output Stream**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters/Iec61850_90_5) - (_**action**_) takes time-series values and create an IEC 61850-90-5 based output stream
* [**Phasor Measurement Mapper**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PhasorProtocolAdapters) - (_**action**_) maps phasor protocol values to time-series measurements from any source phasor device

* * *


Testing Adapters
----------------

The testing adapters are available to developers and users experimenting with time-series framework to produce various kinds of data feeds for the purposes of scaling a system for stress testing or validating adapter development under various conditions. The adapters also include a time-synchronization adapter that will take incoming data, e.g., from a GPS-time synchronized PMU, and use the incoming data to set the local clock -- this is useful for computers in lab environments where hardware clock synchronization options many not be available and NTP based-synchronization options are not accurate enough.

* [**Monatonic Value Generator**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**input**_) creates slowing incrementing random time-series input values
* [**Random Input Values**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**input**_) creates random time-series input values
* [**Random Values as Frames**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**input**_) creates random time-synchronized time-series input values
* [**Set Input Flags**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**filter**_) updates flags for any incoming time-series input values
* [**Synchronize Local Clock**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**facile-action**_) synchronizes the local clock based on timestamps of specified time-series input values
* [**Virtual Action Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**action**_) creates a virtual action adapter for testing purposes
* [**Virtual Input Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**input**_) creates a virtual input adapter for testing purposes
* [**Virtual Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/TestingAdapters) - (_**output**_) creates a virtual output adapter for testing purposes

* * *


Database / Historian Adapters
-----------------------------

These adapters provide production quality connectivity options to commericial historians, e.g., OSIsoft PI and eDNA, as well as providing options to push data into RDBMS and time-series databases. Do keep in mind that the time-series framework combined with high-volume, streaming synchrophasor data can quickly overwhelm these types of data archive systems. If you are experimenting with time-series archival systems, we suggest you take a look at GPA's [openHistorian 2.0](https://www.gridprotectionalliance.org/productsPhasor.asp#Historian) which was explicitly designed for this kind of high-speed data.

* [**ADO Input Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/AdoAdapters) - (_**input**_) used to import time-series values from any RDBMS
* [**ADO Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/AdoAdapters) - (_**output**_) used to export time-series values to any RDBMS
* [**MySQL Input Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/MySqlAdapters) - (_**input**_) used to import time-series values from a MySQL database
* [**MySQL Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/MySqlAdapters) - (_**output**_) used to export time-series values from a MySQL database
* [**InfluxDB Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/InfluxDBAdapters) - (_**output**_) used to export time-series values to an InfluxDB instance
* [**Kafka Time-series Consumer**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/Kafka) - (_**input**_) used to import time-series values from a Kafka database
* [**Kafka Time-series Producer**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/Kafka) - (_**output**_) used to export time-series values to a Kafka database
* [**eDNA Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/eDNAAdapters) - (_**output**_) used to synchronize metadata and export time-series data to an eDNA historian instance
* [**PI Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PIAdapters) - (_**output**_) used to synchronize metadata and export time-series values to OSI-PI historian instance
* [**PI Input Adapters (PB)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PIAdapters) - (_**input**_) used to import historical time-series values, e.g., for play-back, from an OSI-PI historian instance
* [**PI Input Adapters (RT)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/PIAdapters) - (_**input**_) used to import real-time (on-change) time-series values from an OSI-PI historian instnace
* [**OH 1.0 Input Adapter (Local)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/HistorianAdapters) - (_**input**_) used to import time-series data from a local (file set) instance of the openHistorian v1.0
* [**OH 1.0 Output Adapter (Local)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/HistorianAdapters) - (_**output**_) used to export time-series data to a local (file set) instance of the openHistorian v1.0
* [**OH 1.0 Input Adapter (Remote)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/HistorianAdapters) - (_**input**_) used to import time-series data from a remote (socket) instance of the openHistorian v1.0
* [**OH 1.0 Output Adapter (Remote)**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/HistorianAdapters) - (_**output**_) used to export time-series data to a remote (socket) instance of the openHistorian v1.0
* [**Archivist Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/ArchivistAdapters) - (_**output**_) used to export time-series data to the Archivist historian

* * *


Data Quality Monitoring Adapters
--------------------------------

Products like the [openPDC](https://www.gridprotectionalliance.org/productsPhasor.asp#PDC) use the data quality adapters to monitor and alarm on data quality issues in streaming time-series data, covering a variety of common quality issues with streaming data, e.g., data flat-line scenarios (i.e., streaming but value is fixed) and out-of-range issues.

* [**Alarm Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DataQualityMonitoring) - (_**facile-action**_) used generate alarms based on time-series data
* [**Alarm State Flagger**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DataQualityMonitoring) - (_**filter**_) used to generate new measurement quality flags based on alarm states
* [**Best Value Selector**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DataQualityMonitoring) - (_**action**_) used to produces a new signal by selecting the best values from a time-series values
* [**Flatline Test**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DataQualityMonitoring) - (_**action**_) used test time-series values to determine if values have flat-lined
* [**Range Test**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DataQualityMonitoring) - (_**action**_) used test time-series values to determine if values satisfy a range condition
* [**State Flags Transfer Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DataQualityMonitoring) - (_**filter**_) used to transfers flags to / from time-series values
* [**Device Statistic Adapters**](https://github.com/gridprotectionalliance/    ) - (_**facile-action**_) used to monitor and report device alarm states based on time-series input values

* * *


File Operation Adapters
-----------------------

Time-series operations as it relates to files include options for reading and writing values that can be mapped to measurements in the GSF [Time-Series Library](https://www.gridprotectionalliance.org/technology.asp#TSL). Existing options include an ICCP style adapter which will drop a file periodically with a configured set of measurements in a format consumable by many ICCP systems in use with SCADA deployments, providing a simple way to get calculations or other external time-series data into SCADA.

* [**COMTRADE File Exporter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/DeviceStatAdapters) - (_**action**_) used to export time-series values to COMTRADE file
* [**ICCP File Exporter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/ICCPExport) - (_**action**_) used to save time-series data a file suitable for ICCP import / SCADA
* [**CSV Export Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/CsvAdapters) - (_**output**_) exports time-series values to CSV files on a schedule with a fixed format of `Timestamp,ID,Value`
* [**CSV Import Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/CsvAdapters) - (_**input**_) imports time-series values from CSV files on a schedule and fixed format of `Timestamp,ID,Value`
* [**CSV Input Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/CsvAdapters) - (_**input**_) imports time-series values from CSV files in highly-customizable fashion with column mappings
* [**CSV Output Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/CsvAdapters) - (_**output**_) exports time-series values to a CSV formated: `Signal ID,Measurement Key,Timestamp,Value`
* [**File Block Reader**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/FileAdapters) - (_**facile-action**_) used to read and transport file data via time-series framework (e.g., over STTP)
* [**File Block Writer**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/FileAdapters) - (_**output**_) used to receive and write file data via time-series framework (e.g., over STTP)
* [**EPRI File Exporter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/EpriExport) - (_**action**_) used to export calculated time-series values to formats used by EPRI analysis applications
* [**EPRI File Importer**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/EpriExport) - (_**input**_) used to import calculated time-series values from formats used by EPRI analysis applications
* [**EPRI Metric Importer**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/EpriExport) - (_**input**_) used to import time-series statistic values from formats used by EPRI analysis applications
* [**FTP Reader**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/FtpAdapters) - (_**facile-action**_) used to read and download files using FTP
* [**Metadata Export**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/MetadataAdapters) - (_**facile-action**_) exports system metadata to a file for transport as time-series data chunks (e.g., over STTP)
* [**Metadata Import**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/MetadataAdapters) - (_**facile-action**_) imports system metadata from a file-based transport as time-series data chunks (e.g., over STTP)

* * *


Publish / Subscribe Adapters
----------------------------

The following adapters are used to transffer streaming data using publish-subscribe data transfer protocols that have been optimized for exchanging streaming time series style data, such as synchrophasor data that is used in the electric power industry, over Internet Protocol (IP). The protocols, e.g., [STTP/IEEE 2664](https://github.com/sttp), support transferring both real-time and historical time series data at full or down-sampled resolutions. These types of protocols have benefits that are realized at scale when multiplexing very large numbers of time series data points at high speed, such as, hundreds of times per second per data point.

Ideal use cases for protocols like STTP include those that need to securely exchange large numbers of continuously measured data. See the [GPA overview of STTP](https://www.gridprotectionalliance.org/technology.asp#STTP) for more detail.

* [**STTP (IEEE 2664) Publisher**](https://github.com/sttp/gsfapi) - (_**action-collection**_) used to publish time-series data using the Streaming Telemetry Transport Protocol
* [**STTP (IEEE 2664) Subscriber**](https://github.com/sttp/gsfapi) - (_**input**_) used to subscribe to time-series data using the Streaming Telemetry Transport Protocol
* [**GEP Publisher**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/GSF.TimeSeries/Transport) - (_**action-collection**_) used to publish time-series data using the Gateway Exchange Protocol
* [**GEP Subscriber**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/GSF.TimeSeries/Transport) - (_**input**_) used to subscribe to time-series data using the Gateway Exchange Protocol

* * *

Additional Adapters
-------------------

The remaining adapters include various options for processing time-series data, including receiving time-series measurements from DNP3 and Modbus.

* [**Azure Event Hub**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/AzureEventHubAdapters) - (_**output**_) exports time-series values to an Azure event hub for cloud based analysis
* [**DNP3**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/Dnp3Adapters) - (_**input**_) used to import time-series values from a DNP3 data source
* [**Modbus Poller**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/ModbusAdapters) - (_**input**_) import time-series values from a Modbus data source
* [**WAV Audio Input Adapter**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/WavInputAdapter) - (_**input**_) used to read audio data from a WAV file for export as time-series data
* [**Audio Input Adapters**](https://github.com/gridprotectionalliance/gsf/tree/master/Source/Libraries/Adapters/AudioAdapters) - (_**input**_) used to sample audio data from a microphone for export as time-series data
