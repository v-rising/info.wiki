Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Network.AchievementClaimedServerEvent& achievementClaimedServerEvent)

		ProjectM.StunAnalytics.SendAchievementEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.AchievementClaimedServerEvent achievementClaimedServerEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(achievementClaimedServerEvent) //(AchievementClaimedServerEvent& achievementClaimedServerEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.AnalyticsReportingSystem componentSystem, ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnalyticsReportingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


