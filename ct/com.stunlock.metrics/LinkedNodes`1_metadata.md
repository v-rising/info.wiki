Type: StunShared.LinkedNodes`1:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunShared.LinkedNodes`1/FindResult
		StunShared.LinkedNodes`1/GetNextNode
		StunShared.LinkedNodes`1/GetOrderedNode
		StunShared.LinkedNodes`1/UpdateDoubleNode
		StunShared.LinkedNodes`1/Enumerator

	Method: get_EmptyNode:
		Accessibility: Public
		Return Type: Node
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

	Method: AddSorted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D807D0
		Ram Offset 0x181d819d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Node
			Default Value: 
		Parameter 1:
			Name: toAdd
			Type: Node
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: get
			Type: StunShared.LinkedNodes`1/GetOrderedNode<Node>
			Default Value: 
		Parameter 4:
			Name: update
			Type: StunShared.LinkedNodes`1/UpdateDoubleNode<Node>
			Default Value: 
	Method: FindOrderedLocation:
		Accessibility: Private
		Return Type: StunShared.LinkedNodes`1/FindResult<Node>
		File Offset 0x01D80BC0
		Ram Offset 0x181d81dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Node
			Default Value: 
		Parameter 1:
			Name: toAdd
			Type: Node
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: get
			Type: StunShared.LinkedNodes`1/GetOrderedNode<Node>
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D80E70
		Ram Offset 0x181d82070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Node
			Default Value: 
		Parameter 1:
			Name: toRemove
			Type: Node
			Default Value: 
		Parameter 2:
			Name: previous
			Type: Node
			Default Value: 
		Parameter 3:
			Name: next
			Type: Node
			Default Value: 
		Parameter 4:
			Name: update
			Type: StunShared.LinkedNodes`1/UpdateDoubleNode<Node>
			Default Value: 