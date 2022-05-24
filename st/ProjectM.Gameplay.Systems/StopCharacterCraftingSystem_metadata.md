Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/<>c__DisplayClass3_0
		ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StopCharacterCraftItemEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>StopCharacterCraftingJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>StopCharacterCraftingJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B83D20
		Ram Offset 0x180b84920
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B83D80
		Ram Offset 0x180b84980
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
		File Offset 0x00B83B50
		Ram Offset 0x180b84750
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForStopCharacterCraftingJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B83F20
		Ram Offset 0x180b84b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 