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
		File Offset 0x01BCBB60
		Ram Offset 0x181bccd60
		Virtual Method Slot: 65535

	Method: set_pelvisTargetRight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03993600
		Ram Offset 0x183994800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051111F0
		Ram Offset 0x1851123f0
		Virtual Method Slot: 65535

	Method: Calibrate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x051114F0
		Ram Offset 0x1851126f0
		Virtual Method Slot: 65535

	Method: Calibrate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05111310
		Ram Offset 0x185112510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: RootMotion.FinalIK.VRIKCalibrator/CalibrationData
			Default Value: 
	Method: OnPreUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051118A0
		Ram Offset 0x185112aa0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05111770
		Ram Offset 0x185112970
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
