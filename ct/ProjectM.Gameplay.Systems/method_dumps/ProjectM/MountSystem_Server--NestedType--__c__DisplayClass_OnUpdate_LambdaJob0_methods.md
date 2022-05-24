Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MountBuff& mountBuff, ProjectM.Buff& buff, ProjectM.SpellTarget& spellTarget)

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		T item3 = .Item
		  = .

		T item4 = .Item
		  = .
		  = .

		T item5 = .Item
		ulong local10 = 0
		  = .

		System.Single single = Unity.Mathematics.math.length()

		System.Boolean boolean = .HasComponent(local10) //(Entity entity)

		if (boolean != False)

		    ProjectM.Health item6 = .Item

		    if (item6 == 0)
                goto INSN_181BBBE37
            endif
		endif
        

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_181BBBE37:

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181BBBEAC
        endif

		ProjectM.FeedableInventory item7 = .Item
		ProjectM.PrefabGUID requiredItemType = item7.RequiredItemType
		System.Single feedTime = item7.FeedTime
		mountBuff.FeedTime = feedTime
		mountBuff.IsFed = item7
		mountBuff.FeedProgressTime = requiredItemType

		INSN_181BBBEAC:

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_181BBBF1E
        endif

		ProjectM.Health item8 = .Item
		ulong local26 = 0
		ProjectM.ModifiableFloat maxHealth = item8.MaxHealth
		mountBuff.Health = constant59

		[instruction error - managed method being called is null]
		mountBuff.MaxHealth = constant59

		INSN_181BBBF1E:

		System.Boolean boolean4 = .HasComponent(local26) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181BBBF79
        endif

		ProjectM.NameableInteractable item9 = .Item
		  = item9.
		  = item9.
		  = item9.
		mountBuff.Name = constant65
		mountBuff. = constant59
		mountBuff.Name.bytes.offset0016.byte0014 = maxHealth
		mountBuff.Name.bytes.offset0032.byte0014 = requiredItemType

		INSN_181BBBF79:

		if (constant66 == 0)
            goto INSN_181BBBFCC
        endif

		if (single >= )
            goto INSN_181BBC0B3
        endif

		System.Boolean boolean5 = .RemoveModification()

		System.Boolean boolean6 = .RemoveModification()
		ulong local39 = 0
		mountBuff.AllowJumpFromCliffsModId = local39

		INSN_181BBBFCC:

		if (constant65 > single)
            goto INSN_181BBC0B3
        endif
		ulong local41 = 0

		ProjectM.ModificationId modificationId = .ApplyModification()
		mountBuff.AllowJumpFromCliffsModId = modificationId

		ProjectM.ModificationId modificationId2 = .ApplyModification()
		mountBuff.MaxAngleModId = modificationId2

		.set_Item()

		INSN_181BBC0B3:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountSystem_Server/<>c__DisplayClass3_0& displayClass)
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.destroyCommandBuffer = destroyCommandBuffer
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		this.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountSystem_Server/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.destroyCommandBuffer = constant1
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.MountBuff mountBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountSystem_Server componentSystem, ProjectM.MountSystem_Server/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_0 = constant17
		this. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_FloatModificationBuffer_1 = constant21
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Mounter_2 = constant24
		this._ComponentDataFromEntity_Mounter_2.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_3 = constant28
		this._ComponentDataFromEntity_JumpFromCliffs_3.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Velocity_4 = constant32
		this._ComponentDataFromEntity_Velocity_4.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Health_5 = constant36
		this._ComponentDataFromEntity_Health_5.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FeedableInventory> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.FeedableInventory>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_FeedableInventory_6 = constant40
		this._ComponentDataFromEntity_FeedableInventory_6.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NameableInteractable> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.NameableInteractable>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_NameableInteractable_7 = constant42
		this._ComponentDataFromEntity_NameableInteractable_7.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000BCB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


