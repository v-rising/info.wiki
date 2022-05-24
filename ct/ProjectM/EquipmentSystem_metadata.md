Type: ProjectM.EquipmentSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.EquipmentSystem/<>c__DisplayClass5_0
		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CurveCollectionSystem
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>UpdateUnarmedBuff_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>UpdateUnarmedBuff_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02508610
		Ram Offset 0x182509810
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02508720
		Ram Offset 0x182509920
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
		File Offset 0x02507F40
		Ram Offset 0x182509140
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateUnarmedBuff_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x025093E0
		Ram Offset 0x18250a5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02509080
		Ram Offset 0x18250a280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02509250
		Ram Offset 0x18250a450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateUnarmedBuff_RunWithoutJobSystem_000004BB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02507EF0
		Ram Offset 0x1825090f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000004C4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02507E50
		Ram Offset 0x182509050
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000004CD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02507EA0
		Ram Offset 0x1825090a0
		Virtual Method Slot: 65535
