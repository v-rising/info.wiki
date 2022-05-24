Type: ProjectM.ClientSystemChatUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: AddLocalSystemMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0E3A0
		Ram Offset 0x184a0efa0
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
		File Offset 0x04A0E170
		Ram Offset 0x184a0ed70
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
		File Offset 0x04A0DF20
		Ram Offset 0x184a0eb20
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
		File Offset 0x04A0DCF0
		Ram Offset 0x184a0e8f0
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
		File Offset 0x04A0E5F0
		Ram Offset 0x184a0f1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: GetNameWithColor:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A0E640
		Ram Offset 0x184a0f240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: AddLocalMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0DAC0
		Ram Offset 0x184a0e6c0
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