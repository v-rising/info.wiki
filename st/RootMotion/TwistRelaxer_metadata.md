Type: RootMotion.FinalIK.TwistRelaxer:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: ik
		Type: RootMotion.FinalIK.IK
		Offset in Defining Type: 0x18
		Has Default: False

	Field: parent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: child
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: parentChildCrossfade
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: twistAngleOffset
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: twistAxis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: axis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x48
		Has Default: False

	Field: axisRelativeToParentDefault
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x54
		Has Default: False

	Field: axisRelativeToChildDefault
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Relax:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03880900
		Ram Offset 0x183881500
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03880CE0
		Ram Offset 0x1838818e0
		Virtual Method Slot: 65535

	Method: OnPostUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03880880
		Ram Offset 0x183881480
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038806D0
		Ram Offset 0x1838812d0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03880750
		Ram Offset 0x183881350
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03881210
		Ram Offset 0x183881e10
		Virtual Method Slot: 65535
