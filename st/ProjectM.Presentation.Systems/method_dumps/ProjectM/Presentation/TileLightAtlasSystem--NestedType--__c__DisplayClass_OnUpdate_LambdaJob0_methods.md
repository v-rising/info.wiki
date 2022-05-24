Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(System.Int32 entityInQueryIndex, Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.TileLightResultBuffer> tileLightResultBuffer)
		ulong local3 = 0

		if (entityInQueryIndex < 256)

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		    entityInQueryIndex += constant9
		    entityInQueryIndex -= constant9
		    entityInQueryIndex += entityInQueryIndex
		    ulong local8 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		    local8 += 1
		    entityInQueryIndex. = local8
		    entityInQueryIndex += 2048
		     += 32

		    if (local8 == 32)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.TileLightAtlasSystem/<>c__DisplayClass4_0& displayClass)
		this.colorArray = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.TileLightAtlasSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.colorArray = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn()
		this._runtimes = 0

		this.IterateEntities(chunk, local5) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    System.Int32 int32 = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.TileLightAtlasSystem componentSystem, ProjectM.Presentation.TileLightAtlasSystem/<>c__DisplayClass4_0& displayClass)

		[instruction error - managed method being called is null]
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_0000023A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


