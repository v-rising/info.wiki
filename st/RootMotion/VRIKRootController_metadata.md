Type: RootMotion.FinalIK.VRIKRootController:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: <pelvisTargetRight>k__BackingField
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x18
		Has Default: False

	Field: pelvisTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: leftFootTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rightFootTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ik
		Type: RootMotion.FinalIK.VRIK
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_pelvisTargetRight:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00D4CEC0
		Ram Offset 0x180d4dac0
		Virtual Method Slot: 65535

	Method: set_pelvisTargetRight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E8ABA0
		Ram Offset 0x181e8b7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039FC920
		Ram Offset 0x1839fd520
		Virtual Method Slot: 65535

	Method: Calibrate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039FCC20
		Ram Offset 0x1839fd820
		Virtual Method Slot: 65535

	Method: Calibrate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039FCA40
		Ram Offset 0x1839fd640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: RootMotion.FinalIK.VRIKCalibrator/CalibrationData
			Default Value: 
	Method: OnPreUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039FCFD0
		Ram Offset 0x1839fdbd0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039FCEA0
		Ram Offset 0x1839fdaa0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
