Type: <>c__DisplayClass_CheckHiddenModels


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Hybrid.HybridModelUser& hybridModelUser, ProjectM.Hideable& hideable, Unity.Transforms.Translation& translation)

		if (constant4 != 0)
		      = this.
		else
		    ulong local7 = 0
		endif
        
		hybridModelUser.TimeSinceLastSeen = local7

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass17_0& displayClass)
		  = displayClass.
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToRemoveBecauseHidden = displayClass.entitiesToRemoveBecauseHidden
		this. = 
		System.Single deltaTime = displayClass.deltaTime
		this.entitiesToRemoveBecauseHidden = entitiesToRemoveBecauseHidden
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	System.Void WriteToDisplayClass(ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass17_0& displayClass)
		  = this.
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToRemoveBecauseHidden = this.entitiesToRemoveBecauseHidden
		displayClass. = 
		System.Single deltaTime = this.deltaTime
		displayClass.entitiesToRemoveBecauseHidden = entitiesToRemoveBecauseHidden
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Hideable> runtime_hideable = runtimes.runtime_hideable
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModelUser hybridModelUser = .For(local5) //(Int32 i)

		    ProjectM.Hideable hideable = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.HybridModelSystem componentSystem, ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass17_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HybridModelSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels/ProjectM.Hybrid.RunWithoutJobSystem_0000261F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels <>c__DisplayClass_CheckHiddenModels = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels>()
		return


