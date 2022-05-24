Type: RootMotion.HumanoidBaker:
	Base Class: 
		RootMotion.Baker

	Interfaces:

	Field: bakeHandIK
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: IKKeyReductionError
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: muscleFrameRateDiv
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Field: bakerMuscles
		Type: RootMotion.BakerMuscle[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: rootQT
		Type: RootMotion.BakerHumanoidQT
		Offset in Defining Type: 0x88
		Has Default: False

	Field: leftFootQT
		Type: RootMotion.BakerHumanoidQT
		Offset in Defining Type: 0x90
		Has Default: False

	Field: rightFootQT
		Type: RootMotion.BakerHumanoidQT
		Offset in Defining Type: 0x98
		Has Default: False

	Field: leftHandQT
		Type: RootMotion.BakerHumanoidQT
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: rightHandQT
		Type: RootMotion.BakerHumanoidQT
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: muscles
		Type: System.Single[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: pose
		Type: UnityEngine.HumanPose
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: handler
		Type: UnityEngine.HumanPoseHandler
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: bodyPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: bodyRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xF4
		Has Default: False

	Field: mN
		Type: System.Int32
		Offset in Defining Type: 0x104
		Has Default: False

	Field: lastBodyRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x108
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050DB440
		Ram Offset 0x1850dc640
		Virtual Method Slot: 65535

	Method: GetCharacterRoot:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x050DB920
		Ram Offset 0x1850dcb20
		Virtual Method Slot: 4

	Method: OnStartBaking:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050DC190
		Ram Offset 0x1850dd390
		Virtual Method Slot: 5

	Method: OnSetLoopFrame:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050DC070
		Ram Offset 0x1850dd270
		Virtual Method Slot: 6

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: OnSetCurves:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050DB940
		Ram Offset 0x1850dcb40
		Virtual Method Slot: 7

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: OnSetKeyframes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050DBBC0
		Ram Offset 0x1850dcdc0
		Virtual Method Slot: 8

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: lastFrame
			Type: System.Boolean
			Default Value: 
	Method: UpdateHumanPose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050DC2A0
		Ram Offset 0x1850dd4a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050DC3C0
		Ram Offset 0x1850dd5c0
		Virtual Method Slot: 65535
