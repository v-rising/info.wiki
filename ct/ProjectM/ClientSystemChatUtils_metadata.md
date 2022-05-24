Type: ProjectM.ClientSystemChatUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: AddLocalSystemMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024700C0
		Ram Offset 0x1824712c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: AddLocalSystemMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246FE90
		Ram Offset 0x182471090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: AddLocalMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246FC40
		Ram Offset 0x182470e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
	Method: AddLocalMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246FA10
		Ram Offset 0x182470c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
	Method: GetNameWithColor:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02470310
		Ram Offset 0x182471510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: GetNameWithColor:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02470360
		Ram Offset 0x182471560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: AddLocalMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246F7E0
		Ram Offset 0x1824709e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
		Parameter 3:
			Name: fromUser
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 4:
			Name: toUser
			Type: ProjectM.Network.NetworkId
			Default Value: 