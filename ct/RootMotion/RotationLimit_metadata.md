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
		File Offset 0x04FF5070
		Ram Offset 0x184ff6270
		Virtual Method Slot: 65535

	Method: SetDefaultLocalRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF50B0
		Ram Offset 0x184ff62b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localRotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: GetLimitedLocalRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF4A50
		Ram Offset 0x184ff5c50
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
		File Offset 0x04FF47A0
		Ram Offset 0x184ff59a0
		Virtual Method Slot: 65535

	Method: Disable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF4A20
		Ram Offset 0x184ff5c20
		Virtual Method Slot: 65535

	Method: get_secondaryAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04FF5170
		Ram Offset 0x184ff6370
		Virtual Method Slot: 65535

	Method: get_crossAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04FF5100
		Ram Offset 0x184ff6300
		Virtual Method Slot: 65535

	Method: get_defaultLocalRotationOverride:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76A90
		Ram Offset 0x180c77c90
		Virtual Method Slot: 65535

	Method: set_defaultLocalRotationOverride:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5190
		Ram Offset 0x184ff6390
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
		File Offset 0x04FF4920
		Ram Offset 0x184ff5b20
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF4C10
		Ram Offset 0x184ff5e10
		Virtual Method Slot: 65535

	Method: LogWarning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF5040
		Ram Offset 0x184ff6240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Limit1DOF:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF4D90
		Ram Offset 0x184ff5f90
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
		File Offset 0x04FF4E60
		Ram Offset 0x184ff6060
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
		File Offset 0x04FF4B90
		Ram Offset 0x184ff5d90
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
		File Offset 0x04FF50C0
		Ram Offset 0x184ff62c0
		Virtual Method Slot: 65535
