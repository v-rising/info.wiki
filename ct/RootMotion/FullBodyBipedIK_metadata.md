Type: RootMotion.FinalIK.FullBodyBipedIK:
	Base Class: 
		RootMotion.FinalIK.IK

	Interfaces:

	Field: references
		Type: RootMotion.BipedReferences
		Offset in Defining Type: 0x38
		Has Default: False

	Field: solver
		Type: RootMotion.FinalIK.IKSolverFullBodyBiped
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CEB30
		Ram Offset 0x1850cfd30
		Virtual Method Slot: 8

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CEAB0
		Ram Offset 0x1850cfcb0
		Virtual Method Slot: 9

	Method: OpenSetupTutorial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CEAF0
		Ram Offset 0x1850cfcf0
		Virtual Method Slot: 65535

	Method: OpenInspectorTutorial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CEA70
		Ram Offset 0x1850cfc70
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CF300
		Ram Offset 0x1850d0500
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CE940
		Ram Offset 0x1850cfb40
		Virtual Method Slot: 65535

	Method: SetReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CF2B0
		Ram Offset 0x1850d04b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: rootNode
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetIKSolver:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 7

	Method: ReferencesError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050CEB70
		Ram Offset 0x1850cfd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: ReferencesWarning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050CEE00
		Ram Offset 0x1850d0000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: Reinitiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CF250
		Ram Offset 0x1850d0450
		Virtual Method Slot: 65535

	Method: AutoDetectReferences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CE980
		Ram Offset 0x1850cfb80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CF340
		Ram Offset 0x1850d0540
		Virtual Method Slot: 65535
