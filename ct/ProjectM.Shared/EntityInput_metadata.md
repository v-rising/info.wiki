Type: ProjectM.EntityInput:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Movement
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AimPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ProjectileAimPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x14
		Has Default: False

	Field: AimDirection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AimLength
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AimPositionPlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HoveredEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: HoveredEntityNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x44
		Has Default: False

	Field: State
		Type: ProjectM.InputState
		Offset in Defining Type: 0x50
		Has Default: False

	Method: TryGetAimDirectionPlane:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B6A830
		Ram Offset 0x183b6ba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: SetAllAimPositions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A810
		Ram Offset 0x183b6ba10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 