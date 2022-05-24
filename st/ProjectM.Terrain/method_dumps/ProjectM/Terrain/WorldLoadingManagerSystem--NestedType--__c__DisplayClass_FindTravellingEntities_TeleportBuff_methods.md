Type: <>c__DisplayClass_FindTravellingEntities_TeleportBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	System.Void OriginalLambdaBody(ProjectM.Buff& buff, ProjectM.TeleportBuff& teleportBuff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    ProjectM.ControlledBy item = this.Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
		          = teleportBuff.

		        .set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	System.Void ReadFromDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass17_0& displayClass)
		  = displayClass.
		this.controlledBy = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> user = displayClass.user
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.user.m_Cache
		this.user = user
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> travellers = displayClass.travellers
		this.user.m_Cache = m_Cache
		this.travellers = travellers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	System.Void WriteToDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass17_0& displayClass)
		  = this.
		displayClass.controlledBy = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> user = this.user
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.user.m_Cache
		displayClass.user = user
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> travellers = this.travellers
		displayClass.user.m_Cache = m_Cache
		displayClass.travellers = travellers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Buff buff = runtimes.For(local5) //(Int32 i)

		    ProjectM.TeleportBuff teleportBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.WorldLoadingManagerSystem componentSystem, ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass17_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff/ProjectM.Terrain.RunWithoutJobSystem_000003E0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff <>c__DisplayClass_FindTravellingEntities_TeleportBuff = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff>()
		return


