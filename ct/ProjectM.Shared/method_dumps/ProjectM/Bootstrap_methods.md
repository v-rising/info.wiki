Type: Bootstrap


	Generated Pseudocode:

	Declaring Type: ProjectM.Bootstrap
	System.Boolean Unity.Entities.ICustomBootstrap.Initialize(System.String defaultWorldName)
		ulong local2 = 0
		ulong local4 = 0

		ProjectM.LogCatcher.Initialize(local4, "custom") //(Options options, String customLogName)
		ulong local5 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		ulong local7 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.String string = .ToString("yyyy-MM-dd HH:mm:ss") //(String format)
		System.String fullVersionString = versionData.FullVersionString

		System.String string2 = System.String.Concat("Bootstrap - Time: ", string, ", Version: ", fullVersionString) //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string2) //(Object message)

		UnityEngine.Debug.Log("SLS_COLLECTIONS_CHECKS defined.") //(Object message)
		ulong local15 = 0

		[instruction error - managed method being called is null]

		if (string2 == 0)
		    ulong local16 = 0

		    System.String systemInformationString = ProjectM.SystemInfoHelper.GetSystemInformationString()

		    UnityEngine.Debug.Log(systemInformationString) //(Object message)
		endif
        

		System.String string3 = System.String.Concat("Bootstrapping World: ", defaultWorldName) //(String str0, String str1)

		UnityEngine.Debug.Log(string3) //(Object message)

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1827B1222
        endif

		[instruction error - managed method being called is null]

		if (string3 == 0)
            goto INSN_1827B1258
        endif
		System.Int64 local27 = 1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Editor World", local27) //(String name, Boolean includeInactive)

		if (world == 0)
            goto INSN_1827B1258
        endif

		world.Dispose()

		INSN_1827B1222:
		ulong local30 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)
            goto INSN_1827B1258
        endif

		UnityEngine.Debug.LogError("Booting Editor World while playing?") //(Object message)

		INSN_1827B1258:
		Unity.Entities.World world2 = new Unity.Entities.World()

		world2..ctor()
		 += 8
		Unity.Entities.World.s_AllWorlds = world2
		ulong local36 = 0
		System.Int32 1 = 1

		System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems = Unity.Entities.DefaultWorldInitialization.GetAllSystems(1, local36) //(WorldSystemFilterFlags filterFlags, Boolean requireExecuteAlways)

		ProjectM.WorldType worldType = this.FindWorldType(world2, allSystems) //(World world, IEnumerable`1 systems)
		System.Int32 local42 = worldType.value__
		System.Int32 local43 = worldType.value__

		System.Collections.Generic.HashSet`1<System.Type> hashSet = ProjectM.CustomWorldSpawning.FilterSystemsForWorldType()

		System.Type[] typeArray = System.Linq.Enumerable.ToArray<System.Type>(hashSet) //(IEnumerable`1 source)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		ProjectM.CustomWorldSpawning.AddSystemsToWorld()

		Unity.Entities.ScriptBehaviourUpdateOrder.AddWorldToCurrentPlayerLoop(world2) //(World world)
		System.Int64 local53 = 1
		return local53
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Bootstrap
	static System.Collections.Generic.IReadOnlyList`1<System.Type> GetAllSystems(System.Boolean requireExecuteAlways)
		System.Int32 1 = 1

		System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems = Unity.Entities.DefaultWorldInitialization.GetAllSystems(1, requireExecuteAlways) //(WorldSystemFilterFlags filterFlags, Boolean requireExecuteAlways)
		return allSystems



	Generated Pseudocode:

	Declaring Type: ProjectM.Bootstrap
	ProjectM.WorldType FindWorldType(Unity.Entities.World world, System.Collections.Generic.IEnumerable`1<System.Type> systems)

		System.Boolean boolean = System.Linq.Enumerable.Any<System.Type>(systems) //(IEnumerable`1 source)

		if (boolean != False)

		    System.Type type = System.Linq.Enumerable.First<System.Type>(systems) //(IEnumerable`1 source)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameObjectConversionSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isSubclassOf = type.IsSubclassOf(typeFromHandle) //(Type c)

		    if (isSubclassOf != False)
		    else
		        System.Func`2<System.Type,System.Boolean> <>9__4_0 = ProjectM.Bootstrap/<>c.<>9__4_0

		        if (<>9__4_0 == 0)
		            ProjectM.Bootstrap/<>c <>c = ProjectM.Bootstrap/<>c.<>9
		            System.Func`2<System.Type,System.Boolean> func = new System.Func`2<System.Type,System.Boolean>()

		            func..ctor(<>c, {'<FindWorldType>b__4_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.Bootstrap/<>c.<>9 = func
		        endif
                

		        System.Boolean boolean2 = System.Linq.Enumerable.Any<System.Type>(systems, <>9__4_0) //(IEnumerable`1 source, Func`2 predicate)

		        if (boolean2 != False)
                    goto INSN_1827B0ED0
                endif
		        System.String Name = world.<Name>k__BackingField

		        [instruction error - managed method being called is null]

		        INSN_1827B0ED0:
		        System.Int64 local18 = 128
		    endif
            
		    return local18
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Bootstrap
	System.Void .ctor()
		this.DefaultWorldName = "Default World"
		this.EditorWorldName = "Editor World"

		base..ctor()
		return


