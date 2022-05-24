Type: ProjectM.SpawnChainDebugCommandSystem:
	Base Class: 
		ProjectM.ConsoleCommandSystem

	Interfaces:

	Field: _SingletonEntityQuery_SpawnChainDebugEnabled_32
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E28D30
		Ram Offset 0x181e29f30
		Virtual Method Slot: 14

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 17

	Method: SpawnChainDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E28E90
		Ram Offset 0x181e2a090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enable
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E29050
		Ram Offset 0x181e2a250
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E28DE0
		Ram Offset 0x181e29fe0
		Virtual Method Slot: 4
