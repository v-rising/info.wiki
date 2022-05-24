Type: RootMotion.FinalIK.FBBIKHeadEffector:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.FBBIKHeadEffector/BendBone

	Field: ik
		Type: RootMotion.FinalIK.FullBodyBipedIK
		Offset in Defining Type: 0x18
		Has Default: False

	Field: positionWeight
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: bodyWeight
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: thighWeight
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: handsPullBody
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: rotationWeight
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: bodyClampWeight
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: headClampWeight
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: bendWeight
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: bendBones
		Type: RootMotion.FinalIK.FBBIKHeadEffector/BendBone[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CCDWeight
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: roll
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: damper
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CCDBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: postStretchWeight
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: maxStretch
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: stretchDamper
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: fixHead
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: stretchBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: chestDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: chestDirectionWeight
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: chestBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OnPostHeadEffectorFK
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x90
		Has Default: False

	Field: offset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x98
		Has Default: False

	Field: headToBody
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: headToLeftThigh
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: headToRightThigh
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: leftShoulderPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: rightShoulderPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: shoulderDist
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: leftShoulderDist
		Type: System.Single
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: rightShoulderDist
		Type: System.Single
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: chestRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: headRotationRelativeToRoot
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xFC
		Has Default: False

	Field: ccdDefaultLocalRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x110
		Has Default: False

	Field: headLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x118
		Has Default: False

	Field: headLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x124
		Has Default: False

	Field: stretchLocalPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x138
		Has Default: False

	Field: stretchLocalRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x140
		Has Default: False

	Field: chestLocalPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x148
		Has Default: False

	Field: chestLocalRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x150
		Has Default: False

	Field: bendBonesCount
		Type: System.Int32
		Offset in Defining Type: 0x158
		Has Default: False

	Field: ccdBonesCount
		Type: System.Int32
		Offset in Defining Type: 0x15C
		Has Default: False

	Field: stretchBonesCount
		Type: System.Int32
		Offset in Defining Type: 0x160
		Has Default: False

	Field: chestBonesCount
		Type: System.Int32
		Offset in Defining Type: 0x164
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4F2E0
		Ram Offset 0x183a4fee0
		Virtual Method Slot: 65535

	Method: OnStoreDefaultLocalState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4E2D0
		Ram Offset 0x183a4eed0
		Virtual Method Slot: 65535

	Method: OnFixTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4D230
		Ram Offset 0x183a4de30
		Virtual Method Slot: 65535

	Method: OnPreRead:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4D9B0
		Ram Offset 0x183a4e5b0
		Virtual Method Slot: 65535

	Method: SpineBend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4EF10
		Ram Offset 0x183a4fb10
		Virtual Method Slot: 65535

	Method: CCDPass:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4B880
		Ram Offset 0x183a4c480
		Virtual Method Slot: 65535

	Method: Iterate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4BFB0
		Ram Offset 0x183a4cbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iteration
			Type: System.Int32
			Default Value: 
	Method: OnPostUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4D7B0
		Ram Offset 0x183a4e3b0
		Virtual Method Slot: 65535

	Method: ChestDirection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4BD00
		Ram Offset 0x183a4c900
		Virtual Method Slot: 65535

	Method: PostStretching:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4E990
		Ram Offset 0x183a4f590
		Virtual Method Slot: 65535

	Method: LerpSolverPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4CD00
		Ram Offset 0x183a4d900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.IKEffector
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: offset
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4EDB0
		Ram Offset 0x183a4f9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos1
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: pos2
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: nominalDistance
			Type: System.Single
			Default Value: 
	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4CE90
		Ram Offset 0x183a4da90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A4F710
		Ram Offset 0x183a50310
		Virtual Method Slot: 65535
