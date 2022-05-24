Type: <>c__DisplayClass_UpdateEntries_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.UI.CharacterHUDEntry/Data& entryData, ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance& hudInstance)
		ulong local3 = 0

		System.Int32 local4 = this.Length

		if (local4 > 0)
		    System.Int32 2 = 2

		    T local5 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (local4 == 0)
		        ulong local6 = 0

		        [instruction error - managed method being called is null]

		        if (constant12 == 0)
                    goto INSN_1805A07C4
                endif
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if (constant12 != 0)
                    goto INSN_1805A0760
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == constant19)
                    goto INSN_1805A0804
                endif

		        INSN_1805A07C4:
		        local3 += 1

		        System.Int32 local7 = this.Length
		    endif
            
		    hudInstance.Used = False
		    return

		    INSN_1805A0804:
		    Unity.Collections.NativeArray`1<System.Boolean> local8 = this.entriesUsed



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0& displayClass)
		this.newEntries = constant1
		Unity.Collections.NativeArray`1<System.Boolean> entriesUsed = displayClass.entriesUsed
		this.entriesUsed = entriesUsed
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0& displayClass)
		displayClass.newEntries = constant1
		Unity.Collections.NativeArray`1<System.Boolean> entriesUsed = this.entriesUsed
		displayClass.entriesUsed = entriesUsed
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UI.CharacterHUDEntry/Data data = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance hUDCacheInstance = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHUDBinderSystem componentSystem, ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHUDBinderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_000003A7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0 <>c__DisplayClass_UpdateEntries_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0>()
		return


