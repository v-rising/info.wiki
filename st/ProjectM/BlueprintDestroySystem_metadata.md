Type: ProjectM.BlueprintDestroySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0
		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>BlueprintDismantleSequences_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>BlueprintDismantleSequences_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>BlueprintDestroySequences_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>BlueprintDestroySequences_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047BA100
		Ram Offset 0x1847bad00
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047BA160
		Ram Offset 0x1847bad60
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
		File Offset 0x047B9CF0
		Ram Offset 0x1847ba8f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForBlueprintDismantleSequences_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047BAA70
		Ram Offset 0x1847bb670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForBlueprintDestroySequences_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047BA8A0
		Ram Offset 0x1847bb4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_BlueprintDismantleSequences_RunWithoutJobSystem_00000481$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B9CA0
		Ram Offset 0x1847ba8a0
		Virtual Method Slot: 65535
