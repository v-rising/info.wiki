Type: ProjectM.Roofs.RoofTestSceneBootstrap:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Roofs.RoofTestSceneBootstrap/WireframeRoofMode
		ProjectM.Roofs.RoofTestSceneBootstrap/FloorMode
		ProjectM.Roofs.RoofTestSceneBootstrap/RoofData

	Static Field: TileWidth
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: TileHeight
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: RoofBootstrapPrefab
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _World
		Type: Unity.Entities.World
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _BlobAssetStore
		Type: Unity.Entities.BlobAssetStore
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RoofEntities
		Type: System.Collections.Generic.List`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RoofCategory
		Type: ProjectM.Roofs.RoofCategoryType
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SpawnedRoofCategory
		Type: System.Nullable`1<ProjectM.Roofs.RoofCategoryType>
		Offset in Defining Type: 0x39
		Has Default: False

	Field: RoofGizmoMode
		Type: ProjectM.Roofs.RoofTestSceneBootstrap/WireframeRoofMode
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: FloorGizmoMode
		Type: ProjectM.Roofs.RoofTestSceneBootstrap/FloorMode
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Tiles
		Type: System.Int32[]
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E7FDC0
		Ram Offset 0x185e80fc0
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E7E9D0
		Ram Offset 0x185e7fbd0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E80DB0
		Ram Offset 0x185e81fb0
		Virtual Method Slot: 65535

	Method: RespawnRoof:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E7FFD0
		Ram Offset 0x185e811d0
		Virtual Method Slot: 65535

	Method: CalculateRoofsToSpawn:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.Roofs.RoofTestSceneBootstrap/RoofData>
		File Offset 0x05E7F3B0
		Ram Offset 0x185e805b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tiles
			Type: System.Int32[]
			Default Value: 
		Parameter 3:
			Name: rootBlobs
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofRootBlobElement>
			Default Value: 
		Parameter 4:
			Name: tileVariations
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofTileVariations>
			Default Value: 
		Parameter 5:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E7F8C0
		Ram Offset 0x185e80ac0
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E7F8B0
		Ram Offset 0x185e80ab0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E81060
		Ram Offset 0x185e82260
		Virtual Method Slot: 65535
