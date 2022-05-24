Type: ProxyPrefabSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void OnCreate()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying
		System.Boolean local3 = isPlaying == False
		this._IsEditingScene = local3
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.Exclude<ProjectM.Presentation.ProxyPrefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.InstantiatedProxyPrefab>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._RemoveModelQuery = constant22
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.ProxyPrefab>()
		local8[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.InstantiatedProxyPrefab>()
		local8[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local8[2] = componentType5

		[instruction error - managed method being called is null]
		this._RemoveDisabledModelQuery = constant33
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.InstantiatedProxyPrefab>()
		local13[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local13[1] = componentType7

		[instruction error - managed method being called is null]
		this._UpdateTransformQuery = constant41

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()

		.SetChangedVersionFilter(componentType8) //(ComponentType componentType)
		UnityEngine.Transform _Parent = this._Parent
		ulong local21 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Parent, local21) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		    gameObject..ctor("ProxyPrefabs") //(String name)

		    UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)

		    UnityEngine.Transform transform = gameObject.transform
		    this._Parent = transform
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void OnDestroy()
		UnityEngine.Transform _Parent = this._Parent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform _Parent2 = this._Parent

		    UnityEngine.GameObject gameObject = _Parent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void OnUpdate()

		this.AddModels()
		Unity.Entities.EntityQuery _RemoveModelQuery = this._RemoveModelQuery

		this.RemoveModels(_RemoveModelQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _RemoveDisabledModelQuery = this._RemoveDisabledModelQuery

		this.RemoveModels(_RemoveDisabledModelQuery) //(EntityQuery query)

		this.UpdateInstantiatedTransforms()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void UpdateInstantiatedTransforms()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = .ToComponentDataArray<Unity.Transforms.LocalToWorld>()

		if (local3 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Presentation.InstantiatedProxyPrefab componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.InstantiatedProxyPrefab>()
		    UnityEngine.GameObject instance = componentData.Instance

		    UnityEngine.Transform transform = instance.transform

		    Unity.Mathematics.float3 position = .Position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    Unity.Mathematics.float3 forward = .Forward
		    System.Single single2 = forward.z

		    [instruction error - managed method being called is null]
		      = single2.

		    Unity.Mathematics.float3 up = .Up
		    System.Single single3 = up.z

		    [instruction error - managed method being called is null]
		      = single3.

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    transform.SetPositionAndRotation()
		    local3 += 1
		endwhile
        
		goto INSN_18141BF40
        
		else
		local3 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local3 != 0)
        goto INSN_18141BFD9
    endif

		if (local3 == 0)
        goto INSN_18141BF8D
    endif
		System.Int32 -1 = 4294967295

		if ( != 161)
        goto INSN_18141BF8D
    endif

		INSN_18141BF8D:
		throw new System.MissingMethodException()

		if (constant45 != 0)
        goto INSN_18141BFE4
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18141BFD9:

		INSN_18141BFE4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void AddModels()
		. = 18446744073709551614
		ulong local2 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData.
		    else
		        ulong local12 = 0
		    endif
            
		    ulong local14 = 0

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local17 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>AddModels_LambdaJob0_entityQuery = this.<>AddModels_LambdaJob0_entityQuery
		    ulong local21 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_18141ACD9
            endif
		     += 8

		    INSN_18141ACD9:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>AddModels_LambdaJob0_profilerMarker = this.<>AddModels_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0>(local17, <>AddModels_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local17) //(IntPtr markerPtr)

		    if (constant40 != 0)
                goto INSN_18141B216
            endif

		    .WriteToDisplayClass()

		    [instruction error - managed method being called is null]

		    if (<>c__DisplayClass_AddModels_LambdaJob0 == 0)
                goto INSN_18141B1F1
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Transforms.LocalToWorld componentData2 = .GetComponentData<Unity.Transforms.LocalToWorld>()
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    ProjectM.Presentation.ProxyPrefab componentData3 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.ProxyPrefab>(entityManager3, local14) //(EntityManager manager, Entity entity)
		    UnityEngine.GameObject prefab = componentData3.Prefab

		    Unity.Mathematics.float3 position = .Position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    Unity.Mathematics.float3 forward = .Forward
		    System.Single single2 = forward.z

		    [instruction error - managed method being called is null]
		      = single2.

		    Unity.Mathematics.float3 up = .Up
		    System.Single single3 = up.z

		    [instruction error - managed method being called is null]
		      = single3.

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>()

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Presentation.ProxyLightPrefab>(local14) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_18141AFCF
            endif

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    ProjectM.Presentation.ProxyLightPrefab componentData4 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.ProxyLightPrefab>(entityManager5, local14) //(EntityManager manager, Entity entity)

		    UnityEngine.Rendering.HighDefinition.HDAdditionalLightData component = gameObject.GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalLightData>()
		    ulong local64 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component, local64) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18141AFCF
            endif

		    ProjectM.Presentation.ProxyLightPrefab.CopyTo(component, componentData4) //(HDAdditionalLightData light, ProxyLightPrefab data)

		    INSN_18141AFCF:

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    System.Boolean boolean4 = .HasComponent<ProjectM.Presentation.ProxyVFXPrefab>(local14) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_18141B046
            endif

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    ProjectM.Presentation.ProxyVFXPrefab componentData5 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.ProxyVFXPrefab>(entityManager7, local14) //(EntityManager manager, Entity entity)

		    UnityEngine.VFX.VisualEffect[] componentsInChildren = gameObject.GetComponentsInChildren<UnityEngine.VFX.VisualEffect>()

		    if (componentsInChildren == 0)
                goto INSN_18141B046
            endif

		    ProjectM.Presentation.ProxyVFXPrefab.CopyTo(componentsInChildren, componentData5) //(VisualEffect[] visualEffects, ProxyVFXPrefab data)

		    INSN_18141B046:

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.Presentation.ProxyPlanarReflectionPrefab>(local14) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_18141B0EA
            endif

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    ProjectM.Presentation.ProxyPlanarReflectionPrefab componentData6 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.ProxyPlanarReflectionPrefab>(entityManager9, local14) //(EntityManager manager, Entity entity)

		    UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe component2 = gameObject.GetComponent<UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe>()
		    ulong local83 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(component2, local83) //(Object x, Object y)

		    if (boolean6 == False)
                goto INSN_18141B0EA
            endif

		    ProjectM.Presentation.ProxyPlanarReflectionPrefab.CopyTo(component2, componentData6) //(PlanarReflectionProbe probe, ProxyPlanarReflectionPrefab data)

		    INSN_18141B0EA:

		    UnityEngine.Transform transform = gameObject.transform

		    Unity.Mathematics.float3 scale = MathExtensions.GetScale()
		    System.Single single4 = scale.z

		    [instruction error - managed method being called is null]
		      = single4.
		    ulong local92 = 0

		    transform.set_localScale()

		    Unity.Entities.EntityManager entityManager10 = .EntityManager
		    ProjectM.Presentation.InstantiatedProxyPrefab instantiatedProxyPrefab = new ProjectM.Presentation.InstantiatedProxyPrefab()
		    ulong local96 = 0

		    instantiatedProxyPrefab.FieldGetter(local96, local92, s_RunWithoutJobSystemDelegateFieldNoBurst) //(String typeName, String fieldName, Object& val)
		    instantiatedProxyPrefab.Instance = gameObject

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Presentation.InstantiatedProxyPrefab>(entityManager10, local14, instantiatedProxyPrefab) //(EntityManager manager, Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18141B216:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void RemoveModels(Unity.Entities.EntityQuery query)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (local3 >= )
            goto INSN_18141B9A1
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Presentation.InstantiatedProxyPrefab componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Presentation.InstantiatedProxyPrefab>()
		UnityEngine.GameObject instance = componentData.Instance
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(instance, local12) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18141B99A
        endif
		UnityEngine.GameObject instance2 = componentData.Instance

		UnityEngine.Object.Destroy(instance2) //(Object obj)

		INSN_18141B99A:
		local3 += 1

		INSN_18141B9A1:

		Unity.Entities.EntityManager entityManager2 = instance2.EntityManager

		.RemoveComponent<ProjectM.Presentation.InstantiatedProxyPrefab>()
		throw new System.MissingMethodException()

		if (local17 != 0)
            goto INSN_18141BA14
        endif
		return
		throw new System.NullReferenceException()

		INSN_18141BA14:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Presentation.ProxyPrefabSystem.<>GetEntityQuery_ForAddModels_LambdaJob0_From()
		this.<>AddModels_LambdaJob0_entityQuery = constant10
		this._NewModelQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AddModels_LambdaJob0", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AddModels_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_13 = constant28
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddModels_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Presentation.ProxyPrefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.InstantiatedProxyPrefab>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem
	static System.Void Initialize$<>c__DisplayClass_AddModels_LambdaJob0_RunWithoutJobSystem_0000020D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


