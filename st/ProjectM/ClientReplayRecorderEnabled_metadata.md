Type: ProjectM.Replays.ClientReplayRecorderEnabled:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: FileName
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
