Type: RootMotion.FinalIK.GrounderFBBIK:
	Base Class: 
		RootMotion.FinalIK.Grounder

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.GrounderFBBIK/SpineEffector

	Field: ik
		Type: RootMotion.FinalIK.FullBodyBipedIK
		Offset in Defining Type: 0x40
		Has Default: False

	Field: spineBend
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: spineSpeed
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: spine
		Type: RootMotion.FinalIK.GrounderFBBIK/SpineEffector[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: feet
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: spineOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x60
		Has Default: False

	Field: firstSolve
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Method: OpenTutorial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D20C0
		Ram Offset 0x1850d32c0
		Virtual Method Slot: 65535

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D2100
		Ram Offset 0x1850d3300
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D2080
		Ram Offset 0x1850d3280
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D2140
		Ram Offset 0x1850d3340
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050D1810
		Ram Offset 0x1850d2a10
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D2320
		Ram Offset 0x1850d3520
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D1530
		Ram Offset 0x1850d2730
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D1530
		Ram Offset 0x1850d2730
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D1540
		Ram Offset 0x1850d2740
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D1B40
		Ram Offset 0x1850d2d40
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D2180
		Ram Offset 0x1850d3380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.IKEffector
			Default Value: 
		Parameter 1:
			Name: leg
			Type: RootMotion.FinalIK.Grounding/Leg
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D19E0
		Ram Offset 0x1850d2be0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D18B0
		Ram Offset 0x1850d2ab0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D2400
		Ram Offset 0x1850d3600
		Virtual Method Slot: 65535
