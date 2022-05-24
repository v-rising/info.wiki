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
		File Offset 0x013C1190
		Ram Offset 0x1813c1d90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C18B0
		Ram Offset 0x1813c24b0
		Virtual Method Slot: 9

	Method: AssertHasDependencies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C0740
		Ram Offset 0x1813c1340
		Virtual Method Slot: 65535

	Method: CallSpawnFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C0C70
		Ram Offset 0x1813c1870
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
		File Offset 0x013C0EA0
		Ram Offset 0x1813c1aa0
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
		File Offset 0x013C0800
		Ram Offset 0x1813c1400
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
		File Offset 0x013C0A40
		Ram Offset 0x1813c1640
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
		File Offset 0x013C27D0
		Ram Offset 0x1813c33d0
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
		File Offset 0x013C2360
		Ram Offset 0x1813c2f60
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
		File Offset 0x013C20C0
		Ram Offset 0x1813c2cc0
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
		File Offset 0x013C25B0
		Ram Offset 0x1813c31b0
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
		File Offset 0x013C1960
		Ram Offset 0x1813c2560
		Virtual Method Slot: 13

	Method: PrepareDependencies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C19A0
		Ram Offset 0x1813c25a0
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
		File Offset 0x013C1180
		Ram Offset 0x1813c1d80
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x013C10D0
		Ram Offset 0x1813c1cd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
