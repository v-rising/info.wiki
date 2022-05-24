Type: VolumeCompanionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanion>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionInstantiated>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		if (componentType2 != 0)
		    local1[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._CreatedQuery = constant34

		    UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("/Volumes") //(String name)
		    ulong local12 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, local12) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		        gameObject2..ctor("Volumes") //(String name)
		    endif
            

		    UnityEngine.Transform transform = gameObject.transform
		    this._Parent = transform
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 80 = 80
		System.Int32 80 = 80
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize(this) //(VolumeCompanionSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant27 == 0)

		    if (local15 != 0)
		        System.UInt32 local17 = local15 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		    local15 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant40 != 0)
                goto INSN_180AD16AD
            endif

		    if (local15 == 0)
                goto INSN_180AD146D
            endif
		    System.UInt32 local26 = local15 - 1

		    INSN_180AD146D:

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .AddComponent<ProjectM.VolumeCompanionInstantiated>(<>OnUpdate_LambdaJob0_entityQuery) //(EntityQuery entityQuery)

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    [instruction error - managed method being called is null]

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2>(local30, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local26 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local30) //(IntPtr markerPtr)

		    if (constant54 != 0)
                goto INSN_180AD16B8
            endif

		    if (local26 == 0)
                goto INSN_180AD1573
            endif
		    System.UInt32 local37 = local26 - 1
		    local26 = local37
		    if ( == 354) local26 = local37

		    INSN_180AD1573:

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .RemoveComponent<ProjectM.VolumeCompanionInstantiated>(<>OnUpdate_LambdaJob0_entityQuery) //(EntityQuery entityQuery)

		    [instruction error - managed method being called is null]
		    ulong local41 = 0

		    [instruction error - managed method being called is null]

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3>(local41, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local41) //(IntPtr markerPtr)

		    if (constant68 != 0)
                goto INSN_180AD16C3
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    .RemoveComponent<ProjectM.VolumeCompanionInstantiated>(<>OnUpdate_LambdaJob0_entityQuery) //(EntityQuery entityQuery)
		    return
		endif
        

		INSN_180AD16AD:

		INSN_180AD16B8:

		INSN_180AD16C3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void DestroyGameObjectAndRemoveKey(Unity.Entities.Entity entity)
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject
		throw new System.NullReferenceException()

		if (local3 != 0)
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject2 = this._EntityToGameObject

		    UnityEngine.GameObject item = _EntityToGameObject2.Item
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject3 = this._EntityToGameObject

		    System.Boolean boolean = _EntityToGameObject3.Remove(entity) //(TKey key)

		    UnityEngine.Object.Destroy(item) //(Object obj)
		    return
		endif
        

		System.String string = System.String.Format("Volume gameobject is missing from the _EntityToGameObject dictionary for entity {0}. This should not be able to happen!", local3) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	UnityEngine.GameObject SpawnVolume(Unity.Transforms.LocalToWorld& localToWorld, ProjectM.VolumeCompanion companion)
		System.String name = companion.Name
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor(name) //(String name)
		ulong local7 = 0

		UnityEngine.Transform transform = gameObject.transform
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = gameObject.Position
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = localToWorld.
		  = single.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 forward = gameObject.Forward
		System.Single single2 = forward.z

		[instruction error - managed method being called is null]
		  = localToWorld.
		  = single2.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 up = gameObject.Up
		ulong local19 = 0
		System.Single single3 = up.z

		[instruction error - managed method being called is null]
		  = single3.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		transform.SetPositionAndRotation(local7, local19) //(Vector3 position, Quaternion rotation)

		UnityEngine.Transform transform2 = gameObject.transform
		UnityEngine.Transform _Parent = this._Parent

		transform2.parent = _Parent

		UnityEngine.Rendering.Volume volume = gameObject.AddComponent<UnityEngine.Rendering.Volume>()
		volume.isGlobal = False
		System.Single priority = companion.Priority
		volume.priority = priority
		System.Single blendDistance = companion.BlendDistance
		volume.blendDistance = blendDistance
		System.Single weight = companion.Weight
		volume.weight = weight
		UnityEngine.Rendering.VolumeProfile profile = companion.Profile
		volume.sharedProfile = profile
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject>()

		dictionary..ctor()
		this._EntityToGameObject = dictionary

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void <OnUpdate>b__6_0(Unity.Entities.Entity entity, ProjectM.VolumeCompanion& companion, ProjectM.VolumeCompanionBoxCollider& companionCollider, Unity.Transforms.LocalToWorld& localToWorld)

		UnityEngine.GameObject gameObject = this.SpawnVolume()

		UnityEngine.BoxCollider boxCollider = gameObject.AddComponent<UnityEngine.BoxCollider>()
		  = companionCollider.

		[instruction error - managed method being called is null]
		  = boxCollider.

		boxCollider.set_center()
		System.Single single = companionCollider.Size.z

		[instruction error - managed method being called is null]
		  = single.

		boxCollider.set_size()
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject

		_EntityToGameObject.Add(entity, gameObject) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void <OnUpdate>b__6_1(Unity.Entities.Entity entity, ProjectM.VolumeCompanion& companion, ProjectM.VolumeCompanionSphereCollider& companionCollider, Unity.Transforms.LocalToWorld& localToWorld)

		UnityEngine.GameObject gameObject = this.SpawnVolume()

		UnityEngine.SphereCollider sphereCollider = gameObject.AddComponent<UnityEngine.SphereCollider>()
		  = companionCollider.

		[instruction error - managed method being called is null]
		  = sphereCollider.

		sphereCollider.set_center()
		System.Single radius = companionCollider.Radius

		sphereCollider.radius = radius
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject

		_EntityToGameObject.Add(entity, gameObject) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void <OnUpdate>b__6_2(Unity.Entities.Entity entity)

		this.DestroyGameObjectAndRemoveKey(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void <OnUpdate>b__6_3(Unity.Entities.Entity entity)

		this.DestroyGameObjectAndRemoveKey(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Presentation.VolumeCompanionSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant17
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant23 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant23' (constant value of type System.UInt16)}, local7, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Presentation.VolumeCompanionSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant25
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		System.Int32 constant31 = 1
		ulong local16 = 0
		ulong local17 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant31' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local19 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local19[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionInstantiated>()
		local22[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanion>()
		local22[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local22[2] = componentType3
		entityQueryDesc.All = local22

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant55
		this._DisabledQuery = constant56
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant62 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant62' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local33 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local33[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionInstantiated>()
		local36[0] = componentType4
		entityQueryDesc2.All = local36
		Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VolumeCompanion>()
		local38[0] = componentType5
		entityQueryDesc2.None = local38

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob3_entityQuery = constant86
		this._DestroyedQuery = constant87
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local43 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local43, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local44 = 0
		ulong local45 = 0
		System.Int32 constant93 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant93' (constant value of type System.UInt16)}, local44, local45) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanion>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionBoxCollider>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VolumeCompanionInstantiated>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanion>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionSphereCollider>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VolumeCompanionInstantiated>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionInstantiated>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanion>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VolumeCompanionInstantiated>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VolumeCompanion>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()


