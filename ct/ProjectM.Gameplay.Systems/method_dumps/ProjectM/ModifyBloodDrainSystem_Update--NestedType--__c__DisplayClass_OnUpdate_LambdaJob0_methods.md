Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ModifyBloodDrainBuff& modifyBloodDrainBuff, ProjectM.EntityOwner& entityOwner)

		if (modifyBloodDrainBuff.AffectIdleBloodValue != False)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean2 == False)

		            T item2 = .Item
		              = .

		            Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		            ulong local11 = 0

		            if (boolean2 != False)
                        goto INSN_181B3A294
                    endif

		            if (boolean2 != False)
                        goto INSN_181B3A294
                    endif

		            if (boolean2 != False)
                        goto INSN_181B3A294
                    endif

		            [instruction error - managed method being called is null]

		            if (item3 != 0)
		                System.Int32 modificationIdlePriority = modifyBloodDrainBuff.ModificationIdlePriority
		                  = this.

		                ProjectM.ModificationId modificationId = modificationIdlePriority.ApplyModification()
		                modifyBloodDrainBuff.ModificationIdleId = modificationId

		                .set_Item()
		            endif
                    
		        endif
                
		    endif
            
		    return

		    INSN_181B3A294:

		    [instruction error - managed method being called is null]

		    if ( != 0)
                goto INSN_181B3A26C
            endif

		    System.Boolean boolean3 = .RemoveModification()
		    ulong local26 = 0
		    modifyBloodDrainBuff.ModificationIdleId = local26

		    .set_Item()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ModifyBloodDrainSystem_Update/<>c__DisplayClass2_0& displayClass)
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		this. = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ModifyBloodDrainSystem_Update/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.modificationStruct = constant1
		displayClass.modificationStruct.ModificationReferences = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ModifyBloodDrainBuff modifyBloodDrainBuff = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ModifyBloodDrainSystem_Update componentSystem, ProjectM.ModifyBloodDrainSystem_Update/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ModifyBloodDrainSystem_Update componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Blood> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Blood>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Blood_0 = constant13
		this._ComponentDataFromEntity_Blood_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Velocity_1 = constant16
		this._ComponentDataFromEntity_Velocity_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_FloatModificationBuffer_2 = constant18
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B58$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ModifyBloodDrainSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


