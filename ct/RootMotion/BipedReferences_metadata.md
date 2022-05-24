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
		File Offset 0x05175E90
		Ram Offset 0x185177090
		Virtual Method Slot: 4

	Method: get_isEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x010306B0
		Ram Offset 0x1810318b0
		Virtual Method Slot: 65535

	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x051743E0
		Ram Offset 0x1851755e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: includeRoot
			Type: System.Boolean
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05172C90
		Ram Offset 0x185173e90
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
		File Offset 0x051729B0
		Ram Offset 0x185173bb0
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
		File Offset 0x051732B0
		Ram Offset 0x1851744b0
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
		File Offset 0x05172420
		Ram Offset 0x185173620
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
		File Offset 0x05175730
		Ram Offset 0x185176930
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
		File Offset 0x05175880
		Ram Offset 0x185176a80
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
		File Offset 0x05174860
		Ram Offset 0x185175a60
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
		File Offset 0x05172080
		Ram Offset 0x185173280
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
		File Offset 0x05172290
		Ram Offset 0x185173490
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
		File Offset 0x05173120
		Ram Offset 0x185174320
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
		File Offset 0x05172190
		Ram Offset 0x185173390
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
		File Offset 0x05174950
		Ram Offset 0x185175b50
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
		File Offset 0x05175070
		Ram Offset 0x185176270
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
		File Offset 0x05175970
		Ram Offset 0x185176b70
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
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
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
		File Offset 0x05173E60
		Ram Offset 0x185175060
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
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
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
		File Offset 0x05175490
		Ram Offset 0x185176690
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
		File Offset 0x05174090
		Ram Offset 0x185175290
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
		File Offset 0x05174320
		Ram Offset 0x185175520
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
		File Offset 0x05175E10
		Ram Offset 0x185177010
		Virtual Method Slot: 65535
