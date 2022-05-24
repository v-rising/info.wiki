Type: ProjectM.ResearchStation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ActiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ActiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x4
		Has Default: False

	Field: InactiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: InactiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ResearchCompletedGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x18
		Has Default: False
