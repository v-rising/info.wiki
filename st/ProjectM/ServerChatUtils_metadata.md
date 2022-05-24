Type: ProjectM.ServerChatUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: SendSystemMessageToAllClients:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C5E60
		Ram Offset 0x1848c6a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: messageText
			Type: System.String
			Default Value: 
	Method: SendSystemMessageToAllClients:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C5CD0
		Ram Offset 0x1848c68d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: messageText
			Type: System.String
			Default Value: 
	Method: SendSystemMessageToClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C61E0
		Ram Offset 0x1848c6de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 2:
			Name: messageText
			Type: System.String
			Default Value: 
	Method: SendSystemMessageToClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C5FF0
		Ram Offset 0x1848c6bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 2:
			Name: messageText
			Type: System.String
			Default Value: 
	Method: SendChatMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C5B50
		Ram Offset 0x1848c6750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: toUser
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 2:
			Name: messageText
			Type: Unity.Collections.FixedString512
			Default Value: 
		Parameter 3:
			Name: fromUser
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 4:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
		Parameter 5:
			Name: timeUTC
			Type: System.Int64
			Default Value: 