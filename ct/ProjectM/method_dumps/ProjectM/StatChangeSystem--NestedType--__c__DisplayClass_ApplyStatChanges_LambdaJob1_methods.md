Type: <>c__DisplayClass_ApplyStatChanges_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.StatChangeListener& statChangeListener)
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = this.Length

		if (length > 0)
		    System.Int32 1 = 1

		    ProjectM.StatChangeEvent statChangeEvent = this.ElementAt(local3) //(Int32 index)
		    Unity.Entities.Entity source = statChangeEvent.Source

		    if (statChangeListener.Outgoing == False)

		        [instruction error - managed method being called is null]

		        if (statChangeEvent != 0)
                    goto INSN_181C19634
                endif

		        if (statChangeListener.Outgoing == statChangeEvent)
                    goto INSN_181C195F0
                endif
		    endif
            

		    [instruction error - managed method being called is null]

		    if (statChangeEvent == 0)
                goto INSN_181C195F0
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = .HasComponent(source) //(Entity entity)

		    if (boolean == False)
                goto INSN_181C195C2
            endif

		    ProjectM.EntityOwner item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_181C195C7
            endif

		    INSN_181C195C2:

		    if (1 == 0)
                goto INSN_181C195F0
            endif

		    INSN_181C195C7:
		    Unity.Entities.Entity callerEntity = statChangeListener.CallerEntity
		    System.Int32 functionHash = statChangeListener.FunctionHash

		    .Add()

		    INSN_181C195F0:
		    local3 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return

		INSN_181C19634:
		Unity.Entities.Entity callerEntity2 = statChangeListener.CallerEntity
		System.Int32 functionHash2 = statChangeListener.FunctionHash



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.StatChangeSystem/<>c__DisplayClass12_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.StatChangeEvent> mergedChanges = displayClass.mergedChanges
		this.mergedChanges = mergedChanges
		Unity.Collections.NativeList`1<ProjectM.StatChangeSystem/CallStatChangeListener> listenersToCall = displayClass.listenersToCall
		this.listenersToCall = listenersToCall
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.StatChangeSystem/<>c__DisplayClass12_0& displayClass)
		displayClass.mergedChanges = constant1
		Unity.Collections.NativeList`1<ProjectM.StatChangeSystem/CallStatChangeListener> listenersToCall = this.listenersToCall
		displayClass.listenersToCall = listenersToCall
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeListener statChangeListener = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.StatChangeSystem componentSystem, ProjectM.StatChangeSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(StatChangeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant10
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1/ProjectM.RunWithoutJobSystem_00001101$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1 <>c__DisplayClass_ApplyStatChanges_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1>()
		return


