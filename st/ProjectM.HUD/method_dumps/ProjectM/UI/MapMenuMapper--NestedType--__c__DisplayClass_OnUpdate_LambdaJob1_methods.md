Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.SpawnLocationSelector& spawnLocationSelector, ProjectM.Network.NetworkId& networkId)

		if (constant1 == 0)
		endif
        

		if (constant5 != 0)
            goto INSN_180806A22
        endif
		throw new System.NullReferenceException()

		if (local3 != 0)
            goto INSN_180806A22
        endif
		throw new System.NullReferenceException()

		INSN_180806A22:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 displayClass)
		ProjectM.UI.MapMenuMapper <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 displayClass)
		displayClass.<>4__this = constant1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpawnLocationSelector spawnLocationSelector = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(spawnLocationSelector, networkId) //(SpawnLocationSelector& spawnLocationSelector, NetworkId& networkId)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.MapMenuMapper componentSystem, ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass46_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


