Type: ProjectM.TargetAOESequence:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Sequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ImpactSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Instance
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TimeEvaluateCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x10
		Has Default: False
