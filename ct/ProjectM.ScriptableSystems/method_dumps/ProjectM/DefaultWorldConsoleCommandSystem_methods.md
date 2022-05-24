Type: DefaultWorldConsoleCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void OnCreateConsoleCommands()
		ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass4_0 enumeratorInstance = new ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass4_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.ClientWorldManager existingSystem = world.GetExistingSystem<ProjectM.ClientWorldManager>()
		this._ClientWorldManager = existingSystem
		System.Action`2<System.Int32,System.Int32> <>9__4_0 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__4_0

		if (<>9__4_0 == 0)
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		    System.Action`2<System.Int32,System.Int32> action = new System.Action`2<System.Int32,System.Int32>()

		    action..ctor(<>c, {'<OnCreateConsoleCommands>b__4_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = action
		endif
        
		ulong local9 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("setresolution", "", <>9__4_0) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`3<System.String,System.UInt16,System.String> action2 = new System.Action`3<System.String,System.UInt16,System.String>()

		action2..ctor(this, {'DoConnect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = base.RegisterCommand("Connect", "Connects to a server.", action2) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand2.SetArgumentInfo<System.String>()
		System.Int32 1 = 1
		System.Int64 local18 = 0x2694

		defaultConsoleCommand2.SetArgumentInfo<System.UInt16>()
		System.Int32 2 = 2

		defaultConsoleCommand2.SetArgumentInfo<System.String>()
		System.Action action3 = new System.Action()

		action3..ctor(this, {'Reconnect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand3 = base.RegisterCommand("Reconnect", "Reconnects to the server.", action3) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Int32> action4 = new System.Action`1<System.Int32>()

		action4..ctor(this, {'JobThreads' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand4 = base.RegisterCommand("JobThreads", "Set or get the number of job threads used by the unity job system.", action4) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand4.SetArgumentInfo<System.Int32>()
		System.Action action5 = new System.Action()
		ulong local38 = 0

		action5..ctor(local38, {'OpenLogsFolder' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand5 = base.RegisterCommand("OpenLogsFolder", "Open the folder for log files", action5) //(String command, String commandDescription, Action commandDelegate)
		System.Action action6 = new System.Action()
		ulong local42 = 0

		action6..ctor(local42, {'OpenCrashDumpFolder' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand6 = base.RegisterCommand("OpenCrashDumpFolder", "Open the folder for crash dumps", action6) //(String command, String commandDescription, Action commandDelegate)
		System.Action`3<System.String,System.Int32,System.Boolean> action7 = new System.Action`3<System.String,System.Int32,System.Boolean>()

		action7..ctor(this, {'DumpArchetypeInformationCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand7 = base.RegisterCommand("DumpArchetypeInformation", "Dumps the archetype information to the log and to a file.", action7) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand7.SetArgumentInfo<System.String>()
		ulong local52 = 0

		defaultConsoleCommand7.AddSuggestion(local52, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local54 = 0

		defaultConsoleCommand7.AddSuggestion(local54, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local56 = 0

		defaultConsoleCommand7.AddSuggestion(local56, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Int32 1 = 1

		defaultConsoleCommand7.SetArgumentInfo<System.Int32>()
		System.Int32 2 = 2

		defaultConsoleCommand7.SetArgumentInfo<System.Boolean>()
		System.Action`1<System.String> action8 = new System.Action`1<System.String>()

		action8..ctor(this, {'DumpDynamicBufferMemoryFootprintsCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand8 = base.RegisterCommand("DumpDynamicBufferMemoryInfo", "Dumps the dynamic buffers memory footprint.", action8) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand8.SetArgumentInfo<System.String>()
		ulong local71 = 0

		defaultConsoleCommand8.AddSuggestion(local71, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local73 = 0

		defaultConsoleCommand8.AddSuggestion(local73, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local75 = 0

		defaultConsoleCommand8.AddSuggestion(local75, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Action`1<System.String> action9 = new System.Action`1<System.String>()

		action9..ctor(this, {'DumpBlobAssetMemoryFootprintsCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand9 = base.RegisterCommand("DumpBlobAssetMemoryInfo", "Dumps the blob assets memory footprint.", action9) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand9.SetArgumentInfo<System.String>()
		ulong local84 = 0

		defaultConsoleCommand9.AddSuggestion(local84, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local86 = 0

		defaultConsoleCommand9.AddSuggestion(local86, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local88 = 0

		defaultConsoleCommand9.AddSuggestion(local88, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Action`1<System.String> action10 = new System.Action`1<System.String>()

		action10..ctor(this, {'DumpComponentMemoryFootprintsCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand10 = base.RegisterCommand("DumpComponentMemoryInfo", "Dumps the component memory footprint.", action10) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand10.SetArgumentInfo<System.String>()
		ulong local97 = 0

		defaultConsoleCommand10.AddSuggestion(local97, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local99 = 0

		defaultConsoleCommand10.AddSuggestion(local99, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local101 = 0

		defaultConsoleCommand10.AddSuggestion(local101, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Action`2<System.String,System.Boolean> action11 = new System.Action`2<System.String,System.Boolean>()

		action11..ctor(this, {'DumpChunkFragmentationCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand11 = base.RegisterCommand("DumpChunkFragmentation", "Dumps the fragmentation state of the chunks..", action11) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand11.SetArgumentInfo<System.String>()
		ulong local110 = 0

		defaultConsoleCommand11.AddSuggestion(local110, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local112 = 0

		defaultConsoleCommand11.AddSuggestion(local112, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local114 = 0

		defaultConsoleCommand11.AddSuggestion(local114, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Int32 1 = 1

		defaultConsoleCommand11.SetArgumentInfo<System.Boolean>()
		System.Action`1<System.String> action12 = new System.Action`1<System.String>()

		action12..ctor(this, {'DumpEntityQueries' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand12 = base.RegisterCommand("DumpEntityQueries", "Dumps all the entity queries in a world.", action12) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand12.SetArgumentInfo<System.String>()
		ulong local126 = 0

		defaultConsoleCommand12.AddSuggestion(local126, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local128 = 0

		defaultConsoleCommand12.AddSuggestion(local128, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local130 = 0

		defaultConsoleCommand12.AddSuggestion(local130, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Action`2<System.String,System.Boolean> action13 = new System.Action`2<System.String,System.Boolean>()

		action13..ctor(this, {'DumpSystemMemory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand13 = base.RegisterCommand("DumpSystemMemory", "", action13) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand13.SetArgumentInfo<System.String>()
		ulong local139 = 0

		defaultConsoleCommand13.AddSuggestion(local139, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local141 = 0

		defaultConsoleCommand13.AddSuggestion(local141, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local143 = 0

		defaultConsoleCommand13.AddSuggestion(local143, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Int32 1 = 1

		defaultConsoleCommand13.SetArgumentInfo<System.Boolean>()
		System.Action`3<System.String,System.Boolean,System.Boolean> action14 = new System.Action`3<System.String,System.Boolean,System.Boolean>()

		action14..ctor(this, {'DumpQueryArchetypes' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand14 = base.RegisterCommand("DumpQueryArchetypes", "", action14) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand14.SetArgumentInfo<System.String>()
		ulong local155 = 0

		defaultConsoleCommand14.AddSuggestion(local155, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local157 = 0

		defaultConsoleCommand14.AddSuggestion(local157, "client") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local159 = 0

		defaultConsoleCommand14.AddSuggestion(local159, "server") //(Int32 argumentIndex, String argumentSuggestion)
		System.Int32 1 = 1

		defaultConsoleCommand14.SetArgumentInfo<System.Boolean>()
		System.Int32 2 = 2

		defaultConsoleCommand14.SetArgumentInfo<System.Boolean>()
		System.Action`1<System.String> action15 = new System.Action`1<System.String>()

		action15..ctor(this, {'DumpEverything' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand15 = base.RegisterCommand("DumpEverything", "", action15) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand15.SetArgumentInfo<System.String>()
		ulong local175 = 0

		defaultConsoleCommand15.AddSuggestion(local175, "both") //(Int32 argumentIndex, String argumentSuggestion)
		ulong local177 = 0

		defaultConsoleCommand15.AddSuggestion(local177, "client") //(Int32 argumentIndex, String argumentSuggestion)



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Boolean Allowed()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.String GetLocalAppDataPath()
		System.Int32 26 = 26

		System.String folderPath = System.Environment.GetFolderPath(26) //(SpecialFolder folder)
		return folderPath



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void OpenLogsFolder()
		ulong local1 = 0

		ProjectM.DefaultWorldConsoleCommandSystem.OpenLogsFolder(local1) //(String fileToSelect)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void OpenLogsFolder(System.String fileToSelect)

		if (fileToSelect != 0)
		    System.String logsFolderPath = ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath

		    System.String string = System.IO.Path.Combine(logsFolderPath, fileToSelect) //(String path1, String path2)

		    System.String string2 = System.String.Concat("/n,/select,"", string, """) //(String str0, String str1, String str2)
		else
		    System.String logsFolderPath2 = ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath

		    System.String string3 = System.String.Concat("/n,"", logsFolderPath2, """) //(String str0, String str1, String str2)
		endif
        

		System.Diagnostics.Process process = System.Diagnostics.Process.Start("explorer.exe", string3) //(String fileName, String arguments)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void OpenCrashDumpFolder()
		System.String crashDumpFolderPath = ProjectM.DefaultWorldConsoleCommandSystem.CrashDumpFolderPath

		System.String string = System.String.Concat("/n,"", crashDumpFolderPath, """) //(String str0, String str1, String str2)

		System.Diagnostics.Process process = System.Diagnostics.Process.Start("explorer.exe", string) //(String fileName, String arguments)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void OpenEditorLogsFolder()
		System.String editorLogsFolderPath = ProjectM.DefaultWorldConsoleCommandSystem.EditorLogsFolderPath

		System.String string = System.String.Concat("/n,"", editorLogsFolderPath, """) //(String str0, String str1, String str2)

		System.Diagnostics.Process process = System.Diagnostics.Process.Start("explorer.exe", string) //(String fileName, String arguments)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DoConnect(System.String address, System.UInt16 port, System.String password)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Byte[] byteArray = System.Convert.FromBase64String(address) //(String s)

		..ctor()
		ulong local8 = 0
		ulong local9 = 0

		..ctor(local4, 3, local9) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.Deserialize()
		  = connectAddress.
		System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		Stunlock.Network.ConnectAddress connectAddress2 = Stunlock.Network.ConnectAddress.Deserialize()
		  = connectAddress2.

		System.UInt16 uInt16 = .ReadUInt16()

		if (uInt16 == constant30)
		    byte0028 = local15
		endif
        

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Parsed Base64 Rich Presence string. Using Address: ", string) //(String str0, String str1)

		Engine.Console.StunConsole.Write(string2) //(String message)
		ulong local24 = 0

		..ctor()
		throw new System.MissingMethodException()

		if (local4 != 0)
            goto INSN_18260CF68
        endif

		if ( != 0)
            goto INSN_18260CEE8
        endif

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean != False)
            goto INSN_18260CE8F
        endif

		System.Boolean boolean2 = System.UInt64.TryParse()

		if (boolean2 != False)
            goto INSN_18260CE7B
        endif

		System.Boolean boolean3 = Stunlock.Network.ConnectAddress.TryParse()

		if (boolean3 != False)
            goto INSN_18260CE5C
        endif

		UnityEngine.Debug.Log("Parse Failed") //(Object message)

		INSN_18260CE5C:

		INSN_18260CE7B:

		Stunlock.Network.ConnectAddress connectAddress3 = Stunlock.Network.ConnectAddress.CreateSteamP2P(local24) //(UInt64 steamID)

		INSN_18260CE8F:

		Stunlock.Network.ConnectAddress connectAddress4 = ProjectM.ConnectAddressUtility.CreateIPv4()
		System.Byte byte00282 = connectAddress4.Address.bytes.byte0028
		  = connectAddress4.

		..ctor()

		if ( == 0)
            goto INSN_18260CF3B
        endif

		INSN_18260CEE8:

		T value = .Value
		  = .
		  = .

		.DoConnect()

		INSN_18260CF3B:
		return

		INSN_18260CF68:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DoConnect(Stunlock.Network.ConnectAddress connectAddress, System.String password)
		ProjectM.ClientWorldManager _ClientWorldManager = this._ClientWorldManager

		_ClientWorldManager.DestroyClientWorlds()
		  = connectAddress.

		..ctor(password) //(String source)

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString512.

		if (_ClientWorldManager == 0)

		    ProjectM.UI.GameHelper.LaunchGame()

		    ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		    ulong local20 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(gameBootstrap, local20) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_18260C999
            endif
		    ProjectM.ClientWorldManager _ClientWorldManager2 = this._ClientWorldManager
		    System.Int64 local24 = 1
		    System.Int32 1 = 1

		    _ClientWorldManager2.BeginCreateClientWorlds(1, local24) //(Int32 numClientWorlds, Boolean canAutoConnect)

		    INSN_18260C999:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void Reconnect()
		ProjectM.ClientWorldManager _ClientWorldManager = this._ClientWorldManager

		System.Int32 clientWorldCount = _ClientWorldManager.ClientWorldCount

		if (clientWorldCount != 0)
		    ProjectM.ClientWorldManager _ClientWorldManager2 = this._ClientWorldManager
		    ProjectM.CustomWorld[] clientWorlds = _ClientWorldManager2.ClientWorlds
		    ProjectM.CustomWorld local6 = clientWorlds[0]
		    Unity.Entities.World world = local6.World

		    ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		    Stunlock.Network.ClientConnectData lastConnectionData = .LastConnectionData
		    System.String password = lastConnectionData.Password
		      = lastConnectionData.
		      = lastConnectionData.

		    existingSystem.Disconnect(True, 3) //(Boolean graceful, ConnectionStatusChangeReason reason)
		    ProjectM.ClientWorldManager _ClientWorldManager3 = this._ClientWorldManager

		    _ClientWorldManager3.DestroyClientWorlds()

		    this.DoConnect()
		    return
		endif
        

		System.Console.Write("^eAttempting to reconnect, but there's nothing to reconnect to.") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void JobThreads(System.Int32 threads)

		if (threads != -1)

		    Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerCount = threads
		    ulong local3 = 0

		    [instruction error - managed method being called is null]

		    UnityEngine.PlayerPrefs.SetInt()
		    ulong local5 = 0

		    UnityEngine.PlayerPrefs.Save()
		endif
        
		ulong local6 = 0

		[instruction error - managed method being called is null]

		System.String string = System.String.Format("Current JobThreads: {0}", "JobWorkerCount") //(String format, Object arg0)

		Engine.Console.StunConsole.Write(string) //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpArchetypeInformationCommand(System.String which, System.Int32 numToPrint, System.Boolean fullInfo)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if ("ServerChunkAnalysis" != 0)

		    this.DumpArchetypeInformationCommand("server", numToPrint, fullInfo) //(String which, Int32 numToPrint, Boolean fullInfo)
		endwhile
        
		goto INSN_18260D060
        

		[instruction error - managed method being called is null]

		Unity.Entities.World world = base.World

		if ("ServerChunkAnalysis" != 0)
            goto INSN_18260D168
        endif

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_18260D20E
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_18260D20E
        endif

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		ProjectM.DefaultWorldConsoleCommandSystem.DumpArchetypeInformation(entityManager, "ServerArchetypeInformation", "Server", numToPrint, fullInfo) //(EntityManager entityManager, String description, String serverOrClient, Int32 numToPrint, Boolean fullInfo)

		INSN_18260D168:

		ProjectM.ClientWorldManager existingSystem2 = entityManager.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		if (activeClientWorld == 0)
            goto INSN_18260D20E
        endif

		Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld

		Unity.Entities.EntityManager entityManager2 = activeClientWorld2.EntityManager

		ProjectM.DefaultWorldConsoleCommandSystem.DumpArchetypeInformation(entityManager2, "ClientArchetypeInformation", "Client", numToPrint, fullInfo) //(EntityManager entityManager, String description, String serverOrClient, Int32 numToPrint, Boolean fullInfo)

		ProjectM.DefaultWorldConsoleCommandSystem.DumpChunkAnalysis(entityManager2, "ClientChunkAnalysis") //(EntityManager entityManager, String description)

		INSN_18260D20E:
		ulong local24 = 0

		System.String tempPath = System.IO.Path.GetTempPath()

		UnityEngine.Application.OpenURL(tempPath) //(String url)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpDynamicBufferMemoryFootprintsCommand(System.String which)

		while (constant1 == 0)

		    System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		    if (boolean != False)

		        this.DumpDynamicBufferMemoryFootprintsCommand("server") //(String which)
		    endwhile
            
		    goto INSN_182611A8C
            

		    System.Boolean boolean2 = System.String.Equals("client", "client") //(String a, String b)

		    Unity.Entities.World world = base.World

		    if (boolean2 != False)
                goto INSN_182611B3E
            endif

		    ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		    if (existingSystem == 0)
                goto INSN_182611B33
            endif

		    Unity.Entities.World serverWorld = existingSystem.ServerWorld

		    if (serverWorld == 0)
                goto INSN_182611B33
            endif

		    Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		    Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		    this.DumpDynamicBufferMemoryFootprints(entityManager) //(EntityManager entityManager)

		    INSN_182611B33:
		    return

		    INSN_182611B3E:

		    ProjectM.ClientWorldManager existingSystem2 = entityManager.GetExistingSystem<ProjectM.ClientWorldManager>()

		    Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		    if (activeClientWorld != 0)

		        Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld
		    endwhile
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpDynamicBufferMemoryFootprints(Unity.Entities.EntityManager entityManager)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> allChunks = .GetAllChunks()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		System.Int32 local9 = entityTypeHandle.m_Length
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData>()
		System.Int64 local11 = 1000

		dictionary..ctor(local11) //(Int32 capacity)

		if ( > local2)

		    System.Int32 chunkEntityCount = .ChunkEntityCount

		    if (chunkEntityCount != 0)

		        [instruction error - managed method being called is null]
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		        if (componentTypes > 0)

		            [instruction error - managed method being called is null]

		            if (constant49 != 0)

		                Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		                if (nativeArray > 0)
		                    System.Void* local24 = nativeArray.m_Buffer

		                    UnsafeEntityManagerUtility.GetLengthAndCapacityFromBuffer()

		                    if (nativeArray == 0)
		                    endif
                            

		                    System.Boolean boolean = dictionary.TryGetValue()

		                    if (boolean != False)
                                goto INSN_182612115
                            endif

		                    System.Type type = Unity.Entities.TypeManager.GetType()
		                    ulong local29 = 0

		                    System.String name = type.Name

		                    System.String fullName = type.FullName

		                    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		                    System.Int32 elementSize = typeInfo.ElementSize

		                    INSN_182612115:

		                    dictionary.set_Item()
		                endif
                        
		                local2 += 1
		            endif
                    
		            local2 += 1
		            local2 += 32
		        endif
                
		        throw new System.MissingMethodException()

		        System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData> values = dictionary.Values
		        System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData>()

		        list..ctor(values) //(IEnumerable`1 collection)
		        System.Int32 _size = list._size

		        if (local2 >= _size)
                    goto INSN_1826122DF
                endif
		        ulong local39 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = list._items
		        T t = _items[local2]
		        System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData> local42 = values * _items

		        list.set_Item()
		        local2 += 1
		        local2 += 56

		        INSN_1826122DF:

		        list.Sort()

		        ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData bufferMemoryData = System.Linq.Enumerable.FirstOrDefault<ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData>()
		        System.Int32 size = bufferMemoryData.Size
		        System.Int64 elementCount = bufferMemoryData.ElementCount

		        System.String string = .ToString("N0") //(String format)
		        System.Int32 m_stringLength = string.m_stringLength
		        System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		        stringBuilder..ctor()

		        System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("[Buffer Memory Analysis]") //(String value)

		        Unity.Entities.World world = .World
		        System.String Name = world.<Name>k__BackingField

		        System.String string2 = System.String.Concat("World: ", Name) //(String str0, String str1)

		        System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)

		        System.String string3 = .ToString("N0") //(String format)

		        System.String string4 = System.String.Concat("Total Allocated Buffer Capacity: ", string3) //(String str0, String str1)

		        System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string4) //(String value)

		        System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine("") //(String value)

		        System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine("[Allocations per Buffer Type]") //(String value)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		        T current = enumerator.current
		          = enumerator.
		          = enumerator.

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_18261267B
                endif

		        System.String string5 = .ToString("N0") //(String format)

		        if (m_stringLength == string5.m_stringLength)
                    goto INSN_182612516
                endif

		        System.String string6 = string5.PadLeft(m_stringLength) //(Int32 totalWidth)

		        INSN_182612516:
		        System.Int64 local80 = 5
		        System.Object[] local81 = new System.Object[5]
		        local81[0] = string6
		        local81[1] = current
		        local81[2] = local74

		        System.String string7 = .ToString("N0") //(String format)
		        local81[3] = string7

		        System.String string8 = .ToString("N0") //(String format)
		        local81[4] = string8

		        System.String string9 = System.String.Format("{0} B - {1} ({2}B). Total Buffers: {3}, Total Elements: {4}", local81) //(String format, Object[] args)

		        System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string9) //(String value)

		        INSN_18261267B:

		        .Dispose()

		        if (local91 != 0)
                    goto INSN_182612826
                endif

		        System.String string10 = stringBuilder.ToString()

		        UnityEngine.Debug.Log(string10) //(Object message)

		        Unity.Entities.World world2 = .World
		        System.String Name2 = world2.<Name>k__BackingField

		        System.String string11 = System.String.Concat("DynamicBufferMemoryFootprintsDump", Name2) //(String str0, String str1)

		        System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string11) //(String name)

		        System.String string12 = stringBuilder.ToString()

		        System.IO.File.WriteAllText(dumpFilePath, string12) //(String path, String contents)

		        System.String string13 = System.String.Concat("Dynamic Memory Footprints dump written to: ", dumpFilePath) //(String str0, String str1)

		        UnityEngine.Debug.Log(string13) //(Object message)
		        ulong local106 = 0

		        System.String tempPath = System.IO.Path.GetTempPath()

		        UnityEngine.Application.OpenURL(tempPath) //(String url)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpBlobAssetMemoryFootprintsCommand(System.String which)

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean != False)

		    this.DumpBlobAssetMemoryFootprintsCommand("server") //(String which)
		endwhile
        
		goto INSN_18260E37C
        

		System.Boolean boolean2 = System.String.Equals("client", "client") //(String a, String b)

		Unity.Entities.World world = base.World

		if (boolean2 != False)
            goto INSN_18260E42E
        endif

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_18260E423
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_18260E423
        endif

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		this.DumpBlobAssetMemoryFootprints(entityManager) //(EntityManager entityManager)

		INSN_18260E423:
		return

		INSN_18260E42E:

		ProjectM.ClientWorldManager existingSystem2 = entityManager.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		if (activeClientWorld != 0)

		    Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpBlobAssetMemoryFootprints(Unity.Entities.EntityManager entityManager)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		ulong local6 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> allChunks = .GetAllChunks()
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData>()
		System.Int64 local11 = 1000

		dictionary..ctor(local11) //(Int32 capacity)
		System.Collections.Generic.HashSet`1<System.Int64> hashSet = new System.Collections.Generic.HashSet`1<System.Int64>()

		hashSet..ctor()
		System.Collections.Generic.HashSet`1<System.Type> hashSet2 = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet2..ctor()
		System.Collections.Generic.HashSet`1<System.Type> hashSet3 = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet3..ctor()
		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BlobField> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BlobField>()

		list..ctor()

		if ( > local3)

		    System.Int32 chunkEntityCount = .ChunkEntityCount

		    if (chunkEntityCount != 0)

		        [instruction error - managed method being called is null]
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		        if (componentTypes > 0)

		            Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		            System.Int32 bufferCapacity = typeInfo.BufferCapacity
		            System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		            System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		            System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		            [instruction error - managed method being called is null]

		            if (typeInfo != 0)

		                [instruction error - managed method being called is null]

		                if (typeInfo == 0)

		                    [instruction error - managed method being called is null]

		                    if (typeInfo == 0)

		                        System.Boolean isManagedComponent = .IsManagedComponent

		                        if (isManagedComponent == False)

		                            list.Clear()

		                            hashSet3.Clear()

		                            System.Type managedType = .GetManagedType()
		                            ulong local38 = 0

		                            .RecursiveFindBlobAssetReferences(managedType, local38, list, hashSet3) //(Type type, Int32 offsetFromBase, List`1 blobFields, HashSet`1 alreadyVisitedTypes)
		                            System.Int64 local39 = 32

		                            if (local3 >= )
                                        goto INSN_18260EF54
                                    endif
		                            ulong local40 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                            T[] _items = list._items

		                            [instruction error - managed method being called is null]

		                            if (_items == 0)

		                                System.Byte* unsafeChunkComponentPtrRO = UnsafeChunkUtility.GetUnsafeChunkComponentPtrRO()

		                                System.Int32 chunkEntityCount2 = .ChunkEntityCount

		                                if (chunkEntityCount2 <= 0)
                                            goto INSN_18260EF16
                                        endif

		                                System.Type managedType2 = .GetManagedType()

		                                System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(managedType2) //(Type type)
		                                System.Int32 local51 = int32 * local3
		                                local51 += constant97
		                                local51 += unsafeChunkComponentPtrRO

		                                [instruction error - managed method being called is null]

		                                [instruction error - managed method being called is null]

		                                System.Boolean boolean = hashSet.Add(local51) //(T item)

		                                if (boolean != False)
		                                    local51 = writeGroupStartIndex

		                                    System.Boolean boolean2 = dictionary.TryGetValue()

		                                    if (boolean2 == False)

		                                        System.String string = ProjectM.DefaultWorldConsoleCommandSystem.<DumpBlobAssetMemoryFootprints>g__GetReadableTypeName|19_0()

		                                        [instruction error - managed method being called is null]
		                                    endif
                                            

		                                    System.Int32 blobSize = Unity.Entities.UnsafeWorldUtility.GetBlobSize()

		                                    dictionary.set_Item()
		                                endif
                                        
		                                local3 += 1

		                                System.Int32 chunkEntityCount3 = .ChunkEntityCount
		                                local3 += 1
		                                local39 += 16
		                            endif
                                    

		                            System.UInt32 globalSystemVersion = .GlobalSystemVersion

		                            SuperUnsafeUntypedBufferAccessor untypedBufferAccessorByType = UnsafeChunkUtility.GetUntypedBufferAccessorByType()
		                            System.Int32 m_Length = untypedBufferAccessorByType.m_Length

		                            if (untypedBufferAccessorByType <= 0)
                                        goto INSN_18260ECB4
                                    endif

		                            System.Void* unsafeReadOnlyPtr = .GetUnsafeReadOnlyPtr(local3) //(Int32 index)

		                            System.Int32 bufferLength = .GetBufferLength(local3) //(Int32 index)

		                            if (bufferLength <= 0)
                                        goto INSN_18260EF00
                                    endif

		                            System.Type managedType3 = .GetManagedType()

		                            System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(managedType3) //(Type type)
		                            System.Int32 local77 = int322 * local3
		                            local77 += constant127

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            System.Boolean boolean3 = hashSet.Add()

		                            if (boolean3 == False)
                                        goto INSN_18260EEE3
                                    endif

		                            System.Boolean boolean4 = dictionary.TryGetValue()

		                            if (boolean4 != False)
                                        goto INSN_18260EE7B
                                    endif

		                            System.String string2 = ProjectM.DefaultWorldConsoleCommandSystem.<DumpBlobAssetMemoryFootprints>g__GetReadableTypeName|19_0()

		                            [instruction error - managed method being called is null]

		                            INSN_18260EE7B:

		                            System.Int32 blobSize2 = Unity.Entities.UnsafeWorldUtility.GetBlobSize()

		                            dictionary.set_Item()

		                            INSN_18260EEE3:
		                            local3 += 1

		                            System.Int32 bufferLength2 = .GetBufferLength(local3) //(Int32 index)

		                            INSN_18260EF00:
		                            local3 += 1

		                            INSN_18260EF16:
		                        endif
                                

		                        System.Type managedType4 = .GetManagedType()

		                        System.Boolean boolean5 = hashSet2.Add(managedType4) //(T item)

		                        INSN_18260EF54:
		                    endif
                            
		                    local3 += 1
		                endif
                        
		                local3 += 1
		                local3 += 32
		            endif
                    
		            throw new System.MissingMethodException()

		            System.Collections.Generic.Dictionary`2/ValueCollection<System.Type,ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData> values = dictionary.Values
		            System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData> list2 = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData>()

		            list2..ctor(values) //(IEnumerable`1 collection)
		            System.Int32 _size = list2._size

		            if (local3 >= _size)
                        goto INSN_18260F05A
                    endif
		            ulong local97 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = list2._items
		            T t = _items2[local3]
		            local3 += _items2
		            local3 += 1
		            local3 += 32

		            INSN_18260F05A:

		            list2.Sort()

		            ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData blobMemoryData = System.Linq.Enumerable.FirstOrDefault<ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData>()
		            System.Int32 totalSize = blobMemoryData.TotalSize

		            System.String string3 = .ToString("N0") //(String format)
		            System.Int32 m_stringLength = string3.m_stringLength
		            System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		            stringBuilder..ctor()

		            System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("[Blob Memory Analysis]") //(String value)

		            Unity.Entities.World world = .World
		            System.String Name = world.<Name>k__BackingField

		            System.String string4 = System.String.Concat("World: ", Name) //(String str0, String str1)

		            System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string4) //(String value)

		            System.String string5 = .ToString("N0") //(String format)

		            System.String string6 = System.String.Concat("Total Allocated Blob Data: ", string5) //(String str0, String str1)

		            System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string6) //(String value)

		            System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine("") //(String value)

		            System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine("[Allocations per Blob Type]") //(String value)

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		            T current = enumerator.current
		              = enumerator.

		            System.Boolean boolean6 = .MoveNext()

		            if (boolean6 == False)
                        goto INSN_18260F3F0
                    endif

		            System.String string7 = .ToString("N0") //(String format)

		            if (m_stringLength == string7.m_stringLength)
                        goto INSN_18260F249
                    endif

		            System.String string8 = string7.PadLeft(m_stringLength) //(Int32 totalWidth)

		            INSN_18260F249:
		            System.Int64 local136 = 7
		            System.String[] local137 = new System.String[7]
		            local137[0] = string8
		            local137[1] = " B - "
		            local137[2] = current
		            local137[3] = " - Instance Count: "

		            System.String string9 = .ToString("N0") //(String format)
		            local137[4] = string9
		            local137[5] = ", Max BlobSize: "

		            System.String string10 = .ToString("N0") //(String format)
		            local137[6] = string10

		            System.String string11 = System.String.Concat(local137) //(String[] values)

		            System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string11) //(String value)

		            INSN_18260F3F0:

		            .Dispose()

		            if (local147 != 0)
                        goto INSN_18260F5D7
                    endif

		            System.String string12 = stringBuilder.ToString()

		            UnityEngine.Debug.Log(string12) //(Object message)

		            Unity.Entities.World world2 = .World
		            System.String Name2 = world2.<Name>k__BackingField

		            System.String string13 = System.String.Concat("BlobAssetMemoryFootprintsDump", Name2) //(String str0, String str1)

		            System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string13) //(String name)

		            System.String string14 = stringBuilder.ToString()

		            System.IO.File.WriteAllText(dumpFilePath, string14) //(String path, String contents)

		            System.String string15 = System.String.Concat("Blob Memory Footprints dump written to: ", dumpFilePath) //(String str0, String str1)

		            UnityEngine.Debug.Log(string15) //(Object message)
		            ulong local162 = 0

		            System.String tempPath = System.IO.Path.GetTempPath()

		            UnityEngine.Application.OpenURL(tempPath) //(String url)
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void RecursiveFindBlobAssetReferences(System.Type type, System.Int32 offsetFromBase, System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BlobField> blobFields, System.Collections.Generic.HashSet`1<System.Type> alreadyVisitedTypes)
		ulong local5 = 0

		System.Boolean boolean = .Contains(type) //(T item)

		if (boolean == False)

		    System.Boolean boolean2 = .Add(type) //(T item)

		    System.Reflection.FieldInfo[] fields = type.GetFields()
		    ulong local10 = 0
		    ulong local11 = 0
		    System.Int32 length = fields.Length

		    if (local10 < length)
		        System.Reflection.FieldInfo fieldInfo = fields[local11]

		        System.Int32 fieldOffset = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.GetFieldOffset(fieldInfo) //(FieldInfo field)

		        System.Type fieldType = fieldInfo.FieldType

		        System.Boolean isGenericType = fieldType.IsGenericType

		        if (isGenericType != False)

		            System.Type fieldType2 = fieldInfo.FieldType

		            System.Type genericTypeDefinition = fieldType2.GetGenericTypeDefinition()

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BlobAssetReference`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean3 = genericTypeDefinition.Equals(typeFromHandle) //(Object obj)

		            if (boolean3 != False)

		                System.Type fieldType3 = fieldInfo.FieldType

		                System.Type[] genericArguments = fieldType3.GetGenericArguments()
		                System.Type local26 = genericArguments[0]
		                 += fieldOffset

		                blobFields.Add()
		                local11 += 1
		            endif
                    

		            System.Type fieldType4 = fieldInfo.FieldType
		             += fieldOffset

		            .RecursiveFindBlobAssetReferences()
		            local11 += 1
		        endif
                

		        System.Boolean boolean4 = .Remove()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpComponentMemoryFootprintsCommand(System.String which)

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean != False)

		    this.DumpComponentMemoryFootprintsCommand("server") //(String which)
		endwhile
        
		goto INSN_18261054C
        

		System.Boolean boolean2 = System.String.Equals("client", "client") //(String a, String b)

		Unity.Entities.World world = base.World

		if (boolean2 != False)
            goto INSN_1826105FE
        endif

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_1826105F3
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_1826105F3
        endif

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		this.DumpComponentMemoryFootprints(entityManager) //(EntityManager entityManager)

		INSN_1826105F3:
		return

		INSN_1826105FE:

		ProjectM.ClientWorldManager existingSystem2 = entityManager.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		if (activeClientWorld != 0)

		    Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpComponentMemoryFootprints(Unity.Entities.EntityManager entityManager)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 80 = 80
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> allChunks = .GetAllChunks()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()
		System.Int64 local9 = 1000

		dictionary..ctor(local9) //(Int32 capacity)

		if ( > local3)

		    System.Int32 chunkEntityCount = .ChunkEntityCount

		    if (chunkEntityCount != 0)

		        [instruction error - managed method being called is null]
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		        if ( > 0)

		            [instruction error - managed method being called is null]

		            if (constant55 == 0)

		                [instruction error - managed method being called is null]

		                if (constant55 == 0)

		                    [instruction error - managed method being called is null]

		                    if (constant55 == 0)

		                        System.Boolean boolean = dictionary.TryGetValue()

		                        System.Int32 chunkEntityCount2 = .ChunkEntityCount
		                        throw new System.NullReferenceException()
		                    endif
                            
		                    local3 += 1
		                endif
                        
		                local3 += 1
		                local3 += 32
		            endif
                    
		            throw new System.MissingMethodException()
		            System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/ComponentDump> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/ComponentDump>()

		            list..ctor()

		            System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,System.Int32> keys = dictionary.Keys

		            System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 == False)
                        goto INSN_182610BCC
                    endif

		            Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local2) //(Int32 typeIndex)
		            System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		            System.Int32 item = dictionary.Item

		            list.Add(local2) //(T item)
		            local3 += constant86

		            INSN_182610BCC:
		            local3 += 1

		            .Dispose()

		            if (constant90 != 0)
                        goto INSN_1826110F4
                    endif

		            if (local3 == 0)
                        goto INSN_182610C39
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_182610C39:

		            list.Sort()

		            ProjectM.DefaultWorldConsoleCommandSystem/ComponentDump componentDump = System.Linq.Enumerable.FirstOrDefault<ProjectM.DefaultWorldConsoleCommandSystem/ComponentDump>()

		            System.String string = .ToString("N0") //(String format)
		            System.Int32 m_stringLength = string.m_stringLength
		            System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		            stringBuilder..ctor()

		            System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("[Component Memory Analysis]") //(String value)

		            Unity.Entities.World world = .World
		            System.String Name = world.<Name>k__BackingField

		            System.String string2 = System.String.Concat("World: ", Name) //(String str0, String str1)

		            System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)

		            System.String string3 = System.String.Format("Total Component Memory Footprint: {0:N0} B", local57) //(String format, Object arg0)

		            System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)

		            System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine("") //(String value)

		            System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine("[Allocations per Component Type]") //(String value)

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		            T current = enumerator2.current

		            System.Boolean boolean3 = .MoveNext()

		            if (boolean3 == False)
                        goto INSN_182610F9D
                    endif

		            System.String string4 = .ToString("N0") //(String format)

		            if (m_stringLength == string4.m_stringLength)
                        goto INSN_182610DFB
                    endif

		            System.String string5 = string4.PadLeft(m_stringLength) //(Int32 totalWidth)

		            INSN_182610DFB:

		            Unity.Entities.TypeManager/TypeInfo typeInfo2 = Unity.Entities.TypeManager.GetTypeInfo()
		            System.Int32 bufferCapacity = typeInfo2.BufferCapacity
		            System.UInt64 stableTypeHash = typeInfo2.StableTypeHash
		            System.Int32 _HasBlobAssetRefs = typeInfo2._HasBlobAssetRefs
		            System.Int32 writeGroupStartIndex2 = typeInfo2.WriteGroupStartIndex
		            System.Int64 local81 = 4
		            System.Object[] local82 = new System.Object[4]
		            local82[0] = string5

		            System.Type type = .Type

		            System.String name = type.Name
		            local82[1] = name
		            local82[2] = constant141
		            local82[3] = constant141

		            System.String string6 = System.String.Format("{0} B - {1}. Component Size: {2} Total Count: {3}", local82) //(String format, Object[] args)

		            System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string6) //(String value)

		            INSN_182610F9D:

		            .Dispose()

		            if (current != 0)
                        goto INSN_18261114B
                    endif

		            System.String string7 = stringBuilder.ToString()

		            UnityEngine.Debug.Log(string7) //(Object message)

		            Unity.Entities.World world2 = .World
		            System.String Name2 = world2.<Name>k__BackingField

		            System.String string8 = System.String.Concat("ComponentMemoryFootprintsDump", Name2) //(String str0, String str1)

		            System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string8) //(String name)

		            System.String string9 = stringBuilder.ToString()

		            System.IO.File.WriteAllText(dumpFilePath, string9) //(String path, String contents)

		            System.String string10 = System.String.Concat("Component Memory Footprints dump written to: ", dumpFilePath) //(String str0, String str1)

		            UnityEngine.Debug.Log(string10) //(Object message)
		            ulong local106 = 0

		            System.String tempPath = System.IO.Path.GetTempPath()

		            UnityEngine.Application.OpenURL(tempPath) //(String url)
		            return
		            throw new System.NullReferenceException()

		            INSN_1826110F4:
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_18261114B:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpChunkFragmentationCommand(System.String which, System.Boolean extraDebugging)

		[instruction error - managed method being called is null]

		if ("both" != 0)

		    this.DumpChunkFragmentationCommand("server", extraDebugging) //(String which, Boolean extraDebugging)
		endwhile
        
		goto INSN_1826103EC
        

		System.Boolean boolean = System.String.Equals("client", "client") //(String a, String b)

		Unity.Entities.World world = base.World

		if (boolean != False)
            goto INSN_1826104AE
        endif

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_18261049E
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_18261049E
        endif

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		ArchetypeChunkUtilities.DumpChunkFragmentation(entityManager, extraDebugging) //(EntityManager entityManager, Boolean extraDebugging)

		INSN_18261049E:
		return

		INSN_1826104AE:

		ProjectM.ClientWorldManager existingSystem2 = entityManager.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		if (activeClientWorld != 0)

		    Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void PerformChunkDefragmentationCommand(System.String which)
		ulong local2 = 0

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean == False)

		    System.Boolean boolean2 = System.String.Equals(which, "client") //(String a, String b)

		    Unity.Entities.World world = base.World

		    if (boolean2 == False)

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem == 0)
                    goto INSN_182617FC7
                endif

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld

		        if (serverWorld == 0)
                    goto INSN_182617FC7
                endif

		        Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		        Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		        Unity.Entities.World world2 = .World

		        ProjectM.GarbageCollectArchetypeSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GarbageCollectArchetypeSystem>()

		        existingSystem2.PerformChunkDefragmentationAll(True) //(Boolean logResult)
		        return
		    endif
            

		    ProjectM.ClientWorldManager existingSystem3 = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		    Unity.Entities.World activeClientWorld = existingSystem3.ActiveClientWorld

		    if (activeClientWorld == 0)
                goto INSN_182617FC7
            endif

		    Unity.Entities.World activeClientWorld2 = existingSystem3.ActiveClientWorld

		    Unity.Entities.EntityManager entityManager2 = activeClientWorld2.EntityManager
		endif
        

		this.PerformChunkDefragmentationCommand("server") //(String which)

		this.PerformChunkDefragmentationCommand("client") //(String which)

		INSN_182617FC7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void PrintDestroyEventsCommand(System.String which)

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean != False)

		    this.PrintDestroyEventsCommand("client") //(String which)
		endwhile
        
		goto INSN_182618758
        

		System.Boolean boolean2 = System.String.Equals("server", "client") //(String a, String b)

		if (boolean2 != False)
            goto INSN_18261886B
        endif

		System.Boolean boolean3 = System.String.Equals("server", "server") //(String a, String b)

		if (boolean3 != False)
            goto INSN_1826187FA
        endif

		System.String string = System.String.Concat("Invalid world type ", "server") //(String str0, String str1)

		Engine.Console.StunConsole.Write(string) //(String message)
		return

		INSN_1826187FA:

		Unity.Entities.World world = base.World

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_1826187EF
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_1826187EF
        endif

		UnityEngine.Debug.Log("Print destroy events for world: server") //(Object message)

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		INSN_18261886B:

		Unity.Entities.World world2 = base.World

		ProjectM.ClientWorldManager existingSystem2 = world2.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		if (activeClientWorld == 0)
            goto INSN_1826187EF
        endif

		UnityEngine.Debug.Log("Print destroy events for world: client") //(Object message)

		Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld

		ProjectM.ProcessDestroyEventSystem existingSystem3 = activeClientWorld2.GetExistingSystem<ProjectM.ProcessDestroyEventSystem>()

		existingSystem3.PrintState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void LogDestroyEventsCommand(System.String which, System.Boolean state)

		[instruction error - managed method being called is null]

		if ("both" != 0)

		    this.LogDestroyEventsCommand("client", state) //(String which, Boolean state)
		endwhile
        
		goto INSN_182615AB4
        

		System.Boolean boolean = System.String.Equals("server", "client") //(String a, String b)

		if (boolean != False)
            goto INSN_182615C1E
        endif

		System.Boolean boolean2 = System.String.Equals("server", "server") //(String a, String b)

		if (boolean2 != False)
            goto INSN_182615B62
        endif

		System.String string = System.String.Concat("Invalid world type ", "server") //(String str0, String str1)

		Engine.Console.StunConsole.Write(string) //(String message)
		return

		INSN_182615B62:

		Unity.Entities.World world = .World

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_182615B52
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_182615B52
        endif

		System.String string2 = System.String.Format("Log destroy events for world: server state: {0}", serverWorld) //(String format, Object arg0)

		UnityEngine.Debug.Log(string2) //(Object message)

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		ProjectM.ProcessDestroyEventSystem existingSystem2 = serverWorld2.GetExistingSystem<ProjectM.ProcessDestroyEventSystem>()

		INSN_182615C1E:

		Unity.Entities.World world2 = string2.World

		ProjectM.ClientWorldManager existingSystem3 = world2.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem3.ActiveClientWorld

		if (activeClientWorld == 0)
            goto INSN_182615B52
        endif

		System.String string3 = System.String.Format("Log destroy events for world: client state: {0}", activeClientWorld) //(String format, Object arg0)

		UnityEngine.Debug.Log(string3) //(Object message)

		Unity.Entities.World activeClientWorld2 = existingSystem3.ActiveClientWorld

		ProjectM.ProcessDestroyEventSystem existingSystem4 = activeClientWorld2.GetExistingSystem<ProjectM.ProcessDestroyEventSystem>()
		existingSystem4.LogDestroys = state
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void SetOptimizedQueryStateCommand(System.String which, System.Boolean state)

		[instruction error - managed method being called is null]

		if ("both" == 0)

		    [instruction error - managed method being called is null]

		    Unity.Entities.World world = base.World

		    if ("both" == 0)

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem == 0)
                    goto INSN_182618FD3
                endif

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld

		        if (serverWorld == 0)
                    goto INSN_182618FD3
                endif

		        Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		        Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		        .SetOptimizedQueriesState(state) //(Boolean state)
		        return
		    endif
            

		    ProjectM.ClientWorldManager existingSystem2 = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		    Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		    if (activeClientWorld == 0)
                goto INSN_182618FD3
            endif

		    Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld

		    Unity.Entities.EntityManager entityManager2 = activeClientWorld2.EntityManager

		    .SetOptimizedQueriesState(state) //(Boolean state)
		    return
		endif
        

		this.SetOptimizedQueryStateCommand("server", state) //(String which, Boolean state)

		this.SetOptimizedQueryStateCommand("client", state) //(String which, Boolean state)

		INSN_182618FD3:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void MeasureSystemPerformance(System.Boolean state)

		Unity.Entities.PerformanceRecorderSystem.SetRecordingEnabled(state) //(Boolean enabled)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void UnloadUnusedAssets()
		ulong local1 = 0

		UnityEngine.AsyncOperation asyncOperation = UnityEngine.Resources.UnloadUnusedAssets()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void GCCollect()
		ulong local1 = 0

		System.GC.Collect()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void SetSystemEnabled(System.String which, System.String system, System.Boolean enabled)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if ("both" == 0)

		    [instruction error - managed method being called is null]

		    Unity.Entities.World world = base.World

		    if ("both" == 0)

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem == 0)
                    goto INSN_18261910F
                endif

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld
		    else

		        ProjectM.ClientWorldManager existingSystem2 = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		        if (existingSystem2 != 0)

		            Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld
		        else
		        endif
                

		        if (local4 == 0)
                    goto INSN_18261920D
                endif
		          = local4.

		        System.Int32 count = .Count

		        if (local4 >= count)
                    goto INSN_18261920D
                endif
		          = local4.

		        Unity.Entities.ComponentSystemBase item = .Item

		        System.Type type = item.GetType()

		        System.String name = type.Name

		        [instruction error - managed method being called is null]

		        if (name == 0)
                    goto INSN_1826191D0
                endif
		          = local4.

		        Unity.Entities.ComponentSystemBase item2 = .Item

		        item2.Enabled = enabled

		        INSN_1826191D0:
		        local4 += 1
		    endif
            

		    this.SetSystemEnabled("server", system, enabled) //(String which, String system, Boolean enabled)

		    this.SetSystemEnabled("client", system, enabled) //(String which, String system, Boolean enabled)

		    INSN_18261920D:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void GarbageCollectArchetypesCommand(System.String which)

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean == False)

		    System.Boolean boolean2 = System.String.Equals(which, "client") //(String a, String b)

		    Unity.Entities.World world = base.World

		    if (boolean2 == False)

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem == 0)
                    goto INSN_1826158ED
                endif

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld

		        if (serverWorld == 0)
                    goto INSN_1826158ED
                endif

		        Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		        Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		        .GarbageCollectArchetypes(True) //(Boolean logResult)
		        return
		    endif
            

		    ProjectM.ClientWorldManager existingSystem2 = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		    Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		    if (activeClientWorld == 0)
                goto INSN_1826158ED
            endif

		    Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld

		    Unity.Entities.EntityManager entityManager2 = activeClientWorld2.EntityManager

		    .GarbageCollectArchetypes(True) //(Boolean logResult)
		    return
		endif
        

		this.GarbageCollectArchetypesCommand("server") //(String which)

		this.GarbageCollectArchetypesCommand("client") //(String which)

		INSN_1826158ED:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpEverything(System.String which)

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean != False)

		    this.DumpEverything("client") //(String which)
		endwhile
        
		goto INSN_182614438
        
		ulong local6 = 0

		this.DumpSystemMemory("server", local6) //(String which, Boolean alsoLogToConsole)
		ulong local7 = 0
		ulong local9 = 0

		this.DumpArchetypeInformationCommand("server", local9, local7) //(String which, Int32 numToPrint, Boolean fullInfo)

		this.DumpEntityQueries("server") //(String which)

		this.DumpDynamicBufferMemoryFootprintsCommand("server") //(String which)

		this.DumpComponentMemoryFootprintsCommand("server") //(String which)

		this.DumpBlobAssetMemoryFootprintsCommand("server") //(String which)

		System.Boolean boolean2 = System.String.Equals("server", "client") //(String a, String b)

		if (boolean2 == False)
            goto INSN_1826145C5
        endif

		Unity.Entities.World world = base.World

		ProjectM.ClientWorldManager existingSystem = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		if (existingSystem == 0)
            goto INSN_1826145C5
        endif

		Unity.Entities.World activeClientWorld = existingSystem.ActiveClientWorld

		if (activeClientWorld == 0)
            goto INSN_1826145C5
        endif

		Unity.Entities.World activeClientWorld2 = existingSystem.ActiveClientWorld

		ProjectM.ClientConsoleCommandSystem existingSystem2 = activeClientWorld2.GetExistingSystem<ProjectM.ClientConsoleCommandSystem>()

		existingSystem2.PrintActiveSequences()

		Unity.Entities.World world2 = existingSystem2.World

		ProjectM.Audio.StudioEventSystem existingSystem3 = world2.GetExistingSystem<ProjectM.Audio.StudioEventSystem>()

		existingSystem3.PrintSoundState()

		ProjectM.Hybrid.HybridModelSystem existingSystem4 = activeClientWorld2.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()

		existingSystem4.DumpInfo()

		INSN_1826145C5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpSystemMemory(System.String which, System.Boolean alsoLogToConsole)

		[instruction error - managed method being called is null]

		if ("both" == 0)

		    [instruction error - managed method being called is null]

		    if ("both" == 0)

		        [instruction error - managed method being called is null]

		        if ("both" == 0)

		            System.String string = System.String.Concat("Invalid world type ", which) //(String str0, String str1)

		            Engine.Console.StunConsole.Write(string) //(String message)
		            return
		        endif
                

		        Unity.Entities.World world = base.World

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem == 0)
                    goto INSN_182615402
                endif

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld

		        if (serverWorld == 0)
                    goto INSN_182615402
                endif

		        Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		        Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		        .CompleteAllJobs()

		        Unity.Entities.World serverWorld3 = existingSystem.ServerWorld
		    else

		        Unity.Entities.World world2 = base.World

		        ProjectM.ClientWorldManager existingSystem2 = world2.GetExistingSystem<ProjectM.ClientWorldManager>()

		        Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		        if (activeClientWorld == 0)
                    goto INSN_182615402
                endif

		        Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld

		        Unity.Entities.EntityManager entityManager2 = activeClientWorld2.EntityManager

		        .CompleteAllJobs()

		        Unity.Entities.World activeClientWorld3 = existingSystem2.ActiveClientWorld
		    endif
            

		    ProjectM.SystemMemoryDumper.Dump(activeClientWorld3, alsoLogToConsole) //(World world, Boolean alsoLogToConsole)
		    return
		endif
        

		this.DumpSystemMemory("client", alsoLogToConsole) //(String which, Boolean alsoLogToConsole)

		this.DumpSystemMemory("server", alsoLogToConsole) //(String which, Boolean alsoLogToConsole)

		INSN_182615402:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpEntityQueries(System.String which)

		System.Boolean boolean = System.String.Equals(which, "both") //(String a, String b)

		if (boolean != False)

		    this.DumpEntityQueries("server") //(String which)
		endwhile
        
		goto INSN_182612FBC
        

		System.Boolean boolean2 = System.String.Equals("client", "client") //(String a, String b)

		Unity.Entities.World world = base.World

		if (boolean2 != False)
            goto INSN_18261306E
        endif

		ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		if (existingSystem == 0)
            goto INSN_182613063
        endif

		Unity.Entities.World serverWorld = existingSystem.ServerWorld

		if (serverWorld == 0)
            goto INSN_182613063
        endif

		Unity.Entities.World serverWorld2 = existingSystem.ServerWorld

		Unity.Entities.EntityManager entityManager = serverWorld2.EntityManager

		this.DumpEntityQueries(entityManager) //(EntityManager entityManager)

		INSN_182613063:
		return

		INSN_18261306E:

		ProjectM.ClientWorldManager existingSystem2 = entityManager.GetExistingSystem<ProjectM.ClientWorldManager>()

		Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld

		if (activeClientWorld != 0)

		    Unity.Entities.World activeClientWorld2 = existingSystem2.ActiveClientWorld
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpEntityQueries(Unity.Entities.EntityManager entityManager)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/SystemEntityQuery> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/SystemEntityQuery>()

		list..ctor()

		Unity.Entities.World world = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Entities.EntityQuery[] entityQueries = local2.EntityQueries

		    if (local3 < entityQueries.Length)
		        local3 += 2
		        local3 += local3

		        Unity.Entities.ComponentType[] componentTypesInQuery = Unity.Entities.UnsafeEntityQueryUtility.GetComponentTypesInQuery()

		        System.String string = System.String.Format("{0} [", local2) //(String format, Object arg0)

		        if (local3 < componentTypesInQuery.Length)
		            Unity.Entities.ComponentType componentType = componentTypesInQuery[local3]
		            System.Int32 local20 = componentType.TypeIndex

		            System.Type type = Unity.Entities.TypeManager.GetType(local20) //(Int32 typeIndex)

		            if (local3 > 0)

		                System.String string2 = System.String.Concat(string, ", ") //(String str0, String str1)
		            endif
                    

		            System.String string3 = System.String.Format("{0}", type) //(String format, Object arg0)

		            System.String string4 = System.String.Concat(string, string3) //(String str0, String str1)
		            local3 += 1
		        endwhile
                
		        goto INSN_182612F18
                

		        System.String string5 = System.String.Concat(string4, "]") //(String str0, String str1)

		        System.Int32 int32 = .CalculateChunkCount()

		        list.Add()
		        local3 += 1
		    endwhile
            
		    goto INSN_182612F1D
            
		    local3 += 1

		    .Dispose()

		    if (list != 0)
                goto INSN_182612F28
            endif

		    if (local3 == 0)
                goto INSN_182612C9D
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182612C9D:

		    list.Sort()
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()

		    Unity.Entities.World world2 = .World
		    System.String Name = world2.<Name>k__BackingField

		    System.String string6 = System.String.Concat("Queries in ", Name) //(String str0, String str1)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string6) //(String value)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		    T current = enumerator2.current

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_182612DB1
            endif

		    System.String string7 = System.String.Format()

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string7) //(String value)

		    INSN_182612DB1:

		    .Dispose()

		    if (list != 0)
                goto INSN_182612F33
            endif

		    System.String string8 = stringBuilder.ToString()

		    UnityEngine.Debug.Log(string8) //(Object message)

		    Unity.Entities.World world3 = .World
		    System.String Name2 = world3.<Name>k__BackingField

		    System.String string9 = System.String.Concat("EntityQueriesDump", Name2) //(String str0, String str1)

		    System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string9) //(String name)

		    System.String string10 = stringBuilder.ToString()

		    System.IO.File.WriteAllText(dumpFilePath, string10) //(String path, String contents)

		    System.String string11 = System.String.Concat("Entity Queries dump written to: ", dumpFilePath) //(String str0, String str1)

		    UnityEngine.Debug.Log(string11) //(Object message)
		    ulong local65 = 0

		    System.String tempPath = System.IO.Path.GetTempPath()

		    UnityEngine.Application.OpenURL(tempPath) //(String url)
		    return
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()

		    INSN_182612F18:
		    throw new System.NullReferenceException()

		    INSN_182612F1D:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182612F28:

		    INSN_182612F33:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpQueryArchetypes(System.String which, System.Boolean onlyRequired, System.Boolean alsoLogToConsole)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (local4 == 0)

		    [instruction error - managed method being called is null]

		    if (local4 == 0)

		        [instruction error - managed method being called is null]

		        if (local4 == 0)
                    goto INSN_1826150E9
                endif

		        Unity.Entities.World world = base.World

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld
		    else

		        Unity.Entities.World world2 = base.World

		        ProjectM.ClientWorldManager existingSystem2 = world2.GetExistingSystem<ProjectM.ClientWorldManager>()

		        Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld
		    endif
            

		    if (activeClientWorld == 0)
                goto INSN_1826150E9
            endif
		    System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData>()

		    list..ctor()
		    System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData> list2 = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData>()

		    list2..ctor()
		    ulong local21 = 0
		    Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = activeClientWorld.<Systems>k__BackingField

		    System.Int32 count = .Count

		    if (local21 >= count)
                goto INSN_182614EB3
            endif
		    Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems2 = activeClientWorld.<Systems>k__BackingField

		    Unity.Entities.ComponentSystemBase item = .Item

		    if (onlyRequired == False)
                goto INSN_182614BD6
            endif

		    Unity.Entities.EntityQuery[] requiredEntityQueries = item.RequiredEntityQueries

		    if (requiredEntityQueries.Length == 0)
                goto INSN_182614BD6
            endif

		    Unity.Entities.EntityQuery[] requiredEntityQueries2 = item.RequiredEntityQueries

		    INSN_182614BD6:

		    Unity.Entities.EntityQuery[] entityQueries = item.EntityQueries

		    if (entityQueries.Length == 0)
                goto INSN_182614EA3
            endif
		    System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData> list3 = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData>()

		    list3..ctor()
		    ulong local33 = 0
		    ulong local34 = 0

		    while (local34 < entityQueries.Length)
		        local34 += 2
		        local34 += local34

		        System.Int32 matchingArchetypes = Unity.Entities.UnsafeEntityQueryUtility.GetMatchingArchetypes()

		        Unity.Entities.ComponentType[] componentTypesInQuery = Unity.Entities.UnsafeEntityQueryUtility.GetComponentTypesInQuery()
		        local33 += matchingArchetypes
		        ulong local39 = 0
		        System.Func`2<Unity.Entities.ComponentType,System.String> <>9__41_1 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__41_1

		        if (<>9__41_1 == 0)
		            ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		            System.Func`2<Unity.Entities.ComponentType,System.String> func = new System.Func`2<Unity.Entities.ComponentType,System.String>()

		            func..ctor(<>c, {'<DumpQueryArchetypes>b__41_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 24
		            ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func
		        endif
                

		        System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable = System.Linq.Enumerable.Select<Unity.Entities.ComponentType, System.String>(componentTypesInQuery, <>9__41_1) //(IEnumerable`1 source, Func`2 selector)

		        System.String string = System.String.Join(", ", iEnumerable) //(String separator, IEnumerable`1 values)

		        list3.Add()
		        local34 += 1
		    endwhile
            
		    ulong local46 = 0

		    System.Type type = item.GetType()

		    System.String fullName = type.FullName
		    ulong local50 = 0

		    System.Boolean alwaysUpdateSystem = item.AlwaysUpdateSystem

		    if (alwaysUpdateSystem != False)
                goto INSN_182614E6B
            endif

		    list.Add(local50) //(T item)

		    INSN_182614E6B:

		    list2.Add(local50) //(T item)

		    INSN_182614EA3:
		     += 1

		    INSN_182614EB3:

		    list.Sort()

		    list2.Sort()
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()

		    System.String string2 = System.String.Format("Dumped system queries and the amount of archetypes they touch. OnlyRequired queries: {0}", local54) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		    System.Int32 _size = list._size

		    System.String string3 = System.String.Format("Non always update systems ({0}):", _size) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string3) //(String value)

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine()

		    ProjectM.DefaultWorldConsoleCommandSystem.<DumpQueryArchetypes>g__AppendData|41_0(list, stringBuilder) //(List`1 systemDatas, StringBuilder builder)

		    System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine()

		    System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine()
		    System.Int32 _size2 = list2._size

		    System.String string4 = System.String.Format("Always update systems ({0}):", _size2) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string4) //(String value)

		    System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine()

		    ProjectM.DefaultWorldConsoleCommandSystem.<DumpQueryArchetypes>g__AppendData|41_0(list2, stringBuilder) //(List`1 systemDatas, StringBuilder builder)

		    System.String string5 = stringBuilder.ToString()
		    System.String Name = activeClientWorld.<Name>k__BackingField

		    System.String string6 = System.String.Concat("QueryArchetypesDump", Name) //(String str0, String str1)

		    System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string6) //(String name)

		    System.IO.File.WriteAllText(dumpFilePath, string5) //(String path, String contents)

		    UnityEngine.Debug.Log(string5) //(Object message)

		    System.String string7 = System.String.Concat("QueryArchetypes dump written to: ", dumpFilePath) //(String str0, String str1)

		    UnityEngine.Debug.Log(string7) //(Object message)
		    ulong local90 = 0

		    System.String tempPath = System.IO.Path.GetTempPath()

		    UnityEngine.Application.OpenURL(tempPath) //(String url)

		    INSN_1826150E9:
		    return
		endif
        

		this.DumpQueryArchetypes("client", onlyRequired, alsoLogToConsole) //(String which, Boolean onlyRequired, Boolean alsoLogToConsole)

		this.DumpQueryArchetypes("server", onlyRequired, alsoLogToConsole) //(String which, Boolean onlyRequired, Boolean alsoLogToConsole)
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void DumpArchetypeInformation(Unity.Entities.EntityManager entityManager, System.String description, System.String serverOrClient, System.Int32 numToPrint, System.Boolean fullInfo)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 88 = 88
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		.GetAllArchetypes(local5) //(NativeList`1 allArchetypes)

		System.Int32 length = .Length

		System.String string = System.String.Format(" - Count: {0}", length) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		System.Collections.Generic.Dictionary`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>()

		dictionary..ctor()
		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo>()

		list..ctor()

		System.Int32 length2 = .Length

		if (length2 > 0)

		    Unity.Entities.EntityArchetype item = .Item
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()
		    System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo> list2 = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>()

		    list2..ctor()

		    if (local6 > 0)

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		        System.Int32 bufferCapacity = typeInfo.BufferCapacity
		        System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		        System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		        System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		        list2.Add()
		        throw new System.NullReferenceException()

		        if (local36 == 0)
		            System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>> list3 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>()

		            list3..ctor()
		            throw new System.NullReferenceException()
		        endif
                

		        System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>> item2 = dictionary.Item

		        item2.Add(list2) //(T item)
		        local6 += 1
		    endif
            

		    list.Add()
		    local6 += 1

		    System.Int32 length3 = .Length
		endif
        
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo,System.Int32> <>9__43_0 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__43_0

		if (<>9__43_0 != 0)
            goto INSN_18260D9AD
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo,System.Int32> func = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo,System.Int32>()

		func..ctor(<>c, {'<DumpArchetypeInformation>b__43_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 40
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func

		INSN_18260D9AD:

		System.Linq.IOrderedEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo, System.Int32>(list, func) //(IEnumerable`1 source, Func`2 keySelector)

		if (iOrderedEnumerable == 0)
            goto INSN_18260E0B7
        endif

		if (local6 < local48)
		    local6 += local6

		    if (local6 == local48)
                goto INSN_18260DAE1
            endif
		    local6 += 1
		endif
        
		  = iOrderedEnumerable.
		System.Int64 local51 = 7
		System.Object[] local52 = new System.Object[7]

		[instruction error - managed method being called is null]

		if (local52 == 0)
            goto INSN_18260DAFB
        endif

		if (local52 == 0)
            goto INSN_18260E1F4
        endif

		INSN_18260DAE1:
		 += constant146
		local52 += constant136

		INSN_18260DAFB:
		local52[0] = local52

		System.Boolean prefab = .Prefab

		if (prefab == False)
            goto INSN_18260DB55
        endif

		if (prefab == False)
            goto INSN_18260E22C
        endif

		INSN_18260DB55:
		local52[1] = prefab

		System.Boolean disabled = .Disabled
		prefab = disabled

		if (disabled == False)
            goto INSN_18260DBAF
        endif

		if (disabled == False)
            goto INSN_18260E24A
        endif

		INSN_18260DBAF:
		local52[2] = prefab

		System.Int32 chunkCapacity = .ChunkCapacity

		if (chunkCapacity == 0)
            goto INSN_18260DC09
        endif

		if (chunkCapacity == 0)
            goto INSN_18260E268
        endif

		INSN_18260DC09:
		local52[3] = chunkCapacity

		[instruction error - managed method being called is null]

		if (chunkCapacity == 0)
            goto INSN_18260DC69
        endif

		if (chunkCapacity == 0)
            goto INSN_18260E286
        endif

		INSN_18260DC69:
		local52[4] = chunkCapacity

		if (chunkCapacity == 0)
            goto INSN_18260DCCE
        endif

		if (chunkCapacity == 0)
            goto INSN_18260E2A4
        endif

		INSN_18260DCCE:
		local52[5] = chunkCapacity
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32> <>9__43_2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__43_2

		if (<>9__43_2 != 0)
            goto INSN_18260DD8F
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32> func2 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32>()

		func2..ctor(<>c2, {'<DumpArchetypeInformation>b__43_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 48
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func2

		INSN_18260DD8F:

		System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>()
		throw new System.IndexOutOfRangeException()

		System.String string2 = System.String.Format("Archetype - Valid: {0} Prefab: {1} Disabled: {2} ChunkCapacity: {3} ChunkCount: {4} ComponentTypes: {5} Totalling: {6} Bytes. Components in order by size:", local52) //(String format, Object[] args)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string2) //(String value)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32> <>9__43_3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__43_3

		if (<>9__43_3 != 0)
            goto INSN_18260DEA0
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32> func3 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo,System.Int32>()

		func3..ctor(<>c3, {'<DumpArchetypeInformation>b__43_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 56
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func3

		INSN_18260DEA0:

		System.Linq.IOrderedEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo> iOrderedEnumerable2 = System.Linq.Enumerable.OrderByDescending<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo, System.Int32>()
		ulong local76 = 0

		if (iOrderedEnumerable2 != 0)
		      = iOrderedEnumerable2.

		    System.Type managedType = .GetManagedType()

		    System.String name = managedType.Name

		    System.String string3 = System.String.Format()

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string3) //(String value)
		endwhile
        
		goto INSN_18260E2CD
        
		local6 += 1

		if (iOrderedEnumerable2 == 0)
            goto INSN_18260E044
        endif

		INSN_18260E044:

		if (local6 != 0)
            goto INSN_18260E2D3
        endif

		if (local6 == 0)
            goto INSN_18260E06A
        endif
		System.Int32 -1 = 4294967295

		INSN_18260E06A:

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine()
		local6 += 1

		if (constant259 > 0)
		endwhile
        
		goto INSN_18260E2F6
        

		INSN_18260E0B7:
		ulong local95 = 0

		if (iOrderedEnumerable == 0)
            goto INSN_18260E0E7
        endif

		INSN_18260E0E7:

		if (local6 != 0)
            goto INSN_18260E2FC
        endif

		System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath()

		System.String string4 = stringBuilder.ToString()

		System.IO.File.WriteAllText(dumpFilePath, string4) //(String path, String contents)

		System.String string5 = System.String.Concat("Archetype Information written to: ", dumpFilePath) //(String str0, String str1)

		UnityEngine.Debug.Log(string5) //(Object message)

		System.String string6 = System.String.Concat()

		ProjectM.DefaultWorldConsoleCommandSystem.DumpComponentTypes()
		return
		throw new System.NullReferenceException()

		INSN_18260E1F4:
		throw new System.NullReferenceException()

		INSN_18260E22C:
		throw new System.IndexOutOfRangeException()

		INSN_18260E24A:
		throw new System.IndexOutOfRangeException()

		INSN_18260E268:
		throw new System.IndexOutOfRangeException()

		INSN_18260E286:
		throw new System.IndexOutOfRangeException()

		INSN_18260E2A4:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18260E2CD:
		throw new System.NullReferenceException()

		INSN_18260E2D3:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18260E2F6:
		throw new System.NullReferenceException()

		INSN_18260E2FC:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void DumpComponentTypes(System.String description, System.Int32 numToPrint, System.Boolean fullInfo, System.Text.StringBuilder& sb, System.Collections.Generic.Dictionary`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>> componentTypeDictionary)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 104 = 104
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		sb. = stringBuilder

		System.Int32 count = .Count

		System.String string = System.String.Format(" - Count: {0}", count) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder2 = .AppendLine(string) //(String value)

		System.Text.StringBuilder stringBuilder3 = .AppendLine()
		ulong local18 = 0
		System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>,System.Int32> <>9__44_0 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__44_0

		if (<>9__44_0 == 0)
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		    System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>,System.Int32> func = new System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>,System.Int32>()

		    func..ctor(<>c, {'<DumpComponentTypes>b__44_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 64
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func
		endif
        

		System.Linq.IOrderedEnumerable`1<System.Collections.Generic.KeyValuePair`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<System.Collections.Generic.KeyValuePair`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>, System.Int32>(local18, <>9__44_0) //(IEnumerable`1 source, Func`2 keySelector)

		if (iOrderedEnumerable == 0)
            goto INSN_1826118E6
        endif

		if (local18 < local26)
		    local18 += local18

		    if (local18 == local26)
                goto INSN_18261179D
            endif
		    local18 += 1
		endif
        
		  = iOrderedEnumerable.

		System.Type managedType = .GetManagedType()

		System.String name = managedType.Name

		System.String string2 = System.String.Format("{0} was included in: {1} archetypes.", name, name) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder4 = .Append(string2) //(String value)

		if ( == 0)
            goto INSN_18261189A
        endif

		System.Text.StringBuilder stringBuilder5 = .Append(" Archetype list follows:") //(String value)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_18261183A
        endif

		System.Text.StringBuilder stringBuilder6 = .Append(" (") //(String value)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		T current = enumerator2.current
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1826117B7
        endif

		System.Type managedType2 = .GetManagedType()

		System.String name2 = managedType2.Name

		System.String string3 = System.String.Concat(name2, " ") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder7 = .Append(string3) //(String value)

		INSN_18261179D:
		string3 += string3
		stringBuilder7 += constant72

		INSN_1826117B7:
		local6 += 1

		.Dispose()

		if (local28 != 0)
            goto INSN_1826119C3
        endif

		if (local6 == 0)
            goto INSN_18261181A
        endif
		System.Int32 -1 = 4294967295

		INSN_18261181A:

		System.Text.StringBuilder stringBuilder8 = .Append(")") //(String value)

		INSN_18261183A:
		local57 += 1

		.Dispose()

		if (local28 != 0)
            goto INSN_1826119DD
        endif

		if (local57 == 0)
            goto INSN_18261189A
        endif
		System.Int32 local61 = local57 - 1

		INSN_18261189A:

		System.Text.StringBuilder stringBuilder9 = local61.AppendLine()
		local18 += 1

		if (constant130 > 0)
		endwhile
        
		goto INSN_182611A00
        

		INSN_1826118E6:

		if (iOrderedEnumerable == 0)
            goto INSN_18261191B
        endif

		INSN_18261191B:

		if (local28 != 0)
            goto INSN_182611A06
        endif

		System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath()
		  = iOrderedEnumerable.

		System.IO.File.WriteAllText(dumpFilePath, dumpFilePath) //(String path, String contents)

		System.String string4 = System.String.Concat("Component Types written to: ", dumpFilePath) //(String str0, String str1)

		UnityEngine.Debug.Log(string4) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1826119C3:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1826119DD:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182611A00:
		throw new System.NullReferenceException()

		INSN_182611A06:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void DumpChunkAnalysis(Unity.Entities.EntityManager entityManager, System.String description)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(description) //(String value)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> allChunks = .GetAllChunks()
		System.Void* local13 = allChunks.m_Buffer
		System.Int64 local14 = local13 * 0x3F00
		System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>()

		dictionary..ctor()

		if ( > local4)

		    System.Int32 count = .Count

		    if (count != 0)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = dictionary.TryGetValue()

		        if (boolean != False)

		            System.Int32 count2 = .Count
		        else

		            System.Int32 count3 = .Count
		        endif
                

		        [instruction error - managed method being called is null]
		        throw new System.NullReferenceException()
		    endif
            
		    local4 += 1
		    local4 += 32
		endif
        

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine("[Chunk Analysis]") //(String value)

		System.String string = System.String.Format("Chunk Count: {0}", local30) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string) //(String value)

		System.String string2 = System.String.Format("Estimated Memory Footprint: {0:N0} Bytes", stringBuilder4) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string2) //(String value)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(" ") //(String value)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine("[Chunks per Archetype]") //(String value)

		System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>[] keyValuePair = System.Linq.Enumerable.ToArray<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>>(dictionary) //(IEnumerable`1 source)
		System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>,System.Int32> <>9__49_0 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__49_0

		if (<>9__49_0 != 0)
            goto INSN_18260FB8E
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>,System.Int32> func = new System.Func`2<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>,System.Int32>()

		func..ctor(<>c, {'<DumpChunkAnalysis>b__49_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 72
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func

		INSN_18260FB8E:

		System.Linq.IOrderedEnumerable`1<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<System.Collections.Generic.KeyValuePair`2<Unity.Entities.EntityArchetype,ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount>, System.Int32>(keyValuePair, func) //(IEnumerable`1 source, Func`2 keySelector)

		if (local4 < local49)
		    local4 += local4
		    local4 += 1
		endif
        
		  = iOrderedEnumerable.

		if (iOrderedEnumerable == 0)
            goto INSN_1826101D3
        endif

		if (local4 >= local51)
            goto INSN_18260FC6B
        endif
		local4 += local4

		if (local4 == local51)
            goto INSN_18260FD54
        endif
		local4 += 1

		INSN_18260FC6B:
		  = local4.
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()
		System.Int64 local57 = 6
		System.Object[] local58 = new System.Object[6]

		if (local58 == 0)
            goto INSN_18260FD6E
        endif

		if (local58 == 0)
            goto INSN_1826102B9
        endif
		 += constant117
		local58 += constant103

		INSN_18260FD54:
		 += constant117
		local58 += constant103

		INSN_18260FD6E:
		local58[0] = local58
		System.Int64 local60 = constant107 * 0x3F00

		if (constant107 == 0)
            goto INSN_18260FDCD
        endif

		if (constant107 == 0)
            goto INSN_1826102DF
        endif

		INSN_18260FDCD:
		local58[1] = constant107

		if (constant107 == 0)
            goto INSN_18260FE1B
        endif

		if (constant107 == 0)
            goto INSN_1826102FD
        endif

		INSN_18260FE1B:
		local58[2] = constant107

		System.String string3 = .ToString("N1") //(String format)

		if (string3 == 0)
            goto INSN_18260FE6B
        endif

		if (string3 == 0)
            goto INSN_18261031B
        endif

		INSN_18260FE6B:
		local58[3] = string3

		if (local64 == 0)
            goto INSN_18260FEBD
        endif

		if (local64 == 0)
            goto INSN_182610339
        endif

		INSN_18260FEBD:
		local58[4] = local64
		System.Func`2<Unity.Entities.ComponentType,System.Int32> <>9__49_1 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__49_1

		if (<>9__49_1 != 0)
            goto INSN_18260FFA3
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,System.Int32> func2 = new System.Func`2<Unity.Entities.ComponentType,System.Int32>()

		func2..ctor(<>c2, {'<DumpChunkAnalysis>b__49_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 80
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func2

		INSN_18260FFA3:

		System.Int32 int32 = System.Linq.Enumerable.Sum<Unity.Entities.ComponentType>(local64, func2) //(IEnumerable`1 source, Func`2 selector)
		throw new System.IndexOutOfRangeException()

		System.String string4 = System.String.Format("{0}x  	 - {1:N0} Bytes, {2:N0} Entities (Avg {3} / Chunk), ComponentTypes: {4} Totalling: {5} Bytes, Archetype: ", local58) //(String format, Object[] args)
		System.Func`2<Unity.Entities.ComponentType,System.String> <>9__49_2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__49_2

		if (<>9__49_2 != 0)
            goto INSN_1826100C6
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,System.String> func3 = new System.Func`2<Unity.Entities.ComponentType,System.String>()

		func3..ctor(<>c3, {'<DumpChunkAnalysis>b__49_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 88
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func3

		INSN_1826100C6:

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable = System.Linq.Enumerable.Select<Unity.Entities.ComponentType, System.String>(string4, func3) //(IEnumerable`1 source, Func`2 selector)
		System.Func`2<System.String,System.String> <>9__49_3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__49_3

		if (<>9__49_3 != 0)
            goto INSN_18261017C
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c4 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<System.String,System.String> func4 = new System.Func`2<System.String,System.String>()

		func4..ctor(<>c4, {'<DumpChunkAnalysis>b__49_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 96
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func4

		INSN_18261017C:

		System.Linq.IOrderedEnumerable`1<System.String> iOrderedEnumerable2 = System.Linq.Enumerable.OrderBy<System.String, System.String>(iEnumerable, func4) //(IEnumerable`1 source, Func`2 keySelector)

		System.String string5 = System.String.Join(",", iOrderedEnumerable2) //(String separator, IEnumerable`1 values)

		System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string6) //(String value)
		throw new System.MissingMethodException()
		endwhile
    
		goto INSN_18261035C
    

		if (iOrderedEnumerable == 0)
        goto INSN_18261020B
    endif

		INSN_18261020B:

		if (local88 != 0)
        goto INSN_182610362
    endif

		System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath()

		System.String string7 = stringBuilder.ToString()

		System.IO.File.WriteAllText(dumpFilePath, string7) //(String path, String contents)

		System.String string8 = System.String.Concat("Chunk Analysis written to: ", dumpFilePath) //(String str0, String str1)

		UnityEngine.Debug.Log(string8) //(Object message)
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()

		INSN_1826102B9:
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		INSN_1826102DF:
		throw new System.IndexOutOfRangeException()

		INSN_1826102FD:
		throw new System.IndexOutOfRangeException()

		INSN_18261031B:
		throw new System.IndexOutOfRangeException()

		INSN_182610339:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_18261035C:
		throw new System.NullReferenceException()

		INSN_182610362:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpEntity(System.String worldStr, System.String entityStr, System.Boolean fullDump)
		ulong local4 = 0

		System.Boolean boolean = this.TryParseEntityAndWorld()

		if (boolean != False)

		    ProjectM.EntityDebuggingUtility.DumpEntity(local4, local4, fullDump) //(World world, Entity entity, Boolean fullDump)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Boolean TryParseEntityAndWorld(System.String worldStr, System.String entityStr, Unity.Entities.World& world, Unity.Entities.Entity& entity)
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ulong local9 = 0

		System.Boolean boolean = entityStr.Contains(":") //(String value)

		if (boolean != False)
		    System.Char[] local11 = new System.Char[1]
		    local11[0] = 58

		    System.String[] stringArray = entityStr.Split(local11, local9) //(Char[] separator, StringSplitOptions options)

		    if (stringArray.Length == 2)
		        System.String local14 = stringArray[0]

		        System.Boolean boolean2 = System.Int32.TryParse()

		        if (boolean2 != False)
		            System.String local17 = stringArray[1]

		            System.Boolean boolean3 = System.Int32.TryParse()

		            if (boolean3 != False)

		                System.String string = worldStr.ToLowerInvariant()

		                System.Boolean boolean4 = System.String.Equals(string, "default") //(String a, String b)

		                if (boolean4 == False)

		                    System.String string2 = worldStr.ToLowerInvariant()

		                    System.Boolean boolean5 = System.String.Equals(string2, "server") //(String a, String b)

		                    if (boolean5 == False)

		                        System.String string3 = worldStr.ToLowerInvariant()

		                        System.Boolean boolean6 = System.String.Equals(string3, "client") //(String a, String b)

		                        if (boolean6 == False)

		                            System.String string4 = System.String.Concat("^eInvalid world '", worldStr, ". Expecting either Default, Server or Client") //(String str0, String str1, String str2)

		                            Engine.Console.StunConsole.Write(string4) //(String message)
		                        else

		                            Unity.Entities.World world = base.World

		                            ProjectM.ClientWorldManager existingSystem = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		                            Unity.Entities.World activeClientWorld = existingSystem.ActiveClientWorld
		                            world. = activeClientWorld

		                            if (constant52 != 0)
                                        goto INSN_1826195FE
                                    endif

		                            Engine.Console.StunConsole.Write("^eClient world not found") //(String message)
		                            ulong local41 = 0
		                            return local41
		                        endif
                                

		                        Unity.Entities.World world2 = base.World

		                        ProjectM.ServerWorldManager existingSystem2 = world2.GetExistingSystem<ProjectM.ServerWorldManager>()

		                        Unity.Entities.World serverWorld = existingSystem2.ServerWorld
		                        world. = serverWorld

		                        if (constant66 != 0)
                                    goto INSN_1826195FE
                                endif
		                    endif
                            

		                    Unity.Entities.World world3 = base.World
		                    world. = world3
		                endif
                        

		                if (constant74 != 0)

		                    INSN_1826195FE:
		                    ulong local48 = 0

		                    [instruction error - managed method being called is null]

		                    System.Boolean boolean7 = .Exists(local48) //(Entity entity)

		                    if (boolean7 == False)
                                goto INSN_182619625
                            endif

		                    INSN_182619625:
		                    //UNKNOWN CLASS OFFSET READ HERE

		                    System.String string5 = System.String.Concat()
		                else

		                    System.String string6 = System.String.Concat("^eInvalid Entity ID '", entityStr, "'. Expecting something like this 123262:3") //(String str0, String str1, String str2)
		                endif
                        
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Boolean TryParseEntity(System.String entityStr, Unity.Entities.Entity& entity)
		ulong local3 = 0
		entity.Index = local3
		ulong local4 = 0

		System.Boolean boolean = entityStr.Contains(":") //(String value)

		if (boolean != False)
		    System.Char[] local6 = new System.Char[1]
		    local6[0] = 58

		    System.String[] stringArray = entityStr.Split(local6, local4) //(Char[] separator, StringSplitOptions options)

		    if (stringArray.Length == 2)
		        System.String local9 = stringArray[0]

		        System.Boolean boolean2 = System.Int32.TryParse()

		        if (boolean2 != False)
		            System.String local12 = stringArray[1]

		            System.Boolean boolean3 = System.Int32.TryParse()
		            return boolean3
		        endif
                
		        ulong local15 = 0
		        return local15
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void DumpPrefabGUIDEntities(System.String worldStr, System.String componentStr, System.Boolean includeDisabled, System.Boolean includePrefabs)

		System.String string = worldStr.ToLowerInvariant()

		[instruction error - managed method being called is null]

		if (string == 0)

		    System.String string2 = worldStr.ToLowerInvariant()

		    [instruction error - managed method being called is null]

		    if (string2 == 0)

		        System.String string3 = worldStr.ToLowerInvariant()

		        [instruction error - managed method being called is null]

		        if (string3 == 0)
                    goto INSN_1826147C7
                endif

		        Unity.Entities.World world = base.World

		        ProjectM.ClientWorldManager existingSystem = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		        Unity.Entities.World activeClientWorld = existingSystem.ActiveClientWorld
		    else

		        Unity.Entities.World world2 = base.World

		        ProjectM.ServerWorldManager existingSystem2 = world2.GetExistingSystem<ProjectM.ServerWorldManager>()

		        Unity.Entities.World serverWorld = existingSystem2.ServerWorld
		    else

		        Unity.Entities.World world3 = base.World
		    endif
            

		    if (world3 == 0)
                goto INSN_1826147C7
            endif

		    ProjectM.DefaultWorldConsoleCommandSystem.DumpEntitySummaryForWorld()
		    return

		    INSN_1826147C7:

		    System.String string4 = System.String.Concat("^eWorld: ", worldStr, " not found") //(String str0, String str1, String str2)

		    Engine.Console.StunConsole.Write(string4) //(String message)

		    System.String string5 = System.String.Concat("^eWorld: ", worldStr, " not found") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string5) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void DumpEntitySummaryForWorld(System.String componentStr, System.Boolean includeDisabled, System.Boolean includePrefabs, Unity.Entities.World world)
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]

		if (includeDisabled == False)
		    ulong local8 = 0

		    Unity.Entities.TypeManager/TypeInfo[] allTypes = Unity.Entities.TypeManager.GetAllTypes()
		    System.Int32 length = allTypes.Length

		    if (local6 < length)
		        System.Int32 0 = 0
		         += 0

		        System.Type type = .Type

		        if (type != 0)

		            System.String name = type.Name
		        else
		        endif
                

		        [instruction error - managed method being called is null]

		        if (local6 != 0)
                    goto INSN_182613475
                endif
		        local6 += 1

		        INSN_182613475:
		        System.Int32 0 = 0
		         += 0
		        Unity.Entities.TypeManager/TypeInfo typeInfo = allTypes[]

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex()
		    endif
            

		    [instruction error - managed method being called is null]

		    if (local6 != 0)
                goto INSN_1826135A1
            endif

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    System.Int64 local21 = 1
		    Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		    System.Int64 local23 = 2
		    Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local24[0] = componentType2
		    local24[1] = local6

		    Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc()

		    if (entityQueryDesc == 0)
                goto INSN_182613580
            endif

		    if (entityQueryDesc == 0)
                goto INSN_1826142D2
            endif

		    INSN_182613580:
		    local22[0] = entityQueryDesc

		    INSN_1826135A1:

		    System.String string = System.String.Concat()

		    Engine.Console.StunConsole.Write(string) //(String message)

		    System.String string2 = System.String.Concat()

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    return
		endif
        

		Unity.Entities.EntityManager entityManager2 = world.EntityManager
		System.Int64 local39 = 1
		Unity.Entities.EntityQueryDesc[] local40 = new Unity.Entities.EntityQueryDesc[1]
		System.Int64 local41 = 1
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'PrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local42[0] = componentType3

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc()

		if (entityQueryDesc2 == 0)
            goto INSN_182613708
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_18261431A
        endif

		INSN_182613708:
		local40[0] = entityQueryDesc2

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray2 = .ToComponentDataArray<ProjectM.PrefabGUID>()
		ulong local58 = 0
		System.Int64 local59 = 0x2000
		System.Int32 3 = 3

		..ctor(local59, 3) //(Int32 capacity, Allocator allocator)

		while (local6 < )

		    ProjectM.DefaultWorldConsoleCommandSystem/PrefabDumpCategory prefabDumpCategory = ProjectM.DefaultWorldConsoleCommandSystem.FindCategory()

		    System.Boolean boolean = .TryGetValue(local40, local6) //(TKey key, TValue& item)
		    local6 += 1

		    .set_Item(local40, local6) //(TKey key, TValue value)
		    local6 += 1
		endwhile
        

		Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray(local58) //(Allocator allocator)
		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list = new System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>()

		list..ctor(local5) //(Int32 capacity)

		while (local6 < )

		    System.Int32 item = .Item

		    list.Add(local58) //(T item)
		    local6 += 1
		endwhile
        

		list.Sort()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		if ( == 0)
            goto INSN_182613989
        endif

		INSN_182613989:

		System.String string3 = System.String.Concat()

		System.String string4 = System.String.Format("Printing information about {0} entities with PrefabGUID{1}. Unique PrefabGUIDs: {2}", local70, string3, local73) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string4) //(String value)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "All", list) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_0 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_0

		if (<>9__54_0 != 0)
            goto INSN_182613AD2
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func..ctor(<>c, {'<DumpEntitySummaryForWorld>b__54_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 104
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func

		INSN_182613AD2:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list2 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "SpawnChainChild", list2) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_1 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_1

		if (<>9__54_1 != 0)
            goto INSN_182613BD2
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func2 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func2..ctor(<>c2, {'<DumpEntitySummaryForWorld>b__54_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 112
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func2

		INSN_182613BD2:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable2 = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func2) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list3 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable2) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "AIsAndAIAbilities", list3) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_2

		if (<>9__54_2 != 0)
            goto INSN_182613CD2
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func3 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func3..ctor(<>c3, {'<DumpEntitySummaryForWorld>b__54_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 120
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func3

		INSN_182613CD2:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable3 = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func3) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list4 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable3) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "PlayerAbilities", list4) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_3

		if (<>9__54_3 != 0)
            goto INSN_182613DD5
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c4 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func4 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func4..ctor(<>c4, {'<DumpEntitySummaryForWorld>b__54_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func4

		INSN_182613DD5:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable4 = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func4) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list5 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable4) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "MapIcons", list5) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_4 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_4

		if (<>9__54_4 != 0)
            goto INSN_182613EDB
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c5 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func5 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func5..ctor(<>c5, {'<DumpEntitySummaryForWorld>b__54_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 136
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func5

		INSN_182613EDB:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable5 = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func5) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list6 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable5) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "PlayerBuiltObjects", list6) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_5 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_5

		if (<>9__54_5 != 0)
            goto INSN_182613FE1
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c6 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func6 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func6..ctor(<>c6, {'<DumpEntitySummaryForWorld>b__54_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 144
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func6

		INSN_182613FE1:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable6 = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func6) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list7 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable6) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "OtherPlayerRelated", list7) //(World world, StringBuilder sb, String category, List`1 sortedList)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> <>9__54_6 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__54_6

		if (<>9__54_6 != 0)
            goto INSN_1826140E7
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c7 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean> func7 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Boolean>()

		func7..ctor(<>c7, {'<DumpEntitySummaryForWorld>b__54_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 152
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func7

		INSN_1826140E7:

		System.Collections.Generic.IEnumerable`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> iEnumerable7 = System.Linq.Enumerable.Where<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(list, func7) //(IEnumerable`1 source, Func`2 predicate)

		System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> list8 = System.Linq.Enumerable.ToList<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(iEnumerable7) //(IEnumerable`1 source)

		ProjectM.DefaultWorldConsoleCommandSystem.PrintData(world, stringBuilder, "Other", list8) //(World world, StringBuilder sb, String category, List`1 sortedList)

		Engine.Console.StunConsole.Write("Printed the information in the log file.") //(String message)

		System.String string5 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string5) //(Object message)

		.Dispose()

		.Dispose()
		local6 += 1
		throw new System.MissingMethodException()

		if (constant363 != 0)
            goto INSN_18261434A
        endif

		if (local6 == 0)
            goto INSN_18261421F
        endif
		System.Int32 -1 = 4294967295

		if ( != 0x473)
            goto INSN_18261421F
        endif

		INSN_18261421F:
		throw new System.MissingMethodException()

		if (constant370 != 0)
            goto INSN_182614355
        endif

		if (local6 == 0)
            goto INSN_182614260
        endif
		System.Int32 -1 = 4294967295

		if ( != 0x473)
            goto INSN_182614260
        endif

		INSN_182614260:
		throw new System.MissingMethodException()

		if (constant377 != 0)
            goto INSN_182614360
        endif
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void PrintData(Unity.Entities.World world, System.Text.StringBuilder sb, System.String category, System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry> sortedList)
		ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass55_0 enumeratorInstance = new ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass55_0()

		enumeratorInstance..ctor()

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		enumeratorInstance.prefabCollectionSystem = existingSystem
		System.Int64 local7 = 4
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String>[] local8 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String>[4]
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> <>9__55_0 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__55_0

		if (<>9__55_0 == 0)
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		    System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> func = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String>()

		    func..ctor(<>c, {'<PrintData>b__55_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 160
		    ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func
		endif
        

		if (<>9__55_0 == 0)
            goto INSN_182618249
        endif

		if (<>c == 0)
            goto INSN_182618621
        endif

		INSN_182618249:
		local8[0] = <>9__55_0
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> <>9__55_1 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__55_1

		if (<>9__55_1 != 0)
            goto INSN_18261830E
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> func2 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String>()

		func2..ctor(<>c2, {'<PrintData>b__55_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 168
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func2

		if (func2 == 0)
            goto INSN_182618326
        endif

		INSN_18261830E:

		if (<>c == 0)
            goto INSN_182618641
        endif

		INSN_182618326:
		local8[1] = func2
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> <>9__55_2 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__55_2

		if (<>9__55_2 != 0)
            goto INSN_1826183EB
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c3 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> func3 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String>()

		func3..ctor(<>c3, {'<PrintData>b__55_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 176
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func3

		if (func3 == 0)
            goto INSN_182618403
        endif

		INSN_1826183EB:

		if (<>c == 0)
            goto INSN_182618661
        endif

		INSN_182618403:
		local8[2] = func3
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String> func4 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.String>()

		func4..ctor(enumeratorInstance, {'<PrintData>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		if (func4 == 0)
            goto INSN_182618461
        endif

		if (func4 == 0)
            goto INSN_182618681
        endif

		INSN_182618461:
		local8[3] = func4

		System.String string = ProjectM.DefaultWorldConsoleCommandSystem.ListToStringWithColumns<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(sortedList, " | ", local8) //(List`1 list, String columnSeparator, Func`2[] columnToString)
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Int32> <>9__55_4 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9__55_4

		if (<>9__55_4 != 0)
            goto INSN_182618564
        endif
		ProjectM.DefaultWorldConsoleCommandSystem/<>c <>c4 = ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9
		System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Int32> func5 = new System.Func`2<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry,System.Int32>()

		func5..ctor(<>c4, {'<PrintData>b__55_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 184
		ProjectM.DefaultWorldConsoleCommandSystem/<>c.<>9 = func5

		INSN_182618564:

		System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>(sortedList, func5) //(IEnumerable`1 source, Func`2 selector)
		System.Int32 _size = sortedList._size

		System.String string2 = System.String.Format("SUMMARY - Category: {0}, Entity Count: {1}, Unique PrefabGUIDs: {2}", category, int32, int32) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder = sb.AppendLine(string2) //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.AppendLine(string) //(String value)

		System.Text.StringBuilder stringBuilder3 = sb.AppendLine()
		return
		throw new System.NullReferenceException()

		INSN_182618621:

		INSN_182618641:

		INSN_182618661:

		INSN_182618681:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.String ListToStringWithColumns(System.Collections.Generic.List`1<T> list, System.String columnSeparator, System.Func`2<T,System.String>[] columnToString)
		System.Int32 length = columnToString.Length
		System.Int32 length2 = columnToString.Length
		System.Int32[] local6 = new System.Int32[length]
		ulong local7 = 0
		ulong local8 = 0

		if (local8 < local6)
		    ulong local9 = 0

		    if (length > 0)
		        System.Func`2<T,System.String> func = columnToString[local9]
		        System.Int32 int32 = local6[local9]

		        if (constant13 != 0)
		        else
		            ulong local12 = 0
		        endif
                
		        local9 += 1
		        local6[0] = local12
		    endif
            
		    local7 += 1
		endif
        
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		ulong local15 = 0
		ulong local16 = 0

		if (local16 >= stringBuilder)
            goto INSN_185227E0F
        endif
		ulong local17 = 0

		if (length <= 0)
            goto INSN_185227DE1
        endif

		while (local17 != 0)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append()
		    System.Int32 int322 = local6[local17]
		    throw new System.IndexOutOfRangeException()

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append()
		    int322 += 1

		    if (int322 > 0)
		        System.Int64 local24 = 32

		        System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(local24) //(Char value)

		        if (int322 == 0)
		        endif
                
		        local17 += 1
		    endwhile
            
		    goto INSN_185227D63
            

		    System.Text.StringBuilder stringBuilder5 = stringBuilder.Append("
            ") //(String value)
		    local15 += 1

		    INSN_185227E0F:

		    stringBuilder.GetObjectData()
		    return constant38
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static ProjectM.DefaultWorldConsoleCommandSystem/PrefabDumpCategory FindCategory(Unity.Entities.World world, Unity.Entities.Entity entity)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.SpawnChainChild>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.MapIconPosition>(entity) //(Entity entity)

		    if (boolean2 == False)

		        System.Boolean boolean3 = .HasComponent<ProjectM.AiMove_Shared>(entity) //(Entity entity)

		        if (boolean3 == False)

		            System.Boolean boolean4 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		            if (boolean4 == False)

		                System.Boolean boolean5 = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		                if (boolean5 == False)

		                    System.Boolean boolean6 = .HasComponent<ProjectM.Attach>(entity) //(Entity entity)

		                    if (boolean6 == False)
                                goto INSN_18261568B
                            endif

		                    ProjectM.Attach componentData = .GetComponentData<ProjectM.Attach>(entity) //(Entity entity)

		                    System.Boolean boolean7 = .HasComponent<ProjectM.AiMove_Shared>()

		                    if (boolean7 != False)
                                goto INSN_1826156BB
                            endif

		                    System.Boolean boolean8 = .HasComponent<ProjectM.VampireTag>()

		                    if (boolean8 == False)
                                goto INSN_18261568B
                            endif

		                    System.Boolean boolean9 = .HasComponent<ProjectM.AbilityGroupSlot>(entity) //(Entity entity)

		                    if (boolean9 != False)
                                goto INSN_18261569B
                            endif

		                    System.Boolean boolean10 = .HasComponent<ProjectM.AbilityState>(entity) //(Entity entity)

		                    if (boolean10 != False)
                                goto INSN_18261569B
                            endif

		                    System.Boolean boolean11 = .HasComponent<ProjectM.AbilityCastCondition>(entity) //(Entity entity)

		                    if (boolean11 != False)
                                goto INSN_18261569B
                            endif
		                    return 6
		                endif
                        

		                ProjectM.EntityOwner componentData2 = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)

		                System.Boolean boolean12 = .HasComponent<ProjectM.AiMove_Shared>()

		                if (boolean12 != False)
                            goto INSN_1826156BB
                        endif

		                System.Boolean boolean13 = .HasComponent<ProjectM.VampireTag>()

		                if (boolean13 == False)

		                    INSN_18261568B:
		                    return 7

		                    INSN_18261569B:
		                    return 3
		                endif
                        
		                return 5
		            endif
                    
		            return 2
		        endif
                
		        return 4
		    endif
            
		    return 1
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void .cctor()
		System.Int32 26 = 26

		System.String folderPath = System.Environment.GetFolderPath(26) //(SpecialFolder folder)

		System.String string = System.IO.Path.Combine(folderPath, "..\LocalLow\Stunlock Studios\VRising") //(String path1, String path2)
		ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath = string
		System.Int32 26 = 26

		System.String folderPath2 = System.Environment.GetFolderPath(26) //(SpecialFolder folder)

		System.String string2 = System.IO.Path.Combine(folderPath2, "..\Local\Unity\Editor") //(String path1, String path2)
		 += 8
		ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath = string2
		System.Int32 26 = 26

		System.String folderPath3 = System.Environment.GetFolderPath(26) //(SpecialFolder folder)

		System.String string3 = System.IO.Path.Combine(folderPath3, "..\Local\Temp\Stunlock Studios\VRising\Crashes") //(String path1, String path2)
		 += 16
		ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath = string3



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.String <DumpBlobAssetMemoryFootprints>g__GetReadableTypeName|19_0(System.Type typeToFixNameFor)

		System.Boolean isGenericType = typeToFixNameFor.IsGenericType

		if (isGenericType != False)
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()

		    System.String name = typeToFixNameFor.Name

		    System.Int32 int32 = name.IndexOf("`") //(String value)
		    ulong local8 = 0

		    System.String string = name.Substring(local8, int32) //(Int32 startIndex, Int32 length)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append({'60' (constant value of type System.Char)}) //(Char value)

		    System.Type[] genericArguments = typeToFixNameFor.GetGenericArguments()
		    ulong local15 = 0
		    System.Int32 length = genericArguments.Length

		    if (local15 < length)
		        System.Type type = genericArguments[local15]

		        if (1 == 0)

		            System.Text.StringBuilder stringBuilder4 = stringBuilder.Append({'44' (constant value of type System.Char)}) //(Char value)
		        endif
                

		        System.String string2 = ProjectM.DefaultWorldConsoleCommandSystem.<DumpBlobAssetMemoryFootprints>g__GetReadableTypeName|19_0(type) //(Type typeToFixNameFor)

		        System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(string2) //(String value)
		        local15 += 1
		    endif
            

		    System.Text.StringBuilder stringBuilder6 = stringBuilder.Append({'62' (constant value of type System.Char)}) //(Char value)

		    System.String string3 = stringBuilder.ToString()
		    return string3
		endif
        

		System.String name2 = typeToFixNameFor.Name
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	static System.Void <DumpQueryArchetypes>g__AppendData|41_0(System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData> systemDatas, System.Text.StringBuilder builder)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 _size = systemDatas._size

		if (local3 < _size)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = systemDatas._items
		    T t = _items[local4]

		    System.String string = System.String.Format()

		    System.Text.StringBuilder stringBuilder = builder.AppendLine(string) //(String value)
		    ulong local13 = 0

		    if ( > 0)
		        ulong local14 = 0
		        ulong local15 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        System.String string2 = System.String.Format()

		        System.Text.StringBuilder stringBuilder2 = builder.AppendLine(string2) //(String value)
		        local13 += 1
		        local14 += 24
		    endwhile
            
		    goto INSN_182619BF8
            
		    local2 += 1
		    local4 += 24
		endif
        
		return

		INSN_182619BF8:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


