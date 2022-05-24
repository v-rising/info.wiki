Type: BuildGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildGridSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._PreviewBuffQuery = constant13
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowBuildGrid>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		this._ShowBuildGridQuery = constant20
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildGridSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter
		System.Boolean local5 = isEmptyIgnoreFilter == False

		System.Boolean isEmptyIgnoreFilter2 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter2 == False)

		    if (local5 != False)

		        if (this.BuildGridEnabled == local1)
		        endif
                

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.EntityQuery _ShowBuildGridQuery = this._ShowBuildGridQuery

		        .RemoveComponent<ProjectM.ShowBuildGrid>(_ShowBuildGridQuery) //(EntityQuery entityQuery)
		        return
		    endif
            

		    if (this.BuildGridEnabled != local5)

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant18 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildGridSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildGridSystem
	System.Void <OnUpdate>b__4_0(Unity.Entities.Entity entity, ProjectM.PreviewPlacementBuff& previewPlacementBuff)
		Unity.Entities.Entity previewEntity = previewPlacementBuff.PreviewEntity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists(previewEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowBuildGrid>(previewEntity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = .AddComponent<ProjectM.ShowBuildGrid>(previewEntity) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildGridSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.PreviewPlacementBuff>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant25

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildGridSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.PreviewPlacementBuff>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


