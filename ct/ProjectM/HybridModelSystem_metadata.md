Type: ProjectM.Hybrid.HybridModelSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass17_0
		ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass20_0
		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn

	Static Field: RemoveAfterTimeNotSeen
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: ShowInsideRangeSq
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 400

	Field: GenderCollectionGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RemoveModelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _RemoveDisabledModelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UpdateModelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InstantiatedModels
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _EntityToGameObject
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _GenderCollection
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _EyeColorCollection
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ModelParent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _ForceReInstantiateOfAllModels
		Type: System.Boolean
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>CheckHiddenModels_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>CheckHiddenModels_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>FindClosestModelToSpawn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>FindClosestModelToSpawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_49
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_50
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: GetActiveModelCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02958A60
		Ram Offset 0x182959c60
		Virtual Method Slot: 65535

	Method: GetEntityToGameObjectMap:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity, UnityEngine.GameObject>
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02958FB0
		Ram Offset 0x18295a1b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029594B0
		Ram Offset 0x18295a6b0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02959560
		Ram Offset 0x18295a760
		Virtual Method Slot: 13

	Method: UpdateGenderCollection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0295A180
		Ram Offset 0x18295b380
		Virtual Method Slot: 65535

	Method: UpdateModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0295A290
		Ram Offset 0x18295b490
		Virtual Method Slot: 65535

	Method: AddModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029576A0
		Ram Offset 0x1829588a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ProcessInstanceClothSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029599B0
		Ram Offset 0x18295abb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: globalClothQualityFlag
			Type: System.Byte
			Default Value: 
		Parameter 2:
			Name: isLocalCharacter
			Type: System.Boolean
			Default Value: 
	Method: CreateHybridEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x029581C0
		Ram Offset 0x1829593c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: go
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: modelIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02959CD0
		Ram Offset 0x18295aed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: RemoveModel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02959B60
		Ram Offset 0x18295ad60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DumpInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02958530
		Ram Offset 0x182959730
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02958B50
		Ram Offset 0x182959d50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCheckHiddenModels_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02959DB0
		Ram Offset 0x18295afb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindClosestModelToSpawn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02959F80
		Ram Offset 0x18295b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CheckHiddenModels_RunWithoutJobSystem_0000261F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02958AB0
		Ram Offset 0x182959cb0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindClosestModelToSpawn_RunWithoutJobSystem_00002628$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02958B00
		Ram Offset 0x182959d00
		Virtual Method Slot: 65535
