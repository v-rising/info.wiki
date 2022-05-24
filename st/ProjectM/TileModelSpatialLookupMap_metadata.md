Type: ProjectM.Tiles.TileModelSpatialLookupMap:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.Tiles.ITileModelSpatialLookupMap

	Nested Types:
		ProjectM.Tiles.TileModelSpatialLookupMap/GetEntitiesJob
		ProjectM.Tiles.TileModelSpatialLookupMap/AddedJob
		ProjectM.Tiles.TileModelSpatialLookupMap/RemovedJob
		ProjectM.Tiles.TileModelSpatialLookupMap/UpdatedJob

	Field: _LookupMap
		Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Tiles.TileModelSpatialCell,ProjectM.Tiles.TileModelSpatialEntity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AddedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UpdatedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _RemovedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _InputJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC6B20
		Ram Offset 0x184bc7720
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC7010
		Ram Offset 0x184bc7c10
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC7050
		Ram Offset 0x184bc7c50
		Virtual Method Slot: 13

	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BC6580
		Ram Offset 0x184bc7180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetLookupParamsAsync:
		Accessibility: Public
		Return Type: ProjectM.Tiles.SpatialLookupParams
		File Offset 0x04BC6A30
		Ram Offset 0x184bc7630
		Virtual Method Slot: 14

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: lookupDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetLookupParamsAndComplete:
		Accessibility: Public
		Return Type: ProjectM.Tiles.SpatialLookupParams
		File Offset 0x04BC6930
		Ram Offset 0x184bc7530
		Virtual Method Slot: 15

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: GetEntities:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x04BC66D0
		Ram Offset 0x184bc72d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 2:
			Name: tileTypes
			Type: ProjectM.TileType
			Default Value: 
		Parameter 3:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetEntitiesAsJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BC65C0
		Ram Offset 0x184bc71c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: tileTypes
			Type: ProjectM.TileType
			Default Value: 
		Parameter 2:
			Name: lookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 3:
			Name: result
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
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
