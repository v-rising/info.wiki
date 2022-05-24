Type: <>c__DisplayClass_DestroyOnAbilityCastJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DestroyOnAbilityCast& destroyOnAbilityCast, ProjectM.Buff& buff)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (constant15 == 0)
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        destroyOnAbilityCast.CastCount = 0
		    endif
            

		    if (constant15 == )
                goto INSN_180520D29
            endif

		    ProjectM.Shared.DestroyUtility.Destroy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DestroyOnAbilityCast destroyOnAbilityCast = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem componentSystem, ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyOnAbilityCastSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant10
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001179$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob <>c__DisplayClass_DestroyOnAbilityCastJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.DestroyOnAbilityCastSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnAbilityCastJob>()
		return


