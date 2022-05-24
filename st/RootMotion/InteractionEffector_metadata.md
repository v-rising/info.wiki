Type: RootMotion.FinalIK.InteractionEffector:
	Base Class: 
		System.Object

	Interfaces:

	Field: <effectorType>k__BackingField
		Type: RootMotion.FinalIK.FullBodyBipedEffector
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <isPaused>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: <interactionObject>k__BackingField
		Type: RootMotion.FinalIK.InteractionObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: poser
		Type: RootMotion.FinalIK.Poser
		Offset in Defining Type: 0x20
		Has Default: False

	Field: effector
		Type: RootMotion.FinalIK.IKEffector
		Offset in Defining Type: 0x28
		Has Default: False

	Field: timer
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: length
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: fadeInSpeed
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: defaultPositionWeight
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: defaultRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: defaultPull
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: defaultReach
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: defaultPush
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: defaultPushParent
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: defaultBendGoalWeight
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: resetTimer
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: positionWeightUsed
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: rotationWeightUsed
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: pullUsed
		Type: System.Boolean
		Offset in Defining Type: 0x62
		Has Default: False

	Field: reachUsed
		Type: System.Boolean
		Offset in Defining Type: 0x63
		Has Default: False

	Field: pushUsed
		Type: System.Boolean
		Offset in Defining Type: 0x64
		Has Default: False

	Field: pushParentUsed
		Type: System.Boolean
		Offset in Defining Type: 0x65
		Has Default: False

	Field: bendGoalWeightUsed
		Type: System.Boolean
		Offset in Defining Type: 0x66
		Has Default: False

	Field: pickedUp
		Type: System.Boolean
		Offset in Defining Type: 0x67
		Has Default: False

	Field: defaults
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: pickUpOnPostFBBIK
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: pickUpPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: pausePositionRelative
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: pickUpRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x84
		Has Default: False

	Field: pauseRotationRelative
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x94
		Has Default: False

	Field: interactionTarget
		Type: RootMotion.FinalIK.InteractionTarget
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: triggered
		Type: System.Collections.Generic.List`1<System.Boolean>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: interactionSystem
		Type: RootMotion.FinalIK.InteractionSystem
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: started
		Type: System.Boolean
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: get_effectorType:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FullBodyBipedEffector
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_effectorType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: get_isPaused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D061D0
		Ram Offset 0x181d06dd0
		Virtual Method Slot: 65535

	Method: set_isPaused:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FB7040
		Ram Offset 0x181fb7c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_interactionObject:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_interactionObject:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
	Method: get_inInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386CB60
		Ram Offset 0x18386d760
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CAD0
		Ram Offset 0x18386d6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A900
		Ram Offset 0x18386b500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactionSystem
			Type: RootMotion.FinalIK.InteractionSystem
			Default Value: 
	Method: StoreDefaults:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386BD90
		Ram Offset 0x18386c990
		Virtual Method Slot: 65535

	Method: ResetToDefaults:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B040
		Ram Offset 0x18386bc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: Pause:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386AC70
		Ram Offset 0x18386b870
		Virtual Method Slot: 65535

	Method: Resume:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B520
		Ram Offset 0x18386c120
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B5D0
		Ram Offset 0x18386c1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
		Parameter 1:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: fadeInTime
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: interrupt
			Type: System.Boolean
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386C2A0
		Ram Offset 0x18386cea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: get_progress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0386CBC0
		Ram Offset 0x18386d7c0
		Virtual Method Slot: 65535

	Method: TriggerUntriggeredEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386BF80
		Ram Offset 0x18386cb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkTime
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: pickUp
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: pause
			Type: System.Boolean
			Default Value: 
	Method: PickUp:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386ADF0
		Ram Offset 0x18386b9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: Stop:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386BB40
		Ram Offset 0x18386c740
		Virtual Method Slot: 65535

	Method: OnPostFBBIK:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A9D0
		Ram Offset 0x18386b5d0
		Virtual Method Slot: 65535
