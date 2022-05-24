Type: ProjectM.Gameplay.Systems.RestoreRepairstationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyBarrierSystem
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RestoreRepairStationQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D0D6F0
		Ram Offset 0x180d0e2f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D0D9A0
		Ram Offset 0x180d0e5a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D0D9F0
		Ram Offset 0x180d0e5f0
		Virtual Method Slot: 13

	Method: TrySpawnThing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D0ED60
		Ram Offset 0x180d0f960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementJobParams
			Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData
			Default Value: 
		Parameter 1:
			Name: stationEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
	Method: RequirementsFulfilled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00D0EBD0
		Ram Offset 0x180d0f7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer>
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
