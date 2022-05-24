Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ModifyBloodDrainBuff& modifyBloodDrainBuff, ProjectM.EntityOwner& entityOwner)
		System.Int32 88 = 88

		if (constant10 != 0)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		        System.Int32 modificationPriority = modifyBloodDrainBuff.ModificationPriority
		          = this.

		        ProjectM.ModificationId modificationId = modificationPriority.ApplyModification()
		        modifyBloodDrainBuff.ModificationId = modificationId

		        if (modifyBloodDrainBuff.IgnoreIdleDrainWhileActive != False)
		              = this.

		            ProjectM.ModificationId modificationId2 = modificationPriority.ApplyModification()
		            modifyBloodDrainBuff.IgnoreIdleDrainModId = modificationId2
		        endif
                

		        .set_Item()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ModifyBloodDrainSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		this. = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ModifyBloodDrainSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.modificationStruct = constant1
		displayClass.modificationStruct.ModificationReferences = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ModifyBloodDrainSystem_Spawn componentSystem, ProjectM.ModifyBloodDrainSystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ModifyBloodDrainSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Blood> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Blood>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Blood_0 = constant12
		this._ComponentDataFromEntity_Blood_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_FloatModificationBuffer_1 = constant15
		this. = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_BoolModificationBuffer_2 = constant17
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B39$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ModifyBloodDrainSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


