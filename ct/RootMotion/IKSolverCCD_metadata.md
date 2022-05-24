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
		File Offset 0x04F5B620
		Ram Offset 0x184f5c820
		Virtual Method Slot: 65535

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F5B700
		Ram Offset 0x184f5c900
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F5B790
		Ram Offset 0x184f5c990
		Virtual Method Slot: 11

	Method: Solve:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F5BAB0
		Ram Offset 0x184f5ccb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F5C3B0
		Ram Offset 0x184f5d5b0
		Virtual Method Slot: 65535
