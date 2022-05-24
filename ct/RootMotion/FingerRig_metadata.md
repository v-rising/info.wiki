Type: RootMotion.FinalIK.FingerRig:
	Base Class: 
		RootMotion.SolverManager

	Interfaces:

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: fingers
		Type: RootMotion.FinalIK.Finger[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <initiated>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_initiated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AF0
		Ram Offset 0x180c77cf0
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01305CE0
		Ram Offset 0x181306ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050CD1F0
		Ram Offset 0x1850ce3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: AutoDetect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CCD00
		Ram Offset 0x1850cdf00
		Virtual Method Slot: 65535

	Method: AddFinger:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CCB20
		Ram Offset 0x1850cdd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone1
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: bone2
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: bone3
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: tip
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
	Method: RemoveFinger:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CD280
		Ram Offset 0x1850ce480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: AddChildrenRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CCA20
		Ram Offset 0x1850cdc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: array
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: InitiateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CD110
		Ram Offset 0x1850ce310
		Virtual Method Slot: 4

	Method: UpdateFingerSolvers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CD550
		Ram Offset 0x1850ce750
		Virtual Method Slot: 65535

	Method: FixFingerTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CCFA0
		Ram Offset 0x1850ce1a0
		Virtual Method Slot: 65535

	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CD410
		Ram Offset 0x1850ce610
		Virtual Method Slot: 65535

	Method: UpdateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CD550
		Ram Offset 0x1850ce750
		Virtual Method Slot: 5

	Method: FixTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CCFA0
		Ram Offset 0x1850ce1a0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CD5D0
		Ram Offset 0x1850ce7d0
		Virtual Method Slot: 65535
