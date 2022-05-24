Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.BuffSequenceSpawned>& buffSequencesSpawned, Unity.Entities.DynamicBuffer`1<ProjectM.BuffSequence>& buffSequences, ProjectM.Buff& buff, ProjectM.EntityOwner& entityOwner)
		ulong local6 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner item = .Item
		endif
        

		System.Int32 length = buffSequencesSpawned.Length

		if (length <= 0)
            goto INSN_181B62E4C
        endif

		T item2 = buffSequencesSpawned.Item

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_181B62E25
        endif

		System.Boolean boolean3 = this.CheckConditionGroup()

		if (boolean3 == False)
            goto INSN_181B62DC6
        endif

		.set_Item()

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_181B62E1E
        endif

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_181B62E1E
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		Stunlock.Sequencer.SequenceInput item4 = .Item

		Stunlock.Sequencer.SequenceInputBlob value = .Value

		..ctor()

		System.Boolean boolean6 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean6 == False)
            goto INSN_181B62AEE
        endif

		.WriteRegister<Unity.Entities.Entity>()

		INSN_181B62AEE:

		System.Boolean boolean7 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean7 == False)
            goto INSN_181B62B2D
        endif

		.WriteRegister<Unity.Entities.Entity>()

		INSN_181B62B2D:

		System.Boolean boolean8 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean8 == False)
            goto INSN_181B62B73
        endif

		.WriteRegister<Unity.Entities.Entity>()

		INSN_181B62B73:

		System.Boolean boolean9 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean9 == False)
            goto INSN_181B62BFB
        endif

		System.Boolean boolean10 = .HasComponent()

		if (boolean10 == False)
            goto INSN_181B62BFB
        endif

		T item5 = .Item
		  = .

		.WriteRegister<Unity.Mathematics.float3>()

		INSN_181B62BFB:

		System.Boolean boolean11 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean11 == False)
            goto INSN_181B62C7A
        endif

		System.Boolean boolean12 = .HasComponent()

		if (boolean12 == False)
            goto INSN_181B62C7A
        endif

		T item6 = .Item

		.WriteRegister<Unity.Mathematics.quaternion>()

		INSN_181B62C7A:

		System.Boolean boolean13 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean13 == False)
            goto INSN_181B62CBB
        endif
		  = buffSequencesSpawned.

		.WriteRegister<System.Byte>()

		INSN_181B62CBB:

		System.Boolean boolean14 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean14 == False)
            goto INSN_181B62D34
        endif

		System.Boolean boolean15 = .HasComponent(entity) //(Entity entity)

		if (boolean15 == False)
            goto INSN_181B62D34
        endif

		ProjectM.LifeTime item7 = .Item

		.WriteRegister<System.Single>()

		INSN_181B62D34:

		System.Boolean boolean16 = ProjectM.Sequencer.BuffSequenceSystem.TryGetIndex()

		if (boolean16 == False)
            goto INSN_181B62E1E
        endif

		System.Boolean boolean17 = .HasComponent()

		if (boolean17 == False)
            goto INSN_181B62E1E
        endif

		T item8 = .Item
		  = .

		.WriteRegister<Unity.Mathematics.float3>()

		INSN_181B62DC6:
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer

		ProjectM.Shared.DestroyUtility.Destroy()

		value.RemoveAt(local6) //(Int32 index)

		System.Int32 int32 = value.Add()

		INSN_181B62E1E:

		INSN_181B62E25:
		local6 += 1

		System.Int32 length2 = value.Length

		INSN_181B62E4C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.BuffSequenceSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		  = displayClass.
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> getBlackboardBuffer = displayClass.getBlackboardBuffer
		this.getBlackboardBuffer = getBlackboardBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getSequenceInput.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> getSequenceInput = displayClass.getSequenceInput
		this.getSequenceInput = getSequenceInput
		Unity.Collections.FixedString64 inputEntity = displayClass.inputEntity
		this.getSequenceInput.m_Cache = m_Cache
		  = displayClass.
		this.inputEntity = inputEntity
		System.Byte byte0014 = displayClass.inputEntity.bytes.offset0016.byte0014
		this. = m_Cache
		System.Byte byte00142 = displayClass.inputEntity.bytes.offset0032.byte0014
		this.inputEntity.bytes.offset0016.byte0014 = byte0014
		Unity.Collections.FixedString64 inputBuffTarget = displayClass.inputBuffTarget
		this.inputEntity.bytes.offset0032.byte0014 = byte00142
		  = displayClass.
		this.inputBuffTarget = inputBuffTarget
		System.Byte byte00143 = displayClass.inputBuffTarget.bytes.offset0016.byte0014
		this. = byte00142
		System.Byte byte00144 = displayClass.inputBuffTarget.bytes.offset0032.byte0014
		this.inputBuffTarget.bytes.offset0016.byte0014 = byte00143
		Unity.Collections.FixedString64 inputOwner = displayClass.inputOwner
		this.inputBuffTarget.bytes.offset0032.byte0014 = byte00144
		  = displayClass.
		this.inputOwner = inputOwner
		System.Byte byte00145 = displayClass.inputOwner.bytes.offset0016.byte0014
		this. = byte00144
		System.Byte byte00146 = displayClass.inputOwner.bytes.offset0032.byte0014
		this.inputOwner.bytes.offset0016.byte0014 = byte00145
		Unity.Collections.FixedString64 inputPosition = displayClass.inputPosition
		this.inputOwner.bytes.offset0032.byte0014 = byte00146
		  = displayClass.
		this.inputPosition = inputPosition
		System.Byte byte00147 = displayClass.inputPosition.bytes.offset0016.byte0014
		this. = byte00146
		System.Byte byte00148 = displayClass.inputPosition.bytes.offset0032.byte0014
		this.inputPosition.bytes.offset0016.byte0014 = byte00147
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.inputPosition.bytes.offset0032.byte0014 = byte00148
		Unity.Entities.LookupCache m_Cache2 = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Collections.FixedString64 inputRotation = displayClass.inputRotation
		this.getTranslation.m_Cache = m_Cache2
		  = displayClass.
		this.inputRotation = inputRotation
		System.Byte byte00149 = displayClass.inputRotation.bytes.offset0016.byte0014
		this. = m_Cache2
		System.Byte byte001410 = displayClass.inputRotation.bytes.offset0032.byte0014
		this.inputRotation.bytes.offset0016.byte0014 = byte00149
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this.inputRotation.bytes.offset0032.byte0014 = byte001410
		Unity.Entities.LookupCache m_Cache3 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		Unity.Collections.FixedString64 inputStacks = displayClass.inputStacks
		this.getRotation.m_Cache = m_Cache3
		  = displayClass.
		this.inputStacks = inputStacks
		System.Byte byte001411 = displayClass.inputStacks.bytes.offset0016.byte0014
		this. = m_Cache3
		System.Byte byte001412 = displayClass.inputStacks.bytes.offset0032.byte0014
		this.inputStacks.bytes.offset0016.byte0014 = byte001411
		Unity.Collections.FixedString64 inputLifeTime = displayClass.inputLifeTime
		this.inputStacks.bytes.offset0032.byte0014 = byte001412
		  = displayClass.
		this.inputLifeTime = inputLifeTime
		System.Byte byte001413 = displayClass.inputLifeTime.bytes.offset0016.byte0014
		this. = byte001412
		System.Byte byte001414 = displayClass.inputLifeTime.bytes.offset0032.byte0014
		this.inputLifeTime.bytes.offset0016.byte0014 = byte001413
		this.inputLifeTime.bytes.offset0032.byte0014 = byte001414
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> getLifeTime = displayClass.getLifeTime
		Unity.Entities.LookupCache m_Cache4 = displayClass.getLifeTime.m_Cache
		this.getLifeTime = getLifeTime
		Unity.Collections.FixedString64 inputEndPosition = displayClass.inputEndPosition
		this.getLifeTime.m_Cache = m_Cache4
		  = displayClass.
		this.inputEndPosition = inputEndPosition
		System.Byte byte001415 = displayClass.inputEndPosition.bytes.offset0016.byte0014
		this. = m_Cache4
		System.Byte byte001416 = displayClass.inputEndPosition.bytes.offset0032.byte0014
		this.inputEndPosition.bytes.offset0016.byte0014 = byte001415
		this.inputEndPosition.bytes.offset0032.byte0014 = byte001416
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.BuffSequenceSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		  = this.
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> getBlackboardBuffer = this.getBlackboardBuffer
		displayClass.getBlackboardBuffer = getBlackboardBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getSequenceInput.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> getSequenceInput = this.getSequenceInput
		displayClass.getSequenceInput = getSequenceInput
		Unity.Collections.FixedString64 inputEntity = this.inputEntity
		displayClass.getSequenceInput.m_Cache = m_Cache
		  = this.
		displayClass.inputEntity = inputEntity
		System.Byte byte0014 = this.inputEntity.bytes.offset0016.byte0014
		displayClass. = m_Cache
		System.Byte byte00142 = this.inputEntity.bytes.offset0032.byte0014
		displayClass.inputEntity.bytes.offset0016.byte0014 = byte0014
		Unity.Collections.FixedString64 inputBuffTarget = this.inputBuffTarget
		displayClass.inputEntity.bytes.offset0032.byte0014 = byte00142
		  = this.
		displayClass.inputBuffTarget = inputBuffTarget
		System.Byte byte00143 = this.inputBuffTarget.bytes.offset0016.byte0014
		displayClass. = byte00142
		System.Byte byte00144 = this.inputBuffTarget.bytes.offset0032.byte0014
		displayClass.inputBuffTarget.bytes.offset0016.byte0014 = byte00143
		Unity.Collections.FixedString64 inputOwner = this.inputOwner
		displayClass.inputBuffTarget.bytes.offset0032.byte0014 = byte00144
		  = this.
		displayClass.inputOwner = inputOwner
		System.Byte byte00145 = this.inputOwner.bytes.offset0016.byte0014
		displayClass. = byte00144
		System.Byte byte00146 = this.inputOwner.bytes.offset0032.byte0014
		displayClass.inputOwner.bytes.offset0016.byte0014 = byte00145
		Unity.Collections.FixedString64 inputPosition = this.inputPosition
		displayClass.inputOwner.bytes.offset0032.byte0014 = byte00146
		  = this.
		displayClass.inputPosition = inputPosition
		System.Byte byte00147 = this.inputPosition.bytes.offset0016.byte0014
		displayClass. = byte00146
		System.Byte byte00148 = this.inputPosition.bytes.offset0032.byte0014
		displayClass.inputPosition.bytes.offset0016.byte0014 = byte00147
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.inputPosition.bytes.offset0032.byte0014 = byte00148
		Unity.Entities.LookupCache m_Cache2 = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Collections.FixedString64 inputRotation = this.inputRotation
		displayClass.getTranslation.m_Cache = m_Cache2
		  = this.
		displayClass.inputRotation = inputRotation
		System.Byte byte00149 = this.inputRotation.bytes.offset0016.byte0014
		displayClass. = m_Cache2
		System.Byte byte001410 = this.inputRotation.bytes.offset0032.byte0014
		displayClass.inputRotation.bytes.offset0016.byte0014 = byte00149
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.inputRotation.bytes.offset0032.byte0014 = byte001410
		Unity.Entities.LookupCache m_Cache3 = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		Unity.Collections.FixedString64 inputStacks = this.inputStacks
		displayClass.getRotation.m_Cache = m_Cache3
		  = this.
		displayClass.inputStacks = inputStacks
		System.Byte byte001411 = this.inputStacks.bytes.offset0016.byte0014
		displayClass. = m_Cache3
		System.Byte byte001412 = this.inputStacks.bytes.offset0032.byte0014
		displayClass.inputStacks.bytes.offset0016.byte0014 = byte001411
		Unity.Collections.FixedString64 inputLifeTime = this.inputLifeTime
		displayClass.inputStacks.bytes.offset0032.byte0014 = byte001412
		  = this.
		displayClass.inputLifeTime = inputLifeTime
		System.Byte byte001413 = this.inputLifeTime.bytes.offset0016.byte0014
		displayClass. = byte001412
		System.Byte byte001414 = this.inputLifeTime.bytes.offset0032.byte0014
		displayClass.inputLifeTime.bytes.offset0016.byte0014 = byte001413
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> getLifeTime = this.getLifeTime
		displayClass.inputLifeTime.bytes.offset0032.byte0014 = byte001414
		Unity.Entities.LookupCache m_Cache4 = this.getLifeTime.m_Cache
		displayClass.getLifeTime = getLifeTime
		Unity.Collections.FixedString64 inputEndPosition = this.inputEndPosition
		displayClass.getLifeTime.m_Cache = m_Cache4
		  = this.
		displayClass.inputEndPosition = inputEndPosition
		System.Byte byte001415 = this.inputEndPosition.bytes.offset0016.byte0014
		displayClass. = m_Cache4
		System.Byte byte001416 = this.inputEndPosition.bytes.offset0032.byte0014
		displayClass.inputEndPosition.bytes.offset0016.byte0014 = byte001415
		displayClass.inputEndPosition.bytes.offset0032.byte0014 = byte001416
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.BuffSequence> runtime_buffSequences = runtimes.runtime_buffSequences
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.Buff buff = .For(local6) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.BuffSequenceSystem componentSystem, ProjectM.Sequencer.BuffSequenceSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant12
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInstance> componentDataFromEntity2 = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInstance>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_SequenceInstance_1 = constant14
		this._ComponentDataFromEntity_SequenceInstance_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_00001C62$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.BuffSequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


