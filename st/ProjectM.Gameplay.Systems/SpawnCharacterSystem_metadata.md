Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.SpawnCharacterSystem/<>c__DisplayClass13_0
		ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _SpawnCharacterQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _ChunkObjectManager
		Type: ProjectM.Terrain.ChunkObjectManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ServerGameSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_27
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_28
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _SingletonEntityQuery_ServerGameBalanceSettings_29
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B7CE10
		Ram Offset 0x180b7da10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B7D1B0
		Ram Offset 0x180b7ddb0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B7D1F0
		Ram Offset 0x180b7ddf0
		Virtual Method Slot: 13

	Method: GetPvPProtectionDuration:
		Accessibility: Private
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x00B7ADC0
		Ram Offset 0x180b7b9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pvPProtectionMode
			Type: ProjectM.PvPProtectionMode
			Default Value: 
	Method: GiveGiveRandomTier02PlusGearStartItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B7AEA0
		Ram Offset 0x180b7baa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GiveRandomItemByNameToUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B7CA10
		Ram Offset 0x180b7d610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 3:
			Name: itemList
			Type: System.String[]
			Default Value: 
		Parameter 4:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: GiveMidTierStartItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B7C7A0
		Ram Offset 0x180b7d3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GiveItemByNameToUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B7C4E0
		Ram Offset 0x180b7d0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: TryGetItemByName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00B80760
		Ram Offset 0x180b81360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 1:
			Name: itemName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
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
		File Offset 0x00B7CAB0
		Ram Offset 0x180b7d6b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B809B0
		Ram Offset 0x180b815b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 