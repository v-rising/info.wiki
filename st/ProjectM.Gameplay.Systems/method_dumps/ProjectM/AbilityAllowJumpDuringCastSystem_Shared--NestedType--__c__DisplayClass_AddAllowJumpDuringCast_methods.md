Type: <>c__DisplayClass_AddAllowJumpDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    ProjectM.AllowJumpDuringCast item = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1810C46C9
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    T item3 = .Item
		    Unity.Entities.Entity abilityGroup = castStartedEvent.AbilityGroup
		    ulong local11 = 0
		      = .
		      = this.
		      = .

		    ProjectM.ModificationId modificationId = local11.ApplyModification()
		    Unity.Entities.Entity ability3 = castStartedEvent.Ability
		    System.Int32 local17 = modificationId.Id

		    .set_Item(ability3, local17) //(Entity entity, T value)

		    .set_Item()
		endif
        
		return

		INSN_1810C46C9:
		System.Object[] local18 = new System.Object[4]

		if (local18 == 0)
            goto INSN_1810C471B
        endif

		if (local18 == 0)
            goto INSN_1810C4869
        endif

		INSN_1810C471B:
		local18[0] = local18
		  = castStartedEvent.

		if (local18 == 0)
            goto INSN_1810C476A
        endif

		if (local18 == 0)
            goto INSN_1810C4889
        endif

		INSN_1810C476A:
		local18[1] = local18
		Unity.Entities.Entity abilityGroup2 = castStartedEvent.AbilityGroup

		if (abilityGroup2 == 0)
            goto INSN_1810C47B9
        endif

		if (abilityGroup2 == 0)
            goto INSN_1810C48A9
        endif

		INSN_1810C47B9:
		local18[2] = abilityGroup2
		System.Int32 version = castStartedEvent.AbilityGroup.Version

		if (version == 0)
            goto INSN_1810C4808
        endif

		if (version == 0)
            goto INSN_1810C48C9
        endif

		INSN_1810C4808:
		local18[3] = version

		System.String string = System.String.Format("AllowJumpDuringCast Owner: {0}:{1} does not have JumpFromCliffs. Entity: {2}:{3}", local18) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_1810C4869:

		INSN_1810C4889:

		INSN_1810C48A9:

		INSN_1810C48C9:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0& displayClass)
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		this. = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	System.Void WriteToDisplayClass(ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.modificationStruct = constant1
		displayClass.modificationStruct.ModificationReferences = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityAllowJumpDuringCastSystem_Shared componentSystem, ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityAllowJumpDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AllowJumpDuringCast> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AllowJumpDuringCast>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AllowJumpDuringCast_0 = constant12
		this._ComponentDataFromEntity_AllowJumpDuringCast_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_1 = constant15
		this._ComponentDataFromEntity_JumpFromCliffs_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_2 = constant17
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast/ProjectM.RunWithoutJobSystem_00000111$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast <>c__DisplayClass_AddAllowJumpDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast>()
		return


