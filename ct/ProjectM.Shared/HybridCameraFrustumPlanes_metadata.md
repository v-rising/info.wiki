Type: ProjectM.HybridCameraFrustumPlanes:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Plane
		Type: Unity.Mathematics.float4
		Offset in Defining Type: 0x0
		Has Default: False

	Method: DistanceToPlane:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x033C7650
		Ram Offset 0x1833c8850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vPlane
			Type: Unity.Mathematics.float4
			Default Value: 
		Parameter 1:
			Name: vPoint
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IsSphereInsideFrustum:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033C76A0
		Ram Offset 0x1833c88a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vPlanes
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float4>
			Default Value: 
		Parameter 1:
			Name: vCenter
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: fRadius
			Type: System.Single
			Default Value: 