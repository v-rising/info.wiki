Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.ModifyBloodDrainBuff& modifyBloodDrainBuff, ProjectM.EntityOwner& entityOwner)
		System.Int32 88 = 88

		System.Boolean boolean = this.HasComponent<ProjectM.Blood>()

		if (boolean != False)

		    ProjectM.Blood componentData = this.GetComponentData<ProjectM.Blood>()
		    System.Single quality = componentData.Quality
		    System.Single _Value = componentData.LossPerSecond._Value
		    Unity.Entities.Entity debuffEntity = componentData.DebuffEntity
		    ProjectM.SequenceGUID lowBloodSequenceGuid = componentData.LowBloodSequenceGuid

		    Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer = .GetBuffer<ProjectM.FloatModificationBuffer>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> buffer2 = .GetBuffer<ProjectM.BoolModificationBuffer>()
		    ProjectM.ModificationId modificationId = modifyBloodDrainBuff.ModificationId

		    [instruction error - managed method being called is null]

		    if (modificationId != 0)

		        if (constant29 != 0)

		            UnityEngine.Debug.LogError("Expected ModifyBloodDrainBuff.ModificationId should have been set, but it wasn't") //(Object message)
		        else

		            System.Boolean boolean2 = .RemoveModification()
		        endif
                
		        ProjectM.ModificationId modificationIdleId = modifyBloodDrainBuff.ModificationIdleId

		        [instruction error - managed method being called is null]

		        if (modificationIdleId != 0)
                    goto INSN_181B37239
                endif

		        System.Boolean boolean3 = .RemoveModification()

		        INSN_181B37239:
		        ProjectM.ModificationId ignoreIdleDrainModId = modifyBloodDrainBuff.IgnoreIdleDrainModId

		        [instruction error - managed method being called is null]

		        if (ignoreIdleDrainModId != 0)
                    goto INSN_181B37270
                endif

		        System.Boolean boolean4 = .RemoveModification()

		        INSN_181B37270:

		        this.SetComponentData<ProjectM.Blood>()
		    else
		        ProjectM.ModificationId modificationId2 = modifyBloodDrainBuff.ModificationId

		        [instruction error - managed method being called is null]

		        if (modificationId2 == 0)

		            UnityEngine.Debug.LogWarning("ModifyBloodDrainBuff.EntityOwner didn't have Blood but had modification. Not removing modifications.") //(Object message)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ModifyBloodDrainSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ModifyBloodDrainSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ModifyBloodDrainBuff modifyBloodDrainBuff = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ModifyBloodDrainSystem_Destroy componentSystem, ProjectM.ModifyBloodDrainSystem_Destroy/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ModifyBloodDrainSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B48$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ModifyBloodDrainSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


