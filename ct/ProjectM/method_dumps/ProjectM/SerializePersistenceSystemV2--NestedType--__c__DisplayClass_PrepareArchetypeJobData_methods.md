Type: <>c__DisplayClass_PrepareArchetypeJobData


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local3 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local1)
		    ulong local5 = 0
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    if (constant9 != 0)

		        System.Int32 length = .Length
		        Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> archetypeChunks = this.archetypeChunks

		        UnsafeChunkUtility.AppendChunksForArchetype()

		        System.Int32 value = .Value
		        local4 += value

		        .Value = local4

		        .Add()
		    endif
            
		    local3 += 1
		    local5 += 8
		endif
        

		System.Int32 length2 = .Length
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		ulong local17 = 0

		System.Int32 length3 = .Length

		if (local14 >= length3)
            goto INSN_181BF83DB
        endif

		T item = .Item
		local14 += 1
		local17 += item

		if (local15 == 3)
            goto INSN_181BF83C7
        endif

		if (local17 >= )
            goto INSN_181BF83DB
        endif

		INSN_181BF83C7:

		System.Int32 length4 = .Length

		INSN_181BF83DB:
		local14 -= local14
		local15 += 1
		Unity.Collections.NativeArray`1<ProjectM.SerializePersistenceSystemV2/SerializeJobData> jobDatas = this.jobDatas
		jobDatas.m_Length = local17
		local16 += 12
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	System.Void ReadFromDisplayClass(ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass39_0& displayClass)
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		this.archetypes = constant1
		Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> archetypeChunks = displayClass.archetypeChunks
		this.archetypeChunks = archetypeChunks
		Unity.Collections.NativeReference`1<System.Int32> totalChunksToSerialize = displayClass.totalChunksToSerialize
		this.totalChunksToSerialize = totalChunksToSerialize
		Unity.Collections.NativeList`1<ProjectM.SerializePersistenceSystemV2/ArchetypeWithChunkCount> archetypesWithChunkCount = displayClass.archetypesWithChunkCount
		this.archetypesWithChunkCount = archetypesWithChunkCount
		Unity.Collections.NativeArray`1<ProjectM.SerializePersistenceSystemV2/SerializeJobData> jobDatas = displayClass.jobDatas
		this.jobDatas = jobDatas
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	System.Void WriteToDisplayClass(ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass39_0& displayClass)
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		displayClass.archetypes = constant1
		Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> archetypeChunks = this.archetypeChunks
		displayClass.archetypeChunks = archetypeChunks
		Unity.Collections.NativeReference`1<System.Int32> totalChunksToSerialize = this.totalChunksToSerialize
		displayClass.totalChunksToSerialize = totalChunksToSerialize
		Unity.Collections.NativeList`1<ProjectM.SerializePersistenceSystemV2/ArchetypeWithChunkCount> archetypesWithChunkCount = this.archetypesWithChunkCount
		displayClass.archetypesWithChunkCount = archetypesWithChunkCount
		Unity.Collections.NativeArray`1<ProjectM.SerializePersistenceSystemV2/SerializeJobData> jobDatas = this.jobDatas
		displayClass.jobDatas = jobDatas
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	System.Void ScheduleTimeInitialize(ProjectM.SerializePersistenceSystemV2 componentSystem, ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass39_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass39_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData/ProjectM.RunWithoutJobSystem_000015EE$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


