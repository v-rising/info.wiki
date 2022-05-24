Type: ProjectM.Tiles.RestrictPlacementArea:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RestrictAllTypes
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RestrictSpecificTypes
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RestrictOnlyPlayerBuilding
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RestrictOnlyAgainstEnemies
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False
