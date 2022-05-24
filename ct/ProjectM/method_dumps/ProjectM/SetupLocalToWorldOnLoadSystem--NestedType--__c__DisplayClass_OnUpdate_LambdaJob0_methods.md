Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.LocalToWorld& localToWorld, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		  = translation.

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3
		localToWorld.Value = constant15
		localToWorld. = float4
		localToWorld. = float42
		localToWorld. = float43
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.LocalToWorld localToWorld = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetupLocalToWorldOnLoadSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(SetupLocalToWorldOnLoadSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000015FC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


