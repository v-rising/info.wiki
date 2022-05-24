Type: ClientScriptMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void OnCreate()
		System.Int32 80 = 80
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this._Names = list
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate> gameFunction = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate>()

		gameFunction..ctor()
		this._SpawnFuncs = gameFunction
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate> gameFunction2 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate>()

		gameFunction2..ctor()
		this._UpdateFuncs = gameFunction2
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate> gameFunction3 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate>()

		gameFunction3..ctor()
		this._AbilityCastEndedFuncs = gameFunction3
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate> gameFunction4 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate>()

		gameFunction4..ctor()
		this._DestroyFuncs = gameFunction4

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ModificationSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DetectModificationLeaksSystem orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.DetectModificationLeaksSystem>()
		this._DetectModificationLeaksSystem = orCreateSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.CollisionSystem orCreateSystem4 = world4.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem4
		ulong local21 = 0
		System.Int32 30 = 30
		System.Int32 4 = 4

		..ctor(30, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local22 = 0
		this._DistanceHits = local21
		System.Int32 30 = 30
		System.Int32 4 = 4

		..ctor(30, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local23 = 0
		this._ColliderCastHits = local22
		System.Int32 30 = 30
		System.Int32 4 = 4

		..ctor(30, 4) //(Int32 initialCapacity, Allocator allocator)
		this._RayCastHits = local23
		System.Collections.Generic.Dictionary`2<System.Int32,System.Type> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Type>()

		dictionary..ctor()
		this._HashedTypeToTypeLookup = dictionary
		ulong local25 = 0

		..ctor()
		this._CachedTeamsChecked = local25

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant82

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DebugSettingsAccessor = constant85

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._BalanceSettingsAccessor = constant88

		Unity.Entities.World world5 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem5 = world5.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem5

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant92
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._DayNightCycleAccessor = constant95
		ulong local48 = 0

		Unity.Entities.TypeManager/TypeInfo[] allTypes = Unity.Entities.TypeManager.GetAllTypes()
		ulong local50 = 0
		System.Int32 length = allTypes.Length

		if (local50 < length)
		    System.Int32 0 = 0
		     += 0
		    Unity.Entities.TypeManager/TypeInfo typeInfo = allTypes[]

		    System.Type type = .Type
		    ulong local56 = 0

		    System.Boolean boolean = type.Equals(local56) //(Object obj)

		    if (boolean == False)

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameplayScriptBehaviour' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean isSubclassOf = type.IsSubclassOf(typeFromHandle) //(Type c)

		        if (isSubclassOf != False)

		            System.String fullName = type.FullName

		            System.Int32 int32 = ProjectM.MurMurHash3.Hash(fullName) //(String text)
		            throw new System.NullReferenceException()
		        endif
                
		        local50 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void AssertHasDependencies()

		if (this._ClientGameManager != 0)
		    return
		endif
        

		UnityEngine.Debug.LogError("Dependencies has not been prepared for the ClientGameManager.") //(Object message)
		System.Exception exception = new System.Exception()

		exception..ctor("Dependencies has not been prepared for the ClientGameManager.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void CallSpawnFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate>[] sortedFunctions = _SpawnFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant22 != 0)
                goto INSN_182D22D34
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182D22D34:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void CallUpdateFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate>[] sortedFunctions = _UpdateFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant22 != 0)
                goto INSN_182D22F64
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182D22F64:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void CallAbilityCastEndedFuncs(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastEndedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedFuncs = this._AbilityCastEndedFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate>[] sortedFunctions = _AbilityCastEndedFuncs.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant23 != 0)
                goto INSN_182D228D3
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182D228D3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void CallDestroyFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate>[] sortedFunctions = _DestroyFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant22 != 0)
                goto INSN_182D22B04
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182D22B04:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void SetFunctions(Unity.Entities.Entity entity, System.String name, System.Type type)

		System.Reflection.MethodInfo[] methods = type.GetMethods()
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 length = methods.Length

		if (local7 < length)
		    System.Reflection.MethodInfo methodInfo = methods[local8]
		    ulong local11 = 0

		    System.Object[] customAttributes = methodInfo.GetCustomAttributes(local11) //(Boolean inherit)
		    ulong local13 = 0

		    if (local13 >= customAttributes.Length)
                goto INSN_182D2497B
            endif
		    System.Object object = customAttributes[local13]

		    if (customAttributes == 0)
                goto INSN_182D24974
            endif

		    if (customAttributes == 0)
                goto INSN_182D2491D
            endif

		    if (customAttributes == 0)
                goto INSN_182D248BB
            endif

		    if (customAttributes != 0)

		        if (customAttributes == 1)
		            ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs

		            System.Boolean boolean = _DestroyFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		            if (boolean != False)

		                Unity.Entities.EntityManager entityManager = base.EntityManager
		                ulong local20 = 0

		                System.Boolean boolean2 = .AddComponentData<ProjectM.Scripting.ScriptDestroy>(entity, local20) //(Entity entity, T componentData)
		                local13 += 1
		            endwhile
                    
		            goto INSN_182D249CD
                    
		            ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedFuncs = this._AbilityCastEndedFuncs

		            System.Boolean boolean3 = _AbilityCastEndedFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager
		                ulong local27 = 0

		                System.Boolean boolean4 = .AddComponentData<ProjectM.RunScriptOnCastEnded>(entity, local27) //(Entity entity, T componentData)
		                local13 += 1

		                INSN_182D248BB:
		                ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs

		                System.Boolean boolean5 = _UpdateFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		                    ulong local34 = 0

		                    System.Boolean boolean6 = .AddComponentData<ProjectM.Scripting.ScriptUpdate>(entity, local34) //(Entity entity, T componentData)
		                    local13 += 1

		                    INSN_182D2491D:
		                    ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		                    System.Boolean boolean7 = _SpawnFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		                    if (boolean7 != False)

		                        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		                        ulong local41 = 0

		                        System.Boolean boolean8 = .AddComponentData<ProjectM.Scripting.ScriptSpawn>(entity, local41) //(Entity entity, T componentData)
		                    endif
                            
		                    local13 += 1

		                    INSN_182D2497B:
		                    local8 += 1
		                endif
                        
		                return
		                throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void RegisterBaseClasses(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid, Unity.Collections.NativeArray`1<ProjectM.Scripting.HashedTypesBuffer> hashedTypes)
		System.Int32 local4 = prefabGuid.GuidHash
		System.Collections.Generic.List`1<System.String> _Names = this._Names
		ulong local6 = 0

		_Names.Clear()
		System.Int32 m_Length = hashedTypes.m_Length

		if (m_Length > 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Type> _HashedTypeToTypeLookup = this._HashedTypeToTypeLookup
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = _HashedTypeToTypeLookup.TryGetValue()

		    if (boolean != False)
		        System.Collections.Generic.List`1<System.String> _Names2 = this._Names

		        this.RegisterType(entity, local6, _Names2) //(Entity entity, Type parentType, List`1 names)
		    else

		        System.String string = System.String.Format("Can't find hashed type for hash: {0}.", boolean) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    local6 += 1
		     += 4
		endif
        
		System.Collections.Generic.List`1<System.String> _Names3 = this._Names

		if ( <= local6)
            goto INSN_182D24427
        endif
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		_SpawnFuncs.CreateSortedFunctionsLists(local4, _Names3) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs
		System.Collections.Generic.List`1<System.String> _Names4 = this._Names

		_UpdateFuncs.CreateSortedFunctionsLists(local4, _Names4) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedFuncs = this._AbilityCastEndedFuncs
		System.Collections.Generic.List`1<System.String> _Names5 = this._Names

		_AbilityCastEndedFuncs.CreateSortedFunctionsLists(local4, _Names5) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs
		System.Collections.Generic.List`1<System.String> _Names6 = this._Names

		_DestroyFuncs.CreateSortedFunctionsLists(local4, _Names6) //(Int32 typeId, List`1 baseTypes)

		INSN_182D24427:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void RegisterBaseClassesFromHotReload(Unity.Entities.Entity entity, ProjectM.PrefabGuidComponent prefabGuid)
		System.Collections.Generic.List`1<System.String> _Names = this._Names

		_Names.Clear()

		ProjectM.Scripting.GameplayScriptBehaviour[] components = prefabGuid.GetComponents<ProjectM.Scripting.GameplayScriptBehaviour>()
		ulong local5 = 0
		System.Int32 length = components.Length

		if (local5 < length)
		    ProjectM.Scripting.GameplayScriptBehaviour gameplayScriptBehaviour = components[local5]
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameplayScriptBehaviour, local9) //(Object x, Object y)

		    System.Type type = gameplayScriptBehaviour.GetType()
		    System.Collections.Generic.List`1<System.String> _Names2 = this._Names

		    this.RegisterType(entity, type, _Names2) //(Entity entity, Type parentType, List`1 names)
		    local5 += 1

		    System.String name = prefabGuid.name

		    System.String string = System.String.Concat("Null component found on: ", name) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1
		endif
        
		System.Collections.Generic.List`1<System.String> _Names3 = this._Names

		if ( <= local5)
            goto INSN_182D241C1
        endif
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs
		System.Int32 _GuidHash = prefabGuid._GuidHash

		_SpawnFuncs.CreateSortedFunctionsLists(_GuidHash, _Names3) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs
		System.Collections.Generic.List`1<System.String> _Names4 = this._Names
		System.Int32 _GuidHash2 = prefabGuid._GuidHash

		_UpdateFuncs.CreateSortedFunctionsLists(_GuidHash2, _Names4) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedFuncs = this._AbilityCastEndedFuncs
		System.Collections.Generic.List`1<System.String> _Names5 = this._Names
		System.Int32 _GuidHash3 = prefabGuid._GuidHash

		_AbilityCastEndedFuncs.CreateSortedFunctionsLists(_GuidHash3, _Names5) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs
		System.Collections.Generic.List`1<System.String> _Names6 = this._Names
		System.Int32 _GuidHash4 = prefabGuid._GuidHash

		_DestroyFuncs.CreateSortedFunctionsLists(_GuidHash4, _Names6) //(Int32 typeId, List`1 baseTypes)

		INSN_182D241C1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void RegisterType(Unity.Entities.Entity entity, System.Type parentType, System.Collections.Generic.List`1<System.String> names)

		System.Type[] nestedTypes = parentType.GetNestedTypes(48) //(BindingFlags bindingAttr)
		ulong local5 = 0
		System.Int32 length = nestedTypes.Length

		if (local5 < length)
		    System.Type type = nestedTypes[local5]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ClientScript' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isSubclassOf = type.IsSubclassOf(typeFromHandle) //(Type c)

		    if (isSubclassOf != False)

		        System.String fullName = type.FullName
		        System.Char[] local12 = new System.Char[1]
		        local12[0] = 46

		        System.String[] stringArray = fullName.Split(local12) //(Char[] separator)
		        System.Int32 length2 = stringArray.Length
		        System.Int32 local16 = length2 - 1
		        System.String string = stringArray[local16]

		        this.SetFunctions(entity, string, type) //(Entity entity, String name, Type type)

		        names.Add(string) //(T item)
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void OnUpdate()

		Unity.Core.TimeData time = base.Time
		this._ClientGameManager.Time = constant1

		Unity.Core.TimeData time2 = base.Time
		System.Single deltaTime = time2.DeltaTime
		this._ClientGameManager.DeltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void PrepareDependencies(EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)
		ulong local3 = 0
		ProjectM.CollisionSystem local4 = this._CollisionSystem
		ulong local5 = 0

		if (local4._IsServer == local5)
		    Unity.Physics.Systems.BuildPhysicsWorld local6 = local4._BuildPhysicsWorld
		    Unity.Jobs.JobHandle local7 = local6.m_OutputDependency
		    ulong local8 = 0

		    .Complete()
		    Unity.Physics.Systems.BuildPhysicsWorld local9 = local4._BuildPhysicsWorld
		else
		    Unity.Physics.Systems.BuildStaticPhysicsWorld local10 = local4._StaticBodyWorld
		    ulong local11 = 0

		    Unity.Jobs.JobHandle local12 = .GetOutputDependency()
		    ulong local13 = 0

		    .Complete()
		    Unity.Physics.Systems.BuildStaticPhysicsWorld local15 = local4._StaticBodyWorld
		endif
        
		Unity.Physics.PhysicsWorld local16 = local15.PhysicsWorld
		ProjectM.Terrain.TerrainManager local17 = this._TerrainManager
		  = local15.
		  = local15.
		  = local15.
		  = local15.
		  = local15.
		  = local15.
		  = local15.
		Unity.Entities.SystemState* local18 = local15.m_StatePtr
		Unity.Collections.Allocator local19 = local15._NewRigidBodies.m_DeprecatedAllocator
		Unity.Collections.Allocator local20 = local15._RemovedRigidBodies.m_DeprecatedAllocator
		Unity.Collections.Allocator local21 = local15._RigidBodiesToUpdate.m_DeprecatedAllocator
		  = local15.
		  = local15.
		ulong local22 = 0

		ProjectM.Terrain.TerrainChunkLookup local23 = .GetChunksAndComplete()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local24 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local24.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local25 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		ulong local26 = 0
		  = local25.
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local29 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local31 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local32 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local33 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local34 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local35 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		ulong local36 = 0
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local37 = local35._GetTileCollision
		  = local35.



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void FinalizeDependencies()
		this._ClientGameManager = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		_SpawnFuncs.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs

		_UpdateFuncs.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedFuncs = this._AbilityCastEndedFuncs

		_AbilityCastEndedFuncs.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ClientScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs

		_DestroyFuncs.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientScriptMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


