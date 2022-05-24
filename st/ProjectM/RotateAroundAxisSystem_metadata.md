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
		File Offset 0x04A0C720
		Ram Offset 0x184a0d320
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A0C800
		Ram Offset 0x184a0d400
		Virtual Method Slot: 13

	Method: Rotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x04A0C930
		Ram Offset 0x184a0d530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: GetScale:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01A01270
		Ram Offset 0x181a01e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: matrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
	Method: ScaleBy:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x04A0CC30
		Ram Offset 0x184a0d830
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
		File Offset 0x04A0C5F0
		Ram Offset 0x184a0d1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: f
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
