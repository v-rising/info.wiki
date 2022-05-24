Type: ProjectM.Replays.ClientReplayPlayerEnabled:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: FilePath
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CurrentTime
		Type: System.Double
		Offset in Defining Type: 0x200
		Has Default: False

	Field: CurrentSnapshot
		Type: System.Int32
		Offset in Defining Type: 0x208
		Has Default: False

	Field: CurrentFraction
		Type: System.Single
		Offset in Defining Type: 0x20C
		Has Default: False
