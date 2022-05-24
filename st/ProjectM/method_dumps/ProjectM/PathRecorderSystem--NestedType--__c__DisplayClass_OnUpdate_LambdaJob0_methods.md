Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PathRecorder& pathRecorder, Unity.Entities.DynamicBuffer`1<ProjectM.PathRecorderEntry>& pathBuffer, Unity.Transforms.Translation& translation)

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Int32 length = pathBuffer.Length
		    ulong local7 = 0

		    if (pathRecorder.BufferLength > local7)
		        System.Int32 -1 = 4294967295

		        ProjectM.PathRecorderEntry item = pathBuffer.Item

		        System.Single single = Unity.Mathematics.math.distance()
		        System.Single pointDistance = pathRecorder.PointDistance

		        if (pointDistance > single)
                    goto INSN_1848BD637
                endif
		    endif
            

		    ProjectM.PathRecorderEntry item2 = pathBuffer.Item

		    pathBuffer.set_Item()
		    local7 += 1

		    System.Int32 length2 = pathBuffer.Length
		    System.Int32 bufferLength = pathRecorder.BufferLength
		    pathRecorder.BufferIndex = local7

		    if (bufferLength >= length)
                goto INSN_1848BD637
            endif
		    bufferLength += 1
		    pathRecorder.BufferLength = bufferLength

		    INSN_1848BD637:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.PathRecorderSystem/<>c__DisplayClass2_0& displayClass)
		this.localPlayerEntity = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.PathRecorderSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.localPlayerEntity = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.PathRecorderEntry> runtime_pathBuffer = runtimes.runtime_pathBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.PathRecorder pathRecorder = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PathRecorderSystem componentSystem, ProjectM.PathRecorderSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PathRecorderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001558$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PathRecorderSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


