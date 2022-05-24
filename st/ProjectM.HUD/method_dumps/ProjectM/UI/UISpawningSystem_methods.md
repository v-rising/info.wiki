Type: UISpawningSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UISpawningSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UISpawningSystem/Spawned>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UISpawningSystem
	System.Void OnDestroy()

		ProjectM.UI.UISpawningSystem/Spawned[] spawnedArray = .ToComponentDataArray<ProjectM.UI.UISpawningSystem/Spawned>()
		ulong local2 = 0
		System.Int32 length = spawnedArray.Length

		if (local2 < length)
		    ProjectM.UI.UISpawningSystem/Spawned spawned = spawnedArray[local2]
		    UnityEngine.GameObject gameObject = spawned.gameObject

		    System.String string = System.String.Format("Destroy Canvas: {0}", gameObject) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		    UnityEngine.GameObject gameObject2 = spawned.gameObject

		    UnityEngine.Object.Destroy(gameObject2) //(Object obj)
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UISpawningSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local2 = 0

		System.Boolean isFixedSize = base.IsFixedSize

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

	Declaring Type: ProjectM.UI.UISpawningSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UISpawningSystem
	System.Void <OnUpdate>b__4_0(Unity.Entities.Entity entity, ProjectM.UI.SpawnUIPrefabOnLoad prefabs)
		ulong local3 = 0
		UnityEngine.GameObject referencePrefab = prefabs.ReferencePrefab

		ProjectM.UI.UIPrefabReference component = referencePrefab.GetComponent<ProjectM.UI.UIPrefabReference>()
		UnityEngine.GameObject uIPrefab = component.UIPrefab
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(uIPrefab, local8) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Debug.LogWarning("UIPrefabReference.UIPrefab was null when loaded from SubScene.") //(Object message)
		endif
        
		UnityEngine.GameObject uIPrefab2 = component.UIPrefab

		ProjectM.UI.IBaseCanvas component2 = uIPrefab2.GetComponent<ProjectM.UI.IBaseCanvas>()

		if (component2 == 0)
            goto INSN_180FCFC35
        endif

		System.Type type = component2.GetType()

		System.String name = type.Name

		System.String string = System.String.Concat("Type:", name) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)

		UnityEngine.Object object = UnityEngine.Object.FindObjectOfType(type) //(Type type)
		ulong local22 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(object, local22) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_180FCFBD1
        endif
		UnityEngine.GameObject uIPrefab3 = component.UIPrefab

		System.String name2 = uIPrefab3.name

		System.String string2 = System.String.Concat("Instantiating Loaded UI Prefab. GameObject: ", name2) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		UnityEngine.GameObject uIPrefab4 = component.UIPrefab

		UnityEngine.GameObject gameObject = StunShared.UI.UIHelper.InstantiateGameObject(uIPrefab4) //(GameObject prefab)

		UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.String string3 = System.String.Concat("[", Name, "] Found UICanvasBase, creating UICanvasSingleton.") //(String str0, String str1, String str2)

		UnityEngine.Debug.Log(string3) //(Object message)

		System.Boolean boolean3 = gameObject.TryGetComponent<ProjectM.UI.UICanvasBase>(local3) //(T& component)

		if (boolean3 == False)
            goto INSN_180FCFAF4
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.AddComponentObject(entity, local3) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean4 = .AddComponent<ProjectM.UI.UICanvasSingleton>(entity) //(Entity entity)

		INSN_180FCFAF4:

		System.Boolean boolean5 = gameObject.TryGetComponent<ProjectM.UI.MainMenuCanvasBase>(local3) //(T& component)

		if (boolean5 == False)
            goto INSN_180FCFB71
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.Entity entity2 = .CreateEntity()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		.AddComponentObject(entity2, local3) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean6 = .AddComponent<ProjectM.UI.MainMenuUICanvasSingleton>(entity2) //(Entity entity)

		INSN_180FCFB71:

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ProjectM.UI.UISpawningSystem/Spawned spawned = new ProjectM.UI.UISpawningSystem/Spawned()

		spawned..ctor()
		spawned.gameObject = gameObject

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.UI.UISpawningSystem/Spawned>(entityManager7, entity, spawned) //(EntityManager manager, Entity entity, T componentData)
		return

		INSN_180FCFBD1:
		  = spawned.

		System.String string4 = System.String.Concat()

		UnityEngine.Debug.LogWarning(string4) //(Object message)
		return

		INSN_180FCFC35:

		UnityEngine.Debug.LogWarning("UIPrefabReference.UIPrefab was not an IBaseCanvas.") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UISpawningSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SpawnUIPrefabOnLoad>()
		local5[0] = componentType
		entityQueryDesc.All = local5
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UISpawningSystem/Spawned>()
		local7[0] = componentType2
		entityQueryDesc.None = local7
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant33 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant33' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UISpawningSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SpawnUIPrefabOnLoad>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UISpawningSystem/Spawned>()
		local6[0] = componentType2
		entityQueryDesc.None = local6
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()


