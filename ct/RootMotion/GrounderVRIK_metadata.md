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
		File Offset 0x050D74C0
		Ram Offset 0x1850d86c0
		Virtual Method Slot: 65535

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D7500
		Ram Offset 0x1850d8700
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D7480
		Ram Offset 0x1850d8680
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D35A0
		Ram Offset 0x1850d47a0
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050D6AE0
		Ram Offset 0x1850d7ce0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D7640
		Ram Offset 0x1850d8840
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D67F0
		Ram Offset 0x1850d79f0
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D7110
		Ram Offset 0x1850d8310
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D7540
		Ram Offset 0x1850d8740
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
		File Offset 0x050D6EB0
		Ram Offset 0x1850d80b0
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D6D50
		Ram Offset 0x1850d7f50
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D6B80
		Ram Offset 0x1850d7d80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D7720
		Ram Offset 0x1850d8920
		Virtual Method Slot: 65535
