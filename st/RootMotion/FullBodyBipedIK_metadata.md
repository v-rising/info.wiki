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
		File Offset 0x039AB3D0
		Ram Offset 0x1839abfd0
		Virtual Method Slot: 8

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AB350
		Ram Offset 0x1839abf50
		Virtual Method Slot: 9

	Method: OpenSetupTutorial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AB390
		Ram Offset 0x1839abf90
		Virtual Method Slot: 65535

	Method: OpenInspectorTutorial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AB310
		Ram Offset 0x1839abf10
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ABBA0
		Ram Offset 0x1839ac7a0
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AB1E0
		Ram Offset 0x1839abde0
		Virtual Method Slot: 65535

	Method: SetReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039ABB50
		Ram Offset 0x1839ac750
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
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 7

	Method: ReferencesError:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039AB410
		Ram Offset 0x1839ac010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: ReferencesWarning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039AB6A0
		Ram Offset 0x1839ac2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warningMessage
			Type: System.String
			Default Value: 
	Method: Reinitiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ABAF0
		Ram Offset 0x1839ac6f0
		Virtual Method Slot: 65535

	Method: AutoDetectReferences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AB220
		Ram Offset 0x1839abe20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039ABBE0
		Ram Offset 0x1839ac7e0
		Virtual Method Slot: 65535
