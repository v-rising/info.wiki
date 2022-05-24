Type: RootMotion.FinalIK.IKSolverVR:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKSolverVR/Arm
		RootMotion.FinalIK.IKSolverVR/BodyPart
		RootMotion.FinalIK.IKSolverVR/Footstep
		RootMotion.FinalIK.IKSolverVR/Leg
		RootMotion.FinalIK.IKSolverVR/Locomotion
		RootMotion.FinalIK.IKSolverVR/Spine
		RootMotion.FinalIK.IKSolverVR/PositionOffset
		RootMotion.FinalIK.IKSolverVR/RotationOffset
		RootMotion.FinalIK.IKSolverVR/VirtualBone

	Field: solverTransforms
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: hasChest
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: hasNeck
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: hasShoulders
		Type: System.Boolean
		Offset in Defining Type: 0x62
		Has Default: False

	Field: hasToes
		Type: System.Boolean
		Offset in Defining Type: 0x63
		Has Default: False

	Field: hasLegs
		Type: System.Boolean
		Offset in Defining Type: 0x64
		Has Default: False

	Field: readPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: readRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: solvedPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: solvedRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: defaultLocalRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: defaultLocalPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: rootVelocity
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x98
		Has Default: False

	Field: bodyOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: supportLegIndex
		Type: System.Int32
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: lastLOD
		Type: System.Int32
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: LOD
		Type: System.Int32
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: plantFeet
		Type: System.Boolean
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: <rootBone>k__BackingField
		Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: spine
		Type: RootMotion.FinalIK.IKSolverVR/Spine
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: leftArm
		Type: RootMotion.FinalIK.IKSolverVR/Arm
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: rightArm
		Type: RootMotion.FinalIK.IKSolverVR/Arm
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: leftLeg
		Type: RootMotion.FinalIK.IKSolverVR/Leg
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: rightLeg
		Type: RootMotion.FinalIK.IKSolverVR/Leg
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: locomotion
		Type: RootMotion.FinalIK.IKSolverVR/Locomotion
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: legs
		Type: RootMotion.FinalIK.IKSolverVR/Leg[]
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: arms
		Type: RootMotion.FinalIK.IKSolverVR/Arm[]
		Offset in Defining Type: 0x100
		Has Default: False

	Field: raycastOriginPelvis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x108
		Has Default: False

	Field: lastOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x114
		Has Default: False

	Method: SetToReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B9900
		Ram Offset 0x1837ba500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.FinalIK.VRIK/References
			Default Value: 
	Method: GuessHandOrientations:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B7DD0
		Ram Offset 0x1837b89d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.FinalIK.VRIK/References
			Default Value: 
		Parameter 1:
			Name: onlyIfZero
			Type: System.Boolean
			Default Value: 
	Method: DefaultAnimationCurves:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B6C20
		Ram Offset 0x1837b7820
		Virtual Method Slot: 65535

	Method: AddPositionOffset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B66E0
		Ram Offset 0x1837b72e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positionOffset
			Type: RootMotion.FinalIK.IKSolverVR/PositionOffset
			Default Value: 
		Parameter 1:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: AddRotationOffset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B69E0
		Ram Offset 0x1837b75e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotationOffset
			Type: RootMotion.FinalIK.IKSolverVR/RotationOffset
			Default Value: 
		Parameter 1:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: AddRotationOffset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B6B20
		Ram Offset 0x1837b7720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotationOffset
			Type: RootMotion.FinalIK.IKSolverVR/RotationOffset
			Default Value: 
		Parameter 1:
			Name: value
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: AddPlatformMotion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B6570
		Ram Offset 0x1837b7170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deltaPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: deltaRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: platformPivot
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B97B0
		Ram Offset 0x1837ba3b0
		Virtual Method Slot: 65535

	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037BB5E0
		Ram Offset 0x1837bc1e0
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B6DC0
		Ram Offset 0x1837b79c0
		Virtual Method Slot: 8

	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x037B7B60
		Ram Offset 0x1837b8760
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037B7B00
		Ram Offset 0x1837b8700
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037B87B0
		Ram Offset 0x1837b93b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetNormal:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037B7010
		Ram Offset 0x1837b7c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GuessWristToPalmAxis:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037B85D0
		Ram Offset 0x1837b91d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hand
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: forearm
			Type: UnityEngine.Transform
			Default Value: 
	Method: GuessPalmToThumbAxis:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037B8100
		Ram Offset 0x1837b8d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hand
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: forearm
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetSineKeyframes:
		Accessibility: Private
		Return Type: UnityEngine.Keyframe[]
		File Offset 0x037B7C60
		Ram Offset 0x1837b8860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mag
			Type: System.Single
			Default Value: 
	Method: UpdateSolverTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037BB7C0
		Ram Offset 0x1837bc3c0
		Virtual Method Slot: 65535

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B8A50
		Ram Offset 0x1837b9650
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B8AB0
		Ram Offset 0x1837b96b0
		Virtual Method Slot: 11

	Method: WriteTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037BB980
		Ram Offset 0x1837bc580
		Virtual Method Slot: 65535

	Method: Read:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037B9090
		Ram Offset 0x1837b9c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positions
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 1:
			Name: rotations
			Type: UnityEngine.Quaternion[]
			Default Value: 
		Parameter 2:
			Name: hasChest
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: hasNeck
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: hasShoulders
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: hasToes
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: hasLegs
			Type: System.Boolean
			Default Value: 
	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037B9C90
		Ram Offset 0x1837ba890
		Virtual Method Slot: 65535

	Method: GetPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037B7BC0
		Ram Offset 0x1837b87c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetRotation:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x037B7C10
		Ram Offset 0x1837b8810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_rootBone:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
		File Offset 0x00CD07B0
		Ram Offset 0x180cd13b0
		Virtual Method Slot: 65535

	Method: set_rootBone:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BB2E0
		Ram Offset 0x1818bbee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
			Default Value: 
	Method: Write:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037BBF80
		Ram Offset 0x1837bcb80
		Virtual Method Slot: 65535

	Method: GetPelvisOffset:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037B7330
		Ram Offset 0x1837b7f30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037BC140
		Ram Offset 0x1837bcd40
		Virtual Method Slot: 65535
