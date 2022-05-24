Type: ProjectM.Scripting.ClientScriptMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Scripting.ClientScriptMapper/SpawnDelegate
		ProjectM.Scripting.ClientScriptMapper/UpdateDelegate
		ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate
		ProjectM.Scripting.ClientScriptMapper/DestroyDelegate

	Field: _SpawnFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UpdateFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AbilityCastEndedFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DestroyFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ClientGameManager
		Type: ProjectM.Scripting.ClientGameManager
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0xAB0
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0xAB8
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0xAC0
		Has Default: False

	Field: _DistanceHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
		Offset in Defining Type: 0xB10
		Has Default: False

	Field: _ColliderCastHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0xB20
		Has Default: False

	Field: _RayCastHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
		Offset in Defining Type: 0xB30
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xB40
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xB50
		Has Default: False

	Field: _Names
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xB58
		Has Default: False

	Field: _HashedTypeToTypeLookup
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Type>
		Offset in Defining Type: 0xB60
		Has Default: False

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0xB68
		Has Default: False

	Field: _DetectModificationLeaksSystem
		Type: ProjectM.DetectModificationLeaksSystem
		Offset in Defining Type: 0xB70
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xB78
		Has Default: False

	Field: _DebugSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xB88
		Has Default: False

	Field: _BalanceSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xB98
		Has Default: False

	Field: _DayNightCycleAccessor
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0xBA8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D21E30
		Ram Offset 0x182d23030
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D22550
		Ram Offset 0x182d23750
		Virtual Method Slot: 9

	Method: AssertHasDependencies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D213F0
		Ram Offset 0x182d225f0
		Virtual Method Slot: 65535

	Method: CallSpawnFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D21920
		Ram Offset 0x182d22b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CallUpdateFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D21B50
		Ram Offset 0x182d22d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CallAbilityCastEndedFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D214B0
		Ram Offset 0x182d226b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastEndedData
			Default Value: 
	Method: CallDestroyFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D216F0
		Ram Offset 0x182d228f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SetFunctions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D23470
		Ram Offset 0x182d24670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: System.Type
			Default Value: 
	Method: RegisterBaseClasses:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D23000
		Ram Offset 0x182d24200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: hashedTypes
			Type: Unity.Collections.NativeArray`1<ProjectM.Scripting.HashedTypesBuffer>
			Default Value: 
	Method: RegisterBaseClassesFromHotReload:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D22D60
		Ram Offset 0x182d23f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGuidComponent
			Default Value: 
	Method: RegisterType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D23250
		Ram Offset 0x182d24450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: parentType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: names
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D22600
		Ram Offset 0x182d23800
		Virtual Method Slot: 13

	Method: PrepareDependencies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D22640
		Ram Offset 0x182d23840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: FinalizeDependencies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F14D0
		Ram Offset 0x1810f26d0
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02D21D80
		Ram Offset 0x182d22f80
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
