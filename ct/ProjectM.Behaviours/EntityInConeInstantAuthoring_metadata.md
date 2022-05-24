Type: ProjectM.Behaviours.EntityInConeInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: EntityRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConeAngle
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ConeRotationOffset
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ConeRadius
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028387A0
		Ram Offset 0x1828399a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: coneAngle
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: coneRotationOffset
			Type: System.Single
			Default Value: 0
		Parameter 3:
			Name: coneRadius
			Type: System.Single
			Default Value: 3.402823E+38
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x028386B0
		Ram Offset 0x1828398b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00DB2180
		Ram Offset 0x180db3380
		Virtual Method Slot: 5
