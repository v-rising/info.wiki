Type: PlayerTeleportCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void Initialize()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._SyncedServerDebugSettingsAccessor = constant12

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		ulong local7 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[3]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ChunkWaypoint' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local9[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'NetworkId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[2] = componentType3

		[instruction error - managed method being called is null]
		ProjectM.InputSystem _InputSystem = this._InputSystem
		this._ChunkWaypointQuery = constant32

		Unity.Entities.World world2 = base.World
		ulong local26 = 0

		_InputSystem.AddInputContext(this, world2, local26) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void OnCreateConsoleCommands()
		System.Action`4<System.String,System.String,System.Single,System.Single> action = new System.Action`4<System.String,System.String,System.Single,System.Single>()

		action..ctor(this, {'TeleportCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local2 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("teleport", "Teleport something to a somewhere.", action) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand.SetArgumentInfo<System.String>()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action2 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action2..ctor(this, {'<OnCreateConsoleCommands>b__6_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local12 = 0

		defaultConsoleCommand.SetCustomArgumentHandling_Dynamic(local12, action2) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Int32 1 = 1

		defaultConsoleCommand.SetArgumentInfo<System.String>()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action3 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action3..ctor(this, {'<OnCreateConsoleCommands>b__6_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Int32 1 = 1

		defaultConsoleCommand.SetCustomArgumentHandling_Dynamic(1, action3) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Int32 2 = 2
		ulong local20 = 0

		defaultConsoleCommand.SetArgumentInfo<System.Single>()
		System.Int32 3 = 3

		defaultConsoleCommand.SetArgumentInfo<System.Single>()
		 += 8
		ChunkPerformanceTester.TestRunner = defaultConsoleCommand
		System.Action action4 = new System.Action()

		action4..ctor(this, {'PlayerTeleportCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = base.RegisterCommand("PlayerTeleport", "Teleport player to mouse cursor position", action4) //(String command, String commandDescription, Action commandDelegate)
		System.Action action5 = new System.Action()

		action5..ctor(this, {'GatherAllPlayersCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand3 = base.RegisterCommand("GatherAllPlayers", "Teleports all players to mouse cursor position", action5) //(String command, String commandDescription, Action commandDelegate)
		System.Action action6 = new System.Action()

		action6..ctor(this, {'GatherAllPlayersExceptMeCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand4 = base.RegisterCommand("GatherAllPlayersExceptMe", "Teleports all players, except you, to mouse cursor position", action6) //(String command, String commandDescription, Action commandDelegate)
		System.Action action7 = new System.Action()

		action7..ctor(this, {'GatherAllAlliesCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand5 = base.RegisterCommand("GatherAllAllies", "Teleports all allies to mouse cursor position", action7) //(String command, String commandDescription, Action commandDelegate)
		System.Action action8 = new System.Action()

		action8..ctor(this, {'GatherAllAlliesExceptMeCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand6 = base.RegisterCommand("GatherAllAlliesExceptMe", "Teleports all allies, except you, to mouse cursor position", action8) //(String command, String commandDescription, Action commandDelegate)
		System.Action action9 = new System.Action()

		action9..ctor(this, {'GatherAllNonAlliesCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand7 = base.RegisterCommand("GatherAllNonAllies", "Teleports all non allies to mouse cursor position", action9) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.String> action10 = new System.Action`1<System.String>()

		action10..ctor(this, {'TeleportPlayerToChunkCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand8 = base.RegisterCommand("TeleportToChunk", "Teleport player to chunk coordinate", action10) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action11 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action11..ctor(this, {'<OnCreateConsoleCommands>b__6_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local49 = 0

		defaultConsoleCommand8.SetCustomArgumentHandling_Dynamic(local49, action11) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.String> action12 = new System.Action`1<System.String>()

		action12..ctor(this, {'TeleportToChunkWaypoint' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand9 = base.RegisterCommand("TeleportToChunkWaypoint", "Teleport to Chunk Waypoint", action12) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action13 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action13..ctor(this, {'<OnCreateConsoleCommands>b__6_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local54 = 0

		defaultConsoleCommand9.SetCustomArgumentHandling_Dynamic(local54, action13) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action action14 = new System.Action()

		action14..ctor(this, {'TeleportToNether' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand10 = base.RegisterCommand("TeleportToNether", "Teleport to Nether", action14) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.String> action15 = new System.Action`1<System.String>()

		action15..ctor(this, {'TeleportToPlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand11 = base.RegisterCommand("TeleportToPlayer", "Teleport to Player location", action15) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand11.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action16 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action16..ctor(this, {'<OnCreateConsoleCommands>b__6_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local65 = 0

		defaultConsoleCommand11.SetCustomArgumentHandling_Dynamic(local65, action16) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.String> action17 = new System.Action`1<System.String>()

		action17..ctor(this, {'TeleportPlayerToMe' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand12 = base.RegisterCommand("TeleportPlayerToMe", "Teleport a Player to your location", action17) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand12.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action18 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action18..ctor(this, {'<OnCreateConsoleCommands>b__6_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local73 = 0

		defaultConsoleCommand12.SetCustomArgumentHandling_Dynamic(local73, action18) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.String> action19 = new System.Action`1<System.String>()

		action19..ctor(this, {'TeleportPlayerToMousePosition' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand13 = base.RegisterCommand("TeleportPlayerToMousePosition", "Teleport a Player to current mouse cursor position", action19) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand13.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action20 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action20..ctor(this, {'<OnCreateConsoleCommands>b__6_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local81 = 0

		defaultConsoleCommand13.SetCustomArgumentHandling_Dynamic(local81, action20) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void OnDestroyConsoleCommands()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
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

		        .ScheduleTimeInitialize(this, local3) //(PlayerTeleportCommandSystem componentSystem, <>c__DisplayClass8_0& displayClass)

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>Allowed_LambdaJob0_entityQuery = this.<>Allowed_LambdaJob0_entityQuery
		        ulong local15 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>Allowed_LambdaJob0_profilerMarker = this.<>Allowed_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0>(local11, <>Allowed_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		        if (constant23 != 0)
                    goto INSN_182A50F07
                endif

		        [instruction error - managed method being called is null]
		    endif
            
		    return local3

		    INSN_182A50F07:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportCommand(System.String who, System.String where, System.Single worldPosX, System.Single worldPosY)
		ulong local5 = 0
		ulong local7 = 0

		System.Boolean boolean = System.Enum.TryParse<ProjectM.Network.TeleportDebugEvent/TeleportTarget>()

		if (boolean == False)

		    System.Boolean boolean2 = who.StartsWith("user:") //(String value)

		    if (boolean2 == False)
                goto INSN_182A53201
            endif

		    System.String string = who.Replace("user:", "") //(String oldValue, String newValue)

		    System.Boolean boolean3 = this.TryGetUserNetworkIdByCharacterName()

		    if (boolean3 == False)
                goto INSN_182A531D9
            endif
		endif
        

		System.Boolean boolean4 = System.Enum.TryParse<ProjectM.Network.TeleportDebugEvent/TeleportLocation>()

		if (boolean4 != False)
            goto INSN_182A53315
        endif

		System.Boolean boolean5 = where.StartsWith("user:") //(String value)

		if (boolean5 != False)
            goto INSN_182A533EA
        endif

		System.Boolean boolean6 = where.StartsWith("chunk:") //(String value)

		if (boolean6 != False)
            goto INSN_182A53379
        endif

		System.Boolean boolean7 = where.StartsWith("waypoint:") //(String value)

		if (boolean7 != False)
            goto INSN_182A53214
        endif

		INSN_182A531D9:

		System.String string2 = System.String.Concat("^rUnknown characterName: ", who, " as who argument in teleport command.") //(String str0, String str1, String str2)

		ProjectM.PlayerTeleportCommandSystem.LogError(string2) //(String message)

		INSN_182A53201:

		ProjectM.PlayerTeleportCommandSystem.LogError("^rUnknown who argument in teleport command.") //(String message)

		INSN_182A53214:

		System.String string3 = where.Replace("waypoint:", "") //(String oldValue, String newValue)

		System.Boolean boolean8 = ProjectM.PlayerTeleportCommandSystem.TryParseTerrainChunk()

		if (boolean8 == False)
            goto INSN_182A53363
        endif

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = string3.ToComponentDataArray<Unity.Transforms.Translation>()

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray2 = string3.ToComponentDataArray<ProjectM.Network.NetworkId>()

		if ( <= local5)
            goto INSN_182A532F5
        endif

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		[instruction error - managed method being called is null]

		if (terrainChunk != 0)
            goto INSN_182A532DF
        endif
		local5 += 1
		local5 += 12

		INSN_182A532DF:

		INSN_182A532F5:
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		INSN_182A53315:

		if (local41 == 2)
            goto INSN_182A5343C
        endif

		if (local41 != 3)
            goto INSN_182A5344B
        endif

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld(local5) //(float2 tile)

		INSN_182A53363:

		INSN_182A53379:

		System.String string4 = .Replace("chunk:", "") //(String oldValue, String newValue)

		System.Boolean boolean9 = ProjectM.PlayerTeleportCommandSystem.TryParseTerrainChunk()

		if (boolean9 == False)
            goto INSN_182A533D4
        endif

		Unity.Mathematics.float2 worldCenter = string4.GetWorldCenter()

		INSN_182A533D4:

		INSN_182A533EA:

		System.String string5 = .Replace("user:", "") //(String oldValue, String newValue)

		System.Boolean boolean10 = this.TryGetUserNetworkIdByCharacterName()

		if (boolean10 == False)
            goto INSN_182A5342D
        endif

		INSN_182A5342D:

		INSN_182A5343C:

		INSN_182A5344B:
		ulong local54 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.TeleportDebugEvent>(entityManager, local54) //(EntityManager entityManager, T eventData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static System.Void LogError(System.String message)

		UnityEngine.Debug.LogError(message) //(Object message)

		Engine.Console.StunConsole.Write(message) //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportToPlayer(System.String userName)

		System.Boolean boolean = this.TryGetUserNetworkIdByCharacterName()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.TeleportToPlayerLocationDebugEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportPlayerToMe(System.String userName)

		System.Boolean boolean = this.TryGetUserNetworkIdByCharacterName()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.TeleportToPlayerLocationDebugEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportPlayerToMousePosition(System.String userName)

		System.Boolean boolean = this.TryGetUserNetworkIdByCharacterName()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    System.Single single = this._MousePosition.y

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.TeleportPlayerToLocationDebugEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Boolean TryGetUserNetworkIdByCharacterName(System.String characterName, ProjectM.Network.NetworkId& networkIdOut)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this, local4) //(PlayerTeleportCommandSystem componentSystem, <>c__DisplayClass14_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery = this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker = this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>(local8, <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant16 == 0)

		    [instruction error - managed method being called is null]
		    return local4
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void ChunkTeleport_Suggestions(Engine.Console.ArgumentSuggestionCollection suggestionCollection, System.String prefix)
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = _TerrainManager._TerrainChunkMetadatas
		System.Int32 3 = 3

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()
		Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Terrain.TerrainChunkMetadata componentData = this.GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()

		    [instruction error - managed method being called is null]

		    System.String string = .ToString()

		    [instruction error - managed method being called is null]

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat(prefix, string, ",", string2) //(String str0, String str1, String str2, String str3)

		    suggestionCollection.AddSuggestion(string3) //(String suggestion)
		    local4 += 1
		    local4 += 8

		    System.Int32 length2 = .Length
		endif
        

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void WaypointTeleport_Suggestions(Engine.Console.ArgumentSuggestionCollection suggestionCollection, System.String prefix)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .ToComponentDataArray<Unity.Transforms.Translation>()

		if (nativeArray > 0)

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		    ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = _TerrainManager._TerrainChunkMetadatas

		    System.Boolean boolean = .TryGetValue(terrainChunk, local3) //(TKey key, TValue& item)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.Terrain.TerrainChunkMetadata componentData = this.GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()

		        [instruction error - managed method being called is null]

		        System.String string = .ToString()

		        [instruction error - managed method being called is null]

		        System.String string2 = .ToString()

		        System.String string3 = System.String.Concat(prefix, string, ",", string2) //(String str0, String str1, String str2, String str3)

		        suggestionCollection.AddSuggestion(string3) //(String suggestion)
		    endif
            
		    local3 += 1
		    local3 += 12
		endif
        
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportToChunkWaypoint(System.String coordinate)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = ProjectM.PlayerTeleportCommandSystem.TryParseTerrainChunk(coordinate, local3) //(String coordinate, TerrainChunk& terrainChunk)

		if (boolean != False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .ToComponentDataArray<Unity.Transforms.Translation>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray2 = .ToComponentDataArray<ProjectM.Network.NetworkId>()

		    if ( > local3)

		        ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		        [instruction error - managed method being called is null]

		        if (terrainChunk == 0)
		            local3 += 1
		            local3 += 12
		        else

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent>()
		        endif
                
		    endif
            
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		    return
		endif
        

		Engine.Console.StunConsole.Write("^eInvalid target chunk. See the suggestions for the command.") //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportToNether()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void PlayerTeleportCommand()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single single = this._MousePosition.y

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void GatherAllPlayersCommand()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single single = this._MousePosition.y

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void GatherAllPlayersExceptMeCommand()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single single = this._MousePosition.y

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void GatherAllAlliesCommand()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single single = this._MousePosition.y

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void GatherAllAlliesExceptMeCommand()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single single = this._MousePosition.y

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void GatherAllNonAlliesCommand()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single single = this._MousePosition.y

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void TeleportPlayerToChunkCommand(System.String coordinate)

		System.Boolean boolean = ProjectM.PlayerTeleportCommandSystem.TryParseTerrainChunk()

		if (boolean != False)

		    Unity.Mathematics.float2 worldCenter = .GetWorldCenter()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>()
		    return
		endif
        

		Engine.Console.StunConsole.Write("^eInvalid target chunk. See the suggestions for the command.") //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static System.Boolean TryParseTerrainChunk(System.String coordinate, ProjectM.Terrain.TerrainChunk& terrainChunk)
		ulong local2 = 0
		terrainChunk.ChunkCoordinate = local2

		[instruction error - managed method being called is null]

		if (local2 == 0)

		    System.Int32 int32 = coordinate.IndexOf("-") //(String value)

		    if (int32 != -1)
		        ulong local9 = 0

		        System.String string = coordinate.Substring(local9, int32) //(Int32 startIndex, Int32 length)
		    endif
            

		    System.String string2 = coordinate.Trim()

		    System.Int32 int322 = string2.IndexOf({'44' (constant value of type System.Char)}) //(Char value)

		    if (int322 == -1)
                goto INSN_182A53D39
            endif
		    ulong local16 = 0

		    System.String string3 = string2.Substring(local16, int322) //(Int32 startIndex, Int32 length)
		    System.Int32 local18 = int322 + 1

		    System.String string4 = string2.Substring(local18) //(Int32 startIndex)

		    System.String string5 = string3.Trim()

		    System.String string6 = string4.Trim()

		    System.Boolean boolean = System.Int32.TryParse()

		    if (boolean == False)
                goto INSN_182A53D39
            endif

		    System.Boolean boolean2 = System.Int32.TryParse()

		    if (boolean2 == False)
                goto INSN_182A53D39
            endif

		    [instruction error - managed method being called is null]
		    terrainChunk.ChunkCoordinate = local30
		    return True
		endif
        
		ulong local31 = 0
		return local31
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		System.Single single = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPosition = inputState.MouseWorldPosition
		this._MousePosition.y = single
		this._MousePosition = mouseWorldPosition
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_0(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TeleportTarget' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		System.Int32 length = names.Length

		if (local4 < length)
		    System.String string = names[local4]

		    System.Boolean boolean = System.String.Equals(string, "User") //(String a, String b)

		    if (boolean == False)

		        suggestions.AddSuggestion(string) //(String suggestion)
		    endif
            
		    local4 += 1
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local16 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__6_0_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__6_0_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_0_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__6_0_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__6_0_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_0_LambdaJob0>(local16, <><OnCreateConsoleCommands>b__6_0_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local16) //(IntPtr markerPtr)

		if (constant31 != 0)
            goto INSN_182A53FC9
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_182A53FC9:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_1(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TeleportLocation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		System.Int32 length = names.Length

		if (local4 < length)
		    System.String string = names[local4]

		    System.Boolean boolean = System.String.Equals(string, "User") //(String a, String b)

		    if (boolean == False)

		        System.Boolean boolean2 = System.String.Equals(string, "Chunk") //(String a, String b)

		        if (boolean2 == False)

		            System.Boolean boolean3 = System.String.Equals(string, "Waypoint") //(String a, String b)

		            if (boolean3 == False)

		                System.Boolean boolean4 = System.String.Equals(string, "WorldPosition") //(String a, String b)

		                if (boolean4 == False)

		                    System.Boolean boolean5 = System.String.Equals(string, "TilePosition") //(String a, String b)

		                    if (boolean5 == False)

		                        suggestions.AddSuggestion(string) //(String suggestion)
		                        local4 += 1
		                    endif
                            

		                    suggestions.AddSuggestion(string, "Write the tile position as two integers after this argument.") //(String suggestion, String customDescription)
		                    local4 += 1
		                endif
                        

		                suggestions.AddSuggestion(string, "Write the world position as two floats after this argument.") //(String suggestion, String customDescription)
		            endif
                    
		            local4 += 1
		        endif
                

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local26 = 0

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__6_1_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__6_1_LambdaJob0_entityQuery
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__6_1_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__6_1_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0>(local26, <><OnCreateConsoleCommands>b__6_1_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local26) //(IntPtr markerPtr)

		        if (constant51 != 0)
                    goto INSN_182A543AC
                endif

		        [instruction error - managed method being called is null]

		        .ChunkTeleport_Suggestions(suggestions, "chunk:") //(ArgumentSuggestionCollection suggestionCollection, String prefix)

		        .WaypointTeleport_Suggestions(suggestions, "waypoint:") //(ArgumentSuggestionCollection suggestionCollection, String prefix)
		        return
		        throw new System.NullReferenceException()

		        INSN_182A543AC:



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_2(Engine.Console.ArgumentSuggestionCollection suggestions)

		this.ChunkTeleport_Suggestions(suggestions, "") //(ArgumentSuggestionCollection suggestionCollection, String prefix)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_3(Engine.Console.ArgumentSuggestionCollection suggestions)

		this.WaypointTeleport_Suggestions(suggestions, "") //(ArgumentSuggestionCollection suggestionCollection, String prefix)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_4(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__6_4_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__6_4_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_4_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__6_4_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__6_4_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_4_LambdaJob0>(local7, <><OnCreateConsoleCommands>b__6_4_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_5(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__6_5_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__6_5_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_5_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__6_5_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__6_5_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_5_LambdaJob0>(local7, <><OnCreateConsoleCommands>b__6_5_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	System.Void <OnCreateConsoleCommands>b__6_6(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__6_6_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__6_6_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_6_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__6_6_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__6_6_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_6_LambdaJob0>(local7, <><OnCreateConsoleCommands>b__6_6_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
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
		this.<>Allowed_LambdaJob0_entityQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant57 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Allowed_LambdaJob0", {'constant57' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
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
		this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery = constant73
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local32 = 0
		ulong local33 = 0
		System.Int32 constant79 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryGetUserNetworkIdByCharacterName_LambdaJob0", {'constant79' (constant value of type System.UInt16)}, local32, local33) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker = intPtr2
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
		this.<><OnCreateConsoleCommands>b__6_0_LambdaJob0_entityQuery = constant95
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local45 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local45, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_0_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local46 = 0
		ulong local47 = 0
		System.Int32 constant101 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__6_0_LambdaJob0", {'constant101' (constant value of type System.UInt16)}, local46, local47) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__6_0_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local49 = 1
		Unity.Entities.EntityQueryDesc[] local50 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local50[0] = entityQueryDesc4
		System.Int64 local53 = 1
		Unity.Entities.ComponentType[] local54 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local54[0] = componentType5
		entityQueryDesc4.All = local54

		[instruction error - managed method being called is null]
		this.<><OnCreateConsoleCommands>b__6_1_LambdaJob0_entityQuery = constant117
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local59 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local59, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_1_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local60 = 0
		ulong local61 = 0
		System.Int32 constant123 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__6_1_LambdaJob0", {'constant123' (constant value of type System.UInt16)}, local60, local61) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__6_1_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local63 = 1
		Unity.Entities.EntityQueryDesc[] local64 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local64[0] = entityQueryDesc5
		System.Int64 local67 = 1
		Unity.Entities.ComponentType[] local68 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local68[0] = componentType6
		entityQueryDesc5.All = local68

		[instruction error - managed method being called is null]
		this.<><OnCreateConsoleCommands>b__6_4_LambdaJob0_entityQuery = constant139
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local73 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local73, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_4_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local74 = 0
		ulong local75 = 0
		System.Int32 constant145 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__6_4_LambdaJob0", {'constant145' (constant value of type System.UInt16)}, local74, local75) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__6_4_LambdaJob0_profilerMarker = intPtr5
		System.Int64 local77 = 1
		Unity.Entities.EntityQueryDesc[] local78 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local78[0] = entityQueryDesc6
		System.Int64 local81 = 1
		Unity.Entities.ComponentType[] local82 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local82[0] = componentType7
		entityQueryDesc6.All = local82

		[instruction error - managed method being called is null]
		this.<><OnCreateConsoleCommands>b__6_5_LambdaJob0_entityQuery = constant161
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local87 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local87, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_5_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local88 = 0
		ulong local89 = 0
		System.Int32 constant167 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__6_5_LambdaJob0", {'constant167' (constant value of type System.UInt16)}, local88, local89) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__6_5_LambdaJob0_profilerMarker = intPtr6
		System.Int64 local91 = 1
		Unity.Entities.EntityQueryDesc[] local92 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local92[0] = entityQueryDesc7
		System.Int64 local95 = 1
		Unity.Entities.ComponentType[] local96 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local96[0] = componentType8
		entityQueryDesc7.All = local96

		[instruction error - managed method being called is null]
		this.<><OnCreateConsoleCommands>b__6_6_LambdaJob0_entityQuery = constant183
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local101 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local101, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayerTeleportCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__6_6_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local102 = 0
		ulong local103 = 0
		System.Int32 constant189 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__6_6_LambdaJob0", {'constant189' (constant value of type System.UInt16)}, local102, local103) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__6_6_LambdaJob0_profilerMarker = intPtr7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_0_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_1_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_4_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_5_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__6_6_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.PlayerTeleportCommandSystem
	static System.Void Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_000001D0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


