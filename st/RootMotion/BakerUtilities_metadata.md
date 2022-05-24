Type: RootMotion.BakerUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: ReduceKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3D8B0
		Ram Offset 0x183a3e4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curve
			Type: UnityEngine.AnimationCurve
			Default Value: 
		Parameter 1:
			Name: maxError
			Type: System.Single
			Default Value: 
	Method: GetReducedKeyframes:
		Accessibility: Public
		Return Type: UnityEngine.Keyframe[]
		File Offset 0x03A3D340
		Ram Offset 0x183a3df40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curve
			Type: UnityEngine.AnimationCurve
			Default Value: 
		Parameter 1:
			Name: maxError
			Type: System.Single
			Default Value: 
	Method: SetLoopFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3D8F0
		Ram Offset 0x183a3e4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: curve
			Type: UnityEngine.AnimationCurve
			Default Value: 
	Method: SetTangentMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curve
			Type: UnityEngine.AnimationCurve
			Default Value: 
	Method: EnsureQuaternionContinuity:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03A3D090
		Ram Offset 0x183a3dc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lastQ
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 