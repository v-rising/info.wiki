Type: ProjectM.Network.NetworkInterpolated_Shared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ServerPosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ServerRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ServerVelocity
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Movement
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LastClientCommandTime
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ServerMoveVelocity
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NextSimulationSyncTime
		Type: System.Double
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Simulate
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False
