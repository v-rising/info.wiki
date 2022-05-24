Type: CustomWorldSpawning


	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static Unity.Entities.World SpawnAndSetupBasicWorld(ProjectM.WorldType worldType, System.String customName, System.Boolean registerUpdateAndRenderInPlayerLoop)

		if (customName == 0)
		      = registerUpdateAndRenderInPlayerLoop.
		endif
        
		Unity.Entities.World world = new Unity.Entities.World()

		world..ctor(customName, 9) //(String name, WorldFlags flags)
		ulong local6 = 0
		System.Int32 1 = 1

		System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems = Unity.Entities.DefaultWorldInitialization.GetAllSystems(1, local6) //(WorldSystemFilterFlags filterFlags, Boolean requireExecuteAlways)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local15 = 0

		System.Collections.Generic.HashSet`1<System.Type> hashSet = ProjectM.CustomWorldSpawning.FilterSystemsForWorldType()

		System.Type[] typeArray = System.Linq.Enumerable.ToArray<System.Type>(hashSet) //(IEnumerable`1 source)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		ProjectM.CustomWorldSpawning.AddSystemsToWorld()

		if (registerUpdateAndRenderInPlayerLoop == False)
            goto INSN_1813CEE77
        endif

		Unity.Entities.ScriptBehaviourUpdateOrder.AddWorldToCurrentPlayerLoop(world) //(World world)

		INSN_1813CEE77:
		return world
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Collections.Generic.HashSet`1<System.Type> FilterSystemsForWorldType(ProjectM.WorldType worldType, System.Collections.Generic.IEnumerable`1<System.Type> systems, System.Nullable`1<ProjectM.ApplicationType> applicationType)
		System.Int32 local3 = worldType.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Collections.Generic.HashSet`1<System.Type> hashSet = ProjectM.CustomWorldSpawning.FilterSystemsForWorldType()
		return hashSet



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Collections.Generic.HashSet`1<System.Type> FilterSystemsForWorldType(ProjectM.WorldType worldType, System.Collections.Generic.IEnumerable`1<System.Type> systems, System.Boolean includeInitializationSystemGroup, System.Boolean includeSimulationSystemGroup, System.Boolean includePresentationSystemGroup, System.Nullable`1<ProjectM.ApplicationType> applicationType)
		System.Int32 local6 = worldType.value__

		if (includeInitializationSystemGroup != False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		else
		endif
        

		if (includeSimulationSystemGroup == False)
            goto INSN_1813CD9AB
        endif

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		INSN_1813CD9AB:

		if ( == 0)
            goto INSN_1813CD9E8
        endif

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		INSN_1813CD9E8:
		ulong local15 = 0

		System.Collections.Generic.HashSet`1<System.Type> hashSet = ProjectM.CustomWorldSpawning.FilterSystemsForWorldType()
		return hashSet



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Collections.Generic.HashSet`1<System.Type> FilterSystemsForWorldType(ProjectM.WorldType worldType, System.Collections.Generic.IEnumerable`1<System.Type> systems, System.Type initializationSystemGroupType, System.Type simulationSystemGroupType, System.Type presentationSystemGroupType, System.Nullable`1<ProjectM.ApplicationType> applicationType)
		System.Int32 local7 = worldType.value__
		ulong local8 = 0

		ProjectM.WorldTypeConfig worldTypeConfig = ProjectM.CustomWorldSpawning.GetWorldTypeConfig()

		if (worldTypeConfig != 0)

		    System.Boolean requireExplicitSpawnInWorldDeclaration = worldTypeConfig.RequireExplicitSpawnInWorldDeclaration
		else
		endif
        
		System.Boolean local12 = local8 != 0

		if ( != local8)
            goto INSN_1813CD4EF
        endif
		ProjectM.ApplicationType _ApplicationType = GameVersionUtils._ApplicationType

		..ctor(_ApplicationType) //(T value)

		INSN_1813CD4EF:
		System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet..ctor()

		if (hashSet == 0)
            goto INSN_1813CD7FC
        endif

		if (local8 < local17)
		    local8 += local8

		    if (local8 == local17)
                goto INSN_1813CD7E2
            endif
		    local8 += 1
		endif
        
		  = hashSet.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom()

		if (isAssignableFrom == False)
            goto INSN_1813CD650
        endif

		[instruction error - managed method being called is null]

		if (isAssignableFrom == False)
		endwhile
        
		goto INSN_1813CD8A7
        

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom2 = typeFromHandle2.IsAssignableFrom()

		if (isAssignableFrom2 == False)
            goto INSN_1813CD6DB
        endif

		[instruction error - managed method being called is null]

		if (isAssignableFrom2 == False)

		    INSN_1813CD6DB:

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom3 = typeFromHandle3.IsAssignableFrom()

		    if (isAssignableFrom3 == False)
                goto INSN_1813CD761
            endif

		    [instruction error - managed method being called is null]

		    if (isAssignableFrom3 == False)

		        INSN_1813CD761:

		        ProjectM.ApplicationType value = .Value
		        System.Int32 local32 = value.value__

		        System.Boolean boolean = ProjectM.CustomWorldSpawning.ShouldSpawnInWorld()

		        if (boolean != False)

		            System.Boolean boolean2 = ProjectM.CustomWorldSpawning.DoesAnyRootGroupExist()

		            if (boolean2 != False)

		                System.Boolean boolean3 = hashSet.Add()

		                INSN_1813CD7E2:
		                hashSet += hashSet
		                boolean3 += constant48

		                INSN_1813CD7FC:

		                if (hashSet == 0)
                            goto INSN_1813CD833
                        endif

		                INSN_1813CD833:

		                if (local36 != 0)
                            goto INSN_1813CD8AD
                        endif

		                if (worldTypeConfig == 0)
                            goto INSN_1813CD879
                        endif
		                System.Collections.Generic.HashSet`1<System.Type> _AdditionalSystems = worldTypeConfig._AdditionalSystems

		                if (_AdditionalSystems == 0)
                            goto INSN_1813CD85B
                        endif

		                hashSet.UnionWith(_AdditionalSystems) //(IEnumerable`1 other)

		                INSN_1813CD85B:
		                System.Collections.Generic.HashSet`1<System.Type> _ExcludedSystems = worldTypeConfig._ExcludedSystems

		                if (_ExcludedSystems == 0)
                            goto INSN_1813CD879
                        endif

		                hashSet.ExceptWith(_ExcludedSystems) //(IEnumerable`1 other)

		                INSN_1813CD879:
		                return hashSet
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_1813CD8A7:
		                throw new System.NullReferenceException()

		                INSN_1813CD8AD:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Boolean ShouldSpawnInWorld(System.Type systemType, ProjectM.WorldType worldType, ProjectM.ApplicationType application, System.Boolean requireExplicitSpawnInWorldAttribute)
		System.Int32 local4 = application.value__
		System.Int32 local5 = worldType.value__
		ProjectM.CustomWorldSpawning/<>c__DisplayClass5_0 enumeratorInstance = new ProjectM.CustomWorldSpawning/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		enumeratorInstance.worldType = local5
		enumeratorInstance.application = local4

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SpawnInWorldAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object[] customAttributes = systemType.GetCustomAttributes(typeFromHandle, True) //(Type attributeType, Boolean inherit)

		if (customAttributes == 0)
		else

		    if (customAttributes == 0)
                goto INSN_1813CEB8E
            endif
		endif
        

		if (requireExplicitSpawnInWorldAttribute != False)
            goto INSN_1813CEA6D
        endif

		if (customAttributes.Length == 0)
            goto INSN_1813CEB75
        endif

		INSN_1813CEA6D:
		System.Func`2<ProjectM.SpawnInWorldAttribute,System.Boolean> func = new System.Func`2<ProjectM.SpawnInWorldAttribute,System.Boolean>()

		func..ctor(enumeratorInstance, {'<ShouldSpawnInWorld>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Boolean boolean = System.Linq.Enumerable.Any<ProjectM.SpawnInWorldAttribute>(customAttributes, func) //(IEnumerable`1 source, Func`2 predicate)

		if (boolean != False)
            goto INSN_1813CEAC4
        endif
		return boolean

		INSN_1813CEAC4:

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SpawnInApplicationAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object[] customAttributes2 = systemType.GetCustomAttributes(typeFromHandle2, True) //(Type attributeType, Boolean inherit)

		if (customAttributes2 == 0)
            goto INSN_1813CEB82
        endif

		if (customAttributes2.Length == 0)
            goto INSN_1813CEB75
        endif
		System.Func`2<ProjectM.SpawnInApplicationAttribute,System.Boolean> func2 = new System.Func`2<ProjectM.SpawnInApplicationAttribute,System.Boolean>()

		func2..ctor()

		System.Boolean boolean2 = System.Linq.Enumerable.Any<ProjectM.SpawnInApplicationAttribute>(customAttributes2, func2) //(IEnumerable`1 source, Func`2 predicate)

		INSN_1813CEB75:
		throw new System.NullReferenceException()

		INSN_1813CEB8E:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Boolean DoesAnyRootGroupExist(System.Type systemType, System.Type initializationSystemGroupType, System.Type simulationSystemGroupType, System.Type presentationSystemGroupType)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UpdateInGroupAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object[] customAttributes = systemType.GetCustomAttributes(typeFromHandle, True) //(Type attributeType, Boolean inherit)

		if (customAttributes.Length != 0)
		    ulong local7 = 0
		    System.Int32 length = customAttributes.Length

		    if (local7 >= length)
                goto INSN_1813CD25C
            endif
		    System.Object object = customAttributes[local7]
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == UpdateInGroupAttribute)
		    else
		        ulong local10 = 0
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != UpdateInGroupAttribute)
                goto INSN_1813CD069
            endif

		    INSN_1813CD069:
		    ulong local11 = 0
		      = object.

		    System.Boolean boolean = ProjectM.CustomWorldSpawning.DoesAnyRootGroupExist(local11, initializationSystemGroupType, simulationSystemGroupType, presentationSystemGroupType) //(Type systemType, Type initializationSystemGroupType, Type simulationSystemGroupType, Type presentationSystemGroupType)

		    if (boolean != False)
                goto INSN_1813CD098
            endif
		    local7 += 1

		    INSN_1813CD098:
		else

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom = typeFromHandle2.IsAssignableFrom(systemType) //(Type c)

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom2 = typeFromHandle3.IsAssignableFrom(systemType) //(Type c)

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom3 = typeFromHandle4.IsAssignableFrom(systemType) //(Type c)

		    if (typeFromHandle4 == 0)
                goto INSN_1813CD2A9
            endif

		    System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom4 = typeFromHandle5.IsAssignableFrom(systemType) //(Type c)

		    if (isAssignableFrom4 != False)
                goto INSN_1813CD2CA
            endif

		    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom5 = typeFromHandle6.IsAssignableFrom(systemType) //(Type c)

		    if (isAssignableFrom5 != False)
                goto INSN_1813CD2A9
            endif

		    System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom6 = typeFromHandle7.IsAssignableFrom(systemType) //(Type c)

		    if (isAssignableFrom6 == False)

		        INSN_1813CD25C:
		    else

		        [instruction error - managed method being called is null]
		    endif
            
		    return isAssignableFrom6

		    INSN_1813CD2A9:

		    if ( == 4)
                goto INSN_1813CD2C0
            endif

		    if ( != 0)
                goto INSN_1813CD2C0
            endif

		    INSN_1813CD2C0:

		    INSN_1813CD2CA:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static ProjectM.CustomWorld SetupWorldWithCustomRootGroups(Unity.Entities.World world, Unity.Entities.World parentTickerWorld, ProjectM.WorldType worldType, System.Type initializationSystemGroupType, System.Type simulationSystemGroupType, System.Type presentationSystemGroupType)
		System.Int32 local6 = worldType.value__
		Unity.Entities.World DefaultGameObjectInjectionWorld = Unity.Entities.World.<DefaultGameObjectInjectionWorld>k__BackingField
		 += 8
		Unity.Entities.World.s_AllWorlds = world
		ulong local8 = 0
		System.Int32 1 = 1

		System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems = Unity.Entities.DefaultWorldInitialization.GetAllSystems(1, local8) //(WorldSystemFilterFlags filterFlags, Boolean requireExecuteAlways)
		 += 8
		Unity.Entities.World.s_AllWorlds = DefaultGameObjectInjectionWorld

		ProjectM.CustomWorld customWorld = ProjectM.CustomWorldSpawning.SetupWorldWithCustomRootGroups()
		return customWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static ProjectM.WorldTypeConfig GetWorldTypeConfig(ProjectM.WorldType worldType)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WorldType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String string = typeFromHandle.ToString()
		local5 = typeFromHandle

		System.Reflection.MemberInfo[] member = typeFromHandle.GetMember(string) //(String name)

		System.Reflection.MemberInfo memberInfo = System.Linq.Enumerable.FirstOrDefault<System.Reflection.MemberInfo>(member) //(IEnumerable`1 source)
		ulong local10 = 0

		System.Boolean boolean = System.Reflection.MemberInfo.op_Equality(memberInfo, local10) //(MemberInfo left, MemberInfo right)

		if (boolean == False)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'WorldTypeConfigAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    ulong local14 = 0

		    System.Object[] customAttributes = memberInfo.GetCustomAttributes(typeFromHandle2, local14) //(Type attributeType, Boolean inherit)

		    System.Object object = System.Linq.Enumerable.FirstOrDefault<System.Object>(customAttributes) //(IEnumerable`1 source)

		    if (object != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local17 = 0

		        if (object == 0)
                    goto INSN_1813CDE6C
                endif
		          = object.
		        ulong local20 = 0

		        System.Boolean boolean2 = memberInfo.Equals(local20) //(Object obj)

		        if (boolean2 == False)
		              = object.

		            System.Object object2 = System.Activator.CreateInstance()
		              = object2.

		            System.String string2 = System.String.Concat()

		            UnityEngine.Debug.LogError(string2) //(Object message)
		            ulong local27 = 0
		            return local27
		        endif
                
		        ulong local28 = 0
		        return local28
		        throw new System.NullReferenceException()

		        INSN_1813CDE6C:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static ProjectM.CustomWorld SetupWorldWithCustomRootGroups(Unity.Entities.World world, Unity.Entities.World parentTickerWorld, ProjectM.WorldType worldType, System.Collections.Generic.IEnumerable`1<System.Type> allSystems, System.Type initializationSystemGroupType, System.Type simulationSystemGroupType, System.Type presentationSystemGroupType)
		System.Int32 local7 = worldType.value__
		ProjectM.CustomWorld customWorld = new ProjectM.CustomWorld()

		customWorld..ctor()
		customWorld.ParentWorld = parentTickerWorld
		customWorld.World = world
		System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem> list = new System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem>()

		list..ctor()
		customWorld._ParentedSystems = list
		ulong local11 = 0

		System.Collections.Generic.HashSet`1<System.Type> hashSet = ProjectM.CustomWorldSpawning.FilterSystemsForWorldType()

		System.Type[] typeArray = System.Linq.Enumerable.ToArray<System.Type>(hashSet) //(IEnumerable`1 source)

		ProjectM.CustomWorldSpawning.AddSystemsToWorld()

		[instruction error - managed method being called is null]

		if (typeArray != 0)
		else

		    Unity.Entities.ComponentSystemBase existingSystem = world.GetExistingSystem()

		    if (existingSystem == 0)
		    else
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local21 = 0

		        if (existingSystem == 0)
                    goto INSN_1813CE8C0
                endif
		    endif
            

		    [instruction error - managed method being called is null]

		    if (local21 == 0)
                goto INSN_1813CE73C
            endif

		    INSN_1813CE73C:

		    Unity.Entities.ComponentSystemBase existingSystem2 = world.GetExistingSystem()

		    if (existingSystem2 != 0)
                goto INSN_1813CE767
            endif

		    INSN_1813CE767:
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local26 = 0

		    if (existingSystem2 == 0)
                goto INSN_1813CE8B7
            endif

		    [instruction error - managed method being called is null]

		    if (local26 != 0)
                goto INSN_1813CE82E
            endif

		    Unity.Entities.ComponentSystemBase existingSystem3 = world.GetExistingSystem()

		    if (existingSystem3 == 0)
                goto INSN_1813CE82E
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local31 = 0

		    if (existingSystem3 == 0)
                goto INSN_1813CE8AE
            endif

		    INSN_1813CE82E:

		    if (existingSystem == 0)
                goto INSN_1813CE84B
            endif

		    existingSystem.SortSystems()

		    ProjectM.CustomWorldSpawning.TrySetupTicking()

		    INSN_1813CE84B:

		    if (existingSystem2 == 0)
                goto INSN_1813CE868
            endif

		    existingSystem2.SortSystems()

		    ProjectM.CustomWorldSpawning.TrySetupTicking()

		    INSN_1813CE868:

		    if (existingSystem3 == 0)
                goto INSN_1813CE885
            endif

		    existingSystem3.SortSystems()

		    ProjectM.CustomWorldSpawning.TrySetupTicking()

		    INSN_1813CE885:
		    return customWorld
		    throw new System.NullReferenceException()

		    INSN_1813CE8C0:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Void AddSystemsToWorld(Unity.Entities.World world, ProjectM.WorldType worldType, System.Type[] systemTypes, System.Type initializationSystemGroupType, System.Type simulationSystemGroupType, System.Type presentationSystemGroupType, ProjectM.CustomWorld customWorld)
		. = 18446744073709551614
		System.Int32 local7 = worldType.value__
		ulong local8 = 0
		ulong local9 = 0

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		System.Boolean boolean = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager3 = world.EntityManager

		System.Boolean boolean2 = .AddComponent<ProjectM.CustomWorldSpawning/ReservedEntityIndex>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager4 = world.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WorldTypeSingleton' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local22[0] = componentType

		Unity.Entities.Entity entity2 = .CreateEntity(local22) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager5 = world.EntityManager

		.SetComponentData<ProjectM.WorldTypeSingleton>()

		if (constant57 != 0)
		    ulong local31 = 0

		    ..ctor()

		    Unity.Entities.EntityManager entityManager6 = world.EntityManager

		    Unity.Entities.Entity entity3 = .CreateEntity()

		    Unity.Entities.EntityManager entityManager7 = world.EntityManager

		    System.Boolean boolean3 = .AddComponent<Unity.Entities.Prefab>(entity3) //(Entity entity)

		    Unity.Entities.EntityManager entityManager8 = world.EntityManager

		    System.Boolean boolean4 = .AddComponent<ProjectM.CustomWorldSpawning/ReservedEntityIndex>(entity3) //(Entity entity)
		    boolean4.m_value = entity
		    boolean4. = entity2
		    boolean4. = entity3
		    System.Int64 local45 = 24

		    Unity.Entities.EntityManager entityManager9 = world.EntityManager

		    Unity.Entities.Entity entity4 = .Instantiate(entity3) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager10 = world.EntityManager

		    System.Boolean boolean5 = .AddComponent<Unity.Entities.Prefab>(entity4) //(Entity entity)
		    local45.m_value = entity4
		    local45 += 8

		    Unity.Entities.EntityManager entityManager11 = world.EntityManager

		    System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<Unity.Entities.Entity>(local31) //(NativeArray`1 nativeArray)

		    .SetCatchIncorrectDestroy()
		endif
        
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()
		System.Collections.Generic.List`1<System.Type> list2 = new System.Collections.Generic.List`1<System.Type>()

		list2..ctor()
		System.Int32 length = systemTypes.Length

		if (local9 >= length)
            goto INSN_1813CC5BD
        endif
		System.Type type = systemTypes[local9]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ComponentSystemBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom = typeFromHandle2.IsAssignableFrom(type) //(Type c)

		if (isAssignableFrom != False)
            goto INSN_1813CC599
        endif

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ISystemBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom2 = typeFromHandle3.IsAssignableFrom(type) //(Type c)

		if (isAssignableFrom2 == False)
            goto INSN_1813CCC27
        endif

		INSN_1813CC599:

		list.Add(type) //(T item)
		local9 += 1

		INSN_1813CC5BD:

		System.Type[] typeArray = list.ToArray()

		Unity.Entities.ComponentSystemBase[] orCreateSystemsAndLogException = world.GetOrCreateSystemsAndLogException(typeArray) //(Type[] types)

		[instruction error - managed method being called is null]

		if (orCreateSystemsAndLogException == 0)
            goto INSN_1813CC685
        endif

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'BeginInitializationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'EndInitializationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentSystemGroup componentSystemGroup = ProjectM.CustomWorldSpawning.SetupCoreGroupAndBarriers()

		INSN_1813CC685:

		[instruction error - managed method being called is null]

		if (componentSystemGroup == 0)
            goto INSN_1813CC718
        endif

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BeginSimulationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'EndSimulationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentSystemGroup componentSystemGroup2 = ProjectM.CustomWorldSpawning.SetupCoreGroupAndBarriers()

		INSN_1813CC718:

		[instruction error - managed method being called is null]

		if (componentSystemGroup2 == 0)
            goto INSN_1813CC799
        endif

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'BeginPresentationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentSystemGroup componentSystemGroup3 = ProjectM.CustomWorldSpawning.SetupCoreGroupAndBarriers()

		INSN_1813CC799:
		System.Int32 length2 = orCreateSystemsAndLogException.Length

		if (local9 >= length2)
            goto INSN_1813CC95D
        endif
		Unity.Entities.ComponentSystemBase componentSystemBase = orCreateSystemsAndLogException[local9]

		System.Type type2 = componentSystemBase.GetType()

		System.Boolean isRootGroupOrRootBarrier = ProjectM.CustomWorldSpawning.IsRootGroupOrRootBarrier(type2) //(Type systemType)

		if (isRootGroupOrRootBarrier != False)
            goto INSN_1813CC954
        endif

		System.Boolean boolean6 = ProjectM.CustomWorldSpawning.DoCustomSystemHandling()

		if (boolean6 != False)
            goto INSN_1813CC954
        endif
		System.Action`2<Unity.Entities.ComponentSystemBase,Unity.Entities.ComponentSystemGroup> <>9__10_0 = ProjectM.CustomWorldSpawning/<>c.<>9__10_0

		if (<>9__10_0 != 0)
            goto INSN_1813CC928
        endif
		ProjectM.CustomWorldSpawning/<>c <>c = ProjectM.CustomWorldSpawning/<>c.<>9
		System.Action`2<Unity.Entities.ComponentSystemBase,Unity.Entities.ComponentSystemGroup> action = new System.Action`2<Unity.Entities.ComponentSystemBase,Unity.Entities.ComponentSystemGroup>()

		action..ctor(<>c, {'<AddSystemsToWorld>b__10_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.CustomWorldSpawning/<>c.<>9 = action

		INSN_1813CC928:

		ProjectM.CustomWorldSpawning.AddSystemToGroups<Unity.Entities.ComponentSystemBase>()

		INSN_1813CC954:
		local9 += 1

		INSN_1813CC95D:

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_1813CCA9F
        endif

		Unity.Entities.SystemHandleUntyped systemHandleUntyped = Unity.Entities.WorldExtensions.CreateUnmanagedSystem(world, local8) //(World self, Type unmanagedType)
		System.Action`2<Unity.Entities.SystemHandleUntyped,Unity.Entities.ComponentSystemGroup> <>9__10_1 = ProjectM.CustomWorldSpawning/<>c.<>9__10_1

		if (<>9__10_1 != 0)
            goto INSN_1813CCA76
        endif
		ProjectM.CustomWorldSpawning/<>c <>c2 = ProjectM.CustomWorldSpawning/<>c.<>9
		System.Action`2<Unity.Entities.SystemHandleUntyped,Unity.Entities.ComponentSystemGroup> action2 = new System.Action`2<Unity.Entities.SystemHandleUntyped,Unity.Entities.ComponentSystemGroup>()

		action2..ctor(<>c2, {'<AddSystemsToWorld>b__10_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.CustomWorldSpawning/<>c.<>9 = action2

		INSN_1813CCA76:

		ProjectM.CustomWorldSpawning.AddSystemToGroups<Unity.Entities.SystemHandleUntyped>()

		INSN_1813CCA9F:
		local9 += 1

		.Dispose()

		if (componentSystemGroup != 0)
            goto INSN_1813CCCA8
        endif

		if (local9 == 0)
            goto INSN_1813CCB08
        endif
		System.Int32 -1 = 4294967295

		INSN_1813CCB08:

		ProjectM.WorldTypeConfig worldTypeConfig = ProjectM.CustomWorldSpawning.GetWorldTypeConfig()

		if (worldTypeConfig == 0)
            goto INSN_1813CCBFE
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean8 = .MoveNext()

		if (boolean8 == False)
            goto INSN_1813CCBCC
        endif
		System.Collections.Generic.HashSet`1<System.Type> _DisabledSystems = worldTypeConfig._DisabledSystems

		System.Type type3 = local8.GetType()

		System.Boolean boolean9 = System.Linq.Enumerable.Contains<System.Type>(_DisabledSystems, type3) //(IEnumerable`1 source, TSource value)

		if (boolean9 == False)
            goto INSN_1813CCB70
        endif
		ulong local126 = 0

		local8.Enabled = local126

		INSN_1813CCBCC:

		.Dispose()

		if (componentSystemGroup != 0)
            goto INSN_1813CCCB9
        endif

		INSN_1813CCBFE:
		return
		throw new System.IndexOutOfRangeException()

		INSN_1813CCC27:
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("Bad type") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Void AddSystemToGroups(Unity.Entities.World world, ProjectM.CustomWorldSpawning/CoreSystemGroups& coreSystemGroups, System.Type systemType, T system, System.Action`2<T,Unity.Entities.ComponentSystemGroup> addToGroup)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UpdateInGroupAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Attribute[] systemAttributes = Unity.Entities.TypeManager.GetSystemAttributes(systemType, typeFromHandle) //(Type systemType, Type attributeType)

		if (systemAttributes.Length == 0)
		    System.Attribute[] local9 = new System.Attribute[1]

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    Unity.Entities.UpdateInGroupAttribute updateInGroupAttribute = new Unity.Entities.UpdateInGroupAttribute()

		    updateInGroupAttribute..ctor(typeFromHandle2) //(Type groupType)

		    if (updateInGroupAttribute != 0)

		        if (updateInGroupAttribute == 0)
                    goto INSN_180F486D2
                endif
		    endif
            
		    local9[0] = updateInGroupAttribute
		endif
        
		ulong local14 = 0
		System.Int32 length = systemAttributes.Length

		if (local14 >= length)
            goto INSN_180F486B6
        endif
		System.Attribute attribute = systemAttributes[local14]

		[instruction error - managed method being called is null]

		if (local14 == 0)
            goto INSN_180F481B2
        endif
		  = local14.
		//UNKNOWN CLASS OFFSET READ HERE
		  = local14.

		if (local14 == 0)
            goto INSN_180F481B2
        endif

		INSN_180F481B2:
		System.Type simulationSystemGroupType = coreSystemGroups.SimulationSystemGroupType

		[instruction error - managed method being called is null]

		if (local14 == 0)
            goto INSN_180F4824C
        endif
		  = local14.
		System.Type simulationSystemGroupType2 = coreSystemGroups.SimulationSystemGroupType

		System.Boolean isAssignableFrom = simulationSystemGroupType.IsAssignableFrom(simulationSystemGroupType2) //(Type c)

		if (isAssignableFrom == False)
            goto INSN_180F4824C
        endif
		Unity.Entities.ComponentSystemGroup simulationSystemGroup = coreSystemGroups.SimulationSystemGroup

		while (simulationSystemGroup != 0)
		    local14 += 1

		    INSN_180F4824C:
		    System.Type presentationSystemGroupType = coreSystemGroups.PresentationSystemGroupType

		    [instruction error - managed method being called is null]

		    if (constant73 != 0)
		          = local14.
		        System.Type presentationSystemGroupType2 = coreSystemGroups.PresentationSystemGroupType

		        System.Boolean isAssignableFrom2 = presentationSystemGroupType.IsAssignableFrom(presentationSystemGroupType2) //(Type c)

		        if (isAssignableFrom2 != False)
		        endwhile
                
		        goto INSN_180F486AB
                
		        ulong local32 = 0

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ComponentSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		          = local14.

		        System.Boolean isAssignableFrom3 = typeFromHandle3.IsAssignableFrom(local32) //(Type c)

		        if (isAssignableFrom3 != False)
                    goto INSN_180F48498
                endif
		        System.String[] local35 = new System.String[5]
		        local35[0] = "System '"

		        System.Type type = system.GetType()

		        System.String name = type.Name
		        local35[1] = name
		        local35[2] = "' has '"
		          = local14.
		          = name.
		        local35[3] = name
		        local35[4] = "' assigned in it's [UpdateInGroup], but that system is not a group!"

		        System.String string = System.String.Concat(local35) //(String[] values)
		        ulong local41 = 0

		        UnityEngine.Debug.LogError(string) //(Object message)
		        local14 += 1

		        INSN_180F48498:
		          = name.

		        Unity.Entities.ComponentSystemBase existingSystem = .GetExistingSystem(local41) //(Type type)

		        if (existingSystem == 0)
                    goto INSN_180F484E1
                endif

		        INSN_180F484E1:
		        System.String[] local44 = new System.String[7]
		        local44[0] = "System '"

		        System.Type type2 = system.GetType()

		        System.String name2 = type2.Name
		        local44[1] = name2
		        local44[2] = "' has '"
		          = name.
		          = name2.
		        local44[3] = name2
		        local44[4] = "' assigned in it's [UpdateInGroup], but that system doesn't seem to exist in target world "
		        local44[5] = name2
		        local44[6] = "!"

		        System.String string2 = System.String.Concat(local44) //(String[] values)

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_180F486AB:
		        local14 += 1

		        INSN_180F486B6:
		        return

		        INSN_180F486D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Boolean DoCustomSystemHandling(Unity.Entities.World world, ProjectM.WorldType worldType, System.Type systemType, Unity.Entities.ComponentSystemBase system)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TransformSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = systemType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)

		    System.String name = systemType.Name

		    [instruction error - managed method being called is null]

		    if (name == 0)

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'FixedStepSimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean2 = systemType.Equals(typeFromHandle2) //(Object obj)

		        if (boolean2 == False)
		        else

		            ProjectM.CollisionGroup orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionGroup>()

		            orCreateSystem.AddSystemToUpdateList(system) //(ComponentSystemBase sys)

		            System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		            if (isServerWorld != False)
		            endif
                    
		        endif
                
		        return True
		    endif
            

		    ProjectM.TransformGroup orCreateSystem2 = world.GetOrCreateSystem<ProjectM.TransformGroup>()

		    orCreateSystem2.AddSystemToUpdateList(system) //(ComponentSystemBase sys)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Boolean IsRootGroupOrRootBarrier(System.Type systemType)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(systemType) //(Type c)

		if (isAssignableFrom == False)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isAssignableFrom2 = typeFromHandle2.IsAssignableFrom(systemType) //(Type c)

		    if (isAssignableFrom2 == False)

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PresentationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean isAssignableFrom3 = typeFromHandle3.IsAssignableFrom(systemType) //(Type c)

		        if (isAssignableFrom3 == False)

		            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'BeginInitializationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean = systemType.Equals(typeFromHandle4) //(Object obj)

		            if (boolean == False)

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'EndInitializationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean2 = systemType.Equals(typeFromHandle5) //(Object obj)

		                if (boolean2 == False)

		                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BeginSimulationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean3 = systemType.Equals(typeFromHandle6) //(Object obj)

		                    if (boolean3 == False)

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'EndSimulationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean4 = systemType.Equals(typeFromHandle7) //(Object obj)

		                        if (boolean4 == False)

		                            System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'BeginPresentationEntityCommandBufferSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            System.Boolean boolean5 = systemType.Equals(typeFromHandle8) //(Object obj)

		                            if (boolean5 == False)
		                                return boolean5
		                            endif
                                    
		                            return True
		                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static Unity.Entities.ComponentSystemGroup SetupCoreGroupAndBarriers(Unity.Entities.World world, System.Type coreGroupType, System.Type beginBarrierType, System.Type endBarrierType)

		Unity.Entities.ComponentSystemBase orCreateSystem = world.GetOrCreateSystem(coreGroupType) //(Type type)

		if (orCreateSystem == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local7 = 0

		    if (orCreateSystem == 0)
                goto INSN_1813CE317
            endif
		endif
        

		[instruction error - managed method being called is null]

		if (local7 == 0)
            goto INSN_1813CE295
        endif

		Unity.Entities.ComponentSystemBase existingSystem = world.GetExistingSystem(beginBarrierType) //(Type type)

		if (existingSystem == 0)
            goto INSN_1813CE295
        endif

		orCreateSystem.AddSystemToUpdateList(existingSystem) //(ComponentSystemBase sys)

		INSN_1813CE295:

		[instruction error - managed method being called is null]

		if (existingSystem == 0)
            goto INSN_1813CE2EA
        endif

		Unity.Entities.ComponentSystemBase existingSystem2 = world.GetExistingSystem(endBarrierType) //(Type type)

		if (existingSystem2 == 0)
            goto INSN_1813CE2EA
        endif

		orCreateSystem.AddSystemToUpdateList(existingSystem2) //(ComponentSystemBase sys)

		INSN_1813CE2EA:

		orCreateSystem.SortSystems()
		return orCreateSystem
		throw new System.NullReferenceException()

		INSN_1813CE317:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorldSpawning
	static System.Void TrySetupTicking(Unity.Entities.ComponentSystemGroup realGroup, ProjectM.CustomWorld customWorld)

		System.Type type = realGroup.GetType()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TickInGroupAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object[] customAttributes = type.GetCustomAttributes(typeFromHandle, True) //(Type attributeType, Boolean inherit)
		ulong local7 = 0
		System.Int32 length = customAttributes.Length

		if (local7 < length)
		    System.Object object = customAttributes[local7]
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == TickInGroupAttribute)
		    else
		        ulong local10 = 0
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != TickInGroupAttribute)
                goto INSN_1813CF008
            endif

		    INSN_1813CF008:
		    ulong local11 = 0
		    Unity.Entities.World parentWorld = customWorld.ParentWorld
		      = object.

		    Unity.Entities.ComponentSystemBase orCreateSystem = parentWorld.GetOrCreateSystem()
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local15 = 0

		    if (orCreateSystem == 0)
                goto INSN_1813CF139
            endif

		    orCreateSystem.AddSystemToUpdateList(realGroup) //(ComponentSystemBase sys)

		    orCreateSystem.SortSystems()
		    System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem> _ParentedSystems = customWorld._ParentedSystems

		    _ParentedSystems.Add()
		    local7 += 1
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1813CF139:


