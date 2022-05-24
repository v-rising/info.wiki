Type: ProjectM.Tiles.TileDatasComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ITileSnappable

	Nested Types:
		ProjectM.Tiles.TileDatasComponent/<>c

	Field: CanMoveAfterSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TileDatas
		Type: System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TileModelLayer
		Type: ProjectM.Tiles.TileModelLayerEnum
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PivotType
		Type: ProjectM.Tiles.TilePivotType
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CustomPivotPoint
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_PivotSettings:
		Accessibility: Public
		Return Type: ProjectM.TilePivotSettings
		File Offset 0x04BBF9F0
		Ram Offset 0x184bc05f0
		Virtual Method Slot: 65535

	Method: get_Version:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: get_ActiveVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBED60
		Ram Offset 0x184bbf960
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBF4F0
		Ram Offset 0x184bc00f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: GetAttachBufferRequirements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BBEFB0
		Ram Offset 0x184bbfbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: needsParentBuffer
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: needsChildrenBuffer
			Type: System.Boolean
			Default Value: 
	Method: TryCalculateTileBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BBF790
		Ram Offset 0x184bc0390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: brushTypesPriorityOrder
			Type: ProjectM.Tiles.TileBrushType[]
			Default Value: 
		Parameter 1:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: CalculateTotalBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x04BBE970
		Ram Offset 0x184bbf570
		Virtual Method Slot: 65535

	Method: GetBoundsForTiles:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x01D7F6D0
		Ram Offset 0x181d802d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tiles
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
		Parameter 1:
			Name: getTile
			Type: System.Func`2<T, Unity.Mathematics.int2>
			Default Value: 
	Method: GetTilesForBrushType:
		Accessibility: Private
		Return Type: Unity.Mathematics.int2[]
		File Offset 0x04BBF5A0
		Ram Offset 0x184bc01a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: brushType
			Type: ProjectM.Tiles.TileBrushType
			Default Value: 
	Method: TryGetTileSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x047C3170
		Ram Offset 0x1847c3d70
		Virtual Method Slot: 7

		Parameter 0:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 2:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: GetObjectSpaceTileBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x04BBF330
		Ram Offset 0x184bbff30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: GetGlobalTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x04BBF2F0
		Ram Offset 0x184bbfef0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBF970
		Ram Offset 0x184bc0570
		Virtual Method Slot: 65535
