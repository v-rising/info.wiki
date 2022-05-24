Type: InventoryStartItemsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryStartItemsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryStartItemsSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		ulong local15 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant10 == 0)

		    if (local14 != 0)
		        System.UInt32 local16 = local14 - 1
		    endif
            
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray(local15) //(Allocator allocator)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .RemoveComponent<ProjectM.InventoryStartItems>()
		    throw new System.MissingMethodException()

		    if (constant20 != 0)
                goto INSN_182968B0A
            endif
		    return
		endif
        

		INSN_182968B0A:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryStartItemsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryStartItemsSystem
	System.Void <OnUpdate>b__3_0(Unity.Entities.Entity entity, ProjectM.InventoryOwner& inventoryOwner)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StartItemBuffer> buffer = this.GetBuffer<ProjectM.StartItemBuffer>(local4) //(Entity entity)

		Unity.Collections.NativeArray`1<T> nativeArray = this.ToNativeArray(local4) //(Allocator allocator)
		ulong local9 = 0

		if (nativeArray > 0)
		    ulong local10 = 0
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    System.Void* local13 = nativeArray.m_Buffer

		    [instruction error - managed method being called is null]

		    if (nativeArray == 0)

		        if ( != 0)
		            ulong local14 = 0

		            [instruction error - managed method being called is null]
		            ulong local15 = 0

		            [instruction error - managed method being called is null]

		            if (nativeArray == 0)
		                ulong local16 = 0

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean = this.Exists(local16) //(Entity entity)

		                if (boolean != False)
                            goto INSN_182968CE2
                        endif
		            endif
                    
		            ulong local20 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		            Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity(entityManager3, local20, local15) //(EntityManager entityManager, NativeHashMap`2 itemDataMap, PrefabGUID type)

		            INSN_182968CE2:

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer(entityManager4, entity, local15) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& inventory)

		            if (boolean2 == False)
                        goto INSN_182968D78
                    endif
		            ulong local30 = 0

		            [instruction error - managed method being called is null]
		              = boolean2.

		            .set_Item(local9, local30) //(Int32 index, T value)
		        endif
                
		        local9 += 1
		        local10 += 16
		    endif
            
		    throw new System.MissingMethodException()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryStartItemsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryStartItems>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		this._Query = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryStartItemsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryStartItems>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


