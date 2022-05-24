Type: PreviewPlacementSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean boolean = base.TryGetSingletonEntity<ProjectM.Network.LocalCharacter>(local2) //(Entity& value)

		if (boolean == False)
		    ulong local4 = 0

		    [instruction error - managed method being called is null]
		else
		endif
        

		System.Boolean boolean2 = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>(local2) //(Entity& value)

		if (boolean2 == False)
            goto INSN_180F87FA0
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean isEditingPickedEntity = ProjectM.UI.BuildMenuUtilities.IsEditingPickedEntity(entityManager, local2, local2) //(EntityManager entityManager, Entity localCharacter, Entity pickedEntity)

		if (isEditingPickedEntity == False)
            goto INSN_180F87FA0
        endif

		INSN_180F87FA0:
		ulong local10 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local14 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local14) //(IntPtr markerPtr)

		if (local2 != 0)
            goto INSN_180F8807A
        endif

		[instruction error - managed method being called is null]
		return

		INSN_180F8807A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem
	Unity.Entities.Entity GetEditedEntityOrNull(Unity.Entities.Entity localPlayer)

		System.Boolean boolean = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean isEditingPickedEntity = ProjectM.UI.BuildMenuUtilities.IsEditingPickedEntity()

		    if (isEditingPickedEntity != False)
		        return local2
		    endif
            
		    ulong local8 = 0

		    [instruction error - managed method being called is null]
		    return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem
	System.Void DrawDebugShapes(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity previewBuffEntity, Unity.Entities.Entity localPlayer, Unity.Entities.Entity editingEntity)

		ProjectM.PreviewPlacementBuff componentData = .GetComponentData<ProjectM.PreviewPlacementBuff>()
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (componentData != 0)

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.

		    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData3.

		    [instruction error - managed method being called is null]
		      = componentData3.

		    [instruction error - managed method being called is null]
		      = componentData3.

		    UnityEngine.Color yellow = UnityEngine.Color.yellow

		    UnityEngine.Debug.DrawLine()
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (componentData == 0)
            goto INSN_180F87C4D
        endif

		Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>()

		INSN_180F87C4D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		if (constant4 == 0)
		endif
        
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

	Declaring Type: ProjectM.UI.PreviewPlacementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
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


