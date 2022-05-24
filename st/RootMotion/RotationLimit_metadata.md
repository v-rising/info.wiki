Type: RootMotion.FinalIK.RotationLimit:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: axis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x18
		Has Default: False

	Field: defaultLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x24
		Has Default: False

	Field: <defaultLocalRotationOverride>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: initiated
		Type: System.Boolean
		Offset in Defining Type: 0x35
		Has Default: False

	Field: defaultLocalRotationSet
		Type: System.Boolean
		Offset in Defining Type: 0x36
		Has Default: False

	Method: SetDefaultLocalRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387F380
		Ram Offset 0x18387ff80
		Virtual Method Slot: 65535

	Method: SetDefaultLocalRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387F3C0
		Ram Offset 0x18387ffc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localRotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: GetLimitedLocalRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387ED60
		Ram Offset 0x18387f960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: changed
			Type: System.Boolean
			Default Value: 
	Method: Apply:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0387EAB0
		Ram Offset 0x18387f6b0
		Virtual Method Slot: 65535

	Method: Disable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387ED30
		Ram Offset 0x18387f930
		Virtual Method Slot: 65535

	Method: get_secondaryAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0387F480
		Ram Offset 0x183880080
		Virtual Method Slot: 65535

	Method: get_crossAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0387F410
		Ram Offset 0x183880010
		Virtual Method Slot: 65535

	Method: get_defaultLocalRotationOverride:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3640
		Ram Offset 0x1819e4240
		Virtual Method Slot: 65535

	Method: set_defaultLocalRotationOverride:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387F4A0
		Ram Offset 0x1838800a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387EC30
		Ram Offset 0x18387f830
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387EF20
		Ram Offset 0x18387fb20
		Virtual Method Slot: 65535

	Method: LogWarning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387F350
		Ram Offset 0x18387ff50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Limit1DOF:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387F0A0
		Ram Offset 0x18387fca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: axis
			Type: UnityEngine.Vector3
			Default Value: 
	Method: LimitTwist:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x0387F170
		Ram Offset 0x18387fd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: axis
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: orthoAxis
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: twistLimit
			Type: System.Single
			Default Value: 
	Method: GetOrthogonalAngle:
		Accessibility: Family
		Return Type: System.Single
		File Offset 0x0387EEA0
		Ram Offset 0x18387faa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v1
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: v2
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: normal
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0387F3D0
		Ram Offset 0x18387ffd0
		Virtual Method Slot: 65535
