Type: <>c__DisplayClass_GetPerformanceDump_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.PerformanceSummaryElement> buffer)
		ulong local4 = 0
		ulong local7 = 0
		ulong local8 = 0

		System.String csvHeader = ProjectM.PerformanceSummaryElement.GetCsvHeader()

		System.Text.StringBuilder stringBuilder = .AppendLine(csvHeader) //(String value)

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (boolean == False)
		          = .
		          = .
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> chunkMetadatas = this.chunkMetadatas
		        ProjectM.ClientConsoleCommandSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.String string = .ToCsvRow(chunkMetadatas, entityManager) //(NativeHashMap`2 chunkMetadatas, EntityManager entityManager)

		        System.Text.StringBuilder stringBuilder2 = .AppendLine(string) //(String value)
		    endif
            

		    .Dispose()

		    if (local24 != 0)
                goto INSN_1811809DD
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1811809DD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass28_0& displayClass)
		this.dumpBuilder = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> chunkMetadatas = displayClass.chunkMetadatas
		ProjectM.ClientConsoleCommandSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		this.chunkMetadatas = chunkMetadatas



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass28_0& displayClass)
		displayClass.dumpBuilder = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> chunkMetadatas = this.chunkMetadatas
		ProjectM.ClientConsoleCommandSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		displayClass.chunkMetadatas = chunkMetadatas



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientConsoleCommandSystem componentSystem, ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass28_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass28_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0 <>c__DisplayClass_GetPerformanceDump_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0>()
		return


