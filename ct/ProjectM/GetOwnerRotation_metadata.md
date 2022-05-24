Type: ProjectM.GetOwnerRotation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Type
		Type: ProjectM.GetRotationType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RotationSource
		Type: ProjectM.GetOwnerRotationComponent/GetRotationSource
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OffsetDegreesClockwise
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: InverseRotation
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False
