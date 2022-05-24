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
		File Offset 0x039AE960
		Ram Offset 0x1839af560
		Virtual Method Slot: 65535

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AE9A0
		Ram Offset 0x1839af5a0
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AE920
		Ram Offset 0x1839af520
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AE9E0
		Ram Offset 0x1839af5e0
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x039AE0B0
		Ram Offset 0x1839aecb0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AEBC0
		Ram Offset 0x1839af7c0
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ADDD0
		Ram Offset 0x1839ae9d0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ADDD0
		Ram Offset 0x1839ae9d0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ADDE0
		Ram Offset 0x1839ae9e0
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AE3E0
		Ram Offset 0x1839aefe0
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AEA20
		Ram Offset 0x1839af620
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
		File Offset 0x039AE280
		Ram Offset 0x1839aee80
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AE150
		Ram Offset 0x1839aed50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AECA0
		Ram Offset 0x1839af8a0
		Virtual Method Slot: 65535
