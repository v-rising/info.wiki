Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		if (local4 < )
		    local4 += local4

		    if (constant16 == IEnumerator)
                goto INSN_18196D4C6
            endif
		    local4 += 1
		endif
        

		if (IEnumerator == 0)
            goto INSN_18196D4F7
        endif

		if (local4 >= )
            goto INSN_18196D486
        endif
		local4 += local4

		if (constant19 == IEnumerator`1)
            goto INSN_18196D4E0
        endif
		local4 += 1

		INSN_18196D486:
		  = local4.

		.Add(local4) //(T& item)
		endwhile
    
		goto INSN_18196D637
    
		 += constant21
		local4 += 312
		local4 += 

		INSN_18196D4E0:
		 += constant21
		local4 += 312
		local4 += 

		INSN_18196D4F7:

		if (local10 == 0)
        goto INSN_18196D534
    endif

		INSN_18196D534:

		if (local13 != 0)
        goto INSN_18196D63D
    endif

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return
		throw new System.NullReferenceException()

		INSN_18196D637:
		throw new System.NullReferenceException()

		INSN_18196D63D:



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.FromCharacter fromCharacter = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(fromCharacter) //(FromCharacter& fromCharacter)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.KickBanSystem_Server componentSystem, ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KickBanSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_User_0 = constant10
		this._ComponentDataFromEntity_User_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


