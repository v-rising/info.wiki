Type: ProjectM.Hybrid.HybridModelStrafeLocomotionData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: LastValidNormalizedVelocity
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SmoothInput
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SlowSmoothInput
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x14
		Has Default: False

	Field: NoZeroInstantInput
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MovementKeyPressed
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Turn180
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False
