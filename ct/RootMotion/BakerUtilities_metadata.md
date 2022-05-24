Type: RootMotion.BakerUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: ReduceKeyframes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516A970
		Ram Offset 0x18516bb70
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
		File Offset 0x0516A400
		Ram Offset 0x18516b600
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
		File Offset 0x0516A9B0
		Ram Offset 0x18516bbb0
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curve
			Type: UnityEngine.AnimationCurve
			Default Value: 
	Method: EnsureQuaternionContinuity:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x0516A150
		Ram Offset 0x18516b350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lastQ
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 