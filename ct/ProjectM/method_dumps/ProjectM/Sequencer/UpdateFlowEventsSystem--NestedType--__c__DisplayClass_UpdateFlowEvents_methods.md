Type: <>c__DisplayClass_UpdateFlowEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStates, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& blackBoardBuffer, Stunlock.Sequencer.SequenceAsset& sequenceAsset)
		ulong local7 = 0

		Stunlock.Sequencer.SequenceBlob value = .Value

		System.Boolean boolean = .HasComponent()
		sequenceInstance.Hidden = boolean

		if (constant14 != local7)
		    System.Boolean local10 = constant15 == local7
		endif
        
		sequenceInstance.HiddenInFly = local7

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		..ctor()

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Stunlock.Sequencer.SequenceBlob value2 = .Value
		System.Int32 lastFrameRun = sequenceInstance.LastFrameRun
		System.Int32 m_Length = value2.EventMetaData.m_Length

		if (lastFrameRun == 0)
            goto INSN_181D10F3C
        endif
		System.Int32 currentFrame = this.currentFrame

		if (lastFrameRun == currentFrame)
            goto INSN_181D10F3C
        endif

		if (m_Length <= 0)
            goto INSN_181D10F3C
        endif
		System.Int32 0 = 0
		local7. = local7
		local7 += 1
		local7 += 40
		local7 += 1

		INSN_181D10F3C:

		if (m_Length <= 0)
            goto INSN_181D10F7C
        endif
		System.Int32 0 = 0
		local7. = local7
		local7 += 1
		local7 += 40
		local7 += 1

		INSN_181D10F7C:
		System.Int32 m_Length2 = value.ParticleEvents.m_Length

		if (m_Length2 != 0)
            goto INSN_181D10FD3
        endif
		ulong local26 = 0

		ProjectM.Sequencer.UpdateFlowEventsSystem.SetPlaybackSpeedRecursive(local26, local7, 1) //(Int32 nodeIndex, InputData& input, Single playbackSpeed)

		System.Boolean boolean2 = ProjectM.Sequencer.UpdateFlowEventsSystem.ValidatePlaybackSpeed(local26, m_Length) //(InputData& input, Int32 eventCount)

		if (boolean2 != False)
            goto INSN_181D10FBA
        endif
		System.Int64 local29 = 2
		value.ParticleEvents.m_Length = local29

		INSN_181D10FBA:

		ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive()
		System.Int32 m_Length3 = value.ParticleEvents.m_Length

		INSN_181D10FD3:

		if (m_Length3 != 1)
            goto INSN_181D10FF3
        endif

		System.Boolean boolean3 = ProjectM.Sequencer.UpdateFlowEventsSystem.UpdateNodeRecursive()
		System.Int32 m_Length4 = value.ParticleEvents.m_Length

		INSN_181D10FF3:

		if (m_Length4 != 2)
            goto INSN_181D11029
        endif

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181D11029
        endif

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_181D11029:
		System.Int32 currentFrame2 = this.currentFrame
		sequenceInstance.LastFrameRun = currentFrame2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.UpdateFlowEventsSystem/<>c__DisplayClass3_0& displayClass)
		System.Boolean isFlying = displayClass.isFlying
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.isFlying = isFlying
		System.Single currentTime = displayClass.currentTime
		this.currentTime = currentTime
		System.Int32 currentFrame = displayClass.currentFrame
		this.currentFrame = currentFrame
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	System.Void WriteToDisplayClass(ProjectM.Sequencer.UpdateFlowEventsSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.isFlying = constant1
		System.Single currentTime = this.currentTime
		displayClass.currentTime = currentTime
		System.Int32 currentFrame = this.currentFrame
		displayClass.currentFrame = currentFrame
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<Stunlock.Sequencer.EventStateElement> runtime_eventStates = runtimes.runtime_eventStates
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count <= 0)
            goto INSN_181D10D42
        endif

		Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local6) //(Int32 i)

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		Stunlock.Sequencer.SequenceAsset sequenceAsset = .For(local6) //(Int32 i)
		local6 += 1

		INSN_181D10D42:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.UpdateFlowEventsSystem componentSystem, ProjectM.Sequencer.UpdateFlowEventsSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateFlowEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Disabled_0 = constant13
		this._ComponentDataFromEntity_Disabled_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.DestroySequenceOnCompletion> componentDataFromEntity2 = .GetComponentDataFromEntity<Stunlock.Sequencer.DestroySequenceOnCompletion>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_DestroySequenceOnCompletion_1 = constant15
		this._ComponentDataFromEntity_DestroySequenceOnCompletion_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents/ProjectM.Sequencer.RunWithoutJobSystem_000022B4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents <>c__DisplayClass_UpdateFlowEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents>()
		return


