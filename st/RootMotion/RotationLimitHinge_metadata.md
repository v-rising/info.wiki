Type: RootMotion.FinalIK.RotationLimitHinge:
	Base Class: 
		RootMotion.FinalIK.RotationLimit

	Interfaces:

	Field: useLimits
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: min
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: max
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: zeroAxisDisplayOffset
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: lastRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x48
		Has Default: False

	Field: lastAngle
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387C450
		Ram Offset 0x18387d050
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387C410
		Ram Offset 0x18387d010
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387C490
		Ram Offset 0x18387d090
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387C060
		Ram Offset 0x18387cc60
		Virtual Method Slot: 65535

	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387C3C0
		Ram Offset 0x18387cfc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: LimitHinge:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387C0A0
		Ram Offset 0x18387cca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387C4D0
		Ram Offset 0x18387d0d0
		Virtual Method Slot: 65535
