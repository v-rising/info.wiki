Type: ProjectM.UI.AnalyzeBloodFountainPlacement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TilePosition
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ANALYZED_BLOCK_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 225

	Field: DoneAnalyzing
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SuccessfulPlacements
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FailedPlacements
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False
