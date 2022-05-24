Type: ConsoleShared


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleShared
	static System.Boolean TryGetLocalUser(Unity.Entities.Entity& entity, Unity.Entities.World world)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		entity.Index = local2

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local8[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    System.Int32 int32 = .CalculateEntityCount()

		    if (int32 != 0)
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		        System.Boolean boolean = .HasComponent<ProjectM.Network.NetworkId>()

		        if (boolean != False)

		            ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>()

		            ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()

		            Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		            .Complete()

		            Unity.Entities.Entity item = .Item
		            entity.Index = item
		        else
		        endif
                
		        throw new System.MissingMethodException()

		        if (constant47 != 0)
                    goto INSN_182D29E88
                endif

		        if (local34 == 0)
                    goto INSN_182D29E20
                endif
		        System.UInt32 local36 = local34 - 1

		        if ( != 202)
                    goto INSN_182D29E20
                endif

		        INSN_182D29E20:
		    else
		        ulong local37 = 0
		        entity.Index = local37
		    endif
            

		    .Dispose()

		    if (constant53 != 0)
                goto INSN_182D29E93
            endif
		endif
        
		return world
		throw new System.NullReferenceException()

		INSN_182D29E88:

		INSN_182D29E93:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleShared
	static System.Boolean TryGetLocalCharacter(Unity.Entities.Entity& entity, Unity.Entities.World world)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = ProjectM.ConsoleShared.TryGetLocalUser(local2, world) //(Entity& entity, World world)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Controller>(local2) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = world.EntityManager

		        ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		        System.Int32 version = componentData.PreviouslyControlled.Version

		        System.Boolean boolean3 = .TryGetSyncedEntity(entity) //(Entity& entity)
		        return boolean3
		    endif
            
		    ulong local16 = 0
		    entity.Index = local16
		    return local16
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleShared
	static System.Void AppendUsers(Unity.Entities.World serverWorld, System.Text.StringBuilder sb, System.Boolean includeDisconnected)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = serverWorld.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<ProjectM.Network.User> nativeArray2 = .ToComponentDataArray<ProjectM.Network.User>()

		if ( > 0)
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (nativeArray2 != 0)
		        local4 += 1
		    endif
            

		    if (nativeArray2 == 0)
		    endif
            

		    System.String string = System.String.Format("There are {0} user(s) currently connected. {1} in total on the server:", nativeArray2, nativeArray2) //(String format, Object arg0, Object arg1)

		    System.Text.StringBuilder stringBuilder = sb.AppendLine(string) //(String value)

		    if ( <= 0)
                goto INSN_182D299A7
            endif
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (includeDisconnected != False)
                goto INSN_182D29742
            endif

		    if (stringBuilder == 0)
                goto INSN_182D29988
            endif

		    INSN_182D29742:
		    System.Int64 local23 = 8
		    System.Object[] local24 = new System.Object[8]
		    local24[0] = local24
		    local24[1] = local22
		    local24[2] = local22
		    local24[3] = local22
		    local24[4] = local22
		    local24[5] = local22
		    throw new System.IndexOutOfRangeException()
		    string local29 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xFFFFFFFFFFFFFFEC}" != 0 ? " (Admin)" : ""
		    throw new System.IndexOutOfRangeException()

		    System.String string2 = System.String.Format("uAcc: {0}, uId: {1}:{2}, uEnt: {3}:{4}, cName: {5}, Stat:{6}{7}", local24) //(String format, Object[] args)

		    System.Text.StringBuilder stringBuilder2 = .AppendLine(string2) //(String value)

		    INSN_182D29988:
		    local4 += 1

		    INSN_182D299A7:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleShared
	static System.Boolean IsDebug()
		ulong local0 = 0
		return local0



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleShared
	static System.Boolean IsEditor()
		ulong local0 = 0
		return local0


