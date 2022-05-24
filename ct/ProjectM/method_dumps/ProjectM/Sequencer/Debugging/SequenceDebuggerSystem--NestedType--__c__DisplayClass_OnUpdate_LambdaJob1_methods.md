Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance, Stunlock.Sequencer.SequenceAsset& sequenceAsset, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStates, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerStateHistory>& historyBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.Debugging.SequencerBlackboardHistory>& blackboardHistoryBuffer, ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo& historyInfo)

		.<OnUpdate>b__3_1()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 104 = 104
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Stunlock.Sequencer.SequenceAsset> runtime_sequenceAsset = runtimes.runtime_sequenceAsset
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Sequencer.Debugging.SequencerStateHistory> runtime_historyBuffer = runtimes.runtime_historyBuffer
		  = runtimes.
		  = runtimes.
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local6) //(Int32 i)

		    Stunlock.Sequencer.SequenceAsset sequenceAsset = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer3 = .For()

		    ProjectM.Sequencer.Debugging.SequencerDebugHistoryInfo sequencerDebugHistoryInfo = .For(local6) //(Int32 i)

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Debugging.SequenceDebuggerSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(SequenceDebuggerSystem componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Debugging.SequenceDebuggerSystem/ProjectM.Sequencer.Debugging.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


