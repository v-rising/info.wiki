Type: ProjectM.SetBoolParameterDuringState_Behaviour:
	Base Class: 
		UnityEngine.StateMachineBehaviour

	Interfaces:

	Field: Parameter
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TrueInState
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NegativeUntilEntry
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: DontNeutralize
		Type: System.Boolean
		Offset in Defining Type: 0x22
		Has Default: False

	Field: NormalizedTimeOfEntry
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: NormalizedTimeOfExit
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LayerWeightMinThreshold
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _HasNeutralized
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnStateEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D3F60
		Ram Offset 0x1848d4b60
		Virtual Method Slot: 4

		Parameter 0:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
		Parameter 1:
			Name: stateInfo
			Type: UnityEngine.AnimatorStateInfo
			Default Value: 
		Parameter 2:
			Name: layerIndex
			Type: System.Int32
			Default Value: 
	Method: OnStateUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4050
		Ram Offset 0x1848d4c50
		Virtual Method Slot: 5

		Parameter 0:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
		Parameter 1:
			Name: stateInfo
			Type: UnityEngine.AnimatorStateInfo
			Default Value: 
		Parameter 2:
			Name: layerIndex
			Type: System.Int32
			Default Value: 
	Method: OnStateExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4010
		Ram Offset 0x1848d4c10
		Virtual Method Slot: 6

		Parameter 0:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
		Parameter 1:
			Name: stateInfo
			Type: UnityEngine.AnimatorStateInfo
			Default Value: 
		Parameter 2:
			Name: layerIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047DFB20
		Ram Offset 0x1847e0720
		Virtual Method Slot: 65535
