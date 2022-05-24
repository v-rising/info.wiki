Type: NetworkEvents_Serialize:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		NetworkEvents_Serialize/DeserializeNetworkEventParams

	Method: SerializeNetworkEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D54820
		Ram Offset 0x184d55420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: networkEventType
			Type: ProjectM.Network.NetworkEventType
			Default Value: 
		Parameter 2:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SerializeEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04D4BC80
		Ram Offset 0x184d4c880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: networkEventType
			Type: ProjectM.Network.NetworkEventType
			Default Value: 
		Parameter 2:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DeserializeNetworkEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D4BC60
		Ram Offset 0x184d4c860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 2:
			Name: eventParams
			Type: NetworkEvents_Serialize/DeserializeNetworkEventParams
			Default Value: 
	Method: DeserializeEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04D42DC0
		Ram Offset 0x184d439c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 2:
			Name: eventParams
			Type: NetworkEvents_Serialize/DeserializeNetworkEventParams
			Default Value: 
	Method: TryCreateEvent:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0220C8B0
		Ram Offset 0x18220d4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: networkEventType
			Type: ProjectM.Network.NetworkEventType
			Default Value: 
		Parameter 2:
			Name: eventData
			Type: T
			Default Value: 
		Parameter 3:
			Name: hasSufficientAdminLevel
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: isServerToClientEvent
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: isClientToServerEvent
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: eventParams
			Type: NetworkEvents_Serialize/DeserializeNetworkEventParams
			Default Value: 
		Parameter 7:
			Name: addHandleClientDebugEvent
			Type: System.Boolean
			Default Value: False
		Parameter 8:
			Name: addHandleClientAdminEvent
			Type: System.Boolean
			Default Value: False