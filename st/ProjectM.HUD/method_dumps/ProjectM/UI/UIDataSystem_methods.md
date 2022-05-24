Type: UIDataSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void OnDestroy()
		ProjectM.UI.BottomBarParent bottomBar = this.UI.BottomBar
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(bottomBar, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BottomBarParent bottomBar2 = this.UI.BottomBar

		    UnityEngine.GameObject gameObject = bottomBar2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void OnUpdate()

		this.TryInitializeCanvasBase()

		this.TryInitializeBottomBar()

		this.UpdateLocalUserData()

		this.UpdateSingleton<ProjectM.ServerTime>()

		this.UpdateSingleton<ProjectM.DayNightCycle>()

		this.UpdateSingleton<ProjectM.HybridCameraData>()

		this.UpdateSingleton<ProjectM.TopdownCameraState>()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity characterHUDEntryCollectionPrefab = _PrefabCollectionSystem.CharacterHUDEntryCollectionPrefab

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists(characterHUDEntryCollectionPrefab) //(Entity entity)
		ulong local12 = 0

		if (boolean == False)
		    this.CharacterHUDs = local12
		    return
		endif
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.CharacterHUDEntryCollection componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.CharacterHUDEntryCollection>(entityManager2, characterHUDEntryCollectionPrefab) //(EntityManager manager, Entity entity)
		this.CharacterHUDs = componentData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void TryInitializeCanvasBase()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = this.UI

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local9 = 0

		    .ScheduleTimeInitialize(this) //(UIDataSystem componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>TryInitializeCanvasBase_LambdaJob0_entityQuery = this.<>TryInitializeCanvasBase_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>TryInitializeCanvasBase_LambdaJob0_profilerMarker = this.<>TryInitializeCanvasBase_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0>(local9, <>TryInitializeCanvasBase_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		    if (constant18 != 0)
                goto INSN_180FCEACF
            endif
		endif
        
		return

		INSN_180FCEACF:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void TryInitializeBottomBar()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents = this.UI

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 == False)

		        Unity.Entities.World world = base.World

		        ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		        ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = this.UI
		          = uIComponents2.
		          = uIComponents2.

		        ProjectM.UI.BottomBarParent bottomBarParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.BottomBarParent>()
		        this.UI.BottomBar = bottomBarParent

		        UnityEngine.Transform transform = .transform

		        transform.set_localScale()
		          = transform.

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        uIComponents.InitializeTooltip()
		          = uIComponents.

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		        uIComponents.InitializeTooltip(entityManager2, existingSystem, _PrefabCollectionSystem) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		          = entityManager2.
		        this.UI.AbilityBar = entityManager2
		          = entityManager2.
		        this.UI.ActionBar = entityManager2
		          = entityManager2.
		        this.UI.BiteParent = entityManager2
		          = entityManager2.
		        this.UI.BuffBarParent = entityManager2
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void UpdateLocalUserData()
		System.Int32 116 = 116

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    ulong local5 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Team componentData = this.GetComponentData<ProjectM.Team>(local5) //(Entity entity)
		      = componentData.

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<ProjectM.CameraUser>(singletonEntity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_180FCEDBD
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.CameraUser componentData2 = this.GetComponentData<ProjectM.CameraUser>(singletonEntity) //(Entity entity)
		else
		endif
        

		System.Boolean boolean3 = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean3 == False)
            goto INSN_180FCEE45
        endif

		Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		ulong local17 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Transforms.Translation componentData3 = this.GetComponentData<Unity.Transforms.Translation>(local17) //(Entity entity)
		ulong local20 = 0
		  = componentData3.

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Transforms.Rotation componentData4 = this.GetComponentData<Unity.Transforms.Rotation>(local20) //(Entity entity)

		INSN_180FCEE45:

		System.Boolean boolean4 = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean4 == False)
            goto INSN_180FCEECD
        endif

		Unity.Entities.Entity singletonEntity3 = .GetSingletonEntity()
		ulong local26 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Transforms.Translation componentData5 = this.GetComponentData<Unity.Transforms.Translation>(local26) //(Entity entity)
		ulong local29 = 0
		  = componentData5.

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		Unity.Transforms.Rotation componentData6 = this.GetComponentData<Unity.Transforms.Rotation>(local29) //(Entity entity)

		INSN_180FCEECD:
		this.LocalUser = constant32
		this.LocalUser.ControlledEntity = 
		this.LocalUser.CharacterPosition = constant32
		this. = 
		this.LocalUser.ControlledPosition.y = constant32
		this. = 
		this. = constant32
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void UpdateSingletons()

		this.UpdateSingleton<ProjectM.ServerTime>()

		this.UpdateSingleton<ProjectM.DayNightCycle>()

		this.UpdateSingleton<ProjectM.HybridCameraData>()

		this.UpdateSingleton<ProjectM.TopdownCameraState>()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity characterHUDEntryCollectionPrefab = _PrefabCollectionSystem.CharacterHUDEntryCollectionPrefab

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists(characterHUDEntryCollectionPrefab) //(Entity entity)
		ulong local9 = 0

		if (boolean == False)
		    this.CharacterHUDs = local9
		    return
		endif
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.CharacterHUDEntryCollection componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.CharacterHUDEntryCollection>(entityManager2, characterHUDEntryCollectionPrefab) //(EntityManager manager, Entity entity)
		this.CharacterHUDs = componentData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void UpdateSingleton(System.Nullable`1<T>& singleton)

		if ( == 0)
		    return
		endif
        

		[instruction error - managed method being called is null]
		singleton.value = 0
		singleton. = 0
		singleton. = 0
		singleton. = 0
		singleton. = 0
		singleton. = 0
		singleton. = 0
		singleton. = 0
		singleton. = 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void <TryInitializeCanvasBase>b__13_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvas)
		this.UI = canvas



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>TryInitializeCanvasBase_LambdaJob0_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryInitializeCanvasBase_LambdaJob0", {'constant38' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryInitializeCanvasBase_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local14[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_39 = constant46
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local17[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_40 = constant53
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local20[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_41 = constant62
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryInitializeCanvasBase_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


