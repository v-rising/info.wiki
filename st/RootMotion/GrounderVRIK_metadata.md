Type: RootMotion.FinalIK.GrounderVRIK:
	Base Class: 
		RootMotion.FinalIK.Grounder

	Interfaces:

	Field: ik
		Type: RootMotion.FinalIK.VRIK
		Offset in Defining Type: 0x40
		Has Default: False

	Field: feet
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OpenTutorial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B3D60
		Ram Offset 0x1839b4960
		Virtual Method Slot: 65535

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B3DA0
		Ram Offset 0x1839b49a0
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B3D20
		Ram Offset 0x1839b4920
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AFE40
		Ram Offset 0x1839b0a40
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x039B3380
		Ram Offset 0x1839b3f80
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B3EE0
		Ram Offset 0x1839b4ae0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B3090
		Ram Offset 0x1839b3c90
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B39B0
		Ram Offset 0x1839b45b0
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B3DE0
		Ram Offset 0x1839b49e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positionOffset
			Type: RootMotion.FinalIK.IKSolverVR/PositionOffset
			Default Value: 
		Parameter 1:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: leg
			Type: RootMotion.FinalIK.Grounding/Leg
			Default Value: 
	Method: OnPostSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B3750
		Ram Offset 0x1839b4350
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B35F0
		Ram Offset 0x1839b41f0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B3420
		Ram Offset 0x1839b4020
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B3FC0
		Ram Offset 0x1839b4bc0
		Virtual Method Slot: 65535
