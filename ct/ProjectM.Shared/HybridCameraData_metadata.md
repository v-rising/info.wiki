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
		File Offset 0x01BCBB50
		Ram Offset 0x181bccd50
		Virtual Method Slot: 65535

	Method: get_Resolution:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x0135B780
		Ram Offset 0x18135c980
		Virtual Method Slot: 65535

	Method: get_NearClipPlane:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x012A1E60
		Ram Offset 0x1812a3060
		Virtual Method Slot: 65535

	Method: get_FarClipPlane:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02644340
		Ram Offset 0x182645540
		Virtual Method Slot: 65535

	Method: get_AspectRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02644310
		Ram Offset 0x182645510
		Virtual Method Slot: 65535

	Method: get_ProjectionMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x033C7620
		Ram Offset 0x1833c8820
		Virtual Method Slot: 65535

	Method: ViewportPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x033C7380
		Ram Offset 0x1833c8580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenPointToRay:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Ray
		File Offset 0x033C71D0
		Ram Offset 0x1833c83d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToWorldPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x033C72E0
		Ram Offset 0x1833c84e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ScreenToViewPortPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x033C7280
		Ram Offset 0x1833c8480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IsOnScreen:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033C7170
		Ram Offset 0x1833c8370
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
		File Offset 0x033C7420
		Ram Offset 0x1833c8620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToScreenPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x033C7500
		Ram Offset 0x1833c8700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ViewportToWorldPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x033C7480
		Ram Offset 0x1833c8680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: WorldToViewportPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x033C75A0
		Ram Offset 0x1833c87a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 