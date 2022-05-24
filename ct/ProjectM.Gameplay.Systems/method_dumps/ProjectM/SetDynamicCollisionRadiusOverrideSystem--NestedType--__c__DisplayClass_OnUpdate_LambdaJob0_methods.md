Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DynamicCollision& dynamicCollision)

		ProjectM.SetDynamicCollisionRadiusOverrideSystem.<OnUpdate>g__SetRadiusOverride|0_1()

		ProjectM.SetDynamicCollisionRadiusOverrideSystem.<OnUpdate>g__SetRadiusOverride|0_1()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetDynamicCollisionRadiusOverrideSystem/<>c__DisplayClass0_0& displayClass)
		this.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetDynamicCollisionRadiusOverrideSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_181B03135
        endif

		ProjectM.DynamicCollision dynamicCollision = runtimes.For(local5) //(Int32 i)

		this.OriginalLambdaBody(dynamicCollision) //(DynamicCollision& dynamicCollision)
		local5 += 1

		INSN_181B03135:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetDynamicCollisionRadiusOverrideSystem componentSystem, ProjectM.SetDynamicCollisionRadiusOverrideSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetDynamicCollisionRadiusOverrideSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000DEE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetDynamicCollisionRadiusOverrideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


