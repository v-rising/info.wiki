Type: ProjectM.LogCatcher:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.LogCatcher/LogData
		ProjectM.LogCatcher/Options

	Static Field: _ServerStarted
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: CUSTOM_LOG_NAME
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: custom

	Static Field: _ClientStarted
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Static Field: _FirstError
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _Data
		Type: ProjectM.LogCatcher/LogData
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _LogFile
		Type: System.IO.StreamWriter
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: _PrevLogLine
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: _RepeatCounter
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: _PrevHour
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Static Field: _Options
		Type: ProjectM.LogCatcher/Options
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_Data:
		Accessibility: Public
		Return Type: ProjectM.LogCatcher/LogData
		File Offset 0x025925E0
		Ram Offset 0x1825937e0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02591450
		Ram Offset 0x182592650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: ProjectM.LogCatcher/Options
			Default Value: 
		Parameter 1:
			Name: customLogName
			Type: System.String
			Default Value: custom
	Method: OnQuit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592290
		Ram Offset 0x182593490
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592430
		Ram Offset 0x182593630
		Virtual Method Slot: 65535

	Method: ResetLog:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025922E0
		Ram Offset 0x1825934e0
		Virtual Method Slot: 65535

	Method: OnLogMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02591B20
		Ram Offset 0x182592d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logLine
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: stackTrace
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: UnityEngine.LogType
			Default Value: 
	Method: ServerStarted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025924E0
		Ram Offset 0x1825936e0
		Virtual Method Slot: 65535

	Method: ClientStarted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025913F0
		Ram Offset 0x1825925f0
		Virtual Method Slot: 65535

	Method: Started:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592540
		Ram Offset 0x182593740
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
