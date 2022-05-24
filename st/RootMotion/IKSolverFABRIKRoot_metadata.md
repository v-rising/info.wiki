Type: RootMotion.FinalIK.IKSolverFABRIKRoot:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Field: iterations
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: rootPin
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: chains
		Type: RootMotion.FinalIK.FABRIKChain[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: zeroWeightApplied
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: isRoot
		Type: System.Boolean[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: rootDefaultPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037A2010
		Ram Offset 0x1837a2c10
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A2DD0
		Ram Offset 0x1837a39d0
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A17D0
		Ram Offset 0x1837a23d0
		Virtual Method Slot: 8

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A2950
		Ram Offset 0x1837a3550
		Virtual Method Slot: 10

	Method: IsRoot:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x037A1F30
		Ram Offset 0x1837a2b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A2B60
		Ram Offset 0x1837a3760
		Virtual Method Slot: 11

	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x037A1D20
		Ram Offset 0x1837a2920
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037A1C70
		Ram Offset 0x1837a2870
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: AddPointsToArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A1660
		Ram Offset 0x1837a2260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: RootMotion.FinalIK.IKSolver/Point[]
			Default Value: 
		Parameter 1:
			Name: chain
			Type: RootMotion.FinalIK.FABRIKChain
			Default Value: 
	Method: GetCentroid:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037A18A0
		Ram Offset 0x1837a24a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A2EA0
		Ram Offset 0x1837a3aa0
		Virtual Method Slot: 65535
