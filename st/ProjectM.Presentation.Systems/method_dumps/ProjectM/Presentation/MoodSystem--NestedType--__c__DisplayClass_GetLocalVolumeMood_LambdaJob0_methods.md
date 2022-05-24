Type: <>c__DisplayClass_GetLocalVolumeMood_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.LocalToWorld& localToWorld, ProjectM.Presentation.MoodIndex& moodIndex, ProjectM.Presentation.MoodColliderSphere& sphere)
		  = localToWorld.
		System.Single fadeDistance = sphere.FadeDistance
		//UNKNOWN CLASS OFFSET READ HERE
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z

		if (fadeDistance > constant5)
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 position2 = .Position
		    ulong local15 = 0
		    System.Single fadeDistance2 = sphere.FadeDistance

		    [instruction error - managed method being called is null]

		    if (Math == 0)

		        if (fadeDistance2 > 0.0010000000474974513)
		        endif
                
		    endif
            

		    [instruction error - managed method being called is null]

		    if (Math != 0)
                goto INSN_180A8364C
            endif

		    INSN_180A8364C:
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		    ulong local20 = 0

		    if (Math != 0)
                goto INSN_180A83665
            endif

		    if (local20 <= 0x3F800000)
                goto INSN_180A83668
            endif

		    INSN_180A83665:

		    INSN_180A83668:

		    .Add(local19) //(T& value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0& displayClass)
		System.Single single = displayClass.lookAtPosition.z
		this.moodImportance = constant1
		Unity.Collections.NativeList`1<ProjectM.Presentation.MoodSystem/LocalMood> localMoods = displayClass.localMoods
		this.lookAtPosition.z = single
		this.localMoods = localMoods
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0& displayClass)
		System.Single single = this.lookAtPosition.z
		displayClass.moodImportance = constant1
		Unity.Collections.NativeList`1<ProjectM.Presentation.MoodSystem/LocalMood> localMoods = this.localMoods
		displayClass.lookAtPosition.z = single
		displayClass.localMoods = localMoods
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.LocalToWorld localToWorld = runtimes.For(local5) //(Int32 i)

		    ProjectM.Presentation.MoodIndex moodIndex = .For(local5) //(Int32 i)

		    ProjectM.Presentation.MoodColliderSphere moodColliderSphere = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.MoodSystem componentSystem, ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MoodSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass19_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_000001D9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0 <>c__DisplayClass_GetLocalVolumeMood_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob0>()
		return


