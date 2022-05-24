Type: ProjectM.EntityAimData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: AimPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AimPositionPlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ProjectileAimPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x18
		Has Default: False

	Method: TryGetAimDirection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02005E70
		Ram Offset 0x182006a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: TryGetAimDirectionProjectile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02005D00
		Ram Offset 0x182006900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: TryGetAimDirectionPlane:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02005B50
		Ram Offset 0x182006750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 