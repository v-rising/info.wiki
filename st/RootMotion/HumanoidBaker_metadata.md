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
		File Offset 0x039B7CE0
		Ram Offset 0x1839b88e0
		Virtual Method Slot: 65535

	Method: GetCharacterRoot:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x039B81C0
		Ram Offset 0x1839b8dc0
		Virtual Method Slot: 4

	Method: OnStartBaking:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B8A30
		Ram Offset 0x1839b9630
		Virtual Method Slot: 5

	Method: OnSetLoopFrame:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B8910
		Ram Offset 0x1839b9510
		Virtual Method Slot: 6

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: OnSetCurves:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B81E0
		Ram Offset 0x1839b8de0
		Virtual Method Slot: 7

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: OnSetKeyframes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B8460
		Ram Offset 0x1839b9060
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
		File Offset 0x039B8B40
		Ram Offset 0x1839b9740
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B8C60
		Ram Offset 0x1839b9860
		Virtual Method Slot: 65535
