Type: <>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability
		ulong local3 = 0

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    ProjectM.ChangeKnockbackResistanceDuringCast item = .Item

		    T item2 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		    ulong local10 = 0
		    Unity.Entities.Entity ability3 = castStartedEvent.Ability
		    ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		    Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences

		    ProjectM.ModificationId modificationId = .ApplyModification()

		    .set_Item()
		    Unity.Entities.Entity ability4 = castStartedEvent.Ability

		    .set_Item(ability4, item) //(Entity entity, T value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	System.Void ReadFromDisplayClass(ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getKnockbackResistanceModification = displayClass.getKnockbackResistanceModification
		  = displayClass.
		this.getKnockbackResistanceModification = getKnockbackResistanceModification
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		this.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	System.Void WriteToDisplayClass(ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getKnockbackResistanceModification = constant1
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.ChangeKnockbackResistanceDuringCast_Shared componentSystem, ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChangeKnockbackResistanceDuringCast_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChangeKnockbackResistanceDuringCast> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ChangeKnockbackResistanceDuringCast>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ChangeKnockbackResistanceDuringCast_0 = constant11
		this._ComponentDataFromEntity_ChangeKnockbackResistanceDuringCast_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buffable> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Buffable>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Buffable_1 = constant13
		this._ComponentDataFromEntity_Buffable_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast/ProjectM.RunWithoutJobSystem_00000298$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast <>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast>()
		return


