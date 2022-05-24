Type: RootMotion.BipedReferences:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.BipedReferences/AutoDetectParams

	Field: root
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: pelvis
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: leftThigh
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: leftCalf
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: leftFoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rightThigh
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: rightCalf
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: rightFoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: leftUpperArm
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x50
		Has Default: False

	Field: leftForearm
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: leftHand
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x60
		Has Default: False

	Field: rightUpperArm
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: rightForearm
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x70
		Has Default: False

	Field: rightHand
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x78
		Has Default: False

	Field: head
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: spine
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: eyes
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x90
		Has Default: False

	Method: get_isFilled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A48DD0
		Ram Offset 0x183a499d0
		Virtual Method Slot: 4

	Method: get_isEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FFC7D0
		Ram Offset 0x181ffd3d0
		Virtual Method Slot: 65535

	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A47320
		Ram Offset 0x183a47f20
		Virtual Method Slot: 5

		Parameter 0:
			Name: includeRoot
			Type: System.Boolean
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A45BD0
		Ram Offset 0x183a467d0
		Virtual Method Slot: 6

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: ignoreRoot
			Type: System.Boolean
			Default Value: False
	Method: AutoDetectReferences:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A458F0
		Ram Offset 0x183a464f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: autoDetectParams
			Type: RootMotion.BipedReferences/AutoDetectParams
			Default Value: 
	Method: DetectReferencesByNaming:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A461F0
		Ram Offset 0x183a46df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: autoDetectParams
			Type: RootMotion.BipedReferences/AutoDetectParams
			Default Value: 
	Method: AssignHumanoidReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A45360
		Ram Offset 0x183a45f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
		Parameter 2:
			Name: autoDetectParams
			Type: RootMotion.BipedReferences/AutoDetectParams
			Default Value: 
	Method: SetupError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A48670
		Ram Offset 0x183a49270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: SetupWarning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A487C0
		Ram Offset 0x183a493c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: IsNeckBone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A477A0
		Ram Offset 0x183a483a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: leftUpperArm
			Type: UnityEngine.Transform
			Default Value: 
	Method: AddBoneToEyes:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44FC0
		Ram Offset 0x183a45bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 2:
			Name: autoDetectParams
			Type: RootMotion.BipedReferences/AutoDetectParams
			Default Value: 
	Method: AddBoneToSpine:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A451D0
		Ram Offset 0x183a45dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 2:
			Name: autoDetectParams
			Type: RootMotion.BipedReferences/AutoDetectParams
			Default Value: 
	Method: DetectLimb:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A46060
		Ram Offset 0x183a46c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneType
			Type: RootMotion.BipedNaming/BoneType
			Default Value: 
		Parameter 1:
			Name: boneSide
			Type: RootMotion.BipedNaming/BoneSide
			Default Value: 
		Parameter 2:
			Name: firstBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: secondBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: lastBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 5:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: AddBoneToHierarchy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A450D0
		Ram Offset 0x183a45cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: LimbError:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A47890
		Ram Offset 0x183a48490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone1
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: bone2
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: bone3
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: LimbWarning:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A47FB0
		Ram Offset 0x183a48bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone1
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: bone2
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: bone3
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: SpineError:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A488B0
		Ram Offset 0x183a494b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: SpineWarning:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: EyesError:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A46DA0
		Ram Offset 0x183a479a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: EyesWarning:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: RootHeightWarning:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A483D0
		Ram Offset 0x183a48fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: FacingAxisWarning:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A46FD0
		Ram Offset 0x183a47bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: GetVerticalOffset:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x03A47260
		Ram Offset 0x183a47e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p1
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: p2
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A48D50
		Ram Offset 0x183a49950
		Virtual Method Slot: 65535
