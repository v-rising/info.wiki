Type: CameraMath:
	Base Class: 
		System.Object

	Interfaces:

	Method: ViewportPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x00FBAEB0
		Ram Offset 0x180fbbab0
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
		File Offset 0x00FBA960
		Ram Offset 0x180fbb560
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
		File Offset 0x00FBABB0
		Ram Offset 0x180fbb7b0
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
		File Offset 0x00FBAC00
		Ram Offset 0x180fbb800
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
		File Offset 0x00FBB090
		Ram Offset 0x180fbbc90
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
		File Offset 0x00FBB2F0
		Ram Offset 0x180fbbef0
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
		File Offset 0x00FBB0E0
		Ram Offset 0x180fbbce0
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
		File Offset 0x00FBB420
		Ram Offset 0x180fbc020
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
		File Offset 0x00FBA4E0
		Ram Offset 0x180fbb0e0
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
		File Offset 0x00FBA920
		Ram Offset 0x180fbb520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: projSpace
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: UnityViewPortSpaceToProjection:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x00FBAE70
		Ram Offset 0x180fbba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewPortSpace
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: NormalizePoint:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FBA8F0
		Ram Offset 0x180fbb4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: UnNormalizePoint:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FBAE30
		Ram Offset 0x180fbba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: TransformPoint:
		Accessibility: Private
		Return Type: Unity.Mathematics.float4
		File Offset 0x00FBAC90
		Ram Offset 0x180fbb890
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
		File Offset 0x00FBA620
		Ram Offset 0x180fbb220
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