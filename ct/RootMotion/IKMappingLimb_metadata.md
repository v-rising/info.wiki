Type: RootMotion.FinalIK.IKMappingLimb:
	Base Class: 
		RootMotion.FinalIK.IKMapping

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKMappingLimb/BoneMapType

	Field: parentBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: bone1
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: bone2
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: bone3
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: maintainRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: updatePlaneRotations
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: boneMapParent
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x40
		Has Default: False

	Field: boneMap1
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x48
		Has Default: False

	Field: boneMap2
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x50
		Has Default: False

	Field: boneMap3
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x58
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050E05F0
		Ram Offset 0x1850e17f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolver
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetBoneMap:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMapping/BoneMap
		File Offset 0x050E0260
		Ram Offset 0x1850e1460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneMap
			Type: RootMotion.FinalIK.IKMappingLimb/BoneMapType
			Default Value: 
	Method: SetLimbOrientation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0780
		Ram Offset 0x1850e1980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: upper
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: lower
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0EC0
		Ram Offset 0x1850e20c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0D70
		Ram Offset 0x1850e1f70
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
			Name: parentBone
			Type: UnityEngine.Transform
			Default Value: 
	Method: SetBones:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0710
		Ram Offset 0x1850e1910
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
			Name: parentBone
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0B30
		Ram Offset 0x1850e1d30
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E01A0
		Ram Offset 0x1850e13a0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0330
		Ram Offset 0x1850e1530
		Virtual Method Slot: 5

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: ReadPose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0690
		Ram Offset 0x1850e1890
		Virtual Method Slot: 65535

	Method: WritePose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0BE0
		Ram Offset 0x1850e1de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: fullBody
			Type: System.Boolean
			Default Value: 