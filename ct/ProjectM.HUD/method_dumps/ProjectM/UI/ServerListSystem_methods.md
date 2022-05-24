Type: ServerListSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	static ProjectM.UI.ServerListSystem GetSystem()
		ulong local0 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.UI.ServerListSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.UI.ServerListSystem>()
		return existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void GetFilteredServerListEntries(System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>& output, System.Single& normalizedTimeUntilNextRefresh, ProjectM.UI.ServerListSorting sortType, System.Nullable`1<ProjectM.UI.ServerListFilterOptions> filterOptions, System.Nullable`1<ProjectM.UI.ServerListPrioritySettings> prioritySettings, System.Single timeBetweenInternalFetches, System.Boolean forceRefresh)
		System.Int32 local8 = sortType.value__
		ulong local9 = 0
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedResult = this._CachedResult

		Unity.Core.TimeData time = base.Time

		if ( == local9)

		    if (time != 0)

		        Unity.Entities.World world = base.World

		        ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		        ProjectM.Shared.ServerHistory serverHistory = new ProjectM.Shared.ServerHistory()

		        serverHistory..ctor()

		        System.Boolean boolean = existingSystem.TryGetPlatformId(local9) //(UInt64& platformId)

		        if (boolean != False)

		            System.Boolean boolean2 = ProjectM.Shared.ServerHistory.TryGetServerHistory(local9, serverHistory) //(UInt64 platformId, ServerHistory& serverHistory)
		        endif
                

		        Unity.Core.TimeData time2 = base.Time
		        this._LastFilterOptions = 
		        this. = 
		        this. = 
		        this. = 
		        System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedResult2 = this._CachedResult
		        this._LastServerListSorting = serverHistory

		        _CachedResult2.Clear()

		        .Clear()
		        System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries = this._ServerListEntries

		        while (local9 < )
		            ProjectM.UI.ServerListSystem/<>c__DisplayClass13_0 enumeratorInstance = new ProjectM.UI.ServerListSystem/<>c__DisplayClass13_0()

		            enumeratorInstance..ctor()
		            System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries2 = this._ServerListEntries
		            ulong local33 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = _ServerListEntries2._items
		            T t = _items[local9]
		            enumeratorInstance.entry = t
		            enumeratorInstance.entry = 
		            enumeratorInstance.entry = t
		            enumeratorInstance.entry = 
		            enumeratorInstance.entry = t
		            enumeratorInstance.entry = 
		            enumeratorInstance.entry = t
		            enumeratorInstance.entry = 
		            enumeratorInstance.entry = t
		            System.String sessionId = enumeratorInstance.entry.SessionId

		            System.Boolean boolean3 = serverHistory.SessionExists(sessionId) //(String entrySessionId)
		            enumeratorInstance.entry.PreviouslyPlayed = boolean3
		            System.String sessionId2 = enumeratorInstance.entry.SessionId

		            System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(sessionId2) //(String value)

		            if (isNullOrWhiteSpace == False)
		                System.Collections.Generic.List`1<ProjectM.Auth.FriendSession> _SessionsWithFriends = this._SessionsWithFriends
		                System.Func`2<ProjectM.Auth.FriendSession,System.Boolean> func = new System.Func`2<ProjectM.Auth.FriendSession,System.Boolean>()

		                func..ctor(enumeratorInstance, {'<GetFilteredServerListEntries>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                System.Boolean boolean4 = System.Linq.Enumerable.Any<ProjectM.Auth.FriendSession>(_SessionsWithFriends, func) //(IEnumerable`1 source, Func`2 predicate)

		                if (boolean4 != False)
		                    ProjectM.UI.ServerListSystem/<>c__DisplayClass13_1 enumeratorInstance2 = new ProjectM.UI.ServerListSystem/<>c__DisplayClass13_1()

		                    enumeratorInstance2..ctor()
		                    System.String sessionId3 = enumeratorInstance.entry.SessionId
		                    enumeratorInstance2.sessionId = sessionId3
		                    System.Collections.Generic.List`1<ProjectM.Auth.FriendSession> _SessionsWithFriends2 = this._SessionsWithFriends
		                    System.Func`2<ProjectM.Auth.FriendSession,System.Boolean> func2 = new System.Func`2<ProjectM.Auth.FriendSession,System.Boolean>()

		                    func2..ctor(enumeratorInstance2, {'<GetFilteredServerListEntries>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                    System.Collections.Generic.IEnumerable`1<ProjectM.Auth.FriendSession> iEnumerable = System.Linq.Enumerable.Where<ProjectM.Auth.FriendSession>(_SessionsWithFriends2, func2) //(IEnumerable`1 source, Func`2 predicate)
		                    System.Func`2<ProjectM.Auth.FriendSession,System.String> <>9__13_5 = ProjectM.UI.ServerListSystem/<>c.<>9__13_5

		                    if (<>9__13_5 == 0)
		                        ProjectM.UI.ServerListSystem/<>c <>c = ProjectM.UI.ServerListSystem/<>c.<>9
		                        System.Func`2<ProjectM.Auth.FriendSession,System.String> func3 = new System.Func`2<ProjectM.Auth.FriendSession,System.String>()

		                        func3..ctor(<>c, {'<GetFilteredServerListEntries>b__13_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                         += 8
		                        ProjectM.UI.ServerListSystem/<>c.<>9 = func3
		                    endif
                            

		                    System.Collections.Generic.IEnumerable`1<ProjectM.Auth.FriendSession> iEnumerable2 = System.Linq.Enumerable.Select<ProjectM.Auth.FriendSession, System.String>(iEnumerable, <>9__13_5) //(IEnumerable`1 source, Func`2 selector)

		                    System.String string = System.String.Join(", ", iEnumerable2) //(String separator, IEnumerable`1 values)
		                    enumeratorInstance.entry.FriendsPlaying = string
		                endif
                        
		            endif
                    

		            if ( == 0)
                        goto INSN_182389177
                    endif
		            ProjectM.GameModeType gameMode = enumeratorInstance.entry.GameMode

		            T value = sessionId2.Value
		              = .

		            if (value != 1)
                        goto INSN_182388DF5
                    endif
		        else

		            if (time != 0)

		                T value2 = this.Value
		                  = .
		                  = .
		                  = .

		                T value3 = this.Value
		                  = .
		                  = .
		                  = .

		                System.Boolean boolean5 = .Equals()

		                if (boolean5 != False)
		                endif
                        

		                if (this._LastServerListSorting == local8)
		                    System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedResult3 = this._CachedResult
		                    output._items = _CachedResult3
		                    return

		                    INSN_182388DF5:

		                    if (time != 2)
                                goto INSN_182388E00
                            endif
		                endif
                        

		                if (normalizedTimeUntilNextRefresh == 1)
                            goto INSN_182388E0E
                        endif

		                INSN_182388E00:
		                System.Boolean local68 = time == 0

		                if (local68 == False)
                            goto INSN_182389308
                        endif

		                INSN_182388E0E:
		                  = output.

		                T value4 = output.Value
		                  = .
		                System.Boolean local70 = _CachedResult3 == 2

		                if (normalizedTimeUntilNextRefresh != local70)
                            goto INSN_182389308
                        endif

		                if (_CachedResult3 != 1)
                            goto INSN_182388E48
                        endif

		                if (normalizedTimeUntilNextRefresh == 0)
                            goto INSN_182389308
                        endif

		                INSN_182388E48:

		                T value5 = local70.Value
		                  = .

		                if (normalizedTimeUntilNextRefresh == 0)
                            goto INSN_182388E8E
                        endif

		                if (normalizedTimeUntilNextRefresh == 0)
                            goto INSN_182388E80
                        endif

		                if (local70 != True)
                            goto INSN_182388E9B
                        endif

		                INSN_182388E80:

		                if ( == 2)
                            goto INSN_182388E9B
                        endif

		                INSN_182388E8E:

		                if ( != 1)
                            goto INSN_182389308
                        endif

		                INSN_182388E9B:
		                  = output.

		                T value6 = local70.Value
		                  = .
		                System.Boolean local73 = _CachedResult3 == 2

		                if (normalizedTimeUntilNextRefresh != local73)
                            goto INSN_182389308
                        endif

		                if (_CachedResult3 != 1)
                            goto INSN_182388EDA
                        endif

		                if (normalizedTimeUntilNextRefresh == 0)
                            goto INSN_182389308
                        endif

		                INSN_182388EDA:

		                T value7 = local73.Value
		                  = .

		                System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()

		                if (isNullOrEmpty != False)
                            goto INSN_182388F5E
                        endif
		                  = output.

		                System.String string2 = local73.ToLower()

		                T value8 = local73.Value
		                  = .

		                System.String string3 = local73.ToLower()

		                System.Boolean boolean6 = string2.Contains(string3) //(String value)

		                if (boolean6 == False)
                            goto INSN_182389308
                        endif

		                INSN_182388F5E:
		                  = output.

		                T value9 = string2.Value
		                System.Boolean local84 = string3 == 2

		                if (string2 != local84)
                            goto INSN_182389308
                        endif

		                if (string3 != 1)
                            goto INSN_182388FA1
                        endif

		                if (string2 == 0)
                            goto INSN_182389308
                        endif

		                INSN_182388FA1:
		                  = output.

		                T value10 = local84.Value
		                System.Boolean local86 = string3 == 2

		                if (string2 != local86)
                            goto INSN_182389308
                        endif

		                if (string3 != 1)
                            goto INSN_182388FDF
                        endif

		                if (string2 == 0)
                            goto INSN_182389308
                        endif

		                INSN_182388FDF:

		                T value11 = local86.Value
		                  = .

		                if (value11 == 0)
                            goto INSN_182389009
                        endif

		                if ( != 0)
                            goto INSN_18238903E
                        endif

		                INSN_182389009:
		                  = output.

		                T value12 = local86.Value
		                  = .
		                System.Boolean local89 = string3 == 2

		                if (string2 != local89)
                            goto INSN_182389308
                        endif

		                if (string3 != 1)
                            goto INSN_18238903E
                        endif

		                if (string2 == 0)
                            goto INSN_182389308
                        endif

		                INSN_18238903E:
		                  = output.

		                System.Boolean isNullOrEmpty2 = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()

		                System.Char value13 = local89.Value
		                System.Boolean local92 = isNullOrEmpty2 == False
		                  = value13.

		                if (local92 != False)
                            goto INSN_182389308
                        endif

		                if (IsNullOrEmpty != 1)
                            goto INSN_18238909A
                        endif

		                if (local92 == False)
                            goto INSN_182389308
                        endif

		                INSN_18238909A:
		                  = output.

		                System.Char value14 = local92.Value
		                System.Boolean local94 = constant174 == 2
		                System.Boolean local95 = isNullOrEmpty2 == False

		                if (local95 != local94)
                            goto INSN_182389308
                        endif

		                if (constant174 != 1)
                            goto INSN_1823890D8
                        endif

		                if (isNullOrEmpty2 != False)
                            goto INSN_182389308
                        endif

		                INSN_1823890D8:
		                  = output.
		                  = output.

		                T value15 = local94.Value
		                System.Boolean local97 = isNullOrEmpty2 <= local8
		                System.Boolean local98 = constant180 == 2

		                if (local98 != local97)
                            goto INSN_182389301
                        endif

		                if (constant180 != 1)
                            goto INSN_18238911E
                        endif

		                INSN_18238911E:

		                T value16 = local97.Value
		                  = .

		                if (value16 == 0)
                            goto INSN_182389177
                        endif
		                  = output.

		                T value17 = local97.Value
		                  = .

		                INSN_182389177:

		                if ( == 0)
                            goto INSN_1823891DB
                        endif

		                T value18 = local97.Value
		                  = .
		                  = .
		                  = .

		                this.SetListEntryPriority()

		                INSN_1823891DB:
		                ulong local105 = 0

		                .Add(local105) //(T item)

		                INSN_182389301:

		                INSN_182389308:
		                local8 += 144
		                System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries3 = this._ServerListEntries
		                 += 1
		            endwhile
                    

		            if (constant191 == 0)
                        goto INSN_1823894D8
                    endif

		            if (constant191 == 1)
                        goto INSN_18238943A
                    endif

		            if (constant191 != 2)
                        goto INSN_18238942A
                    endif
		            System.Comparison`1<ProjectM.UI.ServerListEntryUIData> <>9__13_2 = ProjectM.UI.ServerListSystem/<>c.<>9__13_2

		            if (<>9__13_2 != 0)
                        goto INSN_182389408
                    endif
		            ProjectM.UI.ServerListSystem/<>c <>c2 = ProjectM.UI.ServerListSystem/<>c.<>9
		            System.Comparison`1<ProjectM.UI.ServerListEntryUIData> comparison = new System.Comparison`1<ProjectM.UI.ServerListEntryUIData>()

		            comparison..ctor(<>c2, {'<GetFilteredServerListEntries>b__13_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 32
		            ProjectM.UI.ServerListSystem/<>c.<>9 = comparison

		            INSN_182389408:

		            .Sort(comparison) //(Comparison`1 comparison)

		            INSN_18238942A:
		            //UNKNOWN CLASS OFFSET READ HERE

		            INSN_18238943A:
		            //UNKNOWN CLASS OFFSET READ HERE
		            System.Comparison`1<ProjectM.UI.ServerListEntryUIData> <>9__13_1 = ProjectM.UI.ServerListSystem/<>c.<>9__13_1

		            if (<>9__13_1 == 0)
		            endwhile
                    
		            goto INSN_182389770
                    
		            ProjectM.UI.ServerListSystem/<>c <>c3 = ProjectM.UI.ServerListSystem/<>c.<>9
		            System.Comparison`1<ProjectM.UI.ServerListEntryUIData> comparison2 = new System.Comparison`1<ProjectM.UI.ServerListEntryUIData>()

		            comparison2..ctor(<>c3, {'<GetFilteredServerListEntries>b__13_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 24

		            INSN_1823894D8:
		            //UNKNOWN CLASS OFFSET READ HERE
		            System.Comparison`1<ProjectM.UI.ServerListEntryUIData> <>9__13_0 = ProjectM.UI.ServerListSystem/<>c.<>9__13_0

		            if (<>9__13_0 != 0)
                        goto INSN_18238957C
                    endif
		            ProjectM.UI.ServerListSystem/<>c <>c4 = ProjectM.UI.ServerListSystem/<>c.<>9
		            System.Comparison`1<ProjectM.UI.ServerListEntryUIData> comparison3 = new System.Comparison`1<ProjectM.UI.ServerListEntryUIData>()

		            comparison3..ctor(<>c4, {'<GetFilteredServerListEntries>b__13_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 16
		            ProjectM.UI.ServerListSystem/<>c.<>9 = comparison3

		            INSN_18238957C:

		            .Sort(comparison3) //(Comparison`1 comparison)
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local116 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.Int64 local117 = 0x7FFFFFFF
		            System.Single local119 =  * 0.8

		            if (<>c < 200)

		                if (<>c < local117)

		                    if (<>c != 2)
                                goto INSN_1823896D4
                            endif
		                endif
                        

		                if (<>c != 0)
                            goto INSN_1823896D4
                        endif

		                System.Boolean isNullOrEmpty3 = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()

		                if (isNullOrEmpty3 != False)
                            goto INSN_1823896E3
                        endif

		                INSN_1823896D4:

		                INSN_1823896E3:
		                //UNKNOWN CLASS OFFSET READ HERE
		                //UNKNOWN CLASS OFFSET READ HERE
		                local9 += 1
		                local9 += 152

		                if (isNullOrEmpty3 == False)
		                endwhile
                        
		                goto INSN_18238942A
                        
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void SetListEntryPriority(ProjectM.Auth.ServerListEntryData& entry, ProjectM.UI.ServerListPrioritySettings prioritySettings)
		ProjectM.GameModeType gameMode = entry.GameMode

		if (constant7 == 1)
		else

		    if (constant7 == 2)
		    endif
            

		    if (gameMode != constant11)
		    endif
            
		    System.Boolean local4 = constant7 == 0

		    if (local4 == False)
                goto INSN_18238A16C
            endif
		endif
        
		System.Int32 currentPlayers = entry.CurrentPlayers
		System.Int32 maxPlayers = entry.MaxPlayers

		if (currentPlayers >= maxPlayers)
            goto INSN_18238A16C
        endif

		if (entry.IsPasswordProtected == False)
            goto INSN_182389EB3
        endif

		if (entry.PreviouslyPlayed != False)
            goto INSN_182389EB3
        endif

		INSN_182389EB3:
		ulong local7 = 0
		System.Single minLatency = prioritySettings.MinLatency

		if (minLatency > )
            goto INSN_182389EFA
        endif
		System.Single recommendedPlayersWeight = prioritySettings.RecommendedPlayersWeight
		System.Single local11 =  * 1.5

		INSN_182389EFA:
		recommendedPlayersWeight = local12
		ProjectM.Network.ServerActivityLevel activityLevel = entry.ActivityLevel

		if (activityLevel == constant18)
            goto INSN_182389F64
        endif

		if (activityLevel != constant19)
            goto INSN_182389F75
        endif
		System.Single recommendedPlayersRatio = prioritySettings.RecommendedPlayersRatio

		INSN_182389F64:
		recommendedPlayersRatio = local19

		INSN_182389F75:
		System.Single recommendedPlayersRatio2 = prioritySettings.RecommendedPlayersRatio
		System.Int32 currentPlayers2 = entry.CurrentPlayers

		if (currentPlayers2 <= prioritySettings)
            goto INSN_182389FDA
        endif
		System.Int32 maxPlayers2 = entry.MaxPlayers
		maxPlayers2 -= currentPlayers2
		maxPlayers2 -= prioritySettings

		INSN_182389FDA:
		System.String friendsPlaying = entry.FriendsPlaying

		System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(friendsPlaying) //(IEnumerable`1 source)

		if (isNullOrEmpty != False)
            goto INSN_18238A038
        endif

		INSN_18238A038:

		if (entry.PreviouslyPlayed == False)
            goto INSN_18238A055
        endif

		INSN_18238A055:

		if ( == 0)
            goto INSN_18238A0DA
        endif

		ProjectM.Auth.ServerListExtendedData value = .Value

		if (value >= constant27)
            goto INSN_18238A0D2
        endif

		ProjectM.Auth.ServerListExtendedData value2 = .Value
		System.Single local35 = recommendedPlayersRatio2 * prioritySettings.RecommendedDaysWeight

		INSN_18238A0D2:

		INSN_18238A0DA:

		if (entry.HasStandardSettings == False)
            goto INSN_18238A0F6
        endif

		INSN_18238A0F6:
		entry.DebugData = recommendedPlayersWeight
		entry.DebugData.PlayerWeight = constant15
		entry.DebugData.ActivityWeight = recommendedPlayersRatio
		entry.DebugData.FriendsPlayingWeight = constant22
		entry.DebugData.PreviouslyPlayedWeight = constant24
		entry.DebugData.StandardSettingsWeight = local7
		entry.Priority = local7

		INSN_18238A16C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Boolean FilterModeCheck(ProjectM.GameModeType gameMode, ProjectM.GameModeTypeFilter gameModeFilter)

		if (gameModeFilter == constant1)

		    if (gameMode != constant2)
		        System.Boolean local3 = gameModeFilter == constant3
		        return local3
		    endif
            

		    if (gameModeFilter == constant4)
		    endwhile
            
		    goto INSN_1823885BB
            

		    if (gameMode == constant5)
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Boolean FilterCheck(System.Boolean boolean, ProjectM.UI.FilterSetting filterSetting)

		if (boolean == False)

		    if (filterSetting == 1)

		        if (boolean != False)
		        endif
                
		        return True
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void PingServer(System.UInt32 ip, System.UInt16 port, System.Boolean force)

		System.String string = System.String.Format("{0}:{1}", "{0}:{1}", "{0}:{1}") //(String format, Object arg0, Object arg1)
		System.Collections.Generic.Dictionary`2<System.String,System.Double> _NextPingRequestTime = this._NextPingRequestTime

		System.Boolean boolean = _NextPingRequestTime.TryGetValue()

		if (boolean != False)

		    Unity.Core.TimeData time = base.Time

		    if (force == False)

		        if (force <= False)
                    goto INSN_1823899C8
                endif
		        return
		    endif
            

		    if (force <= False)
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.String,System.Double> _NextPingRequestTime2 = this._NextPingRequestTime

		    Unity.Core.TimeData time2 = base.Time
		    throw new System.NullReferenceException()

		    Unity.Entities.World world = base.World

		    ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		    System.Action`1<ProjectM.Auth.ServerListEntryData> action = new System.Action`1<ProjectM.Auth.ServerListEntryData>()

		    action..ctor(this, {'AddOrRefreshEntry' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    existingSystem.PingServer(ip, port, action) //(UInt32 ip, UInt16 port, Action`1 onPingComplete)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Boolean Refresh(System.Boolean force, System.Boolean initialRefresh)

		if (this._RefreshInProgress != False)

		    if (force != False)
		    endif
            

		    Unity.Entities.World world = base.World

		    ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		    if (existingSystem != 0)

		        System.Boolean boolean = existingSystem.TryGetInitResult()

		        if (boolean != False)

		            if ( == 1)

		                if (this._RefreshInProgress != False)
		                    Steamworks.HServerListRequest _RequestHandle = this._RequestHandle

		                    existingSystem.CancelServerListRequest(_RequestHandle) //(HServerListRequest hServerListRequest)
		                endif
                        
		                System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries = this._ServerListEntries
		                this._RefreshInProgress = True

		                _ServerListEntries.Clear()

		                Unity.Core.TimeData time = base.Time
		                this._NextGetInternalResultsTime = constant23
		                System.Action`1<ProjectM.Auth.ServerListEntryData> action = new System.Action`1<ProjectM.Auth.ServerListEntryData>()

		                action..ctor(this, {'<Refresh>b__22_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                System.Action`1<Steamworks.EMatchMakingServerResponse> action2 = new System.Action`1<Steamworks.EMatchMakingServerResponse>()

		                action2..ctor(this, {'<Refresh>b__22_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                Steamworks.HServerListRequest hServerListRequest = existingSystem.RequestInternetServerList()
		                this._RequestHandle = hServerListRequest

		                existingSystem.GetFriendSessions()
		                System.Action`1<ProjectM.Auth.ServerListEntryData> action3 = new System.Action`1<ProjectM.Auth.ServerListEntryData>()

		                action3..ctor(this, {'AddOrRefreshEntry' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                existingSystem.GetFriendServers(action3) //(Action`1 onPingComplete)
		                return True
		            endif
                    
		            ulong local24 = 0
		            return local24
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void RefreshFriendServers()

		Unity.Entities.World world = base.World

		ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		if (existingSystem != 0)

		    System.Boolean boolean = existingSystem.TryGetInitResult()

		    if (boolean != False)

		        if ( == 1)
		            System.Action`1<ProjectM.Auth.ServerListEntryData> action = new System.Action`1<ProjectM.Auth.ServerListEntryData>()

		            action..ctor(this, {'AddOrRefreshEntry' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            existingSystem.GetFriendServers(action) //(Action`1 onPingComplete)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Boolean IsRefreshing()

		Unity.Entities.World world = base.World

		ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		if (existingSystem != 0)

		    System.Boolean boolean = existingSystem.TryGetInitResult()

		    if (boolean != False)

		        if ( == 1)
		            Steamworks.HServerListRequest _RequestHandle = this._RequestHandle

		            System.Boolean isRefreshing = existingSystem.IsRefreshing(_RequestHandle) //(HServerListRequest hServerListRequest)
		            return isRefreshing
		        endif
                
		        ulong local10 = 0
		        return local10
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void AddOrRefreshEntry(ProjectM.Auth.ServerListEntryData newEntry)
		System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries = this._ServerListEntries
		ulong local3 = 0

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _ServerListEntries._items
		    ulong local6 = 0
		    T t = _items[local3]

		    [instruction error - managed method being called is null]

		    if (_items != 0)

		        [instruction error - managed method being called is null]

		        if (_items != 0)
                    goto INSN_182388495
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries2 = this._ServerListEntries
		    local3 += 1
		    local3 += 144
		endwhile
        
		goto INSN_182388522
        
		System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries3 = this._ServerListEntries

		_ServerListEntries3.set_Item(local3, local6) //(Int32 index, T value)
		return

		INSN_182388522:

		.Add(local3) //(T item)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void StopRefresh()
		this._RefreshInProgress = False

		Unity.Entities.World world = base.World

		ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		if (existingSystem != 0)

		    System.Boolean boolean = existingSystem.TryGetInitResult()

		    if (boolean != False)

		        if ( == 1)
		            Steamworks.HServerListRequest _RequestHandle = this._RequestHandle

		            System.Boolean isRefreshing = existingSystem.IsRefreshing(_RequestHandle) //(HServerListRequest hServerListRequest)

		            if (isRefreshing != False)
		                Steamworks.HServerListRequest _RequestHandle2 = this._RequestHandle

		                existingSystem.CancelServerListRequest(_RequestHandle2) //(HServerListRequest hServerListRequest)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> list = new System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData>()

		list..ctor()
		this._ServerListEntries = list
		System.Collections.Generic.List`1<ProjectM.Auth.FriendSession> list2 = new System.Collections.Generic.List`1<ProjectM.Auth.FriendSession>()

		list2..ctor()
		this._SessionsWithFriends = list2
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> list3 = new System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>()

		list3..ctor()
		this._CachedResult = list3
		System.Collections.Generic.Dictionary`2<System.String,System.Double> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Double>()

		dictionary..ctor()
		this._NextPingRequestTime = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void <Refresh>b__22_0(ProjectM.Auth.ServerListEntryData newEntry)
		System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries = this._ServerListEntries
		ulong local3 = 0

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _ServerListEntries._items
		    ulong local6 = 0
		    T t = _items[local3]

		    [instruction error - managed method being called is null]

		    if (_items != 0)

		        [instruction error - managed method being called is null]

		        if (_items != 0)
                    goto INSN_182388495
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries2 = this._ServerListEntries
		    local3 += 1
		    local3 += 144
		endwhile
        
		goto INSN_182388522
        
		System.Collections.Generic.List`1<ProjectM.Auth.ServerListEntryData> _ServerListEntries3 = this._ServerListEntries

		_ServerListEntries3.set_Item(local3, local6) //(Int32 index, T value)
		return

		INSN_182388522:

		.Add(local3) //(T item)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void <Refresh>b__22_1(Steamworks.EMatchMakingServerResponse response2)
		System.Int32 local2 = response2.value__

		System.String string = System.String.Format("Server Refresh Done ({0})!", "Server Refresh Done ({0})!") //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		this._RefreshInProgress = False

		Unity.Core.TimeData time = base.Time
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


