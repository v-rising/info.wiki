Type: ProjectM.Gameplay.Systems.OpenDoorsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0
		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors

	Field: _CollisionDetectionSystem
		Type: ProjectM.CollisionDetectionSystem_Server
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CloseDoors_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>CloseDoors_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OpenDoors_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OpenDoors_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CDCEA0
		Ram Offset 0x180cddaa0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CDCF00
		Ram Offset 0x180cddb00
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
		File Offset 0x00CDCB30
		Ram Offset 0x180cdd730
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCloseDoors_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CDD1E0
		Ram Offset 0x180cddde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOpenDoors_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CDD3B0
		Ram Offset 0x180cddfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CloseDoors_RunWithoutJobSystem_000015A5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CDCA90
		Ram Offset 0x180cdd690
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OpenDoors_RunWithoutJobSystem_000015AE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CDCAE0
		Ram Offset 0x180cdd6e0
		Virtual Method Slot: 65535
