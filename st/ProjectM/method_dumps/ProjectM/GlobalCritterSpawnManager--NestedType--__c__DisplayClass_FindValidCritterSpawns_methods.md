Type: <>c__DisplayClass_FindValidCritterSpawns


	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.LocalToWorld& localToWorld)
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		  = this.
		ulong local6 = 0

		if (constant5 <= this.maxDistSq)
		    System.Single minDistSq = this.minDistSq

		    if (minDistSq <= constant5)

		        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		        ulong local10 = 0
		          =  * .
		        System.Single frustumAngle = this.frustumAngle

		        .Add(local10) //(T& value)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	System.Void ReadFromDisplayClass(ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0& displayClass)
		System.Single single = displayClass.chosenPlayerPos.z
		this. = single
		System.Single maxDistSq = displayClass.maxDistSq
		this.maxDistSq = maxDistSq
		System.Single minDistSq = displayClass.minDistSq
		Unity.Collections.NativeList`1<Unity.Entities.Entity> validSpawns = displayClass.validSpawns
		this.minDistSq = minDistSq
		System.Single single2 = displayClass.chosenPlayerForward.z
		this.chosenPlayerForward.z = single2
		System.Single frustumAngle = displayClass.frustumAngle
		this.frustumAngle = frustumAngle
		this.validSpawns = validSpawns
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	System.Void WriteToDisplayClass(ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0& displayClass)
		  = this.
		displayClass.chosenPlayerPos.z = 
		System.Single maxDistSq = this.maxDistSq
		displayClass.maxDistSq = maxDistSq
		System.Single minDistSq = this.minDistSq
		Unity.Collections.NativeList`1<Unity.Entities.Entity> validSpawns = this.validSpawns
		displayClass.minDistSq = minDistSq
		System.Single single = this.chosenPlayerForward.z
		displayClass.chosenPlayerForward.z = single
		System.Single frustumAngle = this.frustumAngle
		displayClass.frustumAngle = frustumAngle
		displayClass.validSpawns = validSpawns
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	System.Void ScheduleTimeInitialize(ProjectM.GlobalCritterSpawnManager componentSystem, ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GlobalCritterSpawnManager componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns/ProjectM.RunWithoutJobSystem_00000459$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns <>c__DisplayClass_FindValidCritterSpawns = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns>()
		return


