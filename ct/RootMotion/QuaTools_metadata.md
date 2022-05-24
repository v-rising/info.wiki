Type: RootMotion.QuaTools:
	Base Class: 
		System.Object

	Interfaces:

	Method: Lerp:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FEE410
		Ram Offset 0x184fef610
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
		File Offset 0x04FEE6D0
		Ram Offset 0x184fef8d0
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
		File Offset 0x04FEE480
		Ram Offset 0x184fef680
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
		File Offset 0x04FEE740
		Ram Offset 0x184fef940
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
		File Offset 0x04FEDFC0
		Ram Offset 0x184fef1c0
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
		File Offset 0x04FEE650
		Ram Offset 0x184fef850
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
		File Offset 0x04FEE110
		Ram Offset 0x184fef310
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
		File Offset 0x04FEE1C0
		Ram Offset 0x184fef3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ClampRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FEDDD0
		Ram Offset 0x184feefd0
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
		File Offset 0x04FEDCA0
		Ram Offset 0x184feeea0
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
		File Offset 0x04FEE520
		Ram Offset 0x184fef720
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
		File Offset 0x04FEE7E0
		Ram Offset 0x184fef9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: euler
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ToBiPolar:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04FEE8F0
		Ram Offset 0x184fefaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 