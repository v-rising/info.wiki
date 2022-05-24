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
		File Offset 0x050D1200
		Ram Offset 0x1850d2400
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D11C0
		Ram Offset 0x1850d23c0
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D1240
		Ram Offset 0x1850d2440
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050D0610
		Ram Offset 0x1850d1810
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D13A0
		Ram Offset 0x1850d25a0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D0240
		Ram Offset 0x1850d1440
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D08B0
		Ram Offset 0x1850d1ab0
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D0B20
		Ram Offset 0x1850d1d20
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D1290
		Ram Offset 0x1850d2490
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
		File Offset 0x050D0910
		Ram Offset 0x1850d1b10
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D06D0
		Ram Offset 0x1850d18d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D14A0
		Ram Offset 0x1850d26a0
		Virtual Method Slot: 65535
