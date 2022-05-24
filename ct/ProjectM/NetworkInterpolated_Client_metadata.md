Type: ProjectM.Network.NetworkInterpolated_Client:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: PreviousLastCommandTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ToTime
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FromTime
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ErrorCorrection
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ToPosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ToRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ToVelocity
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ToMoveVelocity
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FromPosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x44
		Has Default: False

	Field: FromRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: FromVelocity
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: FromMoveVelocity
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: WasSimulating
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False
