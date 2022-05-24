Type: SetFloatParameterDuringState_Behaviour:
	Base Class: 
		UnityEngine.StateMachineBehaviour

	Interfaces:

	Field: Parameter
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OptionalSourceParameter
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ValueInState
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DefaultValue
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DontNeutralize
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnStateEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x0212EF10
		Ram Offset 0x182130110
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
		File Offset 0x0212EED0
		Ram Offset 0x1821300d0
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
		File Offset 0x01E25720
		Ram Offset 0x181e26920
		Virtual Method Slot: 65535
