Type: NetworkEvents_Serialize


	Generated Pseudocode:

	Declaring Type: NetworkEvents_Serialize
	static System.Void SerializeNetworkEvent(Unity.Entities.EntityManager entityManager, ProjectM.Network.NetworkEventType networkEventType, Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.Entity entity)

		NetworkEvents_Serialize.SerializeEvent(entityManager, networkEventType, netBuffer, entity) //(EntityManager entityManager, NetworkEventType networkEventType, NetBufferOut& netBuffer, Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: NetworkEvents_Serialize
	static System.Void SerializeEvent(Unity.Entities.EntityManager entityManager, ProjectM.Network.NetworkEventType networkEventType, Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.Entity entity)
		ulong local4 = 0
		ulong local5 = 0
		ulong local7 = 0
		ulong local11 = 0
		System.Int32 80 = 80



	Generated Pseudocode:

	Declaring Type: NetworkEvents_Serialize
	static System.Void DeserializeNetworkEvent(Unity.Entities.EntityCommandBuffer commandBuffer, Stunlock.Network.NetBufferIn& netBuffer, NetworkEvents_Serialize/DeserializeNetworkEventParams& eventParams)

		NetworkEvents_Serialize.DeserializeEvent()
		return



	Generated Pseudocode:

	Declaring Type: NetworkEvents_Serialize
	static System.Void DeserializeEvent(Unity.Entities.EntityCommandBuffer commandBuffer, Stunlock.Network.NetBufferIn& netBuffer, NetworkEvents_Serialize/DeserializeNetworkEventParams& eventParams)
		ulong local3 = 0
		ulong local4 = 0
		ulong local6 = 0
		System.Int32 80 = 80
		ulong local14 = 0



	Generated Pseudocode:

	Declaring Type: NetworkEvents_Serialize
	static System.Boolean TryCreateEvent(Unity.Entities.EntityCommandBuffer commandBuffer, ProjectM.Network.NetworkEventType networkEventType, T eventData, System.Boolean hasSufficientAdminLevel, System.Boolean isServerToClientEvent, System.Boolean isClientToServerEvent, NetworkEvents_Serialize/DeserializeNetworkEventParams& eventParams, System.Boolean addHandleClientDebugEvent, System.Boolean addHandleClientAdminEvent)
		ulong local9 = 0
		ulong local10 = 0

		if (local9 == 0)

		    if (local10 != 0)
		    endif
            

		    if (networkEventType != 0)

		        if ( != 0)

		            if ( != 0)
		            endif
                    

		            if (networkEventType == 0)
                        goto INSN_18388B48A
                    endif

		            if ( != 0)

		                if ( == 0)

		                    if ( != 0)

		                        if ( < 2)
		                        endif
                                
		                        ulong local11 = 0
		                        return local11
		                    endif
                            

		                    Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		                    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkEventType>()
		                      = componentType.

		                    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceiveNetworkEventTag>()

		                    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		                    ulong local17 = 0

		                    ..ctor(componentType, componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d)

		                    commandBuffer.AddComponent()
		                      = componentType3.

		                    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceiveNetworkEventTag>()

		                    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()

		                    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HandleClientDebugEvent>()
		                    ulong local22 = 0

		                    ..ctor(componentType3, componentType3, componentType4, componentType5, componentType6) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d, ComponentType e)

		                    componentType3.AddComponent()

		                    componentType3.SetComponent<ProjectM.Network.HandleClientDebugEvent>()

		                    componentType3.SetComponent<ProjectM.Network.NetworkEventType>(entity, networkEventType) //(Entity e, T component)
		                      = componentType6.
		                      = componentType6.

		                    componentType3.SetComponent<ProjectM.Network.NetworkEventType>(entity, networkEventType) //(Entity e, T component)

		                    componentType3.SetComponent<ProjectM.Network.FromCharacter>()
		                    return True


