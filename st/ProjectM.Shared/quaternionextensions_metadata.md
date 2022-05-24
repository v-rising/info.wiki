Type: quaternionextensions:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: radToDeg
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 57.295776

	Static Field: degToRad
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.017453292

	Static Field: kEpsilonNormalSqrt
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1E-15

	Method: RotateTowards:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x00689CD0
		Ram Offset 0x18068a8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 2:
			Name: maxDegreesDelta
			Type: System.Single
			Default Value: 
	Method: Angle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00689BF0
		Ram Offset 0x18068a7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetForward:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00795AA0
		Ram Offset 0x1807966a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetBackward:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00795300
		Ram Offset 0x180795f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetRight:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00795E60
		Ram Offset 0x180796a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetLeft:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00795C80
		Ram Offset 0x180796880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetUp:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00796040
		Ram Offset 0x180796c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetDown:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x007954E0
		Ram Offset 0x1807960e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetEulerAngles:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x007956C0
		Ram Offset 0x1807962c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: NormalizeAngles:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x00796250
		Ram Offset 0x180796e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angles
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: NormalizeAngle:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00796220
		Ram Offset 0x180796e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: SqrMagnitude:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00796330
		Ram Offset 0x180796f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vector
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Angle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00795180
		Ram Offset 0x180795d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.float2
			Default Value: 