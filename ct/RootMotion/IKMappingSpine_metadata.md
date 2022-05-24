Type: RootMotion.FinalIK.IKMappingSpine:
	Base Class: 
		RootMotion.FinalIK.IKMapping

	Interfaces:

	Field: spineBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: leftUpperArmBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: rightUpperArmBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: leftThighBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: rightThighBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: iterations
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: twistWeight
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: rootNodeIndex
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: spine
		Type: RootMotion.FinalIK.IKMapping/BoneMap[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: leftUpperArm
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x50
		Has Default: False

	Field: rightUpperArm
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x58
		Has Default: False

	Field: leftThigh
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x60
		Has Default: False

	Field: rightThigh
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x68
		Has Default: False

	Field: useFABRIK
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050E1CD0
		Ram Offset 0x1850e2ed0
		Virtual Method Slot: 4

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolver
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E3100
		Ram Offset 0x1850e4300
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E2F70
		Ram Offset 0x1850e4170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spineBones
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: leftUpperArmBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: rightUpperArmBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: leftThighBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: rightThighBone
			Type: UnityEngine.Transform
			Default Value: 
	Method: SetBones:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E2950
		Ram Offset 0x1850e3b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spineBones
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: leftUpperArmBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: rightUpperArmBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: leftThighBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: rightThighBone
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E29D0
		Ram Offset 0x1850e3bd0
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E11B0
		Ram Offset 0x1850e23b0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E1460
		Ram Offset 0x1850e2660
		Virtual Method Slot: 5

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: UseFABRIK:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050E2A50
		Ram Offset 0x1850e3c50
		Virtual Method Slot: 65535

	Method: ReadPose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E2550
		Ram Offset 0x1850e3750
		Virtual Method Slot: 65535

	Method: WritePose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E2A80
		Ram Offset 0x1850e3c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: ForwardReach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E1250
		Ram Offset 0x1850e2450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: BackwardReach:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050E0FB0
		Ram Offset 0x1850e21b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: MapToSolverPositions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050E20F0
		Ram Offset 0x1850e32f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 