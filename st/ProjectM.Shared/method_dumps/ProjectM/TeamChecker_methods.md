Type: TeamChecker


	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	static ProjectM.TeamChecker Create(Unity.Entities.ComponentSystemBase systemBase, Unity.Entities.World world, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local3 = 0

		Unity.Entities.World world = world.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NeutralTeam> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.NeutralTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UnitTeam>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ClanTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserTeam> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.UserTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Faction> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Faction>()

		Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies> bufferFromEntity = .GetBufferFromEntity<ProjectM.TeamAllies>()
		  = bufferFromEntity.
		systemBase. = constant32
		systemBase. = constant33
		systemBase. = constant32
		systemBase. = constant33
		systemBase. = constant32
		systemBase. = constant33
		systemBase. = constant32
		systemBase. = constant33

		if (world == 0)
		    return systemBase
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	static ProjectM.TeamChecker Create(Unity.Entities.ComponentSystemBase systemBase, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local2 = 0

		Unity.Entities.World world = cachedTeamsChecked.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NeutralTeam> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.NeutralTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UnitTeam>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ClanTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserTeam> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.UserTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Faction> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Faction>()

		Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies> bufferFromEntity = .GetBufferFromEntity<ProjectM.TeamAllies>()
		  = bufferFromEntity.
		systemBase. = constant32
		systemBase. = constant33
		systemBase. = constant32
		systemBase. = constant33
		systemBase. = constant32
		systemBase. = constant33
		systemBase. = constant32
		systemBase. = constant33

		if (cachedTeamsChecked == 0)
		    return systemBase
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	static ProjectM.TeamChecker CreateWithoutCache(Unity.Entities.ComponentSystemBase systemBase)
		ulong local1 = 0

		Unity.Entities.World world = il2cppMethodInfo.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NeutralTeam> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.NeutralTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UnitTeam>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ClanTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserTeam> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.UserTeam>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Faction> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Faction>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity6.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies> bufferFromEntity = .GetBufferFromEntity<ProjectM.TeamAllies>()
		  = bufferFromEntity.
		systemBase. = constant32
		systemBase. = m_Cache2
		systemBase. = constant32
		systemBase. = m_Cache2
		systemBase. = constant32
		systemBase. = m_Cache2
		systemBase. = constant32
		systemBase. = m_Cache2

		if (il2cppMethodInfo == 0)
		    return systemBase
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void SetCheckedTeamCache(Unity.Collections.NativeList`1<Unity.Entities.Entity> cache)
		this._TeamsChecked = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsAllies(Unity.Entities.Entity selfEntity, Unity.Entities.Entity targetEntity)

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		return isAllies



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsAllies(ProjectM.Team team, ProjectM.Team targetTeam)
		  = targetTeam.
		  = team.

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		return isAllies



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsEnemies(Unity.Entities.Entity a, Unity.Entities.Entity b)

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		System.Boolean local4 = isAllies == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsEnemies(ProjectM.Team a, ProjectM.Team b)
		  = b.
		  = a.

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		System.Boolean local6 = isAllies == False
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsNeutral(ProjectM.Team team)
		  = team.

		System.Boolean isNeutral = ProjectM.TeamCheckerFunctions`1.IsNeutral()
		return isNeutral



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsUnit(ProjectM.Team team)
		  = team.

		System.Boolean isUnit = ProjectM.TeamCheckerFunctions`1.IsUnit()
		return isUnit



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsInClan(ProjectM.Team team)
		  = team.

		System.Boolean isInClan = ProjectM.TeamCheckerFunctions`1.IsInClan()
		return isInClan



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean TryGetClanEntity(ProjectM.Team team, Unity.Entities.Entity& clanEntity)
		  = team.

		System.Boolean boolean = ProjectM.TeamCheckerFunctions`1.TryGetClanEntity()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Int32 GetAlliedUsersCount(ProjectM.Team team)
		  = team.

		System.Int32 alliedUsersCount = ProjectM.TeamCheckerFunctions`1.GetAlliedUsersCount()
		return alliedUsersCount



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Int32 GetAlliedUsersCount(Unity.Entities.Entity teamEntity)

		System.Int32 alliedUsersCount = ProjectM.TeamCheckerFunctions`1.GetAlliedUsersCount()
		return alliedUsersCount



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void GetAlliedUsers(ProjectM.Team team, Unity.Collections.NativeList`1<Unity.Entities.Entity> output)
		  = team.

		ProjectM.TeamCheckerFunctions`1.GetAlliedUsers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void GetAlliedUsers(Unity.Entities.Entity team, Unity.Collections.NativeList`1<Unity.Entities.Entity> output)

		ProjectM.TeamCheckerFunctions`1.GetAlliedUsers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, ProjectM.Team teamB)
		  = teamB.
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void LeaveClan(Unity.Entities.Entity clanEntity, Unity.Entities.Entity source)

		ProjectM.TeamCheckerFunctions`1.LeaveClan()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity teamAEntity, ProjectM.Team teamB)
		  = teamB.

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity teamAEntity, Unity.Entities.Entity teamBEntity)

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void AddAllies(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamAEntity, Unity.Entities.Entity teamBEntity)

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, ProjectM.Team teamA, ProjectM.Team teamB)
		  = teamB.
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamAEntity, ProjectM.Team teamB)
		  = teamB.

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamA, Unity.Entities.Entity teamB)

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasUnitTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasNeutralTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasClanTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasUserTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasFaction(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean HasTeamAllies(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	ProjectM.UnitTeam GetUnitTeam(Unity.Entities.Entity entity)

		ProjectM.UnitTeam item = .Item
		return item



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	ProjectM.NeutralTeam GetNeutralTeam(Unity.Entities.Entity entity)

		ProjectM.NeutralTeam item = .Item
		return item



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	ProjectM.ClanTeam GetClanTeam(Unity.Entities.Entity entity)

		T local2 = .Item
		  = .
		this._IsClientWorld = constant7
		  = .
		this._GetUnitTeam.m_TypeIndex = 
		  = .



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	ProjectM.UserTeam GetUserTeam(Unity.Entities.Entity entity)

		T item = .Item
		  = .
		this._GetUnitTeam = item
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	ProjectM.Team GetTeam(Unity.Entities.Entity entity)

		T item = .Item
		  = .
		this._IsClientWorld = constant8
		this._GetUnitTeam.m_Cache = item
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	ProjectM.Faction GetFaction(Unity.Entities.Entity entity)

		ProjectM.Faction item = .Item
		return item



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> GetTeamAllies(Unity.Entities.Entity entity)

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		this._IsClientWorld = constant8
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	System.Boolean IsClientWorld()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamChecker
	Unity.Collections.NativeList`1<Unity.Entities.Entity> GetTeamsChecked()
		this._IsClientWorld = 
		return this


