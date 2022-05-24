Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CurrentGender& currentGender, ProjectM.CustomizationFeatures& customizationFeatures)

		if (constant4 < 2)

		    if (constant4 != constant6)

		        this.AddComponent<ProjectM.Hybrid.UpdateHybridModel>(entity) //(Entity e)
		        currentGender.GenderIndex = constant8
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.DetectGenderChangeSystem/<>c__DisplayClass0_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Hybrid.DetectGenderChangeSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CurrentGender currentGender = .For(local5) //(Int32 i)

		    ProjectM.CustomizationFeatures customizationFeatures = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.DetectGenderChangeSystem componentSystem, ProjectM.Hybrid.DetectGenderChangeSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DetectGenderChangeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Hybrid.RunWithoutJobSystem_00002601$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.DetectGenderChangeSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


