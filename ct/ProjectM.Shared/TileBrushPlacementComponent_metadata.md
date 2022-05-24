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
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: GetData:
		Accessibility: Public
		Return Type: ProjectM.Tiles.ITileData
		File Offset 0x03709720
		Ram Offset 0x18370a920
		Virtual Method Slot: 5

	Method: GetPlacementData:
		Accessibility: Public
		Return Type: ProjectM.PlacementData
		File Offset 0x037098F0
		Ram Offset 0x18370aaf0
		Virtual Method Slot: 65535

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CFF610
		Ram Offset 0x180d00810
		Virtual Method Slot: 65535

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03709A90
		Ram Offset 0x18370ac90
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
