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
		File Offset 0x04FF1C80
		Ram Offset 0x184ff2e80
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF1C40
		Ram Offset 0x184ff2e40
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF1CC0
		Ram Offset 0x184ff2ec0
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF1790
		Ram Offset 0x184ff2990
		Virtual Method Slot: 65535

	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF17D0
		Ram Offset 0x184ff29d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: LimitSwing:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF1A40
		Ram Offset 0x184ff2c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF1D00
		Ram Offset 0x184ff2f00
		Virtual Method Slot: 65535
