Type: ProjectM.Behaviours.ErroneousBehaviourTreeNode:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Message
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Subject
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x80
		Has Default: False

	Field: BehaviourTree
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x88
		Has Default: False

	Field: NodeIndex
		Type: System.UInt16
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ChildNodeIndex
		Type: System.UInt16
		Offset in Defining Type: 0x92
		Has Default: False

	Field: State
		Type: ProjectM.Behaviours.GenericEnemyState
		Offset in Defining Type: 0x94
		Has Default: False
