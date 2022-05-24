Type: ProjectM.Tiles.PlacementTypeData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: BasicFlags
		Type: ProjectM.Tiles.PlacementTypeBasicFlags
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ObjectFlags
		Type: ProjectM.Tiles.PlacementTypeObjectFlags
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TerrainFlags
		Type: ProjectM.Tiles.PlacementTypeTerrainFlags
		Offset in Defining Type: 0x9
		Has Default: False

	Field: FloorFlags
		Type: ProjectM.Tiles.PlacementTypeFloorFlags
		Offset in Defining Type: 0x10
		Has Default: False

	Field: UnitFlags
		Type: ProjectM.Tiles.PlacementTypeUnitFlags
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WallFlags
		Type: ProjectM.Tiles.PlacementTypeWallFlags
		Offset in Defining Type: 0x19
		Has Default: False

	Field: EntranceFlags
		Type: ProjectM.Tiles.PlacementTypeEntranceFlags
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: LiquidFlags
		Type: ProjectM.Tiles.PlacementTypeLiquidFlags
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: MustMatchAll
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3C7C0
		Ram Offset 0x181d3d3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: basicFlags
			Type: ProjectM.Tiles.PlacementTypeBasicFlags
			Default Value: 
		Parameter 1:
			Name: objectFlags
			Type: ProjectM.Tiles.PlacementTypeObjectFlags
			Default Value: 
		Parameter 2:
			Name: terrainFlags
			Type: ProjectM.Tiles.PlacementTypeTerrainFlags
			Default Value: 
		Parameter 3:
			Name: floorFlags
			Type: ProjectM.Tiles.PlacementTypeFloorFlags
			Default Value: 
		Parameter 4:
			Name: unitFlags
			Type: ProjectM.Tiles.PlacementTypeUnitFlags
			Default Value: 
		Parameter 5:
			Name: wallFlags
			Type: ProjectM.Tiles.PlacementTypeWallFlags
			Default Value: 
		Parameter 6:
			Name: entranceFlags
			Type: ProjectM.Tiles.PlacementTypeEntranceFlags
			Default Value: 
		Parameter 7:
			Name: liquidFlags
			Type: ProjectM.Tiles.PlacementTypeLiquidFlags
			Default Value: 
		Parameter 8:
			Name: mustMatchAll
			Type: System.Boolean
			Default Value: 
	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D3C3F0
		Ram Offset 0x181d3cff0
		Virtual Method Slot: 65535

	Method: CheckAnyOrAll:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D3B7D0
		Ram Offset 0x181d3c3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: CheckAny:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D3B8B0
		Ram Offset 0x181d3c4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: CheckAll:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D3B6B0
		Ram Offset 0x181d3c2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: Merge:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3C430
		Ram Offset 0x181d3d030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: GetOverlapping:
		Accessibility: Public
		Return Type: ProjectM.Tiles.PlacementTypeData
		File Offset 0x01D3C310
		Ram Offset 0x181d3cf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D3C4C0
		Ram Offset 0x181d3d0c0
		Virtual Method Slot: 3

	Method: ContentTestAttachmentFlagTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3B960
		Ram Offset 0x181d3c560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: GetAllTaggedAttachmentFlags:
		Accessibility: Public
		Return Type: ProjectM.Tiles.PlacementTypeData
		File Offset 0x01D3C110
		Ram Offset 0x181d3cd10
		Virtual Method Slot: 65535

	Method: CheckAttachmentFlags:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F29210
		Ram Offset 0x181f29e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enumValue
			Type: T
			Default Value: 
		Parameter 1:
			Name: mustMatchAll
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 3:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: GetAttachmentFlags:
		Accessibility: Private
		Return Type: System.Int64
		File Offset 0x01F29F30
		Ram Offset 0x181f2ab30
		Virtual Method Slot: 65535

	Method: DebugLog:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3BC00
		Ram Offset 0x181d3c800
		Virtual Method Slot: 65535
