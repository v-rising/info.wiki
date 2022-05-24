Type: ProjectM.Behaviours.Float_Add:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: In0Register
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: In1Register
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ResultRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x010452B0
		Ram Offset 0x181045eb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 