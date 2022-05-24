Type: ProjectM.CastleBuilding.Placement.AttachTileModelData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ChildEntityToAttach
		Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ParentEntityAttachingTo
		Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AttachSettings
		Type: ProjectM.CastleBuilding.CastleBuildingAttachSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PlacementTypes
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AttachTo
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x48
		Has Default: False

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FB1AC0
		Ram Offset 0x180fb26c0
		Virtual Method Slot: 3
