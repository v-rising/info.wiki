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
		File Offset 0x02460860
		Ram Offset 0x182461a60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02460930
		Ram Offset 0x182461b30
		Virtual Method Slot: 13

	Method: CalculateStat:
		Accessibility: Private
		Return Type: ProjectM.ModifiableFloat
		File Offset 0x0245FFA0
		Ram Offset 0x1824611a0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02460340
		Ram Offset 0x182461540
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02461E50
		Ram Offset 0x182463050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCopyAggro_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02461BE0
		Ram Offset 0x182462de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplySpawnBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02461300
		Ram Offset 0x182462500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplySpawnSequence_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02461500
		Ram Offset 0x182462700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateHealth_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02461700
		Ram Offset 0x182462900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateUnitStats_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02461970
		Ram Offset 0x182462b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000171$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024602F0
		Ram Offset 0x1824614f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CopyAggro_RunWithoutJobSystem_0000017A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024602A0
		Ram Offset 0x1824614a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplySpawnBuffs_RunWithoutJobSystem_00000183$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02460160
		Ram Offset 0x182461360
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplySpawnSequence_RunWithoutJobSystem_0000018C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024601B0
		Ram Offset 0x1824613b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CalculateHealth_RunWithoutJobSystem_00000195$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02460200
		Ram Offset 0x182461400
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CalculateUnitStats_RunWithoutJobSystem_0000019E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02460250
		Ram Offset 0x182461450
		Virtual Method Slot: 65535
