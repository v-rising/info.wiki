Type: ProjectM.InteractValidator:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GetChunkCollisionFromEntity
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: GetChunkGameplayHeights
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConditionChecker
		Type: ProjectM.GameplayConditionChecker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TerrainChunks
		Type: ProjectM.Terrain.TerrainChunkLookup
		Offset in Defining Type: 0x900
		Has Default: False

	Field: CollisionWorld
		Type: Unity.Physics.CollisionWorld
		Offset in Defining Type: 0x910
		Has Default: False

	Field: CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0xA00
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.InteractValidator
		File Offset 0x04AD5B40
		Ram Offset 0x184ad6740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 3:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
		Parameter 4:
			Name: balanceSettings
			Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
			Default Value: 
		Parameter 5:
			Name: dayNightCycle
			Type: SingletonAccessor`1<ProjectM.DayNightCycle>
			Default Value: 
		Parameter 6:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 7:
			Name: serverTime
			Type: SingletonAccessor`1<ProjectM.ServerTime>
			Default Value: 
		Parameter 8:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetClosestInteractable:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x04AD5E70
		Ram Offset 0x184ad6a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: aimData
			Type: ProjectM.EntityAimData
			Default Value: 
		Parameter 2:
			Name: interactor
			Type: ProjectM.Interactor
			Default Value: 
	Method: GetNearbyInteractables:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD6380
		Ram Offset 0x184ad6f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: interactables
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: ValidateCanInteractWith:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04AD6DE0
		Ram Offset 0x184ad79e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ValidateCanInteractWith:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04AD65D0
		Ram Offset 0x184ad71d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: skipCollisionCheck
			Type: System.Boolean
			Default Value: False
	Method: CanUseInteractAbility:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04AD5B00
		Ram Offset 0x184ad6700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: ability
			Type: ProjectM.InteractAbilityBuffer
			Default Value: 