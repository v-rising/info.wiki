Type: SetRandomValue_Behaviour:
	Base Class: 
		UnityEngine.StateMachineBehaviour

	Interfaces:

	Nested Types:
		SetRandomValue_Behaviour/ExecutionTiming
		SetRandomValue_Behaviour/_ValueType

	Field: Timing
		Type: SetRandomValue_Behaviour/ExecutionTiming
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ValueType
		Type: SetRandomValue_Behaviour/_ValueType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Parameter
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Min
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Max
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: OnStateMachineEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131400
		Ram Offset 0x182132600
		Virtual Method Slot: 9

		Parameter 0:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
		Parameter 1:
			Name: stateMachinePathHash
			Type: System.Int32
			Default Value: 
	Method: OnStateMachineExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131420
		Ram Offset 0x182132620
		Virtual Method Slot: 10

		Parameter 0:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
		Parameter 1:
			Name: stateMachinePathHash
			Type: System.Int32
			Default Value: 
	Method: OnStateEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021313C0
		Ram Offset 0x1821325c0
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
		File Offset 0x02131440
		Ram Offset 0x182132640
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
		File Offset 0x021313E0
		Ram Offset 0x1821325e0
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
	Method: SetRandomValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02131460
		Ram Offset 0x182132660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canSetValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: animator
			Type: UnityEngine.Animator
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131530
		Ram Offset 0x182132730
		Virtual Method Slot: 65535
