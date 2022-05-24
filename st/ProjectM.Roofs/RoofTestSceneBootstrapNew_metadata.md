Type: ProjectM.Roofs.RoofTestSceneBootstrapNew:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Roofs.RoofTestSceneBootstrapNew/FloorMode

	Static Field: TileWidth
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: TileHeight
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: HalfWorldBlockCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 640

	Static Field: WorldSize
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -3200

	Static Field: BlockSize
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: HalfWorld
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -1600

	Static Field: HalfBlock
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2.5

	Field: RoofBootstrapPrefab
		Type: ProjectM.Roofs.RoofTileTestAuthoring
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

	Field: RoofGizmoMode
		Type: ProjectM.Roofs.RoofDebugMode
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FloorGizmoMode
		Type: ProjectM.Roofs.RoofTestSceneBootstrapNew/FloorMode
		Offset in Defining Type: 0x34
		Has Default: False

	Field: _TestData
		Type: ProjectM.Roofs.RoofTestData
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Floors
		Type: System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_EntityManager:
		Accessibility: Private
		Return Type: Unity.Entities.EntityManager
		File Offset 0x04559C20
		Ram Offset 0x18455a820
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04559510
		Ram Offset 0x18455a110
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
		File Offset 0x045597A0
		Ram Offset 0x18455a3a0
		Virtual Method Slot: 65535

	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x045592D0
		Ram Offset 0x184559ed0
		Virtual Method Slot: 65535

	Method: GetBlockCenterWorldPos:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04559210
		Ram Offset 0x184559e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockTile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: offsetHalfWorld
			Type: System.Boolean
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x045592C0
		Ram Offset 0x184559ec0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04559B90
		Ram Offset 0x18455a790
		Virtual Method Slot: 65535
