Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.BuffSequence>& buffSequences, ProjectM.Buff& buff)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .

		        T item2 = .Item

		        System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		        if (boolean3 != False)

		            ProjectM.EntityOwner item3 = .Item
		        endif
                

		        System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_181B63794
                endif

		        T item4 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean5 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean5 != False)
                    goto INSN_181B63758
                endif

		        INSN_181B63758:

		        System.Single single = Unity.Mathematics.math.length()
		        ulong local18 = 0
		        System.Int64 local19 = 1

		        if (single > local18)
                    goto INSN_181B6378B
                endif

		        INSN_181B6378B:
		        System.Boolean local20 = local19 != 0

		        INSN_181B63794:

		        System.Int32 length = buffSequences.Length
		        ulong local22 = 0

		        ProjectM.BuffSequence item5 = buffSequences.Item

		        System.Boolean boolean6 = this.CheckConditionGroup()

		        if (boolean6 == False)
                    goto INSN_181B63C8B
                endif
		        ulong local25 = 0

		        [instruction error - managed method being called is null]

		        System.Boolean boolean7 = .TryGetValue(local25, local5) //(TKey key, TValue& item)

		        if (boolean7 == False)
                    goto INSN_181B63C79
                endif
		        EntityCommandBufferSafe commandBuffer = this.commandBuffer

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		        System.Boolean boolean8 = .HasComponent(local5) //(Entity entity)

		        if (boolean8 == False)
                    goto INSN_181B63C39
                endif

		        Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		        System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		        if (boolean9 == False)
                    goto INSN_181B63A25
                endif

		        ProjectM.LifeTime item7 = .Item

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014

		        Stunlock.Sequencer.SocketDefaultValue socketDefaultValue = Stunlock.Sequencer.SocketDefaultValue.op_Implicit(byte0014) //(Single a)

		        ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue()

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		        System.Byte byte00142 = fixedString642.bytes.offset0016.byte0014

		        Stunlock.Sequencer.SocketDefaultValue socketDefaultValue2 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit(byte00142) //(Single a)
		        ulong local54 = 0

		        ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue()

		        INSN_181B63A25:
		        ulong local58 = 0

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.
		        System.Byte byte00143 = fixedString643.bytes.offset0032.byte0014

		        Stunlock.Sequencer.SocketDefaultValue socketDefaultValue3 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()

		        ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue()

		        Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString644.

		        [instruction error - managed method being called is null]

		        ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue()

		        System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		        if (boolean10 == False)
                    goto INSN_181B63C39
                endif

		        Unity.Entities.DynamicBuffer`1<T> item8 = .Item

		        T item9 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString645.
		        System.Byte byte00144 = fixedString645.bytes.offset0016.byte0014

		        Stunlock.Sequencer.SocketDefaultValue socketDefaultValue4 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit(byte00144) //(Single a)

		        ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue()

		        INSN_181B63C39:

		        .AppendToBuffer<ProjectM.Sequencer.BuffSequenceSpawned>()

		        INSN_181B63C79:

		        local58.RemoveAtSwapBack(length) //(Int32 index)

		        INSN_181B63C8B:
		        return
		    endif
            

		    System.Boolean boolean11 = .HasComponent(entity) //(Entity entity)

		    if (boolean11 == False)
                goto INSN_181B63D10
            endif

		    ProjectM.PrefabGUID item10 = .Item
		    System.Int32 local98 = item10.GuidHash

		    INSN_181B63D10:

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		System.Boolean boolean12 = .HasComponent(entity) //(Entity entity)

		if (boolean12 == False)
            goto INSN_181B63DE0
        endif

		ProjectM.PrefabGUID item11 = .Item
		System.Int32 local103 = item11.GuidHash

		INSN_181B63DE0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.BuffSequenceSystem_Spawn/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		  = displayClass.
		this.prefabMap = prefabMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.DefaultBlackboardValueElement> getDefaultValues = displayClass.getDefaultValues
		this.getDefaultValues = getDefaultValues
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.HitColliderCast> getHitColliderCasts = displayClass.getHitColliderCasts
		this.getHitColliderCasts = getHitColliderCasts
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.BuffSequenceSystem_Spawn/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		  = this.
		displayClass.prefabMap = prefabMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.DefaultBlackboardValueElement> getDefaultValues = this.getDefaultValues
		displayClass.getDefaultValues = getDefaultValues
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.HitColliderCast> getHitColliderCasts = this.getHitColliderCasts
		displayClass.getHitColliderCasts = getHitColliderCasts
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Buff buff = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.BuffSequenceSystem_Spawn componentSystem, ProjectM.Sequencer.BuffSequenceSystem_Spawn/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffSequenceSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant17
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant21
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant25
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_EntityOwner_3 = constant29
		this._ComponentDataFromEntity_EntityOwner_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Movement_4 = constant33
		this._ComponentDataFromEntity_Movement_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_LifeTime_5 = constant35
		this._ComponentDataFromEntity_LifeTime_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_00001C41$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


