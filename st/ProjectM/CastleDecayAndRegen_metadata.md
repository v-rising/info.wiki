Type: ProjectM.CastleDecayAndRegen:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: DecayPercentageOnTick
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RegenPerecentageOntIck
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x2
		Has Default: False

	Field: DecayThreshold
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x4
		Has Default: False

	Field: CanDieFromDecay
		Type: System.Boolean
		Offset in Defining Type: 0x6
		Has Default: False
