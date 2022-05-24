Type: TeamCheckerMain


	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	static ProjectM.TeamCheckerMain Create(Unity.Entities.ComponentSystemBase systemBase, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local2 = 0

		Unity.Entities.World world = cachedTeamsChecked.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		Unity.Entities.EntityManager entityManager = cachedTeamsChecked.EntityManager
		systemBase. = isClientWorld
		systemBase.m_StatePtr = constant2
		return systemBase
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	static ProjectM.TeamCheckerMain Create(Unity.Entities.World world, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local2 = 0

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld()

		MS.Internal.Xml.Cache.XPathNode[] parentPage = cachedTeamsChecked.ParentPage
		world. = isClientWorld
		world.m_SystemLookup = constant2
		return world
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	static ProjectM.TeamCheckerMain Create(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local2 = 0

		Unity.Entities.World world = .World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)
		entityManager.m_EntityDataAccess = isClientWorld
		entityManager. = constant2
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsAllies(Unity.Entities.Entity selfEntity, Unity.Entities.Entity targetEntity)

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		return isAllies



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsAllies(ProjectM.Team team, ProjectM.Team targetTeam)

		if (constant1 == 0)
		endif
        
		  = targetTeam.
		  = team.

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		return isAllies



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsEnemies(Unity.Entities.Entity a, Unity.Entities.Entity b)

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		System.Boolean local4 = isAllies == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsEnemies(ProjectM.Team a, ProjectM.Team b)

		if (constant1 == 0)
		endif
        
		  = b.
		  = a.

		System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1.IsAllies()
		System.Boolean local6 = isAllies == False
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsNeutral(ProjectM.Team team)
		  = team.

		System.Boolean isNeutral = ProjectM.TeamCheckerFunctions`1.IsNeutral()
		return isNeutral



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsUnit(ProjectM.Team team)
		  = team.

		System.Boolean isUnit = ProjectM.TeamCheckerFunctions`1.IsUnit()
		return isUnit



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsInClan(ProjectM.Team team)
		  = team.

		System.Boolean isInClan = ProjectM.TeamCheckerFunctions`1.IsInClan()
		return isInClan



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean TryGetClanEntity(ProjectM.Team team, Unity.Entities.Entity& clanEntity)
		  = team.

		System.Boolean boolean = ProjectM.TeamCheckerFunctions`1.TryGetClanEntity()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Int32 GetAlliedUsersCount(ProjectM.Team team)
		  = team.

		System.Int32 alliedUsersCount = ProjectM.TeamCheckerFunctions`1.GetAlliedUsersCount()
		return alliedUsersCount



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Int32 GetAlliedUsersCount(Unity.Entities.Entity teamEntity)

		System.Int32 alliedUsersCount = ProjectM.TeamCheckerFunctions`1.GetAlliedUsersCount()
		return alliedUsersCount



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void GetAlliedUsers(ProjectM.Team team, Unity.Collections.NativeList`1<Unity.Entities.Entity> output)
		  = team.

		ProjectM.TeamCheckerFunctions`1.GetAlliedUsers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, ProjectM.Team teamB)
		  = teamB.
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void LeaveClan(Unity.Entities.Entity clanEntity, Unity.Entities.Entity source)

		ProjectM.TeamCheckerFunctions`1.LeaveClan()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity teamAEntity, ProjectM.Team teamB)
		  = teamB.

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void AddAllies(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity teamAEntity, Unity.Entities.Entity teamBEntity)

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void AddAllies(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamAEntity, Unity.Entities.Entity teamBEntity)

		ProjectM.TeamCheckerFunctions`1.AddAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, ProjectM.Team teamA, ProjectM.Team teamB)
		  = teamB.
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)
		  = teamA.

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamAEntity, ProjectM.Team teamB)
		  = teamB.

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Void RemoveAllies(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamA, Unity.Entities.Entity teamB)

		ProjectM.TeamCheckerFunctions`1.RemoveAllies()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasUnitTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.UnitTeam>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasNeutralTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.NeutralTeam>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasClanTeam(Unity.Entities.Entity entity)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent<ProjectM.ClanTeam>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasUserTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.UserTeam>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasTeam(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.Team>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasFaction(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.Faction>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean HasTeamAllies(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.TeamAllies>(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	ProjectM.UnitTeam GetUnitTeam(Unity.Entities.Entity entity)

		ProjectM.UnitTeam componentData = .GetComponentData<ProjectM.UnitTeam>(entity) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	ProjectM.NeutralTeam GetNeutralTeam(Unity.Entities.Entity entity)

		ProjectM.NeutralTeam componentData = .GetComponentData<ProjectM.NeutralTeam>(entity) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	ProjectM.ClanTeam GetClanTeam(Unity.Entities.Entity entity)

		ProjectM.ClanTeam local2 = .GetComponentData<ProjectM.ClanTeam>(entity) //(Entity entity)
		  = local2.
		this._IsClientWorld = constant7
		  = local2.
		this._TeamsChecked = 
		  = local2.



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	ProjectM.UserTeam GetUserTeam(Unity.Entities.Entity entity)

		ProjectM.UserTeam componentData = .GetComponentData<ProjectM.UserTeam>(entity) //(Entity entity)
		  = componentData.
		this._EntityManager = componentData
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	ProjectM.Team GetTeam(Unity.Entities.Entity entity)

		ProjectM.Team componentData = .GetComponentData<ProjectM.Team>(entity) //(Entity entity)
		  = componentData.
		this._IsClientWorld = constant8
		this._TeamsChecked.m_DeprecatedAllocator = componentData
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	ProjectM.Faction GetFaction(Unity.Entities.Entity entity)

		ProjectM.Faction componentData = .GetComponentData<ProjectM.Faction>(entity) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> GetTeamAllies(Unity.Entities.Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer = .GetBuffer<ProjectM.TeamAllies>(entity) //(Entity entity)
		this._IsClientWorld = constant8
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	System.Boolean IsClientWorld()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerMain
	Unity.Collections.NativeList`1<Unity.Entities.Entity> GetTeamsChecked()
		this._IsClientWorld = 
		return this


