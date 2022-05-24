Type: <>c__DisplayClass_CalculateChunksToSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = this.Length

		if (length > 0)
		    ulong local4 = 0

		    T item = this.Item
		      = .
		      = .

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    Unity.Mathematics.float2 worldCenter = .GetWorldCenter()

		    if (local7 > local4)
		    else
		    endif
            

		    if (local4 <= local7)
                goto INSN_1828C6D59
            endif

		    INSN_1828C6D59:

		    if (constant23 <= local4)
                goto INSN_1828C6D6D
            endif

		    INSN_1828C6D6D:

		    if (local4 <= constant23)
                goto INSN_1828C6D7D
            endif

		    INSN_1828C6D7D:

		    .Add()

		    if ( == 0)
                goto INSN_1828C6E6B
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]

		    .Add(local2) //(T& value)

		    INSN_1828C6E6B:

		    if ( == 0)
                goto INSN_1828C6ED6
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]

		    .Add()

		    INSN_1828C6ED6:

		    if ( == 0)
                goto INSN_1828C6F35
            endif

		    if ( == 0)
                goto INSN_1828C6F35
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 0 = 0
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]

		    .Add()

		    INSN_1828C6F35:
		    ulong local23 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_1828C706C
            endif

		    T item2 = .Item
		      = .
		      = .

		    if (item2 == 0)
                goto INSN_1828C7018
            endif

		    T value = .Value
		      = .

		    T value2 = .Value
		      = .

		    System.Boolean isEnemies = .IsEnemies()

		    if (isEnemies != False)
                goto INSN_1828C7053
            endif

		    INSN_1828C7018:

		    .Add(local1) //(T& value)

		    INSN_1828C7053:
		    local23 += 1

		    System.Int32 length3 = .Length

		    INSN_1828C706C:
		    local23 += 1

		    System.Int32 length4 = local18.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	System.Void ReadFromDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass16_0& displayClass)
		this.chunkLoaders = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk> adjacentChunks = displayClass.adjacentChunks
		this.adjacentChunks = adjacentChunks
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink> chunkPortals = displayClass.chunkPortals
		this.chunkPortals = chunkPortals
		this.teamChecker = chunkPortals
		this.teamChecker = 
		this.teamChecker = chunkPortals
		this.teamChecker = 
		this.teamChecker = chunkPortals
		this.teamChecker = 
		this.teamChecker = chunkPortals
		this.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	System.Void WriteToDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass16_0& displayClass)
		displayClass.chunkLoaders = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk> adjacentChunks = this.adjacentChunks
		displayClass.adjacentChunks = adjacentChunks
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink> chunkPortals = this.chunkPortals
		displayClass.chunkPortals = chunkPortals
		displayClass.teamChecker = chunkPortals
		displayClass.teamChecker = 
		displayClass.teamChecker = chunkPortals
		displayClass.teamChecker = 
		displayClass.teamChecker = chunkPortals
		displayClass.teamChecker = 
		displayClass.teamChecker = chunkPortals
		displayClass.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.WorldLoadingManagerSystem componentSystem, ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass16_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn/ProjectM.Terrain.RunWithoutJobSystem_000003D0$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn/ProjectM.Terrain.RunWithoutJobSystem_000003D0$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn/ProjectM.Terrain.RunWithoutJobSystem_000003D0$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


