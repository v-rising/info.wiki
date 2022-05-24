Type: NetworkUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkUtilities
	static System.Void SetupHailMessage(Unity.Entities.EntityManager entityManager, Stunlock.Network.NetBufferIn& netBufferIn)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 m_bitLength = netBufferIn.m_bitLength

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)

		    if (m_bitLength > 0)
		        System.Int32 2 = 2
		        Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[0]

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessage>()
		        local8[0] = componentType

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessageBuffer>()
		        local8[1] = componentType2

		        Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		        .DestroyEntity()
		        System.Int64 local15 = 2
		        Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		        Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessage>()
		        local16[0] = componentType3

		        Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessageBuffer>()
		        local16[1] = componentType4

		        Unity.Entities.Entity entity = .CreateEntity(local16) //(ComponentType[] types)
		        System.Int32 m_readPosition = netBufferIn.m_readPosition
		        System.Int32 m_bitLength2 = netBufferIn.m_bitLength

		        .SetComponentData<ProjectM.Network.HailMessage>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Network.HailMessageBuffer> buffer = .GetBuffer<ProjectM.Network.HailMessageBuffer>()

		        System.Int32 lengthBytes = netBufferIn.LengthBytes

		        .ResizeUninitialized(lengthBytes) //(Int32 length)

		        Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		        System.Int32 lengthBytes2 = netBufferIn.LengthBytes

		        Unity.Collections.NativeArray`1.Copy()

		        .Dispose()

		        if (m_readPosition != 0)
                    goto INSN_183641595
                endif
		    else

		        UnityEngine.Debug.LogError("HailMessage data is null or empty!") //(Object message)
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkUtilities
	System.Void .ctor()

		base..ctor()
		return


