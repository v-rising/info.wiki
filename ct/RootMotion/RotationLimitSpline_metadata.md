Type: RootMotion.FinalIK.RotationLimitSpline:
	Base Class: 
		RootMotion.FinalIK.RotationLimit

	Interfaces:

	Field: twistLimit
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: spline
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF46C0
		Ram Offset 0x184ff58c0
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF4680
		Ram Offset 0x184ff5880
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF4720
		Ram Offset 0x184ff5920
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF4210
		Ram Offset 0x184ff5410
		Virtual Method Slot: 65535

	Method: SetSpline:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF4700
		Ram Offset 0x184ff5900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyframes
			Type: UnityEngine.Keyframe[]
			Default Value: 
	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF4250
		Ram Offset 0x184ff5450
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: LimitSwing:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF4310
		Ram Offset 0x184ff5510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF4760
		Ram Offset 0x184ff5960
		Virtual Method Slot: 65535
