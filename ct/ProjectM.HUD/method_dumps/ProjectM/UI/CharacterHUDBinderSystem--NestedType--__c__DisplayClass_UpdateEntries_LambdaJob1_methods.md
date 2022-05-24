Type: <>c__DisplayClass_UpdateEntries_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.UI.CharacterHUDEntry/Data& entryData, ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance& hudInstance)

		if (hudInstance.Free != False)
		    ulong local3 = 0

		    if (this.s_RunWithoutJobSystemDelegateFieldBurst > local3)
		        System.Int32 2 = 2

		        if (constant7 == 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            if (constant7 == 0)
		                //UNKNOWN CLASS OFFSET READ HERE

		                if ( == constant13)
                            goto INSN_181A0BC88
                        endif
		            endif
                    
		            local3 += 1
		            local3 += 1

		            INSN_181A0BC88:
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            if (local3 != this.s_RunWithoutJobSystemDelegateFieldBurst)
                        goto INSN_181A0BCB0
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 
		            entryData.Name.bytes.offset0032.byte0014 = 

		            if (local3 != this.s_RunWithoutJobSystemDelegateFieldBurst)
                        goto INSN_181A0BD10
                    endif
		            entryData.Name.bytes.offset0032.byte0014 = 0
		            hudInstance.Used = True
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0& displayClass)
		Unity.Collections.NativeArray`1<System.Boolean> entriesUsed = displayClass.entriesUsed
		this.entriesUsed = entriesUsed
		this.newEntries = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0& displayClass)
		displayClass.entriesUsed = constant1
		Unity.Collections.NativeList`1<ProjectM.UI.CharacterHUDEntry/Data> newEntries = this.newEntries
		displayClass.newEntries = newEntries
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UI.CharacterHUDEntry/Data data = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance hUDCacheInstance = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHUDBinderSystem componentSystem, ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHUDBinderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1/ProjectM.UI.RunWithoutJobSystem_000003B0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1 <>c__DisplayClass_UpdateEntries_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1>()
		return


