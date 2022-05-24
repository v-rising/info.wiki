Type: ProjectM.MinionSpawnSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0
		ProjectM.MinionSpawnSystem/<>c
		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CurveCollectionSystem
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>CopyAggro_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>CopyAggro_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>ApplySpawnBuffs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>ApplySpawnBuffs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ApplySpawnSequence_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>ApplySpawnSequence_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>CalculateHealth_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>CalculateHealth_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>CalculateUnitStats_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>CalculateUnitStats_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CF3230
		Ram Offset 0x180cf3e30
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CF3300
		Ram Offset 0x180cf3f00
		Virtual Method Slot: 13

	Method: CalculateStat:
		Accessibility: Private
		Return Type: ProjectM.ModifiableFloat
		File Offset 0x00CF2970
		Ram Offset 0x180cf3570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: overrideValue
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: settingsBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UnitStatsSettingsElement>
			Default Value: 
		Parameter 2:
			Name: ownerPower
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: bonusPerOwnerPower
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: unitLevel
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: unitBaseStatsType
			Type: ProjectM.UnitBaseStatsType
			Default Value: 
		Parameter 6:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00CF2D10
		Ram Offset 0x180cf3910
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CF4820
		Ram Offset 0x180cf5420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCopyAggro_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CF45B0
		Ram Offset 0x180cf51b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplySpawnBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CF3CD0
		Ram Offset 0x180cf48d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplySpawnSequence_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CF3ED0
		Ram Offset 0x180cf4ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateHealth_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CF40D0
		Ram Offset 0x180cf4cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateUnitStats_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CF4340
		Ram Offset 0x180cf4f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000171$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF2CC0
		Ram Offset 0x180cf38c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CopyAggro_RunWithoutJobSystem_0000017A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF2C70
		Ram Offset 0x180cf3870
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplySpawnBuffs_RunWithoutJobSystem_00000183$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF2B30
		Ram Offset 0x180cf3730
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplySpawnSequence_RunWithoutJobSystem_0000018C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF2B80
		Ram Offset 0x180cf3780
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CalculateHealth_RunWithoutJobSystem_00000195$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF2BD0
		Ram Offset 0x180cf37d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CalculateUnitStats_RunWithoutJobSystem_0000019E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF2C20
		Ram Offset 0x180cf3820
		Virtual Method Slot: 65535
