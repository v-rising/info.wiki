Type: <>c__DisplayClass_IsInSafeSpace_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation, ProjectM.Team& localCharacterTeam, ProjectM.CanFly& canFly)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean == False)
		      = translation.
		    ulong local7 = 0

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.getTilePosition
		      = this.
		      = this.
		      = this.
		      = this.

		    System.Boolean boolean2 = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		    if (boolean2 != False)
		        Unity.Entities.EntityManager entityManager = this.entityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(entityManager, local7, local4) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean3 != False)
		              = localCharacterTeam.

		            System.Boolean isAllies = .IsAllies(local7, local4) //(Team team, Team targetTeam)
		            this.isInSafeSpace = isAllies
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.SerializeAndSendUserInputSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		  = displayClass.
		this.entityManager = entityManager
		System.Boolean isInSafeSpace = displayClass.isInSafeSpace
		this.spatialLookupParams = constant1
		this.isInSafeSpace = isInSafeSpace
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getCastleFloor.m_Cache
		this. = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = displayClass.getCastleFloor
		this.getCastleFloor = getCastleFloor
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = displayClass.getTilePosition
		this.getCastleFloor.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getTilePosition.m_Cache
		this.getTilePosition = getTilePosition
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = displayClass.getTileData
		this.getTilePosition.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getTileData.m_Cache
		this.getTileData = getTileData
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.getTileData.m_Cache = m_Cache3
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker = teamChecker
		this.teamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.SerializeAndSendUserInputSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.EntityManager entityManager = this.entityManager
		  = this.
		displayClass.entityManager = entityManager
		System.Boolean isInSafeSpace = this.isInSafeSpace
		displayClass.spatialLookupParams = constant1
		displayClass.isInSafeSpace = isInSafeSpace
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getCastleFloor.m_Cache
		displayClass. = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = this.getCastleFloor
		displayClass.getCastleFloor = getCastleFloor
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.getTilePosition
		displayClass.getCastleFloor.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getTilePosition.m_Cache
		displayClass.getTilePosition = getTilePosition
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = this.getTileData
		displayClass.getTilePosition.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getTileData.m_Cache
		displayClass.getTileData = getTileData
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.getTileData.m_Cache = m_Cache3
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.teamChecker = teamChecker
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    ProjectM.CanFly canFly = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.SerializeAndSendUserInputSystem componentSystem, ProjectM.Network.SerializeAndSendUserInputSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SerializeAndSendUserInputSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002B43$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0 <>c__DisplayClass_IsInSafeSpace_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0>()
		return


