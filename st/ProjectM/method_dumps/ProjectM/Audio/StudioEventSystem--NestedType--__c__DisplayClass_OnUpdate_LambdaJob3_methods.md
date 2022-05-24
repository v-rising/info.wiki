Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> parameterBuffer, ProjectM.Audio.StudioEventInstance& eventInstance)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = parameterBuffer.Length

		if (length > 0)

		    ProjectM.Audio.StudioEventParameterBuffer item = parameterBuffer.Item
		      = item.
		      = item.
		      = item.
		    System.Single value = item.Value

		    System.String string = .ToString()

		    T item2 = .Item
		    ulong local13 = 0
		      = .

		    FMOD.RESULT rESULT = eventInstance.setParameterByName(string, local4, local13) //(String name, Single value, Boolean ignoreseekspeed)
		    local4 += 1

		    System.Int32 length2 = parameterBuffer.Length
		endif
        

		parameterBuffer.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Audio.StudioEventInstance studioEventInstance = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.Audio.StudioEventSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(StudioEventSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


