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
		File Offset 0x022916E0
		Ram Offset 0x1822928e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02291A80
		Ram Offset 0x182292c80
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02291AC0
		Ram Offset 0x182292cc0
		Virtual Method Slot: 13

	Method: GetPvPProtectionDuration:
		Accessibility: Private
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x0228F690
		Ram Offset 0x182290890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pvPProtectionMode
			Type: ProjectM.PvPProtectionMode
			Default Value: 
	Method: GiveGiveRandomTier02PlusGearStartItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0228F770
		Ram Offset 0x182290970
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
		File Offset 0x022912E0
		Ram Offset 0x1822924e0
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
		File Offset 0x02291070
		Ram Offset 0x182292270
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
		File Offset 0x02290DB0
		Ram Offset 0x182291fb0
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
		File Offset 0x02295030
		Ram Offset 0x182296230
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02291380
		Ram Offset 0x182292580
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02295280
		Ram Offset 0x182296480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 