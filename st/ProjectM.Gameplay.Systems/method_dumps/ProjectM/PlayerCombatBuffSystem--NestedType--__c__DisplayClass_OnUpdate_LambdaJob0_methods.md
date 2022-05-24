Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer, ProjectM.MiscAiGameplayData& miscAiGameplayData, ProjectM.AggroConsumer& aggroConsumer)
		ulong local4 = 0
		ulong local5 = 0

		if (miscAiGameplayData.IsFleeing == local4)
		    ProjectM.ModifiableBool active = aggroConsumer.Active

		    System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(active) //(ModifiableBool e)

		    if (boolean != False)

		        System.Int32 length = aggroBuffer.Length

		        if (length > 0)

		            T item = aggroBuffer.Item
		              = .
		              = .

		            if (length <= 0)

		                if (item == 0)
                            goto INSN_1806922E4
                        endif

		                if (item > 0)
                            goto INSN_1806922E4
                        endif

		                aggroBuffer.set_Item(local5, local5) //(Int32 index, T value)
		                EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		                Unity.Entities.Entity playerCombatBuffPrefab = this.playerCombatBuffPrefab
		                ulong local14 = 0
		                System.Int32 2 = 2

		                System.Boolean boolean2 = ProjectM.BuffUtility.TrySpawnBuff()
		            else

		                System.Boolean boolean3 = .HasComponent()

		                aggroBuffer.set_Item()
		            endif
                    
		            local5 += 1

		            System.Int32 length2 = aggroBuffer.Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.PlayerCombatBuffSystem/<>c__DisplayClass5_0& displayClass)
		ProjectM.ServerTime serverTime = displayClass.serverTime
		Unity.Entities.Entity playerCombatBuffPrefab = displayClass.playerCombatBuffPrefab
		this.serverTime = serverTime
		this.playerCombatBuffPrefab = playerCombatBuffPrefab
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		System.Int64 local5 = 2
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = postUpdateCommandBuffer
		this.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.PlayerCombatBuffSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Entities.Entity playerCombatBuffPrefab = this.playerCombatBuffPrefab
		displayClass.serverTime = constant1
		displayClass.playerCombatBuffPrefab = playerCombatBuffPrefab
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		System.Int64 local4 = 2
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = postUpdateCommandBuffer
		displayClass.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.MiscAiGameplayData miscAiGameplayData = .For(local6) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PlayerCombatBuffSystem componentSystem, ProjectM.PlayerCombatBuffSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PlayerCombatBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_0 = constant10
		this._ComponentDataFromEntity_PlayerCharacter_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000C22$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


