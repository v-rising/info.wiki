Type: ProjectM.Shared.StunProcess:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Method: get_ProcessId:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: HasProcessExited:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

	Method: KillProcess:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: arguments
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: dir
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: hidden
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: redirectStandardInput
			Type: System.Boolean
			Default Value: 
	Method: WaitForExit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10

		Parameter 0:
			Name: waitMilliseconds
			Type: System.UInt32
			Default Value: 
	Method: WriteLineStdIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 11

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: GetProcessById:
		Accessibility: Public
		Return Type: ProjectM.Shared.StunProcess
		File Offset 0x00BDCA60
		Ram Offset 0x180bdd660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processId
			Type: System.UInt32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
