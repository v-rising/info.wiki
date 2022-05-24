Type: CritterGroupSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		CritterGroupSystem/CritterSpawnTransform
		CritterGroupSystem/CritterDespawnData
		CritterGroupSystem/<>c__DisplayClass7_0
		CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
		CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
		CritterGroupSystem/<>c__DisplayClass_DestroyCritters

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Archetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PlayerPosQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>ToggleActiveCritterGroups_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>ToggleActiveCritterGroups_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>UpdateCritterGroups_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>UpdateCritterGroups_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>DestroyCritters_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>DestroyCritters_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AD8FE0
		Ram Offset 0x182ada1e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AD9210
		Ram Offset 0x182ada410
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
		File Offset 0x02AD8940
		Ram Offset 0x182ad9b40
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForToggleActiveCritterGroups_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADA480
		Ram Offset 0x182adb680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCritterGroups_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADA610
		Ram Offset 0x182adb810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroyCritters_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02ADA2F0
		Ram Offset 0x182adb4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ToggleActiveCritterGroups_RunWithoutJobSystem_00000053$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD88A0
		Ram Offset 0x182ad9aa0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateCritterGroups_RunWithoutJobSystem_0000005C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD88F0
		Ram Offset 0x182ad9af0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DestroyCritters_RunWithoutJobSystem_00000065$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD8850
		Ram Offset 0x182ad9a50
		Virtual Method Slot: 65535
