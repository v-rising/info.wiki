Type: RootMotion.FinalIK.BodyTilt:
	Base Class: 
		RootMotion.FinalIK.OffsetModifier

	Interfaces:

	Field: tiltSpeed
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: tiltSensitivity
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: poseLeft
		Type: RootMotion.FinalIK.OffsetPose
		Offset in Defining Type: 0x38
		Has Default: False

	Field: poseRight
		Type: RootMotion.FinalIK.OffsetPose
		Offset in Defining Type: 0x40
		Has Default: False

	Field: tiltAngle
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: lastForward
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: Start:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x051764D0
		Ram Offset 0x1851776d0
		Virtual Method Slot: 5

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x051762D0
		Ram Offset 0x1851774d0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05176520
		Ram Offset 0x185177720
		Virtual Method Slot: 65535
