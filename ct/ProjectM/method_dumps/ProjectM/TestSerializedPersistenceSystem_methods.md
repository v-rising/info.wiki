Type: TestSerializedPersistenceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TestSerializedPersistenceSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.PersistenceDebuggingEnabled>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TestSerializedPersistenceSystem
	System.Void OnDestroy()

		ProjectM.PersistenceV2Test.DestroyLoadTest()



	Generated Pseudocode:

	Declaring Type: ProjectM.TestSerializedPersistenceSystem
	System.Void Reset()

		ProjectM.PersistenceV2Test.DestroyLoadTest()



	Generated Pseudocode:

	Declaring Type: ProjectM.TestSerializedPersistenceSystem
	System.Void OnUpdate()
		ProjectM.GameBootstrap _GameBootstarp = this._GameBootstarp
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstarp, local6) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		    this._GameBootstarp = gameBootstrap
		    ProjectM.GameBootstrap _GameBootstarp2 = this._GameBootstarp
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_GameBootstarp2, local11) //(Object x, Object y)

		    if (boolean2 != False)

		        UnityEngine.Debug.LogError("PersistenceV2 Test Failed - Could not find GameBootstrap") //(Object message)
		        ulong local15 = 0

		        base.Enabled = local15
		    else

		        if (this._TestWorld == 0)
		            ProjectM.GameBootstrap _GameBootstarp3 = this._GameBootstarp
		            ulong local18 = 0
		            ulong local19 = 0

		            Unity.Entities.World world = ProjectM.PersistenceV2Test.CreateLoadTestWorld(_GameBootstarp3, local19, local18) //(GameBootstrap gameBootstrap, Boolean forceUseSubScenes, Boolean keepLoadedDataAfterLoad)
		            this._TestWorld = world
		        endif
                

		        System.Boolean boolean3 = base.HasSingleton<ProjectM.TestPersistenceV2Save>()

		        if (boolean3 == False)
                    goto INSN_182C2B78B
                endif

		        ProjectM.TestPersistenceV2Save singleton = .GetSingleton<ProjectM.TestPersistenceV2Save>()
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.

		        if (boolean3 != False)
                    goto INSN_182C2B6D0
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        .DestroyEntity(singletonEntity) //(Entity entity)
		        Unity.Entities.World _TestWorld = this._TestWorld

		        if (_TestWorld == 0)
                    goto INSN_182C2B78B
                endif

		        System.String string = .ToString()

		        System.String string2 = .ToString()

		        ProjectM.PersistenceV2Test.TriggerNewLoad(_TestWorld, string, string2) //(World world, String saveDirectoryPath, String saveToLoad)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.TestSerializedPersistenceSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TestSerializedPersistenceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TestPersistenceV2Save>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_TestPersistenceV2Save_30 = constant12
		return
		throw new System.NullReferenceException()


