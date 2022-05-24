Type: RootMotion.V3Tools:
	Base Class: 
		System.Object

	Interfaces:

	Method: Lerp:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03881B80
		Ram Offset 0x183882780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromVector
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: toVector
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: Slerp:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03882010
		Ram Offset 0x183882c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromVector
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: toVector
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: ExtractVertical:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x038819B0
		Ram Offset 0x1838825b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: verticalAxis
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: ExtractHorizontal:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x038818B0
		Ram Offset 0x1838824b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: normal
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: ClampDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x038816B0
		Ram Offset 0x1838822b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: normalDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: clampWeight
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: clampSmoothing
			Type: System.Int32
			Default Value: 
	Method: ClampDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03881270
		Ram Offset 0x183881e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: normalDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: clampWeight
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: clampSmoothing
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: changed
			Type: System.Boolean
			Default Value: 
	Method: ClampDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03881470
		Ram Offset 0x183882070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: normalDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: clampWeight
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: clampSmoothing
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: clampValue
			Type: System.Single
			Default Value: 
	Method: LineToPlane:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03881C70
		Ram Offset 0x183882870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: origin
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: planeNormal
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: planePoint
			Type: UnityEngine.Vector3
			Default Value: 
	Method: PointToPlane:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03881E10
		Ram Offset 0x183882a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: planePosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: planeNormal
			Type: UnityEngine.Vector3
			Default Value: 
	Method: TransformPointUnscaled:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x038820A0
		Ram Offset 0x183882ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: point
			Type: UnityEngine.Vector3
			Default Value: 
	Method: InverseTransformPointUnscaled:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03881A70
		Ram Offset 0x183882670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: point
			Type: UnityEngine.Vector3
			Default Value: 