Type: ProjectM.Behaviours.BehaviourTreeNode:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: InvalidIndex
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65535

	Field: ParentNode
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: False

	Field: NodeIndex
		Type: System.UInt16
		Offset in Defining Type: 0x2
		Has Default: False

	Field: Type
		Type: ProjectM.Behaviours.BehaviourTreeNodeType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Blackboard
		Type: Unity.Entities.BlobArray`1<System.Byte>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Children
		Type: Unity.Entities.BlobArray`1<System.UInt16>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: GetParent:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNode
		File Offset 0x02694140
		Ram Offset 0x182695340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: treeBlob
			Type: ProjectM.Behaviours.BehaviourTreeBlob
			Default Value: 