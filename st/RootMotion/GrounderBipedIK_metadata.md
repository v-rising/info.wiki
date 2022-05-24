Type: RootMotion.FinalIK.GrounderBipedIK:
	Base Class: 
		RootMotion.FinalIK.Grounder

	Interfaces:

	Field: ik
		Type: RootMotion.FinalIK.BipedIK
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

	Field: feet
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: footRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: animatedPelvisLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x60
		Has Default: False

	Field: solvedPelvisLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: spineOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: lastWeight
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039ADAA0
		Ram Offset 0x1839ae6a0
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039ADA60
		Ram Offset 0x1839ae660
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039ADAE0
		Ram Offset 0x1839ae6e0
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x039ACEB0
		Ram Offset 0x1839adab0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ADC40
		Ram Offset 0x1839ae840
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ACAE0
		Ram Offset 0x1839ad6e0
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AD150
		Ram Offset 0x1839add50
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AD3C0
		Ram Offset 0x1839adfc0
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ADB30
		Ram Offset 0x1839ae730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: limb
			Type: RootMotion.FinalIK.IKSolverLimb
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnPostSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AD1B0
		Ram Offset 0x1839addb0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039ACF70
		Ram Offset 0x1839adb70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039ADD40
		Ram Offset 0x1839ae940
		Virtual Method Slot: 65535
