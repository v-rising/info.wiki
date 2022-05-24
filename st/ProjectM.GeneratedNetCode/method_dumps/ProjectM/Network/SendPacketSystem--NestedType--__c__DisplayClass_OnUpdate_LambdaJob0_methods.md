Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserNetBuffer> userNetBuffer, ProjectM.Network.User& user)
		ulong local4 = 0

		if (user.BufferPositionBits != local4)

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    System.Object target = this.Target

		    if (target == 0)
                goto INSN_1801F0BCB
            endif

		    if (target == 0)
                goto INSN_1801F0BBF
            endif
		    ulong local11 = 0

		    if (local11 < local12)
		        local11 += local11
		        local11 += 1
		    endif
            
		      = target.
		    user.BufferPositionBits = local11
		endif
        
		return
		entity += entity
		local4 += 312
		local4 += 
		throw new System.NullReferenceException()

		INSN_1801F0BCB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.SendPacketSystem/<>c__DisplayClass4_0& displayClass)
		this.sendPacketGCHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.SendPacketSystem componentSystem, ProjectM.Network.SendPacketSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SendPacketSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return


