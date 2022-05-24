Type: <>c__DisplayClass_FindPlayerPositions


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	System.Void OriginalLambdaBody(ProjectM.Controller& controller)
		  = controller.

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .

		        ..ctor()
		    endif
            

		    T item2 = .Item
		      = .

		    System.Boolean boolean3 = .TryGetValue()

		    if (boolean3 == False)
                goto INSN_1828C7E1D
            endif

		    INSN_1828C7E1D:

		    .Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	System.Void ReadFromDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass18_0& displayClass)
		  = displayClass.
		this.translations = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> teams = displayClass.teams
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.teams.m_Cache
		this.teams = teams
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> travellers = displayClass.travellers
		this.teams.m_Cache = m_Cache
		this.travellers = travellers
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader> chunkLoaders = displayClass.chunkLoaders
		this.chunkLoaders = chunkLoaders
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	System.Void WriteToDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass18_0& displayClass)
		  = this.
		displayClass.translations = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> teams = this.teams
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.teams.m_Cache
		displayClass.teams = teams
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> travellers = this.travellers
		displayClass.teams.m_Cache = m_Cache
		displayClass.travellers = travellers
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader> chunkLoaders = this.chunkLoaders
		displayClass.chunkLoaders = chunkLoaders
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		if (constant1 == 0)
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Controller controller = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.WorldLoadingManagerSystem componentSystem, ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions/ProjectM.Terrain.RunWithoutJobSystem_000003E9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions <>c__DisplayClass_FindPlayerPositions = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions>()
		return


