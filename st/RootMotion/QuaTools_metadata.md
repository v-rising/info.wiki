Type: RootMotion.QuaTools:
	Base Class: 
		System.Object

	Interfaces:

	Method: Lerp:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03878720
		Ram Offset 0x183879320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: toRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: Slerp:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x038789E0
		Ram Offset 0x1838795e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: toRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: LinearBlend:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03878790
		Ram Offset 0x183879390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SphericalBlend:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03878A50
		Ram Offset 0x183879650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: FromToAroundAxis:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x038782D0
		Ram Offset 0x183878ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: toDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: axis
			Type: UnityEngine.Vector3
			Default Value: 
	Method: RotationToLocalSpace:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03878960
		Ram Offset 0x183879560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: space
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: FromToRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03878420
		Ram Offset 0x183879020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: to
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: GetAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x038784D0
		Ram Offset 0x1838790d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ClampRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x038780E0
		Ram Offset 0x183878ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: clampWeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: clampSmoothing
			Type: System.Int32
			Default Value: 
	Method: ClampAngle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03877FB0
		Ram Offset 0x183878bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: clampWeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: clampSmoothing
			Type: System.Int32
			Default Value: 
	Method: MatchRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03878830
		Ram Offset 0x183879430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: targetforwardAxis
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: targetUpAxis
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: forwardAxis
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: upAxis
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ToBiPolar:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03878AF0
		Ram Offset 0x1838796f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: euler
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ToBiPolar:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03878C00
		Ram Offset 0x183879800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 