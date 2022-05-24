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
		File Offset 0x0387E9D0
		Ram Offset 0x18387f5d0
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387E990
		Ram Offset 0x18387f590
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387EA30
		Ram Offset 0x18387f630
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387E520
		Ram Offset 0x18387f120
		Virtual Method Slot: 65535

	Method: SetSpline:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387EA10
		Ram Offset 0x18387f610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyframes
			Type: UnityEngine.Keyframe[]
			Default Value: 
	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387E560
		Ram Offset 0x18387f160
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: LimitSwing:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387E620
		Ram Offset 0x18387f220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387EA70
		Ram Offset 0x18387f670
		Virtual Method Slot: 65535
