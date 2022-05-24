Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.EntitySequence>& entitySequences)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.EntitySequence item = .Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    Stunlock.Sequencer.SequenceInput item3 = .Item

		    Stunlock.Sequencer.SequenceInputBlob value = .Value

		    ..ctor()

		    System.Boolean boolean = ProjectM.Sequencer.EntitySequenceSystem.TryGetIndex()

		    if (boolean != False)

		        local4.WriteRegister<Unity.Entities.Entity>()
		    endif
            

		    System.Boolean boolean2 = ProjectM.Sequencer.EntitySequenceSystem.TryGetIndex()

		    if (boolean2 == False)
                goto INSN_18475AD22
            endif

		    local4.WriteRegister<Unity.Entities.Entity>()

		    INSN_18475AD22:

		    System.Boolean boolean3 = ProjectM.Sequencer.EntitySequenceSystem.TryGetIndex()

		    if (boolean3 == False)
                goto INSN_18475AD9B
            endif

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_18475AD9B
            endif

		    ProjectM.EntityOwner item4 = .Item
		    Unity.Entities.Entity local24 = item.SequenceEntity

		    local4.WriteRegister<Unity.Entities.Entity>()

		    INSN_18475AD9B:

		    System.Boolean boolean5 = ProjectM.Sequencer.EntitySequenceSystem.TryGetIndex()

		    if (boolean5 == False)
                goto INSN_18475AEB4
            endif

		    System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		    if (boolean6 != False)
                goto INSN_18475AE5F
            endif

		    System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_18475AEB4
            endif

		    T item5 = .Item
		      = .
		      = .
		      = .

		    Unity.Mathematics.float3 position = .Position

		    INSN_18475AE5F:

		    T item6 = .Item
		      = .
		    Unity.Entities.Entity local36 = item.SequenceEntity

		    local4.WriteRegister<Unity.Mathematics.float3>()

		    INSN_18475AEB4:

		    System.Boolean boolean8 = ProjectM.Sequencer.EntitySequenceSystem.TryGetIndex()

		    if (boolean8 == False)
                goto INSN_18475AFB0
            endif

		    System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		    if (boolean9 != False)
                goto INSN_18475AF61
            endif

		    System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		    if (boolean10 == False)
                goto INSN_18475AFB0
            endif

		    T item7 = .Item
		      = .
		      = .
		      = .

		    Unity.Mathematics.quaternion rotation = .Rotation

		    INSN_18475AF61:

		    T item8 = .Item
		    Unity.Entities.Entity local47 = item.SequenceEntity

		    local4.WriteRegister<Unity.Mathematics.quaternion>()

		    INSN_18475AFB0:
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.EntitySequenceSystem/<>c__DisplayClass6_0& displayClass)
		  = displayClass.
		this.getBlackboardBuffer = constant1
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getSequenceInput.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> getSequenceInput = displayClass.getSequenceInput
		this.getSequenceInput = getSequenceInput
		Unity.Collections.FixedString64 inputBuffTarget = displayClass.inputBuffTarget
		this.getSequenceInput.m_Cache = m_Cache
		  = displayClass.
		this.inputBuffTarget = inputBuffTarget
		System.Byte byte0014 = displayClass.inputBuffTarget.bytes.offset0016.byte0014
		this. = m_Cache
		System.Byte byte00142 = displayClass.inputBuffTarget.bytes.offset0032.byte0014
		this.inputBuffTarget.bytes.offset0016.byte0014 = byte0014
		Unity.Collections.FixedString64 inputEntity = displayClass.inputEntity
		this.inputBuffTarget.bytes.offset0032.byte0014 = byte00142
		  = displayClass.
		this.inputEntity = inputEntity
		System.Byte byte00143 = displayClass.inputEntity.bytes.offset0016.byte0014
		this. = byte00142
		System.Byte byte00144 = displayClass.inputEntity.bytes.offset0032.byte0014
		this.inputEntity.bytes.offset0016.byte0014 = byte00143
		Unity.Collections.FixedString64 inputOwner = displayClass.inputOwner
		this.inputEntity.bytes.offset0032.byte0014 = byte00144
		  = displayClass.
		this.inputOwner = inputOwner
		System.Byte byte00145 = displayClass.inputOwner.bytes.offset0016.byte0014
		this. = byte00144
		System.Byte byte00146 = displayClass.inputOwner.bytes.offset0032.byte0014
		this.inputOwner.bytes.offset0016.byte0014 = byte00145
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this.inputOwner.bytes.offset0032.byte0014 = byte00146
		Unity.Entities.LookupCache m_Cache2 = displayClass.getEntityOwner.m_Cache
		this.getEntityOwner = getEntityOwner
		Unity.Collections.FixedString64 inputPosition = displayClass.inputPosition
		this.getEntityOwner.m_Cache = m_Cache2
		  = displayClass.
		this.inputPosition = inputPosition
		System.Byte byte00147 = displayClass.inputPosition.bytes.offset0016.byte0014
		this. = m_Cache2
		System.Byte byte00148 = displayClass.inputPosition.bytes.offset0032.byte0014
		this.inputPosition.bytes.offset0016.byte0014 = byte00147
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.inputPosition.bytes.offset0032.byte0014 = byte00148
		Unity.Entities.LookupCache m_Cache3 = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> getLocalToWorld = displayClass.getLocalToWorld
		this.getTranslation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getLocalToWorld.m_Cache
		this.getLocalToWorld = getLocalToWorld
		Unity.Collections.FixedString64 inputRotation = displayClass.inputRotation
		this.getLocalToWorld.m_Cache = m_Cache4
		  = displayClass.
		this.inputRotation = inputRotation
		System.Byte byte00149 = displayClass.inputRotation.bytes.offset0016.byte0014
		this. = m_Cache4
		System.Byte byte001410 = displayClass.inputRotation.bytes.offset0032.byte0014
		this.inputRotation.bytes.offset0016.byte0014 = byte00149
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this.inputRotation.bytes.offset0032.byte0014 = byte001410
		Unity.Entities.LookupCache m_Cache5 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		this.getRotation.m_Cache = m_Cache5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.EntitySequenceSystem/<>c__DisplayClass6_0& displayClass)
		  = this.
		displayClass.getBlackboardBuffer = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getSequenceInput.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> getSequenceInput = this.getSequenceInput
		displayClass.getSequenceInput = getSequenceInput
		Unity.Collections.FixedString64 inputBuffTarget = this.inputBuffTarget
		displayClass.getSequenceInput.m_Cache = m_Cache
		  = this.
		displayClass.inputBuffTarget = inputBuffTarget
		System.Byte byte0014 = this.inputBuffTarget.bytes.offset0016.byte0014
		displayClass. = m_Cache
		System.Byte byte00142 = this.inputBuffTarget.bytes.offset0032.byte0014
		displayClass.inputBuffTarget.bytes.offset0016.byte0014 = byte0014
		Unity.Collections.FixedString64 inputEntity = this.inputEntity
		displayClass.inputBuffTarget.bytes.offset0032.byte0014 = byte00142
		  = this.
		displayClass.inputEntity = inputEntity
		System.Byte byte00143 = this.inputEntity.bytes.offset0016.byte0014
		displayClass. = byte00142
		System.Byte byte00144 = this.inputEntity.bytes.offset0032.byte0014
		displayClass.inputEntity.bytes.offset0016.byte0014 = byte00143
		Unity.Collections.FixedString64 inputOwner = this.inputOwner
		displayClass.inputEntity.bytes.offset0032.byte0014 = byte00144
		  = this.
		displayClass.inputOwner = inputOwner
		System.Byte byte00145 = this.inputOwner.bytes.offset0016.byte0014
		displayClass. = byte00144
		System.Byte byte00146 = this.inputOwner.bytes.offset0032.byte0014
		displayClass.inputOwner.bytes.offset0016.byte0014 = byte00145
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass.inputOwner.bytes.offset0032.byte0014 = byte00146
		Unity.Entities.LookupCache m_Cache2 = this.getEntityOwner.m_Cache
		displayClass.getEntityOwner = getEntityOwner
		Unity.Collections.FixedString64 inputPosition = this.inputPosition
		displayClass.getEntityOwner.m_Cache = m_Cache2
		  = this.
		displayClass.inputPosition = inputPosition
		System.Byte byte00147 = this.inputPosition.bytes.offset0016.byte0014
		displayClass. = m_Cache2
		System.Byte byte00148 = this.inputPosition.bytes.offset0032.byte0014
		displayClass.inputPosition.bytes.offset0016.byte0014 = byte00147
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.inputPosition.bytes.offset0032.byte0014 = byte00148
		Unity.Entities.LookupCache m_Cache3 = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> getLocalToWorld = this.getLocalToWorld
		displayClass.getTranslation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getLocalToWorld.m_Cache
		displayClass.getLocalToWorld = getLocalToWorld
		Unity.Collections.FixedString64 inputRotation = this.inputRotation
		displayClass.getLocalToWorld.m_Cache = m_Cache4
		  = this.
		displayClass.inputRotation = inputRotation
		System.Byte byte00149 = this.inputRotation.bytes.offset0016.byte0014
		displayClass. = m_Cache4
		System.Byte byte001410 = this.inputRotation.bytes.offset0032.byte0014
		displayClass.inputRotation.bytes.offset0016.byte0014 = byte00149
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.inputRotation.bytes.offset0032.byte0014 = byte001410
		Unity.Entities.LookupCache m_Cache5 = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		displayClass.getRotation.m_Cache = m_Cache5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.EntitySequenceSystem componentSystem, ProjectM.Sequencer.EntitySequenceSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EntitySequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_00001C94$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


