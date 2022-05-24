Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.StatusChangedEvent& statusChangedEvent)
		ulong local3 = 0
		ulong local4 = 0

		if (constant44 == 4)
		     += 56

		    System.Boolean boolean = .HasSingleton()

		    if (boolean == False)
                goto INSN_1846FFD7D
            endif
		     += 72

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 == False)
                goto INSN_1846FFD42
            endif
		     += 56

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Network.HailMessageBuffer>(singletonEntity) //(Entity entity)

		    if (boolean3 != False)
		         += 56

		        ProjectM.Network.HailMessage singleton = .GetSingleton()
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Network.HailMessageBuffer> buffer = .GetBuffer<ProjectM.Network.HailMessageBuffer>(local12) //(Entity entity)

		        Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		        System.Int32 local17 = singleton.PositionBits

		        ..ctor()
		         += 568

		        System.Boolean boolean4 = ProjectM.HailMessageStruct_Server.Deserialize()

		        if (boolean4 != False)
		            . = 1

		            System.String string = .ToString()

		            Stunlock.Network.ConnectAddress invalid = Stunlock.Network.ConnectAddress.Invalid
		              = invalid.

		            System.Boolean boolean5 = Stunlock.Network.ConnectAddress.op_Inequality()

		            if (boolean5 != False)
		                 += 2096

		                System.String string2 = .ToString()
		            else
		            endif
                    

		            Stunlock.Network.ConnectAddress invalid2 = Stunlock.Network.ConnectAddress.Invalid
		              = invalid2.

		            System.Boolean boolean6 = Stunlock.Network.ConnectAddress.op_Inequality()

		            if (boolean6 == False)
                        goto INSN_1846FF340
                    endif
		             += 2144

		            System.String string3 = .ToString()

		            INSN_1846FF340:

		            ..ctor()
		            ulong local41 = 0

		            ..ctor(local3, local41) //(NativeList`1 buffer, Int32 bitsOffset)

		            Stunlock.Network.ConnectAddress.Serialize(local3, local3) //(NetBufferOut& netBuffer, ConnectAddress address)

		            Stunlock.Network.ConnectAddress.Serialize(local3, local3) //(NetBufferOut& netBuffer, ConnectAddress address)

		            .Write(local3) //(UInt16 source)

		            .Write(local3) //(Boolean value)

		            Unity.Collections.NativeArray`1<T> nativeArray2 = .AsArray()

		            System.Int32 lengthBytes = .LengthBytes

		            Unity.Collections.NativeArray`1<T> subArray = .GetSubArray()

		            System.Byte[] byteArray = .ToArray()

		            System.String string4 = StunShared.StunBase64Utils.EncodeSafe(byteArray) //(Byte[] input)
		            byteArray.m_value = string4
		            System.Int64 local57 = 10
		            System.String[] local58 = new System.String[10]
		            local58[0] = "Created ConnectionString ("
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.String string5 = .ToString()
		            local58[1] = string5
		            local58[2] = "): "
		            //UNKNOWN CLASS OFFSET READ HERE
		            local58[3] = constant133
		            local58[4] = " from Primary "

		            System.String string6 = .ToString()
		            local58[5] = string6
		            local58[6] = ", Secondary "

		            System.String string7 = .ToString()
		            local58[7] = string7
		            local58[8] = ", QueryPort "
		             += 2720

		            System.String string8 = .ToString()
		            local58[9] = string8

		            System.String string9 = System.String.Concat(local58) //(String[] values)

		            UnityEngine.Debug.Log(string9) //(Object message)
		            ulong local70 = 0

		            [instruction error - managed method being called is null]

		            if (constant168 != 0)
                        goto INSN_1846FF9AA
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            ProjectM.Shared.ServerHistoryEntry serverHistoryEntry = new ProjectM.Shared.ServerHistoryEntry()

		            serverHistoryEntry..ctor()
		            serverHistoryEntry.ConnectAddress = constant115
		            serverHistoryEntry. = 
		            serverHistoryEntry.ConnectAddress.Address.bytes.byte0028 = constant115
		             += 2208

		            System.String string10 = .ToString()
		            serverHistoryEntry.Name = string10
		            serverHistoryEntry.QueryPort = constant184
		             += 160

		            System.String string11 = .ToString()
		            serverHistoryEntry.SessionGUID = string11
		            ulong local78 = 0

		            System.DateTime utcNow = System.DateTime.UtcNow

		            [instruction error - managed method being called is null]
		            serverHistoryEntry.UTCLastPlayed = utcNow
		            ulong local81 = 0

		            System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()
		            serverHistoryEntry.Version = networkVersion
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            ProjectM.Shared.ServerHistory.AddToHistory()

		            INSN_1846FF9AA:
		            ulong local85 = 0

		            [instruction error - managed method being called is null]

		            System.Boolean boolean7 = .HasSingleton<ProjectM.HailMessageStruct_Server>()

		            if (boolean7 != False)
                        goto INSN_1846FFA18
                    endif
		            System.Int64 local87 = 1
		            Unity.Entities.ComponentType[] local88 = new Unity.Entities.ComponentType[1]

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.HailMessageStruct_Server>()
		            local88[0] = componentType

		            Unity.Entities.Entity entity = .CreateEntity(local88) //(ComponentType[] types)

		            INSN_1846FFA18:

		            Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity<ProjectM.HailMessageStruct_Server>()
		             += 568

		            .SetComponentData<ProjectM.HailMessageStruct_Server>()
		            System.Int64 local94 = 1
		            Unity.Entities.ComponentType[] local95 = new Unity.Entities.ComponentType[1]

		            Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerGameBalanceSettings>()
		            local95[0] = componentType2

		            Unity.Entities.Entity entity2 = .CreateEntity(local95) //(ComponentType[] types)

		            .SetComponentData<ProjectM.ServerGameBalanceSettings>()

		            UnityEngine.Debug.Log("Client created GameBalanceSettings") //(Object message)
		             += 72

		            T singleton2 = .GetSingleton()

		            if (constant221 != )
                        goto INSN_1846FFB75
                    endif

		            if (string3 == constant242)
                        goto INSN_1846FFC78
                    endif

		            INSN_1846FFB75:

		            Unity.Entities.EntityManager entityManager3 = .EntityManager
		            System.Int64 local105 = 1
		            Unity.Entities.ComponentType[] local106 = new Unity.Entities.ComponentType[1]

		            Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SetLocalUserIndexEvent>()
		            local106[0] = componentType3

		            Unity.Entities.Entity entity3 = .CreateEntity(local106) //(ComponentType[] types)

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            .SetComponentData<ProjectM.Network.SetLocalUserIndexEvent>()

		            Unity.Entities.EntityManager entityManager5 = .EntityManager
		             += 72

		            Unity.Entities.Entity singletonEntity3 = .GetSingletonEntity()

		            .SetComponentData<ProjectM.Network.ClientNetworkState>()

		            INSN_1846FFC78:
		            . = 1
		            . = 1

		            .FinalizeSetupClient()
		        else

		            .Disconnect()
		        else

		            .Disconnect()

		            UnityEngine.Debug.LogError("HailMessageBuffer does not exist!") //(Object message)
		        endif
                
		    endif
            
		    return

		    INSN_1846FFD42:

		    .Disconnect()

		    INSN_1846FFD7D:

		    .Disconnect()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientBootstrapSystem/<>c__DisplayClass57_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientBootstrapSystem/<>c__DisplayClass57_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		ProjectM.Network.StatusChangedEvent statusChangedEvent = .For()

		ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody(statusChangedEvent) //(StatusChangedEvent& statusChangedEvent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)

		if (constant1 == 0)
		endif
        
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.StatusChangedEvent> runtime_statusChangedEvent = runtimes.runtime_statusChangedEvent
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientBootstrapSystem componentSystem, ProjectM.ClientBootstrapSystem/<>c__DisplayClass57_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		return


