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
		File Offset 0x04FF2140
		Ram Offset 0x184ff3340
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF2100
		Ram Offset 0x184ff3300
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF2180
		Ram Offset 0x184ff3380
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF1D50
		Ram Offset 0x184ff2f50
		Virtual Method Slot: 65535

	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF20B0
		Ram Offset 0x184ff32b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: LimitHinge:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF1D90
		Ram Offset 0x184ff2f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF21C0
		Ram Offset 0x184ff33c0
		Virtual Method Slot: 65535
