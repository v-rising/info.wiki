Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServantCoffinstation& servantCoffinStation, ProjectM.ServantCoffinEffects& servantCoffinEffects, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local6 = 0
		ProjectM.SequenceGUID spawnAnimationGuid = servantCoffinEffects.SpawnAnimationGuid

		if (constant8 != 3)

		    if (constant8 != 9)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)
                    goto INSN_181BF5AD1
                endif

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)
		            EntityCommandBufferSafe commandBuffer = this.commandBuffer

		            ProjectM.Shared.DestroyUtility.Destroy()
		        endif
                
		    else

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 == False)
                    goto INSN_181BF5AD1
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean2 = this.TryGetValue()

		        if (boolean2 == False)
                    goto INSN_181BF5AD1
                endif
		        EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    endif
            

		    INSN_181BF5AD1:

		    if (constant23 <= 1)
                goto INSN_181BF5B30
            endif

		    System.Boolean isEmpty3 = .IsEmpty

		    if (isEmpty3 != False)
                goto INSN_181BF5BAD
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_181BF5B2C
            endif
		    EntityCommandBufferSafe commandBuffer3 = this.commandBuffer
		    ulong local33 = 0

		    ProjectM.Shared.DestroyUtility.Destroy()

		    INSN_181BF5B2C:

		    INSN_181BF5B30:

		    System.Boolean isEmpty4 = .IsEmpty

		    if (isEmpty4 == False)
                goto INSN_181BF5BAD
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean4 = this.TryGetValue(isEmpty4, local33) //(TKey key, TValue& item)

		    if (boolean4 == False)
                goto INSN_181BF5BAD
            endif
		    EntityCommandBufferSafe commandBuffer4 = this.commandBuffer

		    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()

		    INSN_181BF5BAD:

		    System.Boolean isEmpty5 = .IsEmpty

		    if (constant37 == 7)
                goto INSN_181BF5C05
            endif

		    if (isEmpty5 != False)
                goto INSN_181BF5C01
            endif

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_181BF5C01
            endif
		    EntityCommandBufferSafe commandBuffer5 = this.commandBuffer
		    ulong local48 = 0

		    ProjectM.Shared.DestroyUtility.Destroy()

		    INSN_181BF5C01:
		    ulong local49 = 0

		    INSN_181BF5C05:

		    if (local49 == 0)
                goto INSN_181BF5C7D
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean6 = this.TryGetValue(local49, local48) //(TKey key, TValue& item)

		    if (boolean6 == False)
                goto INSN_181BF5C7D
            endif
		    EntityCommandBufferSafe commandBuffer6 = this.commandBuffer

		    ProjectM.SequenceState sequenceState3 = ProjectM.SequenceUtility.PlaySequence()

		    INSN_181BF5C7D:

		    .SetComponent<ProjectM.ServantCoffinEffects>(entity, local48) //(Entity e, T component)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServantCoffinstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.LookupCache m_Cache = displayClass.getSequenceInstance.m_Cache
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInstance> getSequenceInstance = displayClass.getSequenceInstance
		this.getSequenceInstance = getSequenceInstance
		this.getSequenceInstance.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServantCoffinstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.LookupCache m_Cache = this.getSequenceInstance.m_Cache
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInstance> getSequenceInstance = this.getSequenceInstance
		displayClass.getSequenceInstance = getSequenceInstance
		displayClass.getSequenceInstance.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.ServantCoffinEffects> runtime_servantCoffinEffects = runtimes.runtime_servantCoffinEffects
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ServantCoffinstation servantCoffinstation = .For(local5) //(Int32 i)

		    ProjectM.ServantCoffinEffects servantCoffinEffects = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServantCoffinstationSequenceSystem componentSystem, ProjectM.ServantCoffinstationSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantCoffinstationSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000017A1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServantCoffinstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


