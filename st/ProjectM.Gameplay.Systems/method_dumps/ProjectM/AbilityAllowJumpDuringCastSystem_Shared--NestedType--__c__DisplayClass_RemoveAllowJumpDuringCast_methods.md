Type: <>c__DisplayClass_RemoveAllowJumpDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	System.Void OriginalLambdaBody(ProjectM.AbilityPostCastEndedEvent& postCastEnded)
		Unity.Entities.Entity ability = postCastEnded.Ability

		System.Boolean boolean = this.HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1810C4DAB
            endif
		    Unity.Entities.Entity ability2 = postCastEnded.Ability

		    ProjectM.AllowJumpDuringCast item = this.Item
		    ProjectM.ModificationId local8 = item.AllowJumpModificationId

		    Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		    T item3 = this.Item
		    System.Int32 local12 = local8.Id
		      = .
		      = .

		    System.Boolean boolean3 = this.RemoveModification()

		    .set_Item()
		endif
        
		return

		INSN_1810C4DAB:
		System.Object[] local14 = new System.Object[4]

		if (local14 == 0)
            goto INSN_1810C4DFD
        endif

		if (local14 == 0)
            goto INSN_1810C4F4B
        endif

		INSN_1810C4DFD:
		local14[0] = local14
		  = postCastEnded.

		if (local14 == 0)
            goto INSN_1810C4E4C
        endif

		if (local14 == 0)
            goto INSN_1810C4F6B
        endif

		INSN_1810C4E4C:
		local14[1] = local14
		Unity.Entities.Entity abilityGroup = postCastEnded.AbilityGroup

		if (abilityGroup == 0)
            goto INSN_1810C4E9B
        endif

		if (abilityGroup == 0)
            goto INSN_1810C4F8B
        endif

		INSN_1810C4E9B:
		local14[2] = abilityGroup
		System.Int32 version = postCastEnded.AbilityGroup.Version

		if (version == 0)
            goto INSN_1810C4EEA
        endif

		if (version == 0)
            goto INSN_1810C4FAB
        endif

		INSN_1810C4EEA:
		local14[3] = version

		System.String string = System.String.Format("AllowJumpDuringCast Owner: {0}:{1} does not have JumpFromCliffs. Entity: {2}:{3}", local14) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_1810C4F4B:

		INSN_1810C4F6B:

		INSN_1810C4F8B:

		INSN_1810C4FAB:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	System.Void WriteToDisplayClass(ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityPostCastEndedEvent abilityPostCastEndedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityAllowJumpDuringCastSystem_Shared componentSystem, ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityAllowJumpDuringCastSystem_Shared componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AllowJumpDuringCast> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AllowJumpDuringCast>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AllowJumpDuringCast_0 = constant13
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_1 = constant16
		this._ComponentDataFromEntity_JumpFromCliffs_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_2 = constant18
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast/ProjectM.RunWithoutJobSystem_0000011A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast <>c__DisplayClass_RemoveAllowJumpDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast>()
		return


