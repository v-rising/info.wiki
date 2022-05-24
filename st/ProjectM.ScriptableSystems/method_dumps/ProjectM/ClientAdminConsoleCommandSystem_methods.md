Type: ClientAdminConsoleCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void Initialize()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._SyncedServerDebugSettingsAccessor = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void OnCreateConsoleCommands()
		System.Action action = new System.Action()

		action..ctor(this, {'AdminDeauth' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local3 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("admindeauth", "Relinquish your administrator privileges, if you have any.", action) //(String command, String commandDescription, Action commandDelegate)
		System.Action`2<System.String,System.String> action2 = new System.Action`2<System.String,System.String>()

		action2..ctor(this, {'AuthUser' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = base.RegisterCommand("setadminlevel", "ADMIN - Set or change the Admin Level of a user.", action2) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand2.SetArgumentInfo()
		System.Int32 1 = 1

		defaultConsoleCommand2.SetArgumentInfo()
		ulong local13 = 0

		defaultConsoleCommand2.AddSuggestion(local13, "") //(Int32 argumentIndex, String argumentSuggestion)
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action3 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action3..ctor(this, {'<OnCreateConsoleCommands>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local16 = 0

		defaultConsoleCommand2.SetCustomArgumentHandling_Dynamic(local16, action3) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> <>9__2_1 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9__2_1

		if (<>9__2_1 == 0)
		    ProjectM.ClientAdminConsoleCommandSystem/<>c <>c = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9
		    System.Action`1<Engine.Console.ArgumentSuggestionCollection> action4 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		    action4..ctor(<>c, {'<OnCreateConsoleCommands>b__2_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9 = action4
		endif
        
		System.Int32 1 = 1

		defaultConsoleCommand2.SetCustomArgumentHandling_Dynamic(1, <>9__2_1) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.Boolean> action5 = new System.Action`1<System.Boolean>()

		action5..ctor(this, {'AdminOnly' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand3 = base.RegisterCommand("adminonlydebugevents", "ADMIN - Set if Debug Events are limited to only Admins", action5) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.String> action6 = new System.Action`1<System.String>()

		action6..ctor(this, {'Kick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand4 = base.RegisterCommand("kick", "Kicks a player from the server", action6) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand4.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action7 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action7..ctor(this, {'<OnCreateConsoleCommands>b__2_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local30 = 0

		defaultConsoleCommand4.SetCustomArgumentHandling_Dynamic(local30, action7) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.String> action8 = new System.Action`1<System.String>()

		action8..ctor(this, {'BanCharacter' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand5 = base.RegisterCommand("bancharacter", "Bans the user playing with the specified character name from the server", action8) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand5.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action9 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action9..ctor(this, {'<OnCreateConsoleCommands>b__2_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local38 = 0

		defaultConsoleCommand5.SetCustomArgumentHandling_Dynamic(local38, action9) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.UInt64> action10 = new System.Action`1<System.UInt64>()

		action10..ctor(this, {'BanUser' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand6 = base.RegisterCommand("banuser", "Bans the user with the specified steam ID from the server", action10) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand6.SetArgumentInfo()
		System.Action`1<System.Int32> action11 = new System.Action`1<System.Int32>()

		action11..ctor(this, {'Unban' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand7 = base.RegisterCommand("unban", "Unbans a player from the server. You need to run the 'banned' command first to get the list of banned users", action11) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand7.SetArgumentInfo()
		System.Action action12 = new System.Action()

		action12..ctor(this, {'Banned' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand8 = base.RegisterCommand("banned", "Lists all banned players", action12) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action13 = new System.Action`1<System.Boolean>()

		action13..ctor(this, {'<OnCreateConsoleCommands>b__2_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand9 = base.RegisterCommand("listusers", "Lists users that are active on the server.", action13) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand9.SetArgumentInfo<System.Boolean>()
		System.Action`1<System.Int32> action14 = new System.Action`1<System.Int32>()

		action14..ctor(this, {'Observe' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand10 = base.RegisterCommand("toggleobserve", "Toggle being observer!", action14) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand10.SetArgumentInfo()
		System.Action`1<System.Boolean> action15 = new System.Action`1<System.Boolean>()

		action15..ctor(this, {'DebugViewEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand11 = base.RegisterCommand("DebugViewEnabled", "Enable or disable the debug view.", action15) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.String> action16 = new System.Action`1<System.String>()

		action16..ctor(this, {'ToggleDebugViewMode' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand12 = base.RegisterCommand("ToggleDebugViewCategory", "Toggle specific debug view modes.", action16) //(String command, String commandDescription, Delegate commandDelegate)

		this.InitializeDebugViewModeCommand(defaultConsoleCommand12) //(DefaultConsoleCommand defaultConsoleCommand)
		System.Action`2<System.Single,System.String> action17 = new System.Action`2<System.Single,System.String>()

		action17..ctor(this, {'PerformanceTestChunks' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand13 = base.RegisterCommand("performanceTestChunks", "Test performance for all or selected chunks", action17) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand13.SetArgumentInfo()

		defaultConsoleCommand13.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> <>9__2_5 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9__2_5

		if (<>9__2_5 != 0)
            goto INSN_180DC58A1
        endif
		ProjectM.ClientAdminConsoleCommandSystem/<>c <>c2 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action18 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action18..ctor(<>c2, {'<OnCreateConsoleCommands>b__2_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9 = action18

		INSN_180DC58A1:
		System.Int32 1 = 1

		defaultConsoleCommand13.SetCustomArgumentHandling_Dynamic(1, action18) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void DebugViewEnabled(System.Boolean state)

		Unity.Entities.World world = base.World

		ProjectM.UI.DebugViewBinderSystem existingSystem = world.GetExistingSystem<ProjectM.UI.DebugViewBinderSystem>()

		if (state == False)
		    existingSystem._EnabledDebugModes = 0
		    return
		endif
        

		ProjectM.UI.DebugViewCategory lastEnabledDebugViewModes = existingSystem.LastEnabledDebugViewModes
		existingSystem._EnabledDebugModes = lastEnabledDebugViewModes
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void ToggleDebugViewMode(System.String categoryString)

		System.Boolean boolean = System.Enum.TryParse<ProjectM.UI.DebugViewCategory>()

		if (boolean != False)

		    Unity.Entities.World world = base.World

		    ProjectM.UI.DebugViewBinderSystem existingSystem = world.GetExistingSystem<ProjectM.UI.DebugViewBinderSystem>()

		    if (local2 != 0)
		        ProjectM.UI.DebugViewCategory _EnabledDebugModes = existingSystem._EnabledDebugModes

		        if (_EnabledDebugModes != 0)
		            System.Int32 local8 = _EnabledDebugModes.value__

		            if (local8 != local2)
		                existingSystem._EnabledDebugModes = _EnabledDebugModes
		                return
		            endif
                    
		            existingSystem._EnabledDebugModes = local2
		            return
		        endif
                

		        ProjectM.UI.DebugViewCategory lastEnabledDebugViewModes = existingSystem.LastEnabledDebugViewModes
		        existingSystem._EnabledDebugModes = lastEnabledDebugViewModes
		        return
		    endif
            
		    existingSystem._EnabledDebugModes = 0
		    ulong local12 = 0

		    existingSystem.LastEnabledDebugViewModes = local12
		    return
		endif
        

		System.String string = System.String.Concat("^rInvalid category '", categoryString, "'") //(String str0, String str1, String str2)

		Engine.Console.StunConsole.Write(string) //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void InitializeDebugViewModeCommand(Engine.Console.DefaultConsoleCommand defaultConsoleCommand)
		ulong local3 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DebugViewCategory' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Collections.IEnumerator enumerator = values.GetEnumerator()

		if (enumerator == 0)
            goto INSN_180DC4A3D
        endif

		if (local3 < local11)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.
		local13 = enumerator

		[instruction error - managed method being called is null]
		local14 = local13
		ulong local16 = 0

		defaultConsoleCommand.AddSuggestion()
		endwhile
    
		goto INSN_180DC4AAA
    
		local16 += local16
		 += 328
		 += constant23

		INSN_180DC4A3D:

		if (local3 == 0)
        goto INSN_180DC4A79
    endif

		INSN_180DC4A79:

		if (local17 != 0)
        goto INSN_180DC4AB0
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180DC4AAA:
		throw new System.NullReferenceException()

		INSN_180DC4AB0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void Observe(System.Int32 mode)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.BecomeObserverEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Boolean Allowed()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .

		    if (constant12 != local3)
		    else

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local11 = 0

		        .ScheduleTimeInitialize(this, local3) //(ClientAdminConsoleCommandSystem componentSystem, <>c__DisplayClass7_0& displayClass)

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>Allowed_LambdaJob0_entityQuery = this.<>Allowed_LambdaJob0_entityQuery
		        ulong local15 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>Allowed_LambdaJob0_profilerMarker = this.<>Allowed_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0>(local11, <>Allowed_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		        if (constant23 != 0)
                    goto INSN_180DC4277
                endif

		        [instruction error - managed method being called is null]
		    endif
            
		    return local3

		    INSN_180DC4277:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Boolean TryFindUserWithName(System.String name, ProjectM.Network.User& result)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[0] = componentType

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1<ProjectM.Network.User> nativeArray = .ToComponentDataArray<ProjectM.Network.User>()

		if (local6 < )
		    System.Int64 local13 = local6 * 136

		    Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		      = fixedString32.

		    [instruction error - managed method being called is null]

		    if (fixedString32 == 0)
		        local6 += 1
		    endwhile
            
		    goto INSN_180DC6E56
            
		    result.Index = local14
		    result.LocalCharacter = 0
		    result.PlatformId = local15
		    result. = 0
		    result.CharacterName.bytes.offset0016.byte0002 = local16
		    result.CharacterName.bytes.offset0032.byte0002 = 0
		    result.CharacterName.bytes.byte0050 = local17
		    result. = 0
		else
		    ulong local25 = 0
		endif
        
		throw new System.MissingMethodException()

		if (local26 != 0)
            goto INSN_180DC6ED0
        endif
		return local25
		throw new System.NullReferenceException()

		INSN_180DC6ED0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void SuggestCharacterNames(Engine.Console.ArgumentSuggestionCollection suggestionCollection, System.Func`2<ProjectM.Network.User,System.Boolean> filter)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SuggestCharacterNames_LambdaJob0_entityQuery = this.<>SuggestCharacterNames_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SuggestCharacterNames_LambdaJob0_profilerMarker = this.<>SuggestCharacterNames_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0>(local8, <>SuggestCharacterNames_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant15 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void AdminDeauth()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DeauthAdminEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void AuthUser(System.String characterName, System.String adminLevelString)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>AuthUser_LambdaJob0_entityQuery = this.<>AuthUser_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>AuthUser_LambdaJob0_profilerMarker = this.<>AuthUser_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>AuthUser_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		ulong local15 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (<>AuthUser_LambdaJob0_entityQuery == 0)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = Unity.Entities.ComponentType.op_Equality(local5, local15) //(ComponentType lhs, ComponentType rhs)

		    if (boolean == False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.Network.NetworkId>(local5) //(Entity entity)

		        if (boolean2 != False)

		            System.Boolean boolean3 = System.Enum.TryParse<ProjectM.AdminLevel>()

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager = .EntityManager

		                ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(local5) //(Entity entity)

		                Unity.Entities.EntityManager entityManager2 = .EntityManager

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SetUserAdminLevelAdminEvent>()
		            else
		            else
		            else
		            endif
                    

		            Engine.Console.StunConsole.Write("Unable find local reference to user to look up their ID!") //(String message)
		        endif
                
		        return
		    endif
            



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void AdminOnly(System.Boolean active)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SetAdminOnlyDebugEventsAdminEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void Kick(System.String name)

		System.Boolean boolean = this.TryFindUserWithName()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.KickEvent>()
		    return
		endif
        

		System.String string = System.String.Concat("^rNo user with name ", name, " found!") //(String str0, String str1, String str2)

		Engine.Console.StunConsole.Write(string) //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void BanCharacter(System.String name)

		System.Boolean boolean = this.TryFindUserWithName()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local7 = 0

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.BanEvent>()
		    return
		endif
        

		System.String string = System.String.Concat("^rNo user with name ", name, " found!") //(String str0, String str1, String str2)

		Engine.Console.StunConsole.Write(string) //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void BanUser(System.UInt64 platformId)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local4 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.BanEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void Unban(System.Int32 index)

		Unity.Entities.World world = base.World

		ProjectM.KickBanSystem_Client existingSystem = world.GetExistingSystem<ProjectM.KickBanSystem_Client>()

		if (constant34 != 0)

		    if (index < constant34)

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        ulong local8 = 0

		        System.UInt64 item = .Item

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.BanEvent>()
		        return
		    endif
            

		    Engine.Console.StunConsole.Write("^rInvalid index") //(String message)
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void Banned()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.BannedEvent_Request>(entityManager, local3) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void PerformanceTestChunks(System.Single distBetweenSamples, System.String testMode)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if (local4 == 0)

		    [instruction error - managed method being called is null]

		    if (local4 == 0)

		        Unity.Entities.World world = base.World

		        ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = existingSystem._TerrainChunkMetadatas
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()
		        System.Collections.Generic.List`1<UnityEngine.Vector2Int> list = new System.Collections.Generic.List`1<UnityEngine.Vector2Int>()

		        list..ctor(local4) //(Int32 capacity)

		        while (local3 < )

		            list.Add()
		            local3 += 1
		        endwhile
                
		        System.Func`2<UnityEngine.Vector2Int,System.Int32> <>9__18_0 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9__18_0

		        if (<>9__18_0 != 0)
                    goto INSN_180DC6370
                endif
		        ProjectM.ClientAdminConsoleCommandSystem/<>c <>c = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9
		        System.Func`2<UnityEngine.Vector2Int,System.Int32> func = new System.Func`2<UnityEngine.Vector2Int,System.Int32>()

		        func..ctor(<>c, {'<PerformanceTestChunks>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 32
		        ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9 = func

		        INSN_180DC6370:

		        System.Linq.IOrderedEnumerable`1<UnityEngine.Vector2Int> iOrderedEnumerable = System.Linq.Enumerable.OrderBy<UnityEngine.Vector2Int, System.Int32>(list, func) //(IEnumerable`1 source, Func`2 keySelector)
		        System.Func`2<UnityEngine.Vector2Int,System.Int32> <>9__18_1 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9__18_1

		        if (<>9__18_1 != 0)
                    goto INSN_180DC6426
                endif
		        ProjectM.ClientAdminConsoleCommandSystem/<>c <>c2 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9
		        System.Func`2<UnityEngine.Vector2Int,System.Int32> func2 = new System.Func`2<UnityEngine.Vector2Int,System.Int32>()

		        func2..ctor(<>c2, {'<PerformanceTestChunks>b__18_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 40
		        ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9 = func2

		        INSN_180DC6426:

		        System.Linq.IOrderedEnumerable`1<UnityEngine.Vector2Int> iOrderedEnumerable2 = System.Linq.Enumerable.ThenBy<UnityEngine.Vector2Int, System.Int32>(iOrderedEnumerable, func2) //(IOrderedEnumerable`1 source, Func`2 keySelector)

		        System.Collections.Generic.List`1<UnityEngine.Vector2Int> list2 = System.Linq.Enumerable.ToList<UnityEngine.Vector2Int>(iOrderedEnumerable2) //(IEnumerable`1 source)
		        throw new System.MissingMethodException()

		        if (local23 != 0)
                    goto INSN_180DC67FA
                endif
		    else

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData.

		        ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition(local3) //(float3 worldPos)
		        System.Collections.Generic.List`1<UnityEngine.Vector2Int> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector2Int>()
		        System.Int64 local33 = 1

		        list3..ctor(local33) //(Int32 capacity)

		        list3.Add()
		    endif
            

		    System.Single single = ChunkPerformanceTester.ApproximateTestTime(distBetweenSamples, local33) //(Single distBetweenSamples, Int32 numChunks)
		    System.Single local36 = single / 60
		    ulong local38 = 0
		    System.Int64 local39 = 4
		    System.Object[] local40 = new System.Object[4]

		    if (local40 == 0)
                goto INSN_180DC6634
            endif

		    if (local40 == 0)
                goto INSN_180DC6811
            endif

		    INSN_180DC6634:
		    local40[0] = local40

		    if (local41 == 0)
                goto INSN_180DC6682
            endif

		    if (local41 == 0)
                goto INSN_180DC6831
            endif

		    INSN_180DC6682:
		    local40[1] = local41

		    if (local42 == 0)
                goto INSN_180DC670D
            endif

		    if (local42 == 0)
                goto INSN_180DC6851
            endif

		    INSN_180DC670D:
		    local40[2] = local42
		    System.Single local43 = local36 * 100

		    if (local44 == 0)
                goto INSN_180DC6767
            endif

		    if (local44 == 0)
                goto INSN_180DC6871
            endif

		    INSN_180DC6767:
		    local40[3] = local44

		    System.String string = System.String.Format("Started a Chunk Performance Test with sample interval {0} for {1} chunks. Approximated test length is {2} minutes and {3} seconds", local40) //(String format, Object[] args)

		    Engine.Console.StunConsole.Write(string) //(String message)

		    ChunkPerformanceTester.RunTest(list3, distBetweenSamples) //(List`1 chunkCoordinates, Single distBetweenSamples)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180DC67FA:

		    INSN_180DC6811:

		    INSN_180DC6831:

		    INSN_180DC6851:

		    INSN_180DC6871:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__2_0(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__2_0_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__2_0_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__2_0_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__2_0_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0>(local7, <><OnCreateConsoleCommands>b__2_0_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__2_2(Engine.Console.ArgumentSuggestionCollection collection)
		System.Func`2<ProjectM.Network.User,System.Boolean> <>9__2_7 = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9__2_7

		if (<>9__2_7 == 0)
		    ProjectM.ClientAdminConsoleCommandSystem/<>c <>c = ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9
		    System.Func`2<ProjectM.Network.User,System.Boolean> func = new System.Func`2<ProjectM.Network.User,System.Boolean>()

		    func..ctor(<>c, {'<OnCreateConsoleCommands>b__2_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9 = func
		endif
        

		this.SuggestCharacterNames(collection, <>9__2_7) //(ArgumentSuggestionCollection suggestionCollection, Func`2 filter)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__2_3(Engine.Console.ArgumentSuggestionCollection collection)
		ulong local3 = 0

		this.SuggestCharacterNames(collection, local3) //(ArgumentSuggestionCollection suggestionCollection, Func`2 filter)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__2_4(System.Boolean includeDisconnected)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		Unity.Entities.World world = base.World

		ProjectM.ConsoleShared.AppendUsers(world, stringBuilder, includeDisconnected) //(World serverWorld, StringBuilder sb, Boolean includeDisconnected)

		System.String string = stringBuilder.ToString()

		Engine.Console.StunConsole.Write(string) //(String message)
		System.String[] local9 = new System.String[1]
		ulong local10 = 0

		System.String newLine = System.Environment.NewLine

		if (newLine != 0)

		    if (newLine == 0)
                goto INSN_180DC737E
            endif
		endif
        
		local9[0] = newLine
		System.Int32 1 = 1

		System.String[] stringArray = string.Split(local9, 1) //(String[] separator, StringSplitOptions options)
		ulong local14 = 0
		System.Int32 length = stringArray.Length

		if (local14 >= length)
            goto INSN_180DC7337
        endif
		System.String string2 = stringArray[local14]

		Unity.Entities.World world2 = base.World

		Unity.Entities.EntityManager entityManager = world2.EntityManager

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(entityManager, string2) //(EntityManager entityManager, String message)
		local14 += 1

		INSN_180DC7337:

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_180DC737E:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Allowed_LambdaJob0_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant48 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Allowed_LambdaJob0", {'constant48' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Allowed_LambdaJob0_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 1
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local26[0] = componentType3
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>SuggestCharacterNames_LambdaJob0_entityQuery = constant64
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local32 = 0
		ulong local33 = 0
		System.Int32 constant70 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SuggestCharacterNames_LambdaJob0", {'constant70' (constant value of type System.UInt16)}, local32, local33) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SuggestCharacterNames_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local35 = 1
		Unity.Entities.EntityQueryDesc[] local36 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local36[0] = entityQueryDesc3
		System.Int64 local39 = 1
		Unity.Entities.ComponentType[] local40 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local40[0] = componentType4
		entityQueryDesc3.All = local40

		[instruction error - managed method being called is null]
		ulong local43 = 0
		ulong local44 = 0
		System.Int32 constant87 = 1
		this.<>AuthUser_LambdaJob0_entityQuery = constant86

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AuthUser_LambdaJob0", {'constant87' (constant value of type System.UInt16)}, local43, local44) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AuthUser_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local46 = 1
		Unity.Entities.EntityQueryDesc[] local47 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local47[0] = entityQueryDesc4
		System.Int64 local50 = 1
		Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local51[0] = componentType5
		entityQueryDesc4.All = local51

		[instruction error - managed method being called is null]
		this.<><OnCreateConsoleCommands>b__2_0_LambdaJob0_entityQuery = constant104
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local56 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local56, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local57 = 0
		ulong local58 = 0
		System.Int32 constant110 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__2_0_LambdaJob0", {'constant110' (constant value of type System.UInt16)}, local57, local58) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__2_0_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local60 = 1
		Unity.Entities.ComponentType[] local61 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local61[0] = componentType6

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_0 = constant118
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAllowed_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSuggestCharacterNames_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAuthUser_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__2_0_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_00000035$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


