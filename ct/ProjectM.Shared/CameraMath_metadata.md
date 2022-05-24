Type: CameraMath:
	Base Class: 
		System.Object

	Interfaces:

	Method: ViewportPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x027B76C0
		Ram Offset 0x1827b88c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: nearClipPlane
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: farClipPlane
			Type: System.Single
			Default Value: 
	Method: ScreenPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x027B7170
		Ram Offset 0x1827b8370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: resolution
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: nearClipPlane
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: farClipPlane
			Type: System.Single
			Default Value: 
	Method: ScreenToViewPortPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B73C0
		Ram Offset 0x1827b85c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resolution
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToWorldPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B7410
		Ram Offset 0x1827b8610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: resolution
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ViewportToScreenPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B78A0
		Ram Offset 0x1827b8aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screenResolution
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToScreenPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B7B00
		Ram Offset 0x1827b8d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: resolution
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ViewportToWorldPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B78F0
		Ram Offset 0x1827b8af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToViewportPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B7C30
		Ram Offset 0x1827b8e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: CreateViewMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x027B6CF0
		Ram Offset 0x1827b7ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cameraPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: cameraRotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: ProjectionSpaceToUnityViewPort:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x027B7130
		Ram Offset 0x1827b8330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: projSpace
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: UnityViewPortSpaceToProjection:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x027B7680
		Ram Offset 0x1827b8880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewPortSpace
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: NormalizePoint:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B7100
		Ram Offset 0x1827b8300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: UnNormalizePoint:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x027B7640
		Ram Offset 0x1827b8840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: TransformPoint:
		Accessibility: Private
		Return Type: Unity.Mathematics.float4
		File Offset 0x027B74A0
		Ram Offset 0x1827b86a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transformationMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: point
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: LookRotationExtended:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x027B6E30
		Ram Offset 0x1827b8030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alignWithVector
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: alignWithNormal
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: customForward
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: customUp
			Type: Unity.Mathematics.float3
			Default Value: 