Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(ProjectM.Network.BanEvent& banEvent)

		if (banEvent.Unban == False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    .Add()

		    .Add()
		    return
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE

		.Remove()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeList`1<System.UInt64> usersToKick = displayClass.usersToKick
		this.usersToKick = usersToKick
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeList`1<System.UInt64> usersToKick = this.usersToKick
		displayClass.usersToKick = usersToKick
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.BanEvent banEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(banEvent) //(BanEvent& banEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.KickBanSystem_Server componentSystem, ProjectM.KickBanSystem_Server/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KickBanSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.KickBanSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


