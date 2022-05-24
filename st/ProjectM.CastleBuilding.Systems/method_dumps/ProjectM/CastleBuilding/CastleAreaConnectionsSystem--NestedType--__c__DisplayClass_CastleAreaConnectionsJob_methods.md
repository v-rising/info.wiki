Type: <>c__DisplayClass_CastleAreaConnectionsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity tileModelEntity, ProjectM.CastleBuilding.CastleAreaConnection& castleAreaConnection, ProjectM.Team& team, ProjectM.TilePosition& tilePosition, ProjectM.TileBounds& tileBounds, Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer>& teamModifications)
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		System.Boolean local10 = castleAreaConnection.IsValid()

		if (local10 == False)
		    ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData local11 = this.mergedCastleAreasJobData



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleAreaConnectionsSystem/<>c__DisplayClass6_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleAreaConnectionsSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> local2 = this.spatialCastleAreaLookupParams.BoundsType
		displayClass.commandBuffer = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Team> runtime_team = runtimes.runtime_team
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TileBounds> runtime_tileBounds = runtimes.runtime_tileBounds
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleAreaConnection castleAreaConnection = .For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    ProjectM.TilePosition tilePosition = .For(local5) //(Int32 i)

		    ProjectM.TileBounds tileBounds = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleAreaConnectionsSystem componentSystem, ProjectM.CastleBuilding.CastleAreaConnectionsSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleAreaConnectionsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.VerifyCastleAreaConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.VerifyCastleAreaConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_VerifyCastleAreaConnection_0 = constant13
		this._ComponentDataFromEntity_VerifyCastleAreaConnection_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant15
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob <>c__DisplayClass_CastleAreaConnectionsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob>()
		return


