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
		File Offset 0x04B797A0
		Ram Offset 0x184b7a3a0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B799D0
		Ram Offset 0x184b7a5d0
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
		File Offset 0x04B79100
		Ram Offset 0x184b79d00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForToggleActiveCritterGroups_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7AC40
		Ram Offset 0x184b7b840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCritterGroups_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7ADD0
		Ram Offset 0x184b7b9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroyCritters_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B7AAB0
		Ram Offset 0x184b7b6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ToggleActiveCritterGroups_RunWithoutJobSystem_00000053$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B79060
		Ram Offset 0x184b79c60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateCritterGroups_RunWithoutJobSystem_0000005C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B790B0
		Ram Offset 0x184b79cb0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DestroyCritters_RunWithoutJobSystem_00000065$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B79010
		Ram Offset 0x184b79c10
		Virtual Method Slot: 65535
