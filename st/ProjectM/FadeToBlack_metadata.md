Type: ProjectM.FadeToBlack:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ActiveTimeline
		Type: ProjectM.MinMaxValue
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CurrentValue
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False
