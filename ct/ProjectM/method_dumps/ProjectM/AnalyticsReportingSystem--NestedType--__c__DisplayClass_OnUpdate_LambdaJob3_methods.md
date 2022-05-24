Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(ProjectM.Network.UserKillServerEvent& evt)
		ulong local2 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.Network.NetworkId killer = evt.Killer

		    System.Boolean boolean2 = this.TryGetValue(killer, local2) //(TKey key, TValue& item)

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent(local2) //(Entity entity)

		            if (boolean3 != False)
		                ProjectM.AnalyticsReportingSystem <>4__this = this.<>4__this

		                Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		                ProjectM.PrefabGUID item = .Item
		                System.Int32 local14 = item.GuidHash

		                ProjectM.StunAnalytics.SendPlayerKilledVBloodEvent()
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ReadFromDisplayClass(ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		Unity.Entities.Entity localCharacterEntity = displayClass.localCharacterEntity
		ProjectM.AnalyticsReportingSystem <>4__this = displayClass.<>4__this
		this.networkIdToEntityMap = networkIdToEntityMap
		this.localCharacterEntity = localCharacterEntity
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void WriteToDisplayClass(ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.Entity localCharacterEntity = this.localCharacterEntity
		displayClass.localCharacterEntity = localCharacterEntity
		displayClass.networkIdToEntityMap = constant1
		ProjectM.AnalyticsReportingSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.UserKillServerEvent userKillServerEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(userKillServerEvent) //(UserKillServerEvent& evt)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.AnalyticsReportingSystem componentSystem, ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnalyticsReportingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VBloodUnit> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.VBloodUnit>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_VBloodUnit_0 = constant13
		this._ComponentDataFromEntity_VBloodUnit_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant15
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


