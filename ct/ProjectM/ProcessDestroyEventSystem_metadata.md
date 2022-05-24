Type: ProjectM.ProcessDestroyEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrintState
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LogDestroys
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Method: PrintState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02044410
		Ram Offset 0x182045610
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02043B60
		Ram Offset 0x182044d60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02043C00
		Ram Offset 0x182044e00
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
