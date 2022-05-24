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
		File Offset 0x02C33B80
		Ram Offset 0x182c34d80
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C34070
		Ram Offset 0x182c35270
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C340B0
		Ram Offset 0x182c352b0
		Virtual Method Slot: 13

	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C335E0
		Ram Offset 0x182c347e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetLookupParamsAsync:
		Accessibility: Public
		Return Type: ProjectM.Tiles.SpatialLookupParams
		File Offset 0x02C33A90
		Ram Offset 0x182c34c90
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
		File Offset 0x02C33990
		Ram Offset 0x182c34b90
		Virtual Method Slot: 15

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: GetEntities:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x02C33730
		Ram Offset 0x182c34930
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
		File Offset 0x02C33620
		Ram Offset 0x182c34820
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
