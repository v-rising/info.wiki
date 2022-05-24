Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.BannedEvent_Reponse& response)

		.<OnUpdate>b__5_0(response) //(BannedEvent_Reponse& response)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.BannedEvent_Reponse bannedEvent_Reponse = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(bannedEvent_Reponse) //(BannedEvent_Reponse& response)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.KickBanSystem_Client componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(KickBanSystem_Client componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.KickBanSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


