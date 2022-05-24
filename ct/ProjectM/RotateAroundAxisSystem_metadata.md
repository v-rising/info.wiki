Type: ProjectM.RotateAroundAxisSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.RotateAroundAxisSystem/RotateJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025C8DC0
		Ram Offset 0x1825c9fc0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025C8EA0
		Ram Offset 0x1825ca0a0
		Virtual Method Slot: 13

	Method: Rotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x025C8FD0
		Ram Offset 0x1825ca1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: GetScale:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x025C8AC0
		Ram Offset 0x1825c9cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: matrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
	Method: ScaleBy:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x025C92D0
		Ram Offset 0x1825ca4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: matrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 1:
			Name: scale
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Invert:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x025C8C90
		Ram Offset 0x1825c9e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: f
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
