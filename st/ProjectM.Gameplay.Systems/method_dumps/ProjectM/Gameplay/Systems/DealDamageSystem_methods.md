Type: DealDamageSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DealDamageEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant14

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant17

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local10 = 0
		this._ServerBalanceSettings = constant21
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		this.DealDamage()

		Unity.Entities.EntityManager entityManager = .EntityManager

		.DestroyEntity()
		throw new System.MissingMethodException()

		if (constant9 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void DealDamage()
		ulong local3 = 0
		ulong local6 = 0
		ulong local7 = 0
		ulong local10 = 0
		System.Int32 80 = 80
		ulong local14 = 0
		System.Int32 96 = 96
		ulong local18 = 0
		ulong local21 = 0
		ulong local24 = 0
		System.Int32 96 = 96
		ulong local26 = 0
		System.Int32 96 = 96
		ulong local30 = 0
		System.Int32 84 = 84
		ulong local32 = 0
		System.Int32 84 = 84
		ulong local34 = 0
		ulong local39 = 0
		ulong local42 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.DealDamageEvent> nativeArray = .ToComponentDataArray<ProjectM.DealDamageEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Entities.World world = base.World

		ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		System.Boolean boolean = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean != False)

		    ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		else
		endif
        
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _ServerBalanceSettings = this._ServerBalanceSettings

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity sCTCollection = orCreateSystem.SCTCollection

		ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		ProjectM.PrefabGUID needExplosives_Type = componentData.NeedExplosives_Type
		ProjectM.PrefabGUID healing_Type = componentData.Healing_Type
		ProjectM.PrefabGUID generic_Type = componentData.Generic_Type
		ProjectM.PrefabGUID castFailResult_Type = componentData.CastFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = componentData.PvPProtectedIN_Type
		  = componentData.
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		if (local7 >= )
            goto INSN_1810F2DA6
        endif
		System.Int64 local84 = local7 * 132

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Health>()

		if (boolean2 == False)
            goto INSN_1810F0642
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.EntityOwner>()

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitStats>()

		if (boolean4 != False)
            goto INSN_1810F0278
        endif

		ProjectM.UnitStats unitStats = ProjectM.UnitStats.Default()

		if (boolean4 != False)
            goto INSN_1810F01F0
        endif

		INSN_1810F0278:

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.IgnorePvETag>()

		if (boolean5 != False)
            goto INSN_1810F08E2
        endif

		[instruction error - managed method being called is null]

		if (boolean5 == False)
            goto INSN_1810F08E2
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>()

		if (boolean6 == False)
            goto INSN_1810F08E2
        endif

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(entityManager7, local7, local21) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean7 == False)
            goto INSN_1810F08E2
        endif

		System.Boolean isVampirePvPEnabled = .IsVampirePvPEnabled()

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.UserTeam>(local21) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1810F036C
        endif
		System.Int64 local118 = 1

		INSN_1810F036C:

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		System.Boolean boolean9 = .HasComponent<ProjectM.CastleBuilding.CastleTeam>(local21) //(Entity entity)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean10 = .HasComponent<ProjectM.UserTeam>(local21) //(Entity entity)

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		System.Boolean boolean11 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>()

		if (boolean11 != False)
            goto INSN_1810F0455
        endif

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean12 = .HasComponent<ProjectM.CastleBuilding.CastleAreaConnection>()

		if (boolean12 != False)
            goto INSN_1810F0455
        endif

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		System.Boolean boolean13 = .HasComponent<ProjectM.CastleBuilding.CastleTeam>(local21) //(Entity entity)

		if (boolean13 != False)
            goto INSN_1810F0455
        endif

		INSN_1810F0455:

		Unity.Entities.EntityManager entityManager14 = base.EntityManager

		System.Boolean boolean14 = .HasComponent<ProjectM.Pylonstation>()
		System.Boolean local137 = boolean14 == False

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		System.Boolean boolean15 = .HasComponent<ProjectM.Pylonstation>()

		System.Boolean boolean16 = base.HasComponent<ProjectM.PlayerCharacter>()

		if (boolean16 != False)
            goto INSN_1810F0524
        endif

		System.Boolean boolean17 = base.HasComponent<ProjectM.PlayerCharacter>(local7) //(Entity entity)

		if (boolean17 != False)
            goto INSN_1810F0524
        endif

		System.Boolean boolean18 = base.HasComponent<ProjectM.ServantData>()

		if (boolean18 == False)
            goto INSN_1810F0509
        endif

		INSN_1810F0509:

		System.Boolean boolean19 = base.HasComponent<ProjectM.ServantData>(local7) //(Entity entity)

		INSN_1810F0524:

		if (boolean18 == False)
            goto INSN_1810F0544
        endif

		if ( == 0)
            goto INSN_1810F0642
        endif

		INSN_1810F0544:

		if ( == 0)
            goto INSN_1810F0650
        endif

		System.Boolean boolean20 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean20 == False)
            goto INSN_1810F0650
        endif

		Unity.Entities.EntityManager entityManager16 = base.EntityManager

		Unity.Entities.Entity scrollingCombatTextEventPrefab = orCreateSystem.ScrollingCombatTextEventPrefab

		Unity.Entities.EntityManager entityManager17 = base.EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData2.

		Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()

		INSN_1810F0642:
		local7 += 1

		INSN_1810F0650:

		if (entityManager16 == 0)
            goto INSN_1810F0768
        endif

		Unity.Entities.EntityManager entityManager18 = base.EntityManager

		System.Boolean boolean21 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitStats>()

		if (boolean21 == False)
            goto INSN_1810F0768
        endif

		System.Boolean boolean22 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean22 == False)
            goto INSN_1810F0768
        endif

		Unity.Entities.EntityManager entityManager19 = base.EntityManager

		Unity.Entities.Entity scrollingCombatTextEventPrefab2 = orCreateSystem.ScrollingCombatTextEventPrefab

		Unity.Entities.EntityManager entityManager20 = base.EntityManager

		Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData3.

		INSN_1810F0768:

		if (scrollingCombatTextEventPrefab2 == 0)
            goto INSN_1810F082F
        endif

		if ( != 0)
            goto INSN_1810F082F
        endif

		Unity.Entities.EntityManager entityManager21 = base.EntityManager

		System.Boolean boolean23 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()

		if (boolean23 != False)
            goto INSN_1810F07CC
        endif

		System.Boolean isCastlePvPEnabled = .IsCastlePvPEnabled()

		if (isCastlePvPEnabled != False)
            goto INSN_1810F082F
        endif
		local7 += 1

		INSN_1810F07CC:

		Unity.Entities.EntityManager entityManager22 = base.EntityManager

		System.Boolean boolean24 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean24 == False)
            goto INSN_1810F082F
        endif
		ulong local181 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean24 == False)
            goto INSN_1810F082F
        endif

		System.Boolean isCastlePvPEnabled2 = .IsCastlePvPEnabled()

		if (isCastlePvPEnabled2 == False)
            goto INSN_1810F0642
        endif

		INSN_1810F082F:

		if ( != 0)
            goto INSN_1810F0642
        endif

		if ( == 0)
            goto INSN_1810F08E2
        endif

		if ( != 0)
            goto INSN_1810F08E2
        endif

		Unity.Entities.EntityManager entityManager23 = base.EntityManager

		System.Boolean boolean25 = .HasComponent<ProjectM.ServantData>()

		if (boolean25 != False)
            goto INSN_1810F0642
        endif

		Unity.Entities.EntityManager entityManager24 = base.EntityManager

		System.Boolean boolean26 = .HasComponent<ProjectM.Minion>()

		if (boolean26 == False)
            goto INSN_1810F08E2
        endif

		Unity.Entities.EntityManager entityManager25 = base.EntityManager

		System.Boolean boolean27 = .HasComponent<ProjectM.UnitTeam>(local21) //(Entity entity)

		if (boolean27 == False)
            goto INSN_1810F0642
        endif

		INSN_1810F08E2:

		Unity.Entities.EntityManager entityManager26 = base.EntityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void SetCastleAttacked(Unity.Entities.Entity structure, System.Double serverTime, ProjectM.ServerGameBalanceSettings gameBalanceSetting)
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, structure, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeart>()

		        if (boolean3 != False)

		            if ( != 0)
		                System.Int64 local18 = 0x38000000
		                local18 += constant21

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                .SetComponentData<ProjectM.CastleBuilding.CastleHeart>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void AnnounceCastleAttack(Unity.Entities.Entity structure, System.Double serverTime, ProjectM.TeamCheckerMain teamChecker)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(entityManager, structure, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager2, structure, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = this.HasComponent<ProjectM.CastleBuilding.CastleHeart>()

		        if (boolean3 != False)
		            ulong local16 = 0

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            ProjectM.CastleBuilding.CastleHeart componentData = this.GetComponentData<ProjectM.CastleBuilding.CastleHeart>(local16) //(Entity entity)

		            if (boolean3 <= False)
		                System.Int32 3 = 3

		                ..ctor(3) //(Allocator allocator)

		                teamChecker.GetAlliedUsers()

		                System.Int32 length = .Length

		                if (length > 0)

		                    Unity.Entities.Entity item = .Item
		                    ulong local22 = 0

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    ProjectM.Network.User componentData2 = this.GetComponentData<ProjectM.Network.User>(local22) //(Entity entity)
		                      = componentData2.
		                      = componentData2.
		                      = componentData2.

		                    if (componentData2 != 0)

		                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CastleAttackedEvent>()
		                    endif
                            
		                    local5 += 1

		                    System.Int32 length2 = .Length
		                endif
                        

		                .Dispose()

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                this.SetComponentData<ProjectM.CastleBuilding.CastleHeart>()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DealDamageSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_19 = constant12
		return
		throw new System.NullReferenceException()


