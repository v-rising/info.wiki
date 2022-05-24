Type: SerializeAndSendClientEventsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendClientEventsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ClientBootstrapSystem>()
		this._ClientBootstrapSystem = orCreateSystem
		ulong local4 = 0

		..ctor(0x1000, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._ByteBuffer = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendNetworkEventTag>()
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant21

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendClientEventsSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendClientEventsSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if ( > local3)
		    Unity.Collections.NativeArray`1<System.Byte> _ByteBuffer = this._ByteBuffer
		    ulong local9 = 0

		    ..ctor(_ByteBuffer, local9) //(NativeArray`1 buffer, Int32 bitsOffset)
		    System.Int64 local11 = 1

		    .Write(local11) //(Byte source)

		    [instruction error - managed method being called is null]

		    System.Int32 lengthBytes = .LengthBytes

		    [instruction error - managed method being called is null]

		    if (local3 < )

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.Network.NetworkEventType componentData = .GetComponentData<ProjectM.Network.NetworkEventType>()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        NetworkEvents_Serialize.SerializeNetworkEvent()

		        if (local3 > 0)

		            System.Int32 lengthBytes2 = .LengthBytes

		            if (lengthBytes2 > 1024)
		                local3 += 1
		            else
		                local3 += 1
		                local3 += 1
		            endif
                    

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            .DestroyEntity()

		            if (local2 != 0)
                        goto INSN_1847F5527
                    endif

		            if (local3 == 0)
                        goto INSN_1847F54EC
                    endif
		            System.Int32 -1 = 4294967295

		            if (local6 != 219)
                        goto INSN_1847F54DC
                    endif
		        endif
                

		        [instruction error - managed method being called is null]

		        System.Int32 lengthBytes3 = .LengthBytes
		        lengthBytes3 -= lengthBytes
		        ulong local34 = 0
		        ulong local35 = 0

		        System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes3, local35) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		        [instruction error - managed method being called is null]
		        ProjectM.ClientBootstrapSystem _ClientBootstrapSystem = this._ClientBootstrapSystem
		        Unity.Collections.NativeArray`1<System.Byte> _ByteBuffer2 = this._ByteBuffer
		        System.Int64 local40 = 1

		        System.Boolean boolean = _ClientBootstrapSystem.SendPacketToServer(_ByteBuffer2, local2, local40) //(NativeArray`1 data, Int32 lengthBits, Boolean reliable)

		        INSN_1847F54DC:

		        INSN_1847F54EC:
		        local3 += 1
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant34 != 0)
                goto INSN_1847F5537
            endif
		    return

		    INSN_1847F5527:
		    throw new System.NullReferenceException()

		    INSN_1847F5537:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendClientEventsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendClientEventsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


