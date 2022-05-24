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
		File Offset 0x01BB2F90
		Ram Offset 0x181bb4190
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
		File Offset 0x01BB2EB0
		Ram Offset 0x181bb40b0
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
		File Offset 0x01CFD580
		Ram Offset 0x181cfe780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetBackward:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFCDE0
		Ram Offset 0x181cfdfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetRight:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFD940
		Ram Offset 0x181cfeb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetLeft:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFD760
		Ram Offset 0x181cfe960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetUp:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFDB20
		Ram Offset 0x181cfed20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetDown:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFCFC0
		Ram Offset 0x181cfe1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: quaternion
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetEulerAngles:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFD1A0
		Ram Offset 0x181cfe3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: NormalizeAngles:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x01CFDD30
		Ram Offset 0x181cfef30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angles
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: NormalizeAngle:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01CFDD00
		Ram Offset 0x181cfef00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: SqrMagnitude:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0129C3F0
		Ram Offset 0x18129d5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vector
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Angle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01CFCC60
		Ram Offset 0x181cfde60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.float2
			Default Value: 