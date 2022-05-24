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
		File Offset 0x027E6060
		Ram Offset 0x1827e7260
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
		File Offset 0x027E6A00
		Ram Offset 0x1827e7c00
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
		File Offset 0x027E5FF0
		Ram Offset 0x1827e71f0
		Virtual Method Slot: 65535

	Method: ViewportPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x027E64B0
		Ram Offset 0x1827e76b0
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
		File Offset 0x027E61B0
		Ram Offset 0x1827e73b0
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
		File Offset 0x027E62B0
		Ram Offset 0x1827e74b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToWorldPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x027E63A0
		Ram Offset 0x1827e75a0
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
		File Offset 0x027E65C0
		Ram Offset 0x1827e77c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToScreenPoint:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x027E67D0
		Ram Offset 0x1827e79d0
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
		File Offset 0x027E66B0
		Ram Offset 0x1827e78b0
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
		File Offset 0x027E68E0
		Ram Offset 0x1827e7ae0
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
		File Offset 0x027E6140
		Ram Offset 0x1827e7340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewport
			Type: Viewport
			Default Value: 
	Method: IsOnScreen:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E60F0
		Ram Offset 0x1827e72f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screenPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Single
			Default Value: 0