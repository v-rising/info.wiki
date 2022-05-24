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
		File Offset 0x0455A650
		Ram Offset 0x18455b250
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04559260
		Ram Offset 0x184559e60
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0455B640
		Ram Offset 0x18455c240
		Virtual Method Slot: 65535

	Method: RespawnRoof:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0455A860
		Ram Offset 0x18455b460
		Virtual Method Slot: 65535

	Method: CalculateRoofsToSpawn:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.Roofs.RoofTestSceneBootstrap/RoofData>
		File Offset 0x04559C40
		Ram Offset 0x18455a840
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
		File Offset 0x0455A150
		Ram Offset 0x18455ad50
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0455A140
		Ram Offset 0x18455ad40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455B8F0
		Ram Offset 0x18455c4f0
		Virtual Method Slot: 65535
