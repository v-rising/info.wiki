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
		File Offset 0x022C04B0
		Ram Offset 0x1822c16b0
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CA6D70
		Ram Offset 0x180ca7f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: process
			Type: System.Diagnostics.Process
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0290
		Ram Offset 0x1822c1490
		Virtual Method Slot: 6

	Method: HasProcessExited:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022C0320
		Ram Offset 0x1822c1520
		Virtual Method Slot: 7

	Method: KillProcess:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0340
		Ram Offset 0x1822c1540
		Virtual Method Slot: 8

	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0360
		Ram Offset 0x1822c1560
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
		File Offset 0x022C0450
		Ram Offset 0x1822c1650
		Virtual Method Slot: 10

		Parameter 0:
			Name: waitMilliseconds
			Type: System.UInt32
			Default Value: 
	Method: WriteLineStdIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0470
		Ram Offset 0x1822c1670
		Virtual Method Slot: 11

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: GetProcessById:
		Accessibility: Public
		Return Type: ProjectM.Shared.StunProcess
		File Offset 0x022C02B0
		Ram Offset 0x1822c14b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processId
			Type: System.UInt32
			Default Value: 