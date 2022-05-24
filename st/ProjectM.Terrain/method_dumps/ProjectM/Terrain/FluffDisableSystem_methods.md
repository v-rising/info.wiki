Type: FluffDisableSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._AllBatchedFluffQuery = constant16
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.DisableFluffSingleton>()
		local4[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.FluffDisableSystem/BatchedFluffDisabledComponent>()
		local4[1] = componentType3

		[instruction error - managed method being called is null]
		this._DisableBatchedFluffQuery = constant25
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.DisableFluffSingleton>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffDisableSystem/BatchedFluffDisabledComponent>()
		local8[1] = componentType5

		[instruction error - managed method being called is null]
		this._EnableBatchedFluffQuery = constant34
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableSystem
	System.Void OnUpdate()
		Unity.Entities.EntityQuery _AllBatchedFluffQuery = this._AllBatchedFluffQuery
		Unity.Entities.EntityQuery _EnableBatchedFluffQuery = this._EnableBatchedFluffQuery
		Unity.Entities.EntityQuery _DisableBatchedFluffQuery = this._DisableBatchedFluffQuery

		this.HandleFluffDisabling<ProjectM.Terrain.DisableFluffSingleton, ProjectM.Terrain.FluffDisableSystem/BatchedFluffDisabledComponent>(_DisableBatchedFluffQuery, _EnableBatchedFluffQuery, _AllBatchedFluffQuery) //(EntityQuery disableFluffQuery, EntityQuery enableFluffQuery, EntityQuery allFluffQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableSystem
	System.Void HandleFluffDisabling(Unity.Entities.EntityQuery disableFluffQuery, Unity.Entities.EntityQuery enableFluffQuery, Unity.Entities.EntityQuery allFluffQuery)
		ulong local4 = 0

		System.Boolean isEmptyIgnoreFilter = disableFluffQuery.IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)

		    System.Boolean isEmptyIgnoreFilter2 = enableFluffQuery.IsEmptyIgnoreFilter

		    if (isEmptyIgnoreFilter2 == False)
		          = disableFluffQuery.
		          = isEmptyIgnoreFilter2.

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		          = disableFluffQuery.
		          = enableFluffQuery.

		        System.Boolean boolean = this.RemoveComponent()
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        this.RemoveComponent<Unity.Rendering.DisableRendering>(local12) //(EntityQuery entityQuery)

		        [instruction error - managed method being called is null]

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        System.Int32 2 = 2
		        Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[0]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SkipMergeDirtyWorldBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local18[0] = componentType

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'CustomDirtyTileBoundsEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		        ulong local27 = 0
		        local18[1] = componentType2

		        Unity.Entities.Entity entity = typeFromHandle2.CreateEntity(local18) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        this.SetComponentData<ProjectM.CustomDirtyTileBoundsEvent>(entity, local27) //(Entity entity, T componentData)
		    endif
            
		    return
		endif
        
		  = disableFluffQuery.

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		  = disableFluffQuery.
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean2 = this.AddComponent()
		ulong local34 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		this.AddComponent<Unity.Rendering.DisableRendering>(local34) //(EntityQuery entityQuery)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffDisableSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


