Type: ProjectM.Behaviours.Float3_SetAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Value
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02841F70
		Ram Offset 0x182843170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02841EB0
		Ram Offset 0x1828430b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02841FF0
		Ram Offset 0x1828431f0
		Virtual Method Slot: 5
