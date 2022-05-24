Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.Rotation& rotation, ProjectM.SpellMovement& spellMovement)
		  = spellMovement.

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotationSafe()
		rotation.Value = constant21

		if (rotation <= 0x7F800000)
		    Unity.Mathematics.float4 local8 = quaternion.value

		    if (local8 == 0)
		        Unity.Mathematics.float4 local9 = quaternion.value

		        if (local9 == 0)

		            if (quaternion == 0)
                        goto INSN_1846D381A
                    endif
		        endif
                

		        UnityEngine.Debug.LogError("Rotation is NaN in ProjectileSystem_Spawn_Client!") //(Object message)

		        INSN_1846D381A:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Rotation rotation = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellMovement spellMovement = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ProjectileSystem_Spawn_Client componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(ProjectileSystem_Spawn_Client componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000FAD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ProjectileSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


