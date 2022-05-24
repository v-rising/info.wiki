Type: RootMotion.FinalIK.IKSolverCCD:
	Base Class: 
		RootMotion.FinalIK.IKSolverHeuristic

	Interfaces:

	Field: OnPreIteration
		Type: RootMotion.FinalIK.IKSolver/IterationDelegate
		Offset in Defining Type: 0x88
		Has Default: False

	Method: FadeOutBoneWeights:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A0870
		Ram Offset 0x1837a1470
		Virtual Method Slot: 65535

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A0950
		Ram Offset 0x1837a1550
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A09E0
		Ram Offset 0x1837a15e0
		Virtual Method Slot: 11

	Method: Solve:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A0D00
		Ram Offset 0x1837a1900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A1600
		Ram Offset 0x1837a2200
		Virtual Method Slot: 65535
