Type: ServerScriptMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void OnCreate()
		System.Int32 80 = 80
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this._Names = list
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate> gameFunction = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate>()

		gameFunction..ctor()
		this._SpawnFuncs = gameFunction
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate> gameFunction2 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate>()

		gameFunction2..ctor()
		this._UpdateFuncs = gameFunction2
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate> gameFunction3 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate>()

		gameFunction3..ctor()
		this._DestroyFuncs = gameFunction3
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate> gameFunction4 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate>()

		gameFunction4..ctor()
		this._OnTickFuncs = gameFunction4
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate> genericGameFunction = new ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate>()

		genericGameFunction..ctor()
		this._MessageFuncs = genericGameFunction
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate> gameFunction5 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate>()

		gameFunction5..ctor()
		this._AbilityCastStartedCallbacks = gameFunction5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate> gameFunction6 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate>()

		gameFunction6..ctor()
		this._AbilityCastUpdateCallbacks = gameFunction6
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate> gameFunction7 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate>()

		gameFunction7..ctor()
		this._AbilityCastFinishedCallbacks = gameFunction7
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate> gameFunction8 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate>()

		gameFunction8..ctor()
		this._AbilityCastEndedCallbacks = gameFunction8
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate> gameFunction9 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate>()

		gameFunction9..ctor()
		this._AbilityPostCastFinishedCallbacks = gameFunction9
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate> gameFunction10 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate>()

		gameFunction10..ctor()
		this._AbilityPostCastEndedCallbacks = gameFunction10
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate> gameFunction11 = new ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate>()

		gameFunction11..ctor()
		this._AbilityInterruptedCallbacks = gameFunction11
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate> genericGameFunction2 = new ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate>()

		genericGameFunction2..ctor()
		this._GameplayEventCallbackFunctions = genericGameFunction2
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate> scriptableFunction = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate>()

		scriptableFunction..ctor()
		this._ScheduledFunctions = scriptableFunction
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate> scriptableFunction2 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate>()

		scriptableFunction2..ctor()
		this._StatChangeCallbackFunctions = scriptableFunction2
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate> scriptableFunction3 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate>()

		scriptableFunction3..ctor()
		this._TriggerCallbackFunctions = scriptableFunction3
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate> scriptableFunction4 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate>()

		scriptableFunction4..ctor()
		this._GlobalDeathFunctions = scriptableFunction4
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate> scriptableFunction5 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate>()

		scriptableFunction5..ctor()
		this._OnKillFunctions = scriptableFunction5
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate> scriptableFunction6 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate>()

		scriptableFunction6..ctor()
		this._OnDeathFunctions = scriptableFunction6
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate> scriptableFunction7 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate>()

		scriptableFunction7..ctor()
		this._OnSpawnedFunctions = scriptableFunction7
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate> scriptableFunction8 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate>()

		scriptableFunction8..ctor()
		this._GenericEventFunctions = scriptableFunction8
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate> scriptableFunction9 = new ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate>()

		scriptableFunction9..ctor()
		this._OnPlacementResultFunctions = scriptableFunction9
		this._ServerGameManager.Random = 506005380

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionDetectionSystem_Base orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CollisionDetectionSystem_Base>()
		this._CollisionDetectionSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.ModificationSystem existingSystem = world3.GetExistingSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = existingSystem

		Unity.Entities.World world4 = base.World

		ProjectM.DetectModificationLeaksSystem existingSystem2 = world4.GetExistingSystem<ProjectM.DetectModificationLeaksSystem>()
		this._DetectModificationLeaksSystem = existingSystem2

		Unity.Entities.World world5 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world5.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.World world6 = base.World

		ProjectM.GameDataSystem existingSystem4 = world6.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem4
		System.Collections.Generic.Dictionary`2<System.Int32,System.Type> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Type>()

		dictionary..ctor()
		this._HashedTypeToTypeLookup = dictionary
		System.Int32 30 = 30
		System.Int32 4 = 4

		..ctor(30, 4) //(Int32 initialCapacity, Allocator allocator)
		this._DistanceHits = 
		System.Int32 30 = 30
		System.Int32 4 = 4

		..ctor(30, 4) //(Int32 initialCapacity, Allocator allocator)
		this._ColliderCastHits = 
		System.Int32 30 = 30
		System.Int32 4 = 4

		..ctor(30, 4) //(Int32 initialCapacity, Allocator allocator)
		this._RayCastHits = 

		..ctor()
		this._CachedTeamsChecked = 

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant174

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DebugSettingsAccessor = constant176

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._BalanceSettingsAccessor = constant178

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._DayNightCycleAccessor = constant180
		ulong local65 = 0

		Unity.Entities.TypeManager/TypeInfo[] allTypes = Unity.Entities.TypeManager.GetAllTypes()
		ulong local67 = 0
		System.Int32 length = allTypes.Length

		if (local67 < length)
		    System.Int32 0 = 0
		     += 0
		    Unity.Entities.TypeManager/TypeInfo typeInfo = allTypes[]

		    System.Type type = .Type
		    ulong local73 = 0

		    System.Boolean boolean = type.Equals(local73) //(Object obj)

		    if (boolean == False)

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameplayScriptBehaviour' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean isSubclassOf = type.IsSubclassOf(typeFromHandle) //(Type c)

		        if (isSubclassOf != False)

		            System.String fullName = type.FullName

		            System.Int32 int32 = ProjectM.MurMurHash3.Hash(fullName) //(String text)
		            throw new System.NullReferenceException()
		        endif
                
		        local67 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	ProjectM.Scripting.ServerGameManager GetServerGameManager()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallGameplayCallbackFuncs(Unity.Entities.Entity targetEntity, ProjectM.ScriptMethodReference& scriptReference, ProjectM.GameplayEvent& gameplayEvent)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		this.AssertHasDependencies()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)
		    System.Int32 local13 = componentData.GuidHash
		    ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		    ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local13
		    Unity.Collections.FixedString64 typeName = scriptReference.TypeName
		      = scriptReference.
		    System.Byte byte0014 = scriptReference.TypeName.bytes.offset0016.byte0014
		    System.Byte byte00142 = scriptReference.TypeName.bytes.offset0032.byte0014

		    System.String string = .ToString()
		    ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate> _GameplayEventCallbackFunctions = this._GameplayEventCallbackFunctions
		      = scriptReference.
		      = scriptReference.
		      = scriptReference.

		    System.String string2 = .ToString()

		    System.Int32 hashCode = string2.GetHashCode()

		    ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate>[] sortedFunctions = _GameplayEventCallbackFunctions.GetSortedFunctions(hashCode, local13) //(Int32 functionHash, Int32 gameObjectTypeId)

		    if (local4 < sortedFunctions.Length)
		        System.Int32 2 = 2
		         += 2

		        [instruction error - managed method being called is null]

		        if (2 != 0)

		            [instruction error - managed method being called is null]
		            local4 += 1
		            ulong local29 = 0

		            System.String string3 = System.String.Format()

		            UnityEngine.Debug.LogError(string3) //(Object message)
		            local4 += 1

		            if (local4 != 0)
                        goto INSN_180BC763D
                    endif

		            if (local4 != 0)
		                System.Int32 -1 = 4294967295
		            endif
                    
		            local4 += 1
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()
		        throw new System.NullReferenceException()

		        INSN_180BC763D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityCastStartedCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastStartedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate> _AbilityCastStartedCallbacks = this._AbilityCastStartedCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate>[] sortedFunctions = _AbilityCastStartedCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC6614
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC6614:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityCastUpdateCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastUpdateData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate> _AbilityCastUpdateCallbacks = this._AbilityCastUpdateCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate>[] sortedFunctions = _AbilityCastUpdateCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC6884
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC6884:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityCastFinishedCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastFinishedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate> _AbilityCastFinishedCallbacks = this._AbilityCastFinishedCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate>[] sortedFunctions = _AbilityCastFinishedCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC63A4
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC63A4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityCastEndedCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastEndedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedCallbacks = this._AbilityCastEndedCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate>[] sortedFunctions = _AbilityCastEndedCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC6134
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC6134:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityPostCastFinishedCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastFinishedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate> _AbilityPostCastFinishedCallbacks = this._AbilityPostCastFinishedCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate>[] sortedFunctions = _AbilityPostCastFinishedCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC6FD4
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC6FD4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityPostCastEndedCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityCastEndedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate> _AbilityPostCastEndedCallbacks = this._AbilityPostCastEndedCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate>[] sortedFunctions = _AbilityPostCastEndedCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC6D64
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC6D64:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallAbilityInterruptedCallbacks(Unity.Entities.Entity targetEntity, ProjectM.PrefabGUID prefabGuid, ProjectM.AbilityInterruptedData& data)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate> _AbilityInterruptedCallbacks = this._AbilityInterruptedCallbacks

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate>[] sortedFunctions = _AbilityInterruptedCallbacks.GetSortedFunctions(local5) //(Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant28 != 0)
                goto INSN_180BC6AF4
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC6AF4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallSpawnFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = entity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local4
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate>[] sortedFunctions = _SpawnFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant27 != 0)
                goto INSN_180BC87F7
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC87F7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallUpdateFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = entity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local4
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate>[] sortedFunctions = _UpdateFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant27 != 0)
                goto INSN_180BC8D47
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC8D47:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallDestroyFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = entity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local4
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate>[] sortedFunctions = _DestroyFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant27 != 0)
                goto INSN_180BC7237
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC7237:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallOnTickFuncs(Unity.Entities.Entity entity, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash
		ulong local5 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = entity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local4
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate> _OnTickFuncs = this._OnTickFuncs

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate>[] sortedFunctions = _OnTickFuncs.GetSortedFunctions(local4) //(Int32 gameObjectTypeId)

		if (local5 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local5 += 1
		    ulong local11 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local5 += 1

		    if (constant27 != 0)
                goto INSN_180BC8437
            endif

		    if (local5 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC8437:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallMessageFuncs(Unity.Entities.Entity entity, System.Int32 functionNameHash, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = entity
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local5
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate> _MessageFuncs = this._MessageFuncs
		functionNameHash = local5

		ProjectM.Scripting.DelegateAndComponentType`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate>[] sortedFunctions = _MessageFuncs.GetSortedFunctions(functionNameHash, functionNameHash) //(Int32 functionHash, Int32 gameObjectTypeId)

		if (local6 < sortedFunctions.Length)
		    System.Int32 2 = 2
		     += 2

		    [instruction error - managed method being called is null]
		    local6 += 1
		    ulong local12 = 0

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local6 += 1

		    if (constant27 != 0)
                goto INSN_180BC7B92
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_180BC7B92:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void AssertHasDependencies()

		if (this._ServerGameManager != 0)
		    return
		endif
        

		UnityEngine.Debug.LogError("Dependencies has not been prepared for the ServerGameManager.") //(Object message)
		System.Exception exception = new System.Exception()

		exception..ctor("Dependencies has not been prepared for the ServerGameManager.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallStatChangeCallbackFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, ProjectM.StatChangeEvent& statChangeEvent)

		if (constant1 == 0)
		endif
        

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate> _StatChangeCallbackFunctions = this._StatChangeCallbackFunctions

		System.Boolean boolean = _StatChangeCallbackFunctions.TryGetFunction()

		if (boolean != False)
            goto INSN_180BC8916
        endif

		System.String string = System.String.Format("No StatChangeCallback function with hash {0}!", boolean) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		return

		INSN_180BC8916:
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = constant20
		ulong local12 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local12

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallTriggerCallbackFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate> _TriggerCallbackFunctions = this._TriggerCallbackFunctions

		System.Boolean boolean = _TriggerCallbackFunctions.TryGetFunction()

		if (boolean == False)

		    System.String string = System.String.Format("No TriggerCallback function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local12 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local12

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallScheduledFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash)
		ulong local3 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate> _ScheduledFunctions = this._ScheduledFunctions

		System.Boolean boolean = _ScheduledFunctions.TryGetFunction(functionHash, local3) //(Int32 functionHash, T& function)

		if (boolean == False)

		    System.String string = System.String.Format("No Scheduled function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local10 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local10

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallGlobalDeathFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, Unity.Collections.NativeArray`1<ProjectM.DeathEvent> deathEvents)

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate> _GlobalDeathFunctions = this._GlobalDeathFunctions

		System.Boolean boolean = _GlobalDeathFunctions.TryGetFunction()

		if (boolean == False)

		    System.String string = System.String.Format("No GlobalDeath function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local12 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local12

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallOnKillFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, Unity.Entities.Entity killed, Unity.Entities.Entity killer, Unity.Entities.Entity source)

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate> _OnKillFunctions = this._OnKillFunctions

		System.Boolean boolean = _OnKillFunctions.TryGetFunction()

		if (boolean == False)

		    System.String string = System.String.Format("No OnKill function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local14 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local14

		local7.Invoke()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallOnDeathFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash)
		ulong local3 = 0

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate> _OnDeathFunctions = this._OnDeathFunctions

		System.Boolean boolean = _OnDeathFunctions.TryGetFunction(functionHash, local3) //(Int32 functionHash, T& function)

		if (boolean == False)

		    System.String string = System.String.Format("No OnDeath function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local10 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local10

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallOnSpawnedFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, Unity.Entities.Entity spawnedEntity)

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate> _OnSpawnedFunctions = this._OnSpawnedFunctions

		System.Boolean boolean = _OnSpawnedFunctions.TryGetFunction()

		if (boolean == False)

		    System.String string = System.String.Format("No OnSpawned function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local12 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local12

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallGenericEventFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, Unity.Entities.Entity eventEntity)

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate> _GenericEventFunctions = this._GenericEventFunctions

		System.Boolean boolean = _GenericEventFunctions.TryGetFunction()

		if (boolean == False)

		    System.String string = System.String.Format("No GenericEvent function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local12 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local12

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void CallOnPlacementResultFunction(Unity.Entities.Entity targetEntity, System.Int32 functionHash, ProjectM.CastleBuilding.Placement.PlacementResult placementResult)

		this.AssertHasDependencies()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate> _OnPlacementResultFunctions = this._OnPlacementResultFunctions

		System.Boolean boolean = _OnPlacementResultFunctions.TryGetFunction()

		if (boolean == False)

		    System.String string = System.String.Format("No OnPlacementResult function with hash {0}!", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity = targetEntity
		ulong local12 = 0
		ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID = local12
		  = placementResult.

		local5.Invoke()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void SetFunctions(Unity.Entities.Entity entity, System.String name, System.Type type)

		System.Reflection.MethodInfo[] methods = type.GetMethods()
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 length = methods.Length

		if (local8 < length)
		    System.Reflection.MethodInfo methodInfo = methods[local7]
		    ulong local11 = 0

		    System.Object[] customAttributes = methodInfo.GetCustomAttributes(local11) //(Boolean inherit)
		    ulong local13 = 0

		    if (local13 >= customAttributes.Length)
                goto INSN_180BCBB87
            endif
		    System.Object object = customAttributes[local13]

		    if (customAttributes == 0)
                goto INSN_180BCBB80
            endif

		    if (customAttributes > 21)
                goto INSN_180BCBB80
            endif
		    System.Object local15 = customAttributes[]
		    local15 += constant47
		    ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		    System.Boolean boolean = _SpawnFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		    if (boolean == False)
                goto INSN_180BCBB80
            endif

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local21 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Scripting.ScriptSpawn>(entity, local21) //(Entity entity, T componentData)
		    local13 += 1
		endwhile
        
		goto INSN_180BCBBE9
        
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs

		System.Boolean boolean3 = _UpdateFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean3 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ulong local28 = 0

		System.Boolean boolean4 = .AddComponentData<ProjectM.Scripting.ScriptUpdate>(entity, local28) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs

		System.Boolean boolean5 = _DestroyFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean5 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		ulong local35 = 0

		System.Boolean boolean6 = .AddComponentData<ProjectM.Scripting.ScriptDestroy>(entity, local35) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate> _OnTickFuncs = this._OnTickFuncs

		System.Boolean boolean7 = _OnTickFuncs.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate> _StatChangeCallbackFunctions = this._StatChangeCallbackFunctions

		_StatChangeCallbackFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate> _TriggerCallbackFunctions = this._TriggerCallbackFunctions

		_TriggerCallbackFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate> _GameplayEventCallbackFunctions = this._GameplayEventCallbackFunctions

		System.String name = methodInfo.Name
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate> _AbilityCastStartedCallbacks = this._AbilityCastStartedCallbacks

		System.Boolean boolean8 = _AbilityCastStartedCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean8 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ulong local49 = 0

		System.Boolean boolean9 = .AddComponentData<ProjectM.RunScriptOnCastStarted>(entity, local49) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate> _AbilityCastUpdateCallbacks = this._AbilityCastUpdateCallbacks

		System.Boolean boolean10 = _AbilityCastUpdateCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean10 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		ulong local56 = 0

		System.Boolean boolean11 = .AddComponentData<ProjectM.RunScriptOnCastUpdate>(entity, local56) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate> _AbilityCastFinishedCallbacks = this._AbilityCastFinishedCallbacks

		System.Boolean boolean12 = _AbilityCastFinishedCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean12 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		ulong local63 = 0

		System.Boolean boolean13 = .AddComponentData<ProjectM.RunScriptOnCastFinished>(entity, local63) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedCallbacks = this._AbilityCastEndedCallbacks

		System.Boolean boolean14 = _AbilityCastEndedCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean14 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ulong local70 = 0

		System.Boolean boolean15 = .AddComponentData<ProjectM.RunScriptOnCastEnded>(entity, local70) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate> _AbilityPostCastFinishedCallbacks = this._AbilityPostCastFinishedCallbacks

		System.Boolean boolean16 = _AbilityPostCastFinishedCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean16 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager8 = base.EntityManager
		ulong local77 = 0

		System.Boolean boolean17 = .AddComponentData<ProjectM.RunScriptOnPostCastFinished>(entity, local77) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate> _AbilityPostCastEndedCallbacks = this._AbilityPostCastEndedCallbacks

		System.Boolean boolean18 = _AbilityPostCastEndedCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean18 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager9 = base.EntityManager
		ulong local84 = 0

		System.Boolean boolean19 = .AddComponentData<ProjectM.RunScriptOnPostCastEnded>(entity, local84) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate> _AbilityInterruptedCallbacks = this._AbilityInterruptedCallbacks

		System.Boolean boolean20 = _AbilityInterruptedCallbacks.SetFunction(name, methodInfo, type) //(String typeName, MethodInfo method, Type type)

		if (boolean20 == False)
            goto INSN_180BCBB80
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager
		ulong local91 = 0

		System.Boolean boolean21 = .AddComponentData<ProjectM.RunScriptOnInterrupted>(entity, local91) //(Entity entity, T componentData)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate> _GlobalDeathFunctions = this._GlobalDeathFunctions

		_GlobalDeathFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate> _OnKillFunctions = this._OnKillFunctions

		_OnKillFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate> _OnDeathFunctions = this._OnDeathFunctions

		_OnDeathFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate> _OnSpawnedFunctions = this._OnSpawnedFunctions

		_OnSpawnedFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate> _ScheduledFunctions = this._ScheduledFunctions

		_ScheduledFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate> _GenericEventFunctions = this._GenericEventFunctions

		_GenericEventFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate> _OnPlacementResultFunctions = this._OnPlacementResultFunctions

		_OnPlacementResultFunctions.RegisterFunction(methodInfo) //(MethodInfo method)
		local13 += 1
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate> _MessageFuncs = this._MessageFuncs

		System.String name2 = methodInfo.Name

		_MessageFuncs.SetFunction(name, methodInfo, name2, type) //(String typeName, MethodInfo method, String methodName, Type type)

		INSN_180BCBB80:
		local13 += 1

		INSN_180BCBB87:
		local7 += 1
		endif
    
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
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
            goto INSN_180BCACEC
        endif
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs
		System.Int32 _GuidHash = prefabGuid._GuidHash

		_SpawnFuncs.CreateSortedFunctionsLists(_GuidHash, _Names3) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs
		System.Collections.Generic.List`1<System.String> _Names4 = this._Names
		System.Int32 _GuidHash2 = prefabGuid._GuidHash

		_UpdateFuncs.CreateSortedFunctionsLists(_GuidHash2, _Names4) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs
		System.Collections.Generic.List`1<System.String> _Names5 = this._Names
		System.Int32 _GuidHash3 = prefabGuid._GuidHash

		_DestroyFuncs.CreateSortedFunctionsLists(_GuidHash3, _Names5) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate> _OnTickFuncs = this._OnTickFuncs
		System.Collections.Generic.List`1<System.String> _Names6 = this._Names
		System.Int32 _GuidHash4 = prefabGuid._GuidHash

		_OnTickFuncs.CreateSortedFunctionsLists(_GuidHash4, _Names6) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate> _MessageFuncs = this._MessageFuncs
		System.Collections.Generic.List`1<System.String> _Names7 = this._Names
		System.Int32 _GuidHash5 = prefabGuid._GuidHash

		_MessageFuncs.CreateSortedFunctionsLists(_GuidHash5, _Names7) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate> _GameplayEventCallbackFunctions = this._GameplayEventCallbackFunctions
		System.Collections.Generic.List`1<System.String> _Names8 = this._Names
		System.Int32 _GuidHash6 = prefabGuid._GuidHash

		_GameplayEventCallbackFunctions.CreateSortedFunctionsLists(_GuidHash6, _Names8) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate> _AbilityCastStartedCallbacks = this._AbilityCastStartedCallbacks
		System.Collections.Generic.List`1<System.String> _Names9 = this._Names
		System.Int32 _GuidHash7 = prefabGuid._GuidHash

		_AbilityCastStartedCallbacks.CreateSortedFunctionsLists(_GuidHash7, _Names9) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate> _AbilityCastUpdateCallbacks = this._AbilityCastUpdateCallbacks
		System.Collections.Generic.List`1<System.String> _Names10 = this._Names
		System.Int32 _GuidHash8 = prefabGuid._GuidHash

		_AbilityCastUpdateCallbacks.CreateSortedFunctionsLists(_GuidHash8, _Names10) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate> _AbilityCastFinishedCallbacks = this._AbilityCastFinishedCallbacks
		System.Collections.Generic.List`1<System.String> _Names11 = this._Names
		System.Int32 _GuidHash9 = prefabGuid._GuidHash

		_AbilityCastFinishedCallbacks.CreateSortedFunctionsLists(_GuidHash9, _Names11) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedCallbacks = this._AbilityCastEndedCallbacks
		System.Collections.Generic.List`1<System.String> _Names12 = this._Names
		System.Int32 _GuidHash10 = prefabGuid._GuidHash

		_AbilityCastEndedCallbacks.CreateSortedFunctionsLists(_GuidHash10, _Names12) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate> _AbilityPostCastFinishedCallbacks = this._AbilityPostCastFinishedCallbacks
		System.Collections.Generic.List`1<System.String> _Names13 = this._Names
		System.Int32 _GuidHash11 = prefabGuid._GuidHash

		_AbilityPostCastFinishedCallbacks.CreateSortedFunctionsLists(_GuidHash11, _Names13) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate> _AbilityPostCastEndedCallbacks = this._AbilityPostCastEndedCallbacks
		System.Collections.Generic.List`1<System.String> _Names14 = this._Names
		System.Int32 _GuidHash12 = prefabGuid._GuidHash

		_AbilityPostCastEndedCallbacks.CreateSortedFunctionsLists(_GuidHash12, _Names14) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate> _AbilityInterruptedCallbacks = this._AbilityInterruptedCallbacks
		System.Collections.Generic.List`1<System.String> _Names15 = this._Names
		System.Int32 _GuidHash13 = prefabGuid._GuidHash

		_AbilityInterruptedCallbacks.CreateSortedFunctionsLists(_GuidHash13, _Names15) //(Int32 typeId, List`1 baseTypes)

		INSN_180BCACEC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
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
            goto INSN_180BCB0ED
        endif
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		_SpawnFuncs.CreateSortedFunctionsLists(local4, _Names3) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs
		System.Collections.Generic.List`1<System.String> _Names4 = this._Names

		_UpdateFuncs.CreateSortedFunctionsLists(local4, _Names4) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs
		System.Collections.Generic.List`1<System.String> _Names5 = this._Names

		_DestroyFuncs.CreateSortedFunctionsLists(local4, _Names5) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate> _OnTickFuncs = this._OnTickFuncs
		System.Collections.Generic.List`1<System.String> _Names6 = this._Names

		_OnTickFuncs.CreateSortedFunctionsLists(local4, _Names6) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate> _MessageFuncs = this._MessageFuncs
		System.Collections.Generic.List`1<System.String> _Names7 = this._Names

		_MessageFuncs.CreateSortedFunctionsLists(local4, _Names7) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate> _GameplayEventCallbackFunctions = this._GameplayEventCallbackFunctions
		System.Collections.Generic.List`1<System.String> _Names8 = this._Names

		_GameplayEventCallbackFunctions.CreateSortedFunctionsLists(local4, _Names8) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate> _AbilityCastStartedCallbacks = this._AbilityCastStartedCallbacks
		System.Collections.Generic.List`1<System.String> _Names9 = this._Names

		_AbilityCastStartedCallbacks.CreateSortedFunctionsLists(local4, _Names9) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate> _AbilityCastUpdateCallbacks = this._AbilityCastUpdateCallbacks
		System.Collections.Generic.List`1<System.String> _Names10 = this._Names

		_AbilityCastUpdateCallbacks.CreateSortedFunctionsLists(local4, _Names10) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate> _AbilityCastFinishedCallbacks = this._AbilityCastFinishedCallbacks
		System.Collections.Generic.List`1<System.String> _Names11 = this._Names

		_AbilityCastFinishedCallbacks.CreateSortedFunctionsLists(local4, _Names11) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedCallbacks = this._AbilityCastEndedCallbacks
		System.Collections.Generic.List`1<System.String> _Names12 = this._Names

		_AbilityCastEndedCallbacks.CreateSortedFunctionsLists(local4, _Names12) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate> _AbilityPostCastFinishedCallbacks = this._AbilityPostCastFinishedCallbacks
		System.Collections.Generic.List`1<System.String> _Names13 = this._Names

		_AbilityPostCastFinishedCallbacks.CreateSortedFunctionsLists(local4, _Names13) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate> _AbilityPostCastEndedCallbacks = this._AbilityPostCastEndedCallbacks
		System.Collections.Generic.List`1<System.String> _Names14 = this._Names

		_AbilityPostCastEndedCallbacks.CreateSortedFunctionsLists(local4, _Names14) //(Int32 typeId, List`1 baseTypes)
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate> _AbilityInterruptedCallbacks = this._AbilityInterruptedCallbacks
		System.Collections.Generic.List`1<System.String> _Names15 = this._Names

		_AbilityInterruptedCallbacks.CreateSortedFunctionsLists(local4, _Names15) //(Int32 typeId, List`1 baseTypes)

		INSN_180BCB0ED:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void RegisterType(Unity.Entities.Entity entity, System.Type parentType, System.Collections.Generic.List`1<System.String> names)

		System.Type[] nestedTypes = parentType.GetNestedTypes(48) //(BindingFlags bindingAttr)
		ulong local5 = 0
		System.Int32 length = nestedTypes.Length

		if (local5 < length)
		    System.Type type = nestedTypes[local5]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ServerScript' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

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

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void OnUpdate()

		Unity.Core.TimeData time = base.Time
		this._ServerGameManager.TimeSinceStartup = constant5

		Unity.Core.TimeData time2 = base.Time
		System.Single deltaTime = time2.DeltaTime
		this._ServerGameManager.DeltaTime = deltaTime

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void PrepareDependencies(EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		_CollisionSystem. = constant12
		Unity.Physics.Broadphase broadphase = collisionWorldAndComplete.Broadphase
		_CollisionSystem. = broadphase
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant12
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant12
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant12
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant12
		_CollisionSystem. = constant13
		Unity.Physics.Broadphase broadphase2 = collisionWorldAndComplete.Broadphase
		_CollisionSystem.m_StatePtr = broadphase2
		  = collisionWorldAndComplete.
		_CollisionSystem._StaticBodyWorld = constant13
		  = collisionWorldAndComplete.
		_CollisionSystem._IsServer = broadphase2
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant13
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase2
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant13
		Unity.Physics.Broadphase broadphase3 = collisionWorldAndComplete.Broadphase
		_CollisionSystem. = constant15
		  = collisionWorldAndComplete.
		_CollisionSystem.m_StatePtr = broadphase3
		  = collisionWorldAndComplete.
		_CollisionSystem._StaticBodyWorld = constant15
		  = collisionWorldAndComplete.
		_CollisionSystem._IsServer = broadphase3
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant15
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase3
		  = collisionWorldAndComplete.
		_CollisionSystem. = constant15
		  = collisionWorldAndComplete.
		_CollisionSystem. = broadphase3
		System.Int32 m_Length = collisionWorldAndComplete.Broadphase.m_DynamicTree.NodeFilters.m_Length
		_CollisionSystem. = constant15
		System.Int32 m_Length2 = collisionWorldAndComplete.Broadphase.m_DynamicTree.BodyFilters.m_Length
		_CollisionSystem. = m_Length
		_CollisionSystem. = m_Length2
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettingsAccessor = this._BalanceSettingsAccessor
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _DebugSettingsAccessor = this._DebugSettingsAccessor

		ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()
		this._ServerGameManager = 1

		Unity.Entities.EntityManager entityManager = base.EntityManager
		this._ServerGameManager._EntityManager = entityManager
		this._ServerGameManager._TeamChecker = constant10
		this._ServerGameManager._TeamChecker._TeamsChecked = _TeamsChecked
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem
		ProjectM.DetectModificationLeaksSystem _DetectModificationLeaksSystem = this._DetectModificationLeaksSystem
		ProjectM.ModificationIDs ModificationIDs = _ModificationSystem.<ModificationIDs>k__BackingField
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = _DetectModificationLeaksSystem.ModificationReferences

		.SetupModifications(ModificationIDs, modificationReferences) //(ModificationIDs modificationIds, NativeMultiHashMap`2 modificationSourceMappings)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem2.NetworkedSequencePrefab

		.SetPrefabLookupMap(_PrefabCollectionSystem2, networkedSequencePrefab) //(PrefabCollectionSystem prefabCollectionSystem, Entity networkedEntity)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		.SetItemLookupMap(_GameDataSystem) //(GameDataSystem gameDataSystem)

		Unity.Entities.World world = base.World

		ProjectM.Scripting.TriggerSystem existingSystem = world.GetExistingSystem<ProjectM.Scripting.TriggerSystem>()
		Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData> _TriggerData = existingSystem._TriggerData
		this._ServerGameManager._TriggerData = _TriggerData

		Unity.Entities.World world2 = base.World

		ProjectM.CurveCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.CurveCollectionSystem>()

		[instruction error - managed method being called is null]
		this._ServerGameManager.CurveCollection = constant34
		  = existingSystem2.
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> _ColliderCastHits = this._ColliderCastHits
		Unity.Collections.NativeList`1<Unity.Physics.RaycastHit> _RayCastHits = this._RayCastHits
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.
		  = existingSystem2.

		System.Boolean boolean = base.HasSingleton<ProjectM.Physics.DebugShowPhysicsCasts>()
		Unity.Entities.SystemState* m_StatePtr = this.m_StatePtr

		.SetFrameData()
		this._ServerGameManager.CommandBuffer = constant42
		this._ServerGameManager.DestroyCommandBuffer = constant44
		ProjectM.CollisionDetectionSystem_Base _CollisionDetectionSystem = this._CollisionDetectionSystem

		ProjectM.CollisionDetection collisionDetectionAndComplete = .GetCollisionDetectionAndComplete()
		this._ServerGameManager.SpatialLookup = constant50

		System.Boolean boolean2 = .HasSingleton()
		this._ServerGameManager.HasDayNightCycle = boolean2

		if (boolean2 != False)

		    T singleton = .GetSingleton()
		    this._ServerGameManager.DayNightCycle = constant55
		      = .
		    this._ServerGameManager.DayNightCycle.DayNightCycleStartTime = m_StatePtr
		      = .
		    this._ServerGameManager.DayNightCycle.MorningMoodTransitionDurationBeforeSunrise = constant55
		      = .
		    this._ServerGameManager.DayNightCycle.MorningShadowTransitionDurationBeforeSunrise = m_StatePtr
		      = .
		    this._ServerGameManager.DayNightCycle.DurationBeforeSunDamageAfterSunrise = constant55
		      = .
		    this._ServerGameManager.DayNightCycle.BloodMoonFrequency_Min = m_StatePtr
		      = .
		    this._ServerGameManager.DayNightCycle.DayTimeSpan = constant55
		      = .
		    this._ServerGameManager.DayNightCycle.AmbientBiome = m_StatePtr
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void FinalizeDependencies()
		ulong local1 = 0
		this._ServerGameManager = 0
		this._ServerGameManager.CommandBuffer = local1
		this. = local1
		this._ServerGameManager.DestroyCommandBuffer = local1
		this. = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate> _SpawnFuncs = this._SpawnFuncs

		_SpawnFuncs.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate> _UpdateFuncs = this._UpdateFuncs

		_UpdateFuncs.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate> _DestroyFuncs = this._DestroyFuncs

		_DestroyFuncs.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate> _OnTickFuncs = this._OnTickFuncs

		_OnTickFuncs.Clear()
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate> _MessageFuncs = this._MessageFuncs

		_MessageFuncs.Clear()
		ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate> _GameplayEventCallbackFunctions = this._GameplayEventCallbackFunctions

		_GameplayEventCallbackFunctions.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate> _AbilityCastStartedCallbacks = this._AbilityCastStartedCallbacks

		_AbilityCastStartedCallbacks.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate> _AbilityCastUpdateCallbacks = this._AbilityCastUpdateCallbacks

		_AbilityCastUpdateCallbacks.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate> _AbilityCastFinishedCallbacks = this._AbilityCastFinishedCallbacks

		_AbilityCastFinishedCallbacks.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate> _AbilityCastEndedCallbacks = this._AbilityCastEndedCallbacks

		_AbilityCastEndedCallbacks.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate> _AbilityPostCastFinishedCallbacks = this._AbilityPostCastFinishedCallbacks

		_AbilityPostCastFinishedCallbacks.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate> _AbilityPostCastEndedCallbacks = this._AbilityPostCastEndedCallbacks

		_AbilityPostCastEndedCallbacks.Clear()
		ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate> _AbilityInterruptedCallbacks = this._AbilityInterruptedCallbacks

		_AbilityInterruptedCallbacks.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate> _StatChangeCallbackFunctions = this._StatChangeCallbackFunctions

		_StatChangeCallbackFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate> _TriggerCallbackFunctions = this._TriggerCallbackFunctions

		_TriggerCallbackFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate> _ScheduledFunctions = this._ScheduledFunctions

		_ScheduledFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate> _GlobalDeathFunctions = this._GlobalDeathFunctions

		_GlobalDeathFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate> _OnKillFunctions = this._OnKillFunctions

		_OnKillFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate> _OnDeathFunctions = this._OnDeathFunctions

		_OnDeathFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate> _OnSpawnedFunctions = this._OnSpawnedFunctions

		_OnSpawnedFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate> _GenericEventFunctions = this._GenericEventFunctions

		_GenericEventFunctions.Clear()
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate> _OnPlacementResultFunctions = this._OnPlacementResultFunctions

		_OnPlacementResultFunctions.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetTriggerFunctionHash(ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate> _TriggerCallbackFunctions = this._TriggerCallbackFunctions

		System.Int32 functionHash = _TriggerCallbackFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetStatChangeFunctionHash(ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate> _StatChangeCallbackFunctions = this._StatChangeCallbackFunctions

		System.Int32 functionHash = _StatChangeCallbackFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetScheduledFunctionHash(ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate> _ScheduledFunctions = this._ScheduledFunctions

		System.Int32 functionHash = _ScheduledFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetGlobalDeathFunctionHash(ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate> _GlobalDeathFunctions = this._GlobalDeathFunctions

		System.Int32 functionHash = _GlobalDeathFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetOnKillFunctionHash(ProjectM.Scripting.ServerScriptMapper/OnKillDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate> _OnKillFunctions = this._OnKillFunctions

		System.Int32 functionHash = _OnKillFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetOnDeathFunctionHash(ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate> _OnDeathFunctions = this._OnDeathFunctions

		System.Int32 functionHash = _OnDeathFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetOnSpawnedFunctionHash(ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate> _OnSpawnedFunctions = this._OnSpawnedFunctions

		System.Int32 functionHash = _OnSpawnedFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetGenericEventFunctionHash(ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate function)
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate> _GenericEventFunctions = this._GenericEventFunctions

		System.Int32 functionHash = _GenericEventFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Int32 GetPlacementResultFunctionHash(ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate function)

		if (constant1 == 0)
		endif
        
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate> _OnPlacementResultFunctions = this._OnPlacementResultFunctions

		System.Int32 functionHash = _OnPlacementResultFunctions.GetFunctionHash(function) //(T function)
		return functionHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


