Type: ProjectM.HybridCameraData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: Viewport
		Type: Viewport
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ViewMatrix
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: Rotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: get_FieldOfView:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00DBEDA0
		Ram Offset 0x180dbf9a0
		Virtual Method Slot: 65535

	Method: get_Resolution:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x018A0D70
		Ram Offset 0x1818a1970
		Virtual Method Slot: 65535

	Method: get_NearClipPlane:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00D01E40
		Ram Offset 0x180d02a40
		Virtual Method Slot: 65535

	Method: get_FarClipPlane:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0A210
		Ram Offset 0x180e0ae10
		Virtual Method Slot: 65535

	Method: get_AspectRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0A1E0
		Ram Offset 0x180e0ade0
		Virtual Method Slot: 65535

	Method: get_ProjectionMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x018A0D40
		Ram Offset 0x1818a1940
		Virtual Method Slot: 65535

	Method: ViewportPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x018A0AA0
		Ram Offset 0x1818a16a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x018A08F0
		Ram Offset 0x1818a14f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToWorldPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x018A0A00
		Ram Offset 0x1818a1600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToViewPortPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x018A09A0
		Ram Offset 0x1818a15a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IsOnScreen:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A0890
		Ram Offset 0x1818a1490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screenPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Single
			Default Value: 0
	Method: ViewportToScreenPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x018A0B40
		Ram Offset 0x1818a1740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToScreenPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x018A0C20
		Ram Offset 0x1818a1820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ViewportToWorldPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x018A0BA0
		Ram Offset 0x1818a17a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToViewportPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x018A0CC0
		Ram Offset 0x1818a18c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 