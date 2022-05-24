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
		File Offset 0x038777D0
		Ram Offset 0x1838789d0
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
		File Offset 0x03877400
		Ram Offset 0x183878600
		Virtual Method Slot: 65535

	Method: CheckAnyOrAll:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038767E0
		Ram Offset 0x1838779e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: CheckAny:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038768C0
		Ram Offset 0x183877ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: CheckAll:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038766C0
		Ram Offset 0x1838778c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: Merge:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03877440
		Ram Offset 0x183878640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: GetOverlapping:
		Accessibility: Public
		Return Type: ProjectM.Tiles.PlacementTypeData
		File Offset 0x03877320
		Ram Offset 0x183878520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x038774D0
		Ram Offset 0x1838786d0
		Virtual Method Slot: 3

	Method: ContentTestAttachmentFlagTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03876970
		Ram Offset 0x183877b70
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
		File Offset 0x03877120
		Ram Offset 0x183878320
		Virtual Method Slot: 65535

	Method: CheckAttachmentFlags:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C4B380
		Ram Offset 0x183c4c580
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
		File Offset 0x03C4C0A0
		Ram Offset 0x183c4d2a0
		Virtual Method Slot: 65535

	Method: DebugLog:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03876C10
		Ram Offset 0x183877e10
		Virtual Method Slot: 65535
