Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.KillEvent& killEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean boolean = .Exists(character) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		    endif
            

		    if (constant36 == 0)
                goto INSN_1825E0F92
            endif

		    if (constant36 == 0)
                goto INSN_1825E0EEB
            endif

		    if (constant36 == 0)
                goto INSN_1825E0F92
            endif

		    if (constant36 != 1)
                goto INSN_1825E0DCD
            endif
		    ProjectM.Network.NetworkId userNetworkId = killEvent.UserNetworkId

		    System.Boolean boolean3 = .TryGetValue(userNetworkId, local4) //(TKey key, TValue& item)

		    if (boolean3 == False)
                goto INSN_1825E0E71
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>(entityManager2, local4, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean4 == False)
                goto INSN_1825E0E33
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean5 = .Exists()

		    if (boolean5 == False)
                goto INSN_1825E0DF5
            endif

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    ProjectM.StatChangeSystem.KillEntity()

		    INSN_1825E0DCD:
		    return

		    INSN_1825E0DF5:

		    INSN_1825E0E33:

		    INSN_1825E0E71:

		    System.String string = System.String.Format("KillEventSystem - Couldn't find any entity with userNetworkId: {0}:{1}", entityManager4, entityManager4) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_1825E0EEB:
		    System.Int32 version = fromCharacter.Character.Version

		    System.String string2 = System.String.Format("KillEvent - Killing Self. Entity: {0}:{1}", local32, local32) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    INSN_1825E0F92:
		     += 56

		    System.Boolean boolean6 = .HasSingleton()

		    if (boolean6 == False)
                goto INSN_1825E10B7
            endif
		     += 56

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (constant92 != 0)
                goto INSN_1825E0FE2
            endif
		      = .

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    System.Boolean boolean7 = .HasComponent<ProjectM.AdminUser>()

		    if (boolean7 == False)
                goto INSN_1825E0DCD
            endif

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    ProjectM.AdminUser componentData = .GetComponentData<ProjectM.AdminUser>()

		    INSN_1825E10B7:

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    ProjectM.EntityInput componentData2 = .GetComponentData<ProjectM.EntityInput>()

		    ..ctor()
		      = .

		    System.Boolean boolean8 = .OverlapSphere()

		    System.Int32 length = .Length

		    if (length == 0)
                goto INSN_1825E0DCD
            endif
		    ulong local70 = 0

		    Unity.Collections.NativeSortExtension.Sort<Unity.Physics.DistanceHit, ProjectM.Physics.DistanceHitDistanceComparer>(local3, local70) //(NativeList`1 list, U comp)

		    System.Int32 length2 = .Length

		    if (length2 == 0)
                goto INSN_1825E0DCD
            endif

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_1825E0DCD
            endif

		    T item2 = .Item
		      = .

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    System.Boolean boolean9 = .HasComponent<ProjectM.Health>()

		    if (boolean9 == False)
                goto INSN_1825E1313
            endif

		    if (killEvent.Filter != local4)
                goto INSN_1825E12FB
            endif

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    System.Boolean boolean10 = .HasComponent<ProjectM.Movement>()

		    if (boolean10 == False)
                goto INSN_1825E1313
            endif

		    INSN_1825E12FB:

		    if (constant59 != 0)
                goto INSN_1825E1333
            endif

		    [instruction error - managed method being called is null]

		    if (boolean10 == False)
                goto INSN_1825E1333
            endif

		    INSN_1825E1313:
		    local4 += 1

		    System.Int32 length4 = .Length

		    INSN_1825E1333:

		    System.String string3 = System.String.Format("KillEvent - Killing Entity ClosestToMouse: {0}:{1}", length4, length4) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string3) //(Object message)
		endif
        

		UnityEngine.Debug.Log("KillEvent - Skipping event since character does not exist.") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.KillEventSystem/<>c__DisplayClass8_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.collisionWorld = collisionWorld
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = constant2
		  = serverTime.
		il2cppMethodInfo. = collisionWorld
		  = serverTime.
		il2cppMethodInfo. = constant2
		  = serverTime.
		il2cppMethodInfo. = collisionWorld
		  = serverTime.
		il2cppMethodInfo. = constant2
		  = serverTime.
		il2cppMethodInfo. = collisionWorld
		  = serverTime.
		il2cppMethodInfo. = constant2
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.KillEventSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.collisionWorld = collisionWorld
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = constant2
		  = serverTime.
		il2cppMethodInfo. = collisionWorld
		  = serverTime.
		il2cppMethodInfo. = constant2
		  = serverTime.
		il2cppMethodInfo. = collisionWorld
		  = serverTime.
		il2cppMethodInfo. = constant2
		  = serverTime.
		il2cppMethodInfo. = collisionWorld
		  = serverTime.
		il2cppMethodInfo. = constant2
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()

		T t2 = .For()

		ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.KillEvent> runtime_killEvent = runtimes.runtime_killEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.FromCharacter> runtime_fromCharacter = runtimes.runtime_fromCharacter
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.KillEventSystem componentSystem, ProjectM.KillEventSystem/<>c__DisplayClass8_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.User>()
		this._ComponentDataFromEntity_User_0 = constant9
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_User_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()


