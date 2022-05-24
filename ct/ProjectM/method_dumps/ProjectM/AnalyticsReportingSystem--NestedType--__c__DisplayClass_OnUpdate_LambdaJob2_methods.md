Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(ProjectM.Network.UserDownedServerEvent& evt)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
                goto INSN_181B68F34
            endif

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 != False)
		        ProjectM.AnalyticsReportingSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        [instruction error - managed method being called is null]

		        ProjectM.StunAnalytics.SendPlayerKilledPlayerEvent()
		    endif
            
		    return

		    INSN_181B68F34:
		    ProjectM.AnalyticsReportingSystem <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local18 = item.GuidHash

		    ProjectM.StunAnalytics.SendVBloodKilledPlayerEvent()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		ProjectM.AnalyticsReportingSystem <>4__this = displayClass.<>4__this
		this.networkIdToEntityMap = networkIdToEntityMap
		this.<>4__this = <>4__this
		Unity.Entities.Entity localCharacterEntity = displayClass.localCharacterEntity
		this.localCharacterEntity = localCharacterEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.AnalyticsReportingSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Entities.Entity localCharacterEntity = this.localCharacterEntity
		displayClass.localCharacterEntity = localCharacterEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.UserDownedServerEvent userDownedServerEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(userDownedServerEvent) //(UserDownedServerEvent& evt)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.AnalyticsReportingSystem componentSystem, ProjectM.AnalyticsReportingSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnalyticsReportingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VBloodUnit> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.VBloodUnit>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_VBloodUnit_0 = constant14
		this._ComponentDataFromEntity_VBloodUnit_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant18
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_2 = constant20
		this._ComponentDataFromEntity_PlayerCharacter_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AnalyticsReportingSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


