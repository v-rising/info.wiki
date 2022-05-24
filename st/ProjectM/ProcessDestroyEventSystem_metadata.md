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
		File Offset 0x04568550
		Ram Offset 0x184569150
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04821270
		Ram Offset 0x184821e70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04821310
		Ram Offset 0x184821f10
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
