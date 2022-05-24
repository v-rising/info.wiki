Type: ProjectM.GiveInventoryItemCommandSystem:
	Base Class: 
		ProjectM.ConsoleCommandSystem

	Interfaces:

	Nested Types:
		ProjectM.GiveInventoryItemCommandSystem/<>c__DisplayClass3_0
		ProjectM.GiveInventoryItemCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0

	Field: _SyncedServerDebugSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Allowed_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Allowed_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Initialize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0116F500
		Ram Offset 0x181170100
		Virtual Method Slot: 18

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0116F550
		Ram Offset 0x181170150
		Virtual Method Slot: 14

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x0116ED30
		Ram Offset 0x18116f930
		Virtual Method Slot: 17

	Method: SetupArgumentSuggestions_Items:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116FD60
		Ram Offset 0x181170960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: SetupArgumentSuggestions_ItemSets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116FAA0
		Ram Offset 0x1811706a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: GiveSet:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116EF10
		Ram Offset 0x18116fb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemSet
			Type: System.String
			Default Value: 
	Method: Give:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116F340
		Ram Offset 0x18116ff40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: giveAmount
			Type: System.Int32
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
		File Offset 0x0116F830
		Ram Offset 0x181170430
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAllowed_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011703E0
		Ram Offset 0x181170fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_0000017F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0116F4B0
		Ram Offset 0x1811700b0
		Virtual Method Slot: 65535
