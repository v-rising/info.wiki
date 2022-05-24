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
		File Offset 0x03A49410
		Ram Offset 0x183a4a010
		Virtual Method Slot: 5

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03A49210
		Ram Offset 0x183a49e10
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A49460
		Ram Offset 0x183a4a060
		Virtual Method Slot: 65535
