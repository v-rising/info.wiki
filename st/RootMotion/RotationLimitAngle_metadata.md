Type: RootMotion.FinalIK.RotationLimitAngle:
	Base Class: 
		RootMotion.FinalIK.RotationLimit

	Interfaces:

	Field: limit
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: twistLimit
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387BF90
		Ram Offset 0x18387cb90
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387BF50
		Ram Offset 0x18387cb50
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387BFD0
		Ram Offset 0x18387cbd0
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387BAA0
		Ram Offset 0x18387c6a0
		Virtual Method Slot: 65535

	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387BAE0
		Ram Offset 0x18387c6e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: LimitSwing:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387BD50
		Ram Offset 0x18387c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387C010
		Ram Offset 0x18387cc10
		Virtual Method Slot: 65535
