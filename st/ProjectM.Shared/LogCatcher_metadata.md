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
		File Offset 0x00DB8C40
		Ram Offset 0x180db9840
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7AB0
		Ram Offset 0x180db86b0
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
		File Offset 0x00DB88F0
		Ram Offset 0x180db94f0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB8A90
		Ram Offset 0x180db9690
		Virtual Method Slot: 65535

	Method: ResetLog:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB8940
		Ram Offset 0x180db9540
		Virtual Method Slot: 65535

	Method: OnLogMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB8180
		Ram Offset 0x180db8d80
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
		File Offset 0x00DB8B40
		Ram Offset 0x180db9740
		Virtual Method Slot: 65535

	Method: ClientStarted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7A50
		Ram Offset 0x180db8650
		Virtual Method Slot: 65535

	Method: Started:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB8BA0
		Ram Offset 0x180db97a0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
