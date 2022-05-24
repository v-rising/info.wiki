Type: SteamRichPresenceSystem


	Generated Pseudocode:

	Declaring Type: SteamRichPresenceSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		this._SteamPlatformSystem = existingSystem
		ulong local4 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SteamRichPresenceSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: SteamRichPresenceSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local5 = 0
		ulong local8 = 0
		ulong local11 = 0

		Unity.Core.TimeData time = base.Time

		Unity.Core.TimeData time2 = base.Time
		ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem

		if (_SteamPlatformSystem != 0)

		    if (_SteamPlatformSystem._InitDone != local4)

		        if (_SteamPlatformSystem._InitState == 1)
		            ulong local19 = 0

		            Steamworks.SteamFriends.ClearRichPresence()
		            System.Int64 local21 = 1

		            Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", local21) //(String name, Boolean includeInactive)

		            if (world == 0)
                        goto INSN_182C145EC
                    endif

		            Unity.Entities.EntityManager entityManager = world.EntityManager
		            System.Int32 5 = 5
		            Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[0]

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		            local25[0] = componentType

		            Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.CurrentWorldRegion>()
		            local25[1] = componentType2

		            Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		            local25[2] = componentType3

		            Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		            local25[3] = componentType4

		            Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		            local25[4] = componentType5

		            Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		            System.Boolean isEmpty = .IsEmpty

		            if (isEmpty != False)
                        goto INSN_182C145EC
                    endif

		            Unity.Entities.EntityManager entityManager2 = world.EntityManager

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		            if (boolean == False)
                        goto INSN_182C145EC
                    endif

		            if ( == local4)
                        goto INSN_182C145EC
                    endif
		            ulong local41 = 0

		            ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		            ProjectM.InterfaceSettings interface = clientSettings.Interface

		            if (interface.SteamRichPresenceEnabled != local4)

		                System.Boolean boolean2 = Steamworks.SteamFriends.SetRichPresence("status", "In Game") //(String pchKey, String pchValue)
		            endif
                    

		            ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()
		            this._ClientBootstrapSystem = existingSystem

		            ProjectM.Tiles.TileModelSpatialLookupMap existingSystem2 = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		            this._TileModelSpatialLookupMap = existingSystem2
		            Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		            ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		            Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked
		            ulong local53 = 0
		            ulong local54 = 0

		            System.Boolean isEmpty2 = .IsEmpty

		            if (isEmpty2 != False)
                        goto INSN_182C13CDF
                    endif
		            System.Int32 2 = 2

		            Unity.Collections.NativeArray`1<ProjectM.Team> nativeArray = .ToComponentDataArray<ProjectM.Team>()
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .ToComponentDataArray<Unity.Transforms.Translation>()
		            //UNKNOWN CLASS OFFSET READ HERE

		            Unity.Collections.NativeArray`1<ProjectM.Terrain.CurrentWorldRegion> nativeArray3 = .ToComponentDataArray<ProjectM.Terrain.CurrentWorldRegion>()
		            //UNKNOWN CLASS OFFSET READ HERE

		            INSN_182C13CDF:
		            System.String _LastValidSteamDisplay = this._LastValidSteamDisplay

		            [instruction error - managed method being called is null]

		            if (constant106 != 0)
                        goto INSN_182C13D1E
                    endif

		            Unity.Core.TimeData time3 = base.Time

		            INSN_182C13D1E:

		            System.String string = this.<OnUpdate>g__GetInBaseKey|11_0()

		            Unity.Entities.EntityManager entityManager3 = world.EntityManager
		            System.Int64 local72 = 1
		            Unity.Entities.ComponentType[] local73 = new Unity.Entities.ComponentType[1]

		            Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BuildMenuState>()
		            local73[0] = componentType6

		            Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()

		            [instruction error - managed method being called is null]

		            if (entityQuery2 == 0)
                        goto INSN_182C13E36
                    endif

		            System.Boolean isEmpty3 = .IsEmpty
		            string  = isEmpty3 == False ? "#Building" : ""

		            INSN_182C13E36:

		            Unity.Entities.EntityManager entityManager4 = world.EntityManager
		            System.Int64 local84 = 1
		            Unity.Entities.ComponentType[] local85 = new Unity.Entities.ComponentType[1]

		            Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		            local85[0] = componentType7

		            Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()

		            [instruction error - managed method being called is null]

		            if (entityQuery3 == 0)
                        goto INSN_182C13F1E
                    endif

		            System.Boolean isEmpty4 = .IsEmpty

		            if (isEmpty4 != False)
                        goto INSN_182C13F1E
                    endif

		            Unity.Entities.EntityManager entityManager5 = world.EntityManager

		            Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CombatMusicListener_Shared>(entityManager5, singletonEntity2, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean3 == False)
                        goto INSN_182C13F1E
                    endif

		            System.Boolean boolean4 = .HasValue()
		            string  = boolean4 != False ? "#VBloodFighting" : ""

		            INSN_182C13F1E:

		            [instruction error - managed method being called is null]

		            if (boolean4 == False)
                        goto INSN_182C13F94
                    endif

		            System.Boolean isEmpty5 = .IsEmpty

		            if (isEmpty5 != False)
                        goto INSN_182C13F94
                    endif

		            Unity.Entities.EntityManager entityManager6 = world.EntityManager

		            Unity.Entities.Entity singletonEntity3 = .GetSingletonEntity()

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		            if (boolean5 == False)
                        goto INSN_182C13F94
                    endif
		            string  =  == 0x4DA7EA40 ? "#Fishing" : ""

		            INSN_182C13F94:

		            [instruction error - managed method being called is null]

		            if (boolean5 == False)
                        goto INSN_182C1423C
                    endif

		            System.Boolean isEmpty6 = .IsEmpty

		            if (isEmpty6 != False)
                        goto INSN_182C1423C
                    endif

		            Unity.Entities.EntityManager entityManager7 = world.EntityManager
		            System.Int64 local115 = 1
		            Unity.Entities.ComponentType[] local116 = new Unity.Entities.ComponentType[1]

		            Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		            local116[0] = componentType8

		            Unity.Entities.EntityQuery entityQuery4 = .CreateEntityQuery()

		            Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray4 = .ToComponentDataArray<ProjectM.Buff>()
		            System.Int32 3 = 3

		            Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray5 = .ToEntityArray()

		            if (local4 < )
		                 += local4

		                Unity.Entities.Entity singletonEntity4 = .GetSingletonEntity()

		                [instruction error - managed method being called is null]

		                if (singletonEntity4 != 0)

		                    Unity.Entities.EntityManager entityManager8 = world.EntityManager

		                    System.Boolean boolean6 = .HasComponent<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		                    if (boolean6 != False)
		                        local4 += 1
		                    else
		                        local4 += 1
		                    endwhile
                            
		                    goto INSN_182C14177
                            
		                else
		                    local4 += 1
		                endif
                        
		            endif
                    
		            throw new System.MissingMethodException()

		            if (local4 != 0)
                        goto INSN_182C146C5
                    endif

		            if (local4 == 0)
                        goto INSN_182C141C9
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 884)
                        goto INSN_182C141C9
                    endif

		            INSN_182C141C9:
		            ulong local139 = 0
		            throw new System.MissingMethodException()

		            if (local53 != 0)
                        goto INSN_182C146D0
                    endif

		            if (local4 == 0)
                        goto INSN_182C14241
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_182C1423C:

		            INSN_182C14241:

		            [instruction error - managed method being called is null]

		            if (-1 == 0)
                        goto INSN_182C142A7
                    endif

		            if (local63 > 5)
                        goto INSN_182C142A7
                    endif
		            local109 += constant185

		            INSN_182C142A7:

		            [instruction error - managed method being called is null]

		            if (local63 != 0)
                        goto INSN_182C142C4
                    endif

		            INSN_182C142C4:
		            ulong local143 = 0

		            Unity.Core.TimeData time4 = .Time
		            ulong local145 = 0

		            ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		            ProjectM.InterfaceSettings interface2 = clientSettings2.Interface

		            if (interface2.SteamRichPresenceEnabled == False)
                        goto INSN_182C1431D
                    endif

		            System.Boolean boolean7 = Steamworks.SteamFriends.SetRichPresence("steam_display", local143) //(String pchKey, String pchValue)

		            INSN_182C1431D:

		            System.Boolean boolean8 = .TryGetClanEntity(local53, local4) //(Team team, Entity& clanEntity)

		            if (boolean8 == False)
                        goto INSN_182C14541
                    endif

		            Unity.Entities.EntityManager entityManager9 = world.EntityManager

		            System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.ClanTeam>()

		            if (boolean9 == False)
                        goto INSN_182C14541
                    endif

		            ..ctor()

		            .GetAlliedUsers(local53, local11) //(Team team, NativeList`1 output)

		            System.Int32 length = .Length

		            if (local139 >= length)
                        goto INSN_182C1446A
                    endif

		            Unity.Entities.EntityManager entityManager10 = world.EntityManager

		            Unity.Entities.Entity item = .Item

		            System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		            if (boolean10 == False)
                        goto INSN_182C14466
                    endif

		            if ( == 0)
                        goto INSN_182C14466
                    endif
		            local139 += 1

		            INSN_182C14466:
		            local139 += 1

		            INSN_182C1446A:

		            System.Int32 length2 = .Length

		            if (length2 <= 0)
                        goto INSN_182C1450A
                    endif
		            ulong local163 = 0

		            ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		            ProjectM.InterfaceSettings interface3 = clientSettings3.Interface

		            if (interface3.SteamRichPresenceEnabled == False)
                        goto INSN_182C1450A
                    endif

		            System.String string2 = .ToString()

		            System.Boolean boolean11 = Steamworks.SteamFriends.SetRichPresence("steam_player_group", string2) //(String pchKey, String pchValue)

		            System.String string3 = System.String.Format("{0}", local170) //(String format, Object arg0)

		            System.Boolean boolean12 = Steamworks.SteamFriends.SetRichPresence("steam_player_group_size", string3) //(String pchKey, String pchValue)

		            INSN_182C1450A:

		            .Dispose()

		            if (local53 != 0)
                        goto INSN_182C146E1
                    endif

		            INSN_182C14541:
		            ulong local176 = 0

		            ProjectM.ClientSettings clientSettings4 = ProjectM.SettingsManager.ClientSettings
		            ProjectM.InterfaceSettings interface4 = clientSettings4.Interface

		            if (interface4.AllowFriendsToJoinThroughSteam == False)
                        goto INSN_182C14599
                    endif

		            System.String string4 = System.String.Concat()

		            System.Boolean boolean13 = Steamworks.SteamFriends.SetRichPresence("connect", string4) //(String pchKey, String pchValue)

		            INSN_182C14599:
		             += 160

		            System.String string5 = .ToString()

		            System.Boolean boolean14 = Steamworks.SteamFriends.SetRichPresence("session_id", string5) //(String pchKey, String pchValue)
		        endif
                
		        return

		        INSN_182C145EC:

		        System.Boolean boolean15 = Steamworks.SteamFriends.SetRichPresence("status", "In Menus") //(String pchKey, String pchValue)
		        ulong local189 = 0

		        ProjectM.ClientSettings clientSettings5 = ProjectM.SettingsManager.ClientSettings
		        ProjectM.InterfaceSettings interface5 = clientSettings5.Interface

		        if (interface5.SteamRichPresenceEnabled == local4)
                    goto INSN_182C145C6
                endif

		        System.Boolean boolean16 = Steamworks.SteamFriends.SetRichPresence("steam_display", "#InMenus") //(String pchKey, String pchValue)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SteamRichPresenceSystem
	System.Void .ctor()
		this._LastValidSteamDisplay = ""

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: SteamRichPresenceSystem
	System.String <OnUpdate>g__GetInBaseKey|11_0(Unity.Entities.World world, Unity.Mathematics.float2 position, ProjectM.TeamCheckerMain teamChecker, ProjectM.Team team)
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)
		ProjectM.ClientBootstrapSystem _ClientBootstrapSystem = this._ClientBootstrapSystem

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		ProjectM.ClientBootstrapSystem _ClientBootstrapSystem2 = this._ClientBootstrapSystem
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		ProjectM.ClientBootstrapSystem _ClientBootstrapSystem3 = this._ClientBootstrapSystem

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		System.Boolean boolean = ProjectM.CastleBuilding.RoomUtility.TryGetFloorAtTile()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleRoomConnection>(local7) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_182C14CA7
            endif

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Team>(local7) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_182C14CA7
            endif

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager

		    ProjectM.Team componentData = world.GetComponentData<ProjectM.Team>()
		      = componentData.
		      = componentData.

		    System.Boolean isAllies = teamChecker.IsAllies()
		    string local40 = isAllies == False ? "#AtEnemyBase" : "#AtHome"

		    Unity.Entities.EntityManager entityManager4 = world.EntityManager

		    ProjectM.CastleBuilding.CastleRoomConnection componentData2 = world.GetComponentData<ProjectM.CastleBuilding.CastleRoomConnection>()
		      = componentData2.

		    System.Boolean boolean4 = .TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean4 == False)
                goto INSN_182C14CA2
            endif
		    ulong local46 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean4 != False)
                goto INSN_182C14CA2
            endif

		    Unity.Entities.EntityManager entityManager5 = world.EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.CastleBuilding.CastleRoom>(local7) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_182C14CA2
            endif

		    Unity.Entities.EntityManager entityManager6 = world.EntityManager

		    ProjectM.CastleBuilding.CastleRoom componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleRoom>(local7) //(Entity entity)

		    System.Boolean isEnclosedRoom = .IsEnclosedRoom

		    if (isEnclosedRoom == False)
                goto INSN_182C14CA2
            endif

		    System.Boolean boolean6 = .HasComponent(local7) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_182C14CA2
            endif

		    T item = .Item

		    if (constant67 == 0)
                goto INSN_182C14CA2
            endif
		    string local58 = isAllies == False ? "#InEnemyCastle" : "#InCastle"
		endif
        
		return local7

		INSN_182C14CA2:

		INSN_182C14CA7:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SteamRichPresenceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


