Type: ClientWorldManager


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Int32 get_ClientWorldCount()
		ProjectM.CustomWorld[] clientWorlds = this.ClientWorlds
		System.Int32 length = clientWorlds.Length
		return length
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	Unity.Entities.World get_ActiveClientWorld()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GameBootstrap, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		    ProjectM.EditorSettings EditorSettings = _GameBootstrap2.<EditorSettings>k__BackingField
		    System.Int32 clientWorldToView = EditorSettings.ClientWorldToView
		    ProjectM.CustomWorld[] clientWorlds = this.ClientWorlds
		    System.Int32 length = clientWorlds.Length

		    if (length > clientWorldToView)
		        ProjectM.CustomWorld customWorld = clientWorlds[clientWorldToView]
		        Unity.Entities.World world = customWorld.World
		        return world
		    endif
            
		    ulong local12 = 0
		    return local12
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void InitializeGameBootstrap(ProjectM.GameBootstrap gameBootstrap)
		this._GameBootstrap = gameBootstrap



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		this._SteamPlatform = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void OnDestroy()

		this.DestroyClientWorlds()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void DestroyClientWorlds()
		ProjectM.CustomWorld[] clientWorlds = this.ClientWorlds

		if (clientWorlds != 0)
		    ulong local2 = 0

		    while (local2 < clientWorlds.Length)
		        ProjectM.CustomWorld customWorld = clientWorlds[local2]

		        customWorld.Dispose()
		        ProjectM.CustomWorld[] clientWorlds2 = this.ClientWorlds
		        local2 += 1
		    endwhile
            
		    ulong local6 = 0
		    ProjectM.CustomWorld[] local7 = new ProjectM.CustomWorld[local6]
		    this.ClientWorlds = local7
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void BeginCreateClientWorlds(System.Int32 numClientWorlds, System.Boolean canAutoConnect)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.ClientWorldManager/<>c__DisplayClass11_0 enumeratorInstance = new ProjectM.ClientWorldManager/<>c__DisplayClass11_0()

		enumeratorInstance..ctor()

		this.DestroyClientWorlds()
		ulong local11 = 0

		System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems = ProjectM.Bootstrap.GetAllSystems(local11) //(Boolean requireExecuteAlways)
		ProjectM.CustomWorld[] local13 = new ProjectM.CustomWorld[numClientWorlds]
		this.ClientWorlds = local13
		ProjectM.CustomWorld[] clientWorlds = this.ClientWorlds
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap

		if (local4 < clientWorlds.Length)
		    ProjectM.EditorSettings EditorSettings = _GameBootstrap.<EditorSettings>k__BackingField

		    if (local4 != EditorSettings.ClientWorldToView)

		        ProjectM.CustomWorld customWorld = this.CreateWorld(allSystems, local4) //(IReadOnlyList`1 allSystems, Int32 i)
		        throw new System.IndexOutOfRangeException()
		    endif
            
		    local4 += 1
		endif
        
		ProjectM.EditorSettings EditorSettings2 = _GameBootstrap.<EditorSettings>k__BackingField
		System.Int32 clientWorldToView = EditorSettings2.ClientWorldToView

		ProjectM.CustomWorld customWorld2 = this.CreateWorld(allSystems, clientWorldToView) //(IReadOnlyList`1 allSystems, Int32 i)

		if (customWorld2 == 0)
            goto INSN_1824719BF
        endif

		if (customWorld2 == 0)
            goto INSN_182472108
        endif

		INSN_1824719BF:
		clientWorldToView += 4
		customWorld2. = customWorld2
		ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		ulong local27 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstrap2, local27) //(Object x, Object y)

		if (boolean != False)
            goto INSN_182471A95
        endif
		ProjectM.CustomWorld[] clientWorlds2 = this.ClientWorlds

		if (clientWorlds2 == 0)
            goto INSN_182471AC0
        endif
		System.Int32 length = clientWorlds2.Length

		if (local4 >= length)
            goto INSN_182471AC0
        endif
		ProjectM.GameBootstrap _GameBootstrap3 = this._GameBootstrap
		ProjectM.CustomWorld customWorld3 = clientWorlds2[local4]
		ulong local34 = 0
		Unity.Entities.World world = customWorld3.World

		_GameBootstrap3.AddOrUpdatePhysicsSingleton(world, local34) //(World targetWorld, Boolean disableDynamicPhysics)
		local4 += 1

		INSN_182471A95:

		UnityEngine.Debug.LogError("Missing GameBootstrap") //(Object message)

		INSN_182471AC0:
		ProjectM.GameBootstrap _GameBootstrap4 = this._GameBootstrap
		ProjectM.EditorSettings EditorSettings3 = _GameBootstrap4.<EditorSettings>k__BackingField

		System.String serverConnectAddress = EditorSettings3.ServerConnectAddress
		System.String connectPassword = EditorSettings3.ConnectPassword
		enumeratorInstance.password = connectPassword

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int64 local44 = 1
		Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameConnect' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local45[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Collections.NativeArray`1<ProjectM.GameConnect> nativeArray = .ToComponentDataArray<ProjectM.GameConnect>()

		if ( == 0)
            goto INSN_182471CFB
        endif

		System.String string = .ToString()

		if ( != 0)
            goto INSN_182471C20
        endif

		System.String string2 = System.String.Format("Found GameConnect Data! Address: {0} ServerSaveName: {1}", string, string) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string2) //(Object message)

		System.String string3 = .ToString()

		System.String string4 = .ToString()
		enumeratorInstance.password = string4

		INSN_182471CFB:
		throw new System.MissingMethodException()

		if (local4 != 0)
            goto INSN_182472154
        endif

		if (local44 == 0)
            goto INSN_182471D5A
        endif
		System.UInt32 local70 = local44 - 1

		if ( != 367)
            goto INSN_182471D5A
        endif

		INSN_182471D5A:
		ulong local71 = 0

		.Dispose()

		if (constant96 != 0)
            goto INSN_18247215F
        endif

		System.Boolean boolean2 = Stunlock.Network.ConnectAddress.TryParse()

		if (boolean2 != False)
            goto INSN_182471DDA
        endif

		System.String string5 = System.String.Concat("Attempting to connect via invalid connect address: ", string3) //(String str0, String str1)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_182471DDA:

		if (local71 >= )
            goto INSN_182471F5D
        endif
		ProjectM.ClientWorldManager/<>c__DisplayClass11_1 enumeratorInstance2 = new ProjectM.ClientWorldManager/<>c__DisplayClass11_1()

		enumeratorInstance2..ctor()
		enumeratorInstance2.CS$<>8__locals1 = enumeratorInstance
		  = local71.
		enumeratorInstance2.clientWorld = local71

		if (constant107 == 0)
            goto INSN_182471ED6
        endif
		  = enumeratorInstance.
		System.Action`4<System.Boolean,Steamworks.EResult,System.Byte[],Steamworks.CSteamID> action = new System.Action`4<System.Boolean,Steamworks.EResult,System.Byte[],Steamworks.CSteamID>()

		action..ctor(enumeratorInstance2, {'<BeginCreateClientWorlds>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		local45.GetAuthSessionTicket(action) //(Action`4 onGetAuthSessionTicketResponse)

		INSN_182471ED6:
		  = action.

		if (local71 == "{il2cpp array field local45->}")
            goto INSN_182471F56
        endif
		Unity.Entities.World clientWorld = enumeratorInstance2.clientWorld

		ProjectM.ClientPresentationSystemGroup existingSystem = clientWorld.GetExistingSystem<ProjectM.ClientPresentationSystemGroup>()
		ulong local85 = 0

		existingSystem.Enabled = local85
		Unity.Entities.World clientWorld2 = enumeratorInstance2.clientWorld

		ProjectM.InputGroup existingSystem2 = clientWorld2.GetExistingSystem<ProjectM.InputGroup>()
		ulong local89 = 0

		existingSystem2.Enabled = local89

		INSN_182471F56:
		local71 += 1

		INSN_182471F5D:
		ulong local90 = 0
		ulong local91 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_1824720CD
        endif
		  = enumeratorInstance2.
		  = local90.
		  = local91.

		if (local90 <= boolean3)
            goto INSN_1824720CD
        endif
		  = local71.

		if (local71 == 0)
            goto INSN_1824720CD
        endif
		  = enumeratorInstance2.
		ulong local93 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		if (boolean4 == False)
            goto INSN_1824720B9
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity = .CreateEntity()

		[instruction error - managed method being called is null]
		  = local93.

		.AddComponentObject(entity, local93) //(Entity entity, Object componentData)

		INSN_1824720B9:

		.InstantiateMagicaPhysics()

		INSN_1824720CD:
		return
		throw new System.NullReferenceException()

		INSN_182472108:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	ProjectM.CustomWorld CreateWorld(System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems, System.Int32 i)

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Client_", string) //(String str0, String str1)
		Unity.Entities.World world = new Unity.Entities.World()

		world..ctor(string2, 9) //(String name, WorldFlags flags)

		Unity.Entities.World world2 = base.World

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ClientInitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ClientSimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ClientPresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		ProjectM.CustomWorld customWorld = ProjectM.CustomWorldSpawning.SetupWorldWithCustomRootGroups(world, world2, 4, allSystems, typeFromHandle, typeFromHandle2, typeFromHandle3) //(World world, World parentTickerWorld, WorldType worldType, IEnumerable`1 allSystems, Type initializationSystemGroupType, Type simulationSystemGroupType, Type presentationSystemGroupType)

		ProjectM.ClientInitializationSystemGroup existingSystem = world.GetExistingSystem<ProjectM.ClientInitializationSystemGroup>()

		existingSystem.Update()

		ProjectM.ClientBootstrapSystem existingSystem2 = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap

		existingSystem2.BeginSetupClient(_GameBootstrap) //(GameBootstrap gameBootstrap)
		return customWorld
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void OnUpdate()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstrap, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		    ProjectM.EditorSettings EditorSettings = _GameBootstrap2.<EditorSettings>k__BackingField

		    if (EditorSettings.AutoConnect == False)
		        ProjectM.CustomWorld[] clientWorlds = this.ClientWorlds
		        ulong local8 = 0
		        System.Int32 length = clientWorlds.Length

		        while (local8 < length)
		            local8 += 1
		        endwhile
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void AddOrUpdatePhysicsSingleton()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstrap, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.CustomWorld[] clientWorlds = this.ClientWorlds

		    if (clientWorlds == 0)
                goto INSN_1824716E0
            endif
		    ulong local6 = 0
		    System.Int32 length = clientWorlds.Length

		    if (local6 >= length)
                goto INSN_1824716E0
            endif
		    ProjectM.CustomWorld customWorld = clientWorlds[local6]
		    ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		    Unity.Entities.World world = customWorld.World
		    ulong local12 = 0

		    _GameBootstrap2.AddOrUpdatePhysicsSingleton(world, local12) //(World targetWorld, Boolean disableDynamicPhysics)
		    local6 += 1
		endif
        

		UnityEngine.Debug.LogError("Missing GameBootstrap") //(Object message)
		return

		INSN_1824716E0:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void .ctor()
		ulong local1 = 0
		ProjectM.CustomWorld[] local2 = new ProjectM.CustomWorld[local1]
		this.ClientWorlds = local2

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientWorldManager
	System.Void OnCreateForCompiler()

		base..ctor()
		return


