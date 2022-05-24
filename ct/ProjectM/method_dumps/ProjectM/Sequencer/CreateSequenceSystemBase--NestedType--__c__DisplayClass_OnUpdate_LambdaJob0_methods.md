Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& buffer, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement>& gameplayInValues, Stunlock.Sequencer.SequenceInput& sequenceInput)
		ulong local5 = 0

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Stunlock.Sequencer.SequenceInputBlob value = .Value

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		ulong local12 = 0

		System.Int32 length = gameplayInValues.Length

		if (length > 0)

		    Stunlock.Sequencer.DefaultBlackboardValueElement elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Stunlock.Sequencer.DefaultBlackboardValueElement>()
		    ulong local16 = 0

		    if ( > local16)

		        Stunlock.Sequencer.SequenceInputElement item = value.Item

		        System.Boolean boolean = Unity.Collections.FixedString64.op_Equality()

		        if (boolean == False)
		            local16 += 1
		        else

		            Stunlock.Sequencer.SequenceInputElement item2 = value.Item
		            Stunlock.Sequencer.SocketDefaultValue defaultValue = elementAsReadonlyRef.DefaultValue
		            Stunlock.Sequencer.BlackboardRegisterType type = elementAsReadonlyRef.Type

		            System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister(type) //(BlackboardRegisterType type)

		            Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		        endif
                
		        local12 += 1

		        System.Int32 length2 = gameplayInValues.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<Stunlock.Sequencer.DefaultBlackboardValueElement> runtime_gameplayInValues = runtimes.runtime_gameplayInValues
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Stunlock.Sequencer.SequenceInput sequenceInput = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.CreateSequenceSystemBase componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(CreateSequenceSystemBase componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_00002216$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.CreateSequenceSystemBase/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


