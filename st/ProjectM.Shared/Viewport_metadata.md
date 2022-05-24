Type: Viewport:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: IsValidViewport
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FieldOfView
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Resolution
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NearClipPlane
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FarClipPlane
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: AspectRatio
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ProjectionMatrix
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: CalculatePerspectiveViewport:
		Accessibility: Public
		Return Type: Viewport
		File Offset 0x00FE98B0
		Ram Offset 0x180fea4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resolution
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: fieldOfView
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: nearClipPlane
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: farClipPlane
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FEA250
		Ram Offset 0x180feae50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resolution
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: fieldOfView
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: nearClipPlane
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: farClipPlane
			Type: System.Single
			Default Value: 
	Method: AssertValidViewport:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FE9840
		Ram Offset 0x180fea440
		Virtual Method Slot: 65535

	Method: ViewportPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x00FE9D00
		Ram Offset 0x180fea900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ScreenPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x00FE9A00
		Ram Offset 0x180fea600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToViewPortPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00FE9B00
		Ram Offset 0x180fea700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToWorldPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00FE9BF0
		Ram Offset 0x180fea7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ViewportToScreenPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00FE9E10
		Ram Offset 0x180feaa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToScreenPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00FEA020
		Ram Offset 0x180feac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ViewportToWorldPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00FE9F00
		Ram Offset 0x180feab00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: WorldToViewportPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00FEA130
		Ram Offset 0x180fead30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: IsSameAs:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE9990
		Ram Offset 0x180fea590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewport
			Type: Viewport
			Default Value: 
	Method: IsOnScreen:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE9940
		Ram Offset 0x180fea540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screenPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Single
			Default Value: 0