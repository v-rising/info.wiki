Type: ProjectM.Shared.StunProcess_MONO:
	Base Class: 
		ProjectM.Shared.StunProcess

	Interfaces:

	Field: _Process
		Type: System.Diagnostics.Process
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_ProcessId:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00BDCD90
		Ram Offset 0x180bdd990
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BDCD60
		Ram Offset 0x180bdd960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: process
			Type: System.Diagnostics.Process
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDCB40
		Ram Offset 0x180bdd740
		Virtual Method Slot: 6

	Method: HasProcessExited:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BDCBD0
		Ram Offset 0x180bdd7d0
		Virtual Method Slot: 7

	Method: KillProcess:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDCBF0
		Ram Offset 0x180bdd7f0
		Virtual Method Slot: 8

	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDCC10
		Ram Offset 0x180bdd810
		Virtual Method Slot: 9

		Parameter 0:
			Name: path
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
		File Offset 0x00BDCD00
		Ram Offset 0x180bdd900
		Virtual Method Slot: 10

		Parameter 0:
			Name: waitMilliseconds
			Type: System.UInt32
			Default Value: 
	Method: WriteLineStdIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDCD20
		Ram Offset 0x180bdd920
		Virtual Method Slot: 11

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: GetProcessById:
		Accessibility: Public
		Return Type: ProjectM.Shared.StunProcess
		File Offset 0x00BDCB60
		Ram Offset 0x180bdd760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processId
			Type: System.UInt32
			Default Value: 