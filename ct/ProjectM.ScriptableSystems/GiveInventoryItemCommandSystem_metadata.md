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
		File Offset 0x02A4E240
		Ram Offset 0x182a4f440
		Virtual Method Slot: 18

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A4E290
		Ram Offset 0x182a4f490
		Virtual Method Slot: 14

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x02A4DA70
		Ram Offset 0x182a4ec70
		Virtual Method Slot: 17

	Method: SetupArgumentSuggestions_Items:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4EAA0
		Ram Offset 0x182a4fca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: SetupArgumentSuggestions_ItemSets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4E7E0
		Ram Offset 0x182a4f9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: GiveSet:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4DC50
		Ram Offset 0x182a4ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemSet
			Type: System.String
			Default Value: 
	Method: Give:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A4E080
		Ram Offset 0x182a4f280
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
		File Offset 0x01E29050
		Ram Offset 0x181e2a250
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A4E570
		Ram Offset 0x182a4f770
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAllowed_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A4F120
		Ram Offset 0x182a50320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_0000017F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A4E1F0
		Ram Offset 0x182a4f3f0
		Virtual Method Slot: 65535
