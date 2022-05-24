Type: RootMotion.V3Tools:
	Base Class: 
		System.Object

	Interfaces:

	Method: Lerp:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04FF7870
		Ram Offset 0x184ff8a70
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
		File Offset 0x04FF7D00
		Ram Offset 0x184ff8f00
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
		File Offset 0x04FF76A0
		Ram Offset 0x184ff88a0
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
		File Offset 0x04FF75A0
		Ram Offset 0x184ff87a0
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
		File Offset 0x04FF73A0
		Ram Offset 0x184ff85a0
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
		File Offset 0x04FF6F60
		Ram Offset 0x184ff8160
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
		File Offset 0x04FF7160
		Ram Offset 0x184ff8360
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
		File Offset 0x04FF7960
		Ram Offset 0x184ff8b60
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
		File Offset 0x04FF7B00
		Ram Offset 0x184ff8d00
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
		File Offset 0x04FF7D90
		Ram Offset 0x184ff8f90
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
		File Offset 0x04FF7760
		Ram Offset 0x184ff8960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: point
			Type: UnityEngine.Vector3
			Default Value: 