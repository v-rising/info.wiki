Type: ProjectM.CastleBuilding.CastleBuildingAttachmentAddedEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ParentEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ChildEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PlacementTypes
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AttachTo
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x30
		Has Default: False
