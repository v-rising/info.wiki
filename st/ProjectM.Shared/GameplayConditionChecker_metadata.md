Type: ProjectM.GameplayConditionChecker:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ServerDebugSettings
		Type: ProjectM.SyncedServerDebugSettings
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BalanceSettings
		Type: ProjectM.ServerGameBalanceSettings
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamCheckerMain
		Offset in Defining Type: 0x618
		Has Default: False

	Field: DayNightCycle
		Type: ProjectM.DayNightCycle
		Offset in Defining Type: 0x638
		Has Default: False

	Field: PrefabLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x6C0
		Has Default: False

	Field: ItemLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData>
		Offset in Defining Type: 0x6D0
		Has Default: False

	Field: CollisionWorld
		Type: Unity.Physics.CollisionWorld
		Offset in Defining Type: 0x6E0
		Has Default: False

	Field: MapData
		Type: ProjectM.Tiles.TileMapCollisionMath/MapData
		Offset in Defining Type: 0x7D0
		Has Default: False

	Field: CurrentHour
		Type: System.Int32
		Offset in Defining Type: 0x880
		Has Default: False

	Field: CurrentMinute
		Type: System.Int32
		Offset in Defining Type: 0x884
		Has Default: False

	Field: IsWeekend
		Type: System.Boolean
		Offset in Defining Type: 0x888
		Has Default: False

	Field: ServerTime
		Type: ProjectM.ServerTime
		Offset in Defining Type: 0x890
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.GameplayConditionChecker
		File Offset 0x04B2A1D0
		Ram Offset 0x184b2add0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
		Parameter 2:
			Name: balanceSettings
			Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
			Default Value: 
		Parameter 3:
			Name: dayNightCycle
			Type: SingletonAccessor`1<ProjectM.DayNightCycle>
			Default Value: 
		Parameter 4:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 6:
			Name: serverTime
			Type: SingletonAccessor`1<ProjectM.ServerTime>
			Default Value: 
		Parameter 7:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
	Method: CheckConditionGroup:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B264A0
		Ram Offset 0x184b270a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: conditionIndex
			Type: System.Int32
			Default Value: 
	Method: CheckConditionGroup:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B26350
		Ram Offset 0x184b26f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: conditionContainer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: conditionIndex
			Type: System.Int32
			Default Value: 
	Method: CheckConditionGroup:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B25FF0
		Ram Offset 0x184b26bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: conditionIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: conditionGroupBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup>
			Default Value: 
		Parameter 5:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
	Method: CheckConditionGroup:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B26120
		Ram Offset 0x184b26d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: groupData
			Type: ProjectM.GameplayConditionGroup
			Default Value: 
		Parameter 4:
			Name: conditionGroupBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayConditionGroup>
			Default Value: 
		Parameter 5:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
	Method: CheckCondition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B264D0
		Ram Offset 0x184b270d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: data
			Type: ProjectM.GameplayCondition
			Default Value: 
	Method: HasBlockFeedBuff:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B2A7D0
		Ram Offset 0x184b2b3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conditionalTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.GameplayCondition
			Default Value: 
	Method: CanBeConsumed:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B25F70
		Ram Offset 0x184b26b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conditionalTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.GameplayCondition
			Default Value: 
	Method: DoFloatCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B2A6D0
		Ram Offset 0x184b2b2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.GameplayCondition
			Default Value: 
		Parameter 1:
			Name: v
			Type: System.Single
			Default Value: 
	Method: DoIntCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B2A750
		Ram Offset 0x184b2b350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.GameplayCondition
			Default Value: 
		Parameter 1:
			Name: v
			Type: System.Int32
			Default Value: 
	Method: DoBoolCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B2A620
		Ram Offset 0x184b2b220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.GameplayCondition
			Default Value: 
		Parameter 1:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: IsWounded:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B2A900
		Ram Offset 0x184b2b500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conditionalTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetFaction:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B2AAB0
		Ram Offset 0x184b2b6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Faction
			Default Value: 