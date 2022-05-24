Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Audio.IdleAISoundBuffer>& idleAISoundBuffer, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = idleAISoundBuffer.Length

		if (length > 0)

		    T item = idleAISoundBuffer.Item
		      = .

		    if (idleAISoundBuffer != local4)
		        ulong local7 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
		              = localToWorld.
		              = localToWorld.
		              = localToWorld.

		            Unity.Mathematics.float3 position = local7.Position
		            System.Single single = position.z
		            Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		            Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()

		            this.SetComponentData<Unity.Transforms.LocalToWorld>()
		        endif
                
		        local4 += 1

		        System.Int32 length2 = idleAISoundBuffer.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.LocalToWorld localToWorld = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Audio.IdleAISoundSystem componentSystem, ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(IdleAISoundSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Audio.RunWithoutJobSystem_000027EC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


