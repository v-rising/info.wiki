Type: ClientGameManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	ProjectM.ModificationIDs get_ModificationIDs()
		this.DependenciesInitialized = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity get_SCTPrefab()
		Unity.Entities.Entity SCTPrefab = this.<SCTPrefab>k__BackingField
		return SCTPrefab



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void set_SCTPrefab(Unity.Entities.Entity value)
		this.<SCTPrefab>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetEntityManager(Unity.Entities.EntityManager entityManager)
		this._EntityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetTeamChecker(ProjectM.TeamCheckerMain teamChecker)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamChecker._TeamsChecked
		this._TeamChecker = constant1
		this._TeamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetConditionChecker(ProjectM.GameplayConditionChecker conditionChecker)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetupModifications(ProjectM.ModificationIDs modificationIds, Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationSourceMappings)
		this._ModificationIDs = constant1
		this.ModificationSourceMappings = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetPrefabLookupMap(ProjectM.PrefabCollectionSystem prefabCollectionSystem)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap
		this._PrefabLookupMap = _PrefabGuidToEntityMap

		Unity.Entities.Entity scrollingCombatTextEventPrefab = prefabCollectionSystem.ScrollingCombatTextEventPrefab
		this.<SCTPrefab>k__BackingField = scrollingCombatTextEventPrefab
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity SpawnEntity(ProjectM.PrefabGUID prefabGuid)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
            goto INSN_182D22243
        endif

		Unity.Entities.Entity entity = .Instantiate()
		return entity

		INSN_182D22243:

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Entity prefab was not found! Hash: ", string) //(String str0, String str1)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local11 = 0

		[instruction error - managed method being called is null]
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	ProjectM.SequenceState PlaySequenceOneShot(Unity.Entities.Entity target, ProjectM.SequenceGUID sequenceGuid, Unity.Mathematics.float3 position)
		System.Int32 local4 = sequenceGuid.GuidHash
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		System.Single single = position.z

		ProjectM.SequenceState sequenceState = this.PlaySequenceOneShot()
		return sequenceState



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	ProjectM.SequenceState PlaySequenceOneShot(Unity.Entities.Entity target, ProjectM.SequenceGUID sequenceGuid, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation)
		ulong local5 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = this._EntityManager
		    System.Single single = position.z

		    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    return sequenceState
		endif
        

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Sequence prefab was not found! Hash: ", string) //(String str0, String str1)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local18 = 0

		[instruction error - managed method being called is null]
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void PlaySequence(Unity.Entities.Entity target, ProjectM.SequenceState& sequenceState, ProjectM.SequenceGUID sequenceGuid, Unity.Entities.Entity source)
		System.Int32 local5 = sequenceGuid.GuidHash
		  = .
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		this.PlaySequence()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void PlaySequence(Unity.Entities.Entity target, ProjectM.SequenceState& sequenceState, ProjectM.SequenceGUID sequenceGuid, Unity.Mathematics.float3 position, Unity.Entities.Entity source)
		System.Int32 local6 = sequenceGuid.GuidHash
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		this.PlaySequence()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void PlaySequence(Unity.Entities.Entity target, ProjectM.SequenceState& sequenceState, ProjectM.SequenceGUID sequenceGuid, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, Unity.Entities.Entity source)
		ulong local8 = 0

		System.Boolean boolean = .HasComponent<Stunlock.Sequencer.SequenceInstance>()

		if (boolean != False)

		    Stunlock.Sequencer.SequenceInstance componentData = .GetComponentData<Stunlock.Sequencer.SequenceInstance>()

		    .SetComponentData<Stunlock.Sequencer.SequenceInstance>()
		else

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)
                goto INSN_182D21F98
            endif

		    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    ulong local14 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (sequenceState != 0)

		        System.Boolean boolean3 = .HasComponent<ProjectM.DestroySequenceWhenSelfIsDestroyed>(local8) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.DestroySequenceWhenSelfIsDestroyed> buffer = .GetBuffer<ProjectM.DestroySequenceWhenSelfIsDestroyed>()
		        else

		            Unity.Entities.DynamicBuffer`1<ProjectM.DestroySequenceWhenSelfIsDestroyed> dynamicBuffer = .AddBuffer<ProjectM.DestroySequenceWhenSelfIsDestroyed>()
		        endif
                

		        System.Int32 int32 = .Add(sequenceState) //(T elem)
		    endif
            

		    .SetComponentData<Unity.Transforms.Translation>()

		    .SetComponentData<Unity.Transforms.Rotation>()
		    sequenceState.Id = sequenceState

		    INSN_182D21F98:

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("Sequence prefab was not found! Hash: ", string) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    ulong local25 = 0

		    [instruction error - managed method being called is null]
		    sequenceState.Id = string2
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void PlayImpactSequence(ProjectM.PrefabGUID impactMappingGuid, Unity.Entities.Entity target, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, ProjectM.SequenceGUID impactSequenceGuid, System.Boolean skipMaterialSequence)
		. = 0
		System.Single single = position.z
		System.Int32 local8 = impactMappingGuid.GuidHash
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabLookupMap = this._PrefabLookupMap
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		ProjectM.SequenceUtility.PlayImpactSequence()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.EntityManager GetEntityManager()
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		return _EntityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	ProjectM.TeamCheckerMain GetTeamChecker()
		this.DependenciesInitialized = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean Exists(Unity.Entities.Entity entity)

		System.Boolean boolean = .Exists(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.DynamicBuffer`1<T> GetBuffer(Unity.Entities.Entity entity)
		  = entity.
		this.DependenciesInitialized = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	T GetComponent(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean HasComponent(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetComponentImmediate(Unity.Entities.Entity entity, T component)
		  = .
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void SetComponentDeferred(Unity.Entities.Entity entity, T component)
		  = .
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean TryGetComponent(Unity.Entities.Entity entity, T& component)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean TryGetComponents(Unity.Entities.Entity entity, T1& component1, T2& component2)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity GetSingletonEntity()
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity GetLocalCharacter()

		Unity.Entities.Entity singletonEntity = this.GetSingletonEntity<ProjectM.Network.LocalCharacter>()
		return singletonEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void AddComponentData(Unity.Entities.Entity entity, T componentData)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean TryGetBuffer(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<T>& output)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.ComponentModel.IContainer container = _EntityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean HasBuff(Unity.Entities.Entity entity, ProjectM.PrefabGUID buffPrefabGuid)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.HasBuff(_EntityManager, entity, buffPrefabGuid) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean TryGetBuff(Unity.Entities.Entity entity, ProjectM.PrefabGUID entityGUID, Unity.Entities.Entity& buff)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetBuff(_EntityManager, entity, entityGUID, buff) //(EntityManager entityManager, Entity entity, PrefabGUID entityGUID, Entity& buff)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Void Destroy(Unity.Entities.Entity entity)
		EntityCommandBufferSafe destroyCommandBuffer = this.DestroyCommandBuffer
		ulong local4 = 0

		ProjectM.Shared.DestroyUtility.Destroy(destroyCommandBuffer, entity, local4) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.String GetDebugName(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.String debugName = ProjectM.Scripting.GameManager_Shared.GetDebugName(_EntityManager, entity) //(EntityManager entityManager, Entity entity)
		return debugName



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity InstantiateEntityImmediate(Unity.Entities.Entity owner, ProjectM.PrefabGUID prefabGuid)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabLookupMap = this._PrefabLookupMap
		Unity.Entities.EntityManager _EntityManager = this._EntityManager
		System.Int32 local5 = prefabGuid.GuidHash

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityImmediate()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity InstantiateEntityImmediate(Unity.Entities.Entity owner, Unity.Entities.Entity prefab)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityImmediate(_EntityManager, owner, prefab) //(EntityManager entityManager, Entity creator, Entity prefab)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity InstantiateEntityDeferred(Unity.Entities.Entity owner, ProjectM.PrefabGUID prefabGuid)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabLookupMap = this._PrefabLookupMap
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityDeferred(_EntityManager, commandBuffer, _PrefabLookupMap, owner, prefabGuid) //(EntityManager entityManager, EntityCommandBufferSafe commandBuffer, NativeHashMap`2 prefabGuidMap, Entity owner, PrefabGUID prefabGuid)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity InstantiateEntityDeferred(Unity.Entities.Entity owner, Unity.Entities.Entity prefab)
		EntityCommandBufferSafe commandBuffer = this.CommandBuffer
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityDeferred(_EntityManager, commandBuffer, owner, prefab) //(EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Entity creator, Entity prefab)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity GetPrefabEntity(ProjectM.PrefabGUID prefabGuid)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabLookupMap = this._PrefabLookupMap

		Unity.Entities.Entity prefabEntity = ProjectM.Scripting.GameManager_Shared.GetPrefabEntity(_PrefabLookupMap, prefabGuid) //(NativeHashMap`2 prefabGuidMap, PrefabGUID prefabGuid)
		return prefabEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Unity.Entities.Entity GetOwner(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		Unity.Entities.Entity owner = ProjectM.Scripting.GameManager_Shared.GetOwner(_EntityManager, entity) //(EntityManager entityManager, Entity entity)
		return owner



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean HasOwner(Unity.Entities.Entity entity)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.HasOwner(_EntityManager, entity) //(EntityManager entityManager, Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean TryGetOwner(Unity.Entities.Entity entity, Unity.Entities.Entity& result)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = ProjectM.Scripting.GameManager_Shared.TryGetOwner(_EntityManager, entity, result) //(EntityManager entityManager, Entity entity, Entity& result)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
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

	Declaring Type: ProjectM.Scripting.ClientGameManager
	Modifiable ApplyModification(Modifiable modifiable, ProjectM.ModificationId& modificationId, Unity.Entities.Entity applier, Unity.Entities.Entity target, ProjectM.ModificationType modType, ValueType modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = .ApplyModification()
		modificationId.Id = modificationId
		return modifiable



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ClientGameManager
	System.Boolean RemoveModification(Modifiable& modifiable, Unity.Entities.Entity target, ProjectM.ModificationId modificationId)
		Unity.Entities.EntityManager _EntityManager = this._EntityManager

		System.Boolean boolean = modifiable.RemoveModification(_EntityManager, target, modificationId) //(EntityManager entityManager, Entity entity, ModificationId id)
		return boolean


