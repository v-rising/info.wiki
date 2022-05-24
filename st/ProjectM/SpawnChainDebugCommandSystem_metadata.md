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
		File Offset 0x047E3120
		Ram Offset 0x1847e3d20
		Virtual Method Slot: 14

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 17

	Method: SpawnChainDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047E3280
		Ram Offset 0x1847e3e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enable
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DC6FA0
		Ram Offset 0x180dc7ba0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047E31D0
		Ram Offset 0x1847e3dd0
		Virtual Method Slot: 4
