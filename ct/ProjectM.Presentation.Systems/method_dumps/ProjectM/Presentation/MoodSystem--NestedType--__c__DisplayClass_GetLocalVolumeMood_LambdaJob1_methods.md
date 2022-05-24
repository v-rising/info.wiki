Type: <>c__DisplayClass_GetLocalVolumeMood_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Transforms.LocalToWorld& localToWorld, ProjectM.Presentation.MoodIndex& moodIndex, ProjectM.Presentation.MoodColliderBox& box)
		  = localToWorld.
		  = localToWorld.
		//UNKNOWN CLASS OFFSET READ HERE
		  = localToWorld.

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.inverse()
		System.Single single = this.lookAtPosition.z
		  = box.
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3

		System.Single single2 = ProjectM.Presentation.MoodSystem.SqDistanceToOOBB()
		System.Single fadeDistance = box.FadeDistance
		System.Single fadeDistance2 = box.FadeDistance

		[instruction error - managed method being called is null]

		if (Math == 0)

		    if (fadeDistance2 > 0.0010000000474974513)
		    endif
            
		endif
        

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0& displayClass)
		System.Single single = displayClass.lookAtPosition.z
		this.moodImportance = constant1
		Unity.Collections.NativeList`1<ProjectM.Presentation.MoodSystem/LocalMood> localMoods = displayClass.localMoods
		this.lookAtPosition.z = single
		this.localMoods = localMoods
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0& displayClass)
		System.Single single = this.lookAtPosition.z
		displayClass.moodImportance = constant1
		Unity.Collections.NativeList`1<ProjectM.Presentation.MoodSystem/LocalMood> localMoods = this.localMoods
		displayClass.lookAtPosition.z = single
		displayClass.localMoods = localMoods
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.LocalToWorld localToWorld = runtimes.For(local5) //(Int32 i)

		    ProjectM.Presentation.MoodIndex moodIndex = .For(local5) //(Int32 i)

		    ProjectM.Presentation.MoodColliderBox moodColliderBox = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.MoodSystem componentSystem, ProjectM.Presentation.MoodSystem/<>c__DisplayClass19_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MoodSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass19_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1/ProjectM.Presentation.RunWithoutJobSystem_000001E2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1 <>c__DisplayClass_GetLocalVolumeMood_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.MoodSystem/ProjectM.Presentation.<>c__DisplayClass_GetLocalVolumeMood_LambdaJob1>()
		return


