Type: ProjectM.ServerChatUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: SendSystemMessageToAllClients:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0211F0B0
		Ram Offset 0x1821202b0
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
		File Offset 0x0211EF20
		Ram Offset 0x182120120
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
		File Offset 0x0211F430
		Ram Offset 0x182120630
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
		File Offset 0x0211F240
		Ram Offset 0x182120440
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
		File Offset 0x0211EDA0
		Ram Offset 0x18211ffa0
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