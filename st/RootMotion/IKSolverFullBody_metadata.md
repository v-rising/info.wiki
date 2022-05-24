Type: RootMotion.FinalIK.IKSolverFullBody:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Field: iterations
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: chain
		Type: RootMotion.FinalIK.FBIKChain[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: effectors
		Type: RootMotion.FinalIK.IKEffector[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: spineMapping
		Type: RootMotion.FinalIK.IKMappingSpine
		Offset in Defining Type: 0x70
		Has Default: False

	Field: boneMappings
		Type: RootMotion.FinalIK.IKMappingBone[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: limbMappings
		Type: RootMotion.FinalIK.IKMappingLimb[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: FABRIKPass
		Type: System.Boolean
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OnPreRead
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x90
		Has Default: False

	Field: OnPreSolve
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x98
		Has Default: False

	Field: OnPreIteration
		Type: RootMotion.FinalIK.IKSolver/IterationDelegate
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: OnPostIteration
		Type: RootMotion.FinalIK.IKSolver/IterationDelegate
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: OnPreBend
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: OnPostSolve
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: OnStoreDefaultLocalState
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: OnFixTransforms
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: GetEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AB330
		Ram Offset 0x1837abf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037AB2E0
		Ram Offset 0x1837abee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetChainIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x037AB170
		Ram Offset 0x1837abd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetNode:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Node
		File Offset 0x037AB450
		Ram Offset 0x1837ac050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chainIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
	Method: GetChainAndNodeIndexes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AB0E0
		Ram Offset 0x1837abce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: chainIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x037AB680
		Ram Offset 0x1837ac280
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037AB4C0
		Ram Offset 0x1837ac0c0
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037AB830
		Ram Offset 0x1837ac430
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AC650
		Ram Offset 0x1837ad250
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AAFB0
		Ram Offset 0x1837abbb0
		Virtual Method Slot: 8

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037ABAD0
		Ram Offset 0x1837ac6d0
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037ABCA0
		Ram Offset 0x1837ac8a0
		Virtual Method Slot: 11

	Method: ReadPose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037ABE50
		Ram Offset 0x1837aca50
		Virtual Method Slot: 12

	Method: Solve:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AC1B0
		Ram Offset 0x1837acdb0
		Virtual Method Slot: 13

	Method: ApplyBendConstraints:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AAF60
		Ram Offset 0x1837abb60
		Virtual Method Slot: 14

	Method: WritePose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AC760
		Ram Offset 0x1837ad360
		Virtual Method Slot: 15

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AC890
		Ram Offset 0x1837ad490
		Virtual Method Slot: 65535
