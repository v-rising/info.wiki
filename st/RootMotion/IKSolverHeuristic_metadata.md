Type: RootMotion.FinalIK.IKSolverHeuristic:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: tolerance
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: maxIterations
		Type: System.Int32
		Offset in Defining Type: 0x64
		Has Default: False

	Field: useRotationLimits
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: XY
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: bones
		Type: RootMotion.FinalIK.IKSolver/Bone[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: lastLocalDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: chainLength
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037ADCA0
		Ram Offset 0x1837ae8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hierarchy
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: AddBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AC9B0
		Ram Offset 0x1837ad5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AE150
		Ram Offset 0x1837aed50
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037ACB80
		Ram Offset 0x1837ad780
		Virtual Method Slot: 8

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037AD850
		Ram Offset 0x1837ae450
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037ACC10
		Ram Offset 0x1837ad810
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_minBones:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 12

	Method: get_boneLengthCanBeZero:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 13

	Method: get_allowCommonParent:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 14

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 11

	Method: InitiateBones:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AD180
		Ram Offset 0x1837add80
		Virtual Method Slot: 65535

	Method: get_localDirection:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x037AE1D0
		Ram Offset 0x1837aedd0
		Virtual Method Slot: 15

	Method: get_positionOffset:
		Accessibility: Family
		Return Type: System.Single
		File Offset 0x037AE370
		Ram Offset 0x1837aef70
		Virtual Method Slot: 65535

	Method: GetSingularityOffset:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x037ACD30
		Ram Offset 0x1837ad930
		Virtual Method Slot: 65535

	Method: SingularityDetected:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x037ADE60
		Ram Offset 0x1837aea60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A1600
		Ram Offset 0x1837a2200
		Virtual Method Slot: 65535
