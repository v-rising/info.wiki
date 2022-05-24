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
		File Offset 0x0082E730
		Ram Offset 0x18082f330
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BF050
		Ram Offset 0x1818bfc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039A9A90
		Ram Offset 0x1839aa690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: AutoDetect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A95A0
		Ram Offset 0x1839aa1a0
		Virtual Method Slot: 65535

	Method: AddFinger:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A93C0
		Ram Offset 0x1839a9fc0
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
		File Offset 0x039A9B20
		Ram Offset 0x1839aa720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: AddChildrenRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039A92C0
		Ram Offset 0x1839a9ec0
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
		File Offset 0x039A99B0
		Ram Offset 0x1839aa5b0
		Virtual Method Slot: 4

	Method: UpdateFingerSolvers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A9DF0
		Ram Offset 0x1839aa9f0
		Virtual Method Slot: 65535

	Method: FixFingerTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A9840
		Ram Offset 0x1839aa440
		Virtual Method Slot: 65535

	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A9CB0
		Ram Offset 0x1839aa8b0
		Virtual Method Slot: 65535

	Method: UpdateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039A9DF0
		Ram Offset 0x1839aa9f0
		Virtual Method Slot: 5

	Method: FixTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039A9840
		Ram Offset 0x1839aa440
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A9E70
		Ram Offset 0x1839aaa70
		Virtual Method Slot: 65535
