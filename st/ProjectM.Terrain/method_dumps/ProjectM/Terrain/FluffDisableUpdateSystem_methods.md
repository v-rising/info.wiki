Type: FluffDisableUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableUpdateSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Rendering.DisableRendering>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._RenderedBatchedFluffQuery = constant15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableUpdateSystem
	System.Void OnUpdate()
		ulong local1 = 0

		if (this._ShouldDisableFluffUpdate != local1)

		    System.Boolean boolean = base.HasSingleton<ProjectM.Terrain.DisableFluffSingleton>()
		    System.Boolean _ShouldDisableFluffSetting = this._ShouldDisableFluffSetting

		    if (boolean == False)

		        if (_ShouldDisableFluffSetting != False)

		            if (boolean == False)

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                Unity.Entities.Entity entity = .CreateEntity()

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean2 = .AddComponent<ProjectM.Terrain.DisableFluffSingleton>(entity) //(Entity entity)
		            else

		                Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                .DestroyEntity(singletonEntity) //(Entity entity)
		            endif
                    
		            this._ShouldDisableFluffUpdate = False
		        endif
                

		        System.Boolean boolean3 = base.HasSingleton<ProjectM.Terrain.DisableFluffSingleton>()

		        if (boolean3 == False)
                    goto INSN_1818122BC
                endif

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)
                    goto INSN_1818122BC
                endif

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        Unity.Entities.EntityQuery _RenderedBatchedFluffQuery = this._RenderedBatchedFluffQuery

		        .AddComponent<Unity.Rendering.DisableRendering>(_RenderedBatchedFluffQuery) //(EntityQuery entityQuery)

		        INSN_1818122BC:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableUpdateSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.DisableFluffSingleton>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DisableFluffSingleton_7 = constant12
		return
		throw new System.NullReferenceException()


