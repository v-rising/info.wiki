Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    System.Single change = statChangeEvent.Change
		    ulong local3 = 0

		    if (change < local3)
		        Unity.Entities.Entity entity = statChangeEvent.Entity

		        System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		        if (boolean != False)
		            Unity.Mathematics.half damageReceivedModifier = this.damageReceivedModifier
		            System.UInt16 local7 = damageReceivedModifier.value
		            System.Int64 local9 = 0x38000000
		            local9 += local7
		            System.Single local10 = damageReceivedModifier * statChangeEvent.Change
		            statChangeEvent.Change = local10
		        endif
                
		        System.Int32 8 = 8

		        System.Boolean boolean2 = statChangeEvent.HasFlag(8) //(StatChangeFlag flag)

		        if (boolean2 != False)
                    goto INSN_181B36F70
                endif
		        Unity.Entities.Entity entity2 = statChangeEvent.Entity

		        System.Boolean boolean3 = .HasComponent(entity2) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181B36F70
                endif
		        Unity.Entities.Entity entity3 = statChangeEvent.Entity

		        ProjectM.Invulnerable item = .Item
		        ProjectM.ModifiableBool local18 = item.Value

		        System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit(local18) //(ModifiableBool e)

		        if (boolean4 == False)
                    goto INSN_181B36F70
                endif
		        statChangeEvent.Change = 0
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.InvulnerableSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Mathematics.half damageReceivedModifier = displayClass.damageReceivedModifier
		  = displayClass.
		this.damageReceivedModifier = damageReceivedModifier
		this.getPlayerCharacter = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Invulnerable> getInvulnerable = displayClass.getInvulnerable
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getInvulnerable.m_Cache
		this.getInvulnerable = getInvulnerable
		this.getInvulnerable.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.InvulnerableSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Mathematics.half damageReceivedModifier = this.damageReceivedModifier
		  = this.
		displayClass.damageReceivedModifier = damageReceivedModifier
		displayClass.getPlayerCharacter = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Invulnerable> getInvulnerable = this.getInvulnerable
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getInvulnerable.m_Cache
		displayClass.getInvulnerable = getInvulnerable
		displayClass.getInvulnerable.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.InvulnerableSystem componentSystem, ProjectM.InvulnerableSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InvulnerableSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000857$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InvulnerableSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


