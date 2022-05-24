Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UserOwner& userOwner, ProjectM.PrefabGUID& prefabGuid, ProjectM.LimitOnePerUser& limitOnePerUser)
		ulong local5 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local5)

		    if (constant7 == constant6)
		        Unity.Collections.NativeArray`1<ProjectM.UserOwner> alreadyExistingUsers = this.alreadyExistingUsers
		          = userOwner.

		        [instruction error - managed method being called is null]

		        if (alreadyExistingUsers != 0)

		            ProjectM.Shared.DestroyUtility.Destroy()

		            .AddComponent<ProjectM.Dead>()
		        endif
                
		        local5 += 1
		        local5 += 4
		        local5 += 12
		        local5 += 8
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.LimitOnePerUserSystem/<>c__DisplayClass2_0& displayClass)
		this.alreadyExistingPrefabGuids = constant1
		Unity.Collections.NativeArray`1<ProjectM.UserOwner> alreadyExistingUsers = displayClass.alreadyExistingUsers
		this.alreadyExistingUsers = alreadyExistingUsers
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> alreadyExistingEntities = displayClass.alreadyExistingEntities
		this.alreadyExistingEntities = alreadyExistingEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.LimitOnePerUserSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.alreadyExistingPrefabGuids = constant1
		Unity.Collections.NativeArray`1<ProjectM.UserOwner> alreadyExistingUsers = this.alreadyExistingUsers
		displayClass.alreadyExistingUsers = alreadyExistingUsers
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> alreadyExistingEntities = this.alreadyExistingEntities
		displayClass.alreadyExistingEntities = alreadyExistingEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.PrefabGUID> runtime_prefabGuid = runtimes.runtime_prefabGuid
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UserOwner userOwner = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    ProjectM.LimitOnePerUser limitOnePerUser = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.LimitOnePerUserSystem componentSystem, ProjectM.Gameplay.Systems.LimitOnePerUserSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(LimitOnePerUserSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000155D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.LimitOnePerUserSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


