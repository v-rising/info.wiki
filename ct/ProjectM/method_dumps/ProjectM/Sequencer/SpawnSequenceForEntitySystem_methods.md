Type: SpawnSequenceForEntitySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntitySystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntitySystem
	System.Void OnUpdate()
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0
		ulong local7 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntitySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntitySystem
	System.Void <OnUpdate>b__2_0(Unity.Entities.Entity entity, ProjectM.Sequencer.SpawnSequenceForEntity& spawnSequence, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local6 = 0

		System.Boolean boolean = .TryGetSyncedEntity(local6) //(Entity& entity)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
		          = translation.
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (isEmpty != False)
                    goto INSN_181E31A2C
                endif
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (isEmpty == False)

		            if (spawnSequence.PlayOnSelf != local6)
		            endif
                    
		        endif
                
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		        [instruction error - managed method being called is null]

		        Unity.Entities.Entity item = spawnSequence.Item

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        spawnSequence.SequenceInstance = sequenceState

		        if (_PrefabCollectionSystem == 0)
                    goto INSN_181E319F4
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement> buffer = .GetBuffer<Stunlock.Sequencer.DefaultBlackboardValueElement>()

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.

		        ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Single>()

		        INSN_181E319F4:
		    endif
            
		endif
        
		return

		INSN_181E31A2C:

		if (spawnSequence.HandledPotentialError != local6)
            goto INSN_181E319F4
        endif

		System.Boolean boolean3 = base.HasComponent<ProjectM.PrefabGUID>(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181E31A5F
        endif

		ProjectM.PrefabGUID component = base.GetComponent<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local38 = component.GuidHash

		INSN_181E31A5F:

		System.Boolean boolean4 = base.HasComponent<ProjectM.PrefabGUID>(local6) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181E31A92
        endif

		ProjectM.PrefabGUID component2 = base.GetComponent<ProjectM.PrefabGUID>(local6) //(Entity entity)
		System.Int32 local41 = component2.GuidHash

		INSN_181E31A92:

		System.Boolean boolean5 = base.HasComponent<ProjectM.PrefabGUID>(local6) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181E31AC4
        endif

		ProjectM.PrefabGUID component3 = base.GetComponent<ProjectM.PrefabGUID>(local6) //(Entity entity)
		System.Int32 local44 = component3.GuidHash

		INSN_181E31AC4:
		System.Object[] local45 = new System.Object[5]
		local45[0] = local45
		local45[1] = local45
		local45[2] = local6
		local45[3] = local6
		local45[4] = local46

		System.String string = System.String.Format("Invalid spawn sequence (PrefabGuid is zero)! Target prefab: {0}, secondary target prefab: {1}, spawnSequenceTargetEntity: {2} entity: {3} entityPrefabGuidHash: {4}", local45) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		spawnSequence.HandledPotentialError = True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntitySystem
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.SpawnSequenceForEntitySystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant5

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SpawnSequenceForEntitySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.SpawnSequenceForEntity>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


