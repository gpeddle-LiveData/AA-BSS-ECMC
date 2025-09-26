# RPA Workflow Analysis: BSS-ECH-Automation

## Overview

Analysis of the VBA-based RPA automation system that interfaces with Oracle Health (Cerner) PowerChart via Citrix. This system performs automated data entry for surgical case documentation.

## Core Architecture

### Main Entry Point
- **Main_PowerChart_Surgery()** - Primary automation entry point
- Handles initialization, daily duties, file cleanup, and main workflow execution
- Includes error handling and reset logic for robust operation

### Communication Layer
- **JSON-RPC API Integration** - Communicates with LiveData systems
- **HTTP Post Requests** - Status updates and job retrieval
- **Message Processing** - Parses incoming JSON data structures

## Identified Workflows

### 1. System Initialization & Management

**WorkflowCommon.bas - Core Infrastructure:**
- `Initialize()` - Sets up automation environment, validates system requirements
- `InitSettingsFromINI()` - Loads configuration from INI files
- `DailyDuties()` - Handles daily log rotation and system maintenance
- `StartHeartbeatMonitor()` / `StopHeartbeatMonitor()` - Process monitoring
- `CleanFiles()` - Archive management for logs and screenshots

### 2. Citrix PowerChart Integration

**WorkflowCitrixPowerChart.bas - Primary UI Automation:**
- `LaunchLoginCitrixPowerChart_Chrome()` - Chrome-based Citrix session management
- `LoginCitrixPowerChart()` - Authentication workflow
- `LogoutAndExitCitrixPowerChart()` - Session cleanup
- `SetLocation()` - Location selection in PowerChart
- `SearchForAndOpenCase()` - Case search and opening workflow
- `CloseCase()` - Case closure workflow

### 3. Data Entry Workflows

**Core Data Entry Functions:**
- `InputCaseTimesData()` - Surgical timing data entry (patient in/out, procedure start/stop, sedation times)
- `InputStaffTimesData()` - Staff timing data (surgeon/assistant in/out times)
- `InputFireRiskData()` - Fire risk assessment data entry
- `InputTimeoutData()` - Surgical timeout verification data
- `InputCaseCommentsData()` - Case documentation comments

**Navigation and UI Control:**
- `NavToEntryArea()` - Navigate to data entry sections
- `ClickToNextBtn()` / `ClickToPrevBtn()` - Section navigation
- `SelectToProcedure()` - Procedure selection via checkbox interaction
- `IsToProcedureChecked()` - Verification of procedure selections

### 4. Message Processing & API Communication

**WorkflowMessages.bas - Data Processing:**
- `ParseAllData()` - Parses incoming JSON job data
- `CreateGetJobApiRequestJson()` - Job request API calls
- `SendStatusMessage()` - Status update transmission
- `CreateOperationJson()` - Operation status structures

**Status Reporting Functions:**
- `GetSearchingForCaseJobStatusJson()` - Case search status
- `GetOpeningCaseJobStatusJson()` - Case opening status
- `GetCaseLockedJobStatusJson()` - Locked case handling
- `GetCaseNotFoundJobStatusJson()` - Case not found errors
- `GetWritingFieldJobStatusJson()` - Field writing progress
- `GetClosingCaseJobStatusJson()` - Case closure status

### 5. Procedure Selection Workflow

**WorkflowSelectToProcedure.bas - Checkbox Management:**
- `SelectToProcedure()` - Automated checkbox selection for procedures
- `IsToProcedureChecked()` - Verification of checkbox states
- `IsToProcMatched()` - String matching for procedure names
- Complex OCR and UI element detection for checkbox interaction

### 6. Error Handling & Recovery

**System Status and Error Management:**
- `SendSystemStatusAPI()` - Error reporting to LiveData
- `CreateSysStatusStructure()` - Error structure creation
- Record locking detection and handling
- Screenshot capture for error documentation
- Automatic retry and recovery mechanisms

## Data Processing Pipeline

### Input Data Structure
The system processes JSON messages containing:
- **caseTimes** - Surgical timing events
- **staffTimes** - Staff presence timing
- **fireRiskAssessment** - Fire safety evaluation
- **timeOut** - Surgical timeout verification
- **comments** - Case documentation notes

### Field Types Processed
1. **Date/Time Fields**: Patient room times, procedure times, sedation times
2. **Yes/No Fields**: Fire risk factors, timeout confirmations
3. **Text Fields**: Comments, procedure names
4. **Multi-select Fields**: Procedure lists, staff assignments

## Technical Integration Points

### Citrix Integration
- **Chrome-based Citrix launcher** for modern browser compatibility
- **Window management** for Citrix session control
- **Registry validation** for optimal performance settings
- **Screen resolution requirements** (minimum 1680x1050)

### LiveData API Integration
- **JSON-RPC 2.0** protocol implementation
- **Heartbeat monitoring** for process health
- **Status reporting** throughout workflow execution
- **Error escalation** and recovery procedures

### UI Automation Technology
- **Content Object Recognition** for UI element identification
- **OCR capabilities** for text recognition
- **Checkbox detection** and interaction
- **Form navigation** and data entry

## Workflow Execution Sequence

1. **System Startup**: Initialize, validate environment, start monitoring
2. **Job Retrieval**: Poll LiveData for new case processing jobs
3. **Citrix Launch**: Establish PowerChart session via Chrome/Citrix
4. **Case Search**: Locate and open specified surgical case
5. **Data Entry**: Process each data section in order based on message content
6. **Verification**: Confirm data entry completion and accuracy
7. **Case Closure**: Save and close case documentation
8. **Status Reporting**: Update LiveData with completion status
9. **Session Cleanup**: Logout and prepare for next job

## Key Complexity Factors

### High Complexity Elements
- **Dynamic UI Recognition** - PowerChart interface variations across sites
- **Citrix Session Management** - Remote desktop stability and performance
- **Multi-step Data Entry** - Complex form navigation and field dependencies
- **Error Recovery** - Handling locked records, network issues, UI changes

### Medium Complexity Elements
- **JSON Message Processing** - Structured data parsing and validation
- **API Communication** - Status reporting and job management
- **File Management** - Log rotation, archiving, and cleanup

### Lower Complexity Elements
- **Configuration Management** - INI file processing
- **Basic UI Interactions** - Click, type, navigation operations

This RPA system represents a comprehensive automation solution requiring expertise in VBA development, Citrix integration, OCR technology, and healthcare workflow understanding.