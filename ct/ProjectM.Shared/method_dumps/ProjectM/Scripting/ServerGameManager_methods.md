Type: ServerGameManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.ModificationIDs get_ModificationIDs()
		this.DependenciesInitialized = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> get_ItemLookupMap()
		this.DependenciesInitialized = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void set_ItemLookupMap(Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> value)
		this.<ItemLookupMap>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData> get_TriggerData()
		this.DependenciesInitialized = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetEntityManager(Unity.Entities.EntityManager entityManager)
		this._EntityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetConditionChecker(ProjectM.GameplayConditionChecker conditionChecker)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetTeamChecker(ProjectM.TeamCheckerMain teamChecker)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamChecker._TeamsChecked
		this._TeamChecker = constant1
		this._TeamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.EntityManager GetEntityManager()
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		return _EntityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.TeamCheckerMain GetTeamChecker()
		this.DependenciesInitialized = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetPrefabLookupMap(ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.Entity networkedEntity)

		Unity.Entities.Entity sCTCollection = prefabCollectionSystem.SCTCollection

		ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		this.SCTTypes = constant8
		ProjectM.PrefabGUID needExplosives_Type = componentData.NeedExplosives_Type
		this.SCTTypes.NeedExplosives_Type = needExplosives_Type
		ProjectM.PrefabGUID healing_Type = componentData.Healing_Type
		this.SCTTypes.Healing_Type = healing_Type
		ProjectM.PrefabGUID generic_Type = componentData.Generic_Type
		this.SCTTypes.Generic_Type = generic_Type
		ProjectM.PrefabGUID castFailResult_Type = componentData.CastFailResult_Type
		this.SCTTypes.CastFailResult_Type = castFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = componentData.PvPProtectedIN_Type
		this.SCTTypes.PvPProtectedIN_Type = pvPProtectedIN_Type
		  = componentData.
		this. = componentData
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap
		this._NetworkedSequence = networkedEntity
		this.PrefabLookupMap = _PrefabGuidToEntityMap

		Unity.Entities.Entity scrollingCombatTextEventPrefab = prefabCollectionSystem.ScrollingCombatTextEventPrefab
		this._SCTPrefab = scrollingCombatTextEventPrefab
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetupModifications(ProjectM.ModificationIDs modificationIds, Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationSourceMappings)
		this._ModificationIDs = constant1
		this.ModificationSourceMappings = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetTriggerData(Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData> triggerData)
		this._TriggerData = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetItemLookupMap(ProjectM.GameDataSystem gameDataSystem)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = gameDataSystem.<ItemHashLookupMap>k__BackingField
		this.<ItemLookupMap>k__BackingField = ItemHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> ItemGroupHashLookupMap = gameDataSystem.<ItemGroupHashLookupMap>k__BackingField
		this.ItemGroupHashLookupMap = ItemGroupHashLookupMap
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void PlaySequenceOnTarget(Unity.Entities.Entity target, ProjectM.SequenceGUID sequenceGuid, System.Single scale, Unity.Entities.Entity secondaryTarget)
		System.Int32 local5 = sequenceGuid.GuidHash
		Unity.Entities.Entity _NetworkedSequence = this._NetworkedSequence

		Unity.Entities.Entity entity = .Instantiate(_NetworkedSequence) //(Entity e)
		ulong local9 = 0

		[instruction error - managed method being called is null]
		  = local9.

		[instruction error - managed method being called is null]
		  = local9.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		ProjectM.SpawnUtility.DisableSpawned()

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		  = component.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		Unity.Transforms.Rotation component2 = .GetComponent<Unity.Transforms.Rotation>()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void PlaySequenceOnPosition(Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, ProjectM.SequenceGUID sequenceGuid, System.Single scale, Unity.Entities.Entity secondaryTarget)
		System.Int32 local6 = sequenceGuid.GuidHash
		Unity.Entities.Entity _NetworkedSequence = this._NetworkedSequence

		Unity.Entities.Entity entity = .Instantiate(_NetworkedSequence) //(Entity e)
		ulong local10 = 0

		[instruction error - managed method being called is null]
		  = local10.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		ProjectM.SpawnUtility.DisableSpawned()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		System.Single single = position.z

		[instruction error - managed method being called is null]

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void PlayImpactSequence(ProjectM.PrefabGUID impactMappingGuid, Unity.Entities.Entity target, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, ProjectM.SequenceGUID impactSequenceGuid, System.Single scale, System.Boolean skipMaterialSequence)
		System.Int32 local8 = impactMappingGuid.GuidHash
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    ProjectM.Sequencer.ImpactMaterial component = this.GetComponent<Unity.Transforms.Translation>(target) //(Entity entity)

		    if (component != 0)

		        ProjectM.Sequencer.ImpactMaterial component2 = .GetComponent<ProjectM.Sequencer.ImpactMaterial>()
		        System.Boolean playOnSelf = component2.PlayOnSelf

		        if (playOnSelf != local10)

		            Unity.Transforms.Translation component3 = this.GetComponent<ProjectM.Sequencer.ImpactMaterial>(target) //(Entity entity)

		            if (component3 != 0)

		                Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		                  = component4.
		                position.z = component4
		            endif
                    

		            Unity.Transforms.Translation component5 = .GetComponent<Unity.Transforms.Translation>()
		            System.Single single = position.z
		              = component5.

		            if (component3 != 0)
                        goto INSN_182EE869F
                    endif

		            if (component3 != 0)
                        goto INSN_182EE8695
                    endif

		            INSN_182EE8695:

		            if (1 == 0)
                        goto INSN_182EE87C4
                    endif

		            INSN_182EE869F:

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		            System.Single single2 = float3.z

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		            [instruction error - managed method being called is null]
		              = quaternion.
		            System.Single single3 = position.z
		            position.z = quaternion
		        endif
                

		        if ( == 0)
                    goto INSN_182EE88DE
                endif
		        Unity.Entities.Entity _NetworkedSequence = this._NetworkedSequence

		        Unity.Entities.Entity entity = .Instantiate(_NetworkedSequence) //(Entity e)

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        ProjectM.SpawnUtility.DisableSpawned(local9, entity) //(EntityCommandBufferSafe commandBuffer, Entity entity)

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		        System.Single single4 = position.z

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_182EE88DE:

		        if (entity == 0)
                    goto INSN_182EE8AF7
                endif

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.Sequencer.ImpactMaterialMappingBuffer>()

		        if (boolean2 == False)
                    goto INSN_182EE8AF7
                endif

		        System.Int32 length = this.Length

		        if (length <= 0)
                    goto INSN_182EE8AF7
                endif

		        ProjectM.Sequencer.ImpactMaterialMappingBuffer item = this.Item

		        if (item != entity)
                    goto INSN_182EE8AD3
                endif
		        Unity.Entities.Entity _NetworkedSequence2 = this._NetworkedSequence

		        Unity.Entities.Entity entity2 = .Instantiate(_NetworkedSequence2) //(Entity e)
		        ulong local47 = 0

		        ProjectM.Sequencer.ImpactMaterialMappingBuffer item2 = .Item

		        [instruction error - managed method being called is null]
		          = item2.

		        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		        [instruction error - managed method being called is null]

		        ProjectM.SpawnUtility.DisableSpawned()

		        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)
		        System.Single single5 = position.z

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_182EE8AD3:
		        local10 += 1

		        System.Int32 length2 = .Length

		        INSN_182EE8AF7:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.Scripting.ListenerId AddStatChangeListener(Unity.Entities.Entity self, Unity.Entities.Entity entity, ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate callback, System.Boolean outgoing)

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 statChangeFunctionHash = existingSystem.GetStatChangeFunctionHash(callback) //(StatChangeCallbackDelegate function)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'StatChangeListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ListenerTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		ulong local24 = 0

		..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		.AddComponents()
		ulong local26 = 0

		.SetComponentData<ProjectM.StatChangeListener>()

		.SetComponentData<ProjectM.Attach>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.Scripting.ListenerId AddGlobalDeathListener(Unity.Entities.Entity self, ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate callback)

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 globalDeathFunctionHash = existingSystem.GetGlobalDeathFunctionHash(callback) //(GlobalDeathDelegate function)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GlobalDeathListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ListenerTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		ulong local22 = 0

		local22..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		.AddComponents()

		.SetComponentData<ProjectM.GlobalDeathListener>()

		.SetComponentData<ProjectM.Attach>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.Scripting.ListenerId AddOnKillListener(Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.Scripting.ServerScriptMapper/OnKillDelegate callback)

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 onKillFunctionHash = existingSystem.GetOnKillFunctionHash(callback) //(OnKillDelegate function)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'OnKillListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ListenerTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		ulong local23 = 0

		local23..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		.AddComponents()

		.SetComponentData<ProjectM.OnKillListener>()

		.SetComponentData<ProjectM.Attach>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.Scripting.ListenerId AddOnDeathListener(Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate callback)

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 onDeathFunctionHash = existingSystem.GetOnDeathFunctionHash(callback) //(OnDeathDelegate function)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'OnDeathListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'ListenerTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		ulong local23 = 0

		local23..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		.AddComponents()

		.SetComponentData<ProjectM.OnDeathListener>()

		.SetComponentData<ProjectM.Attach>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.Scripting.ListenerId AddEventListener(Unity.Entities.Entity self, ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate callback)

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 genericEventFunctionHash = existingSystem.GetGenericEventFunctionHash(callback) //(GenericEventDelegate function)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle) //(Type type)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'GenericEventListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'ListenerTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		ulong local26 = 0

		local26..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		.AddComponents()

		.SetComponentData<ProjectM.Scripting.GenericEventListener>()

		.SetComponentData<ProjectM.Attach>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void RemoveListener(ProjectM.Scripting.ListenerId listener)

		System.Boolean boolean = .HasComponent<ProjectM.Scripting.ListenerTag>()

		if (boolean != False)
		    EntityCommandBufferSafe destroyCommandBuffer = this.DestroyCommandBuffer

		    ProjectM.Shared.DestroyUtility.Destroy()
		    return
		endif
        
		System.Object[] local6 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local6 == 0)
            goto INSN_182EE9228
        endif

		if (local6 == 0)
            goto INSN_182EE939D
        endif

		INSN_182EE9228:
		local6[0] = local6
		  = .

		if (GameManager_Shared == 0)
            goto INSN_182EE9287
        endif

		if (GameManager_Shared == 0)
            goto INSN_182EE93BD
        endif

		INSN_182EE9287:
		local6[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EE92E6
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EE93DD
        endif

		INSN_182EE92E6:
		local6[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EE9335
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EE93FD
        endif

		INSN_182EE9335:
		local6[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Tried to remove listener: {3} but it doesn't exists.", local6) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_182EE939D:

		INSN_182EE93BD:

		INSN_182EE93DD:

		INSN_182EE93FD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity CreateEvent(T value)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GenericEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		ulong local12 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.AddComponents(entity, local12) //(Entity entity, ComponentTypes types)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle()

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle3) //(Type type)

		.SetComponentData<ProjectM.Scripting.GenericEvent>()

		.SetComponentData<ProjectM.Scripting.GenericEvent>()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void ScheduleFunction(Unity.Entities.Entity self, System.Single time, ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate callback)

		Unity.Entities.World world = .World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 scheduledFunctionHash = existingSystem.GetScheduledFunctionHash(callback) //(ScheduledFunctionDelegate function)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ScheduledFunction' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		ulong local19 = 0

		local19..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.AddComponents()

		.SetComponentData<ProjectM.Scripting.ScheduledFunction>()

		.SetComponentData<ProjectM.Attach>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity SendMessage(Unity.Entities.Entity target, System.String functionName)

		Unity.Entities.Entity entity = .CreateEntity()

		System.Int32 hashCode = functionName.GetHashCode()

		System.Boolean boolean = .AddComponentData<ProjectM.Scripting.MessageFunctionEvent>()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealHealing(Unity.Entities.Entity self, Unity.Entities.Entity target, System.Single healing, System.Boolean trueHealing, System.Boolean isLeech)

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            
		    ulong local9 = 0
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent(_EntityManager, local9, target, healing, boolean, self) //(EntityManager entityManager, StatType statType, Entity entity, Single change, Int32 statChangeFlags, Entity source)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealHealing(Unity.Entities.Entity self, Unity.Entities.Entity target, System.Single healing, System.Boolean sct, System.Boolean trueHealing, System.Boolean isLeech)

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealHealing(Unity.Entities.Entity self, Unity.Entities.Entity target, System.Single healing, System.Boolean sct, System.Boolean trueHealing, System.Boolean ignoreAmplify, System.Boolean isLeech)

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealHealing(Unity.Entities.Entity self, Unity.Entities.Entity target, System.Single healing, ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate callback, System.Boolean trueHealing)
		ulong local6 = 0

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            
		    ulong local10 = 0

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent(local8, local10, target, healing, boolean, self) //(EntityManager entityManager, StatType statType, Entity entity, Single change, Int32 statChangeFlags, Entity source)

		    Unity.Entities.World world = .World

		    ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		    System.Int32 statChangeFunctionHash = existingSystem.GetStatChangeFunctionHash()

		    Unity.Entities.DynamicBuffer`1<ProjectM.StatChangeEventCallback> dynamicBuffer = .AddBuffer<ProjectM.StatChangeEventCallback>()

		    System.Int32 int32 = .Add()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealEnergy(Unity.Entities.Entity self, Unity.Entities.Entity target, System.Single energy)

		System.Boolean boolean = this.VerifyComponent<ProjectM.Energy>(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent(_EntityManager, 2, target, energy, boolean, self) //(EntityManager entityManager, StatType statType, Entity entity, Single change, Int32 statChangeFlags, Entity source)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealDamage(Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.DealDamageParameters parameters, System.Single modifier, ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate callback)
		ulong local6 = 0

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager
		    System.Single siegeFactor = parameters.SiegeFactor
		    System.Single mechanical = parameters.MaterialModifiers.Mechanical
		    System.Single basicStructure = parameters.MaterialModifiers.BasicStructure
		    System.Single siegeAltar = parameters.MaterialModifiers.SiegeAltar
		    System.Single lightArmor = parameters.MaterialModifiers.LightArmor
		    System.Single massiveResource = parameters.MaterialModifiers.MassiveResource

		    Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()

		    if (constant12 != 0)

		        Unity.Entities.World world = .World

		        ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		        System.Int32 statChangeFunctionHash = existingSystem.GetStatChangeFunctionHash()

		        Unity.Entities.DynamicBuffer`1<ProjectM.StatChangeEventCallback> dynamicBuffer = .AddBuffer<ProjectM.StatChangeEventCallback>()

		        System.Int32 int32 = .Add()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealDamage(Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.MainDamageType damageType, System.Single mainFactor, System.Single resourceFactor, System.Single siegeFactor, System.Single resourceModifier, ProjectM.EntityTypeModifiers typeModifiers, System.Single modifier, System.Boolean showSct, System.Boolean causeDurabilityLoss, System.Boolean isDoT, ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate callback)
		System.Int32 local14 = damageType.value__
		ulong local15 = 0

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		     += constant9
		    ulong local18 = 0

		    Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()

		    if (constant20 != 0)

		        Unity.Entities.World world = .World

		        ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		        System.Int32 statChangeFunctionHash = existingSystem.GetStatChangeFunctionHash()

		        Unity.Entities.DynamicBuffer`1<ProjectM.StatChangeEventCallback> dynamicBuffer = .AddBuffer<ProjectM.StatChangeEventCallback>()

		        System.Int32 int32 = .Add()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DealDamage(Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.EntityTypeModifiers typeModifier, System.Single rawDamage, System.Single rawDamagePercent, System.Single modifier, System.Boolean showSct, System.Boolean causeDurabilityLoss, System.Boolean isDoT, ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate callback, ProjectM.MainDamageType mainDamageTye)
		ulong local12 = 0

		System.Boolean boolean = this.VerifyComponent<ProjectM.Health>(target) //(Entity entity)

		if (boolean != False)
		     += constant9
		    System.Single beast = typeModifier.Beast
		    ulong local16 = 0
		    System.Single reinforcedStructure = typeModifier.ReinforcedStructure
		    System.Single wood = typeModifier.Wood
		    System.Single vBlood = typeModifier.VBlood
		    ulong local20 = 0

		    Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()

		    if (constant20 != 0)

		        Unity.Entities.World world = .World

		        ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		        System.Int32 statChangeFunctionHash = existingSystem.GetStatChangeFunctionHash()

		        Unity.Entities.DynamicBuffer`1<ProjectM.StatChangeEventCallback> dynamicBuffer = .AddBuffer<ProjectM.StatChangeEventCallback>()

		        System.Int32 int32 = .Add(local20) //(T elem)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean VerifyComponent(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		    return True
		endif
        

		System.Boolean boolean2 = .Exists(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18194F170
        endif
		System.Object[] local5 = new System.Object[5]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local5 == 0)
            goto INSN_18194EF7E
        endif

		if (local5 == 0)
            goto INSN_18194F23C
        endif

		INSN_18194EF7E:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_18194EFDD
        endif

		if (GameManager_Shared == 0)
            goto INSN_18194F25C
        endif

		INSN_18194EFDD:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18194F03C
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18194F27C
        endif

		INSN_18194F03C:
		local5[2] = currentlyExecutingPefabGUID

		System.String debugName = this.GetDebugName(entity) //(Entity entity)

		if (debugName == 0)
            goto INSN_18194F083
        endif

		if (debugName == 0)
            goto INSN_18194F29C
        endif

		INSN_18194F083:
		local5[3] = debugName
		  = debugName.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.String name = typeFromHandle.Name

		if (name == 0)
            goto INSN_18194F109
        endif

		if (name == 0)
            goto INSN_18194F2BC
        endif

		INSN_18194F109:
		local5[4] = name

		System.String string = System.String.Format("{0}:{1} {2} VerifyComponent failed - entity {3} does not have {4}-component!", local5) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local17 = 0
		return local17

		INSN_18194F170:
		Unity.Entities.Entity currentlyExecutingEntity2 = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity
		  = .
		ProjectM.PrefabGUID currentlyExecutingPefabGUID2 = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		System.String string2 = System.String.Format("{0}:{1} {2} VerifyComponent failed - entity does not exists!", currentlyExecutingEntity2, currentlyExecutingEntity2, currentlyExecutingEntity2) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local24 = 0
		return local24

		INSN_18194F23C:

		INSN_18194F25C:

		INSN_18194F27C:

		INSN_18194F29C:

		INSN_18194F2BC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateGameplayEvent(ProjectM.GameplayEventId id, Unity.Entities.Entity spellSource, ProjectM.EntityOwner entityOwner, Unity.Entities.Entity spellTarget, Unity.Entities.Entity target, Unity.Mathematics.float3 originPos, Unity.Mathematics.float3 pos, Unity.Mathematics.quaternion rotation)
		. = 0

		ProjectM.GameplayEvent.Create()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateGameplayEvent(ProjectM.GameplayEventId id, Unity.Entities.Entity self)

		this.CreateGameplayEvent(id, self, self) //(GameplayEventId id, Entity self, Entity target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateGameplayEvent(ProjectM.GameplayEventId id, Unity.Entities.Entity self, Unity.Entities.Entity target)

		Unity.Transforms.Translation component = this.GetComponent<Unity.Transforms.Translation>(self) //(Entity entity)

		if (component != 0)

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.
		else
		      = .
		endif
        

		Unity.Transforms.Translation component3 = this.GetComponent<Unity.Transforms.Translation>(target) //(Entity entity)

		if (component3 == 0)
            goto INSN_182EE59F2
        endif

		Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		  = component4.

		INSN_182EE59F2:
		  = .

		Unity.Transforms.Rotation component5 = this.GetComponent<Unity.Transforms.Translation>(target) //(Entity entity)

		if (component5 == 0)
            goto INSN_182EE5A3A
        endif

		Unity.Transforms.Rotation component6 = .GetComponent<Unity.Transforms.Rotation>()

		INSN_182EE5A3A:
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetOwner()
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer

		ProjectM.GameplayEvent.Create()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Int32 GetInventoryItemCount(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType)
		System.Int32 local3 = itemType.GuidHash
		ulong local4 = 0

		System.Boolean boolean = this.HasComponent<ProjectM.InventoryOwner>(target) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)

		        System.Int32 int32 = ProjectM.InventoryUtilities.ItemCount()
		    else
		        ulong local10 = 0
		    endif
            
		    return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean HasFullInventory(Unity.Entities.Entity target)
		ulong local2 = 0

		System.Boolean boolean = this.HasComponent<ProjectM.InventoryOwner>(target) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)

		        System.Boolean isInventoryFull = ProjectM.InventoryUtilities.IsInventoryFull(local2) //(NativeArray`1 inventory)
		        return isInventoryFull
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryAddInventoryItem(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks, System.Int32& remainingStacks)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemLookupMap = this.<ItemLookupMap>k__BackingField
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		ulong local7 = 0
		System.Int32 local8 = itemType.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryAddItem()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryAddInventoryItem(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks, System.Int32& remainingStacks, System.Nullable`1<System.Int32> startIndex, System.Boolean onlyFillEmptySlots)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemLookupMap = this.<ItemLookupMap>k__BackingField
		ulong local8 = 0
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		System.Int32 local11 = itemType.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryAddItem()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryRemoveInventoryItem(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryRemoveItem(_EntityManager, target, itemType, stacks) //(EntityManager entityManager, Entity target, PrefabGUID type, Int32 stacks)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryDropInventoryItem(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		. = 0
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryDropItem()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryDropRandomInventoryItem(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		System.Int32 local4 = itemType.GuidHash
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemLookupMap = this.<ItemLookupMap>k__BackingField
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryDropRandomItem()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryDropRandomInventoryItem(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType)
		ulong local3 = 0

		System.Boolean boolean = this.TryDropRandomInventoryItem(target, itemType, local3) //(Entity target, PrefabGUID itemType, Int32 stacks)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateDroppedItemEntity(Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		. = 0
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		ProjectM.InventoryUtilitiesServer.CreateDroppedItemEntity()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateStacksIncreaseEvent(Unity.Entities.Entity buff, System.Int32 oldStacks, System.Int32 newStacks)
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		oldStacks = newStacks

		ProjectM.BuffUtility.CreateStacksIncreaseEvent(buff, oldStacks, oldStacks, commandBuffer) //(Entity buffEntity, Int32 oldStacks, Int32 newStacks, EntityCommandBufferSafe initCommandBuffer)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateDroppedItemEntity(Unity.Mathematics.float3 position, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		System.Single single = position.z
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemLookupMap = this.<ItemLookupMap>k__BackingField
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		ProjectM.InventoryUtilitiesServer.CreateDroppedItemEntity()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity InstantiateBuffEntityImmediate(Unity.Entities.Entity creator, Unity.Entities.Entity target, ProjectM.PrefabGUID prefabGuid, ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate callback)
		ulong local5 = 0

		System.Boolean boolean = this.TryInstantiateBuffEntityImmediate()
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryInstantiateBuffEntityImmediate(Unity.Entities.Entity creator, Unity.Entities.Entity target, ProjectM.PrefabGUID prefabGuid, ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate callback)
		ulong local5 = 0

		System.Boolean boolean = this.TryInstantiateBuffEntityImmediate()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryInstantiateBuffEntityImmediate(Unity.Entities.Entity creator, Unity.Entities.Entity target, ProjectM.PrefabGUID prefabGuid, Unity.Entities.Entity& buffEntity, ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate callback)
		System.Int32 local6 = prefabGuid.GuidHash
		ulong local8 = 0

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.Scripting.GameManager_Shared.TryGetOwner()
		    ulong local13 = 0
		    System.Int32 2 = 2

		    System.Boolean boolean3 = ProjectM.BuffUtility.TrySpawnBuff()

		    if (boolean3 != False)

		        if (local6 != 0)

		            Unity.Entities.World world = .World

		            ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		            System.Int32 onSpawnedFunctionHash = existingSystem.GetOnSpawnedFunctionHash()
		            System.Int64 local20 = 1
		            Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'OnSpawnedCallback' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		            ulong local26 = 0
		            local21[0] = componentType

		            Unity.Entities.Entity entity = .CreateEntity(local21) //(ComponentType[] types)

		            .SetComponentData<ProjectM.Scripting.OnSpawnedCallback>(entity, local26) //(Entity entity, T componentData)
		        endif
                
		        System.Int64 local28 = 1
		        return local28
		    endif
            
		endif
        
		System.Int64 local30 = 4
		System.Object[] local31 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local31 == 0)
            goto INSN_182EEAB77
        endif

		if (local31 == 0)
            goto INSN_182EEAD04
        endif

		INSN_182EEAB77:
		local31[0] = local31
		  = .

		if (GameManager_Shared == 0)
            goto INSN_182EEABD4
        endif

		if (GameManager_Shared == 0)
            goto INSN_182EEAD24
        endif

		INSN_182EEABD4:
		local31[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EEAC31
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EEAD44
        endif

		INSN_182EEAC31:
		local31[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EEAC7D
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182EEAD64
        endif

		INSN_182EEAC7D:
		local31[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local31) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local37 = 0

		[instruction error - managed method being called is null]
		local37.m_value = string
		throw new System.NullReferenceException()

		INSN_182EEAD04:

		INSN_182EEAD24:

		INSN_182EEAD44:

		INSN_182EEAD64:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateKnockback(Unity.Entities.Entity creator, Unity.Entities.Entity target, Unity.Mathematics.float3 direction, System.Single duration, System.Single range, ProjectM.KnockbackPower& knockbackPower)
		ulong local7 = 0

		if (local7 < constant8)

		    if (local7 < constant9)
		        System.Single single = direction.z

		        if (local7 == constant9)
		        else
		            ulong local9 = 0
		        endif
                

		        if (local7 != constant9)
                    goto INSN_182EE5CD8
                endif

		        INSN_182EE5CD8:
		        ulong local10 = 0

		        if (local7 != constant9)
                    goto INSN_182EE5CEB
                endif

		        INSN_182EE5CEB:
		        ulong local11 = 0

		        if (local11 == 0)
                    goto INSN_182EE5D4B
                endif

		        if (local10 == 0)
                    goto INSN_182EE5D4B
                endif

		        if (local9 == 0)
                    goto INSN_182EE5D4B
                endif

		        UnityEngine.Debug.Log("CreateKnockback: direction is zero!") //(Object message)
		        return

		        INSN_182EE5D4B:
		        Unity.Entities.EntityManager _EntityManager = this._EntityManager

		        System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetOwner()
		        System.Single single2 = direction.z

		        Unity.Entities.Entity entity = .CreateEntity()

		        System.Boolean boolean2 = .AddComponentData<ProjectM.KnockbackEvent>()
		    endif
            
		endif
        

		UnityEngine.Debug.Log("CreateKnockback: range is 0 or negative!") //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void AddComponentData(Unity.Entities.Entity entity, T componentData)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void RemoveComponent(Unity.Entities.Entity entity)

		System.Boolean boolean = .RemoveComponent(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetBuffer(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<T>& output)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.DynamicBuffer`1<T> GetBuffer(Unity.Entities.Entity entity)
		  = entity.
		this.DependenciesInitialized = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryAddToBuffer(Unity.Entities.Entity entity, T element)
		ulong local3 = 0
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		//UNKNOWN CLASS OFFSET READ HERE

		if (local3 != 0)
		      = local3.
		      = _EntityManager.
		      = entity.

		    [instruction error - managed method being called is null]
		else
		    ulong local7 = 0
		endif
        
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryAddToBufferUnique(Unity.Entities.Entity entity, T element)
		ulong local3 = 0
		Unity.Entities.EntityManager local4 = this._EntityManager
		//UNKNOWN CLASS OFFSET READ HERE

		if (local3 != 0)
		    Unity.Entities.EntityManager local5 = this._EntityManager
		      = local3.
		      = local4.
		      = local3.

		    Unity.Collections.NativeArray`1<T> local7 = .AsNativeArray()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	T GetComponent(Unity.Entities.Entity entity)
		  = entity.
		this.DependenciesInitialized = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.ValueTuple`2<T1,T2> GetComponents(Unity.Entities.Entity entity)
		  = entity.
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this.DependenciesInitialized = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.ValueTuple`3<T1,T2,T3> GetComponents(Unity.Entities.Entity entity)
		  = entity.
		this.DependenciesInitialized = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean HasComponent(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetComponentImmediate(Unity.Entities.Entity entity, T component)
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetComponentDeferred(Unity.Entities.Entity entity, T component)
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetComponent(Unity.Entities.Entity entity, T& component)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetRequiredComponent(Unity.Entities.Entity entity, T& component)

		if ("{0}:{1} {2} Component: {3} doesn't exits on entity: {4} {5}" == 0)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		    System.Object[] local7 = new System.Object[6]
		    Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		    if (local7 != 0)

		        if (local7 == 0)
                    goto INSN_18194ED99
                endif
		    endif
            
		    local7[0] = local7
		      = .

		    if (GameManager_Shared == 0)
                goto INSN_18194EBC5
            endif

		    if (GameManager_Shared == 0)
                goto INSN_18194EDB9
            endif

		    INSN_18194EBC5:
		    local7[1] = GameManager_Shared
		    ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		    if (currentlyExecutingPefabGUID == 0)
                goto INSN_18194EC24
            endif

		    if (currentlyExecutingPefabGUID == 0)
                goto INSN_18194EDD9
            endif

		    INSN_18194EC24:
		    local7[2] = currentlyExecutingPefabGUID
		      = currentlyExecutingPefabGUID.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    if (typeFromHandle == 0)
                goto INSN_18194EC8D
            endif

		    if (typeFromHandle == 0)
                goto INSN_18194EDF9
            endif

		    INSN_18194EC8D:
		    local7[3] = typeFromHandle

		    System.String debugName = this.GetDebugName(entity) //(Entity entity)

		    if (debugName == 0)
                goto INSN_18194ECD4
            endif

		    if (debugName == 0)
                goto INSN_18194EE19
            endif

		    INSN_18194ECD4:
		    local7[4] = debugName

		    if (local15 == 0)
                goto INSN_18194ED26
            endif

		    if (local15 == 0)
                goto INSN_18194EE39
            endif

		    INSN_18194ED26:
		    local7[5] = local15

		    System.String string = System.String.Format("{0}:{1} {2} Component: {3} doesn't exits on entity: {4} {5}", local7) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local19 = 0
		    return local19
		endif
        
		return True

		INSN_18194ED99:

		INSN_18194EDB9:

		INSN_18194EDD9:

		INSN_18194EDF9:

		INSN_18194EE19:

		INSN_18194EE39:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetComponents(Unity.Entities.Entity entity, T1& component1, T2& component2)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	T GetSingleton()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetSingletonEntity(Unity.Entities.Entity& entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean HasBuff(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean HasBuff(Unity.Entities.Entity entity, ProjectM.PrefabGUID buffPrefabGuid)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.HasBuff(_EntityManager, entity, buffPrefabGuid) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetBuff(Unity.Entities.Entity entity, ProjectM.PrefabGUID entityGUID, Unity.Entities.Entity& buff)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetBuff(_EntityManager, entity, entityGUID, buff) //(EntityManager entityManager, Entity entity, PrefabGUID entityGUID, Entity& buff)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void Destroy(Unity.Entities.Entity entity)
		EntityCommandBufferSafe destroyCommandBuffer = this.DestroyCommandBuffer
		ulong local4 = 0

		ProjectM.Shared.DestroyUtility.Destroy(destroyCommandBuffer, entity, local4) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void DestroyImmediate(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		ulong local4 = 0

		ProjectM.Shared.DestroyUtility.Destroy(_EntityManager, entity, local4) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.String GetDebugName(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.String debugName = ProjectM.Scripting.GameManager_Shared.GetDebugName(_EntityManager, entity) //(EntityManager entityManager, Entity entity)
		return debugName



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity InstantiateEntityImmediate(Unity.Entities.Entity owner, ProjectM.PrefabGUID prefabGuid)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.PrefabLookupMap
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		System.Int32 local5 = prefabGuid.GuidHash

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityImmediate()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity InstantiateEntityImmediate(Unity.Entities.Entity owner, Unity.Entities.Entity prefab)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityImmediate(_EntityManager, owner, prefab) //(EntityManager entityManager, Entity creator, Entity prefab)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity InstantiateEntityDeferred(Unity.Entities.Entity owner, ProjectM.PrefabGUID prefabGuid)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.PrefabLookupMap
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityDeferred(_EntityManager, commandBuffer, prefabLookupMap, owner, prefabGuid) //(EntityManager entityManager, EntityCommandBufferSafe commandBuffer, NativeHashMap`2 prefabGuidMap, Entity owner, PrefabGUID prefabGuid)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity InstantiateEntityDeferred(Unity.Entities.Entity owner, Unity.Entities.Entity prefab)
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityDeferred(_EntityManager, commandBuffer, owner, prefab) //(EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Entity creator, Entity prefab)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity GetPrefabEntity(ProjectM.PrefabGUID prefabGuid)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.PrefabLookupMap

		Unity.Entities.Entity prefabEntity = ProjectM.Scripting.GameManager_Shared.GetPrefabEntity(prefabLookupMap, prefabGuid) //(NativeHashMap`2 prefabGuidMap, PrefabGUID prefabGuid)
		return prefabEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity GetOwnerOrSelf(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetOwner()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Unity.Entities.Entity GetOwner(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity owner = ProjectM.Scripting.GameManager_Shared.GetOwner(_EntityManager, entity) //(EntityManager entityManager, Entity entity)
		return owner



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean HasOwner(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.HasOwner(_EntityManager, entity) //(EntityManager entityManager, Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean TryGetOwner(Unity.Entities.Entity entity, Unity.Entities.Entity& result)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetOwner(_EntityManager, entity, result) //(EntityManager entityManager, Entity entity, Entity& result)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.EntityInput GetInput(Unity.Entities.Entity entity)
		  = entity.

		ProjectM.EntityInput input = ProjectM.Scripting.GameManager_Shared.GetInput()
		System.Single single = input.AimPosition.z
		this.DependenciesInitialized = constant2
		Unity.Mathematics.float3 aimDirection = input.AimDirection
		this. = single
		Unity.Mathematics.float3 aimPositionPlane = input.AimPositionPlane
		this. = aimDirection
		System.Int32 version = input.HoveredEntity.Version
		this. = aimPositionPlane
		ProjectM.InputState state = input.State
		this. = version
		ProjectM.InputFlag inputsDown = input.State.InputsDown
		this. = state
		this. = inputsDown
		ProjectM.InputFlag inputsUpInThisContext = input.State.InputsUpInThisContext
		entity. = inputsUpInThisContext
		System.Single single2 = input.AimPosition.z
		entity.Index = constant3
		Unity.Mathematics.float3 aimDirection2 = input.AimDirection
		entity. = single2
		Unity.Mathematics.float3 aimPositionPlane2 = input.AimPositionPlane
		entity. = aimDirection2
		System.Int32 version2 = input.HoveredEntity.Version
		entity. = aimPositionPlane2
		ProjectM.InputState state2 = input.State
		entity. = version2
		entity. = state2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Single GetBloodMoonBuffBonus()

		if (this.HasDayNightCycle != False)

		    System.Boolean isBloodMoonDay = .IsBloodMoonDay()

		    if (isBloodMoonDay != False)

		        ProjectM.TimeOfDay timeOfDay = .TimeOfDay

		        if (timeOfDay == 2)
		            System.Single bloodMoonBuffBonus = this.DayNightCycle.BloodMoonBuffBonus
		            return bloodMoonBuffBonus
		        endif
                
		        ulong local6 = 0
		        return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void InterruptCast(Unity.Entities.Entity character)

		this.SetComponentImmediate<ProjectM.AbilityBar_Shared>()

		if ( != 0)

		    this.SetComponentImmediate<ProjectM.AbilityBar_Shared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Single GetAbilityCooldown(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityType)
		System.Int32 local3 = abilityType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local6 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		            if (boolean3 != False)
		                ulong local11 = 0

		                System.Int32 length2 = this.Length

		                if (length2 > 0)

		                    T item2 = this.Item
		                      = .

		                    System.Boolean boolean4 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		                    if (boolean4 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean4 != False)
                                    goto INSN_182EE7462
                                endif
		                    endif
                            
		                    local11 += 1

		                    System.Int32 length3 = this.Length
		                endif
                        
		                local6 += 1

		                System.Int32 length4 = this.Length
		            endif
                    
		            ulong local18 = 0
		            return local18

		            INSN_182EE7462:

		            System.Boolean boolean5 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		            if (boolean5 != False)
                        goto INSN_182EE749A
                    endif

		            System.Single abilityGroupCooldown_Internal = this.GetAbilityGroupCooldown_Internal()

		            INSN_182EE749A:

		            System.Single currentCooldown = this.GetCurrentCooldown()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Single GetAbilityGroupCooldown(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityGroupType)
		System.Int32 local3 = abilityGroupType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local6 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_182EE7B4C
                    endif
		        endif
                
		        local6 += 1

		        System.Int32 length2 = this.Length
		    endif
            
		    ulong local13 = 0
		    return local13

		    INSN_182EE7B4C:
		    System.Int32 local15 = character.Index

		    System.Single abilityGroupCooldown_Internal = this.GetAbilityGroupCooldown_Internal()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Single GetAbilityGroupCooldown(Unity.Entities.Entity character, System.Int32 abilityGroupSlot)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(character, local3) //(Entity entity, DynamicBuffer`1& output)

		if (boolean != False)

		    System.Single abilityGroupCooldown_Internal = this.GetAbilityGroupCooldown_Internal(local3, abilityGroupSlot) //(DynamicBuffer`1 abilitySlots, Int32 abilityGroupIndex)
		    return abilityGroupCooldown_Internal
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Single GetAbilityGroupCooldown_Internal(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilitySlots, System.Int32 abilityGroupIndex)

		System.Int32 length = abilitySlots.Length

		if (abilityGroupIndex < length)

		    ProjectM.AbilityGroupSlotBuffer item = abilitySlots.Item

		    System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		    if (boolean != False)

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		        System.Boolean boolean3 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		        if (boolean3 != False)

		            T item2 = this.Item
		              = .

		            System.Boolean boolean4 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		            if (boolean4 != False)

		                System.Single currentCooldown = this.GetCurrentCooldown()
		            else
		                ulong local15 = 0
		            endif
                    
		            return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityCooldown(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityType, System.Single cooldown)
		System.Int32 local4 = abilityType.GuidHash
		ulong local5 = 0

		this.SetComponentImmediate<ProjectM.AbilityCooldownState>(character, local5) //(Entity entity, T component)

		if (local5 != 0)
		    ulong local6 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        this.SetComponentImmediate<ProjectM.AbilityCooldownState>(local5, local6) //(Entity entity, T component)

		        if (item != 0)

		            this.SetComponentImmediate<ProjectM.AbilityCooldownState>(local5, local6) //(Entity entity, T component)

		            if (item != 0)
		                ulong local9 = 0

		                System.Int32 length2 = this.Length

		                if (length2 > 0)

		                    T item2 = this.Item
		                      = .

		                    this.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		                    if (item2 != 0)

		                        [instruction error - managed method being called is null]

		                        if (item2 != 0)
                                    goto INSN_182EE9BB8
                                endif
		                    endif
                            
		                    local9 += 1

		                    System.Int32 length3 = this.Length
		                endif
                        
		                local6 += 1

		                System.Int32 length4 = .Length

		                INSN_182EE9BB8:

		                this.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		                if (length4 != 0)
                            goto INSN_182EE9BFA
                        endif

		                this.SetAbilityGroupCooldown_Internal()

		                INSN_182EE9BFA:

		                this.SetCooldown(cooldown, local6) //(Single cooldown, Double serverTime)

		                this.SetComponentImmediate<ProjectM.AbilityCooldownState>()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityGroupCooldown(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityGroupType, System.Single cooldown)
		System.Int32 local4 = abilityGroupType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local7 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_182EEA412
                    endif
		        endif
                
		        local7 += 1

		        System.Int32 length2 = this.Length

		        INSN_182EEA412:

		        this.SetAbilityGroupCooldown_Internal()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityGroupCooldown(Unity.Entities.Entity character, System.Int32 abilityGroupSlot, System.Single cooldown)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(character, local4) //(Entity entity, DynamicBuffer`1& output)

		if (boolean != False)

		    this.SetAbilityGroupCooldown_Internal(local4, abilityGroupSlot, cooldown) //(DynamicBuffer`1 abilitySlots, Int32 abilityGroupIndex, Single cooldown)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityGroupCooldown_Internal(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilitySlots, System.Int32 abilityGroupIndex, System.Single cooldown)
		ulong local5 = 0

		System.Int32 length = abilitySlots.Length

		if (abilityGroupIndex < length)

		    ProjectM.AbilityGroupSlotBuffer item = abilitySlots.Item
		    System.Int32 version = item.GroupSlotEntity._Entity.Version

		    this.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		    if (version != 0)

		        this.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		        this.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		        if (version != 0)

		            T item2 = this.Item
		              = .

		            this.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		            if (item2 != 0)

		                this.SetCooldown(cooldown, local5) //(Single cooldown, Double serverTime)

		                T item3 = this.Item
		                  = .

		                this.SetComponentImmediate<ProjectM.AbilityCooldownState>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Int32 GetAbilityCharges(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityType)
		System.Int32 local3 = abilityType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local6 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		            if (boolean3 != False)
		                ulong local11 = 0

		                System.Int32 length2 = this.Length

		                if (length2 > 0)

		                    T item2 = this.Item
		                      = .

		                    System.Boolean boolean4 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		                    if (boolean4 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean4 != False)
                                    goto INSN_182EE7200
                                endif
		                    endif
                            
		                    local11 += 1

		                    System.Int32 length3 = this.Length
		                endif
                        
		                local6 += 1

		                System.Int32 length4 = this.Length
		            endif
                    
		            ulong local18 = 0
		            return local18

		            INSN_182EE7200:

		            System.Int32 abilityGroupCharges_Internal = this.GetAbilityGroupCharges_Internal()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Int32 GetAbilityGroupCharges(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityGroupType)
		System.Int32 local3 = abilityGroupType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local6 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_182EE773B
                    endif
		        endif
                
		        local6 += 1

		        System.Int32 length2 = this.Length
		    endif
            
		    ulong local13 = 0
		    return local13

		    INSN_182EE773B:
		    System.Int32 local15 = character.Index

		    System.Int32 abilityGroupCharges_Internal = this.GetAbilityGroupCharges_Internal()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Int32 GetAbilityGroupCharges(Unity.Entities.Entity character, System.Int32 abilityGroupSlot)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(character, local3) //(Entity entity, DynamicBuffer`1& output)

		if (boolean != False)

		    System.Int32 abilityGroupCharges_Internal = this.GetAbilityGroupCharges_Internal(local3, abilityGroupSlot) //(DynamicBuffer`1 abilitySlots, Int32 abilityGroupIndex)
		    return abilityGroupCharges_Internal
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Int32 GetAbilityGroupCharges_Internal(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilitySlots, System.Int32 abilityGroupIndex)
		ulong local3 = 0

		System.Int32 length = abilitySlots.Length

		if (abilityGroupIndex < length)

		    T item = .Item
		      = .

		    System.Boolean boolean = this.TryGetComponent<ProjectM.AbilityGroupSlot>()

		    if (boolean != False)

		        System.Boolean boolean2 = this.TryGetComponent<ProjectM.AbilityChargesState>(local3, local3) //(Entity entity, T& component)

		        if (boolean2 != False)
		        else
		            ulong local9 = 0
		        endif
                
		        return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityCharges(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityType, System.Int32 charges)
		System.Int32 local4 = abilityType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local7 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		            if (boolean3 != False)
		                ulong local12 = 0

		                System.Int32 length2 = this.Length

		                if (length2 > 0)

		                    T item2 = this.Item
		                      = .

		                    System.Boolean boolean4 = this.TryGetBuffer<ProjectM.AbilityStateBuffer>()

		                    if (boolean4 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean4 != False)
                                    goto INSN_182EE9934
                                endif
		                    endif
                            
		                    local12 += 1

		                    System.Int32 length3 = this.Length
		                endif
                        
		                local7 += 1

		                System.Int32 length4 = this.Length

		                INSN_182EE9934:

		                this.SetAbilityGroupCharges_Internal()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityGroupCharges(Unity.Entities.Entity character, ProjectM.PrefabGUID abilityGroupType, System.Int32 charges)
		System.Int32 local4 = abilityGroupType.GuidHash

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)
		    ulong local7 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		          = .

		        System.Boolean boolean2 = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_182EE9FA2
                    endif
		        endif
                
		        local7 += 1

		        System.Int32 length2 = this.Length

		        INSN_182EE9FA2:

		        this.SetAbilityGroupCharges_Internal()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityGroupCharges(Unity.Entities.Entity character, System.Int32 abilityGroupSlot, System.Int32 charges)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(character, local4) //(Entity entity, DynamicBuffer`1& output)

		if (boolean != False)

		    this.SetAbilityGroupCharges_Internal(local4, abilityGroupSlot, charges) //(DynamicBuffer`1 abilitySlots, Int32 abilityGroupIndex, Int32 charges)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void SetAbilityGroupCharges_Internal(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilitySlots, System.Int32 abilityGroupIndex, System.Int32 charges)
		ulong local4 = 0

		System.Int32 length = abilitySlots.Length

		if (abilityGroupIndex < length)

		    T item = .Item
		      = .

		    this.SetComponentImmediate<ProjectM.AbilityChargesState>()

		    if (item != 0)

		        this.SetComponentImmediate<ProjectM.AbilityChargesState>(local4, local4) //(Entity entity, T component)

		        if (item != 0)

		            this.SetComponentImmediate<ProjectM.AbilityChargesState>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void ForceCastAbilityGroup(Unity.Entities.Entity character, System.Int32 abilityGroupSlot)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(character, local3) //(Entity entity, DynamicBuffer`1& output)

		if (boolean != False)

		    System.Int32 length = .Length

		    if (abilityGroupSlot < length)

		        T item = .Item
		          = .

		        ProjectM.AbilityGroupSlot component = .GetComponent<ProjectM.AbilityGroupSlot>()
		        ProjectM.PrefabGUID _Value = component.GroupGuid._Value

		        [instruction error - managed method being called is null]
		        ProjectM.NetworkedEntity local13 = component.AbilityBar

		        this.ForceCastAbilityGroup()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void ForceCastAbilityGroup(Unity.Entities.Entity character, ProjectM.PrefabGUID forceCastAbility)
		System.Int32 local3 = forceCastAbility.GuidHash

		this.SetComponentImmediate<ProjectM.AbilityBar_Shared>()

		if ( != 0)

		    this.SetComponentImmediate<ProjectM.AbilityBar_Shared>()
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager

		    System.Boolean boolean = ProjectM.AbilityUtilitiesServer.TryGetAbilityGroupState()

		    if (boolean == False)
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.PrefabLookupMap
		        Unity.Entities.EntityManager _EntityManager2 = this._EntityManager

		        System.Boolean boolean2 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	ProjectM.ModificationId ModifyAbilityGroupOnSlot(Unity.Entities.Entity self, Unity.Entities.Entity character, System.Int32 abilitySlot, ProjectM.PrefabGUID newAbilityGroup, System.Int32 priority)
		ulong local6 = 0

		this.SetComponentImmediate<ProjectM.AbilityGroupSlot>(character, local6) //(Entity entity, T component)

		if (local6 != 0)

		    System.Int32 length = .Length

		    if (abilitySlot < length)

		        T item = .Item
		          = .

		        this.SetComponentImmediate<ProjectM.AbilityGroupSlot>(character, local6) //(Entity entity, T component)

		        if (item != 0)

		            ProjectM.PrefabGUID prefabGUID = .ApplyModification<ProjectM.PrefabGUID, ProjectM.ModifiablePrefabGUID>()
		              = prefabGUID.

		            this.SetComponentImmediate<ProjectM.AbilityGroupSlot>(character, local6) //(Entity entity, T component)
		            ulong local14 = 0

		            this.AddComponentData<ProjectM.AbilityGroupSlot/DirtyTag>(character, local14) //(Entity entity, T componentData)
		        else
		            ulong local15 = 0

		            [instruction error - managed method being called is null]
		        endif
                
		        return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void RemoveAbilityGroupModificationOnSlot(Unity.Entities.Entity character, System.Int32 abilitySlot, ProjectM.ModificationId modificationId)
		System.Int32 local4 = modificationId.Id
		ulong local5 = 0

		this.SetComponentImmediate<ProjectM.AbilityGroupSlot>()

		if (local5 != 0)

		    System.Int32 length = this.Length

		    if (abilitySlot < length)

		        T item = this.Item
		          = .

		        this.SetComponentImmediate<ProjectM.AbilityGroupSlot>()

		        if (item != 0)

		            System.Boolean boolean = this.RemoveModification<ProjectM.ModifiablePrefabGUID>()

		            this.SetComponentImmediate<ProjectM.AbilityGroupSlot>()
		            ulong local10 = 0

		            this.AddComponentData<ProjectM.AbilityGroupSlot/DirtyTag>(character, local10) //(Entity entity, T componentData)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean IsAllies(ProjectM.Team team, ProjectM.Team targetTeam)
		  = targetTeam.
		  = team.

		System.Boolean isAllies = .IsAllies()
		return isAllies



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean IsEnemies(ProjectM.Team team, ProjectM.Team targetTeam)
		  = targetTeam.
		  = team.

		System.Boolean isEnemies = .IsEnemies()
		return isEnemies



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	Modifiable ApplyModification(Modifiable modifiable, ProjectM.ModificationId& modificationId, Unity.Entities.Entity applier, Unity.Entities.Entity target, ProjectM.ModificationType modType, ValueType modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = .ApplyModification()
		modificationId.Id = modificationId
		return modifiable



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean ModifyModification(Modifiable& modifiable, ProjectM.ModificationId modificationId, Unity.Entities.Entity target, ValueType modValue)
		System.Int32 local5 = modificationId.Id

		System.Boolean boolean = modifiable.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean RemoveModification(Modifiable& modifiable, Unity.Entities.Entity target, ProjectM.ModificationId modificationId)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = modifiable.RemoveModification(_EntityManager, target, modificationId) //(EntityManager entityManager, Entity entity, ModificationId id)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateScrollingCombatText(System.Single value, ProjectM.PrefabGUID sctType, Unity.Mathematics.float3 position, Unity.Entities.Entity target, Unity.Entities.Entity source, ProjectM.PrefabGUID sourceItemType)
		ulong local7 = 0
		System.Single single = position.z
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateScrollingCombatText(ProjectM.AssetGuid text, ProjectM.PrefabGUID sctType, Unity.Mathematics.float3 position, Unity.Entities.Entity target, Unity.Mathematics.float3 color, System.Single value)
		ulong local7 = 0
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		System.Single single = position.z
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void CreateScrollingCombatText(ProjectM.AssetGuid text, Unity.Mathematics.float3 position, Unity.Entities.Entity target, Unity.Mathematics.float3 color, System.Single value)
		ulong local6 = 0
		System.Single single = position.z
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Boolean CheckCondition(ProjectM.Scripting.SelfServer self, Unity.Entities.Entity owner, Unity.Entities.Entity entity, System.Int32 conditionId)
		ulong local5 = 0

		System.Boolean boolean = this.TryGetBuffer<ProjectM.GameplayConditionGroup>()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetBuffer<ProjectM.GameplayCondition>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .CheckConditionGroup()
		    else
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerGameManager
	System.Void AppendToBufferDeferred(Unity.Entities.Entity entity, T element)

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		  = .
		  = .
		  = .

		[instruction error - managed method being called is null]
		return


