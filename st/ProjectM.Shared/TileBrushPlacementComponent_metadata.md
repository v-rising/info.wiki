Type: ProjectM.Tiles.TileBrushPlacementComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Tiles.ITileBrushComponent

	Field: Types
		Type: ProjectM.Tiles.PlacementTypeDataAsLongs
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Requirements
		Type: ProjectM.Tiles.PlacementTypeDataAsLongs
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Restrictions
		Type: ProjectM.Tiles.PlacementTypeDataAsLongs
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Replaces
		Type: ProjectM.Tiles.PlacementTypeDataAsLongs
		Offset in Defining Type: 0x78
		Has Default: False

	Field: AttachesTo
		Type: ProjectM.Tiles.PlacementTypeDataAsLongs
		Offset in Defining Type: 0x98
		Has Default: False

	Method: get_BrushType:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileBrushType
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: GetData:
		Accessibility: Public
		Return Type: ProjectM.Tiles.ITileData
		File Offset 0x01C80530
		Ram Offset 0x181c81130
		Virtual Method Slot: 5

	Method: GetPlacementData:
		Accessibility: Public
		Return Type: ProjectM.PlacementData
		File Offset 0x01C80700
		Ram Offset 0x181c81300
		Virtual Method Slot: 65535

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 65535

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C808A0
		Ram Offset 0x181c814a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
