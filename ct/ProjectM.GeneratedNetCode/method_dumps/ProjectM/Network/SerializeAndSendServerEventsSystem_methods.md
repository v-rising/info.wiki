Type: SerializeAndSendServerEventsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendServerEventsSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendEventToUser>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant13

		base.RequireForUpdate()

		Unity.Entities.World world = base.World

		ProjectM.ServerBootstrapSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ServerBootstrapSystem>()
		this._ServerBootstrapSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendServerEventsSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local4 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if ( > local4)
		    System.Int64 local9 = 0x2EE0
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    ..ctor(local9, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		    ulong local10 = 0

		    if (local10 < )

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.Network.SendEventToUser componentData = .GetComponentData<ProjectM.Network.SendEventToUser>()
		        System.Int32 local14 = componentData.UserIndex
		        ulong local16 = 0

		        ..ctor(local2, local16) //(NativeArray`1 buffer, Int32 bitsOffset)
		        System.Int64 local18 = 1

		        .Write(local18) //(Byte source)

		        [instruction error - managed method being called is null]

		        System.Int32 lengthBytes = .LengthBytes

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Network.NetworkEventType componentData2 = .GetComponentData<ProjectM.Network.NetworkEventType>()

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        NetworkEvents_Serialize.SerializeNetworkEvent()

		        System.Int32 lengthBytes2 = .LengthBytes
		        lengthBytes2 -= lengthBytes
		        ulong local32 = 0

		        System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local32) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		        [instruction error - managed method being called is null]
		        ProjectM.ServerBootstrapSystem _ServerBootstrapSystem = this._ServerBootstrapSystem

		        System.Boolean boolean = _ServerBootstrapSystem.SendPacketToUser(local2, local2, local14, local37) //(NativeArray`1 data, Int32 lengthBits, Int32 userIndex, Boolean reliable)

		        if (boolean == False)

		            System.String string = System.String.Format("Failed sending ServerEvent of type: {0} to User: {1}", boolean, boolean) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local4 += 1

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        .DestroyEntity()

		        if (lengthBytes != 0)
                    goto INSN_18369777A
                endif

		        if (local4 == 0)
                    goto INSN_183697715
                endif
		        System.Int32 -1 = 4294967295

		        INSN_183697715:
		        local10 += 1
		    endif
            
		    throw new System.MissingMethodException()
		else
		endif
        
		throw new System.MissingMethodException()

		if (constant53 != 0)
            goto INSN_183697785
        endif
		return
		throw new System.NullReferenceException()

		INSN_18369777A:

		INSN_183697785:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendServerEventsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendServerEventsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


