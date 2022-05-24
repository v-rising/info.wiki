Type: ProjectM.Tiles.TileModelSpatialLookupShared:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: CELL_SIZE_IN_TILES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Method: GetEntities:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x04BC7A30
		Ram Offset 0x184bc8630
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
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BC7630
		Ram Offset 0x184bc8230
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
		Parameter 4:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetEntitiesInCells:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BC7400
		Ram Offset 0x184bc8000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: lookupMap
			Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Tiles.TileModelSpatialCell, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetOverlappingCells:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BC7AF0
		Ram Offset 0x184bc86f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: cells
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileModelSpatialCell>
			Default Value: 