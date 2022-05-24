Type: ParticleLifetimeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Collections.Generic.List`1<UnityEngine.GameObject> get_WarmupPrefabs()
		System.Collections.Generic.List`1<UnityEngine.GameObject> _WarmupPrefabs = this._WarmupPrefabs
		return _WarmupPrefabs



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Void OnCreate()
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("Particles") //(String name)

		UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)

		UnityEngine.Transform transform = gameObject.transform
		this._ParticleParent = transform
		UnityEngine.Transform _ParticleParent = this._ParticleParent
		ProjectM.Sequencer.ParticlePool particlePool = new ProjectM.Sequencer.ParticlePool()

		particlePool..ctor()
		particlePool.Parent = _ParticleParent
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>>()

		dictionary..ctor()
		particlePool._PrefabToInstanceQueue = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject>()

		dictionary2..ctor()
		particlePool._InstanceIdToGameObject = dictionary2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary3..ctor()
		particlePool._InstanceToPrefab = dictionary3
		UnityEngine.MaterialPropertyBlock materialPropertyBlock = new UnityEngine.MaterialPropertyBlock()

		materialPropertyBlock..ctor()
		particlePool._HideOutsideVisionBlock = materialPropertyBlock
		UnityEngine.MaterialPropertyBlock _HideOutsideVisionBlock = particlePool._HideOutsideVisionBlock
		System.Int32 outsideVision = ProjectM.Sequencer.ParticlePool.OutsideVision
		System.Int32 1 = 1

		_HideOutsideVisionBlock.SetInt(outsideVision, 1) //(Int32 nameID, Int32 value)
		this._ParticlePool = particlePool
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor()
		this._WarmupPrefabs = list
		System.Collections.Generic.List`1<ProjectM.Presentation.Trails.TrailEmitter> list2 = new System.Collections.Generic.List`1<ProjectM.Presentation.Trails.TrailEmitter>()

		list2..ctor()
		this._TrailEmitters = list2

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()
		this._ClientBootstrapSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Void OnDestroy()
		UnityEngine.Transform _ParticleParent = this._ParticleParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ParticleParent, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform _ParticleParent2 = this._ParticleParent

		    UnityEngine.GameObject gameObject = _ParticleParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Void OnUpdate()
		ulong local4 = 0
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.
		endif
        
		ProjectM.ClientBootstrapSystem _ClientBootstrapSystem = this._ClientBootstrapSystem
		VFXReplacementSettings VFXReplacementSettings = _ClientBootstrapSystem.<VFXReplacementSettings>k__BackingField
		ulong local20 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Boolean bloodEffectsEnabled = graphicSettings.BloodEffectsEnabled
		System.Int32 lastImportedAssetsCounter = this.LastImportedAssetsCounter
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		if (lastImportedAssetsCounter == _PrefabCollectionSystem.ImportedAssetCounter)
            goto INSN_182AC5DCE
        endif
		ProjectM.Sequencer.ParticlePool _ParticlePool = this._ParticlePool

		_ParticlePool.Clear()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		System.Int32 importedAssetCounter = _PrefabCollectionSystem2.ImportedAssetCounter
		this.LastImportedAssetsCounter = importedAssetCounter

		INSN_182AC5DCE:
		ulong local30 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local33 = 0

		.ScheduleTimeInitialize(this, local11) //(ParticleLifetimeSystem componentSystem, <>c__DisplayClass15_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CheckIfShouldSpawn_entityQuery = this.<>CheckIfShouldSpawn_entityQuery
		ulong local37 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182AC5E8E
        endif
		 += 8

		INSN_182AC5E8E:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CheckIfShouldSpawn_profilerMarker = this.<>CheckIfShouldSpawn_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn>(local33, <>CheckIfShouldSpawn_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local43 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local33) //(IntPtr markerPtr)

		if (constant65 != 0)
            goto INSN_182AC6914
        endif

		if (local43 == 0)
            goto INSN_182AC5F34
        endif
		System.UInt32 local46 = local43 - 1

		INSN_182AC5F34:

		.WriteToDisplayClass(local11) //(<>c__DisplayClass15_0& displayClass)

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Sequencer.ParticleLifetimeSystem/ParticleToSpawn>(local30) //(NativeList`1 list)
		ulong local48 = 0
		ulong local49 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182AC6425
        endif

		T item = .Item
		  = .

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.Sequencer.InstantiateParticleSystem componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Sequencer.InstantiateParticleSystem>()
		UnityEngine.GameObject prefab = componentData2.Prefab
		ulong local57 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(VFXReplacementSettings, local57) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182AC60E4
        endif

		if (bloodEffectsEnabled != False)
            goto INSN_182AC60E4
        endif
		ulong local59 = 0
		System.Int32 32 = 32
		System.Collections.Generic.List`1<VFXReplacementSettings/VFXReplacement> bloodEffectReplacements = VFXReplacementSettings.BloodEffectReplacements
		System.Int32 _size = bloodEffectReplacements._size

		if (local59 >= _size)
            goto INSN_182AC60D7
        endif
		ulong local62 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(local30, prefab) //(Object x, Object y)

		if (boolean3 == False)
		    local59 += 1
		     += 16
		endwhile
        
		goto INSN_182AC6937
        

		INSN_182AC60D7:

		INSN_182AC60E4:

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		if (boolean4 != False)
            goto INSN_182AC63F1
        endif

		if (local48 == 0)
            goto INSN_182AC613C
        endif

		System.Boolean boolean5 = .HasInstanceReady()

		if (boolean5 == False)
            goto INSN_182AC63F1
        endif

		INSN_182AC613C:

		UnityEngine.GameObject instance = .GetInstance()
		System.Int64 local76 = 1

		ProjectM.ParticleSettings component = instance.GetComponent<ProjectM.ParticleSettings>()
		ulong local78 = 0
		ProjectM.ParticleSettings/DecalSetting[] decalProjectors = component.DecalProjectors
		System.Int32 length2 = decalProjectors.Length

		if (local78 < length2)
		    ProjectM.ParticleSettings/DecalSetting decalSetting = decalProjectors[local78]
		      = decalSetting.
		    decalProjectors[1] = decalSetting
		    local78 += 1
		endwhile
        
		goto INSN_182AC6971
        

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.VisualEffectParameterElement> buffer = .GetBuffer<ProjectM.Sequencer.VisualEffectParameterElement>()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_182AC62D7
        endif

		System.Boolean boolean6 = instance.TryGetComponent<HybridVisualEffects>(local4) //(T& component)

		if (boolean6 != False)
            goto INSN_182AC62B0
        endif

		HybridVisualEffects hybridVisualEffects = instance.AddComponent<HybridVisualEffects>()

		UnityEngine.VFX.VisualEffect[] componentsInChildren = instance.GetComponentsInChildren<UnityEngine.VFX.VisualEffect>()
		hybridVisualEffects.VisualEffects = componentsInChildren

		INSN_182AC62B0:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		.AddComponentObject()

		INSN_182AC62D7:

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.LineRendererPositionElement> buffer2 = .GetBuffer<ProjectM.Sequencer.LineRendererPositionElement>()

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_182AC63AC
        endif

		System.Boolean boolean7 = instance.TryGetComponent<HybridLineRenderers>(local4) //(T& component)

		if (boolean7 != False)
            goto INSN_182AC6385
        endif

		HybridLineRenderers hybridLineRenderers = instance.AddComponent<HybridLineRenderers>()

		HybridLineRendererComponent[] componentsInChildren2 = instance.GetComponentsInChildren<HybridLineRendererComponent>()
		hybridLineRenderers.LineRenderers = componentsInChildren2

		INSN_182AC6385:

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		.AddComponentObject()

		INSN_182AC63AC:

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		.AddComponentObject()

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		System.Boolean boolean8 = .RemoveComponent<ProjectM.Sequencer.InstantiateParticleSystem>()

		INSN_182AC63F1:
		local49 += 1

		System.Int32 length5 = .Length

		if (local49 >= length5)
            goto INSN_182AC6425
        endif

		INSN_182AC6425:
		System.Int64 local111 = 32

		.Dispose()

		if (local76 != 0)
            goto INSN_182AC6597
        endif
		ulong local112 = 0
		ulong local113 = 0
		ulong local114 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<UnityEngine.TrailRenderer> _TrailRenderers = ProjectM.Sequencer.ParticlePool._TrailRenderers

		System.Int32 instanceID = .GetInstanceID()
		  = bloodEffectsEnabled.

		System.Boolean boolean9 = .TryGetValue()

		if (boolean9 != False)

		    if ( > 0)
		        local112 += 1
		        local111 += 8
		        local113 = local112
		    endwhile
            
		    goto INSN_182AC6597
            

		    UnityEngine.GameObject gameObject = bloodEffectsEnabled.InstantiatePrefab()

		    bloodEffectsEnabled.ReturnInstance(gameObject) //(GameObject instance)

		    INSN_182AC6597:

		    bloodEffectsEnabled.Clear()

		    Unity.Core.TimeData time = .Time
		    System.Single deltaTime = time.DeltaTime
		    ulong local127 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState>()
		    local46 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local49 != 0)
                goto INSN_182AC6995
            endif

		    if (local46 == 0)
                goto INSN_182AC66DE
            endif
		    System.UInt32 local138 = local46 - 1
		    local46 = local138
		    if ( == 0x5F8) local46 = local138

		    INSN_182AC66DE:

		    .WriteToDisplayClass(local11) //(<>c__DisplayClass15_0& displayClass)

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    [instruction error - managed method being called is null]
		    ulong local145 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement>(local145, <>CheckIfShouldSpawn_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local46 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local145) //(IntPtr markerPtr)

		    if (local49 != 0)
                goto INSN_182AC69B8
            endif

		    if (local46 == 0)
                goto INSN_182AC681F
            endif
		    System.UInt32 local152 = local46 - 1
		    local46 = local152
		    if ( == 0x69C) local46 = local152

		    INSN_182AC681F:

		    [instruction error - managed method being called is null]
		    ulong local154 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement>(local154, <>CheckIfShouldSpawn_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local154) //(IntPtr markerPtr)

		    if (local49 != 0)
                goto INSN_182AC69C3
            endif
		    return

		    INSN_182AC6914:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Void DestroyParticle(Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Entities.Entity entity, UnityEngine.GameObject gameObject)
		ProjectM.Sequencer.ParticlePool _ParticlePool = this._ParticlePool

		_ParticlePool.ReturnInstance(gameObject) //(GameObject instance)

		commandBuffer.DestroyEntity(entity) //(Entity e)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.InstantiateParticleSystem>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CheckIfShouldSpawn_entityQuery = constant40
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant50 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CheckIfShouldSpawn", {'constant50' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CheckIfShouldSpawn_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.ParticleLifetimeSystem.<>GetEntityQuery_ForUpdateParticleState_From()
		this.<>UpdateParticleState_entityQuery = constant52
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local25 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local25, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		System.Int32 constant58 = 1
		ulong local26 = 0
		ulong local27 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateParticleState", {'constant58' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateParticleState_profilerMarker = intPtr2
		System.Int64 local29 = 1
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local30[0] = entityQueryDesc2
		System.Int64 local33 = 2
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<HybridVisualEffects>()
		local34[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.VisualEffectParameterElement>()
		local34[1] = componentType4
		entityQueryDesc2.All = local34

		[instruction error - managed method being called is null]
		this.<>UpdateVisualEffectParameterElement_entityQuery = constant77
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local40 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local40, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local41 = 0
		ulong local42 = 0
		System.Int32 constant83 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateVisualEffectParameterElement", {'constant83' (constant value of type System.UInt16)}, local41, local42) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateVisualEffectParameterElement_profilerMarker = intPtr3
		System.Int64 local44 = 1
		Unity.Entities.EntityQueryDesc[] local45 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local45[0] = entityQueryDesc3
		System.Int64 local48 = 2
		Unity.Entities.ComponentType[] local49 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<HybridLineRenderers>()
		local49[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.LineRendererPositionElement>()
		local49[1] = componentType6
		entityQueryDesc3.All = local49

		[instruction error - managed method being called is null]
		this.<>UpdateLineRendererPositionElement_entityQuery = constant102
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local55 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local55, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local56 = 0
		ulong local57 = 0
		System.Int32 constant108 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateLineRendererPositionElement", {'constant108' (constant value of type System.UInt16)}, local56, local57) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateLineRendererPositionElement_profilerMarker = intPtr4
		System.Int64 local59 = 1
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local60[0] = componentType7

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_38 = constant116
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCheckIfShouldSpawn_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.InstantiateParticleSystem>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateParticleState_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ParticleSettings>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.SequencerParticle>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.NonUniformScale>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateVisualEffectParameterElement_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<HybridVisualEffects>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.VisualEffectParameterElement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateLineRendererPositionElement_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<HybridLineRenderers>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sequencer.LineRendererPositionElement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem
	static System.Void Initialize$<>c__DisplayClass_CheckIfShouldSpawn_RunWithoutJobSystem_00002273$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


